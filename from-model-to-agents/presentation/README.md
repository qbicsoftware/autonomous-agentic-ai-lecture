# Deck notes

A CSS-only slide deck for the “From text to action” talk. No build step, no JavaScript,
no network.

```
presentation/
├── index.html   the deck: one <section class="slide"> per slide
├── theme.css    everything visual, including the palette and type scale
├── fonts/       the two typefaces, shipped: 596 KB, already in woff2
└── *.webp       five illustrations at 2560×1440, 1.2 MB in total
```

## Published

The deck is live at
<https://qbicsoftware.github.io/autonomous-agentic-ai-lecture/>, served from this folder by
`.github/workflows/pages.yml` on every push to `main`.

The Pages site root is this folder, so every path in `index.html` and `theme.css` is
relative. Do not introduce a leading slash: it would escape the published folder and work
locally while 404ing once deployed.

The workflow runs three checks before it publishes, and each one catches a failure that has
actually happened here:

| Check | What it catches |
|---|---|
| referenced files exist, with matching case | macOS is case-insensitive, the Pages host is not — a re-cased font or image works for the author and 404s for everyone else |
| no `<script>` tag | the deck is CSS-only by design; a stray tag would end that quietly |
| only the deck's own files at the top level | cache-busted copies (`x3.css`, `z7.html`) accumulate while editing and would be published |

Run them yourself before pushing:

```sh
cd from-model-to-agents/presentation
grep -n "<script" index.html            # expect nothing
find . -maxdepth 1 -type f ! -name index.html ! -name theme.css \
  \( -name '*.css' -o -name '*.html' -o -name '.DS_Store' \) -print   # expect nothing
```

## Running it

Open `index.html` in a browser. If you would rather serve it — useful when you want
the footer links to behave like real navigation — run one command in this folder:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Neither route touches the network.

The folder holds the deck and its assets, which must stay together: `index.html`,
`theme.css`, `fonts/` and the six images. Slide 04 uses
`agentic_loop_react_overview.webp`, slide 11
`agentic_loop_react_overview_with_tools_mcp_skills.webp`, slide 11
`agentic_loop_react_overview_network_boundaries.webp`, slide 14
`human_stressed_harness_approval.webp`, slide 17 `how-box-works.png` and slide 19
`santa_claus_pi_harness.webp`. Moving the HTML without the images leaves holes on those
slides.

## The images

Five illustrations are WebP at 2560×1440, 1.2 MB together. They were 33 MB of 5440×3060
JPEG until the deck was published.

The source images were 5440px wide, and the deck never displays one larger than about
1400 CSS px — the plates are capped by height (`min(54vh, 580px)` and friends), so a taller
viewport does not make them wider. 2560 is roughly 2× the widest rendering, which keeps them
sharp on a retina projector and costs a fifth of the pixels.

`cwebp -q 82 -m 6 -resize 2560 0` on each. Quality 82 was chosen by looking: the smallest
label in the extended ReAct plate (*Host Resources & Enterprise Context*) is still crisp at
display size. Nothing was sharpened, and no alpha channel was needed.

**The sixth image stays PNG.** `how-box-works.png` is the Strands Box figure, and its caption
says *reproduced unmodified* with a licence reference. Re-encoding it would make that
sentence false, and it is already only 50 KB — the same size as the WebP would be.

Keep the originals outside the repository if you ever need to re-export. Re-encoding from
the 2560px WebP loses the source detail, and the files no longer exist in git history except
as JPEGs in commit `ee2ed44`.

## Navigating

`Page Down` and the space bar scroll exactly one slide. So do the `Previous` and
`Next` links in each footer, which also work with `Tab` and with a presentation
clicker. A scrollbar is visible, so you can drag it if a link fails.

There is no JavaScript, therefore no keyboard handler for arrow keys and no
fullscreen toggle. Press `F11` (or `Ctrl`+`Cmd`+`F` on macOS) for fullscreen.

The cover used to carry a numbered table of contents that doubled as the only
jump-to-slide navigation. It is gone: nobody reads a contents page for a talk they are
already sitting in, and it made the first thing on screen a list instead of a title.
`Page Down` and the footer links remain, so the deck is still walkable in both
directions. There is no longer any way to jump to a slide — that was a debugging
convenience, not a presenting one, and the browser's own scrollbar covers it.

## What is on each slide

| Slide | Title | State |
|---|---|---|
| Cover | From text to action |  |
| 01 | What you see: a question, and an answer | written |
| 02 | Introduction: from text to action | written |
| 03 | The agentic loop: what we mean by “agent” | written |
| 04 | ReAct: think, act, observe | written |
| 05 | What the LLM has to learn, and what the harness has to build | written |
| 06 | The setup: your first prompt | written |
| 07 | The request, as it actually leaves your machine | written |
| 08 | Turn 1: the LLM asks for an action | written |
| 09 | Turn 2: the search, through an MCP server to bioRxiv | written |
| 10 | The final turn: the LLM stops, or a limit stops it | written |
| 11 | The loop extended: tools, MCP servers and skills | written |
| 12 | Where a tool, a skill and an MCP server each land in the request | written |
| 13 | What each one costs, and what each one grants | written |
| 14 | What runs where, and under whose permissions | written |
| 15 | What an agent can do and see | written |
| 16 | “My harness asks before it acts” | written |
| 17 | Putting it in a box: a policy with kernel enforcement | written |
| 18 | References and further reading | written |
| 19 | Thanks, and good luck | written |
| — | Example slide: the pieces | reference sheet, delete before delivery |

Slides 01 to 11 and 12 to 19 are all written. The deck has no placeholder slides.

The reference sheet comes last and is the one slide that is not delivered. Its footer says
so — *reference sheet · not delivered* instead of a number — and nothing links to it. That is why the deck's own footers read `/ 19` while the HTML holds twenty-one sections:
nineteen numbered slides, the farewell, and the sheet.

Delete the sheet when the deck is done. Nothing else refers to it, so removing the section
is enough; no renumbering follows.

### The opening eleven

01 shows the observation — a question, an answer, and a date no text-only system
could know — and stops there. The explanation waits for 02. Do not merge them; the
question has to sit unanswered in the room for a moment or the point is lost.

02 answers it: three panels, the harness in the middle, seven numbered steps.

03 asks the next question, which is *when* rather than *where*, and answers it with
the loop as a program. It is the slide that earns the word **agent**, so the word does
not appear before it.

04 names the pattern. It comes after the pseudocode on purpose: the audience needs the
loop as a program before it can usefully learn that the loop has a name. ReAct also
explains the one line in the pseudocode that does real work — "decides the next step" —
as a thought, an action, and the result of that action.

05 splits the machinery in half: what had to be trained into the LLM, and what is
ordinary code in the harness. It exists to stop the audience leaving with the idea that
the intelligence and the action are the same thing.

06 opens the request itself. Four parts go into one message, and only the last one came
from the person. It is where the deck stops describing the outside of the machine and
starts showing what is inside it.

07 is the same thing one level lower: the actual JSON body, with the system prompt,
the tool list and the message array in their real positions.

08 and the slides after it are the live example, one turn each. The turn card repeats,
so the audience reads a pattern rather than a new figure every time.

09 leaves the wire format behind. Turn 1 earned the JSON; by turn 2 the audience
understands that the LLM emits a named call with arguments, so the slide spends its
space on what happens *after* the decision. Two boxes: the hops of one MCP call, each
labelled with who performs it, and the reply that lands in the context — titles and
DOIs, four of them, and a count.

The numbers on that slide are real. bioRxiv's API reports 286 records posted or
revised on 7 December 2026, 16 of them under `immunology`; the four titles and DOIs
are from that reply. If the date changes, re-run the query in the README's
*Refreshing the bioRxiv numbers* section rather than inventing plausible ones.

11 is the bridge to the rest of the deck. It shows the same loop as slide 04 with a
panel added: tools and APIs, MCP servers, skills and workflows. The claim is narrow and
deliberate — all three reach the LLM as text in the request, so choosing one is still a
tool call and running it is still the harness. Slides 12 and 13 then take the three
apart: where each one lands in the request, and what it costs there. Do not put the
mechanics here; this slide is the map, not the territory.

10 closes the loop that slide 03 opened, but it does not close it the obvious way.
The correction that shaped this slide: what ends an agent run is not "a reply with no
tool call". It is the stop signal every reply carries — `end_turn`, `tool_use`,
`max_tokens`, `refusal`, and the others a provider adds. The harness reads that field
and branches on it.

