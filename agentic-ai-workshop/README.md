# Agentic AI Workshop

A 90-minute, informal workshop for a research core facility: what agentic AI is,
what a harness does, how the agent loop works, and where the attack surface sits
when an agent runs on a macOS laptop. Slides, a guided live build, and a take-home
runbook. Audience has no machine-learning background and the model stays a black
box throughout.

This folder is the whole workshop. Everything the session needs, everything a
collaborator needs to change it, and nothing from the other material in this
repository.

## For a new collaborator, read in this order

1. **`OUTLINE.md`** — the blueprint. Parameters, audience, what is in and out of
   scope, the storyline act by act, the document set, and the shared vocabulary.
   Read this before changing anything.
2. **`AGENTS.md`** — the rules that keep the material consistent, whether you
   edit by hand or with an AI assistant.
3. The deliverable you are working on, in one of the four subfolders below.

## Layout

| Path | Holds | Diátaxis type |
|---|---|---|
| `OUTLINE.md` | The blueprint. The single source of truth for story, scope and timing. | plan |
| `presentation/` | The offline HTML deck plus its assets. | teaching artifact |
| `tutorial/` | Build-your-own-agent runbook, used at home after the session. | tutorial |
| `handout/` | One-page reference card and the macOS hardening checklist, printed. | reference and how-to |
| `explanation/` | The prose backgrounder, for anyone who wants the argument in words. | explanation |

Each subfolder's `README.md` states what belongs there and what does not. Respect
that boundary: a runbook that starts explaining theory is the failure mode this
split exists to prevent.

## Status

| Part | State |
|---|---|
| Storyline and scope | agreed, in `OUTLINE.md` |
| Slide content | not written |
| Deck build | not started |
| Guided build (Act 4) | not written |
| Runbook | not written |
| Handout and checklist | not written |
| Backgrounder | not written |

## How to contribute

The workshop is small enough that a pull request with a clear intention is enough.
What helps review:

- **Keep the vocabulary fixed.** `OUTLINE.md` has a term table. Use those words,
  spelled the same way, in every deliverable.
- **Cut rather than add.** The session is 66 minutes of content inside a
  90-minute slot, and the slack is deliberate. A new slide has to displace one.
- **Do not name a product in slide content.** See the vendor rule in `AGENTS.md`.
- **Say what you verified.** If a slide claims a macOS behaviour, someone should
  have run it. Put the check in the pull request description.

## Ground rules that apply to every deliverable

- **Black box.** No explanation of attention, training or tokenisation. The
  audience has no ML background and the black box is the teaching device.
- **Vendor agnostic.** No product is recommended, ranked or compared. Example
  harnesses may appear as unnamed boxes in a diagram.
- **Offline.** The deck must run from a USB stick with no network: no CDN, no
  webfonts, no analytics, vendored engine only.
- **No duplication of the repository's other material.** The lecture drafts and
  the LLM layers note stay as they are. Link to them as follow-up reading instead
  of copying text in, so there is one source of truth per idea.
- **Not legal advice.** The GDPR (General Data Protection Regulation) appears as
  one line of context, not as guidance.

## License

Same as the repository: CC BY 4.0. See the root `README.md`.
