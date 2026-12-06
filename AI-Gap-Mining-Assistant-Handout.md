# AI Gap-Mining Assistant — Six-Step Independent Development Handout

> **Topic Funnel · Graduate Student AI Development Practice Handout**
>
> **AI Gap-Mining Assistant**
> **Six-Step Independent Development Handout**
> What to do / Why / How to do it
>
> BUILD YOUR OWN AI RESEARCH-GAP MINING ASSISTANT
>
> For graduate students · AI-collaborative development practice
> Six stages · Each step comes with a reference prompt
> 2026

---

## Table of Contents

- Before You Begin .............................................. 1
- Stage 1: Requirement Convergence ............................. 1
- Stage 2: Product Vision ....................................... 2
- Stage 3: Competitor Analysis .................................. 3
- Stage 4: Writing the PRD ...................................... 4
- Stage 5: Interactive Prototype ................................ 5
- Stage 6: Building the MVP ..................................... 6
- Six-Stage Overview ............................................ 8
- Appendix A: Student Brief and Deliverables Checklist ......... 9
- Closing Words ................................................. 9

---

## Before You Begin

This handout takes you through independently building a web-based AI gap-mining assistant. The starting point is a single sentence; the end point is a version that actually runs.

The six stages proceed in order:

① Requirement Convergence → ② Product Vision → ③ Competitor Analysis → ④ Writing the PRD → ⑤ Interactive Prototype → ⑥ Building the MVP

Each stage clarifies three things: **what to do, why, and how to do it.**

You may use the reference prompts directly, but you are encouraged even more to modify them according to your own understanding and requirements. Content in square brackets, set against a shaded background or a dashed underline, **must be replaced with your own actual content.**

Each stage's output is automatically saved by the AI to the project folder, and the AI will read it itself.

**Figure 1 — Six-stage flow and key outputs**

> Six-stage flow:
> 1. **Requirement Convergence** → Requirement Confirmation Checklist
> 2. **Product Vision** → Product Form Specification
> 3. **Competitor Analysis** → Competitor Analysis Report
> 4. **Writing the PRD** → Revised PRD
> 5. **Interactive Prototype** → Prototype + Walkthrough Record
> 6. **Building the MVP** → Runnable Version + Tests
>
> *The output of each stage is handed to the next stage for use; the judgment and trade-offs are yours to make.*

---

## Stage 1: Requirement Convergence

### What to do
Let the AI interview you, guide you into expressing your real requirements, and help you organize them into a "Requirement Confirmation Checklist."

### Why
We often haven't even figured out clearly what we want ourselves — let alone express it professionally, normatively, completely, and rigorously. Let the AI ask and clarify first, and there will be less rework later.

### How to do it
Use Prompt Reference 1 and go through it in one pass: the AI asks, you answer, at most 3 rounds, converging to qualified requirements.

### Prompt Reference 1 — Have the AI interview me and organize a "Requirement Confirmation Checklist"

> I want to build a web-based AI tool that helps graduate students, during academic paper writing, find research gaps from a batch of literature and derive research topics. I am not a professional and don't know how to express requirements. You are a senior product manager; interview me and organize it into `01-需求确认清单.md`.
>
> There are several principles: 1. Ask mostly objective questions; for yes/no questions I may add my opinion, and for single- or multiple-choice questions leave an "Other" option for me to fill in. 2. Only ask me about things that only I can provide and that must be decided by me; think about, research, and complete the rest yourself. 3. Control the number of interview rounds: no more than 5 questions per round, no more than 3 rounds in total, to complete requirement confirmation.
>
> If what I say is not professional enough, first help me rewrite this prompt to be more professional and more rigorous, and then follow it.

**Figure 2 — From one sentence to a requirement checklist: converge in at most 3 rounds**

> - Raw idea: one sentence, many details unstated
> - AI tiered questioning: ask only what you must answer
> - Requirement Confirmation Checklist: every item confirmed by you
>
> *At most 3 rounds · Ask only what you must answer · The rest the AI judges itself*

