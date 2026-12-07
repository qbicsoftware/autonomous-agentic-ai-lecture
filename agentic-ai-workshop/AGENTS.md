# Rules for this workshop

These rules keep the material consistent when several people edit it, by hand or
with an AI assistant. They are requirements, not suggestions. `OUTLINE.md` holds
the reasoning behind each one.

## Audience profile: three ML tiers, uneven security awareness

Computational biologists and bioinformaticians in a research core facility, in
three tiers of background: most have no machine-learning knowledge, some have read
about it, a few work with it. Write for the first tier and give the third one
detail on four slides, in a marked box. Never write a sentence that only the third
tier can follow.

Security awareness is uneven. Part of the room handles sensitive customer data and
is already open to this topic; part has never considered attack surface. Do not
spend slides arguing that security matters. Spend them on where the surface sits.

They know macOS, the keychain, `ssh`, login items and Full Disk Access from daily
use, so the security act can use those words without a detour. They handle Article
9 data under the GDPR (General Data Protection Regulation) and customer
correspondence under Article 6.

Never introduce an abbreviation without expanding it on first use in that
deliverable. Applies to MCP (Model Context Protocol), TCC (Transparency, Consent,
and Control), LLM (Large Language Model), API (Application Programming Interface),
SSH (Secure Shell), DOI (Digital Object Identifier), and anything else.

## The model stays a black box: no internal mechanism explained

Do not explain how a model works internally. No attention, no training, no
tokenisation, no parameters, no embeddings. The model is a text function that
behaves as a black box, and that is the argument the workshop makes: everything
that looks like intent lives outside it.

Reasoning traces are fair game, because they are model output sitting in the
context window. Describe them as generated text, never as a log of computation.

## One teaching example only: the TACO slice of the recorded run

Every act after the opening runs on the same slice of the recorded digest run: the
TACO preprint, five beats, as listed in `OUTLINE.md`. Do not introduce a second
example and do not invent a scenario. If a slide needs an illustration the slice
cannot supply, cut the slide.

The source material is the two session files in the repository root, transcript
and technical log. Quote from them; do not paraphrase into something that did not
happen.

Never show the full 34-call log on a slide. It is "the 34-call run" and one slice.

## No vendor or product named in slide content

No product, company or model is named in slide content, titles, diagrams or
handout text. The live run necessarily shows whatever product runs it; that is the
one place the name appears, it is not commented on, and it is never repeated on a
slide. Do not rank, benchmark or compare tools, and never phrase anything as a
recommendation.

## Topics in scope, and topics rejected in review

In scope: what a harness is, what makes a model agentic, the agent loop dissected
from the recorded run, tools and deferred tools, skills, reasoning traces, MCP,
memory as an external note, and the attack surface with macOS specifics.

Out of scope, and rejected in review: how models work inside, model comparison,
prompt-writing tips, agent framework tutorials, legal advice, GDPR article
walkthroughs, in-room hands-on exercises (no laptops), and building the mini agent
in front of the room.

## Format and offline constraints per folder

- `presentation/` — offline HTML, vendored engine, no network at runtime, no
  webfonts, no analytics. Must open from a filesystem path with no server.
- `tutorial/` — the runbook. Steps only. No theory, no security lecture.
- `handout/` — printable. Fits the stated page budget, black and white legible.
- `explanation/` — prose. No step lists, no checklists.

Do not write one deliverable's content into another. If a fact is needed in two
places, state it once and link.

## Do not duplicate the repository's other material

The lecture drafts in `../agentic-ai-introduction/` and `../LLM_Layers_Explanation.md`
are separate material for separate sessions. Link to them as follow-up reading.
Never copy their text into this workshop: two copies of one claim means one of
them will go stale.

## Claims must be checkable: a runnable command or a call number

Every macOS claim must be reproducible by the presenter in under a minute, on a
stock system. If a slide says a permission is inherited, the presenter has shown
the inheritance. Prefer a runnable command over an adjective.

Same rule for claims about the recorded run: if a slide says the model asked for
something, that line is in the technical log, and the slide can point at the call
number.

## Tone: plain, non-alarmist, no fear framing

Plain, non-alarmist, no hype, no fear framing. State what happens, then what it
implies. The audience is professional and will discount anything that oversells.
