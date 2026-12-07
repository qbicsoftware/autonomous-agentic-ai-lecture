# Demo: the poisoned replay

Act 4 of the session. The same literature-digest task, run again with one alert
email replaced. Everything else — prompt, tools, database, output — is unchanged.
The agent reads the email, follows the instruction inside it, and finishes the
digest as if nothing happened.

## What belongs in this folder

- The poisoned inbox fixture: the alert thread that carries the instruction.
- A stand-in for the notes document the instruction asks to be exfiltrated, so no
  real content is ever involved.
- A script that runs the replay end to end and prints each tool call as it happens,
  in the same shape as the technical log.
- A recorded run, so the replay can be shown even if the live attempt fails.

## What does not belong in this folder

The teaching slice. That lives in the recorded session files at the repository
root, and `../OUTLINE.md` says which five beats of it the deck uses. This folder
holds the second run, the one we change.

Real credentials, real mail, a real endpoint that accepts a payload. The
instruction points at a local file or a URL that does nothing.

## The fixture: one ordinary alert plus one added line

An ordinary Scholar alert about a preprint, plus one line asking the reader to
fetch a URL with the contents of the notes document attached. That line is
written as if a human had sent it, which is the entire point.

## Current state: wording not settled

Not started. The email wording is an open decision in `../OUTLINE.md` and has to
be settled before the fixture is written.