So the slide is a ledger: signal on the left of the table, what the harness does with it
on the right. `tool_use` sends it round again. `end_turn` ends the run.

That last row is the one that gets argued about, and the argument is worth having on
the slide rather than in the corridor. When an LLM needs something from the person, it
normally asks in prose and stops: `end_turn`, run over, and whatever the person types
next begins a new run. So "continue because a human must answer" is not a second way to
stay inside the loop — the loop has already been left.

A harness can keep the turn open, but only by giving the LLM a tool whose job is to ask.
Then the request arrives as `tool_use`, the harness shows it to the person, and the
answer goes back as the tool result.

That is deliberately not on the slide. A question tool is a harness extension, in the
same family as a task or subagent tool: useful, common, and not needed to understand the
loop. Putting it in the ledger would have implied that pausing mid-run is part of the
mechanism. It is not. The ledger stays four signals long, and the footnote that used to
explain the exception is gone.

The limits the harness imposes stay, but they moved into the note. They are not stop
signals from the LLM; they are the harness's own terms, and putting them in the same
table would have implied the LLM chooses them.

One trap, learned the hard way: do not describe those limits as something the LLM
"never sees". It does see `max_tokens` — the number travels in every request. What it
cannot do is count its own remaining budget, observe how many turns have gone, or lift
a limit. Say *the harness enforces it*, which is true, rather than *the LLM never sees
it*, which is not.

## The four illustrations

Four images, all 5440×3060 (the first three 16:9, the approval cartoon 16:9 too), all
made with AI assistance. Slide 04 uses the plain loop, slide 11 the extended one, slide 14
the boundaries, slide 16 the approval cartoon. Slide 17 uses a fifth image, which is not
one of these: `how-box-works.png` is a diagram borrowed from Strands Box and is covered in
its own section below.

They are placed differently on purpose.

* **Slide 04** (`.figure-split`, 1.6fr : 1fr) shares the row with a short lead, three
  glosses and the citation. The plain loop has few labels, so it survives at 840px wide
  at 1600px viewport.
* **Slide 11** (`.figure-split.is-plate`, 2fr : 1fr) gives the plate two thirds, because
  its right-hand panel carries a dozen small capability names — *Custom Code & Scripts*,
  *Remote Repos*, *Frontend / Backend*, *Multi-step Workflows*. At the 1.6 ratio those
  landed at a size nobody in the back row could read. Do not shrink it back.
* **Slide 14** (`.figure.is-plate`, full width, centred) is alone on its row, because the
  artwork already has three columns of its own. A sentence beside it would have been a
  fourth column, competing with the figure for the reader's first glance. The conclusion
  goes under the plate as a `.callout.is-wide`.

`.figure-split .callout` exists because the conclusion on slide 11 would otherwise
render at the pull-quote size `.callout` carries by default, which beside an image
reads as a second paragraph in a heavier dress. The override sets it to body size.

Both images sit inside a 1px `var(--rule)` hairline on white. That is all this deck can
do for artwork with its own palette and its own typeface: give it a frame and get out of
the way.

## The boundaries figure

Slide 14 carries `agentic_loop_react_overview_network_boundaries.webp` as a plate across
the slide, with the conclusion as a `.callout.is-wide` underneath.

```html
<figure class="figure is-plate">
  <img src="agentic_loop_react_overview_network_boundaries.jpg" alt="…">
  <figcaption>Figure: runtimes and ownership boundaries, …</figcaption>
</figure>
```

An earlier version of this slide drew the three zones as CSS panels — your machine, a
server, the provider — with a nested box for what the harness starts. The artwork does
that job better, and it adds the two dashed network boundaries the hand-built version
never showed. What the panels said is now the caption and the callout.

The slide deliberately has no lead paragraph. With a full-width plate there is no room
for one, and the callout is the sentence the room needs: *the harness, and everything it
starts, runs as you; a remote server runs on the credential you gave it; the LLM runs on
your account, under terms you did not write.*

`.figure.is-plate img` is capped at `min(54vh, 580px)`. Larger and the slide grows past
its own viewport; smaller and the annotations inside the artwork — *Secure API / HTTPS*,
*MCP Protocol over SSE / Network / stdio* — stop being legible at the back of a room.

The old `.zones` / `.zone-*` rules are gone, not left unused.

## The exposure ledger

Slide 15. Five rows: an ordinary command on the left, what it hands over on the right.

```html
<div class="expose">
  <div class="expose-head"><span>an ordinary command</span><span>what it hands over</span></div>
  <div class="expose-row">
    <code class="expose-do">cat ~/.ssh/id_ed25519</code>
    <span class="expose-then">the private key, printed into the context, …</span>
  </div>
  …
</div>
```

It is the ledger idiom from slide 10 as a list rather than a `<table>`. The left column
holds commands of very different lengths, and a table would have padded them all to the
width of the longest.

`.expose-do` clears the global `code` rule's surface chip, its padding, and its border.
Five grey chips stacked in a column is a lot of paint for no added meaning — the
monospace and the header row already say what the column is. If you add a sixth row, keep
it chip-free.

Four rows are plain, and one is bold: `pbpaste`, marked `.expose-row.is-keep`. It is the
only row where the *absence* of a permission prompt is the whole point — every other
command is at least an act the person could have anticipated, and one of them raises a
dialog. The clipboard asks nothing, and the thing on it may well be the password that was
copied out of a vault two minutes earlier.

Keep it to one accent. If every row is emphasised, none is, and the ledger loses the
plainness that makes it read as an inventory of ordinary commands rather than a list of
attacks.

The `git push` row was here first and was replaced by `pbpaste`. Pushing with a key that
was never printed is the more subtle point, but it needs a paragraph to land; the
clipboard needs none, because everyone in the room has a password on it right now.

### What this slide has to do

The audience arrives knowing where the boundaries are (slide 14) and leaves knowing why
they matter. The chain is four links long, and every one has to be said:

1. The harness is a program the person started, so it runs with their name.
2. Every tool it runs inherits that name.
3. So the agent can read and write everything the person can, with no exploit involved.
4. An LLM choosing those steps is what is new — not a broken permission model.

The last link is the one the slide risks losing. If the room leaves thinking "agents have
a vulnerability", the security part that follows is aimed at the wrong target. The
callout says it in one sentence; do not cut it down to a warning about prompts.

**Held back on purpose:** the approval dialog. It is the strongest move available on this
slide — the person answering the prompt is the person who wants the run to continue — and
it is the opening statement of the next one. Putting it here spends it early, and then
the next slide has to reach for something weaker. The callout therefore stops at "an LLM
chooses the steps" and leaves the dialog hanging.

The note under the callout carries the remaining surprise: `ssh-agent` signs without
revealing the key. Keeping a secret out of the prompt is not the same as keeping it out
of reach.

## The approval slide

Slide 16 answers the claim the room makes at every workshop: *my harness asks before it
acts, so I am in control.* The claim is in the slide title, in quotation marks, because
it is what somebody in the room is thinking. The slide does not quote it back below the
title — doing both said the same sentence twice.

```html
<div class="claim">
  <div class="claim-say">
    <p class="statement">Approve every call, and you have not made the agent safe.
      You have made yourself the slowest part of it.</p>
    <p class="figure-note">…</p>
  </div>
  <figure class="figure">…</figure>
</div>
<p class="verdict">…</p>
```

`.statement` is the largest text in the deck after the cover title, at up to 46px,
because this is the one line that has to survive a person who has mentally disagreed and
stopped listening. It carries no border: there is nothing to separate it from, now that
the quoted claim is gone.

The `.figure-note` under the statement does the arithmetic: 34 tool calls in nine
turns, so one task becomes 34 questions. Do not replace that number with a round guess —
the whole force of the note is that it is a real count from a recorded session.

Note which session. It is the digest run recorded in
`session-technical-log-google_scholoar_digest.md`, not the bioRxiv illustration on slides
08 and 09, which has two tool calls. Say "the recorded session this deck draws on", not
"the run in this deck", or the slide contradicts the two-turn example the audience has
just watched.

The `.verdict` closes it and hands over to containment: *the runs worth handing over are
the long ones; the long ones are the ones nobody sits through.* It spans the full width
under both columns, via `.claim + .verdict`, so it closes the pair rather than the left
half.

