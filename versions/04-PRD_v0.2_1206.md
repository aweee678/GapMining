# 04 — Product Requirements Document (PRD)

> **AI Gap-Mining Assistant · Stage 4 output**
> Version: v0.2 · Created: 2026-12-06 · Revised: 2026-12-06 · Sources: 01-需求确认清单.md (v0.3), 02-产品形态说明书.md (v0.2), 03-竞品分析报告.md (v0.2)
> Status: **revised — pending user confirmation**

## 1. Development goals

- **G1.** Deliver a single-page web app MVP where a graduate student inputs 1–10 papers (PDF / paste / BibTeX / RIS / TXT) and clicks **Analyze** to receive a **gap-analysis report** = research gaps + evidence-backed research topics. *(01 R3/R5, 02 §3)*
- **G2.** Enforce the **traceability red line**: a proposed topic is shown with evidence **only if** its quotation passes counter-verification against the source paper; otherwise the quotation is removed and the topic is flagged **not verified**. *(01 R6, 02 §6)*
- **G3.** Put **output quality first**: gap-mining and topic-proposal quality is the primary success criterion. *(01 R10)*
- **G4.** Let the user control the LLM: editable provider / base URL / API key / model, defaulting to `https://llmapi.paratera.com` and `DeepSeek-V4.1-Flash`. *(01 R11)*
- **G5.** Provide a CN/EN interface-language toggle across all user-facing text. *(01 R7)*
- **G6.** Process with **no accounts and no server-side storage**; only the configured LLM endpoint receives the text. *(02 §4)*

## 2. User stories (main scenarios)

> Priorities: P0 = must, P1 = should, P2 = nice-to-have.

