# Review of the storyline: errors, gaps, sharpenings

A read-through of `storyline.md` against the two session files in this repository
root and against macOS behaviour that the audience will check from memory.

Three kinds of finding, in order of how much they cost if left alone:

- **Framing** — true statements that read as contradictions of another slide.
- **Errors** — statements that are wrong against the log or the platform.
- **Sharpenings** — not wrong, but a weaker version of a point the slide is
  already making.
- **Gaps** — questions the audience will ask that no slide answers.

Each finding names the slide and says what to put there instead.

## Fix before building anything else

Three items here need action in the slides: a framing problem, a wording problem,
and two factual errors the room will catch. The fourth item is a withdrawn finding,
kept in the file only so the mistake is not repeated.

All of it is written in general terms, about how harnesses work, not about the one
harness in the recorded run. The recording is evidence for the loop and for what a
run looks like; it is not the definition of the mechanism.

### Slides 1 and 2 read as a contradiction (framing, not a factual error)

**Slide 2** says *"LLMs need to be trained further to become agent-capable"*. As
written it is correct, and it is the sharpest sentence on the slide. The problem is
that it looks like it contradicts **slide 1**, which says the model cannot do
anything on your computer without an application. Both are true, and the slide has
to say how they fit.

**What the training produces.** A model has to learn to emit a tool call: a
structured object naming a tool and its arguments, in place of its usual prose.
That is a trained behaviour, and there is no harness without it. A harness can
invent a convention for how a call looks, but a model that never learned to produce
one will not produce it. So: **the model must be able to ask. Nothing else about
agency is in the weights.**

**What the training does not produce.** It does not execute anything, and it does
not loop. A model produces one response per call; sending the result back and
calling the model again is the harness. That is the whole answer to "why is slide
1 not a contradiction".

### "The harness decides" — say enforce instead

The phrasing to avoid is *the harness decides whether to obey*. A harness is a
program, and a program does what it was written to do. That wording invites the
audience to picture a judgement happening where there is only code, and it weakens
the security point later: a decision sounds reviewable, a hard-coded rule does not.

What actually happens when a tool request comes back is a sequence of rules, each
written by someone before the agent ever ran:

- **A schema check.** Is this a tool name that was offered, and do the arguments
  match the declared input schema? A mismatch is rejected, and the error goes back
  to the model as text.
- **A permission check.** Is this tool allowed at all, in this session, for this
  directory, with these arguments? An approval prompt, an allow-list entry and a
  sandbox rule are all conditions written in advance.
- **An execution.** The process is started and its output is captured.
- **A loop condition.** Was a tool called? Has an iteration or token ceiling been
  reached? Was this error classified as terminal?

Every one of those is a branch in code. Two consequences worth a slide line:

- **The rules were written earlier, by a person.** Whoever configured the harness
  wrote the policy, and the agent cannot renegotiate it. That is why the security
  section can talk about configured permissions instead of intentions.
- **Nothing here is a judgement at runtime.** The only thing being weighed while
  the loop runs is what the model asks for next. The harness only enforces.

**On one specification, one correction.** Tool calls are not standardised across
providers. Each provider has its own envelope for how a call is requested and
returned. The MCP (Model Context Protocol) side *is* standardised: a server reports
tools through `tools/list`, each with a name and an `inputSchema` written in JSON
Schema. The harness translates between the two. So a model is trained on *a*
format, one provider's, and the harness maps the MCP schema onto it. Say
"structured", not "standardised", about what the model learned. This is also why
one model works with many harnesses: the harness does the translating.

**Suggested slide line.** Two sentences, which keep slides 1 and 2 from fighting:
*The model is trained to ask for tools in a structured way. The harness is what
checks the request against rules someone wrote, runs it, and calls the model again.*

### Slides 4 and 8 are correct: tool definitions go in, with descriptions

No finding here. Both slides describe how harnesses generally work, and they describe
it correctly:

- the tool definitions are part of the request the harness sends,
- each one carries a name, a **description** written in prose, and an input schema,
- the model chooses by reading the description, against the user's text.

A model cannot reason about a tool it cannot see. Take the description out and the
model has no basis for picking anything. That is why the description is the real
interface: a well-written one gets used, a vague one gets ignored, and a hostile one
gets abused.

An earlier version of this review claimed the definitions arrive only on request,
based on one harness that defers part of its catalogue. That was a reading of a
single implementation's optimisation, not of how the mechanism works. It is
corrected here and should not reach a slide.

**What to keep, if anything.** One implementation detail can carry a slide if you
want it: a harness *may* defer part of its catalogue, listing names first and sending
schemas when something asks. It saves tokens on every turn and it costs a round trip.
Which shape a harness chose is an implementation choice, not part of the model, and
it changes nothing about the loop. Mention it as an aside at most.