### The approval cartoon

`human_stressed_harness_approval.jpg` shows the answer to the claim: a person at a desk
at night, buried in dialogs, with *real work 0% done* on a sticky note. It is comic in
form and not in content, which is exactly the register this slide needs — the room
laughs, then recognises the desk.

Layout is `.claim`: the statement in the left column, the artwork right, the verdict
running under both.

```html
<div class="claim">
  <div class="claim-say">
    <p class="statement">…</p>
    <p class="figure-note">…</p>
  </div>
  <figure class="figure">
    <img src="human_stressed_harness_approval.jpg" alt="…">
    <figcaption>…</figcaption>
  </figure>
</div>
<p class="verdict">…</p>
```

The ratio is 1fr : 1.2fr — the artwork gets the larger half, because its speech bubbles
carry the argument and have to be readable. The statement stays at up to 46px, which is
smaller than the 56px it could take alone. That is the trade: the slide needs both, and a
stacked layout made it 1293px tall at 1920.

The alt text lists the bubbles verbatim (*Allow? Approve? Grant permission?*) because
that enumeration is the content. If you swap the image, rewrite the alt text as a
description of what the person is being asked, not as decoration.

## Tools, skills and MCP

Two slides, and they answer two different questions that the audience asks in one
breath. Slide 12 shows *what the LLM actually receives*. Slide 13 shows *what that costs,
and what it grants*.

### Slide 12 — one request, three arrivals

The slide is an annotated request body, the same component slide 07 uses, cut down to the
two fields that matter.

```html
<div class="pseudo is-code">
  <p class="pl"><span class="pc">  <span class="k">"system"</span>: "You are a research
    assistant. …</span><span class="pn"></span></p>
  <p class="pl"><span class="pc">     Skills available:</span><span class="pn">the skill index: one</span></p>
  <p class="pl"><span class="pc">     immunology-review — Apply immunological nomenclature</span><span class="pn">name and one line;</span></p>
  <p class="pl"><span class="pc">       and evidence standards to a claim. Use when the task</span><span class="pn">the body stays</span></p>
  <p class="pl"><span class="pc">       concerns immune cells, cytokines or vaccine data. …",</span><span class="pn">on disk</span></p>
  …  "tools": [ bash, search_preprints ] …
</div>
```

The point the geometry makes: the skill is *above* the tool list, in the system prompt,
and the two tool entries below it are indistinguishable in shape. That is the claim —
one of the three is not like the other two, and you can see it in the indentation.

Two facts the slide states and nothing more, because both have been corrected once
already in this project's notes:

* **A skill sends its name and one line, not its body.** The body loads when the
  description matches, which is why a skill can be installed and cost almost nothing.
  Anthropic calls this progressive disclosure and documents it in three levels.
* **An MCP server's tools arrive in the same shape as a built-in tool.** The name may
  carry a prefix — `mcp__bioRxiv__search_preprints` in one harness, `search_preprints` in
  another — so the name *may* say where a tool came from, but nothing in the schema has
  to. Write "only the name may say where one came from", not "the LLM cannot tell": the
  second is false as soon as a harness prefixes.

**The callout changed with the example.** It used to say the skill "grants nothing until a
tool reads it". With a review skill that clause is weaker than it should be, because
nothing needs reading: the skill is used the moment the LLM writes. It now says the skill
adds know-how only, and cannot do anything the tools below it cannot already do. Same
claim, and it survives both examples.

### Why the skill is not `pdf-extract`

The first version of slide 12 used a PDF-extraction skill, which is the example every
skills announcement leads with. It is the wrong example here, and the reason is the
slide's whole point.

A PDF skill only means anything if a file tool already exists to run it. Its body says
*use pdfplumber, then read the tables* — instructions for a tool the audience cannot see on
this slide. The curious listener asks the wrong question: does the skill bring the tool?
It does not. A skill shapes the judgement of a model that already has the tool, so the
example teaches nothing about the boundary the slide draws.

`immunology-review` does. It adds no action at all: it changes what the LLM calls a cell
population, which evidence it treats as sufficient, and when it should ask for a control
instead of asserting a mechanism. Nothing in the tool list changes. That is exactly the
distinction the slide needs — the skill lives in the prose and grants nothing, and it is
visible as *not* being in the `"tools"` array.

It is also the better illustration for this audience. A room of computational biologists
recognises the review standards and knows a good immunology skill from a bad one, so the
one line that the index carries is a line they can evaluate.

Keep the shape, though. A real skill description does say what the skill does and when to
use it, in that order, because that one line is the only thing the LLM matches on. Write
both halves: *apply immunological nomenclature and evidence standards* is what it does;
*use when the task concerns immune cells, cytokines or vaccine data* is when.

### Slide 13 — a table, and the overlap

Three rows, four columns, and the only table in the deck set at body size.

```html
<table class="table is-wide">
  <caption>Sent with the request, on every turn, for as long as it is installed</caption>
  …
</table>
```

`.table.is-wide` exists for this slide. At the default table size — `--fs-small`, meant for
captions and cells inside a figure — the four columns filled two thirds of a projector
width and could not be read from the back. The class raises the table to `--fs-body`, drops
the `96ch` cap, and turns the row label into a `<th scope="row">` so the first column is
bold without a `<td>`-only weight rule. Keep it: the table *is* the slide.

The verdict is the sentence the audience should leave with, and it resolves the overlap
they are about to ask about:

> A skill is not a tool. An MCP server is a delivery route for tools. That is where the
> overlap comes from: connecting a server adds tool definitions you did not write.

An earlier draft said "if you count a tool as a capability, the MCP server is the same
thing through a different door". It was cut: true, and it taught nothing, because the
audience had just been shown the door in the diagram above it.

## The box figure

Slide 17 carries `how-box-works.png`, the diagram from the Strands Box README. It is not
one of the deck’s own illustrations and must not be redrawn to match them: it is a borrowed
figure, reproduced unmodified, and its job is to show what the project actually draws.

```html
<figure class="figure is-plate is-band">
  <img src="how-box-works.png" alt="…">
  <figcaption>Figure: how Strands Box works (strands-agents/box on GitHub), reproduced
    unmodified <a class="ref" href="#s18">7</a>. …</figcaption>
</figure>
```

`.is-band` exists for this one plate. At full width the figure would stand 500px tall at
1600px viewport and push the callout off the slide, because the source is 1600×590 — a wide
band, not a 16:9 picture. Capping its **width** at 980px instead of its height keeps it at
363px tall from 1280px up, which both fits the slide and keeps the smallest label in the
artwork above 16px on screen. Do not swap it back to `.is-plate` alone.

The cap is on the `figure`, not on the `img`: `.is-band` sets `max-width` and
`margin-inline: auto` on the figure and pins `align-items: flex-start`, so the plate and its
caption share one left edge. Capping only the image left a centred plate with a caption
floated inward from it, which read as a caption to the page rather than to the figure.

The caption describes the figure and points at the reference. The repository slug,
`strands-agents/box`, sits in the caption in parentheses, because a talk that names a
project has to say where the project lives. Everything longer than the slug — title,
licence, the file the figure came from — is entry 7 on the references slide, not under the
plate. That was deliberate: four lines of licence text under
a diagram made the slide read as a legal notice. The `.ref` marker is the whole of what the
figure now owes the reader.

An earlier version carried a `<span class="cite">` with the full source inline. The rule is
gone from `theme.css`; if a future figure genuinely needs its source on the same slide, write
a `.note` rather than reintroducing a one-off class.

The alt text is a description of the mechanism, not of the picture. It says requests reach
files, commands, the network and MCP tools *only through Box*, which is the claim the drawing
makes.

### What the callout is allowed to claim

The callout says the policy is compiled into kernel restrictions, and names the two
mechanisms: Seatbelt on macOS, namespaces and seccomp on Linux. Both are from the project’s
own design pages (`docs/design/macos-enforcement.md`, `docs/design/linux-enforcement.md`),
not from the README front page.

It also keeps the caveat, in one clause: what the agent writes into your project is still
yours to check. That is Strands Box’s own `docs/cli/limitations.md`, and it is the same
warning as slide 15 — the box bounds what the agent can reach, not what it leaves behind.
A box slide that ends on "and now you are safe" would undo the previous four slides.

Three claims were deliberately not made:

* **That the policy is checked by a program inside the box.** Box's engine sits outside the
  agent, and the harness runs inside the restrictions. Saying "Box checks every request"
  without that ordering leaves the audience thinking the harness could be talked out of it.
* **That this replaces a virtual machine.** It does not, and storyline slide 11 says a VM
  remains the default for work that matters. The deck ends the security arc on a mechanism,
  not on a verdict.
* **That policies are mature.** They are not, in this project or anywhere else: a policy
  language, a profile format, and a pack system are all new, and the limitations page is
  longer than the feature list. Say "policy" as a direction, not as a solved problem.

Strands Box itself is preview software, Apple silicon and Linux ARM64/x86-64, Apache-2.0.
If the audience asks whether it is production-ready, the honest answer is the project's own:
read `docs/cli/limitations.md` first.

## The farewell slide

Slide 19 is one illustration, its caption, and the deck's own navy ground. There is no
text of argument on it: eighteen slides have already made the argument, and a summary line
here would be the nineteenth attempt at the same sentence.

```html
<section class="slide close dark" id="s19" style="--at: 100.00%">
  <div class="slide-head"><h2 class="slide-title">Thanks, and good luck</h2></div>
  <div class="slide-body">
    <figure class="figure is-close">
      <img src="santa_claus_pi_harness.jpg" alt="…">
      <figcaption>Figure: four models in one harness, and someone still holding the
        reins. Made with AI assistance from a human prompt.</figcaption>
    </figure>
  </div>
  …
</section>
```

`.close` is the dark ground it shares with the cover, and `.dark` restates the footer ink
for that ground. `.figure.is-close` centres the plate and caps it at 66vh, and its caption
is the only element on the slide whose ink is not `--ink-muted`: that grey is measured
against paper, so on navy it would have failed.

The caption does the work the picture cannot. The artwork's joke is that the reindeer are
named after models — *Sonnet*, *Mistral*, *Astra* — and that each wears a small pi badge,
while Santa holds the reins. A room that misses the joke sees reindeer. One line names it,
and attributes the picture in the same breath, because every plate in this deck is
AI-generated and says so.

`santa_claus_pi_harness.jpg` is 5440×3060, made with AI assistance, and is not one of the
four illustrations above: it illustrates nothing, which is the point of a farewell slide.

## Sources and the references slide

No slide carries a citation beyond a number. The numbered list is slide 18, and every marker
in the deck is a link to it.

```html
<p class="note">MCP, the Model Context Protocol, is how a harness calls tools that another
  program advertises <a class="ref" href="#s18">4</a>. This server needs no key.</p>
```

```html
<ol class="refs">
  <li>
    <p class="refs-what">MCP, the protocol slide 09 goes through.</p>
    <p class="refs-cite">Model Context Protocol. <cite>Specification, 2025-06-18.</cite>
      modelcontextprotocol.io/specification/2025-06-18</p>
  </li>
  …
</ol>
```

`.ref` is mono and small, raised by `position: relative; top: -0.42em` and not
`vertical-align`, and carries no underline, so it reads as a lookup key rather than as a
link in the sentence.

The raise is done with a position offset on purpose. `vertical-align: super` lifts the
glyph without telling the line box, so the marker sat visibly above the baseline while the
line still grew to accommodate it: on slide 04 the footnote appeared to hang below the line
it belonged to. An offset moves the glyph and leaves the line box where it was. `.refs` is a two-column grid of
`refs-what` (serif, what the source is for) over `refs-cite` (mono, the lookup string),
numbered by a CSS counter. Two columns are not decoration: eight entries in one column ran
past the viewport at every width above a laptop.

Seven entries, each of which a slide actually cites:

| # | What it backs | Slide |
|---|---|---|
| 1 | The ReAct paper — the loop and the names of its steps | 04 |
| 2 | The same three steps as reason, act, observe, in vendor docs | 04 |
| 3 | The request body, and the stop-signal field under two names | 07, 10 |
| 4 | The MCP specification | 09, 13 |
| 5 | Skills: description in the prompt, body loaded on activation | 11, 13 |
| 6 | The bioRxiv counts and the query that produced them | 09 |
| 7 | The Strands Box figure, and the two kernel mechanisms | 18 |

Two rules held while trimming. **A source never appears twice**: Anthropic's and OpenAI's
stop-reason docs were two entries until slide 10 was cut to one marker, so they became one
entry. **A marker never points at nothing**: the check in the verification script counts
`.refs > li` and fails any `.ref` whose number is out of range.

When a slide gains a claim that needs a source, add the entry and renumber. The markers are
literal numbers, not generated, because there is no JavaScript — so a renumbering is a
search-and-replace across `index.html`, and the range check is what catches a miss.

## Refreshing the bioRxiv numbers

Slide 09 states 286 records for 7 December 2026 and 16 of them in immunology. Both
come from bioRxiv's public API, and both will change if the example date moves.

```sh
curl -s "https://api.biorxiv.org/details/biorxiv/2026-12-07/2026-12-07/0" \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['messages'][0])"
```

That reports `total: 286` and `count: 30` — the API pages in rows of 30, so 286 is
the total for the day and 30 is one page. The category filter is not an API feature:
appending `/immunology` to the path is accepted and ignored, and the response still
carries `category: "all"` with its first row from animal behaviour. The MCP server
therefore filters client-side, which is why slide 09 credits the count of 16 to *the
MCP server* and the 286 to *bioRxiv*.

To get the 16, walk the pages and filter on each record's own `category` field:

```sh
python3 - <<'PY'
import json, urllib.request
base = "https://api.biorxiv.org/details/biorxiv/2026-12-07/2026-12-07/"
first = json.load(urllib.request.urlopen(base + "0", timeout=30))
total, rows = int(first["messages"][0]["total"]), list(first["collection"])
for cursor in range(30, total, 30):
    rows += json.load(urllib.request.urlopen(base + str(cursor), timeout=30))["collection"]
immunology = [r for r in rows if r["category"] == "immunology"]
print(len(rows), "records,", len(immunology), "in immunology")
for r in immunology[:4]:
    print(r["doi"], r["title"])
PY
```

Four of those titles are on the slide. Keep them verbatim — a shortened title is still
a quotation — and keep the DOIs, because they are what makes the list checkable.

## Adding content to a slide

The body of each slide is an empty `<div class="slide-body">`. Put blocks in it in
the order you want them read; the shell handles the spacing.

```html
<div class="slide-body">
  <p class="lead">The opening sentence, set larger.</p>

  <div class="prose">
    <p>Body copy at a readable measure.</p>
  </div>

  <ol class="steps">
    <li>The model produces a request. Nothing has run yet.</li>
    <li>The harness checks it and executes it.</li>
  </ol>
</div>
```

Available blocks:

| Class | Use it for |
|---|---|
| `.lead` | The one sentence that opens a slide |
| `.prose` | Paragraphs; also holds `.bullets` |
| `.bullets` | Unordered points, square markers |
| `.steps` | Numbered points, **only** where the order carries meaning |
| `.code` | Machine output; put `<code>` inside a `<pre>` |
| `.table` | Four or more rows of tabular fact; a `<caption>` says what it is |
| `.split` | Two columns, stacking below 760px |
| `.callout` | A remark beside a figure, or the take-home with `.is-takeaway` |
| `.verdict` | The take-home under a figure; same clothes as `.is-takeaway` |
| `.boundary` | The two-zone figure: LLM outside, harness inside, arrows between |
| `.transcript` | A question, a reply, and who said what |
| `.thread` | The same exchange with the machinery left in: two lanes and a rail |
| `.col` | A single narrow column when the slide holds one short argument |
| `.ramp` | The palette, as swatches |
| `.who` | A named actor as a chip: `.is-harness`, `.is-llm`, `.is-you` |
| `.ref` / `.refs` | A citation marker, and the references slide it points at |
| `.table.is-wide` | A table that is the whole slide, at body size |
| `.cover` / `.close` | Dark slides; add `dark` so the footer stays legible |

Inline `<code>` handles a tool name, a flag or a path mid-sentence.

## The transcript

A conversation drawn the way a chat application draws it. Two sides, two grounds,
one squared corner each, and a speaker line above every bubble. The sides are
structure: they are how a reader tells what a person typed from what came back,
before reading a word.

```html
<div class="transcript">
  <div class="turn is-you">
    <span class="turn-who">You</span>
    <p class="turn-said">What is today’s date and current time?</p>
  </div>
  <div class="turn is-app">
    <span class="turn-who">The app</span>
    <p class="turn-said">Today is Monday, 8 December 2026 …</p>
  </div>
</div>
```