### Checkpoints

- Every item in the requirement confirmation checklist has content, with no blanks;
- There are no vague requirements like "intelligent" or "easy to use";
- The interview ends within 3 rounds, and you have reviewed the parts the AI decided itself.

---

## Stage 2: Product Vision

### What to do
Compare several approaches, choose one, and write `02-产品形态说明书.md` (Product Form Specification).

### Why
The same idea can produce different products. Compare before deciding, and the direction is clear by the prototyping stage.

### How to do it
Use Prompt Reference 2 and go through it in one pass: first list the approaches and poke holes, then define the product specification.

### Prompt Reference 2 — Compare approaches and define the product form

> Based on `01-需求确认清单.md`, list several different product forms, and clearly describe how users would use each, what capabilities are required, and where the difficulties lie. From the perspectives of three different roles — the time-pressed graduate student, the exacting advisor, and the first-time novice — separately state where each would run into difficulty, where they would have a poor experience, where they might give up…, and how you plan to change it. Finally, give a recommendation and the reasons.
>
> After I make my choice, write `02-产品形态说明书.md`: who it is for, what it does, product type, interaction mode, the user's main usage flow, what must be done well, and the features not being built this time and the reasons.
>
> If what I say is not professional enough, first help me rewrite this prompt to be more professional and more rigorous, and then follow it.

### Checkpoints

- You have compared different approaches and written down the reason for the one you chose;
- One sentence contains the three elements: user, task, and product type;
- The main flow is clearly written, and every feature not being built has a reason.

---

## Stage 3: Competitor Analysis

### What to do
Have the AI, based on the product vision, search the whole web for competitors by itself — including mature products and projects on open-source platforms such as GitHub — and complete a competitor analysis report and a positioning chart.

### Why
AI can scan a large number of web pages, documents, and open-source repositories in one pass, far faster than checking them one by one manually. You are only responsible for verifying sources and judging conclusions; leave the searching and organizing to the AI.

### How to do it
Use Prompt Reference 3 and go through it in one pass: the AI searches for competitors, analyzes them, and turns the results into a decision plan; you make the final call.

### Prompt Reference 3 — Have the AI search for competitors and turn results into a decision

