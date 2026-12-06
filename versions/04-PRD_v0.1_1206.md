# 04 — Product Requirements Document (PRD)

> **AI Gap-Mining Assistant · Stage 4 output**
> Version: v0.1 · Created: 2026-12-06 · Sources: 01-需求确认清单.md (v0.3), 02-产品形态说明书.md (v0.2), 03-竞品分析报告.md (v0.2)
> Status: **draft — under review** (to be challenged by an independent review agent, then revised)

## 1. Development goals

- **G1.** Deliver a single-page web app MVP where a graduate student inputs 1–10 papers (PDF / paste / BibTeX), clicks **Analyze**, and receives a **gap-analysis report** = research gaps + evidence-backed research topics. *(01 R3/R5, 02 §3)*
- **G2.** Enforce the **traceability red line**: every proposed topic must link back to its quotation and source paper; if the link cannot be produced (or a counter-check succeeds), the conclusion is downgraded. *(01 R6, 02 §6)*
- **G3.** Put **output quality first**: gap-mining and topic-proposal quality is the primary success criterion. *(01 R10)*
- **G4.** Let the user control the LLM: editable provider / base URL / API key / model, defaulting to `https://llmapi.paratera.com` and `DeepSeek-V4.1-Flash`. *(01 R11)*
- **G5.** Provide a CN/EN interface-language toggle across all user-facing text. *(01 R7)*

## 2. User stories (main scenarios)

> Each story carries checkable acceptance criteria (AC). Priorities: P0 = must, P1 = should, P2 = nice-to-have.

**US1 — Input literature** *(P0)*
As a graduate student, I want to add 1–10 papers by uploading PDF(s), pasting text/abstract, or importing a BibTeX/reference file, so that I can start an analysis.
- AC1.1 All three input methods are available on one page. *(01 R3)*
- AC1.2 The tool accepts 1–10 papers; beyond 10 it warns and blocks the extra. *(01 R4)*
- AC1.3 PDFs are parsed to text in-browser; pasted text used as-is; BibTeX yields title/author/year/abstract. *(01 A2)*

**US2 — Configure the LLM** *(P0)*
As a user, I want to set the model provider, base URL, API key, and model name, so that I control cost, privacy, and quality.
- AC2.1 A Settings panel exposes provider / base URL / API key / model. *(01 R11)*
- AC2.2 Defaults are pre-filled with `https://llmapi.paratera.com` and `DeepSeek-V4.1-Flash`. *(01 R11)*
- AC2.3 The API key is stored only in the browser (not sent anywhere except the configured endpoint). *(02 §4)*

**US3 — Run the analysis** *(P0)*
As a user, I want to click one button and get a gap report in under ~2 minutes, so that I can move fast.
- AC3.1 One click from the input screen triggers extraction → gap-finding → topic proposal. *(02 §5)*
- AC3.2 With a working endpoint and ≤10 papers, the report renders without dead links or non-functional buttons. *(02 §6, handout Stage 5/6)*

**US4 — Read gaps and topics** *(P0)*
As a user, I want to see the research gaps and suggested topics in a clear report, so that I can use them in my paper.
- AC4.1 The report lists research gaps and, for each, one or more suggested topics. *(01 R5)*
- AC4.2 Each gap/topic is worded in plain language (no unexplained jargon). *(02 §6)*

**US5 — Trace evidence** *(P0)*
As an advisor (or the user), I want to click any topic and see its original quotation and source paper, so that I can verify it is not fabricated.
- AC5.1 Every topic expands to an evidence card: quotation + source paper (author/year/title). *(01 R6, 02 §4)*
- AC5.2 Spot-checking any 3 random topics shows each one traces back to a real quotation in the uploaded papers. *(handout Stage 6 red line)*
- AC5.3 If a topic's quotation cannot be found in the source papers, the topic is downgraded/flagged, not silently kept. *(01 R6, 02 §6)*

**US6 — Switch language** *(P1)*
As a user, I want a single button to switch the whole interface between Chinese and English.
- AC6.1 The toggle switches every user-facing label, message, and report heading (CN ↔ EN). *(01 R7)*

**US7 — Take the result away** *(P1)*
As a user, I want to copy the report (or export it), so that I can paste it into my notes/thesis.
- AC7.1 The report can be copied to the clipboard as formatted text. *(02 §7 N7: full Word/LaTeX export is deferred; copy is in scope)*

## 3. To-do list (grouped by importance)

**P0 — must have**
1. Input panel: PDF upload (pdf.js text extraction), paste text, BibTeX import parser. *(US1)*
2. Settings panel: provider / base URL / API key / model (defaults pre-filled). *(US2)*
3. Analysis pipeline: build prompt → call OpenAI-compatible endpoint → structured JSON (gaps + topics + evidence). *(US3/4)*
4. Report panel: gap list + topic cards, each expandable to quotation + source. *(US4/5)*
5. Traceability check: verify each topic's quotation exists in the source papers; downgrade on failure. *(US5)*

**P1 — should have**
6. Language toggle (CN/EN) with a full string table. *(US6)*
7. Copy-report action. *(US7)*
8. Error handling: no papers, empty PDF text, bad API key, endpoint error, timeout. *(risks §8)*

