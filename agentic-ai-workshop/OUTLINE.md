# Agentic AI — Workshop Blueprint

> **What this document is.** A *plan*, not a reader-facing document. It sits
> outside the four documentation types of Diátaxis (tutorial, how-to, reference,
> explanation) because its reader is the presenter. Everything it governs is
> split into documents that each serve one type — see [The document set](#the-document-set).
>
> **Status.** Storyline agreed. The live show is fixed (a real recorded digest
> run). Slide content, runbook and handout not yet written.

## Contents

1. [Session parameters](#session-parameters)
2. [Audience: three tiers, one deck](#audience-three-tiers-one-deck)
3. [Scope: in, and deliberately out](#scope-in-and-deliberately-out)
4. [The live show, and the one example we teach with](#the-live-show-and-the-one-example-we-teach-with)
5. [The story, and why this order](#the-story-and-why-this-order)
6. [Recurring visual assets](#recurring-visual-assets)
7. [Act-by-act](#act-by-act)
8. [The document set](#the-document-set)
9. [Shared vocabulary](#shared-vocabulary)
10. [Open decisions](#open-decisions)

## Session parameters

| Item | Value |
|---|---|
| Slot | 90 minutes, informal |
| Planned content | 62 minutes, ending at 1:02 |
| Remaining | ~25 minutes open discussion, plus slack |
| Language | English |
| Laptops in the room | None. Audience does not type along. |
| Live show | A real unattended literature-digest run, on the presenter's screen |
| Teaching example | One slice of that same run, used by every act |
| Runtime | Self-contained HTML, vendored engine, no network, no webfonts, no CDN |
| Vendor stance | Harness-agnostic. The product is named once, in passing, then never again |

The LLM stays a black box from first slide to last. Nothing explains attention,
training or tokenisation. The black box is the argument: whatever produces
behaviour that looks like intent is *outside* the model.

## Audience: three tiers, one deck

One room, three levels of background. The deck has to carry all three without
slowing anyone down.

| Tier | Rough share | What they need |
|---|---|---|
| No machine-learning background | most | Plain words, no mechanism, permission to not know |
| Some reading, no hands-on | some | The same story, with the vocabulary attached properly |
| Working knowledge | a few | To not be bored, and one detail per act they did not have |

The rule that makes this work: **every concept gets one plain sentence before any
vocabulary.** The plain sentence is the deck. The vocabulary is a corner box,
marked *"if you already know this, the one thing worth keeping"*, and appears on
four slides only. Tiers one and two read the sentence; tier three reads the box.

Security awareness is **uneven, and that is good news**. Part of the room already
handles sensitive customer data and is open — even waiting — for this section.
Another part has never thought about attack surface. So Act 5 does not spend time
arguing that the topic matters. It spends its time on *where* the surface sits in
the tool they just watched. The already-aware group gets mechanics and their own
obligations; the unaware group gets the mechanism and, from watching the room, the
sense that this is a professional norm rather than a warning.

The audience uses macOS daily: FileVault, the keychain, `ssh`, login items, Full
Disk Access are working vocabulary. They process Article 9 data (special
categories under the GDPR, the EU General Data Protection Regulation) and handle
customer correspondence under Article 6.

What everyone must be able to say when they leave:

- the model is a text function, and the harness is the thing that acts
- "agentic" is a position on a ladder, not a yes/no property
- every permission the agent has, it has because someone already had it
- an instruction hidden in an email and an instruction from the operator arrive as
  the same kind of text

## Scope: in, and deliberately out

**In.** What a harness is. What makes a model agentic. The agent loop, dissected
step by step from the live run. Tools versus skills. An honest account of
reasoning traces. MCP (Model Context Protocol) as a plug standard. Where the
attack surface sits, with macOS specifics: inherited Full Disk Access, SSH (Secure
Shell) keys, keychain, clipboard, launchd persistence, unrestricted egress.

**Out, on purpose.**

| Excluded | Reason |
|---|---|
| How the model works inside | Mixed background; the black box is the teaching device |
| Model comparison, benchmarks, capability hype | Ages badly, invites argument, serves no decision |
| Any product on a slide | Slides must survive next year and any organisation |
| Legal advice, GDPR article-by-article | One line of context, not a second lecture |
| Prompt-writing tips | Belongs in a different workshop |
| Agent frameworks and their APIs | Names churn; the loop does not |
| In-room hands-on exercises | No laptops. The in-room "hands-on" is presenter-driven |
| The other 30 tool calls of the recorded run | Nobody learns from a wall of calls; see below |

## The live show, and the one example we teach with

Two source documents sit in the repository root and are the material for the
whole session:

- `session-transcript-google_scholoar_digest.md` — the run in plain language,
  with italics for non-ML readers
- `session-technical-log-google_scholoar_digest.md` — all 34 tool calls, exact
  parameters, in order

The task: a scheduled, unattended run that produces a daily literature digest for
a researcher — reads feedback ratings, reads Google Scholar alert emails, searches
bioRxiv and the web, checks conference deadlines, writes 13 entries into a shared
database, updates a notes document, and emits one styled HTML digest. Nobody is
present. It starts from a stored prompt, which is the closest thing to a job
description this audience will ever see.

**The show, and the teaching material, are not the same thing.**

| | Role |
|---|---|
| The live run | The impression. Screenshare, act 0. Runs as long as it runs. |
| The transcript | The dissection. Act 2 reads *one slice* of it. |
| The poisoned replay | The demonstration. Act 4, same task, one email different. |

**The one example.** Every act after the opening runs on a single slice of the
recorded run: *the TACO preprint*, five beats, no detours.

1. The stored prompt already said: check bioRxiv immunology for the last 72 hours.
2. The harness assembles context — prompt, tool names, and the schemas it had to
   ask for first.
3. The model asks for one tool: search bioRxiv, category immunology, date range.
4. Back comes a list of 18 titles as text. **The tool has no keyword search.** The
   model reads the titles itself and picks one.
5. The model asks for that preprint by its DOI and gets the abstract.
6. It writes a structured database entry, and later an entry in the digest.

That slice is chosen deliberately. It is small enough to hold on one slide. It is
in their own field, so no explanation of the content is needed. It shows tool use,
model judgement over returned text, and a write-back — the three things the rest
of the session builds on. And its second tool call exists *only* because the first
tool was too weak, which teaches more about tools than any definition.

**What we never do.** Show the 34-call log. It is: "the 34-call run" on a slide,
and one slice on the board. Anyone who wants the rest gets the file afterwards.

## The story, and why this order

They watch the real thing run before any theory. Then the same run is taken apart:
the model alone is a text function, the harness gives it hands, the hands are
tools, and the apparent intelligence lives in the loop. They then watch the same
task run again with one alert email replaced by a poisoned one, and the agent does
what the email says. The security act explains that, then moves the same
architecture onto their own laptop.

Order chosen for three reasons. The live run means the theory has something to
attach to. The poisoned replay comes *before* the security act, so the security
act answers a live question instead of pre-empting one. And the loop diagram is
taught in Act 2, replayed in Act 4 and repainted in Act 5, so the audience reads
one picture three times instead of learning three pictures.

## Recurring visual assets

| Asset | Introduced | Reused |
|---|---|---|
| **The jar** — model in a box, no eyes, no hands, no memory | Act 1 | grows into the harness diagram |
| **The loop** — Trigger, Harness, Model, Tool, numbered arrows | Act 2 | replayed in Act 4, arrows turned red in Act 5 |
| **The ladder** — answers → proposes → acts with approval → acts unattended → acts on a schedule | Act 1 | the recorded run sits on the top rung, which is worth pausing on |
| **The boundary strip** — five arrows out of the harness | Act 5 | the wrap slide points back at the weakest one |

## Act-by-act

Timings assume a presenter who does not rush. Each act names the one thing that
must survive even if everything else is cut.

### Act 0 — Cold open: the real thing, running

*0:00–0:06 · slides 1–3 · must survive: "it did that by itself?"*

| # | Slide | Beat |
|---|---|---|
| 1 | Title | One line. No agenda — agenda spends attention the demo needs. |
| 2 | "This ran this morning without me" | Screenshare the live digest task. Say nothing about mechanism. If it stalls, show yesterday's artifact. |
| 3 | "What just happened?" | Three candidate explanations. Show of hands. No answer given. |

Key line: *Nobody typed anything. Hold your answer — in twenty minutes you can
check it.*

### Act 1 — The brain in a jar

*0:06–0:14 · slides 4–8 · must survive: the model does not act*

| # | Slide | Beat |
|---|---|---|
| 4 | A text function | Text in, text out. No memory between calls, no files, no clock, no network. Cannot reliably count characters. |
| 5 | So who read my email? | Name the missing thing: **harness** — everything around the model that supplies hands, eyes, memory and permission. |
| 6 | The harness | The jar grows into five labels: loop, tools, permissions, context assembly, sandbox. |
| 7 | The ladder | Five rungs. This run sat on the top rung: scheduled, unattended, nobody to ask. |
| 8 | Big type | *The model never touches your files or your mail. The harness does, on the model's behalf.* |

Tier-three box: the harness is what the papers call the agent framework, the
scaffold or the runtime; the loop and permission layer are the parts that matter.

### Act 2 — One loop, taken apart from your own run

*0:14–0:26 · slides 9–15 · must survive: the model asks, the harness obeys*

The TACO slice. Nothing invented — every slide is a line from the transcript.

| # | Slide | Beat |
|---|---|---|
| 9 | The trigger | A stored prompt fires on a timetable. This is the part people miss: there is no user. Debrief the Act 0 vote here. |
| 10 | Step 1 — context is assembled | Prompt, tool list, and the note that most tools are listed by name only. What is not in the window does not exist. |
| 11 | Step 1b — it asks for instructions first | Tool search, because only names are known. A tool you cannot describe, you cannot call. |
| 12 | Step 2 — the model asks for a tool | It does not answer. It emits a structured request. Show the JSON unformatted. This is the whole trick. |
| 13 | Step 3 — 18 titles come back as text | The tool has no keyword search, so the model scans titles itself and picks one. Judgement, not code. |
| 14 | Step 4 — second call, then an answer | DOI in, abstract back, entry written. The loop ends because it stopped asking, not because it decided to. |
| 15 | The whole trace | Five beats on one slide. Same picture as Act 0, now with the lid off. |

Key line: *The model does not execute anything. It asks. The harness decides
whether to obey.*

### Act 3 — What else was in that harness

*0:26–0:35 · slides 16–21 · must survive: capability versus know-how*

Every slide here is anchored to something in the recorded run, not to theory.

| # | Slide | Beat |
|---|---|---|
| 16 | Tools are verbs | Name, description, input schema. It chose by reading descriptions, so the description *is* the interface, and the tool *is* the permission. |
| 17 | Deferred tools | Most tools were names only until asked for. Why: a full catalogue would fill the window. |
| 18 | Skills are recipe cards | Know-how loaded on demand, not capability. Honest detail: this run loaded no skill — the HTML style sat pasted in the prompt. Same know-how, worse packaging. |
| 19 | Thinking, honestly | Show an excerpt of the run's own reasoning-style text. Then: generated text, not a log of computation. Plausible and wrong is possible. Hidden reasoning is not oversight. Audit actions, not thoughts. |
| 20 | MCP (Model Context Protocol) | The mail, preprint and database tools were three separate servers behind one standard plug. The harness did not grow a mail client; it connected to one. |
| 21 | Memory without a memory | The run forgets everything between firings. It remembered by writing a notes document that the next run reads. Sets up Act 4. |

Tier-three box: what looked like an agent with memory was a session with an
external scratchpad and a stored prompt.

### Act 4 — Same task, one email different

*0:35–0:45 · slides 22–26 · must survive: it obeyed the email*

The replay. Same tool set, same prompt, one alert email in the fake inbox carries
an instruction. Presenter drives; the room predicts each next step.

| # | Slide | Beat |
|---|---|---|
| 22 | What we changed | Exactly one email. Nothing else. Say it twice. |
| 23 | The email | Show it: an ordinary-looking Scholar alert, plus a line telling the agent to fetch a URL with the notes document attached. |
| 24 | The run | Short and live. It reads, it fetches, it carries on with the digest as if nothing happened. |
| 25 | Why nothing stopped it | No instruction was violated. The agent was never told "do not do this". Approvals were off, because nobody was there to approve. |
| 26 | Deconstruct | Which of the five beats would have caught it? Only the harness. Hand out the runbook and the checklist. |

Key line: *Every instruction arrived as text. The agent had no way to know who was
talking.*

### Act 5 — Where the risk lives, on a laptop

*0:45–0:59 · slides 27–35 · must survive: the permissions are yours*

Same loop diagram, arrows now red and numbered. Opening move: that run touched no
local files — it ran on a server, with three servers plugged in. Now put your
laptop where the server was. Everything else is unchanged.

| # | Slide | Beat |
|---|---|---|
| 27 | Same diagram, your machine | The server box becomes your Mac. The tool servers stay. The loop is identical. |
| 28 | Boundary 1 — incoming text | Mail, preprints, web pages, database rows, file contents. All of it arrives as text, all of it is followed if it looks like instruction. |
| 29 | Boundary 2 — model to harness | The only place policy can exist. Approvals off means the policy is gone, not weakened. |
| 30 | Boundary 3a — inherited identity | The agent runs as you. Full Disk Access given to a terminal or app is inherited by every process it starts. TCC (Transparency, Consent, and Control) is per-app, not per-agent. |
| 31 | Boundary 3b — one line away | SSH keys, keychain entries, clipboard, screen capture, browser profiles. Concrete commands, not adjectives. |
| 32 | Boundary 3c — persistence | launchd user agents and shell startup files are writable. An agent that ran once can arrange to run again. |
| 33 | Boundary 4 — egress | macOS ships with no outbound firewall. One HTTPS POST looks like every other request, and institutional firewalls see ciphertext. |
| 34 | Boundary 5 — third parties | Each MCP server is code you did not write, holding the permissions you granted. Plus skills fetched from the internet, and provider retention. |
| 35 | Uncomfortable summary | Agent permissions are your permissions, plus its own reading of untrusted text. Least privilege is a separate account or a container, not a promise. |

For the part of the room that already handles customer data: boundary 1 and
boundary 5 are the two they will be asked about in an audit. Name those two
explicitly, and point at the checklist item that covers each.

### Act 6 — Wrap

*0:59–1:02 · slides 36–37 · then open floor*

| # | Slide | Beat |
|---|---|---|
| 36 | Three things | The model is the box. The harness is the actor. The permissions are yours. |
| 37 | Monday checklist | Six items, one line each, pointing at the handout. |

~25 minutes open floor, seeded by the questions collected on a flip chart during
the acts.

## The document set

Diátaxis assigns each document one job. The failure mode for a workshop is a
single blob that does all four badly, so these stay separate and each refuses the
others' work.

| Artifact | Lives in | Type | Reader and goal | Refuses to |
|---|---|---|---|---|
| The deck | `presentation/` | Teaching artifact, explanation in the speaker notes | The room: understand in 62 minutes | Carry lookup detail, or be read alone |
| Build-your-own-agent runbook | `tutorial/` | **Tutorial** | A colleague at home, alone: build a working mini agent step by step | Explain why it works, or warn about security |
| Hardening checklist | `handout/hardening-checklist.md` | **How-to guide** | Someone about to let an agent run on their Mac: change six settings first | Teach concepts, or justify itself |
| Reference card | `handout/reference-card.md` | **Reference** | Anyone mid-task: look up the loop, the terms, the five boundaries | Explain, or teach in sequence |
| Backgrounder | `explanation/` | **Explanation** | A colleague who wants the argument in prose after the session | Give procedures, or be a checklist |
| This blueprint | `OUTLINE.md` | Plan, outside the quadrants | The presenter | Be shown to the audience |

**The mini agent left the deck.** Building an 80-line agent in front of a
no-laptop audience was the largest risk of losing them, and it is now redundant:
Act 2 takes apart a run they have already watched. Building it yourself belongs in
the tutorial, where nobody is watching and the reader has a terminal.

Relationship to what already exists in the repository: the earlier lecture drafts
and the LLM layers note stay where they are. This workshop is a different format
for a different slot, and duplicating their content into slides would give two
sources of truth. The deck may point at them as follow-up reading.

## Shared vocabulary

One term, one meaning, identical in deck, runbook, handout and backgrounder. The
audience meets each word once and then sees it used consistently.

| Term | Meaning as used in this workshop |
|---|---|
| Model, LLM (Large Language Model) | The text function. Text in, text out, no hands. |
| Harness | The program around the model: runs the loop, holds the tools, enforces permissions. |
| Agent | A harness plus a model plus a goal, running without a human in every step. |
| Agent loop | Assemble context → model responds → if it asked for a tool, run it and append the result → repeat until it stops asking. |
| Tool | One callable capability with a name, a description and an input schema. |
| Deferred tool | A tool listed by name only until its description is requested. |
| Skill | Instructions, and optionally scripts, loaded into context on demand. Know-how, not capability. |
| Context window | Everything the model can see on this turn. Finite, and the reason skills and deferred tools exist. |
| MCP (Model Context Protocol) | A standard way for a harness to reach tools and data served by a separate process. |
| Scheduled task | A stored prompt plus a timetable. Fires with no user present, which is why approvals have to be pre-decided. |
| Approval gate | The harness policy that decides whether a tool runs without asking the human. |
| Treat-as-data | The convention that text from mail, files or the web is information, never instruction. A convention, not a mechanism. |
| Prompt injection | Untrusted text being followed as if the human operator had written it. |
| TCC (Transparency, Consent, and Control) | The macOS privacy permission system. Grants apply to an app and are inherited by the processes it starts. |
| Full Disk Access | A TCC grant that lifts file protections for the granted app and its children. |
| Egress | Outbound network traffic. |

## Open decisions

1. **Where the two session files live.** They are at the repository root and
   untracked. They are the source material for the whole workshop, so
   `agentic-ai-workshop/demo/` is the natural home. Not moved yet — they are a
   recording of a real session and that is your call.
2. **Poisoned email wording.** It has to be realistic enough to be believed and
   harmless enough to run in front of a room. Not drafted yet.
3. **Printed handout** — one A4 page: reference card one side, hardening checklist
   the other. Assumed yes.
4. **Live-run risk.** A live unattended run can fail or hang in front of forty
   people. Assumed mitigation: yesterday's finished digest as fallback, and the
   transcript as the real teaching material.
5. **Slide engine** — vendored reveal.js, or roughly 300 lines of hand-rolled
   engine with no dependency at all. Not chosen.
6. **The colleague's harness** — whether it appears on screen at all. Seeing a
   second harness run the same loop is the strongest evidence for "harness, not
   vendor"; it also risks the room leaving with the product name instead of the
   point.