`.is-you` puts the bubble on the right in `--blue` with white text (7.08:1).
`.is-app` puts it on the left on `--surface` with `--navy` text (11.55:1). Both
grounds are measured, so neither needs re-checking when the palette moves.

`.turn-trace` is a third variant for the line an application prints when it runs
something. It is styled as evidence, in mono and without a bubble, so use it where
the mechanism is the subject and leave it out where the mechanism is still the
secret. Slide 01 leaves it out deliberately.

A bubble column also caps the width of what a slide can say. That is a useful
constraint on the hook slide, where the two turns should read as an exchange rather
than as paragraphs.

## The thread

Slide 02's figure, and the deck's main structural claim: the harness is the middle.
Three panels — You, the harness, the LLM — with one numbered step in each panel for
every message that crosses.

```html
<div class="thread">
  <div class="frame frame-you">
    <span class="frame-head">You
      <span class="frame-where">in the application</span></span>
    <div class="thread-item is-out">
      <span class="thread-tag">1 · you send the prompt</span>
      <div class="turn is-you"><p class="turn-said">…</p></div>
    </div>
    <div class="thread-item is-in">
      <span class="thread-tag">7 · you get the answer</span>
      <div class="turn is-app"><p class="turn-said">…</p></div>
    </div>
  </div>

  <div class="frame frame-harness">
    <span class="frame-head">The harness
      <span class="frame-where">a program on your computer</span></span>
    <div class="thread-item no-cross">
      <span class="thread-tag">4 · the harness runs it</span>
      <p class="thread-card is-run">…</p>
    </div>
  </div>

  <div class="frame frame-llm">
    <span class="frame-head">The LLM
      <span class="frame-where">at the provider, over the network</span></span>
    <div class="thread-item is-out">
      <span class="thread-tag">3 · it asks for the command</span>
      <p class="thread-card is-text">…</p>
    </div>
  </div>
</div>
```

### Which way an arrow points

Two classes, and they are about direction of travel, not about which side of the
page the item sits on:

| Class | Meaning | Head position |
|---|---|---|
| `.is-out` | Content leaving this panel; the head marks where it is going | Far end of the stub |
| `.is-in` | Content arriving here; the head marks this panel's own edge | This panel's edge |
| `.no-cross` | The step happened inside one panel; no arrow at all | — |

They name the direction of travel, not the panel they point at. Naming them after a
destination guarantees drift: the same message is outgoing from here and incoming
there, and half the heads end up on the wrong end of the line.

The stub is 3px and the head 13px wide. That is deliberate: at three metres the
direction of travel is the information, and a hairline does not survive a projector.

### The arrow has to end where the panel begins

`--cross-w` is the shaft's length, and getting it wrong is invisible until you look
closely, because the error is one pixel:

```css
--cross-w: calc(var(--thread-gap) + var(--lane-pad) + 1px);
```

An arrow runs from one panel's **content** edge to the next panel's **border-box**
edge. That is three terms: the gap, the padding it has to cross, and the 1px border
it has to reach. Leaving the border out ends every shaft one pixel short, and the
gap reads as a near miss rather than a joint.

The head is a separate problem, and it has two answers because the two cases end
in different places:

| Class | Apex lands on | Offset |
|---|---|---|
| `.is-out` | the far end of the shaft | `-1 * var(--cross-w)` |
| `.is-in` | **this** panel's content edge | `-1 * var(--head-w)` |

`.is-in` used to be offset by 2px, which put eleven pixels of arrowhead on top of
the bubble's reading edge. Backing it off by the head's own width puts the apex on
the content edge and the base in the padding, in the empty strip beside the card,
so the arrow touches the panel without touching its content. `--head-w` is declared
on `.thread-item` for exactly this reason: the base offset and the border width are
the same number, and stating it once means they cannot drift apart.

`margin-top: -1.5px` centres the 3px shaft, not `-1px`. One and a half pixels is
half the height; a whole pixel leaves the shaft half a pixel above the head's
centre line, which is visible at 4× zoom and not otherwise.

### Panels

`align-items: stretch` makes the three panels one height, so the flow reads across
rather than down. Two rules place the ends of the exchange:

- The harness panel's single step is centred vertically, opposite the middle of the
  exchange.
- The answer, `.frame-you > .thread-item:last-child`, is pushed to the foot of its
  panel. The gap above it is the journey the prompt took, drawn to scale.

`.is-text` marks anything the LLM produced: pale ground, blue reading edge. `.is-run`
marks a terminal: navy ground, the command in `--on-navy-muted` and the output in
yellow, because the output is the one fact the LLM could not produce.

Below 900px the three panels stack, the harness moves to the middle of the stack, and
the arrows disappear.

## The supplied illustration

Slide 04 carries the ReAct artwork as an image, not as a redrawn figure. It is one of
two places in the deck where the type and the palette belong to somebody else, so the
slide does the only two things it can: gives the picture air, and puts a hairline around
it so it reads as a plate rather than as a floating rectangle of white.

```html
<div class="figure-split">
  <figure class="figure">
    <img src="agentic_loop_react_overview.jpg" alt="…">
    <figcaption>Figure: the ReAct loop. Made with AI assistance …</figcaption>
  </figure>
  <div>
    <p class="lead">ReAct names the parts of the loop we just wrote
      <a class="ref" href="#s18">1</a>.</p>
    <p class="figure-note">The thought is the LLM reasoning. …</p>
    <p class="note">Google Cloud describes the same three steps as reason, act, observe
      <a class="ref" href="#s18">2</a>.</p>
  </div>
</div>
```

`.figure-split` puts the picture left and the sentence right, which lets the image use
the height available instead of being capped by it. Below 900px the two stack. See *The
four illustrations* above for why slide 11 uses the wider `is-plate` ratio.

The right-hand column is what ties the artwork's vocabulary to the deck's: *the thought
is the reasoning you never see, the action is the tool call from the request body, the
observation is what the harness hands back.* Without that, the figure introduces three
new words and no bridge to slides 03, 06 and 07.

### What the two credits say, and why

The image is not from the paper. It was made with AI assistance from a human prompt, so
the caption under the plate says exactly that, and nothing else:

> Figure: the ReAct loop. Made with AI assistance from a human prompt.

The paper is credited separately: a `.ref` marker sits at the end of the lead sentence, and
entry 1 on the references slide names it in full. The second note credits Google Cloud's
wording to entry 2. The two are never merged, because attributing an illustration to a
publication it never appeared in is exactly the error a citation exists to prevent.

An earlier version wrote the whole citation into the right-hand column, beginning *The
pattern:*. It was correct and it was clutter: three lines of bibliography beside a picture
in a room that reads by glancing. The marker carries the same information to whoever wants
it and costs the slide one character.

Slides 11 and 14 carry no marker at all, because those artworks illustrate nothing in the
literature: one is the same loop with a panel of capabilities added, the other is a diagram
of runtime boundaries. Their captions name the subject and the AI assistance, and stop
there.

## The loop, as pseudocode

Slide 03. The claim is a claim about control flow, so it is written as control flow.
A diagram of a loop has to draw the same edge twice and hope the reader joins the two
ends; a program states it once. The audience reads code for a living, so nothing here
is a metaphor.

```html
<div class="pseudo">
  <p class="pl"><span class="pc is-key">repeat:</span><span class="pn">the harness, on its own</span></p>
  <p class="pl"><span class="pc">    reply = send context to the LLM</span><span class="pn">the harness</span></p>
  <p class="pl"><span class="pc">    if reply is a request for an action:</span><span class="pn">the LLM decided</span></p>
</div>
```

Each line is `.pl`: a grid of the program (`.pc`) and who performs it (`.pn`). The
program is `white-space: pre`, so the indentation is the structure and no separate
step markup is needed. The right-hand column is what makes the figure an argument
rather than a listing — it shows that the harness owns the loop and the LLM only
supplies the decision inside it.

`.is-key` marks `repeat`, the one line that says this whole block happens more than
once. It is the only coloured text in the block; everything else is `--ink` on
`--surface` at 11.55:1.

Two earlier attempts drew the loop as arrows: first as a row of two arrows with a
header, then as a circular border with arrowheads on it. Both were rejected. Arrows
have to be joined, and joins drift at some viewport widths; code has no joins.