**US1 — Input literature** *(P0)*
As a graduate student, I want to add 1–10 papers by uploading PDF(s), pasting text/abstract, or importing a reference file, so that I can start an analysis.
- AC1.1 All input methods are available on one page: PDF, paste, BibTeX/RIS/TXT import. *(01 R3)*
- AC1.2 The tool accepts 1–10 papers; at 0 papers Analyze is disabled; beyond 10 it warns and blocks the extra. *(01 R4)*
- AC1.3 PDFs are parsed to text in-browser; pasted text used as-is; BibTeX/RIS/TXT yield title/author/year/abstract (and DOI where present). *(01 A2, 01 R3)*
- AC1.4 A paper with no extractable text (e.g. abstract-less metadata, empty PDF) is skipped with a warning; if none remain, Analyze stays disabled with a message. *(new — review #6)*
- AC1.5 Duplicate papers (same normalized title) are flagged and de-duplicated on Analyze. *(new — review #10, 03: Elicit dedup)*

**US2 — Configure the LLM** *(P0)*
As a user, I want to set the model provider, base URL, API key, and model name, so that I control cost, privacy, and quality.
- AC2.1 A Settings panel exposes provider / base URL / API key / model. *(01 R11)*
- AC2.2 Defaults are pre-filled with `https://llmapi.paratera.com` and `DeepSeek-V4.1-Flash`; the API key starts empty. *(01 R11)*
- AC2.3 The API key is stored only in the browser (localStorage), never sent anywhere except the configured endpoint; verifiable by network capture. *(01 R11, 02 §4)*
- AC2.4 Analyze is blocked (with a "set your API key" prompt) until an API key is entered. *(new — review #26)*

**US3 — Run the analysis** *(P0)*
As a user, I want to click one button and get a gap report in under 2 minutes, so that I can move fast.
- AC3.1 One click runs: extract evidence → find gaps → propose topics → counter-verify quotes. *(02 §5, review #24)*
- AC3.2 With a working endpoint, 1–10 valid papers, and a set API key, the report renders with every visible control functional. *(02 §6, review #18)*

**US4 — Read gaps and topics** *(P0)*
As a user, I want to see the research gaps and suggested topics in a clear report, so that I can use them in my paper.
- AC4.1 The report lists research gaps and, for each, one or more suggested topics. *(01 R5)*
- AC4.2 Every non-title domain term used in a gap/topic is defined inline in plain language. *(02 §6, review #17)*

**US5 — Trace evidence** *(P0)*
As an advisor (or the user), I want to click any topic and see its original quotation and source paper, so that I can verify it is not fabricated.
- AC5.1 Every topic that has evidence expands to an evidence card: quotation + source paper (author / year / title). *(01 R6, 02 §4)*
- AC5.2 Spot-checking up to 3 random topics (or all topics if fewer) shows each verified topic traces back to a real quotation in the uploaded papers. *(01 R6, review #19)*
- AC5.3 A topic whose quotation fails counter-verification is shown **flagged "not verified"** with its quotation removed and zero evidence. *(01 R6, 02 §6, review #1)*

**US6 — Switch language** *(P1)*
As a user, I want a single button to switch the whole interface between Chinese and English.
- AC6.1 The toggle switches every user-facing label, message, and report heading (CN ↔ EN); quotations are never translated. *(01 R7, review #9)*

**US7 — Take the result away** *(P1)*
As a user, I want to copy the report, so that I can paste it into my notes/thesis.
- AC7.1 The report can be copied to the clipboard as formatted text. *(02 §7 N7: full Word/LaTeX export is deferred)*

## 3. To-do list (grouped by importance)

**P0 — must have**
1. Input panel: PDF upload (pdf.js text extraction), paste text, BibTeX/RIS/TXT import parser. *(US1)*
2. Empty-input and duplicate-paper validation. *(US1)*
3. Settings panel: provider / base URL / API key / model (defaults pre-filled; key empty). *(US2)*
4. Analysis pipeline: build prompt → call OpenAI-compatible endpoint → structured JSON (gaps + topics + evidence). *(US3/4)*
5. Counter-verification: normalized-substring check of each quote against its source paper; remove + flag failures. *(US5, §8 K2)*
6. Report panel: gap list + topic cards, each expandable to quotation + source. *(US4/5)*

**P1 — should have**
7. Language toggle (CN/EN) with a full string table. *(US6)*
8. Copy-report action. *(US7)*
9. Error handling: empty input, bad/empty API key, endpoint error, timeout, malformed LLM JSON. *(§8)*

**P2 — nice-to-have (in scope)**
10. Richer BibTeX/RIS field handling (non-standard fields, multiple authors). *(01 A2)*

## 4. Definition of Done (DoD)

- D1. A user can input 1–10 papers via all input methods (PDF / paste / BibTeX / RIS / TXT). *(US1)*
- D2. A user can edit the LLM settings and run an analysis against the configured endpoint. *(US2/3)*
- D3. The report renders gaps + topics; every topic with evidence expands to a quotation + source. *(US4/5)*
- D4. A random sample of up to 3 topics (or all if fewer) all trace back to a verified quotation; any unverifiable topic is flagged "not verified" with no quotation shown. *(US5, red line)*
- D5. The CN/EN toggle switches all visible text. *(US6)*
- D6. The report can be copied. *(US7)*
- D7. The evidence chain is complete: `tests/report.md` (Test role) → item-by-item acceptance checklist (Accept role) → the user's final ruling. *(CLAUDE.md §3, review #12)*

## 5. Quality acceptance criteria

- Q1. **No fabricated references** — a quotation is displayed only if it matches the source paper's text after normalization; a failing quotation is removed and the topic flagged. *(01 R6, review #1/#2)*
- Q2. **End-to-end** — for a *valid input* (1–10 papers, ≥1 with extractable text), input → extract → gaps → topics runs without manual intervention. *(handout Stage 6, review #28)*
- Q3. **Speed** — report in ≤2 minutes for ≤10 papers against the default endpoint on a standard broadband connection. *(02 §6, review #15)*
- Q4. **Simplicity** — a first-time user reaches a report in ≤4 clicks after papers are added (counted: click Analyze → 1; confirm dialog → 0). *(02 §6, review #16)*
- Q5. **No dead UI** — every visible control is functional or disabled with a reason. *(02 §6, review #18)*

## 6. Main flow

1. **Open** the page. *(Empty input panel + Settings + language toggle.)*
2. **(optional) Configure** the LLM in Settings (defaults pre-filled; API key required). *(US2)*
3. **Add** papers — PDF / paste / BibTeX/RIS/TXT; tool parses to per-paper text + metadata; empty/duplicate papers handled. *(US1)*
4. **Click Analyze.** *(US3)*
   4a. **Extract evidence** — the LLM extracts candidate findings/claims with quotes (in the paper's original language).
   4b. **Find gaps** — the LLM compares findings to identify what is missing / under-studied; with a single paper, "gaps" = limitations / future-work / under-explored points stated in that paper. *(review #7)*
   4c. **Propose topics** — the LLM turns each gap into research topics, each bound to its supporting quotes.
   4d. **Counter-verify** — each quote is normalized (collapse whitespace, strip hyphenated line-breaks, map ligatures, case-fold) and matched as a substring against the normalized source text; on miss, remove the quote and flag the topic "not verified". *(§8 K2, review #2/#3)*
5. **Read** the report — gaps + topics; click any topic → evidence card → quotation + source; flagged topics show a "⚠ not verified" badge. *(US4/5, review #4)*
6. **Copy** the report. *(US7)*

## 7. Required data

**Input data**
- Papers: PDF binary (text-based) · pasted text/abstract · BibTeX / RIS / TXT records (title, author, year, abstract, optional journal/DOI). *(01 R3)*
- LLM config: provider, base URL, API key, model name. *(01 R11)*

**Intermediate data**
- Per-paper: extracted text (original language), metadata `{title, author, year, doi?}`. *(review #9)*
- Evidence records: `{quotation, paper_id, context}`.

**Output data**
- Report: `{gaps: [{description, topics: [{title, rationale, verified: bool, evidence: [{quotation, source_paper: {title, author, year}}]}]}]}`. *(review #23)*
- Constraint: a topic has `evidence` length ≥1 **iff** `verified == true`; a `verified == false` topic has `evidence: []`. *(review #27)*

## 8. Risks & dependencies

| # | Risk / dependency | Impact | Mitigation | Source |
|---|---|---|---|---|
| K1 | `llmapi.paratera.com` may not be OpenAI-compatible | Pipeline breaks | **[To Be Confirmed]** at MVP start; abstract the client behind an OpenAI-compatible interface | 01 R11 |
| K2 | LLM may return non-verbatim / hallucinated quotes | Fails Q1 | Prompt forces verbatim quotes; counter-verify (normalized substring match); remove + flag failures | 01 R6 |
| K3 | PDFs may be scanned images (no text layer) | PDF input fails | Warn the user; OCR deferred (02 N6) | 01 A2, 02 N6 |
| K4 | API key / endpoint errors, rate limits, timeout | Analysis fails | Clear error messages; retry; let user fix Settings | US2 |
| K5 | Cost / privacy of sending text to a cloud LLM | User concern | BYO-key; key stored client-side; text goes only to the configured endpoint | 01 R9, 02 §4 |
| K6 | Gap/topic quality is prompt-dependent | Quality-first goal unmet | Design & iterate the gap-mining prompt in Stage 6; incorporate citation-context signals (03 O6) where available | 01 R10, 03 O6 |
| K7 | LLM returns malformed / non-JSON output | Pipeline breaks | Retry once with a repair prompt; on failure show a clear error + "retry" | review #8 |
| K8 | BYO endpoints may block browser CORS | Browser call fails | Document: the configured endpoint must allow browser CORS, or the user runs a local proxy (out of scope) | review #13 |

## 9. Traceability map (where each requirement came from)

| PRD item | Source |
|---|---|
| G1, US1 | 01 R3/R4, 02 §3 |
| G2, US5, Q1 | 01 R6, 02 §6 |
| G3 | 01 R10 |
| G4, US2 | 01 R11 |
| G5, US6 | 01 R7 |
| G6 | 02 §4 |
| US4 | 01 R5 |
| Product form (SPA, one-shot) | 02 §4, 02 §8 |
| Differentiation (evidence-traced topics) | 03 O1 |
| Deferred features | 01 §3, 02 §7 |

## 10. Deferred / out of scope (not in this MVP)

- Live Web-of-Science search *(01 §3)*
- OCR for scanned PDFs *(02 N6)*
- Report export to Word / LaTeX / PDF *(02 N7)*
- Accounts / login / project save & resume, chat, wizard, citation-network graph, multi-user *(02 §7)*

## 11. Acceptance ownership

Per CLAUDE.md §3 (code phase only): **Test** writes `tests/report.md`; **Accept** (read-only) judges each AC item-by-item against this PRD; the **user** issues the final ruling. The mapping below is the acceptance checklist.

| AC | Evidence | Owner |
|----|----------|-------|
| AC1.1–1.5 | Input panel manual/automated cases | Test → Accept |
| AC2.1–2.4 | Settings panel + network capture | Test → Accept |
| AC3.1–3.2 | End-to-end run | Test → Accept |
| AC4.1–4.2 | Report content check | Test → Accept |
| AC5.1–5.3 | Traceability spot-check | Test → Accept |
| AC6.1 | Language toggle | Test → Accept |
| AC7.1 | Copy action | Test → Accept |
| Q1–Q5 | Red-line spot-checks | Accept + user |

## 12. Change record (Stage 4 iteration)

**v0.1 → v0.2** (2026-12-06) — after independent review (29 findings):
- Resolved 3 blockers: unified the traceability rule (remove + flag, Q1/D4 aligned); defined the counter-verify algorithm (normalized substring); redefined "verbatim" as post-normalization match.
- Resolved 10 majors: defined "not verified" state; added RIS/TXT; added no-abstract fallback; defined 1-paper behavior; added malformed-JSON risk (K7); added content-language rule; added dedup; moved deferred items out of the to-do; added Accept role + user ruling + acceptance mapping; added CORS risk (K8).
- Resolved 16 minors: wording/consistency fixes across ACs, DoD, Q-criteria, schema, and citations.

## 13. Unsupported / [To Be Confirmed] items

- **[To Be Confirmed]** Whether `https://llmapi.paratera.com` exposes an OpenAI-compatible `/v1/chat/completions` endpoint (K1).
- **[To Be Confirmed]** Exact BibTeX/RIS parser and pdf.js versions — to be pinned at MVP implementation.
- **[To Be Confirmed]** The gap-mining prompt wording — to be designed and validated in Stage 6.

---

**Next action:** confirm this revised PRD (or request changes) to close Stage 4 and start Stage 5 (Interactive Prototype).
