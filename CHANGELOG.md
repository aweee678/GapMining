# Version Change Log

> The upper part is the "current version table", updated in sync with every version change; the lower part is the change log, append only — old records must not be deleted or altered.

## Current version table

| File         | Current version | Last updated       | Previous version snapshot |
| ---------- | ---- | ---------- | ----- |
| 01-需求确认清单.md | v0.3 | 2026-12-06 19:31 | versions/01-需求确认清单_v0.2_1206.md |
| 02-产品形态说明书.md | v0.2 | 2026-12-06 19:36 | versions/02-产品形态说明书_v0.1_1206.md |
| 03-竞品分析报告.md | v0.2 | 2026-12-06 19:40 | versions/03-竞品分析报告_v0.1_1206.md |
| 04-PRD.md | v0.5 | 2026-12-06 21:35 | versions/04-PRD_v0.4_1206.md |
| prototype.html | v0.4 | 2026-12-06 21:25 | versions/prototype_v0.3_1206.html |
| 05-原型试用脚本.md | v0.2 | 2026-12-06 21:29 | versions/05-原型试用脚本_v0.1_1206.md |
| app.html | v0.4 | 2026-12-06 22:56 | versions/app_v0.3_1206.html |

## Change record format

## v<number> — YYYY-MM-DD HH:MM

- Changed files:
- Reason for change:
- Corresponding dialog.md record:
- Rollback method: copy <file name>_v<previous version number>_<MMDD> from versions/ back to the project root, and strip the version and date suffix

## Record area

## v0.1 — 2026-12-06 19:18

- Changed files: 01-需求确认清单.md (created)
- Reason for change: Stage 1 output — requirement confirmation checklist from the 3-round interview
- Corresponding dialog.md record: [2026-12-06 19:18] deliverable created
- Rollback method: first version; no prior snapshot (—)

## v0.2 — 2026-12-06 19:28