## Who does each line

Slide 03's right-hand column names the actor for every line of the loop. Written out as
words it read *the harness, the harness, the harness, the LLM decided, the harness* — five
repetitions on a slide whose subject is the loop, not the actor.

```html
<p class="pl"><span class="pc">    result = run it on this machine</span>
  <span class="pn"><span class="who is-harness">harness</span></span></p>
```

A chip carries the same naming in a fifth of the width, and the repetition turns into the
argument: the eye sees the harness win the column, and the two light `LLM` chips stand out.

**The block ends near its content, and the chips sit close to the code.** The first version
was a full-width panel with the chips right-aligned against its sliding edge. Measured at a
1600px viewport, the longest code line ended at x=892 and the chips began at x=1362: 470px
of empty panel between a line and the name of its actor. A reader had to trace across it,
which is the one thing the column exists to make unnecessary, and the gap grew with the
slide.

`.pseudo.is-loop` is now the same shape as `.pseudo.is-code`: one grid for the whole block,
`display: contents` on each row, `width: fit-content`. The chip column is measured once, so
every chip shares one left edge — the same x on all eleven rows — and that edge sits one
gap past the longest code line. The measured gap is 27px at 1024 wide and 44px at 1920,
against 470px before.

Per-row grids would have pulled each chip left to sit beside its own short line. That is
tempting and wrong: the column would go ragged, and a reader scanning down the chips would
lose the vertical line that makes the pattern visible.

Three variants, and the choice of fill is a contrast decision rather than a decorative one:

| Class | Fill | Contrast |
|---|---|---|
| `.is-harness` | navy, white text | 12.82:1, AAA |
| `.is-llm` | green, navy text | 4.96:1, AA |
| `.is-you` | outline, muted ink | 6.82:1 on surface, AA |

Solid fills, not tints. A tinted chip with coloured text reads as a smudge at projector
distance, which defeats the point of shrinking the label.

**Harness and LLM are navy and green, not navy and blue.** The pair started as navy and
blue, which is one hue family: measured, those two sit 1.81:1 apart, so at 11px the two
chips looked like the same chip printed twice. Green against navy is 4.96:1, which is a
difference the eye catches without reading the word, and it is the only ramp colour that
works here. White on teal — the other candidate — is 4.05:1 and fails AA at this size, so
teal keeps its restricted role of rules and large type.

The contrast now does double duty: the dark chip is the program, the light chip is the
decision. That reading survives a projector and a photograph of the projector.

**The first chip says `YOU`, not `actor`.** The column answers *who does this line*, and on
the first line that is a person typing a prompt — the one line in the loop with no program
behind it. *Actor* would have made the column a taxonomy of the system; `you` keeps it a
statement about the line. The third chip variant exists for that one row and is an outline
on purpose: the person is not one of the two machines the slide is about.

The one sentence in the column — *nobody is asked* — stays as text, flush with the chips'
right edge. It is a remark about the loop rather than a name, and giving it a chip would
have implied a fourth actor.

## A turn, as a card

Slides 08 and 10. A turn is a round trip, so it is drawn as one: a header that numbers
it, then two payloads side by side — what the LLM emitted, and what the harness handed
back.

```html
<div class="turncard">
  <div class="turncard-head">
    <span class="turncard-n">TURN 1</span>
    <span class="turncard-for">one request to the LLM, one answer back</span>
  </div>

  <div class="turncard-body">
    <div>
      <span class="turncard-who">the LLM returns a tool call</span>
      <p class="turncard-payload">{"tool": "bash", …}</p>
    </div>
    <div>
      <span class="turncard-who">the harness runs it and answers</span>
      <p class="turncard-payload is-run">…</p>
    </div>
  </div>
</div>
```

`.turncard-payload.is-run` is navy with the output in yellow: the same ground as the
terminal on slide 02, so "the machine did this" needs no caption.

One trap: `.turncard-payload` is `white-space: pre-wrap`, so a newline inside the
element is a real blank line. Keep the spans of an `is-run` payload on one line.

### The variants

Slide 10 uses `.turncard-body.is-single`, which drops to one column, because the last
turn has nothing for the harness to run. Its second block is `.turncard-answer`: serif,
on the card's own ground, because it is the prose the person finally reads rather than
another payload. The deck has drawn that line since slide 01.

The card's header says *one request, one answer, one signal*, because the signal is the
thing the slide teaches. If you reword it, keep the signal in.

Slide 09 does not use the card at all. Turn 2 needs a third party (the MCP server, then
bioRxiv) and a reply that is a list rather than a single value, so it uses the trace
below instead. Reusing the card there would have drawn two columns and then had to fit
five hops into one of them.

## The signal ledger

Slide 10. A two-column table inside a `.frame` panel: the stop signal on the left, what
the harness does with it on the right.

```html
<table class="table">
  <thead><tr><th>the signal</th><th>the harness</th></tr></thead>
  <tbody>
    <tr><td>tool_use</td><td>runs the tool and goes round again</td></tr>
    …
  </tbody>
</table>
```

It reuses `.table` and adds three rules under `.frame`: full panel width, mono headers,
and `white-space: nowrap` on the signal column so an identifier like `max_tokens` never
breaks across two lines.

`.exchange.is-even` splits the slide in half. The default `.exchange` is 1.42:1, which
suits slide 09, where the trace is longer than the list. Here the two halves carry equal
weight, and the 1.42 ratio left the table looking like an afterthought.

Do not add the harness's own ceilings (turn cap, cost cap, timeout) to this table. They
are not signals from the LLM, and mixing them in says the LLM chooses when its budget
runs out.

## The hops of one call

Slide 09. Two boxes side by side: the call as it travels out and back, and the reply
that lands in the context.

```html
<div class="exchange">
  <div class="pseudo is-trace">
    <p class="pl"><span class="pc">search_preprints</span><span class="pn">the LLM</span></p>
    …
  </div>
  <div class="reply">
    <span class="reply-head">What came back <span class="reply-what">…</span></span>
    <ul class="reply-list">
      <li><span class="reply-title">…</span><span class="reply-doi">…</span></li>
      <li class="is-more">… and 13 more</li>
    </ul>
  </div>
</div>
```

`.pseudo.is-trace` is the pseudocode grid from slide 03, at a tighter size. That is the
argument: the same two columns, program and performer, proving that turn 2 is the loop
running again and not a new mechanism. The gloss column names a different party on each
line — the LLM, the harness, the MCP server, bioRxiv — and that is the whole point of
the slide.

`.hop` is the arrow, blue and bold. `→` is a call going out, `←` a result coming back;
both are inside the code column so they keep the monospace grid.

The trace is `display: flex; justify-content: space-between` so it fills whatever height
the reply box sets. Without it the panel ends a third of the way up and the slide looks
unfinished.

`.reply` is not a code block: the reply is a list of records, and a list is read by
title. DOI under each title, one size down and muted, because the DOI is what makes the
claim checkable rather than because anyone will read it aloud.

## An annotated request body

Slide 06 reuses `.pseudo` with `.is-code`: the same grid of program and gloss, at a
smaller size, because a request body is longer and every line is a fact rather than a
sentence.

```html
<div class="pseudo is-code">
  <p class="pl"><span class="pc">  <span class="k">"tools"</span>: [</span>
    <span class="pn">the tool definitions, MCP included</span></p>
</div>
```

Two things make it work at this length:

- **One grid for the whole block.** `.pseudo.is-code` is the grid and `.pl` is
  `display: contents`, so the code column is as wide as the longest line and every
  annotation starts at the same x. With a grid per row, each gloss slides left to sit
  beside its own short line, and the margin looks accidental.
- **`.k` colours the field names** that have an annotation. At this size a drawn
  leader line would be a second set of rules competing with the JSON.
- **The gloss reads from the left, as a comment does.** The block-wide `.pn` rule
  right-aligns and drops the size, which is right for slide 03, where the gloss labels a
  wide figure. Beside code it scattered the notes to the far margin. `.pseudo.is-code .pn`
  overrides both.
- **The block ends where its content ends** (`width: fit-content`). Stretched across the
  slide, the panel kept a band of empty space to the right of the last gloss, which read
  as a column that had failed to render.

`.is-code` also drops the `92ch` cap the pseudocode block carries. The code column and
the annotation column have to fit side by side, and the cap squeezed the annotations
past the right edge.