> Based on the product specification (`02-产品形态说明书.md`), search the whole web yourself for all competitors with similar functions, including mature products and projects on open-source platforms such as GitHub. For each, clearly write: functions, features, advantages, how to use it, technical approach (if it can't be determined, write "not disclosed"), what is worth learning, and what can be improved. Attach a source for each item; if you can't find it, write "not found"; save it as `03-竞品分析报告.md`.
>
> Then read this report and draw a positioning chart, listing the capabilities the industry commonly has, as well as the opportunities where others have not done well and we can do well. For each opportunity, clearly state what feature it becomes and on which page it is placed. I will verify the sources and conclusions.
>
> If what I say is not professional enough, first help me rewrite this prompt to be more professional and more rigorous, and then follow it.

**Figure 3 — The AI automatically searches for competitors and positions them**

> Positioning chart:
> - X-axis: **degree of automation**
> - Y-axis: **evidence verifiability**
> - Points plotted: **Your assistant** (top-right), **Elicit** (mid-right), **ResearchRabbit** (mid), **Zotero** (bottom-left)
>
> *Search scope: mature products + open-source platforms such as GitHub; attach a source for each item, and write "not found" if you can't find it.*

### Checkpoints

- The report covers the relevant competitors that could be found, including open-source projects;
- Every piece of information is accompanied by a web page or repository address, and anything not found is written as "not found";
- You have verified the sources, and the positioning chart and differentiation opportunities map to specific features.

---

## Stage 4: Writing the PRD

### What to do
Write a development specification (PRD), iterating through several rounds of "draft → critique → revise."

### Why
Prototyping and coding later will all follow it. The quality of the PRD directly determines the quality of product development.

### How to do it
Use Prompt Reference 4 and go through it in one pass: revise as many rounds as possible — put in more effort now, and there will be less rework later.

### Prompt Reference 4 — Write the PRD and iterate two rounds

> Read `01-需求确认清单.md`, `02-产品形态说明书.md`, and `03-竞品分析报告.md`, and write the product requirements document `04-PRD.md`, including: development goals, user stories covering the main scenarios, a to-do list grouped by importance, definition of done (DoD), quality acceptance criteria, main flow, required data, risks and dependencies. Note which file each item comes from; mark unsupported items as [To Be Confirmed].
>
> Then generate an independent review agent to challenge it: Is the PRD content complete? Is the logic clear? Is the wording rigorous? Are the scenarios specific? Are the requirements clear? Is the solution reasonable? Can the features be checked? What error cases are missing? Who does the acceptance? After listing the issues, revise directly, output a complete new version, resolve the [To Be Confirmed] items, and write a change record.
>
> If what I say is not professional enough, first help me rewrite this passage to be more professional and more rigorous, and then follow it.

**Figure 4 — PRD iterated over two rounds**

> Draft (based on the outputs of the first three stages) → Review (challenge issue by issue) → Revise (address feedback, narrow scope)
>
> *Round 1 resolves "big but hollow" · Round 2 fills in exceptions and acceptance · Keep a change record for every version*

### Checkpoints

- All required parts are present, with no [To Be Confirmed] items left over;
- User stories cover the main scenarios, and every error case has a handling method;
- If you spot a problem, ask; if you have a suggestion, raise it — keep revising until you are satisfied and aligned with the AI's understanding.

---

## Stage 5: Interactive Prototype

### What to do
Build a clickable interactive page prototype, try it repeatedly yourself, invite classmates to try it, record their feedback, and revise it.

### Why
The prototype is used to check whether the logic is reasonable, whether the flow is smooth, and whether the copy is understandable. At this point no real service is connected yet, so changes are fast.

### How to do it
Use Prompt Reference 5 and go through it in one pass: build the prototype, then iterate repeatedly after you and your classmates try it, until you are satisfied.

### Prompt Reference 5 — Build the prototype and get people to try it

> Strictly follow the final version of `04-PRD.md` to build an HTML interactive prototype. Requirement: the main flows must all be experienceable, with no dead links and no non-functional buttons. The prototype supports selecting a user-provided file (display the list only, do not parse the body text).
>
> Write a trial script: everyday tasks, what to observe for each task, questions to ask after the trial, and a problem-recording table. After I find classmates to try it, revise the prototype according to the feedback.
>
> If what I say is not professional enough, first help me rewrite this passage to be more professional and more rigorous, and then follow it.

**Figure 5 — Two steps of prototype validation**

> 1. **Build the prototype** (list the pages and buttons, connect the main flow)
> 2. **Get people to try it** (see where they get stuck, change one thing)
>
> *No real backend calls during the prototype stage · Keep the main flow within 4 steps*

### Checkpoints

- Pages are set up according to actual needs, and the main flow works end to end;
- You found classmates to try it and kept a record;
- You made revisions based on feedback and left traces of the revisions.

---

## Stage 6: Building the MVP

### What to do
Build a runnable version, test it, then accept it item by item, and deliver the code and test records.

### Why
The MVP is used to run one complete route end to end: input literature → extract evidence → find gaps → give topic suggestions backed by evidence.

### How to do it
Use Prompt Reference 6 and go through it in one pass: break down tasks, write code, run tests, and accept item by item.

### Prompt Reference 6 — Develop, test, and accept

> Based on `04-PRD.md` and the interactive prototype, prepare a development plan, and develop the MVP according to the plan.
>
> Enable the separated-powers mode with independent development, testing, and acceptance agents to implement the complete route: input literature → extract evidence → find gaps → give topic suggestions backed by evidence.
>
> If what I say is not professional enough, first help me rewrite this passage to be more professional and more rigorous, and then follow it.

**Figure 6 — MVP main line and three types of testing**

> Main line: Input literature → Extract evidence → Identify gaps → Output topics
>
> Three types of testing:
> - Functional testing (one test case per PO — product owner story)
> - Boundary and exception testing (four categories of situations)
> - End-to-end acceptance (the complete main line)
>
> *Quality red line: pick 3 outputs at random, and every one must click back to the original quotation and its source.*

**Figure 7 — Every result can be traced back to the original text**

> Original quotation → Evidence card → Gap → Research topic → Counter-verification
>
> *If it cannot be traced back, or the counter-check succeeds, the conclusion is downgraded.*

### Checkpoints

- The main line runs end to end: input literature → give topic suggestions backed by evidence;
- Pick a few results at random; all can click back to the original text;
- You have documentation, test records, and an acceptance report.

---

## Six-Stage Overview

**Table 1 — Six-stage process overview**

| Stage | What to do | Output | Prompt |
|---|---|---|---|
| 1. Requirement Convergence | Ask the idea clear | Requirement Confirmation Checklist | Reference 1 |
| 2. Product Vision | Compare approaches, fix the form | Product Form Specification | Reference 2 |
| 3. Competitor Analysis | AI searches competitors, finds differences | Competitor Analysis Report | Reference 3 |
| 4. Writing the PRD | Draft, critique, revise | Iterated PRD | Reference 4 |
| 5. Interactive Prototype | Build it, get people to try it | Prototype + trial record | Reference 5 |
| 6. Building the MVP | Develop, test, accept | Runnable version + tests | Reference 6 |

The six stages total six prompts, one prompt per stage. Each is written in plain language, and the AI will help you polish it into a professional version. The judgments you need to make are: are the requirements right, should the features stay, and are the results reliable?

---

## Appendix A: Student Brief and Deliverables Checklist

### Overall Requirements

- Complete it independently; you may use AI and record the dialogue process and your own judgments.
- Advance through the six stages in order; each later stage uses the previous stage's output.
- Human-in-the-loop: every stage's outcome requires manual confirmation before entering the next stage.
- Only with full human participation and repeated iteration can you get a product with an excellent user experience.

### Per-Stage Deliverables Checklist

**Table 2 — Per-stage delivery requirements**

| Stage | Deliverable | Minimum Requirement | Form |
|---|---|---|---|
| 1 | Requirement Confirmation Checklist | Every item is complete; the parts the AI guessed have been confirmed | Table + dialogue record |
| 2 | Product Form Specification + approach comparison | Positioning contains the three elements, with an abandonment list | Document |
| 3 | Competitor Analysis Report | Every competitor the AI found is written into the report, including open-source projects; each item has a source; includes a positioning chart | Document + table |
| 4 | PRD (with change records) | All parts complete; revised over two rounds | Document |
| 5 | Prototype + trial record | Has trial records and traces of post-revision changes | Prototype screenshots + record table |
| 6 | MVP + test and acceptance materials | Main line runs end to end; spot checks can trace back to the original text | Code repository + test report |

### Assignment: Package and Submit

Organize the materials into the following structure before submitting:

```
<StudentID>-<Name>-gap-mining-assistant/
├── 01-需求确认清单.md
├── 02-产品形态说明书.md
├── 03-竞品分析报告.md
├── 04-PRD（含所有版本）.md
├── 05-原型/（html 文件包）
├── 06-MVP/（github 临时公网链接 + README + 测试报告）
└── 过程证据/（关键对话记录）
```

---

## Closing Words

After going through the six stages, you hold in your hands: a requirement checklist, a product specification, a competitor analysis, a PRD, a prototype, and a runnable version.

Submit them together with your dialogue records. What the reviewer examines is this thread: **what evidence you based your judgments on, what you changed, and why you changed it.**
