# Project Work Discipline

All work in this project (every session, every subtask, every subagent) must comply with the following four disciplines. Each clause is judged by checkable artifacts; a verbal claim of "done" is not accepted.

## 1. Decision trail (dialog.md)

- `dialog.md` in the project root is the single decision ledger: append only — never overwrite, never delete, never backfill after the fact; write each decision into it in the same round it is made.
- Events that must be recorded: the full text of the user's prompt, requirement and scope confirmation, solution selection, scope changes, version releases and rollbacks, test and acceptance conclusions, failures and blockers.
- Every record uses a fixed format (no field may be omitted):

```text
- [YYYY-MM-DD HH:MM] <version> | <event type> | <participants> | <decision/conclusion> | <basis> | <affected files> | <next action> | <status: pending|confirmed|rolled back>
```

- Before the end of each round, verify: every decision of this round is in the ledger, otherwise this round is not complete.

## 2. Version management (pure file versions, no git)

- Deliverable files in the workspace keep their original names (e.g. `PRD.md`, `prototype.html`) and are always the current latest version; take a snapshot before any change, and never overwrite the previous version in place.
- Version numbers are counted per file: `v<major>.<minor>`, e.g. `v0.1`, `v0.2`; a uniform project-wide version number is not required.
- Before changing a file, first copy its current version into the single-level `versions/` directory, named `<original file name>_v<number>_<MMDD>`, e.g. `PRD_v0.2_1128.md`. Do not create subdirectories; copy only the file you are about to change this time, and do not copy files you are not changing.
  |  |  |  |  |
  | --- | --- | --- | --- |
- `CHANGELOG.md` maintains a "current version table" (file | current version | last updated | previous version snapshot path); update that table in sync with every version change and append a change record; old records must not be deleted or altered.
- Rollback = copy the target snapshot from `versions/` back to the project root, strip the version and date suffix from the file name, and register the reason and target version in `dialog.md`; deleting historical snapshots is forbidden, and `rm -rf` is forbidden.
- Before delivery you must be able to answer: What is the current version? Where is the previous version snapshot? How do I get back to the previous version?
- This project does not require git; whether to use it is the user's decision, and this discipline itself does not depend on git.

## 3. Separation of powers (enabled only during the code development phase)

- In the code development / MVP implementation phase, enable three independent Agents: Dev, Test, Accept; do not enable them for planning, research, PRD, prototype, or documentation tasks.
- The three roles are carried by Agents with independent contexts; they may not be combined in one Agent, and no role may approve its own work; role definitions are in `.claude/agents/`, and Accept is granted read-only tools only.
- Role boundaries:
  - Dev: only implements features and fixes its own defects; must not write or modify acceptance cases, must not judge pass/fail, and must not modify acceptance criteria.
  - Test: independently designs and executes tests based on the acceptance criteria and produces `tests/report.md`; must not modify implementation code or acceptance criteria.
  - Accept: judges item by item against the PRD and issues the acceptance conclusion; must not modify implementation or tests, and must not pass any failed item.
- Evidence chain: `tests/report.md` → acceptance checklist (item-by-item PASS / FAIL + evidence) → user's final ruling; a missing link means the work is not complete.
- On failure, send it back to Dev to fix and bump the version number; the final acceptance right belongs to the user, and an Agent's "pass" is only a recommendation.

## 4. No scope creep (scope discipline)

- The scope of work is based solely on the task list / PRD confirmed by the user for the current round.
- Unauthorized actions are forbidden: adding features, refactoring unrelated code, switching tech stacks or dependencies, adding files and directories, modifying configuration, writing unrequested documentation, or expanding the test or research scope.
- Actions within scope that are normal: reading files, running existing tests, fixing defects you introduced this round, and the minimal technical decisions necessary to complete the confirmed goal.
- If necessary work outside the scope is discovered: stop immediately, output a "change request" (reason, affected files, cost, consequences of not doing it), record it in `dialog.md`, and do it only after written approval.
- Any out-of-scope change that has already happened must be rolled back to the most recent version and recorded; do not keep "helpful extras".  
