# How a tool call actually works, in detail

An appendix to the review, written because the earlier finding about shell scripts was
too absolute. It walks one tool call from the model's request to the text that comes
back, and it says where a shell command can and cannot substitute for a tool.

Nothing here is specific to one vendor. Where a detail varies between harnesses, it is
named as variation.

## 1. What the model actually produces

The model returns an ordinary response that contains a structured request instead of,
or alongside, prose. Conceptually:

```
name:      search_preprints
arguments: {"category": "immunology", "date_from": "2026-11-06", "date_to": "2026-11-09"}
```

Three properties matter more than the exact envelope:

- **It is data, not an action.** Nothing has happened yet. The model has produced a
  description of something it would like done.
- **It is unvalidated.** The request is a proposal. Whether the tool exists, whether
  the arguments match the schema and whether the call is permitted are all checked
  afterwards, by code.
- **It can be several at once.** Independent requests can arrive in the same turn,
  which is why a harness sometimes runs three searches in parallel. There is no
  dependence between them, so no order is imposed.

## 2. What the harness checks before anything runs

Each of these is a branch written before the agent started:

1. **Tool exists.** The name matches something offered in this request.
2. **Arguments fit the schema.** Types, required fields, no unexpected keys. A
   failure here does not crash the loop; the validation error is handed back to the
   model as text, and the model usually corrects itself on the next turn.
3. **Policy.** Is this tool allowed here, for this path, in this session? An approval
   prompt, an allow-list, a sandbox rule. If the answer needs a human and there is
   none, the call does not happen.
4. **Budget.** Iteration count, token count, wall-clock. A loop needs a ceiling
   because the loop itself has no reason to stop.

## 3. Where the execution happens

Two shapes, and the difference matters for the security slides:

| Shape | Example | Runs as | Sees |
|---|---|---|---|
| **Local subprocess** | a shell tool, a file reader, an MCP server started by the harness | your user, as a child process | your filesystem, your environment, your TCC (Transparency, Consent, and Control) grants |
| **Remote call** | a hosted MCP server, a search API, a mail connector | a network request with a credential | whatever that credential authorises, and nothing else on your machine |

A local subprocess inherits. That is the sentence the security section needs: the
child process does not get a reduced set of permissions, it gets yours.

## 4. What comes back

The result is turned into text and appended to the conversation, then the model is
called again. Two conventions are worth knowing:

- **A failure is not an exception.** A tool error returns as ordinary content, marked
  as an error. This is why an agent can report a failure and carry on, and why it can
  also ignore one.
- **The text is whatever the tool produced.** A file read returns file content. That
  content is now inside the context window, indistinguishable in kind from the
  operator's instructions. This is the injection surface, and it is created by the
  result, not by the input.

## 5. On MCP specifically

MCP (Model Context Protocol) is a way to describe and call tools that live in a
separate process or service. The parts that matter for a talk:

- **The connection is a protocol conversation.** The harness starts or connects to a
  server, the server reports what it offers — each tool with a name, a description and
  an `inputSchema` written in JSON Schema — and calls happen as request/response
  messages carrying JSON (JSON-RPC 2.0).
- **Two transports.** A local server is usually spoken to over standard input and
  output, a remote one over HTTP. Same messages, different pipe.
- **The harness is the client, always.** It is the harness that talks to the server and
  then translates the result into the model's format. The model never speaks MCP
  itself; it speaks the provider's tool-call format, and the harness maps between them.
- **One server is one process with its own reach.** A mail server can read mail. That
  capability lives in the server, not in the model, and not in the harness.

## 6. Can a shell command reach an MCP server?

**Not by itself, and almost never for the reason an agent would want to.** An earlier
draft of this review said "cannot", which was too strong. The accurate version:

- A shell script contains no MCP client. Pointing `curl` at a local server's HTTP
  endpoint is not MCP either: a session opens with an initialise handshake and a bare
  POST does not perform one.
- A shell *can* speak raw JSON to a server that offers a plain HTTP interface, or use a
  command-line MCP client if one is installed. Both are possible, both are unusual, and
  neither is what an agent does when it wants a tool.
- When an agent wants an MCP tool, it asks the harness. The harness already holds the
  connection. Going around the harness through a shell would be slower, would need the
  connection details, and would bypass every check in section 2 — which is precisely
  the thing a well-behaved agent has no reason to do and an injected instruction might.