### A shell script is the wrong vehicle for reaching a tool

**Slide 5** says the model *"asks to write a bash script to call the MCP server's
`get_preprint` function for every listed pre-print"*, and that the harness runs it.

The correction is about what a script is for, not about impossibility. A shell script
holds no MCP client, so it cannot simply call the tool. It could reach an HTTP
interface with `curl`, or use a client installed on the system, but that path needs
the connection details, is slower, and skips every check the harness makes — including
the schema validation and the permission rule. No well-behaved agent goes around the
harness to reach a tool the harness already holds open.

The general shape to use instead:

- **Bulk work is several tool calls in one turn.** Independent calls go out together
  because none of them needs another's result. No script involved.
- **Shell work is local bookkeeping.** A shell tool runs `grep` or a short script over
  files already on disk. Real capability, still your shell, still your permissions.
- **A shell speaks to programs and files. A connector speaks to a service.** They are
  separate channels, and a slide that blurs them teaches the wrong mental model.

Replace the bash-calls-MCP beat with the parallel calls. They are visual, they are true
of harnesses in general, and they explain why a turn can be slow without being stuck.

The detail behind all of this, section by section, plus a worked example of the
validation and the translation with real validator messages, is in
[how-a-tool-call-actually-works.md](how-a-tool-call-actually-works.md).

### The keychain is exposed in practice, by the click

**Slide 10** says *"your login-keychain is exposed to your agent => your password can
be written in the transcript"*. The conclusion is right and the reasoning on the slide
is wrong in a way that matters, because the correct reasoning is the security lesson.

The mechanism, precisely: the login keychain is unlocked at login, and access is
decided **per item**, by an access control list naming trusted applications. A process
started from a terminal inherits trust for whatever that terminal was already granted.
Anything else raises a GUI prompt, and an agent cannot click it.

Which means the danger is not the prompt. **The danger is that a person clicks it.**
An agent looping toward a goal, blocked on a modal, produces a very ordinary human
reaction: approve, so the work can continue. Most people do not read which item was
requested, and at speed the dialog is one keystroke away from reflex. So:

- **The prompt is not a control when it fires inside a loop.** A control has to survive
  someone wanting to get past it, and here the person very much does.
- **Approving once can be approving for good.** Trust granted to the calling application
  persists, so a later run does not ask again. The single click hardens into standing
  access.
- **The transcript is then the smaller problem.** Whatever the credential unlocks
  becomes reachable in every subsequent turn, not just the one where it was printed.

**The advice to put on the slide, which is better than the warning.** Do not rely on
the user reading a dialog. Configure the environment so the only credentials the agent
can reach are the ones a person deliberately created for it:

- **A dedicated account or identity for the agent**, not a shared personal one. A
  separate GitHub account with its own SSH key or fine-grained token, scoped to the
  repositories it needs.
- **A separate keychain for agent secrets**, unlocked only in the session where the
  agent runs, holding only the keys that session needs — for example the provider token
  for the model itself.
- **Nothing in that keychain that a human also uses.** The point of a separate store is
  that approving access to it grants nothing else.
- **Credential injection where the harness supports it**, so the secret is used by a
  helper and never enters the agent's environment at all. That is a stronger version of
  the same idea: the agent gets the capability, not the secret.

Two further statements that are true and land harder than "the keychain is exposed":

- **`ssh-agent` lets an agent use your keys without ever learning the passphrase.** The
  signature happens in the agent; the secret never enters the conversation, and the
  capability is granted for the whole session.
- **The clipboard needs no permission at all.** `pbpaste` returns whatever was copied
  last, including a password copied out of a password manager.

The underlying point survives and should be stated plainly: anything a tool *prints*
enters the transcript and leaves for the provider. But the sharper point is that the
transcript is the visible leak; the invisible one is a credential that was approved
once and stays reachable afterwards.

## Sharpenings, slide by slide

### Slide 1 — prove it with an actual tool call

A model has no clock, no filesystem and no network. A one-line demonstration makes
slide 1 an observation instead of an assertion: the model asks a tool what day it is,
or what files are in a directory. If you use the recorded run, its fourth call is
`date +%F %A` (`#4`), which is exactly this point.

### Slide 3 — show the raw JSON here, not later

One unformatted tool request does more than a bulleted list of what the harness
adds. It is also the slide where "this is the whole trick" lands.

### Slide 6 — name the real stop conditions

"At some point the LLM decides to finish" is one of three, and only one:

- the model returns a turn with no tool call (the normal stop),
- the harness hits an iteration ceiling,
- the harness treats an error as terminal and stops.

The third one happened in the run, on a missing mail permission (`#31`).

### Slide 7 — fill the gap with what reasoning actually costs

The reasoning content you marked as needed:

- It is trained, typically by reinforcement on tasks with checkable answers, plus
  distillation from longer worked examples.
- It is generated *before* the answer and billed as output tokens, so it costs
  money and latency.
- The trace is text the model produced. It is not a log of computation, it can be
  reconstructed after the fact, and several providers do not return the raw trace
  to the caller at all.
- Therefore: audit actions, not thoughts. A convincing trace is not evidence that
  the reasoning happened.

#### Is there a strong correlation between thinking level and token usage?

Two different correlations, and only one of them is strong. Keep them apart on the
slide, because mixing them is how people end up paying more for worse answers.

**Cost: strong, and close to mechanical.** A higher thinking level means the model is
allowed to generate more reasoning tokens before answering. Those tokens are billed at
the output-token rate and occupy the context window, whether or not the provider shows
them to you. So cost rises roughly with the thinking budget, and it rises on *every
turn* of an agent loop, not once per task. In a loop of twenty turns, reasoning is the
multiplier on the whole thing.

**Quality: weak, and saturating.** Benchmarks on test-time compute show accuracy
climbing fast at small budgets, then flattening, then turning down. The published
finding is called overthinking: beyond some budget, extra reasoning is associated with
*abandoning* a correct answer that the model had already reached, and with longer,
less decisive output. Judge the setting on measured *output tokens per completed task*
at the effort level you will actually ship, never on answer length or on a feeling of
thoroughness.

What this means for an agent, concretely:

- **Per-turn thinking compounds.** A 2× reasoning budget on a 20-turn loop is not a 2×
  bill, it is a 2× bill on every turn, plus more context to carry between turns.
- **The best setting is task-shaped, not maximised.** A file rename does not need the
  same budget as a debugging session. A harness that lets you set it per task, or that
  routes by task difficulty, beats one fixed high setting.
- **More thinking can make a loop worse.** A model that second-guesses itself produces
  more turns, more tool calls and more chances to act on something it should have left
  alone. Cost and risk move together here.
- **Hidden reasoning is still paid for.** Several providers return a summary or nothing
  while billing every token. You cannot audit what you did not receive, which is the
  same conclusion as the bullet above: audit actions, not thoughts.

**The line for the slide.** *Thinking is a dial on cost that is only loosely tied to
quality. Turn it up per task, not by default.*

### Slide 8 — three different things, one word

The slide collapses three distinct things into one category. They differ in what they
cost and what they grant:

| Thing | What it is | What it costs | What it grants |
|---|---|---|---|
| Tool | one callable function with a schema | schema tokens in the context | one capability |
| Connector, or MCP server | a separate process or service exposing tools | one connection per server, plus the schemas of the tools it offers | whatever that server can reach |
| Skill | instructions loaded on demand | tokens only while relevant | no capability, only know-how |

A fourth thing is often folded in here too: a plain local tool. It differs from a
connector only in where it runs, not in what the model sees.

"The more, the better: not" is a fragment. Rewrite as a rule: *every definition you
send costs tokens on every turn, so send what the task needs.* A useful second half:
a skill costs nothing until it is loaded; a permanently connected server costs its
tool definitions on every single call.

### Slide 9 — what runs where

The content you marked as needed. The audience needs this because slide 10's claims
only hold in one of the four columns:

| Where | What runs there | Whose permissions |
|---|---|---|
| The provider | the model and its reasoning | the account holder's, under the provider's terms |
| Local, your login | the harness: loop, approvals, file and shell tools | yours, inherited from the app that started it |
| Local, child processes | bash, python, MCP servers started as subprocesses | yours again, inherited from the harness |
| Remote | MCP servers and APIs reached over the network | the credential you handed them |

Two consequences worth one line each. A sandbox has to wrap the child processes,
or it guards only the model and not the commands. And a harness that runs on
someone else's server — as the recorded digest did — cannot see your laptop at all.

### Slide 10 — lead with the sentence that has no counterargument

"What the user can do, an agent can do" is true and is the strongest line in the
deck. Put it first, then the specifics. Also: "regressed" reads as a typo for
replaced or corrupted.

### Slide 11 — order containment by strength, not by category

Least to most effective, roughly: a separate user account, a container, a virtual
machine, and a kernel sandbox. Then the honest caveat: each one is only as good as
the egress rule attached to it. A perfect file sandbox with open network access
still loses your data.

On Strands Box: it is real and your description holds. Kernel-enforced through the
macOS Seatbelt mechanism, Apple silicon and Linux only, written in Rust, with
credential injection that keeps secrets out of the agent's reach. That last feature
answers slide 10 directly, which makes it a better ending than a product mention.

One caution on the ordering. Containment is the expensive answer, and it is the wrong
first answer for most of this audience. Scoping credentials — the gap above — costs an
afternoon and removes most of the damage a container is there to prevent. Present
containment as the answer when the agent must touch untrusted material, not as the
answer to every risk.