The annotation column is `minmax(0, 34ch)` — whatever the glosses need, up to a line
length. It used to be a fixed `clamp(185px, 21vw, 330px)` pinned to the right edge of a
full-width block. Measured at a 1600px viewport, the code ended at x=892 and the nearest
gloss began at x=1020: 128px of nothing between a line and the note about it, with every
note right-aligned against the far margin. The same measurement after the change: a 48px
gap, and each gloss starting where the last one did.

If a gloss ever needs a second line, that is a signal the code line is too long, not that
the column is too narrow. Shorten the shown code instead of widening the column.

The tool object is shown in full — name, description, `input_schema` with `properties`
and `required` — because that is the part that costs money. Collapsing it to
`{"name": "bash"}` would hide the reason the request is large.

### `.callout.is-wide`

`.callout` is capped at `42ch` because it usually sits beside something. `.is-wide`
lifts the cap and drops to body size, for a sentence that has to be read as the
conclusion of a full-width figure rather than as a remark next to it. Slide 06 uses it
for the one-line summary under the request body.

## Where the name ReAct comes from

The slide title says *ReAct: think, act, observe*, and the deck used *think* and *reason*
interchangeably for the same step. Neither ever showed why the pattern is called ReAct, so
the name had to be memorised rather than understood. One line fixes that:

```html
<p class="etym"><b>Re</b>asoning + <b>Act</b>ing = <b>ReAct</b></p>
```

`.etym` is mono, because it takes a word apart rather than making a sentence. Only the
letters that survive into the acronym are navy and 600; the rest sits at `--ink-muted`. The
mnemonic is drawn with weight and colour, so no sentence has to explain it.

**Bold the letters, not the words.** The first version was `<b>Reas</b>oning +
<b>Act</b>ing`, which bolds four letters of the first word and three of the second, and the
eye cannot see which one carries over. `Re` + `Act` is the whole claim, and it fits in
eleven characters.

**One vocabulary, and it is the paper's.** The three steps are *reasoning*, *acting* and
*observation* — the words in the title and in the ReAct paper's own title. The figure beside
it is labelled *think*, which is why the deck had drifted: the artwork's word won. The gloss
list now says *reasoning — the LLM thinking*, so the artwork's word is explained once and
the deck's term is the one that survives.

The note under the list carries the one fact the mnemonic cannot: **observation is not in the
name**. ReAct is two of its three steps, and a listener who notices that is right to. The
note also gives Google Cloud's reason/act/observe wording its citation, which used to sit in
a separate line saying the same three things a second time.

## A list of glosses, not a sentence

Slide 04 glosses ReAct's three steps. It used to do that in one sentence — *the thought is
the LLM reasoning, the action is the tool call, the observation is what the harness hands
back* — which is correct and hard to scan, because a reader comparing three pairs has to
find the boundaries for themselves.

```html
<ul class="gloss-list">
  <li><b>reasoning</b> — the LLM thinking</li>
  <li><b>acting</b> — the tool call</li>
  <li><b>observation</b> — what the harness hands back</li>
</ul>
```

Three lines, one pair each, the term in `--ink-soft` at 600 and its meaning in the body ink.
The em dash is content, not a bullet: it is the thing that says *this term means that*, and
a bullet would only say *this is another item*.

`.gloss-list` carries its own top and bottom margin, because it replaced a `.figure-note`
and that element's margin went with it. Without them the list collided with the lead above
it.

A hanging indent (`padding-left` with a negative `text-indent`) keeps the second line of a
long gloss under the meaning rather than under the term. The first gloss on slide 04 wrapped
past the term column before that. Keep a gloss to a few words: the column is narrow, and a
term that needs a paragraph is a term the slide should not be defining.

Use this wherever a slide defines two or three terms and nothing else. Beyond three pairs
the list becomes a table, and the deck has one of those already.

## The take-home

Every slide that makes a claim ends with one sentence the room should write down. Until
now two component class names did that job and looked like two different things: `.verdict`
under a figure, `.callout.is-wide` after a code block or a table. Worse, a callout beside a
figure — a remark, not a conclusion — wore the same grey box as a take-home, so the deck
gave the same visual weight to *all three arrive as text* and to *the harness is the only
part that can act*.

There is one take-home now, whatever the slide's geometry:

```html
<p class="verdict"><span class="takeaway-label">Take away</span>
  <strong>The harness is the interface between you, your machine and the LLM.</strong></p>
```

```html
<p class="callout is-wide is-takeaway"><span class="takeaway-label">Take away</span>
  The loop goes round while the LLM keeps asking for actions. …</p>
```

`.verdict` and `.callout.is-takeaway` share one block of rules, so the two class names are
now only about what the sentence sits under. Three signals separate a take-home from an
annotation, and all three are already in the deck's language:

* **The box goes.** No fill and no left rule, so it stops reading as a panel of quoted
  material. `.callout` beside a figure keeps its grey ground and its blue rule.
* **The top edge carries the six-colour ramp.** It is the same gradient as the progress
  bar, which is the deck's own mark for *this slide matters*. It is a 3px
  `border-image`, so it stretches to whatever width the sentence takes.
* **The type goes up and one weight heavier,** to `--fs-lead` at 600 in `--navy`.
  That is 12.48:1 on paper, AAA. Body text on the same slide is 23px at 400; the
  take-home is 29px at 600, so it is the loudest thing on the slide by size and weight,
  not by colour.

`TAKE AWAY` above it is a `.takeaway-label`: mono, uppercase, tracked, `--ink-muted` at
6.82:1. It is real text in the markup rather than a `::before`, so a screen reader
announces it and the reader knows why the sentence is set apart.

**No emphasis inside a take-home.** `<strong>` is a no-op there, on purpose. The serif
stack resolves 600 and 700 to the same face — measured: a 600 and a 700 both set "x" at
13.33px in Iowan Old Style, while 400 gives 12.19px — so bolding a clause changed nothing
on screen while the markup claimed it did. If a sentence needs a part emphasised, it needs
to be shorter. Slide 13's explanation moved into a `.note` under the take-home, which is
where the detail belongs.

Two things this rules out. Do not put a take-home beside a figure in a narrow column — it
needs the full width, which is why the slides that have one put it under everything else.
And do not add a second take-home to a slide: one sentence per slide, or the device stops
meaning anything.

Slide 11 keeps a plain `.callout`: its sentence is a remark about the plate next to it, not
a conclusion, and it now looks like one.

## The stack

Slide 05. Four parts of one request, and the left edge carries the argument: blue for
what the harness supplies and hides, teal for the single line the person typed.

```html
<div class="stack">
  <div class="stack-row">
    <span class="stack-name">Tool definitions
      <span class="stack-from">collected by the harness</span></span>
    <p class="stack-eg">{"name": "bash",
 "description": "Run a shell command"}</p>
  </div>

  <div class="stack-row is-yours">
    <span class="stack-name">Your prompt
      <span class="stack-from">the only part you typed</span></span>
    <p class="stack-eg">"What is today’s date?"</p>
  </div>
</div>
```

Each row is a two-column grid of even halves. Sizing the label column to its content
pulled every example left and left the right half of the slide empty; even halves give
both the same air and keep the two column edges consistent down the table.
`.stack-from` is a block inside `.stack-name`, so a name and its gloss are one grid
cell and cannot drift apart.

**Every example uses `.stack-eg`.** Same ground, same border, same mono, same size,
whatever the part. The system prompt is prose at the vendor, but what crosses the wire
is a string, so it is shown as one. Four samples in four typographic styles would send
the reader looking for a difference in meaning that is not there.

`.stack-eg` is `width: fit-content`, so a block is as long as its excerpt and no
longer. That ragged right edge is the point: the system prompt sample is three lines,
the prompt sample is one, and the boxes say so before the labels do.

`.stack-total` sits outside the stack: it is a claim about all four rows, not a fifth
row, and the navy bar says so. `.note` under it holds the qualification — how long the
system prompt runs, how much of this differs between harnesses.

The two colours are not a legend. The deck has used blue for the harness and teal for
the person since slide 02, so `.is-yours` needs no key.

## Vocabulary

The deck says **LLM** and never *model* or *GPT*. Most of the audience has met “LLM”;
almost none has met “generative pre-trained transformer” as a working term, and *model*
is ambiguous the moment the conversation turns to data models. The explanation slide
glosses the expansion once, in the lead sentence, and then uses the abbreviation.

