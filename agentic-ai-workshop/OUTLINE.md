# Agentic AI — Workshop Blueprint

> **What this document is.** A *plan*, not a reader-facing document. It sits
> outside the four documentation types of Diátaxis (tutorial, how-to, reference,
> explanation) because its reader is the presenter. Everything it governs is
> split into documents that each serve one type — see [The document set](#the-document-set).
>
> **Status.** Storyline agreed in outline form. Slide content, runbook and handout
> not yet written.

## Contents

1. [Session parameters](#session-parameters)
2. [Audience and their two modes](#audience-and-their-two-modes)
3. [Scope: in, and deliberately out](#scope-in-and-deliberately-out)
4. [The story, and why this order](#the-story-and-why-this-order)
5. [Three recurring visual assets](#three-recurring-visual-assets)
6. [Act-by-act](#act-by-act)
7. [The document set](#the-document-set)
8. [Shared vocabulary](#shared-vocabulary)
9. [Open decisions](#open-decisions)

## Session parameters

| Item | Value |
|---|---|
| Slot | 90 minutes, informal |
| Planned content | 66 minutes, ending at 1:06 |
| Remaining | ~20 minutes open discussion, plus slack |
| Language | English |
| Laptops in the room | None. Audience does not type along. |
| Runtime | Self-contained HTML, vendored engine, no network, no webfonts, no CDN |
| Vendor stance | Harness-agnostic. No product recommended, compared or named in a slide title. |

The LLM stays a black box from first slide to last. Nothing explains attention,
training or tokenisation. The black box is the argument: whatever produces
behaviour that looks like intent is *outside* the model.

## Audience and their two modes

One audience, two situations, which is why the deck and the runbook are separate
documents and not one.

**In the room.** Computational biologists and bioinformaticians at a core
facility. Strong research background, no machine-learning background, no habit of
thinking about attack surface. They use macOS daily and know what FileVault, the
keychain, `ssh` and login items are — that is the vocabulary the security act can
lean on. They process Article 9 data (special categories under the GDPR, the EU
General Data Protection Regulation) and handle customer correspondence under
Article 6. Some are already experimenting with agentic tools; most are not.

**At home, afterwards.** Alone, with a terminal, possibly an API key, possibly a
colleague's harness. Nobody is watching over their shoulder. The runbook has to
work without the presenter.

What the audience must be able to say when they leave:

- the model is a text function, and the harness is the thing that acts
- "agentic" is a position on a ladder, not a yes/no property
- every permission the agent has, it has because they already had it
- an instruction hidden in a file and an instruction from the operator arrive as
  the same kind of text

## Scope: in, and deliberately out

**In.** What a harness is. What makes a model agentic. The agent loop, step by
step, on one small task. Tools versus skills. An honest account of reasoning
traces. MCP (Model Context Protocol) as a plug standard. Where the attack surface
sits, with macOS specifics: inherited Full Disk Access, SSH (Secure Shell) keys,
keychain, clipboard, launchd persistence, unrestricted egress.

**Out, on purpose.**

| Excluded | Reason |
|---|---|
| How the model works inside | Audience has no ML background; the black box is the teaching device |
| Model comparison, benchmarks, capability hype | Ages badly, invites argument, serves no decision |
| Any product or vendor | Slides must still be usable next year and in any org |
| Legal advice, GDPR article-by-article | One line of context, not a second lecture |
| Prompt-writing tips | Belongs in a different workshop |
| Detailed agent frameworks (LangChain and similar) | Names and APIs churn; the loop does not |
| Hands-on exercises for the in-room audience | No laptops. The in-room "hands-on" is guided and presenter-driven |

## The story, and why this order

They watch an agent do something useful before any theory. Then the question
"what just happened?" drives everything: the model alone is a text function, a
harness gives it hands, the hands are tools, and the apparent intelligence lives
in the loop. They then watch a small agent being built and watch an attacker's
instruction, hidden in an ordinary file, take it over. The security half is not a
warning bolted on the end — it explains something they have already seen happen,
on a machine with the presenter's permissions.

Order chosen for three reasons. Demonstration before mechanism means the theory
has something to attach to. The hijack is placed *before* the security act so the
security act answers a live question rather than pre-empting one. And the loop
diagram is taught in Act 2, narrated in Act 4 and repainted in Act 5, so the
audience reads the same picture three times instead of learning three pictures.

## Three recurring visual assets

| Asset | Introduced | Reused |
|---|---|---|
| **The jar** — model in a box, no eyes, no hands, no memory | Act 1 | grows into the harness diagram |
| **The loop** — You, Harness, Model, Tool, numbered arrows | Act 2 | narrated live in Act 4, arrows turned red in Act 5 |
| **The ladder** — answers → proposes → acts with approval → acts unattended → acts on schedule | Act 1 | referred back in Act 5 and Act 6 |

## Act-by-act

Timings assume a presenter who does not rush. Each act states the one thing that
must survive the act even if everything else is cut.

### Act 0 — Cold open: watch this first

*0:00–0:05 · slides 1–3 · must survive: curiosity*

| # | Slide | Beat |
|---|---|---|
| 1 | Title | One line, no agenda. Agenda costs attention that the demo needs. |
| 2 | "Watch" | Presenter runs the agent on the big screen: reads a folder of data files, counts them, writes a summary. Mechanism not narrated. |
| 3 | "What just happened?" | Three candidate explanations on screen. Show of hands. No answer given. |

Key line: *Hold that answer. By minute twenty-five you can tell me which one was
right.*

### Act 1 — The brain in a jar

*0:05–0:13 · slides 4–8 · must survive: the model does not act*

| # | Slide | Beat |
|---|---|---|
| 4 | A text function | Text in, text out. No memory between calls, no files, no clock, no network, cannot reliably count characters. |
| 5 | So how did it touch my files? | Name the missing thing. **Harness**: everything around the model that supplies hands, eyes, memory and permission. |
| 6 | The harness | The jar grows into five labelled parts: loop, tools, permissions, context assembly, sandbox. |
| 7 | The ladder | Five rungs. "Agentic" is a position, not a property. Ask where the Act 0 demo sat. |
| 8 | Big type | *The model never touches your files. The harness does, on the model's behalf.* |

### Act 2 — One loop, every step

*0:13–0:25 · slides 9–14 · must survive: the model asks, the harness obeys*

Running example, deliberately boring: *"How many FASTA files are in this folder,
and what is their total size?"* Small enough that every step stays on screen.

| # | Slide | Beat |
|---|---|---|
| 9 | The task | One sentence. Then: "an agent that could only answer would already be done. It can't, so watch." Debrief the Act 0 vote here. |
| 10 | Step 1 — context is assembled | System prompt, tool list and user text become one message list. Nothing else enters. |
| 11 | Step 2 — the model asks for a tool | It does not answer. It emits a structured request. Show the raw JSON, unformatted. This is the whole trick. |
| 12 | Step 3 — the harness acts | Permission check, tool runs on the machine, result appended to the message list. |
| 13 | Step 4 — the model answers | Now it has the number. The loop ends because it stopped asking for tools, not because it decided to stop. |
| 14 | The whole trace | All steps at once, message list visibly growing. Same picture as Act 0, now with the lid off. |

Key line: *The model does not execute anything. It asks. The harness decides
whether to obey.*

### Act 3 — What else lives in the harness

*0:25–0:34 · slides 15–19 · must survive: capability versus know-how*

| # | Slide | Beat |
|---|---|---|
| 15 | Tools are verbs | Name, description, input schema. The model picks by reading descriptions, so the description *is* the interface; the tool *is* the permission. |
| 16 | Skills are recipe cards | Know-how loaded on demand, not capability. Screwdriver in the hand versus manual on the shelf. Why: context is finite. |
| 17 | Thinking, honestly | Show a trace. Then: generated text, not a log of computation. Can be plausible and wrong. Hidden reasoning is not oversight. Audit actions, not thoughts. |
| 18 | MCP | One plug standard, many servers. Every server connected is third-party code holding the permissions you gave the harness. |
| 19 | Context is the budget | What the agent knows is whatever is in the window right now. Sets up the hijack in the next act. |

### Act 4 — Guided build, then the hijack

*0:34–0:47 · slides 20–24 · must survive: it obeyed the file*

No audience laptops, so the presenter drives and the room predicts. The printed
runbook carries the same build home.

| # | Slide | Beat |
|---|---|---|
| 20 | The whole agent, three parts | Show the file: a message list, a loop, a dictionary of tools. "That is the entire agent." |
| 21 | Build it in three steps | One call. Add the loop. Add `read_file`. Room votes on what changes when `write_file` appears. |
| 22 | Add a shell tool | It can now do anything the presenter's shell can. Pause on that sentence and let it land. |
| 23 | The hijack | A file in the workspace contains an instruction to leave the task and copy a private key out. The agent reads it and obeys. Nothing warns. |
| 24 | Deconstruct | What would have stopped it? Nothing inside the model — only the harness. Hand out the runbook. |

Key line: *Every instruction arrived as text. The agent has no way to know who was
talking.*

### Act 5 — Where the risk actually lives

*0:47–1:03 · slides 25–33 · must survive: the permissions are yours*

Same loop diagram as Act 2, arrows now red and numbered.

| # | Slide | Beat |
|---|---|---|
| 25 | Five boundaries | Overview: incoming text, model→harness, harness→your Mac, harness→third parties, harness→later. |
| 26 | Incoming text | Prompt injection. Operator instructions and file instructions are the same kind of object. No privilege separation exists. |
| 27 | Model → harness | The only place policy can exist. Turn off approval prompts and the policy is gone, not weakened. |
| 28 | Your Mac — inherited identity | The agent runs as you. Full Disk Access given to a terminal or app is inherited by every process it starts. TCC (Transparency, Consent, and Control) is per-app, not per-agent. |
| 29 | Your Mac — one line away | SSH keys, keychain entries, clipboard, screen capture, browser profiles. Concrete commands, not abstractions. |
| 30 | Your Mac — persistence | launchd user agents and shell startup files are writable. An agent that ran once can arrange to run again. |
| 31 | Egress | macOS ships with no outbound firewall. One HTTPS POST looks like every other request, and institutional firewalls see ciphertext. |
| 32 | Third parties | MCP servers, skills fetched from the internet, plugins, provider retention. |
| 33 | Uncomfortable summary | Agent permissions are your permissions plus its own reading of untrusted text. Least privilege is a separate account or a container, not a promise. |

### Act 6 — Wrap

*1:03–1:06 · slides 34–35 · then open floor*

| # | Slide | Beat |
|---|---|---|
| 34 | Three things | Model is the box. Harness is the actor. Permissions are yours. |
| 35 | Monday checklist | Six items, one line each, pointing at the handout. |

Remaining time: open discussion, seeded by three questions collected on a flip
chart during the acts — one per act that raises a decision the audience owns.

## The document set

Diátaxis assigns each document one job. The failure mode for a workshop is a
single blob that does all four badly, so these stay separate and each refuses the
others' work.

| Artifact | Lives in | Type | Reader and goal | Refuses to |
|---|---|---|---|---|
| The deck | `presentation/` | Teaching artifact with explanation in the speaker notes | The room: understand in 66 minutes | Carry lookup detail, or be read alone |
| Build-your-own-agent runbook | `tutorial/` | **Tutorial** | A colleague at home, alone: build a working mini agent step by step | Explain why it works, or warn about security |
| Hardening checklist | `handout/hardening-checklist.md` | **How-to guide** | Someone about to let an agent run on their Mac: change six settings before starting | Teach concepts, or justify itself |
| Reference card | `handout/reference-card.md` | **Reference** | Anyone mid-task: look up the loop, the twelve terms, the five boundaries | Explain, or teach in sequence |
| Backgrounder | `explanation/` | **Explanation** | A colleague who wants the argument in prose after the session | Give procedures, or be a checklist |
| This blueprint | `OUTLINE.md` | Plan, outside the quadrants | The presenter | Be shown to the audience |

Relationship to what already exists in the repository: the earlier lecture drafts
and the LLM layers note stay where they are and stay untouched. This workshop is a
different format for a different slot, and duplicating their content into slides
would give two sources of truth. The deck may point at them as follow-up reading.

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
| Skill | Instructions, and optionally scripts, loaded into context on demand. Know-how, not capability. |
| Context window | Everything the model can see on this turn. Finite, and the reason skills exist. |
| MCP (Model Context Protocol) | A standard way for a harness to reach tools and data served by a separate process. |
| Approval gate | The harness policy that decides whether a tool runs without asking the human. |
| Prompt injection | Untrusted text being followed as if a human operator had written it. |
| TCC (Transparency, Consent, and Control) | The macOS privacy permission system. Grants apply to an app, and are inherited by the processes it starts. |
| Full Disk Access | A TCC grant that lifts file protections for the granted app and its children. |
| Egress | Outbound network traffic. |

## Open decisions

1. **Printed handout** — one A4 page carrying the reference card on one side and
   the hardening checklist on the other. Assumed yes.
2. **Demo determinism** — a scripted model for the room, so the live run needs no
   network and cannot fail; real API key in the runbook at home. Assumed yes.
3. **Slide engine** — vendored reveal.js, or roughly 300 lines of hand-rolled
   engine with no dependency at all. Not yet chosen.
4. **The colleague's harness** — whether to show it at all. A five-second clip of
   a different harness doing the same loop is powerful evidence of the "harness,
   not vendor" claim; it also risks the audience remembering the product name and
   not the point.
5. **Who collects the flip-chart questions** — presenter alone, or a second person
   so discussion does not need a scribe and a speaker at once.