- Changed files: 01-需求确认清单.md (v0.1 → v0.2)
- Reason for change: added R11 (user-configurable LLM settings: provider / base URL / API key / model; defaults base URL = https://llmapi.paratera.com, model = DeepSeek-V4.1-Flash); removed AI-default A3 ("Claude latest") accordingly
- Corresponding dialog.md record: [2026-12-06 19:28] v0.2 | Stage 1 scope change
- Rollback method: copy versions/01-需求确认清单_v0.1_1206.md back to the project root and strip the "_v0.1_1206" suffix

## v0.3 — 2026-12-06 19:31

- Changed files: 01-需求确认清单.md (v0.2 → v0.3)
- Reason for change: Stage 1 confirmation — status changed from "pending user confirmation" to "confirmed"; next action updated to Stage 2
- Corresponding dialog.md record: [2026-12-06 19:31] v0.3 | Stage 1 acceptance / gate
- Rollback method: copy versions/01-需求确认清单_v0.2_1206.md back to the project root and strip the "_v0.2_1206" suffix

## v0.1 — 2026-12-06 19:33

- Changed files: 02-产品形态说明书.md (created)
- Reason for change: Stage 2 output — Product Form Specification for the chosen form A (one-shot report generator)
- Corresponding dialog.md record: [2026-12-06 19:33] v0.1 | Stage 2 solution selection
- Rollback method: first version; no prior snapshot (—)

## v0.2 — 2026-12-06 19:36

- Changed files: 02-产品形态说明书.md (v0.1 → v0.2)
- Reason for change: Stage 2 confirmation — status changed from "pending user confirmation" to "confirmed"; next action updated to Stage 3
- Corresponding dialog.md record: [2026-12-06 19:36] v0.2 | Stage 2 acceptance / gate
- Rollback method: copy versions/02-产品形态说明书_v0.1_1206.md back to the project root and strip the "_v0.1_1206" suffix

## v0.1 — 2026-12-06 19:39

- Changed files: 03-竞品分析报告.md (created)
- Reason for change: Stage 3 output — competitor analysis report + positioning chart + differentiation opportunities
- Corresponding dialog.md record: [2026-12-06 19:39] v0.1 | Stage 3 research — report created
- Rollback method: first version; no prior snapshot (—)

## v0.2 — 2026-12-06 19:40

- Changed files: 03-竞品分析报告.md (v0.1 → v0.2)
- Reason for change: Stage 3 confirmation — status changed from "pending user confirmation" to "confirmed"; next action updated to Stage 4
- Corresponding dialog.md record: [2026-12-06 19:40] v0.2 | Stage 3 acceptance / gate
- Rollback method: copy versions/03-竞品分析报告_v0.1_1206.md back to the project root and strip the "_v0.1_1206" suffix

## v0.1 — 2026-12-06 19:41

- Changed files: 04-PRD.md (created)
- Reason for change: Stage 4 output — PRD draft (goals, user stories, prioritized to-do, DoD, quality criteria, main flow, data, risks, traceability map, [TBC] items)
- Corresponding dialog.md record: [2026-12-06 19:41] v0.1 | Stage 4 — PRD draft written
- Rollback method: first version; no prior snapshot (—)

## v0.2 — 2026-12-06 19:46

- Changed files: 04-PRD.md (v0.1 → v0.2)
- Reason for change: revised after independent review (29 findings: 3 blockers, 10 major, 16 minor) — unified traceability rule, defined counter-verify algorithm + "not verified" state, added RIS/TXT / no-abstract / dedup / malformed-JSON / CORS handling, moved deferred items out of to-do, added Accept role + acceptance mapping
- Corresponding dialog.md record: [2026-12-06 19:46] v0.2 | Stage 4 — PRD revised after independent review
- Rollback method: copy versions/04-PRD_v0.1_1206.md back to the project root and strip the "_v0.1_1206" suffix

## v0.3 — 2026-12-06 19:55

- Changed files: 04-PRD.md (v0.2 → v0.3)
- Reason for change: Stage 4 confirmation — status changed to "confirmed"; next action updated to Stage 5
- Corresponding dialog.md record: [2026-12-06 19:55] v0.3 | Stage 4 acceptance / gate
- Rollback method: copy versions/04-PRD_v0.2_1206.md back to the project root and strip the "_v0.2_1206" suffix

## v0.1 — 2026-12-06 19:56

- Changed files: prototype.html (created), 05-原型试用脚本.md (created)
- Reason for change: Stage 5 output — clickable interactive prototype + trial script
- Corresponding dialog.md record: [2026-12-06 19:56] v0.1 | Stage 5 — prototype + trial script created
- Rollback method: first versions; no prior snapshots (—)

## v0.2 — 2026-12-06 20:33

- Changed files: prototype.html (v0.1 → v0.2)
- Reason for change: Stage 5 feedback — 6-step process navigator, per-paper methodology/results/conclusion extraction, multiple research proposals with editable long descriptions, AI planning comment, PDF drag-and-drop, topic-based paper recommendation (title + desc + DOI)
- Corresponding dialog.md record: [2026-12-06 20:33] v0.2 | Stage 5 — scope change + prototype revision
- Rollback method: copy versions/prototype_v0.1_1206.html back to the project root and strip the "_v0.1_1206" suffix

## v0.3 — 2026-12-06 21:11

- Changed files: prototype.html (v0.2 → v0.3)
- Reason for change: replaced fake placeholder DOIs with real searchable DOIs (clickable https://doi.org/ links); added a Skip button on the topic/recommend step
- Corresponding dialog.md record: [2026-12-06 21:11] v0.3 | Stage 5 — prototype fix (real DOIs + skip button)
- Rollback method: copy versions/prototype_v0.2_1206.html back to the project root and strip the "_v0.2_1206" suffix

## v0.4 — 2026-12-06 21:25

- Changed files: prototype.html (v0.3 → v0.4)
- Reason for change: longer proposal short descriptions; single editable description box with inline group headings; comment step shows final edited description before the AI comment
- Corresponding dialog.md record: [2026-12-06 21:25] v0.4 | Stage 5 — prototype revision (proposal editor + comment)
- Rollback method: copy versions/prototype_v0.3_1206.html back to the project root and strip the "_v0.3_1206" suffix

## v0.4 — 2026-12-06 21:29

- Changed files: 04-PRD.md (v0.3 → v0.4), 05-原型试用脚本.md (v0.1 → v0.2)
- Reason for change: synced both to the revised 6-step prototype flow — paper recommendation (real DOIs + Skip), per-paper methodology/results/conclusion extraction, multiple proposals + single-box editable description, AI comment shown after the final description; added K9 (no fabricated DOIs) and Q2 (DOI resolution)
- Corresponding dialog.md record: [2026-12-06 21:29] v0.4 | Stage 4/5 sync
- Rollback method: copy versions/04-PRD_v0.3_1206.md and versions/05-原型试用脚本_v0.1_1206.md back to the project root and strip the version/date suffixes

## v0.5 — 2026-12-06 21:35

- Changed files: 04-PRD.md (v0.4 → v0.5)
- Reason for change: Stage 4/5 sync confirmation — status → confirmed; next action → Stage 6
- Corresponding dialog.md record: [2026-12-06 21:35] v0.5 | Stage 4/5 sync acceptance / gate
- Rollback method: copy versions/04-PRD_v0.4_1206.md back to the project root and strip the "_v0.4_1206" suffix

## v0.1 — 2026-12-06 21:45

- Changed files: app.html (created)
- Reason for change: Stage 6 MVP — runnable single-file SPA implementing the 6-step flow (settings, Crossref recommendation, import, extraction + counter-verification, gap analysis, proposal editor, comment, CN/EN, copy)
- Corresponding dialog.md record: [2026-12-06 21:45] v0.1 | Stage 6 — Dev completed MVP build
- Rollback method: first version; no prior snapshot (—)

## v0.2 — 2026-12-06 22:10

- Changed files: app.html (v0.1 → v0.2)
- Reason for change: Test-round fixes — C19 parseJSON returns null on garbage; O2 removed dead renderExtract branch; O1 per-proposal traceability (per-proposal quote+source, per-proposal verified flag, clickable DOI source)
- Corresponding dialog.md record: [2026-12-06 22:10] v0.2 | Stage 6 — Dev fix round complete
- Rollback method: copy versions/app_v0.1_1206.html back to the project root and strip the "_v0.1_1206" suffix

## v0.3 — 2026-12-06 22:48

- Changed files: app.html (v0.2 → v0.3)
- Reason for change: extraction writes methodology/results/conclusion in UI language (quote verbatim); proposal generates all six long-description groups non-empty; comment uses only the final proposal description
- Corresponding dialog.md record: [2026-12-06 22:48] v0.3 | Stage 6 — Dev round 3 complete
- Rollback method: copy versions/app_v0.2_1206.html back to the project root and strip the "_v0.2_1206" suffix

## v0.4 — 2026-12-06 22:56

- Changed files: app.html (v0.3 → v0.4)
- Reason for change: topic-page changes — full abstract (no truncation); "(AI Summary)" LLM fallback for missing abstracts; "Show more" paging (offset) with stale-response guard
- Corresponding dialog.md record: [2026-12-06 22:56] v0.4 | Stage 6 — Dev round 4 complete
- Rollback method: copy versions/app_v0.3_1206.html back to the project root and strip the "_v0.3_1206" suffix

(New records are appended below)  