## Gaps the audience will notice

### The question the title promises is never asked out loud

*When is an LLM agentic?* The deck implies an answer across slides 2 and 3 and never
states one. Next to the autonomy ladder, one sentence: a model becomes agentic when
a harness lets it loop on its own output and act through tools without asking
between steps.

### Nobody is in the loop in your example, and the deck never says so

The digest ran from a schedule, unattended, with approvals off. That is the most
security-relevant fact about the whole demonstration and it stays hidden until
slide 10. Say it on slide 3: the harness had nobody to ask, so every rule was fixed
before the run started.

### Failure handling as a loop behaviour

An error came back as text and the model adapted, reporting it downstream instead
of retrying (`#31`). That belongs in slide 5 or 6, not in the security section,
because it shows what the loop does when a step fails.

### Context as a budget

Every tool result is appended to the message list, and reasoning tokens occupy the
window as well. A long loop fills it, and older content gets summarised or dropped.
This is the mechanical reason slide 8's advice matters, and it is currently missing.

### The bill belongs to the loop, not to the prompt

Worth one line on slide 7 if cost matters to the audience. Two agents given an
identical prompt can differ by an order of magnitude in cost, because the bill is
turns multiplied by context carried, plus reasoning budget, plus output. Nothing in the
prompt tells you which of the two you will get. So the useful metric is output tokens
per completed task, measured, rather than tokens per request.

### Verification

A science audience will ask how you know the digest is correct. The model cannot
check its own output, and nothing in the loop verifies a claim against a source.
One line: the agent produced output, not a verified result.

### Nothing in the deck says how to hand an agent a credential at all

The deck says the agent runs as you and reaches what you can reach. It never says what
to do instead of that, and "run it in a VM" is too large a step for someone who only
wants the nightly digest to read one mailbox.

One slide, placed just before the containment slide, covers the gap and is the advice
people will actually apply:

- **Give the agent its own identity.** A separate account for the machine task, or at
  minimum a separate account for each external service it uses. A dedicated GitHub
  machine account with a fine-grained token on two repositories is a smaller blast
  radius than your personal account with the keychain attached.
- **Give it its own secret store.** A keychain of its own, unlocked for the session and
  holding only the provider key. Nothing a human also uses goes in there, so approving
  access to it grants nothing else.
- **Scope to the task, and expire.** A token that reads one mailbox and cannot send. A
  key valid for the week of the workshop. Whatever is compromised then has a shelf
  life and a narrow reach.
- **Prefer injection over exposure where the harness offers it.** The agent should get
  the capability, not the secret.

The rule to put on the slide: *the agent should be able to reach nothing that a person
did not create specifically for it.* That single sentence does more than the whole
containment slide, and it is available today without a VM.

### Slide 11 ends on a tool, not a statement

Slide 11 closes on a product name. Close on a rule instead, and let the product be an
example of it: *the agent gets an identity of its own, a secret store of its own, and
nothing that belongs to you.* Then the containment slide is what you do when even that
is not enough, instead of the only thing you have.

## Small fixes

- Slide 2: *"It is a concept and brought into implementation"* does not parse.
  Suggested: *the loop is a concept; the harness is the implementation you run.*
- Slide 6: the artifact in the run is one HTML file written by a file tool
  (`#34`), and the digest entries went into a database through a connector, not the
  filesystem. "A Markdown file and the bash script" describes a different run.
- Pick one spelling of preprints and use it everywhere.
- "The LLM decides" appears throughout. Where the evidence is a tool request, say
  *the model requested*; it is more precise and it keeps the causal claim honest.
- The same applies to the harness. It enforces rules, it does not weigh anything.
  Where the storyline says it decides, say it checks or enforces.

## Appendix: where each claim comes from

Most findings are about how harnesses work in general and need no source. Where a
claim is about the recorded run, it is listed here with its call number from
`session-technical-log-google_scholoar_digest.md`. Use these as evidence for a
slide, not as the definition of the mechanism.

| Call | Tool | What it did |
|---|---|---|
| `#1`–`#3` | tool search | pulled in schemas for tools listed by name only — one harness's optimisation, not a general rule |
| `#4` | bash | `date +%F %A` — the model has no clock |
| `#9`–`#15` | mail | seven threads read in one turn |
| `#16`, `#17` | bash | local grep and python over JSON files, for counts and duplicates |
| `#18`–`#20` | preprint search, web search | three searches in one turn |
| `#21` | preprint fetch | one paper, by identifier, including its abstract |
| `#31` | mail | rejected for a missing permission, reported, not retried |
| `#32`, `#33` | database | thirteen entries written in one batch, then a notes update |
| `#34` | file write | the HTML digest |
