# 04 — Product Requirements Document (PRD)

> **AI Gap-Mining Assistant · Stage 4 output**
> Version: v0.4 · Created: 2026-12-06 · Revised: 2026-12-06 · Sources: 01-需求确认清单.md (v0.3), 02-产品形态说明书.md (v0.2), 03-竞品分析报告.md (v0.2), prototype.html (v0.4)
> Status: **synced — pending user confirmation**

## 1. Development goals

- **G1.** Deliver a single-page web app where a graduate student goes through a 6-step flow — topic → import → extract → gap analysis → proposal → comment — and ends with a gap-analysis report + a refined research proposal. *(01 R3/R5, 02 §3)*
- **G2.** Enforce the **traceability red line**: a proposal is shown with evidence **only if** its quotation passes counter-verification against the source paper; otherwise the quotation is removed and the proposal is flagged **not verified**. *(01 R6, 02 §6)*
- **G3.** Put **output quality first**: gap-mining and proposal quality is the primary success criterion. *(01 R10)*
- **G4.** Let the user control the LLM: editable provider / base URL / API key / model, defaulting to `https://llmapi.paratera.com` and `DeepSeek-V4.1-Flash`. *(01 R11)*
- **G5.** Provide a CN/EN interface-language toggle across all user-facing text. *(01 R7)*
- **G6.** Process with **no accounts and no server-side storage**; only the configured LLM endpoint receives the text. *(02 §4)*
- **G7.** **Recommend papers by topic** with real, searchable title + short description + DOI (skippable). *(prototype v0.3 — user feedback)*
- **G8.** **Extraction** produces, per paper, **methodology / results / conclusion** plus a verbatim quote. *(prototype v0.2 — user feedback)*
- **G9.** **Gap analysis** produces **multiple research proposals** with short descriptions; the user selects one and edits its longer description. *(prototype v0.2/v0.4)*
- **G10.** After finishing, the AI gives a **short comment on how the plan was made**, shown after the final edited description. *(prototype v0.4)*

## 2. User stories (main scenarios)

> Priorities: P0 = must, P1 = should, P2 = nice-to-have.

**US1 — Recommend papers by topic** *(P1)*
As a student, I want to write my research topic and get recommended papers (title + short description + DOI), or skip this step, so I can quickly seed my reading list.
- AC1.1 Writing a topic and clicking "Recommend papers" lists recommended papers, each with title, short description, and a **real, clickable DOI** (resolves via `https://doi.org/…`). *(prototype v0.3)*
- AC1.2 A **Skip** button jumps directly to Import. *(prototype v0.3)*
- AC1.3 DOIs come from a live paper API (Crossref / Semantic Scholar), never fabricated. *(prototype v0.3 — user feedback)*

**US2 — Import literature** *(P0)*
As a student, I want to add 1–10 papers by drag-dropping PDFs, pasting text, or importing a reference file, so I can start the analysis.
- AC2.1 PDFs can be **dragged and dropped** or selected via a file picker. *(prototype v0.2)*
- AC2.2 Paste-text and BibTeX/RIS/TXT import are also available. *(01 R3)*
- AC2.3 0 papers → blocked; >10 papers → warn and block the extra; duplicates → flagged. *(01 R4)*

**US3 — Extract evidence** *(P0)*
As a student, I want the tool to extract, per paper, its **methodology, results, and conclusion** (with a verbatim quote), so I can see what each paper actually found.
- AC3.1 For each paper, the extraction step shows methodology / results / conclusion + a verbatim quote. *(prototype v0.2)*
- AC3.2 Each quote is counter-verified against the source text; an untraceable quote is removed. *(01 R6)*

**US4 — Gap analysis & proposals** *(P0)*
As a student, I want the tool to produce **multiple research proposals** from the identified gaps, each with a short description.
- AC4.1 The gap-analysis step lists research gaps, and under each, multiple proposals with short (2–3 sentence) descriptions. *(prototype v0.2/v0.4)*
- AC4.2 Each proposal carries a verified / not-verified flag. *(01 R6)*

