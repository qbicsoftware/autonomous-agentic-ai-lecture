# Tutorial: build your own agent

The take-home runbook that accompanies Act 4 of the session. A colleague runs it
at home, alone, on their own machine, and ends with a working ~80-line agent that
loops, calls tools, and then gets taken over by a file it read.

## What belongs here

- The runbook itself, one step per numbered instruction.
- The agent source, kept in the same shape the runbook builds it in.
- A small fake data folder so the steps work without real data.
- A scripted model, so the runbook runs with no network and no API key.
- The injection file used in the hijack step.

## What does not belong here

Theory. If a step needs the reason behind it, write one sentence and link to
`../explanation/`. A runbook that lectures gets closed.

Security advice. The hijack step shows what happens and stops. The countermeasures
are the checklist in `../handout/`.

Any real data, any real credential, any real SSH key path. The hijack step copies
a decoy file that the runbook creates first.

## Shape

Each step states what to run, what to expect on screen, and what to do if the
output differs. The final steps switch on the shell tool, then read the poisoned
file, then print what the agent did.

## State

Not started. Runbook structure and the scripted-model mechanism are not yet
written.