**P2 — nice-to-have / deferred**
9. BibTeX edge cases (non-standard fields, multiple authors). *(01 A2)*
10. Report export to Word/LaTeX/PDF. *(02 N7)*
11. OCR for scanned PDFs. *(02 N6)*
12. Live Web-of-Science search. *(01 §3, deferred)*

## 4. Definition of Done (DoD)

The MVP is **done** when all of the following are true:
- D1. A user can input 1–10 papers via all three methods (PDF / paste / BibTeX). *(US1)*
- D2. A user can edit the LLM settings and run an analysis against the configured endpoint. *(US2/3)*
- D3. The report renders gaps + topics, and **every** topic expands to a quotation + source. *(US4/5)*
- D4. A random sample of 3 topics all trace back to a verbatim quotation in an uploaded paper; any untraceable one is downgraded. *(US5, red line)*
- D5. The CN/EN toggle switches all visible text. *(US6)*
- D6. The report can be copied. *(US7)*
- D7. `tests/report.md` is filled in by the Test role and the acceptance checklist passes item-by-item. *(CLAUDE.md §3)*

## 5. Quality acceptance criteria

- Q1. **No fabricated references** — every quotation in the report must appear verbatim in an uploaded paper; the counter-check (re-search the quotation in the source text) must pass. *(01 R6)*
- Q2. **End-to-end** — input → extract evidence → find gaps → output topics runs without manual intervention for a valid input. *(handout Stage 6)*
- Q3. **Speed** — report in <2 min for ≤10 papers on a normal endpoint. *(02 §6)*
- Q4. **Simplicity** — a first-time user reaches a report in ≤4 clicks after input is added. *(02 §5)*
- Q5. **No dead UI** — every visible button/link works or is disabled with a reason. *(02 §6)*

## 6. Main flow

1. **Open** the page. *(UI shows empty input panel + Settings + language toggle.)*
2. **(optional) Configure** LLM in Settings (defaults pre-filled). *(US2)*
3. **Add** papers — PDF / paste / BibTeX; tool parses to per-paper text + metadata. *(US1)*
4. **Click Analyze.** *(US3)*
   4a. Extract evidence: the LLM extracts candidate findings/claims with verbatim quotes from the papers.
   4b. Find gaps: the LLM compares findings to identify what is missing / under-studied.
   4c. Propose topics: the LLM turns each gap into research topics, each bound to its supporting quotes.
   4d. Counter-verify: the system re-checks each quote exists in the source text; downgrades failures.
5. **Read** the report: gaps + topics; click any topic → evidence card → quotation + source. *(US4/5)*
6. **Copy** the report. *(US7)*

## 7. Required data

**Input data**
- Papers: PDF binary (text-based) · pasted text/abstract · BibTeX records (title, author, year, abstract, optionally journal/DOI). *(01 R3)*
- LLM config: provider, base URL, API key, model name. *(01 R11)*

**Intermediate data**
- Per-paper: extracted text, metadata (title/author/year).
- Evidence records: `{quotation, paper_id, context}`.

**Output data**
- Report: `{gaps: [{description, topics: [{title, rationale, evidence: [{quotation, source_paper}]}]}]}`. *(01 R5/R6)*

## 8. Risks & dependencies

| # | Risk / dependency | Impact | Mitigation | Source |
|---|---|---|---|---|
| K1 | `llmapi.paratera.com` may not be OpenAI-compatible | Analysis pipeline breaks | **[To Be Confirmed]** at MVP start; abstract the client behind an OpenAI-compatible interface | 01 R11 |
| K2 | LLM may not return verbatim quotes (hallucinated quotes) | Fails Q1 red line | Force verbatim-quote extraction in prompt; counter-verify each quote against source text; downgrade failures | 01 R6 |
| K3 | PDFs may be scanned images (no text layer) | PDF input fails | Warn the user; OCR is deferred (02 N6) | 01 A2, 02 N6 |
| K4 | API key / endpoint errors, rate limits, timeout | Analysis fails | Clear error messages; retry; let user fix Settings | US2 |
| K5 | Cost / privacy of sending text to a cloud LLM | User concern | BYO-key model; key stored client-side; note that text goes to the configured endpoint | 01 R9, 02 §4 |
| K6 | Gap/topic quality is prompt-dependent | Quality-first goal unmet | Design & iterate the gap-mining prompt in Stage 6; quality bar in acceptance | 01 R10 |

## 9. Traceability map (where each requirement came from)

| PRD item | Source |
|---|---|
| G1, US1 | 01 R3/R4, 02 §3 |
| G2, US5, Q1 | 01 R6, 02 §6 |
| G3 | 01 R10 |
| G4, US2 | 01 R11 |
| G5, US6 | 01 R7 |
| US4 | 01 R5 |
| Product form (SPA, one-shot) | 02 §4, 02 §8 |
| Differentiation (evidence-traced topics) | 03 O1 |
| Deferred features | 01 §3, 02 §7 |

## 10. Unsupported / [To Be Confirmed] items

- **[To Be Confirmed]** Whether `https://llmapi.paratera.com` exposes an OpenAI-compatible `/v1/chat/completions` endpoint (K1).
- **[To Be Confirmed]** Exact BibTeX parser and pdf.js versions — to be pinned at MVP implementation.
- **[To Be Confirmed]** The gap-mining prompt wording — to be designed and validated in Stage 6.

---

**Next action:** run the independent review agent on this draft, revise into v0.2, then present for the Stage 4 confirmation gate.