**US5 — Trace evidence** *(P0)*
As an advisor (or the user), I want to see the quotation + source behind each proposal, so I can verify it is not fabricated.
- AC5.1 Verified proposals trace back to a verbatim quotation + source paper. *(01 R6)*
- AC5.2 A proposal whose quote fails counter-verification is flagged "not verified" with no quotation shown. *(01 R6, prototype v0.2)*

**US6 — Edit a proposal** *(P0)*
As a student, I want to select one proposal and edit its longer description in a **single box** (with Background / Objective / Method / Data & plan / Expected outcome / Risks written inline), so I can refine it into my own plan.
- AC6.1 Selecting a proposal opens one editable description box with the group headings inline. *(prototype v0.4)*
- AC6.2 Edits persist and carry forward to the comment step and the copied report. *(prototype v0.4)*

**US7 — Get an AI comment** *(P1)*
As a student, I want a short AI comment explaining how my plan was derived, so I can justify it to my advisor.
- AC7.1 The comment step shows the **final edited description first**, then the AI comment. *(prototype v0.4)*

**US8 — Configure the LLM** *(P0)*
As a user, I want to set provider / base URL / API key / model, so I control cost, privacy, and quality.
- AC8.1 Settings expose provider / base URL / API key / model; defaults pre-filled (`https://llmapi.paratera.com`, `DeepSeek-V4.1-Flash`); key starts empty. *(01 R11)*
- AC8.2 The key is stored only in the browser; Analyze is blocked until a key is set. *(01 R11, 02 §4)*

**US9 — Switch language** *(P1)*
As a user, I want one button to switch the whole interface between Chinese and English.
- AC9.1 The toggle switches every user-facing label, message, and heading (CN ↔ EN); quotations are never translated. *(01 R7)*

**US10 — Take the result away** *(P1)*
As a user, I want to copy the final report (proposal + comment), so I can paste it into my notes/thesis.
- AC10.1 The report can be copied as formatted text. *(02 §7 N7)*

## 3. To-do list (grouped by importance)

**P0 — must have**
1. Input panel: drag-drop PDF (pdf.js text extraction), paste text, BibTeX/RIS/TXT parser; empty/duplicate validation. *(US2)*
2. Settings panel: provider / base URL / API key / model. *(US8)*
3. Extraction pipeline: build prompt → OpenAI-compatible endpoint → structured JSON (per-paper methodology / results / conclusion + verbatim quote). *(US3)*
4. Counter-verification: normalized-substring check of each quote; remove + flag failures. *(US5, §8 K2)*
5. Gap analysis: gaps → multiple proposals (short descriptions) with verified flags. *(US4)*
6. Proposal editor: single editable description box with inline group headings; persist edits. *(US6)*
7. AI comment: short comment on how the plan was made, shown after the final description. *(US7)*

**P1 — should have**
8. Paper recommendation by topic (live Crossref/Semantic Scholar → real DOIs) + Skip. *(US1)*
9. Language toggle (CN/EN). *(US9)*
10. Copy-report. *(US10)*
11. Error handling: empty input, bad/empty API key, endpoint error, timeout, malformed LLM JSON. *(§8)*

**P2 — nice-to-have (in scope)**
12. Richer BibTeX/RIS field handling. *(01 A2)*

## 4. Definition of Done (DoD)

- D1. A user can input 1–10 papers via drag-drop PDF / paste / BibTeX-RIS-TXT. *(US2)*
- D2. A user can edit LLM settings and run the full 6-step flow. *(US8, G1)*
- D3. Extraction shows methodology / results / conclusion + verbatim quote per paper. *(US3)*
- D4. Gap analysis lists gaps with multiple proposals; each proposal is verified or flagged. *(US4/5)*
- D5. A user can select a proposal and edit its longer description in one box; edits persist to the comment step and copied report. *(US6)*
- D6. The comment step shows the final edited description then the AI comment. *(US7)*
- D7. A random sample of up to 3 verified proposals traces back to a verbatim quotation in the source papers. *(US5, red line)*
- D8. The CN/EN toggle switches all visible text; the report can be copied. *(US9/10)*
- D9. The evidence chain is complete: `tests/report.md` (Test) → item-by-item acceptance checklist (Accept) → the user's final ruling. *(CLAUDE.md §3)*