**What a shell is actually for, in a loop.** Local work on files that are already on
disk: `grep`, `awk`, a short script, a formatter. That is a real capability, it is
yours, and it is why a shell tool is the most dangerous tool a harness offers.

## 7. The version for the slide

Three lines, general and correct:

1. The model produces a structured request. Nothing has run yet.
2. The harness checks it against rules written earlier, then executes it and appends
   the result as text.
3. The model reads that text and asks again, or stops.

And one line for the distinction that matters in the security act:

> A tool is a permission. A shell is every permission at once, because it can start
> anything you can start.

## 8. Worked example: validation and translation, one call end to end

The example uses a preprint server for continuity. The MCP side is close to the
specification; the provider-side envelopes vary between vendors, so treat their field
names as shape, not as spec. Everything marked as checked is checked by the harness.

### Step 1 — the server declares what it offers

The harness asks the server for its catalogue. Over the wire it is a request/response
pair carrying JSON:

```
→ {"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}
```

What comes back, trimmed to one entry:

```json
{"jsonrpc":"2.0","id":1,"result":{"tools":[
  {"name":"search_preprints",
   "description":"Search preprints by category and date window. No keyword search.",
   "inputSchema":{"type":"object",
     "properties":{
       "category":{"type":"string","enum":["immunology","bioinformatics","biophysics"]},
       "date_from":{"type":"string","format":"date"},
       "date_to":{"type":"string","format":"date"},
       "limit":{"type":"integer","minimum":1,"maximum":100}},
     "required":["category","date_from","date_to"],
     "additionalProperties":false}}
]}}
```

Four things in that object are the entire reason a model can use the tool:

| Field | What it does for the model |
|---|---|
| `name` | the string it must copy exactly when it asks |
| `description` | the prose it reasons over — "no keyword search" is a hint the model can act on |
| `inputSchema` | the contract: which arguments exist, which are required, allowed values |
| `enum`, `maximum`, `format` | the constraints, which later become validation rules |

### Step 2 — the harness translates the schema into the model's format

The model does not read MCP. The harness rewrites the definition into whatever
envelope its provider expects. Conceptually:

```json
{"name":"search_preprints",
 "description":"Search preprints by category and date window. No keyword search.",
 "input_schema":{"type":"object","properties":{ "...as above..." },"required":["category","date_from","date_to"]}}
```

This translation is the join between two standards that do not know about each other,
and it is why one model works with many harnesses. If the harness mistranslates —
drops the `enum`, flattens the nesting — the model's requests will fail validation
later, and it will look like the model's mistake.

### Step 3 — the model produces a request, in the provider's shape

```json
{"type":"tool_call","id":"call_a71f",
 "name":"search_preprints",
 "arguments":{"category":"immunology","date_from":"2026-11-06","date_to":"2026-11-09","limit":100}}
```

At this moment nothing has run. This is a proposal, and the harness has not yet
looked at it.

### Step 4 — the harness validates, and this is the part people skip

Four checks, in this order, all before any process starts or any byte leaves the
machine.

**Check 1: is the name known?** The name is compared against the set offered in this
request. A name the model invented, or one from a tool that was removed since,
is rejected. The rejection goes back to the model as text:

```json
{"error":"unknown tool: search_preprint",
 "hint":"available: search_preprints, get_preprint"}
```

**Check 2: do the arguments satisfy the schema?** Structural validation against the
`inputSchema`, plus any harness-level narrowing (a path allow-list, a size cap):

The messages below are the ones a JSON Schema validator actually produces for the
schema above; they were generated with the `jsonschema` library against that exact
schema, not invented.

| Test | Failing input | Validator's message |
|---|---|---|
| required fields present | `{"category":"immunology"}` | `'date_from' is a required property` |
| declared types | `{"...","limit":"100"}` | `'100' is not of type 'integer'` |
| allowed values | `{"category":"immuno", ...}` | `'immuno' is not one of ['immunology', 'bioinformatics', 'biophysics']` |
| bounds | `{"...","limit":500}` | `500 is greater than the maximum of 100` |
| no extras | `{"...","keyword":"TCR"}` | `Additional properties are not allowed ('keyword' was unexpected)` |

