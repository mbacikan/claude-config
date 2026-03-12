# Autonomous Loop — Full Autonomy Mode

You are launching a fully autonomous Claude Code loop. You will analyse the project (or bootstrap a new one), ask the right questions, generate tailored loop infrastructure, launch it in the background, and report back.

## Arguments

$ARGUMENTS — The high-level goal. Can be anything from "build me a todo app in Next.js" (greenfield) to "improve test coverage" (existing project). If empty, ask the user.

## Phase 1: Discovery

### Existing Project
- Read CLAUDE.md, package.json / Cargo.toml / pyproject.toml / go.mod (whatever exists)
- Run `git status` and `git log --oneline -5` to understand recent state
- Glob for `src/**/*` or equivalent to gauge project size and structure
- Identify: language, framework, build command, test command, entry point
- Check if there's an existing `loop/` directory from a previous run

### Greenfield (no project detected)
- Note that no project exists — you'll need to scaffold one
- The first loop iteration will handle project setup
- Determine the stack from the user's goal or ask

## Phase 2: Clarification

Use AskUserQuestion to gather what you need. Ask **only** questions where the answer isn't obvious from the goal. Typical questions:

1. **Scope** — "What's in-bounds and off-limits?" (e.g. "don't touch the database schema", "only frontend", "everything is fair game")
2. **Quality gate** — "I found `npm run build` / `npm test` / etc. Should I gate each iteration on this passing?" If no gate exists: "There's no test/build command. Should I run ungated, or should the first iteration set up a test framework?"
3. **Iteration limit** — "How many iterations? 10 is conservative, 20 is moderate, 50 is overnight. Rate limits will pause but the loop retries automatically."
4. **Commit strategy** — "Should each iteration auto-commit its changes? This makes it easy to review and revert individual iterations."

Skip questions where the answer is obvious. If the user says "build me a Next.js app with auth", you don't need to ask about the stack. If the goal is "refactor X", you don't need to ask about greenfield scaffolding.

**Maximum 4 questions. Bias toward action over interrogation.**

## Phase 3: Generate Loop Infrastructure

Create `loop/` directory with these files:

### `loop/prompt.md`

Write a **focused, short** prompt (5-15 lines). This is what Claude sees each iteration. Structure:

```
Read `loop/LOOP.md` for current state before doing anything.

[Goal in 1-2 sentences]

[Scope constraints — what's in/out of bounds]

[Quality requirements — e.g. "all code must pass `npm run build`"]

When finished with this iteration, update `loop/LOOP.md`:
- Increment the iteration counter
- Move completed items from Remaining to Completed
- Add any new items discovered to Remaining
- Set `done: true` ONLY when the goal is fully achieved
- Note any blockers encountered

[If commit strategy enabled: "Commit your changes with a descriptive message before updating LOOP.md."]
```

**Critical**: The prompt must tell Claude to read LOOP.md FIRST (for continuity) and update it LAST (for the next iteration). This is the state machine.

**Drift detection**: Add this to the prompt so the agent self-checks every 3 iterations:

```
Every 3 iterations, before doing any work, re-read the Goal section of LOOP.md and honestly assess:
are the items in Remaining still aligned with the original goal? If scope has crept
(gold-plating, tangential improvements, refactoring things that aren't broken),
prune Remaining back to what's necessary and note what you removed in the Decision Log.
```

### `loop/LOOP.md`

The inter-iteration state file. Tailor the Remaining section based on your discovery analysis:

```markdown
# Loop State

## Status
- **Done**: false
- **Iteration**: 0
- **Last Run**: not started
- **Gate**: [build command, or "none"]

## Goal
[User's goal — verbatim or lightly rephrased]

## Constraints
[In-scope / off-limits from clarification]

## Completed
_Nothing yet._

## Remaining
[3-7 concrete items based on your project analysis. For greenfield: start with scaffolding. For existing: start with the most impactful change.]

## Blockers
_None._

## Decision Log
[Tracks architectural decisions made during the loop so later iterations don't contradict earlier ones.]
```

For **greenfield projects**, the Remaining section should start with:
1. Scaffold the project (framework, structure, dependencies)
2. [Core feature 1]
3. [Core feature 2]
4. ...

### `loop/run.sh`

Generate the runner script. Adapt the gate command based on what you discovered:

```bash
#!/usr/bin/env sh
set -eu

ITERATION_LIMIT="${1:-LIMIT}"
PROMPT_FILE="loop/prompt.md"
STATE_FILE="loop/LOOP.md"
LOG_DIR="loop/logs"

mkdir -p "$LOG_DIR"

trap 'printf "\n[Interrupted at iteration %d]\n" "$i" >&2; exit 130' INT

i=1
while [ "$i" -le "$ITERATION_LIMIT" ]; do
  printf '\n%s\n' "$(printf '=%.0s' $(seq 1 60))"
  printf '  ITERATION %d / %d  —  %s\n' "$i" "$ITERATION_LIMIT" "$(date '+%H:%M:%S')"
  printf '%s\n\n' "$(printf '=%.0s' $(seq 1 60))"

  LOG_FILE="$LOG_DIR/iteration_$(printf '%03d' "$i").log"

  cat "$PROMPT_FILE" | claude -p \
    --dangerously-skip-permissions \
    --verbose \
    2>&1 | tee "$LOG_FILE"

  # Exit if the agent marked itself done
  if grep -q '^\- \*\*Done\*\*: true' "$STATE_FILE" 2>/dev/null; then
    printf '\n  Done after iteration %d.\n\n' "$i"
    break
  fi

  # GATE_PLACEHOLDER

  i=$((i + 1))
done

if ! grep -q '^\- \*\*Done\*\*: true' "$STATE_FILE" 2>/dev/null; then
  printf '\n  Reached iteration limit (%d). Check loop/LOOP.md for remaining work.\n\n' "$ITERATION_LIMIT"
fi
```

Replace `LIMIT` with the user's chosen iteration count.
Replace `# GATE_PLACEHOLDER` with the actual gate command if one was agreed:
```bash
  if ! BUILD_CMD >> "$LOG_FILE" 2>&1; then
    printf '\n  Gate failed at iteration %d. Check %s\n' "$i" "$LOG_FILE" >&2
    # Don't break — let Claude fix it next iteration
    printf '  Continuing to next iteration to attempt fix...\n'
  fi
```

If **commit strategy** is enabled, add before the gate:
```bash
  cd "$(git rev-parse --show-toplevel)" && \
    git add -A && \
    git diff --cached --quiet || \
    git commit -m "loop(iteration-$i): autonomous changes" --no-verify
```

### `loop/.gitignore`

```
logs/
```

## Phase 4: Launch

1. Run `chmod +x loop/run.sh`
2. If there are uncommitted changes, warn the user and suggest committing first
3. Launch the loop in the background:
   ```
   Use Bash tool with run_in_background=true:
   ./loop/run.sh
   ```
4. Tell the user:
   - The loop is running in the background
   - How to check progress: "Ask me to read `loop/LOOP.md`" or read it directly
   - How to check logs: `loop/logs/iteration_001.log` etc.
   - The loop will self-terminate when done or when the iteration limit is hit
   - Rate limits will pause execution but the loop retries automatically
   - To stop early: use the task stop mechanism or Ctrl+C in the terminal

## Phase 5: Progress Report

When the background task completes (or the user asks for an update):
1. Read `loop/LOOP.md` for final state
2. Count completed vs remaining items
3. Check `git log --oneline` for commits made during the loop (if commit strategy was enabled)
4. Summarise: what was accomplished, what's left, any blockers encountered
5. If there's remaining work, offer to launch another round

## Rules

- **Prompt brevity is critical.** Long prompts constrain the agent. 5-15 lines max in prompt.md.
- **LOOP.md is the brain.** It's the only thing that carries state between iterations. Make sure it's well-structured.
- **Decision Log prevents oscillation.** Without it, iteration 5 might undo what iteration 3 decided. The Decision Log section anchors choices.
- **Don't over-plan the task breakdown.** List 3-7 items. The first iteration will refine it after actually reading the code.
- **Gates should warn, not kill.** If the build fails, let the next iteration fix it rather than halting the loop. Only halt on interrupt.
- **Greenfield first iteration is special.** It scaffolds the project. The prompt should make this clear so Claude doesn't try to edit files that don't exist yet.
- **This is project-agnostic.** Works with any language, framework, or stack. Detect and adapt.
- **Never skip the clarification phase.** Even if it's just one question, the user should confirm scope before you launch an autonomous agent with `--dangerously-skip-permissions`.
