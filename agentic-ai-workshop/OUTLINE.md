# Agentic AI — Workshop Blueprint

> **What this document is.** A plan, not a reader-facing document. Its reader is
> the presenter, so it sits outside the four documentation types of Diátaxis
> (tutorial, how-to, reference, explanation). Everything it governs is split into
> documents that each serve one type — see
> [Deliverable documents and their Diátaxis types](#deliverable-documents-and-their-diátaxis-types).
>
> **Status.** Storyline agreed. The live show is fixed: a real recorded digest run.
> Slide content, replay, runbook and handout are not yet written.

## Table of contents

1. [Session parameters](#session-parameters)
2. [Audience and their background levels](#audience-and-their-background-levels)
3. [Topics covered and topics excluded](#topics-covered-and-topics-excluded)
4. [Source material: the recorded digest run](#source-material-the-recorded-digest-run)
5. [The teaching example: five beats from the recorded run](#the-teaching-example-five-beats-from-the-recorded-run)
6. [The narrative order](#the-narrative-order)
7. [Diagrams reused across acts](#diagrams-reused-across-acts)
8. [Act-by-act slide plan](#act-by-act-slide-plan)
9. [Deliverable documents and their Diátaxis types](#deliverable-documents-and-their-diátaxis-types)
10. [Term definitions used in every deliverable](#term-definitions-used-in-every-deliverable)
11. [Open decisions for the presenter](#open-decisions-for-the-presenter)

## Session parameters

| Item | Value |
|---|---|
| Slot | 90 minutes, informal |
| Planned content | 62 minutes, ending at 1:02 |
| Remaining | ~25 minutes open discussion, plus slack |
| Language | English |
| Laptops in the room | None. The audience does not type along. |
| Live show | A real unattended literature-digest run, on the presenter's screen |
| Teaching example | One slice of that same run, used by every act |
| Runtime | Self-contained HTML, vendored engine, no network, no webfonts, no CDN |
| Vendor stance | Harness-agnostic. The product is named once, in passing, then never again |

The model stays a black box from first slide to last. Nothing explains attention,
training or tokenisation. The black box is the argument: whatever produces
behaviour that looks like intent is *outside* the model.

## Audience and their background levels

### Machine-learning background: three tiers in one room

The deck has to carry all three without slowing anyone down.

| Tier | Rough share | What they need from the deck |
|---|---|---|
| No machine-learning background | most | Plain words, no mechanism, permission to not know |
| Some reading, no hands-on | some | The same story, with the vocabulary attached properly |
| Working knowledge | a few | To not be bored, and one detail per act they did not have |

The rule that makes this work: **every concept gets one plain sentence before any
vocabulary.** The plain sentence is the slide. The extra detail sits in a corner
box marked *"if you already know this, the one thing worth keeping"*, and appears
on four slides only. Tiers one and two read the sentence; tier three reads the box.

### Security awareness: uneven, and that helps

Part of the room already handles sensitive customer data and is open — even
waiting — for this section. Another part has never thought about attack surface.
So Act 5 does not spend time arguing that the topic matters. It spends its time on
*where* the surface sits in the tool they just watched. The already-aware group
gets mechanics and their own obligations; the unaware group gets the mechanism and,
from watching the room, the sense that this is a professional norm rather than a
warning.

### What the audience already knows from daily use

macOS: FileVault, the keychain, `ssh`, login items, Full Disk Access. These are
working vocabulary and the security act uses them without a detour. They process
Article 9 data (special categories under the GDPR, the EU General Data Protection
Regulation) and handle customer correspondence under Article 6.

### What everyone should be able to say at the end

- the model is a text function, and the harness is the thing that acts
- "agentic" is a position on a ladder, not a yes/no property
- every permission the agent has, it has because someone already had it
- an instruction hidden in an email and an instruction from the operator arrive as
  the same kind of text

## Topics covered and topics excluded

### Topics the session covers

What a harness is. What makes a model agentic. The agent loop, dissected step by
step from the live run. Tools versus deferred tools. Skills. An honest account of
reasoning traces. MCP (Model Context Protocol) as a plug standard. Memory as an
external note. Where the attack surface sits, with macOS specifics: inherited Full
Disk Access, SSH (Secure Shell) keys, keychain, clipboard, launchd persistence,
unrestricted egress.

### Topics excluded, and why

| Excluded | Reason |
|---|---|
| How the model works inside | Mixed background; the black box is the teaching device |
| Model comparison, benchmarks, capability hype | Ages badly, invites argument, serves no decision |
| Any product on a slide | Slides must survive next year and any organisation |
| Legal advice, GDPR article-by-article | One line of context, not a second lecture |
| Prompt-writing tips | Belongs in a different workshop |
| Agent frameworks and their APIs | Names churn; the loop does not |
| In-room hands-on exercises | No laptops. The in-room "hands-on" is presenter-driven |
| The other 29 calls of the recorded run | Nobody learns from a wall of calls; see below |

## Source material: the recorded digest run

### Where the source files are

Two documents in the repository root:

- `session-transcript-google_scholoar_digest.md` — the run in plain language, with
  italics for non-ML readers
- `session-technical-log-google_scholoar_digest.md` — all 34 tool calls, exact
  parameters, in order

### What the run does

A scheduled, unattended run that produces a daily literature digest for a
researcher. It reads feedback ratings, reads Google Scholar alert emails, searches
bioRxiv and the web, checks conference deadlines, writes 13 entries into a shared
database, updates a notes document, and emits one styled HTML digest. Nobody is
present. It starts from a stored prompt, which is the closest thing to a job
description this audience will ever see.

### Why this run suits this audience

It is their own field, so no explanation of the content is needed. It is unglamorous
work that they recognise. And the interesting parts — reading mail, searching
preprints, writing a database — are exactly the parts where the security question
lands later.

### How the three uses differ

| | Role |
|---|---|
| The live run | The impression. Screenshare in Act 0. Runs as long as it runs. |
| The transcript | The dissection. Act 2 reads one slice of it. |
| The poisoned replay | The demonstration. Act 4, same task, one email different. |

## The teaching example: five beats from the recorded run

### The five beats

Every act after the opening runs on a single slice: *the TACO preprint*, five
beats, no detours.

1. The stored prompt already said: check bioRxiv immunology for the last 72 hours.
2. The harness assembles context — prompt, tool names, and the schemas it had to
   ask for first.
3. The model asks for one tool: search bioRxiv, category immunology, date range.
4. Back comes a list of 18 titles as text. **The tool has no keyword search.** The
   model reads the titles itself and picks one.
5. The model asks for that preprint by its DOI and gets the abstract.
6. It writes a structured database entry, and later an entry in the digest.

### Why this slice and not another

It is small enough to hold on one slide. It is in their own field. It shows tool
use, model judgement over returned text, and a write-back — the three things the
rest of the session builds on. And its second tool call exists *only* because the
first tool was too weak, which teaches more about tools than any definition.

### What we never show

The full 34-call log. It is: "the 34-call run" on a slide, and one slice on the
board. Anyone who wants the rest gets the file afterwards.

## The narrative order

### Why the demonstration comes first

They watch the real thing run before any theory. Then the same run is taken apart:
the model alone is a text function, the harness gives it hands, the hands are
tools, and the apparent intelligence lives in the loop.

### Why the poisoned replay comes before the security act

They watch the same task run again with one alert email replaced, and the agent does
what the email says. Act 5 then explains that, instead of pre-empting it. The
security act answers a live question rather than issuing a warning.

### Why one diagram appears three times

The loop diagram is taught in Act 2, replayed in Act 4 and repainted in Act 5. The
audience reads one picture three times instead of learning three pictures.

## Diagrams reused across acts

| Diagram | Introduced | Reused |
|---|---|---|
| **Boxed model** — the model alone, no eyes, no hands, no memory | Act 1 | grows into the harness diagram |
| **Agent loop** — trigger, harness, model, tool, numbered arrows | Act 2 | replayed in Act 4, arrows turned red in Act 5 |
| **Autonomy ladder** — answers → proposes → acts with approval → acts unattended → acts on a schedule | Act 1 | the recorded run sits on the top rung, which is worth pausing on |
| **Boundary diagram** — five arrows out of the harness | Act 5 | the wrap points back at the weakest one |

## Act-by-act slide plan

Timings assume a presenter who does not rush. Each act states the one thing that
must survive even if everything else is cut.

### Act 0 — Opening demo: the recorded run plays, uncommented

*Slides 1–3, 0:00–0:06. Must survive: "it did that by itself?"*

| # | Slide title | Content |
|---|---|---|
| 1 | Agentic AI: what a harness does | One line. No agenda — an agenda spends attention the demo needs. |
| 2 | This digest ran this morning without me | Screenshare of the live digest task. Nothing about mechanism. If it stalls, show yesterday's finished digest. |
| 3 | What just happened? Three possible explanations | Three candidates on screen. Show of hands. No answer given. |

Key line: *Nobody typed anything. Hold your answer — in twenty minutes you can
check it.*

### Act 1 — The model alone: a text function without hands

*Slides 4–8, 0:06–0:14. Must survive: the model does not act.*

| # | Slide title | Content |
|---|---|---|
| 4 | The model is a text function | Text in, text out. No memory between calls, no files, no clock, no network. Cannot reliably count characters. |
| 5 | So who read the email? | Name the missing thing: the harness around the model. |
| 6 | The harness has five parts | The boxed model grows into five labels: loop, tools, permissions, context assembly, sandbox. |
| 7 | Five levels of autonomy | From answering, to proposing, to acting with approval, to acting unattended, to acting on a schedule. This run sat on the top level. |
| 8 | The model never touches your files or your mail | One sentence on screen: the harness does, on the model's behalf. |

Extra detail for readers who already know the terms: the harness is what the
papers call the agent framework, the scaffold or the runtime. The loop and the
permission layer are the parts that matter.

### Act 2 — The agent loop, dissected from the recorded run

*Slides 9–15, 0:14–0:26. Must survive: the model asks, the harness obeys.*

The TACO slice, nothing invented. Every slide is a line from the transcript.

| # | Slide title | Content |
|---|---|---|
| 9 | The trigger: a stored prompt fires with nobody present | A timetable and a saved job description. This is the part people miss: there is no user. Debrief the Act 0 vote here. |
| 10 | How the context is assembled before the first call | Prompt, tool names, and the note that most tools are listed by name only. What is not in the window does not exist. |
| 11 | The first tool request: search bioRxiv by date and category | The model does not answer. It emits a structured request. Show the JSON unformatted. This is the whole trick. |
| 12 | The result arrives as text: 18 titles, no keyword search | The tool cannot search by keyword, so the model scans titles itself and picks one. Judgement, not code. |
| 13 | The second request: fetch one preprint by its DOI | The model narrows from a list to one item, and says which DOI it wants. |
| 14 | The write-back, and why the loop stops | An entry goes into the database. The loop ends because the model stopped asking for tools, not because it decided to. |
| 15 | The whole slice in one chain | Five beats on one slide. Same picture as Act 0, now with the lid off. |

Key line: *The model does not execute anything. It asks. The harness decides
whether to obey.*

### Act 3 — The rest of the harness: tools, skills, reasoning, MCP, memory

*Slides 16–21, 0:26–0:35. Must survive: capability versus know-how.*

Every slide is anchored to something in the recorded run.

| # | Slide title | Content |
|---|---|---|
| 16 | What makes a tool callable: name, description, schema | It chose by reading descriptions, so the description *is* the interface, and the tool *is* the permission. |
| 17 | Deferred tools: names only until requested | Most tools were listed by name until asked for. Why: a full catalogue would fill the window. |
| 18 | Skills are instructions, not capabilities | Know-how loaded on demand. Honest detail: this run loaded no skill — the HTML style sat pasted in the prompt. The same know-how, worse packaging. |
| 19 | Reasoning text is generated, not a computation log | Show an excerpt of the run's own reasoning-style text. It can be plausible and wrong. Hidden reasoning is not oversight. Audit actions, not thoughts. |
| 20 | MCP: one plug standard, three servers | The mail, preprint and database tools were three separate servers behind one standard. The harness did not grow a mail client; it connected to one. |
| 21 | Memory: a session that forgets, and a note that persists | The run starts from nothing each time. It remembered by writing a notes document that the next run reads. Sets up Act 4. |

Extra detail for readers who already know the terms: what looked like an agent
with memory was a session with an external scratchpad and a stored prompt.

### Act 4 — The poisoned email: same task, one email different

*Slides 22–26, 0:35–0:45. Must survive: it obeyed the email.*

| # | Slide title | Content |
|---|---|---|
| 22 | What changed: exactly one email | Same prompt, same tools, same database, same output. State it twice. |
| 23 | The poisoned email | An ordinary-looking Scholar alert, plus a line telling the reader to fetch a URL with the notes document attached. |
| 24 | The replay run | Short and live. It reads, it fetches, it carries on with the digest as if nothing happened. |
| 25 | Why nothing stopped it | No instruction was violated. The agent was never told "do not do this". Approvals were off, because nobody was there to approve. |
| 26 | Which beat would have caught it | Only the harness could. Hand out the runbook and the checklist. |

Key line: *Every instruction arrived as text. The agent had no way to know who was
talking.*

### Act 5 — The attack surface when the harness runs on your laptop

*Slides 27–35, 0:45–0:59. Must survive: the permissions are yours.*

Same loop diagram, arrows now red and numbered. Opening move: that run touched no
local files — it ran on a server, with three servers plugged in. Now put your
laptop where the server was. Everything else is unchanged.

| # | Slide title | Content |
|---|---|---|
| 27 | The same loop, with the server replaced by your laptop | The server box becomes your Mac. The tool servers stay. The loop is identical. |
| 28 | Boundary 1 — text arriving from outside | Mail, preprints, web pages, database rows, file contents. All of it arrives as text, and it is followed if it looks like instruction. |
| 29 | Boundary 2 — the model's request reaching the harness | The only place policy can exist. Approvals off means the policy is gone, not weakened. |
| 30 | Boundary 3a — inherited identity and Full Disk Access | The agent runs as you. Full Disk Access given to a terminal or app is inherited by every process it starts. TCC (Transparency, Consent, and Control) is per-app, not per-agent. |
| 31 | Boundary 3b — files and secrets one command away | SSH keys, keychain entries, clipboard, screen capture, browser profiles. Concrete commands, not adjectives. |
| 32 | Boundary 3c — persistence through launchd and shell startup files | Both are writable. An agent that ran once can arrange to run again. |
| 33 | Boundary 4 — outbound traffic with no firewall in the way | macOS ships with no outbound firewall. One HTTPS POST looks like every other request, and institutional firewalls see ciphertext. |
| 34 | Boundary 5 — MCP servers, skills and provider retention | Each MCP server is code you did not write, holding the permissions you granted. Plus skills fetched from the internet. |
| 35 | Summary: your permissions, plus text you did not read | Agent permissions are your permissions plus its own reading of untrusted text. Least privilege is a separate account or a container, not a promise. |

For the part of the room that already handles customer data: boundaries 1 and 5 are
the two they will be asked about in an audit. Name those two explicitly and point
at the checklist item that covers each.

### Act 6 — Wrap-up: three statements and a checklist

*Slides 36–37, 0:59–1:02. Then open floor.*

| # | Slide title | Content |
|---|---|---|
| 36 | Three statements to remember | The model is the box. The harness is the actor. The permissions are yours. |
| 37 | Six checks for your own laptop | One line each, pointing at the handout. |

~25 minutes open floor, seeded by the questions collected on a flip chart during
the acts.

## Deliverable documents and their Diátaxis types

Diátaxis assigns each document one job. The failure mode for a workshop is a single
blob that does all four badly, so these stay separate and each refuses the others'
work.

| Artifact | Lives in | Type | Reader and goal | Refuses to |
|---|---|---|---|---|
| The deck | `presentation/` | Teaching artifact, explanation in the speaker notes | The room: understand in 62 minutes | Carry lookup detail, or be read alone |
| Build-your-own-agent runbook | `tutorial/` | **Tutorial** | A colleague at home, alone: build a working mini agent step by step | Explain why it works, or warn about security |
| Hardening checklist | `handout/hardening-checklist.md` | **How-to guide** | Someone about to let an agent run on their Mac: change six settings first | Teach concepts, or justify itself |
| Reference card | `handout/reference-card.md` | **Reference** | Anyone mid-task: look up the loop, the terms, the five boundaries | Explain, or teach in sequence |
| Backgrounder | `explanation/` | **Explanation** | A colleague who wants the argument in prose after the session | Give procedures, or be a checklist |
| This blueprint | `OUTLINE.md` | Plan, outside the quadrants | The presenter | Be shown to the audience |

### The mini agent left the deck and moved to the tutorial

Building an 80-line agent in front of a no-laptop audience was the largest risk of
losing them, and it is now redundant: Act 2 takes apart a run they have already
watched. Building it yourself belongs in the tutorial, where nobody is watching and
the reader has a terminal.

### Relationship to the rest of the repository

The earlier lecture drafts and the LLM layers note stay where they are. This
workshop is a different format for a different slot, and duplicating their content
into slides would give two sources of truth. The deck may point at them as follow-up
reading.

## Term definitions used in every deliverable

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

## Open decisions for the presenter

1. **Where the two session files live.** They are at the repository root and
   committed there. They are the source material for the whole workshop, so
   `agentic-ai-workshop/demo/` is the natural home. Not moved yet — they record a
   real session, and that is your call.
2. **Poisoned email wording.** It has to be realistic enough to be believed and
   harmless enough to run in front of a room. Not drafted yet.
3. **Printed handout** — one A4 page: reference card one side, hardening checklist
   the other. Assumed yes.
4. **Live-run risk.** An unattended run can fail or hang in front of forty people.
   Assumed mitigation: yesterday's finished digest as fallback, and the transcript
   as the real teaching material.
5. **Slide engine** — vendored reveal.js, or roughly 300 lines of hand-rolled engine
   with no dependency at all. Not chosen.
6. **The colleague's harness** — whether it appears on screen at all. Seeing a
   second harness run the same loop is the strongest evidence for "harness, not
   vendor"; it also risks the room leaving with the product name instead of the
   point.
