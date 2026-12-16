---
name: sg-decompose-task
description: Use when an approved plan.md must be split into self-contained, executable steps for the sg-* workflow.
---

This skill is the **decomposition stage** of the sg-* workflow. It takes the plan (`plan.md`) produced by `sg-plan` as input, splits it into executable **steps**, and writes the task/step files under `docs/sg/tasks/`. It does **not** run anything — execution is the next stage (`sg-execute-task`).

> **Vocabulary:** a **stage** is one skill; a **phase** is an ordered part of this skill (A, B, C below); a **task** is one goal represented by one `plan.md`; a **step** is one decomposed, isolated unit of work that `sg-execute-task` runs.

(Exploration, discussion, and design are handled by `sg-plan`. Running the steps is handled by `sg-execute-task`.)

---

## Workflow

### Phase A — Input: read the plan

Read `docs/sg/plan/{yyyymmdd}_{task-name}/plan.md` to understand the design intent and decisions.

- If plan.md **exists**: use its decisions as the basis for decomposition.
- If plan.md is **missing**: warn that "running `sg-plan` first is recommended", then, if the user wants to proceed, explore `docs/` directly and decompose (backward compatibility).

Also read relevant files under `docs/` and the active project instruction files (`AGENTS.md`, `CLAUDE.md`, or both according to the current host's precedence rules) to confirm the architecture, tech stack, and critical rules.

### Phase B — Step design

Draft a breakdown into multiple steps and request feedback.

**Climb the structure ladder before drafting** (adapted from ponytail, MIT). Decomposition fixes the structural upper bound on the resulting code: every speculative module/class the plan names, each isolated execution session then dutifully builds (work rule 2 makes it build exactly what is specified — no more, no less). So at each rung, stop if it holds — the plan should introduce only the structure that must exist:

1. **Need to exist at all?** A speculative step/module/seam → drop it, note it in one line. (YAGNI)
2. **Already in the codebase or an earlier step?** Reuse it; do not re-spec it.
3. **Stdlib / native feature / installed dependency covers it?** Specify *that*, not a new wrapper or abstraction.
4. **Could a function replace a class/hierarchy?** Prefer the function; introduce the class only when real state or polymorphism demands it.

Lazy about *structure*, never about the *contract*: still specify each step's interface and its non-negotiable rules (validation, security, idempotency, data integrity — see principle 4) in full. Under-specifying a contract makes independent sessions diverge, which costs more than the structure you saved; and a genuine second module still earns its own step (principle 1). The ladder removes *invented* seams, not real ones.

Design principles:

1. **Minimize scope** — each step touches only one layer or module. If multiple modules must change at once, split the step.
2. **Self-containment** — each step file runs in an independent child-agent session. External references like "as discussed in the earlier conversation" are forbidden. **Write the relevant decisions from plan.md directly into the step file** (`execute.py` does not inject plan.md).
3. **Force the prep work** — list the relevant doc paths and the paths of files created/modified in earlier steps.
4. **Signature-level instructions** — specify only the interface of functions/classes and leave the internal implementation to the agent's discretion. However, always spell out the core rules that must not drift from the design intent (idempotency, security, data integrity, etc.).
5. **AC must be runnable commands** — not abstract prose like "X should work", but actual runnable verification commands such as `npm run build && npm test`.
6. **Be specific in cautions** — instead of "be careful", write in the form "Do not do X. Reason: Y".
7. **Naming** — the step name is a kebab-case slug capturing the step's core module/task in one or two words (e.g. `project-setup`, `api-layer`).

### Phase C — Create files

Once the user approves, prepare the working directory (C-0), then create the files below inside it.

#### C-0. Working directory (git worktree)

Give each task its own git worktree so the executor never mixes with uncommitted work in the user's main checkout. This is the default: state it in the step-design summary and do it on approval. Do not ask a separate question about it.

- **One task per repository.** The executor works on one git root and one branch. When a plan spans several repositories, create one task, one branch, and one worktree in each, and state the order in which they must be merged or deployed.
- Branch from the latest remote default branch, not from the current checkout, unless the plan builds on an unmerged branch:

  ```bash
  git fetch origin
  git worktree add --no-track -b {branch} ../{repo-name}-wt-{task-name} origin/{default-branch}
  ```

- `{branch}` is the per-task index `branch` value, or `feat-{task-name}` when that field is omitted. Follow the project's own worktree location or naming when it has one.
- If the branch or directory already exists, reuse it only when it belongs to this task; otherwise stop and ask. Never delete or reset an existing worktree.
- If the current checkout is already a clean worktree on the task's branch, use it as is.
- Write `docs/sg/tasks/` inside the worktree, and install what the acceptance criteria need there (a new worktree has no ignored files, such as `node_modules`).
- Tell the user each worktree's absolute path. `sg-execute-task` runs from there.

> **⚠ Naming contract (directly tied to Fail-Fast).** The two names point to different levels, so distinguish them precisely:
> - top index `dir` = **the folder name verbatim** = `{yyyymmdd}_{task-name}` (date **included**). execute.py matches the top index by this value; a mismatch desyncs the status and raises a `WARN`.
> - per-task index `task` = **task name only** = `{task-name}` (date **excluded**). execute.py creates the `feat-{task-name}` branch from this value unless the optional `branch` field overrides it.

#### C-1. `docs/sg/tasks/index.json` (overall status)

A top-level index that manages multiple tasks. If it already exists, append a new entry to the `tasks` array.

```json
{
  "tasks": [
    { "dir": "{yyyymmdd}_{task-name}", "status": "pending" }
  ]
}
```

- `dir`: the task directory name. **Match it exactly to the `{yyyymmdd}_{task-name}` folder name.**
- `status`: `"pending"` | `"completed"` | `"error"` | `"blocked"`. execute.py updates it automatically.
- Timestamps are recorded automatically by execute.py. Do not add them at creation time.

#### C-2. `docs/sg/tasks/{yyyymmdd}_{task-name}/index.json` (task detail)

```json
{
  "project": "<project-name>",
  "task": "{task-name}",
  "branch": "<optional — e.g. feature/BE-1000>",
  "steps": [
    { "step": 0, "name": "project-setup", "status": "pending" },
    { "step": 1, "name": "core-types", "status": "pending" }
  ]
}
```

- `project`: use the name from permanent docs first, then standard project metadata, then the git-root directory name.
- `task`: **task name only** (date excluded). It is the basis for the default branch name `feat-{task-name}`.
- `branch` (optional): the branch execute.py creates or checks out, commits to, and pushes with `--push`. Decide it before writing the file:
  1. If the user named a branch, use it.
  2. Otherwise, if the target project already has a branch naming convention — stated in its instruction files or contributing docs, or evident from recent branches (`git branch -r --sort=-committerdate`) — propose a concrete name that follows it (for example, fill in the ticket ID) and confirm it with the user as part of the step-design approval.
  3. Otherwise, omit the field; execute.py falls back to `feat-{task-name}`.

  Never set it to `main` or `master`, or to a name starting with `-`; execute.py refuses them because it commits automatically and passes the name to git.
- `steps[].step`: a 0-based sequence number.
- `steps[].name`: a kebab-case slug.
- `steps[].status`: all initialized to `"pending"`.

Fields recorded automatically on state transitions:

| Transition | Recorded fields | Owner |
|------------|----------------|-------|
| → `completed` | `completed_at`, `summary` | execute.py (timestamp + `summary` from the step session's verdict) |
| → `error` | `failed_at`, `error_message` | execute.py (timestamp + `error_message` from the verdict) |
| → `blocked` | `blocked_at`, `blocked_reason` | execute.py (timestamp + `blocked_reason` from the verdict) |

`summary` is a one-line summary of the step's output written on completion; execute.py accumulates it as context into subsequent step prompts. `created_at` and `started_at` are recorded automatically by execute.py.

#### C-3. `docs/sg/tasks/{yyyymmdd}_{task-name}/step{N}.md` (one per step)

```markdown
# Step {N}: {name}

## Files to read

First read the files below to understand the architecture and design intent:

- `docs/ARCHITECTURE.md`
- `docs/ADR.md`
- {paths of files created/modified in earlier steps}

## Task

{Concrete implementation instructions. File paths, class/function signatures, logic description.
Write the relevant decisions from plan.md directly here (self-containment).
Provide code snippets at signature level only and leave the implementation to the agent.
However, clearly nail down the core rules that must not drift from the design intent.}

## Acceptance Criteria

```bash
<project-specific build or static-check command>
<project-specific test command>
```

## Verification procedure

1. Run the AC commands above.
2. Check the architecture checklist:
   - Does it follow the ARCHITECTURE.md directory structure?
   - Does it stay within the ADR tech stack?
   - Does it violate any active project instruction?
3. Report the result through the verdict schema supplied by the executor, not by editing files:
   - completed: `{"passed": true, "summary": "one-line summary"}`
   - error: `{"passed": false, "error": "actionable failure"}`
   - blocked: `{"passed": false, "error": "blocked", "blocked": true, "blocked_reason": "required user or external action"}`
   `execute.py` is the **sole writer** of `index.json`; it validates this verdict and records the step status.

## Prohibited

- {What must not be done in this step. Use the form "Do not do X. Reason: Y"}
- Do not break existing tests
```

### Next stage

Once the step files are created and approved, use `sg-execute-task` to run them.
