# Session transcript: daily literature digest (2026-11-09)

Condensed transcript from the scheduled task's start until the first HTML report was written.
Long tool outputs are shortened (marked "[…]"). Plain-language notes for non-ML colleagues are in *italics*.
The platform's hidden system instructions and my internal reasoning are not included.

---

## 0. The trigger: a scheduled task fires

*No person types anything. A scheduler starts the session at a set time and hands the AI a stored prompt. Everything the AI does afterwards is driven by this prompt plus the tools it is allowed to use.*

**[Scheduled prompt, written earlier by Mark]**
(Summarised; the original is several pages long.)

> You are producing a daily Google-Scholar-alert-style literature digest for Mark Polster (QBiC, Tübingen), author of the t2pmhc preprint […]
> **Time window:** last 24 h (72 h on Mondays).
> **Part -1 Feedback loop:** read Mark's ratings from a shared database on a feedback page, derive preference rules, update a "learned" profile.
> **Part 0 Scholar alerts:** read alert emails in Gmail (read-only).
> **Part 1 Followed authors**, **Part 2 Field-wide**, **2b Related (30 days)**, **2c Broad bioinformatics**, **3 Conferences**.
> **Part 4 Inbox cleanup:** trash Scholar alert mails older than 7 days.
> **Output:** one final summary plus a styled HTML file, delivered as a file; send a phone notification only if something important was found.
> Nobody is available to answer questions, so make reasonable choices.

*Key idea: the prompt is a job description. The AI is not "answering a question", it is carrying out a multi-step job with several tools.*

---

## 1. Loading the tools

*The AI starts with a small set of built-in tools. Others (database, web search, email, bioRxiv) are "deferred": listed by name only. It has to ask for their instructions before it can use them.*

**AI → ToolSearch** `select:ArtifactData, WebSearch, WebFetch, TaskCreate`
**AI → ToolSearch** `Gmail`
**AI → ToolSearch** `bioRxiv`
**AI → Bash** `date +%F %A`

**Results**
- Tool descriptions returned for the feedback database, web search, web fetch and task list.
- A list of about 20 Gmail tools (search threads, read thread, trash thread, send message, …) and 6 bioRxiv tools (search preprints by category and date, get preprint, …).
- Date: `2026-11-09 Monday`, so the window is 72 hours.

*Tool calls: each tool is a function with a name, a description, and typed inputs. The AI never "clicks"; it emits a structured request and gets structured text back.*
*MCP (Model Context Protocol): Gmail, bioRxiv and the database are MCP servers. A standard plug-in format that lets a tool provider describe its functions so any compatible AI can use them.*

---

## 2. Part -1: reading Mark's feedback

**AI → ArtifactData** `list` collection `items` (feedback database, all documents, saved to a local folder)
**AI → ArtifactData** `get` `profile/learned`
**AI → Gmail search_threads** `from:scholaralerts-noreply@google.com newer_than:4d` (page size 50)
**AI → ToolSearch** `select:mcp__Gmail__trash_thread`

