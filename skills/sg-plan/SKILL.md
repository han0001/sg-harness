---
name: sg-plan
description: Use when designing a feature, clarifying intent before implementation, or turning an initial request into an approved plan.md.
---

# Plan a task

This is the **design stage** of the sg-* workflow. It resolves the decision tree with the user and writes `plan.md` plus a human-readable `plan.html` under `docs/sg/plan/{yyyymmdd}_{task-name}/`.

**Do not implement.** Do not create task state or step files in this stage.

## Workflow

### A. Explore first

Read the repository and the permanent documentation relevant to the requested design before asking questions. Read the active project instruction files when present (`AGENTS.md`, `CLAUDE.md`, or both), following the current host's precedence rules.

Answer codebase questions by inspecting the repository. Read-only exploration subagents are optional when the host supports them and parallel exploration is useful; otherwise explore directly. Keep the design interview in the main conversation.

### B. Interview

Resolve the design with the user using this contract:

1. Ask only decisions that the repository and docs cannot answer.
2. Resolve dependencies first so later choices build on earlier ones.
3. Ask one question at a time and include a recommended answer with its reason.
4. Record each choice, reason, and trade-off for the decision log, with who decided it and when. Keep rejected options and why they were dropped.
5. When a source document (requirements, spec) changes, re-check only the changed parts against the plan and update it.
6. Before asking for approval, check the plan's factual claims against their evidence (a subagent may do this). Report only what must be fixed and what must be decided; drop wording-level remarks.
7. Present the resulting design, then ask for direct confirmation such as “Approve this design and create `plan.md` and `plan.html`?” Do not treat a prior answer or silence as approval.

The interview may use a host-provided questioning skill when available, but this contract is self-contained and remains authoritative.

### C. Generate the plan

After approval, create two files in `docs/sg/plan/{yyyymmdd}_{task-name}/`:

- `plan.md`: the design document below. It is the source of truth; the next stages read only this file.
- `plan.html`: the same design written for a human reader (see below).

- `{yyyymmdd}`: today's date, for example `20260616`.
- `{task-name}`: a one- or two-word kebab-case slug, for example `csv-import`.

The folder name is the mapping key for the next stage. The `sg-decompose-task` skill must reuse `{yyyymmdd}_{task-name}` verbatim under `docs/sg/tasks/`.

```markdown
---
task: {task-name}
date: {yyyymmdd}
status: design
task_dir: {yyyymmdd}_{task-name}
---

# Design Document: {title}

## 1. Goal and Motivation
{What and why. The current problem and the direction of the fix.}

## 2. Conceptual Model
{Core structure and data flow. Cover each item below; write "N/A" in one line when it does not apply.}
- User journey: who does what, and what the system shows and records, in order. Group a long journey into meaningful units. For a change, put current and new side by side on each line, marked unchanged / changed / new.
- Sequence diagrams: one per flow between components, including where a failure goes (retry, give up).
- Data changes: one table flow per action that writes to a store. Rows are the steps of the action in order, starting from the state just before it; columns are the tables it touches, cause to effect. In each cell, write the rows that step creates, updates (`old → new`), or deletes, with example values. When a table the reader would expect to change does not, say so and why. Take tables, columns, and values from the code that performs the action, not from memory.
- States: for each stateful object, which event moves it to which state.
- Interface contracts: request, response, and error examples for each new or changed API, event, or message. Back conventions such as field naming with evidence from the code. For a contract another party owns, cite its source and the version at that time.
- Shared validation rules: rules that several places must enforce, in one table.

## 3. Decisions
{Decisions approved during the interview. Also cover each item below, or "N/A" in one line:}
- Impact, rollout order, and rollback.
- Precautions for irreversible or far-reaching operations, and the human steps with their owners.
- Left to implementation: the plan holds decisions and contracts only. List how a contract will be kept (processing order, query method) without deciding it, and leave it to `sg-decompose-task`.

## 4. Open Questions
{Items deferred to implementation, with a default or recommendation and a status (awaiting answer / decided / closed) for each.}

## 5. Decision Log
{Each choice, its reason, its trade-off, and who decided it when. Rejected options with the reason.}
```

#### `plan.html`

Write it from the finished `plan.md`. It adds no decision of its own; when the two disagree, `plan.md` wins. When `plan.md` changes later, update `plan.html` to match.

- Open with a short summary: what changes, what stays, and what is still open. Put items that need a decision first.
- Make current versus new visible at a glance (for example, a marker per unchanged / changed / new line).
- Show each rule with a worked example (real inputs and results), not only an abstract statement.
- Draw the section 2 items; do not leave them as prose. Draw every item that `plan.md` does not mark "N/A":
  - User journey: the steps in order, with who acts, what they see, and current versus new.
  - Sequence diagram: one lane per component, time running down, numbered messages, and failure paths drawn apart from the normal path. Use inline SVG or HTML/CSS.
  - Table flow: steps down, tables across. At every step, redraw the rows each table holds so far, add new rows at the bottom in green, and highlight only the changed values in yellow with the old value above. Mark example or planned rows as such. Check that each step starts from the previous step's end values and that totals match their ledger rows.
- If the host offers a skill for one of these drawings (for example, `table_flow_view` for the table flow), use it and embed its result, so that `plan.html` stays one file.
- Before reporting, open `plan.html` when the host can, and check that every drawing renders and that none is missing.
- Use tables for per-file or per-case decisions. Add other left-to-right diagrams only where order matters.
- Keep the five sections of `plan.md` so a reader can move between the two files.
- Use plain words, and explain a project term the first time it appears.
- Make one self-contained file: inline CSS, no external scripts or fonts, readable in light and dark mode and at phone width. Escape `<`, `>`, and `&` in code and quoted text.
- If the host can show HTML to the user (for example, a preview or an artifact), offer it. Ask before publishing it outside the repository.

### Next stage

Once the plan exists, use `sg-decompose-task` to turn it into executable steps.
