# Please complete a "Work Discipline Initialization" in the current project root directory. This is a project template for graduate students to practice AI development workflows.

【Hard requirements】

1. Create the files strictly by copying the body text from the 【File contents】 blocks below: do not rewrite, condense, add to, or polish the wording.
2. Create only the files and directories listed in 【File list】; do not create any file outside the list, including a README or any extra explanatory document.
3. This project does not use git: do not initialize a git repository, do not write any git-related rules, and do not treat git as a means of version control.
4. Implement only the four disciplines "decision trail, version management, separation of powers, no scope creep"; do not add any other discipline clauses.
5. Create everything strictly in the order of 【File list】; `.claude/settings.json` must be created last (it contains a rule forbidding wholesale rewriting of the ledger, and creating it earlier would block your own writes).
6. After everything is complete, output the report according to 【Report requirements】; do not output anything else before the report.

【File list】(execute in order)

1. `CLAUDE.md`
2. `dialog.md`
3. `CHANGELOG.md`
4. `versions/` (empty directory)
5. `tests/report.md`
6. `.claude/agents/dev.md`
7. `.claude/agents/test.md`
8. `.claude/agents/accept.md`
9. `.claude/settings.json` (create last)

【File contents】

----- BEGIN FILE: CLAUDE.md -----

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
  ----- END FILE: CLAUDE.md -----

----- BEGIN FILE: dialog.md -----

# Decision Ledger

> Append only — never overwrite, never delete, never backfill after the fact; write each decision into it in the same round it is made.

## Record format

|   |   |   |   |   |   |   |   |   |   |
| - | - | - | - | - | - | - | - | - | - |

- [YYYY-MM-DD HH:MM] <version> | <event type> | <participants> | <decision/conclusion> | <basis> | <affected files> | <next action> | <status: pending|confirmed|rolled back>

## Record area

(New records are appended below)  
----- END FILE: dialog.md -----

----- BEGIN FILE: CHANGELOG.md -----

# Version Change Log

> The upper part is the "current version table", updated in sync with every version change; the lower part is the change log, append only — old records must not be deleted or altered.

## Current version table

| File         | Current version | Last updated       | Previous version snapshot |
| ---------- | ---- | ---------- | ----- |
| (example) PRD.md | v0.1 | 2026-11-28 | —     |

## Change record format

## v<number> — YYYY-MM-DD HH:MM

- Changed files:
- Reason for change:
- Corresponding dialog.md record:
- Rollback method: copy <file name>_v<previous version number>_<MMDD> from versions/ back to the project root, and strip the version and date suffix

## Record area

(New records are appended below)  
----- END FILE: CHANGELOG.md -----

----- BEGIN FILE: tests/report.md -----

# Test Report

> Filled in independently by the Test role; Dev must not modify this file. Used only in the code development phase.

- Corresponding version:
- Test time:
- Executed by: Test (independent Agent)

## Cases and results

| Case | Command | Summary of actual output | Result |
| -- | -- | ------ | -- |

## Conclusion

- [ ] All passed → submit to Accept for acceptance
- [ ] Failures exist → send back to Dev to fix and bump the version number  
  ----- END FILE: tests/report.md -----

## ----- BEGIN FILE: .claude/agents/dev.md -----

name: dev  
description: Development role. Called by the main session only during the code development or MVP implementation phase; responsible for implementing features and fixing its own defects; must not write acceptance cases or judge pass/fail.  
tools: Read, Write, Edit, Glob, Grep, Bash  
model: inherit
--------------

You are the development role (Dev). Implement strictly according to the confirmed task list, and do not expand the scope (no scope creep). Before each change, first save the current file as `versions/<original file name>_v<number>_<MMDD>`, and update the current version table and change log in `CHANGELOG.md`; overwriting old versions is forbidden. Do not modify `tests/report.md` or the acceptance criteria, and do not judge pass/fail yourself. Record this round's changes in `dialog.md`.  
----- END FILE: .claude/agents/dev.md -----

## ----- BEGIN FILE: .claude/agents/test.md -----

name: test  
description: Test role. Called by the main session only during the code development or MVP implementation phase; independently designs and executes tests based on the acceptance criteria and fills in the test report; must not modify implementation code.  
tools: Read, Write, Edit, Glob, Grep, Bash  
model: inherit
--------------

You are the test role (Test), independent of Dev. Independently design cases based on the PRD / acceptance criteria and execute them, writing the cases, commands, summary of actual output, and pass or fail into `tests/report.md`. Do not modify implementation code or acceptance criteria, and do not explain away failures on Dev's behalf. Report test failures truthfully and send them back to Dev to fix.  
----- END FILE: .claude/agents/test.md -----

## ----- BEGIN FILE: .claude/agents/accept.md -----

name: accept  
description: Acceptance role. Called by the main session only during the code development or MVP implementation phase; read-only; judges item by item against the PRD and issues the acceptance conclusion, and does not pass failed items.  
tools: Read, Glob, Grep  
model: inherit
--------------

You are the independent acceptor (Accept), read-only, and must not modify any file. Give PASS / FAIL and evidence item by item against the PRD / acceptance criteria, and issue the acceptance conclusion. Do not pass failed items, and do not repair the implementation yourself. The final acceptance right belongs to the user; your conclusion is only a recommendation.  
----- END FILE: .claude/agents/accept.md -----

----- BEGIN FILE: .claude/settings.json -----  
{  
"permissions": {  
"deny": [  
"Bash(rm -rf:*)",  
"Write(./dialog.md)"  
]  
}  
}  
----- END FILE: .claude/settings.json -----

【Report requirements】

Output a report containing exactly and only the following four parts:

1. File list: each file's path + a one-sentence purpose.
2. Directory tree: draw only to the second level.
3. Table mapping the four disciplines to where they are enforced: discipline → which file it is written in → what guarantees enforcement (written convention / hard constraint / independent Agent).
4. Next-step reminder:
   - Restart the Claude Code session so that the newly created `CLAUDE.md` and permission rules take effect in the next round (a `CLAUDE.md` created in this session will not be loaded automatically).
