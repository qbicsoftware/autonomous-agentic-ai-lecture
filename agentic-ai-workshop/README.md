# Agentic AI Workshop

A 90-minute, informal workshop for a research core facility: what agentic AI is,
what a harness does, how the agent loop works, and where the attack surface sits
when an agent runs on a laptop. The audience has mixed machine-learning background
and the model stays a black box throughout.

The session is built around one real thing: a scheduled, unattended literature
digest run that reads alert emails, searches preprint servers and the web, writes a
database and produces an HTML report. The audience watches it run, then watches the
same run taken apart one tool call at a time, then watches it run again with one
email poisoned.

Source material, in the repository root:

- `session-transcript-google_scholoar_digest.md` — the run in plain language
- `session-technical-log-google_scholoar_digest.md` — all 34 tool calls, exact
  parameters, in order

## How a new collaborator should read this folder

1. **`OUTLINE.md`** — the blueprint. Parameters, audience tiers, what is in and
   out of scope, the teaching slice, the storyline act by act, the document set,
   and the shared vocabulary. Read this before changing anything.
2. **`AGENTS.md`** — the rules that keep the material consistent, whether you edit
   by hand or with an AI assistant.
3. The deliverable you are working on, below.

## Folder layout and Diátaxis types

| Path | Holds | Diátaxis type |
|---|---|---|
| `OUTLINE.md` | The blueprint. Single source of truth for story, scope, timing, vocabulary. | plan |
| `presentation/` | The offline HTML deck plus its assets. | teaching artifact |
| `demo/` | The poisoned replay and its fixtures. The teaching slice lives in `OUTLINE.md`. | demo |
| `tutorial/` | Build-your-own-agent runbook, used at home after the session. | tutorial |
| `handout/` | Reference card and the macOS hardening checklist, printed. | reference and how-to |
| `explanation/` | The prose backgrounder, for anyone who wants the argument in words. | explanation |

Each subfolder's `README.md` states what belongs there and what does not. Respect
that boundary: a runbook that starts explaining theory is the failure mode this
split exists to prevent.

## What is written and what is still missing

| Part | State |
|---|---|
| Storyline, scope, teaching slice | agreed, in `OUTLINE.md` |
| Slide content | not written |
| Deck build | not started |
| Poisoned replay (Act 4) | not written |
| Runbook | not written |
| Handout and checklist | not written |
| Backgrounder | not written |

## How to contribute and what review checks

A pull request with a clear intention is enough. What helps review:

- **Keep the vocabulary fixed.** `OUTLINE.md` has a term table. Use those words,
  spelled the same way, in every deliverable.
- **One example only.** The TACO slice from the recorded run. A new example needs
  to displace one, not join it.
- **Cut rather than add.** The session is 62 minutes of content inside a
  90-minute slot, and the slack is deliberate. A new slide has to displace one.
- **Do not name a product in slide content.** See the vendor rule in `AGENTS.md`.
- **Say what you verified.** If a slide claims a macOS behaviour, someone ran it.
  If it claims what the recorded run did, it points at a call number in the
  technical log. Put the check in the pull request description.

## Ground rules that apply to every deliverable

- **Black box.** No explanation of attention, training or tokenisation.
- **Three tiers, one deck.** One plain sentence first, then a marked box for the
  readers who already know the vocabulary.
- **Vendor agnostic.** The live run shows its product. No slide repeats it.
- **Offline.** The deck must run from a USB stick with no network: no CDN, no
  webfonts, no analytics, vendored engine only.
- **No duplication of the repository's other material.** The lecture drafts and the
  LLM layers note stay as they are. Link, do not copy.
- **Not legal advice.** The GDPR (General Data Protection Regulation) appears as one
  line of context, not as guidance.

## License

Same as the repository: CC BY 4.0. See the root `README.md`.