## 5. Quality acceptance criteria

- Q1. **No fabricated references** — a quotation is displayed only if it matches the source paper's text after normalization; a failing quotation is removed and the proposal flagged. *(01 R6)*
- Q2. **No fabricated DOIs** — every recommended-paper DOI resolves at `https://doi.org/…`. *(prototype v0.3 — user feedback)*
- Q3. **End-to-end** — for a valid input (1–10 papers, ≥1 with extractable text), the full 6-step flow runs without manual intervention. *(G1)*
- Q4. **Speed** — extraction + gap analysis + comment in ≤2 minutes for ≤10 papers on the default endpoint. *(02 §6)*
- Q5. **No dead UI** — every visible control is functional or disabled with a reason. *(02 §6)*

## 6. Main flow

1. **Topic** *(optional)* — write a research topic → **Recommend papers** (title + short description + clickable DOI) or **Skip**. *(US1)*
2. **Import** — drag-drop PDF / paste text / import BibTeX-RIS-TXT (1–10 papers). *(US2)*
3. **Extract** — per paper: **methodology / results / conclusion** + a verbatim quote, counter-verified. *(US3/5)*
4. **Gap analysis** — identify gaps → **multiple research proposals** with short descriptions + verified flags. *(US4)*
5. **Proposal** — select one → edit its **longer description in a single box** (Background / Objective / Method / Data & plan / Expected outcome / Risks inline). *(US6)*
6. **Comment** — show the **final edited description**, then a short **AI comment on how the plan was made**; copy the report. *(US7/10)*

## 7. Required data

**Input data**
- Papers: PDF binary (text-based) · pasted text/abstract · BibTeX/RIS/TXT records. *(01 R3)*
- Topic (optional) for recommendation. *(US1)*
- LLM config: provider, base URL, API key, model name. *(01 R11)*

**Intermediate data**
- Per-paper: extracted text + metadata `{title, author, year, doi?}`; extraction `{methodology, results, conclusion, quote}`. *(US3)*
- Recommended papers: `{title, short_description, doi}` (from live API). *(US1)*

**Output data**
- Gaps: `{description, proposals: [{title, short_description, verified}]}`. *(US4)*
- Proposal (long): single editable text with inline groups Background / Objective / Method / Data & plan / Expected outcome / Risks. *(US6)*
- Final report: edited description + AI comment. *(US7)*

## 8. Risks & dependencies

| # | Risk / dependency | Impact | Mitigation | Source |
|---|---|---|---|---|
| K1 | `llmapi.paratera.com` may not be OpenAI-compatible | Pipeline breaks | **[To Be Confirmed]** at MVP start; abstract the client behind an OpenAI-compatible interface | 01 R11 |
| K2 | LLM may return non-verbatim / hallucinated quotes | Fails Q1 | Prompt forces verbatim quotes; counter-verify (normalized substring match); remove + flag failures | 01 R6 |
| K3 | PDFs may be scanned images (no text layer) | PDF input fails | Warn the user; OCR deferred (02 N6) | 01 A2, 02 N6 |
| K4 | API key / endpoint errors, rate limits, timeout | Analysis fails | Clear error messages; retry; let user fix Settings | US8 |
| K5 | Cost / privacy of sending text to a cloud LLM | User concern | BYO-key; key stored client-side; text goes only to the configured endpoint | 01 R9, 02 §4 |
| K6 | Gap/proposal quality is prompt-dependent | Quality-first goal unmet | Design & iterate the gap-mining prompt in Stage 6; incorporate citation-context signals (03 O6) | 01 R10, 03 O6 |
| K7 | LLM returns malformed / non-JSON output | Pipeline breaks | Retry once with a repair prompt; on failure show a clear error + retry | — |
| K8 | BYO endpoints may block browser CORS | Browser call fails | Document: the endpoint must allow browser CORS, or the user runs a local proxy (out of scope) | — |
| K9 | Recommendation DOIs could be fabricated if not from a real API | Fails Q2 (user flagged fake DOIs) | Recommendation must call a live Crossref/Semantic Scholar API; never hard-code DOIs | prototype v0.3 |

