# Presentation

The deck for the 90-minute session: 37 slides in six acts, 62 minutes of content,
then open floor.

## What belongs in this folder

- `index.html` — the deck entry point. Opens from the filesystem, no server.
- `assets/` — CSS, the jar, loop and boundary diagrams, the TACO slice panels.
- `vendor/` — the slide engine, copied in, not linked.
- `notes/` — speaker notes per act, if they grow too long to keep inline.

## Offline and vendor constraints

Offline is a hard requirement. The deck may run from a USB stick with no usable
Wi-Fi. No CDN, no webfonts, no analytics, no remote images. If a dependency cannot
be vendored, it cannot be used.

Vendor-agnostic: the live run in Act 0 shows whatever product runs it. No slide
repeats the name. See `../AGENTS.md`.

Three audience tiers read the same slide: a plain sentence everyone follows, and a
corner box for the readers who already have the vocabulary. The box appears on
four slides, no more.

## Where the slide content comes from

`../OUTLINE.md` is the source of truth for act and slide order. Each slide in the
blueprint has a beat — what the slide has to accomplish, not its wording.

Acts 2 and 3 quote the recorded run. Every claim points at a call number in the
technical log at the repository root, so a reviewer can check it.

## Current state: nothing built yet

Not started. Engine choice still open: vendored reveal.js, or a small hand-rolled
engine with no dependency.