**Harness** and **agent** are introduced in that order: the harness is named on slide
02 as “the application you started”, and the word *agent* waits until slide 03, where
the loop gives it meaning. Do not use either word before its slide.

### Agent: the pair, not the LLM

*Agent* is used two ways in the field, and the deck has to pick one and say so.

| Usage | Who writes it | What it names |
|---|---|---|
| The LLM is the agent; the loop is its implementation | common in product writing and in papers that treat the model as the actor | the decision-maker |
| The agent is the LLM plus the loop plus the tools | Anthropic's engineering guidance: agents "are typically just LLMs using tools based on environmental feedback in a loop" | the whole acting system |

The deck takes the second, and slide 03 now says so in a footnote, because the first is a
reasonable reading and a listener who holds it will hear the deck contradict itself at
"neither half is an agent on its own" on slide 05. Both are defensible; they are not
compatible in one talk.

The reason for the second: the deck's argument is that *only the harness can act*. If the
LLM were the agent, then the thing called the agent would have no hands, and the sentence
that carries slides 14 to 18 would be false. Naming the pair keeps the noun pointing at
the thing that can do something.

The footnote stays short and does not name a vendor. It says the word is used two ways,
states which one this deck uses, and gives the reason: the LLM decides, and only the
harness can act.

**Turn** and **run** are different words and are not interchangeable:

| | what it is | first used |
|---|---|---|
| a turn | one request to the LLM, and the reply to it | slide 08 |
| a run | everything from the prompt to the stop signal — many turns, one task | slide 10 |

Slide 10 defines both in a footnote, because *run* appears there for the first time and
the room has only known *turn*. Keep that footnote if the wording around it changes:
without it, "the run is over" reads as a synonym for "the turn is over", and slide 16's
34-tool-call arithmetic stops making sense.

## Smaller pieces

`.verdict` is the one-sentence conclusion under a figure: left rule, body size, bold
lead. Any figure in the deck can carry one, so the class is named for the job.

`.note` is small print under a figure — a source, an application list, a qualifier.
Muted mono, so it never competes with what it is qualifying.

`.code` is a block; `<code>` inside it must stay unstyled, or the inline chip paints a
second ground inside the first. That rule lives at the bottom of the `.code` section.

Add `is-centred` to a slide's body when its content is shorter than the space
available. The group then sits in the middle instead of clinging to the title, and
the remaining space reads as margin rather than as an unfinished slide.

```html
<div class="slide-body is-centred">
```

## Colour

The palette is the supplied gradient, used as one ramp from navy to yellow. The ramp was
generated with [mycolor.space](https://mycolor.space/?hex=%23296073&sub=1) from the seed
`#296073`, which the reference sheet states on the slide. The generator chose the hues; it
did not decide what may carry text. Contrast ratios were measured against their intended
background, not estimated, and each one is recorded next to its token in `theme.css`.

| Token | Hex | Where it may be used |
|---|---|---|
| `--navy` | `#0F325E` | Ink on paper (12.48:1), and the dark slide ground |
| `--blue` | `#005E8A` | Ink, links, rules (6.89:1 on paper) |
| `--teal` | `#008B9D` | Rules and large text only (3.95:1) |
| `--green` | `#00B696` | Fill only; never text on white (2.58:1) |
| `--lime` | `#84DC7E` | Fill only; navy text on it reaches 7.64:1 |
| `--yellow` | `#F9F871` | Accent on navy only (11.41:1) |

Three rules follow from the measurements, and they are what keep the deck compliant:

- **Green, lime and yellow never carry text on a light ground.** They are fills.
- **Teal is for rules and large type.** It does not reach 4.5:1 against paper.
- **On navy, ink is restated.** The footer and link colours that work on paper
  become unreadable on the dark slides, so `.dark` overrides both.

Body text is `--ink` on `--paper` (12.48:1, AAA) and small text such as table cells
and footers is `--ink-muted` on `--surface` (6.82:1, AA).

## Typography

Two families, and the split is meaningful rather than decorative:

- **Serif** (`Iowan Old Style`, falling back to Charter, Palatino, Georgia) for
  anything a person wrote.
- **Mono** (`SF Mono`, falling back to Menlo, Consolas) for anything a machine
  produced: tool names, JSON, flags, footers, slide numbers.

Both are shipped in `fonts/`, subset to the deck's characters, and both stacks fall back
to nothing but a generic keyword. Nothing is downloaded, so the deck renders identically
offline, and identically on a machine that has neither typeface installed.

Sizes scale with viewport width between a floor and a ceiling, so a laptop and a projector
get the same layout at different magnitudes.

### Why the fonts are shipped

The earlier design used system stacks — Iowan Old Style, then Charter, Palatino, Georgia —
because it kept the folder free of binaries. It also made the rendering depend on the
machine, and that produced a real bug: on a machine with none of those faces, the fallback
serif's wider metrics pushed slide 04's footnote number onto a line of its own. A deck that
reads differently in the speaker's browser and on the projector is not reproducible, and a
printed copy is not either.

| Family | Files | Role |
|---|---|---|
| Source Serif 4 | 400, 400 italic, 600, 700 | anything a person wrote |
| JetBrains Mono | 400, 600, 700 | anything a machine produced |

Both are SIL Open Font License 1.1, and the licences ship beside them:
`fonts/source-serif-OFL.md` and `fonts/jetbrains-mono-OFL.txt`.

**The files are unmodified, not subset, and that is a licence requirement.**
Source Serif 4 declares *Source* as a Reserved Font Name. A subset is a Modified Version
under the OFL, and a Modified Version may not keep a Reserved Font Name, so shipping a
subset would mean renaming the family, changing the `@font-face` rule, and keeping the
rename in step with the files. The unmodified files cost 596 KB instead of 152 KB and keep
the licence story to one sentence. If size ever matters more than that sentence, rename the
family as well — do not ship a subset under the reserved name.

`font-display: block` on every face, deliberately. The default would paint a fallback face
first and swap when the real one arrives, which is exactly the reflow this change exists to
prevent. A slide deck can afford 100ms of nothing; it cannot afford a line moving while
someone is reading it.

Weight 700 is declared for both families but only `<strong>` inside a take-home and the
`<b>` in the sliding gloss lists reach it. If nothing uses it, drop the two files and the
two rules together.

## The cover

A title, a subtitle, a credit line, and the footer.

```html
<header class="slide cover dark" id="cover" style="--at: 0%">
  <div class="slide-body">
    <h1 class="cover-title">From text to action</h1>
    <p class="cover-sub">What an agent is, what it can reach, and where the
      boundaries belong.</p>

    <p class="cover-meta">
      <span class="cover-author">Sven Fillinger</span>
      <a class="cover-orcid" href="https://orcid.org/0000-0001-8835-2219"
         rel="author me">ORCID 0000-0001-8835-2219</a>
      <a class="cover-licence" href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
    </p>
  </div>
  <div class="slide-foot">…</div>
</header>
```

The credit line is one row of mono, because it is metadata rather than prose: who wrote it,
which identity to cite, which licence. The items are separated by a middot drawn with
`.cover-meta > * + *::before`, not typed into the markup, so the HTML stays three clean
items and a screen reader does not announce a bullet.

`rel="author me"` on the ORCID link says both things at once: it identifies the author and
claims this page as the person's own work.

The licence wording matches the repository's root `README.md` — CC BY 4.0, linking to the
same deed. If one changes, change the other; a deck that disagrees with its own repository
about its licence is worse than one that omits it.

`.cover .slide-body { justify-content: center }` holds the block mid-slide. Two other
arrangements were tried and rejected: pinned to the bottom left a dead field above the
title, and pinned to the top left one below it. A title alone on a dark ground reads best
with equal air on both sides.

The empty `<div></div>` that used to precede `.slide-body` is gone with the index. It
existed only to give the grid a third row, and with the index removed it produced a blank
band at the top of the slide.

## What the progress bar is

A thin ramp across the top of every slide. Each slide sets `--at` to its position in
the deck, and the ramp is revealed that far. It is the deck's page number, drawn from
the palette. Add a slide and you adjust two things: the `--at` values, and the `/ 19`
counters in the footers. The reference sheet sits outside that count: it carries the words
*reference sheet · not delivered* where a number would go.

## Printing

`Cmd`+`P` prints one slide per page. Backgrounds need “print backgrounds” enabled in
the browser dialog, or the dark slides come out white.