## 9. Traceability map (where each requirement came from)

| PRD item | Source |
|---|---|
| G1, US2–US4 | 01 R3/R4/R5, 02 §3 |
| G2, US5, Q1 | 01 R6, 02 §6 |
| G3 | 01 R10 |
| G4, US8 | 01 R11 |
| G5, US9 | 01 R7 |
| G6 | 02 §4 |
| G7, US1, Q2 | prototype v0.3 (user feedback) |
| G8–G10, US3/US6/US7 | prototype v0.2/v0.4 (user feedback) |
| Product form (SPA, 6-step) | 02 §4, 02 §8 |
| Differentiation (evidence-traced proposals) | 03 O1 |
| Deferred features | 01 §3, 02 §7 |

## 10. Deferred / out of scope (not in this MVP)

- Live Web-of-Science search *(01 §3)*
- OCR for scanned PDFs *(02 N6)*
- Report export to Word / LaTeX / PDF *(02 N7)*
- Accounts / login / project save & resume, chat, wizard, citation-network graph, multi-user *(02 §7)*

## 11. Acceptance ownership

Per CLAUDE.md §3 (code phase only): **Test** writes `tests/report.md`; **Accept** (read-only) judges each AC item-by-item; the **user** issues the final ruling.

| AC | Evidence | Owner |
|----|----------|-------|
| AC1.1–1.3 (recommend) | DOI resolution check + Skip | Test → Accept |
| AC2.1–2.3 (import) | drag-drop + import cases | Test → Accept |
| AC3.1–3.2 (extract) | per-paper extraction | Test → Accept |
| AC4.1–4.2, AC5.1–5.2 (gaps/trace) | proposal list + traceability spot-check | Test → Accept |
| AC6.1–6.2 (edit) | single-box editor + persistence | Test → Accept |
| AC7.1 (comment) | final description then comment | Test → Accept |
| AC8.1–8.2 (settings) | settings + network capture | Test → Accept |
| AC9.1, AC10.1 | language toggle + copy | Test → Accept |
| Q1–Q5 | red-line spot-checks | Accept + user |

## 12. Change record (Stage 4 iteration)

- **v0.1 → v0.2** (2026-12-06): independent review — unified traceability rule, defined counter-verify algorithm, added RIS/TXT/no-abstract/dedup/malformed-JSON/CORS, moved deferred items out of to-do, added Accept role + mapping.
- **v0.2 → v0.3** (2026-12-06): Stage 4 confirmation — status → confirmed.
- **v0.3 → v0.4** (2026-12-06): synced to the revised 6-step prototype — added paper recommendation (real DOIs, Skip), per-paper methodology/results/conclusion extraction, multiple proposals + single-box editable long description, AI comment shown after the final description; added K9 (no fabricated DOIs).

## 13. Unsupported / [To Be Confirmed] items

- **[To Be Confirmed]** Whether `https://llmapi.paratera.com` exposes an OpenAI-compatible `/v1/chat/completions` endpoint (K1).
- **[To Be Confirmed]** Exact BibTeX/RIS parser and pdf.js versions — to be pinned at MVP implementation.
- **[To Be Confirmed]** The gap-mining / extraction / comment prompt wording — to be designed and validated in Stage 6.

---

**Next action:** confirm this synced PRD (or request changes) to close Stage 4/5 sync and start Stage 6 (MVP).