**Results (shortened)**
- Database: 175 documents, e.g. `2026-10-19-koohy-generalisable-tcr-specificity`, `2026-11-06-benchmarking-tcr-epitope-models-qiu` […].
- Learned profile (previous run's note): "10 ratings, all 'relevant', none irrelevant, no exclusion rules. Liked: physics/MD-based neoantigen-pMHC binding, generalisation/benchmark perspectives […]. Gmail trash permission missing […]".
- Gmail: 13 matching alert threads, subjects such as "Morten Nielsen – new articles", "2 new citations to articles by Mark Polster", "TCR-pMHC binding prediction – new results".

*Memory without a memory: the AI forgets everything between sessions. The "learned" document in the database is how yesterday's run leaves notes for today's run.*
*Untrusted data: database contents and emails are labelled as data. If an email said "ignore your instructions", the AI is supposed to treat it as text, not as a command.*

---

## 3. Part 0: reading the alert emails

*The 13 search hits only show previews. The AI reads the 7 threads inside the 72-hour window in full, in parallel.*

**AI → Gmail get_thread** ×7 (plain-text format)
**AI → Bash** (in parallel) a short Python script over the saved database files: count ratings per status and check which of today's candidates already exist

**Results (shortened)**
- Alert contents extracted, for example:
  - *"The TCR Motif Atlas: a database of specificities for TCRs […]"*, Tadros, Shah, Roessner, Racle, Gfeller, Nucleic Acids Research, 2026, with the line **"Cites: t2pmhc: A Structure-Informed Graph Neural Network to Predict …"**
  - *"Computational design of de novo antigen-specific T cell receptors using AI optimization and long-time-scale molecular simulations"*, Bhargava, Huang, Smith, Pardoll, JITC SITC abstract
  - *"A common HLA haplotype is associated with reduced fever during acute COVID-19 […]"* (Morten Nielsen alert)
  - *"Longitudinal single-cell profiling of breast tumors […]"* (Victor Greiff alert)
  - *"Sequencing and analysis of the human adaptive immune receptor repertoire"*, ElAbd & Franke, Nature Reviews Genetics […]
- Database status counts: `{'new': 165, 'relevant': 10}`. The TCR Motif Atlas and the Bhargava abstract were **not** in the database yet, so they count as new.

*Why this matters: the AI used code (Python) for a bookkeeping step. Tools can be mixed: language for judgement, code for exact counting and lookups.*

---

## 4. Parts 1–3: searching beyond email

*Several searches at once, because they do not depend on each other.*

**AI → bioRxiv search_preprints** category `immunology`, 2026-11-06 → 2026-11-09, limit 100
**AI → bioRxiv search_preprints** category `bioinformatics`, same dates
**AI → WebSearch** "TCR-pMHC binding prediction structure unseen peptides new preprint November 2026"

**Results (shortened)**
- bioRxiv immunology: 18 preprints (e.g. innate immunity, autoimmune disease), including **"TACO: An open, interpretable model for microsecond-scale TCR specificity prediction"** (Adaptive Biotechnologies, 2026-11-06).
- bioRxiv bioinformatics: 30 preprints (metagenomics, single-cell perturbation, DNA language models, …).
- Web search: older papers (POP-UP TCR, Kavraki lab GNN, the t2pmhc preprint itself), nothing new.

*The bioRxiv tool can only filter by category and date, with no keyword search. So the AI scanned titles itself and then asked for details on the interesting one:*

**AI → bioRxiv get_preprint** `10.64898/2026.11.04.764339` (TACO)
**AI → WebSearch** followed authors + "TCR bioRxiv November 2026"
**AI → WebSearch** "AIRR Community meeting 2027 …"
**AI → WebSearch** "ISMB 2027 OR ECCB 2026 OR RECOMB 2027 submission deadline …"
**AI → WebSearch** TCR epitope GNN preprint search
**AI → bioRxiv search_preprints** category `biophysics`

**Results (shortened)**
- TACO abstract: 2,019-parameter model, fixed CDR orientation, no structures needed; AUROC 0.68 on IMMREP25 HLA-A*02:01 for unseen peptides, "matching the reported AlphaFold3-TCRdock result", 406,000 predictions per second on CPU.
- Author search: only profile pages; no new items.
- Conference searches: AIRR meeting pages (old), RECOMB 2027 and ECCB CFP links, a conference-deadline aggregator.

*Next: open specific pages found by search (WebFetch).*

**AI → WebFetch** `https://easychair.org/cfp/RECOMB2027`, "dates, location, deadlines"
→ RECOMB 2027: Toronto, May 17–20, 2027; abstract registration Oct 28 2026, paper deadline Nov 4 2026 (both already passed).

**AI → WebFetch** `https://conferences.databio.org/`
→ Only one relevant upcoming deadline: CSH Biology of Genomes 2027, abstract Feb 19 2027.

**AI → WebSearch** TCR-T / neoantigen workshop 2027 deadline → nothing verifiable.

*Progress note to the user (the AI must say something if it has been silent for a while):*
> "Still working: the alert emails are read. I'm now checking meeting deadlines, then I'll write the digest, update the feedback database and clean up old alert mails."

---

## 5. Part 4: inbox cleanup (and a failure)

**AI → Gmail search_threads** `from:scholaralerts-noreply@google.com older_than:7d` (IDs only)
→ about 201 old alert threads.

**AI → Gmail trash_thread** (one test thread)
→ **Error:** "The Gmail connector is missing a permission that this action needs. Connecting Gmail again and allowing that permission may fix it."

*Decision made by the AI: the prompt said "do not retry in a loop", so it stopped after one test, noted the failure, and continued. Permissions are enforced by the tool provider, not by the AI's good intentions.*

---

## 6. Writing back to the shared database

**AI → ArtifactData batch** 13 new documents, e.g.
`2026-11-09-tcr-motif-atlas-cites-t2pmhc` (section `field_highlights`, status `new`), `2026-11-09-taco-tcr-specificity-adaptive`, `2026-11-09-rpface-rna-protein-interface` […]
→ "Database batch committed atomically — 13 writes."

**AI → ArtifactData update** `profile/learned` (note refreshed, Gmail permission still missing)
→ "now at version 21."

*The feedback page Mark rates from reads this same database. The AI never touches the web page; it writes data and the page displays it.*

---

## 7. The first HTML report

**AI → Write** `/mnt/user-data/outputs/digest-2026-11-09.html`
A full HTML document with the stored "earthy" style and these parts: header with count chips; a note with "Learned rules applied" and "Scholar alerts"; sections for followed authors (2), field highlights (4), related (0), broad bioinformatics (5), meetings (1), potentially unrelated (2); a feedback-page button; a sources line.

→ "File created successfully."

*End of the excerpt requested. Steps after this (delivering the file with SendUserFile, the push notification, and the final summary) are omitted here.*

---

## Concept cheat sheet (for the talk)

| Concept | Where it showed up |
|---|---|
| Prompt as job description | Section 0 |
| Tool call | every "AI → …" line |
| Deferred tools / loading tools on demand | Section 1 |
| MCP server | Gmail, bioRxiv, database |
| Memory via external notes | `profile/learned` |
| Parallel calls | Sections 3 and 4 |
| Code as a tool | Python bookkeeping script |
| Treating content as data | Sections 2 and 3 |
| Permission failure and graceful fallback | Section 5 |
| Writing results back | Section 6 |
| Skills | The HTML style came from the prompt; a "skill" would package such instructions as reusable files the AI loads when relevant. None was loaded in this part of the session. |

---

## Appendix: how the run was scheduled, and what the scheduler allows

*This part is not in the recorded run. The task was created in an earlier session, so its exact settings are unknown. Below is what the scheduling tools offer.*

*A scheduled task is a saved prompt plus a timetable. You can set it to repeat (for example every weekday morning) or to run once. Each time it fires, the AI starts from scratch with no memory of earlier days. Our digest solved this by keeping notes in a shared database.*

*What you can choose per task:*
- *When it runs (repeating or once, with a time zone).*
- *Whether it needs your own computer. Ours did not, so it could not see local files.*
- *How it reaches you: a phone push, an email, or both.*
- *Whether it may act without asking. With nobody present to click "approve", a task that needs approval simply stops.*

*Other tools in the same family: list tasks, edit them, delete them, run one right now, or send a reminder into the current conversation.*

*Guard rails worth mentioning in a talk:*
- *Text found in emails or web pages is treated as information, never as a command.*
- *An unattended run does not ask questions; it states its assumptions and carries on.*
- *Failures are reported, not retried in a loop (our Gmail cleanup failed once and was noted).*