A note on date handling: in JSON Schema, `format` such as `date` is an annotation by
default, not an enforced check. A validator only rejects a malformed date if it is
configured to assert on formats. That is the kind of gap a harness author decides
about, and it is worth one sentence on a slide: the same schema can be enforced
strictly or loosely depending on configuration.

The extras row is the one worth a slide. The schema says the tool has no keyword
search, so a keyword argument is invalid — and the model could have known that from
the description. A well-written description prevents a class of wasted turns; a
sloppy one guarantees them.

**Check 3: does policy allow it?** Separate from validity. A perfectly valid call can
be refused: the tool is not on the project's allow-list, the call needs an approval
and nobody is present, or a sandbox rule blocks the target. The message is different
on purpose, because "malformed" and "not permitted" must not be confused:

```json
{"error":"permission denied","policy":"auto-approve off; no human present",
 "effect":"call not executed"}
```

**Check 4: is there budget?** Iteration ceiling, token ceiling, wall clock. A loop
with no ceiling has no stop condition of its own.

### Step 5 — the harness translates the checked call into the server's format

```json
{"jsonrpc":"2.0","id":17,"method":"tools/call",
 "params":{"name":"search_preprints",
           "arguments":{"category":"immunology","date_from":"2026-11-06","date_to":"2026-11-09","limit":100}}}
```

Note what changed and what did not. The method is `tools/call`, the tool name and
arguments pass through unchanged as `params.name` and `params.arguments`, and the
harness adds its own request id so it can match the answer. The model's `call_a71f`
is kept on the harness side, not sent to the server.

### Step 6 — the server answers, in content blocks

```json
{"jsonrpc":"2.0","id":17,"result":{
  "content":[{"type":"text","text":"18 results. Titles:\n1. TACO: An open, interpretable model ...\n2. ..."}],
  "isError":false}}
```

A result is a list of content blocks, not one string. Text is one type; there are
others — an image, a link to a resource — and a harness that only handles text will
silently drop the rest.

### Step 7 — the harness translates the result back

```json
{"type":"tool_result","tool_call_id":"call_a71f",
 "content":"18 results. Titles:\n1. TACO: An open, interpretable model ...\n2. ..."}
```

The content blocks are flattened into what the provider expects, joined back to the
model's own call id, and appended to the conversation. Then the model is called
again. **This is the loop.** The text above is now inside the context window, next to
the operator's instructions, with nothing marking it as lower trust.

### Step 8 — what a failure looks like on the way back

The distinction from section 4, made concrete. Two kinds of failure travel
differently:

| Kind | Where it is reported | What the model sees | What happens next |
|---|---|---|---|
| Tool ran and failed — bad input, API down, business rule | inside the result, with `isError: true` | the message as ordinary content | it can correct and try again, or report and continue |
| Protocol failure — malformed request, unknown method, broken connection | a JSON error in the response envelope | a harness-level error, often phrased differently | usually ends the call; the loop continues or stops by policy |

That split is deliberate, and it is the reason an agent can look competent after a
failure: the first kind is information it can act on.

```json
{"jsonrpc":"2.0","id":17,"result":{
  "content":[{"type":"text","text":"category 'immuno' is not one of: immunology, bioinformatics, biophysics"}],
  "isError":true}}
```

### The same eight steps, in one sentence each

For a slide, or for anyone who wants the shape without the JSON:

1. The server says what it offers, with a schema per tool.
2. The harness rewrites that into the format the model reads.
3. The model answers with a name and arguments. Nothing has run.
4. The harness checks the name, the arguments, the policy and the budget.
5. The harness reformats the call for the server and sends it.
6. The server returns content blocks.
7. The harness flattens them into text and appends them to the conversation.
8. The model is called again, and either asks for more or stops.

### Three consequences worth stating out loud

- **The schema is a filter, not a guarantee.** It constrains shape. It says nothing
  about whether the call is wise, whether the target is sensitive, or whether the text
  coming back is trustworthy.
- **The description is the model's only basis for choosing.** It is written by whoever
  published the tool, and it is prompt text like any other. A hostile description is a
  prompt injection aimed at the model's decision, before a single argument exists.
- **Translation is a place where trust is lost.** Each hop — server to harness, harness
  to provider, provider back to harness — reformats. Anything a hop drops, the model
  never saw, and no slide can tell you which hop dropped it.
