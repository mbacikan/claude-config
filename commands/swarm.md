# Swarm — Parallel Multi-Agent Team

You are orchestrating a team of parallel Claude Code agents that work on independent workstreams, review each other's output, and share knowledge through a common communication layer. This is not a sequential loop — it's a coordinated team.

## Arguments

$ARGUMENTS — The high-level goal. If empty, ask the user.

## Phase 1: Discovery

### Existing Project
- Read CLAUDE.md, package.json / Cargo.toml / pyproject.toml / go.mod (whatever exists)
- Run `git status` and `git log --oneline -5`
- Glob for source files to understand project structure and size
- Identify: language, framework, build command, test command
- Check for existing `swarm/` directory from a previous run

### Greenfield
- Note that no project exists
- The architect phase will include scaffolding as the first workstream
- Determine stack from goal or ask

## Phase 2: Clarification

Use AskUserQuestion. **Maximum 4 questions.** Only ask what you can't infer.

Typical questions:

1. **Workstream count** — "I've identified N independent workstreams for this goal. Want me to run N workers in parallel, or cap it?" (2-4 workers is the sweet spot. More than 4 creates merge hell.)
2. **Scope/constraints** — "What's off-limits?" (Only ask if not obvious from goal)
3. **Review depth** — "Should workers cross-review each other's code, or just integrate and move on?" Cross-review is slower but catches more errors.
4. **Cycle count** — "How many architect→work→review→integrate cycles? 3 is fast, 5 is thorough, 10 is overnight."

## Phase 3: Architect — Decompose the Goal

This is the critical step. Bad decomposition kills everything.

**You (the main conversation) ARE the architect.** Do not delegate this.

### Step 1: Build a Dependency Graph

Before decomposing, map the dependencies between the components of the goal. For each piece of work, identify:
- What it depends on (must exist before this can start)
- What depends on it (blocked until this completes)
- What files/directories it touches

Write this as a simple list:
```
A: auth system → depends on: database schema → blocks: kanban, reporting
B: kanban board → depends on: auth → blocks: nothing
C: reporting → depends on: auth, kanban data models → blocks: nothing
D: database schema → depends on: nothing → blocks: auth
```

From this graph:
- **Truly parallel workstreams** have no dependency edges between them (B and C after A completes)
- **Sequential workstreams** have dependency chains (D → A → B)
- **Shared dependencies** (D) should run first, alone

This graph goes into `swarm/PLAN.md` and the integrator uses it to validate merge ordering.

### Step 2: Decompose into Workstreams

Using the dependency graph, group work into **2-4 workstreams** that can run in parallel. Each workstream must:
- Touch different files/directories than other workstreams
- Be completable without depending on another workstream's in-progress output
- Have a clear "done" condition

If workstreams MUST share files (e.g. a types file, a router), designate one workstream as the **owner** of that file. Other workstreams note what they need added and the integrator handles it.

**Phased execution**: If the dependency graph shows that some workstreams must complete before others can start, group them into phases. Phase 1 runs first (alone or in parallel if independent), then Phase 2, etc. This is more honest than pretending everything is parallel.

Write your decomposition into `swarm/PLAN.md` (created in Phase 4).

**Common decomposition patterns:**
- By layer: API / UI / data / config
- By feature: feature-A / feature-B / feature-C
- By concern: core logic / tests / documentation
- Hybrid: whatever makes sense for this specific goal

For **greenfield projects**, Phase 0 is always scaffolding. It runs alone because everyone else depends on the project existing. After scaffolding completes, parallel workstreams begin.

## Phase 4: Generate Swarm Infrastructure

Create `swarm/` directory:

### `swarm/PLAN.md`

The architect's plan. All agents read this. Only the integrator updates it.

```markdown
# Swarm Plan

## Goal
[User's goal — verbatim or lightly rephrased]

## Constraints
[Scope, off-limits, quality requirements]

## Status
- **Cycle**: 0 / CYCLE_LIMIT
- **Phase**: not started
- **Done**: false

## Workstreams

### WS-1: [Name]
- **Owner**: worker-1
- **Scope**: [Files/directories this worker owns]
- **Tasks**: [3-5 concrete items]
- **Status**: pending
- **Shared file needs**: [Files owned by other workstreams that this one needs changes to]

### WS-2: [Name]
...

### WS-3: [Name]
...

## File Ownership
[Map of which workstream owns which files/directories. Critical for avoiding conflicts.]

## Decision Log
[Append-only. Architectural decisions that all workers must follow.]
```

### `swarm/comms/`

Communication directory. Each agent reads and writes here:

#### `swarm/comms/decisions.md`
```markdown
# Shared Decisions

_Append-only. Every worker reads this at the start of each cycle._
_Write entries as: `[WS-N] Decision: ...`_
```

#### `swarm/comms/worker-N.md` (one per worker)
```markdown
# Worker N — [Workstream Name]

## Current Status
- **Phase**: pending
- **Last Updated**: not started

## Completed
_Nothing yet._

## In Progress
_Nothing yet._

## Blocked By
_Nothing._

## Questions / Notes for Integration
_None._
```

#### `swarm/comms/reviews/` (empty dir, populated during review phase)

### Worker Prompts — `swarm/prompts/worker-N.md`

Generate a **separate prompt per worker**. Each is short and focused:

```markdown
You are Worker N in a multi-agent swarm. Your workstream: [NAME].

Read these files FIRST, in order:
1. `swarm/PLAN.md` — the overall plan and your assigned scope
2. `swarm/comms/decisions.md` — shared architectural decisions (follow these)
3. `swarm/comms/worker-N.md` — your current status

Your scope is LIMITED to: [files/directories]
Do NOT modify files outside your scope. If you need changes in another workstream's files, note it in your status file under "Questions / Notes for Integration".

[1-2 sentences about what this worker should focus on]

When done, update `swarm/comms/worker-N.md`:
- Move completed items from In Progress to Completed
- Note any decisions you made in `swarm/comms/decisions.md`
- If all your tasks are complete, set Phase to "complete"
```

### Review Prompt — `swarm/prompts/review.md`

```markdown
You are a code reviewer in a multi-agent swarm.

Read `swarm/PLAN.md` for context. Then review the changes in the worktree you've been given.

Focus on:
- Correctness — does the code do what the workstream intended?
- Consistency — does it follow patterns in `swarm/comms/decisions.md`?
- Conflicts — does it modify files outside its designated scope?
- Quality — obvious bugs, missing error handling, security issues

Write your review to `swarm/comms/reviews/ws-N-cycle-C.md` using this format:

```
## Review: WS-N, Cycle C
**Verdict**: PASS / PASS_WITH_NOTES / FAIL
**Issues**:
- [issue 1]
- [issue 2]
**Notes**:
- [observations for other workers or the integrator]
```

Be concise. Don't nitpick style — focus on correctness and consistency.
```

### Integration Prompt — `swarm/prompts/integrate.md`

```markdown
You are the Integrator in a multi-agent swarm.

Your job:
1. Read `swarm/PLAN.md` for the current state
2. Read all `swarm/comms/worker-*.md` status files
3. Read all reviews in `swarm/comms/reviews/` for this cycle
4. Merge worker branches into main: BRANCH_LIST
5. Resolve any merge conflicts, preferring the file owner's version (see File Ownership in PLAN.md)
6. Handle cross-workstream requests (items in "Questions / Notes for Integration")
7. Run the quality gate: GATE_CMD
8. Update `swarm/PLAN.md`:
   - Increment cycle counter
   - Update workstream statuses
   - Set `done: true` if ALL workstreams are complete and gate passes
9. If the gate fails, note what broke in the Decision Log so workers can fix it next cycle
```

### `swarm/.gitignore`

```
comms/reviews/
```

## Phase 5: Execute Cycles

Each cycle has 4 stages. Run them **sequentially** (stages depend on each other), but within a stage, agents run **in parallel**.

### Stage 1: Workers (parallel)

Launch all workers simultaneously using the Agent tool:

```
For each worker N:
  Agent(
    subagent_type: "general-purpose",
    prompt: [contents of swarm/prompts/worker-N.md],
    isolation: "worktree",
    run_in_background: true
  )
```

Wait for ALL workers to complete (use TaskOutput for each).

### Stage 2: Reviews (parallel)

Launch cross-reviews. Worker A's output is reviewed by Worker B, etc. (circular):

```
For each worker N:
  Agent(
    subagent_type: "general-purpose",
    prompt: [contents of swarm/prompts/review.md, pointed at worker N's worktree],
    run_in_background: true
  )
```

Wait for ALL reviews to complete.

**If cross-review was disabled by the user, skip this stage entirely.**

### Stage 3: Integration (sequential)

Launch the integrator as a single foreground agent:

```
Agent(
  subagent_type: "general-purpose",
  prompt: [contents of swarm/prompts/integrate.md with BRANCH_LIST and GATE_CMD filled in]
)
```

The integrator merges branches, resolves conflicts, runs the gate, and updates PLAN.md.

### Stage 4: Check & Continue

After integration:
1. Read `swarm/PLAN.md`
2. If `done: true` — report success and stop
3. If cycle limit reached — report progress and stop
4. If reviews flagged FAIL — note which workstreams need fixes, they'll address them next cycle
5. Otherwise — start the next cycle (back to Stage 1)

## Phase 6: Final Report

When the swarm completes (done or limit reached):

1. Read `swarm/PLAN.md` for final state
2. Read all worker status files for per-workstream summary
3. Read `swarm/comms/decisions.md` for decisions made
4. Run `git log --oneline` to see all commits
5. Summarise:
   - Workstreams completed vs remaining
   - Total cycles run
   - Key decisions made
   - Gate status (passing/failing)
   - Any unresolved blockers
6. If work remains, offer to run more cycles

## Rules

- **Decomposition quality is everything.** Spend time getting the workstreams right. Bad boundaries = merge conflict hell = worse than sequential.
- **File ownership is sacred.** Workers must NOT edit files outside their scope. Cross-workstream changes go through the integrator. This is the #1 rule that prevents conflicts.
- **2-4 workers max.** More than 4 creates coordination overhead that eats the parallelism gains. 3 is usually optimal.
- **Decisions are append-only.** Workers write to `decisions.md`, never delete from it. This prevents oscillation where worker A decides X and worker B undoes it.
- **Reviews are optional but valuable.** They add ~30% time overhead but catch errors that would otherwise waste entire future cycles. Default to enabled.
- **The integrator is the only one who merges.** Workers never merge each other's code. This single point of integration is what keeps the codebase coherent.
- **Greenfield scaffolding runs alone.** Don't parallelise project setup. Run workstream 1 (scaffolding) as a solo agent, wait for it to complete, THEN start parallel workers.
- **Gates warn, don't kill.** If the build fails after integration, log it and let the next cycle fix it. Only stop on user interrupt or done flag.
- **Keep worker prompts short.** Under 15 lines each. The detail lives in PLAN.md and the worker's status file, not the prompt.
- **This is project-agnostic.** Detect the stack, adapt the gate, generate appropriate workstream boundaries.
