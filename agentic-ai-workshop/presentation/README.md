# Presentation

The deck for the 90-minute session: 35 slides in six acts, 66 minutes of content,
then open floor.

## What belongs here

- `index.html` — the deck entry point. Opens from the filesystem, no server.
- `assets/` — CSS, the loop and jar diagrams, screenshots.
- `vendor/` — the slide engine, copied in, not linked.
- `notes/` — speaker notes per act, if they grow too long to keep inline.

## Constraints

Offline is a hard requirement. The room may have no usable Wi-Fi and the deck may
run from a USB stick. No CDN, no webfonts, no analytics, no remote images. If a
dependency cannot be vendored, it cannot be used.

Harness-agnostic: no product named in slide content or titles. See `../AGENTS.md`.

## Where the content comes from

`../OUTLINE.md` is the source of truth for the act and slide order. Each slide in
the blueprint has a beat — that is what the slide has to accomplish, not its
wording.

## State

Not started. Engine choice still open: vendored reveal.js, or a small hand-rolled
engine with no dependency.
