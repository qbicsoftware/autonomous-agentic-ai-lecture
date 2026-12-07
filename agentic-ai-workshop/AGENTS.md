# Rules for this workshop

These rules keep the material consistent when several people edit it, by hand or
with an AI assistant. They are requirements, not suggestions. `OUTLINE.md` holds
the reasoning behind each one.

## Audience

Computational biologists and bioinformaticians in a research core facility. Strong
research background, no machine-learning background, little exposure to how cyber
attacks work. They know macOS, the keychain, `ssh`, login items and Full Disk
Access from daily use, so the security act can use those words without a detour.
They handle Article 9 data under the GDPR (General Data Protection Regulation) and
customer correspondence under Article 6.

Never introduce an abbreviation without expanding it on first use in that
deliverable. Applies to MCP (Model Context Protocol), TCC (Transparency, Consent,
and Control), LLM (Large Language Model), API (Application Programming Interface),
SSH (Secure Shell), and anything else.

## The black box

Do not explain how a model works internally. No attention, no training, no
tokenisation, no parameters, no embeddings. The model is a text function that
behaves as a black box, and that is the argument the workshop makes: everything
that looks like intent lives outside it.

Reasoning traces are fair game, because they are model output sitting in the
context window. Describe them as generated text, never as a log of computation.

## Vendor neutrality

No product, company or model is named in slide content, titles, diagrams or
handout text. Harnesses may appear as anonymous boxes in the loop diagram. If an
example is unavoidable, use a generic label and note the family rather than the
product.

Do not rank, benchmark or compare tools. Do not phrase anything as a
recommendation.

## Scope discipline

The session covers: what a harness is, what makes a model agentic, the agent loop,
tools versus skills, reasoning traces, MCP, and the attack surface with macOS
specifics.

Out of scope, and rejected in review: how models work inside, model comparison,
prompt-writing tips, agent framework tutorials, legal advice, GDPR article
walkthroughs, hands-on exercises for the in-room audience (they have no laptops).

## Files and formats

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

## Numbers on the security slides

Every macOS claim must be reproducible by the presenter in under a minute, on a
stock system. If a slide says a permission is inherited, the presenter has shown
the inheritance. Prefer a runnable command over an adjective.

## Tone

Plain, non-alarmist, no hype, no fear framing. State what happens, then what it
implies. The audience is professional and will discount anything that oversells.
