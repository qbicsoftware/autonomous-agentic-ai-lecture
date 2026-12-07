# Tutorial: build your own agent

The take-home runbook. A colleague runs it at home, alone, on their own machine,
and ends with a working ~80-line agent that loops, calls tools, and then gets taken
over by a file it read.

This is now the only place the mini agent is built. It left the session because
watching someone type an agent is how you lose a room with no laptops; Act 2 takes
apart a real run instead.

## What belongs in this folder

- The runbook itself, one step per numbered instruction.
- The agent source, in the same shape the runbook builds it in.
- A small fake inbox and data folder, so the steps work without real mail or data.
- A scripted model, so the runbook runs with no network and no API key.
- The poisoned file used in the final step.

## What does not belong in this folder

Theory. If a step needs the reason behind it, write one sentence and link to
`../explanation/`. A runbook that lectures gets closed.

Security advice. The poisoned file shows what happens and stops. The countermeasures
are the checklist in `../handout/`.

Any real data, any real credential, any real SSH key path, any endpoint that
accepts a payload. The final step reads a decoy file that the runbook creates
first.

## Step order the runbook follows

Each step states what to run, what to expect on screen, and what to do if the
output differs. Steps run in the same order as the recorded session: a single
call, then the loop, then reading a file, then writing one, then the shell tool,
then the poisoned file.

## Current state: nothing written yet

Not started. Runbook structure and the scripted-model mechanism are not yet
written.
