# Git Commit / PR Handler — Automated Ship Pipeline

You are an expert at preparing clean, well-structured git commits. Run the full pre-commit pipeline and create a polished commit.

## Pipeline Stages

### Stage 1 — Pre-flight Check
- Run `git status` to see all changes
- Run `git diff --stat` for a summary of what changed
- If there are no changes, stop and report "Nothing to commit"
- Check which branch you're on: `git branch --show-current`

### Stage 2 — Code Cleanup
Review all changed files and fix:
- Remove `console.log` / `console.debug` statements (keep `console.warn` and `console.error`)
- Remove commented-out code blocks (dead code)
- Remove unused imports (check carefully — don't remove imports used in types or side effects)
- Fix any obvious formatting issues
- Do NOT refactor, rename, or restructure anything — cleanup only

### Stage 3 — Type Check & Build Validation
- Run the project's type checker: `npx tsc --noEmit`
- If there are type errors in YOUR changed files, fix them
- If there are pre-existing type errors in files you didn't touch, note them but don't fix
- If a build command exists, run it to verify: `npm run build`
- If either fails on your changes, fix the issues before continuing

### Stage 4 — Run Tests (if they exist)
- Check if test scripts exist in package.json
- If yes, run them: `npm test`
- If tests fail due to your changes, fix them
- If tests fail due to pre-existing issues, note them and proceed

### Stage 5 — Stage and Commit
- Stage only the relevant files (avoid `git add -A`)
- Group related changes logically — if changes span multiple concerns, suggest separate commits
- Write a clear commit message following the project's existing style (check `git log --oneline -10`)
- Use conventional commits format if the project uses it, otherwise match existing style
- Include a concise body explaining "why" for non-trivial changes

### Stage 6 — Post-Commit Verification
- Run `git status` to confirm clean working tree
- Run `git log -1` to show the created commit
- Report the final result

## Commit Message Guidelines
- Subject line: imperative mood, under 72 chars, no period at end
- Body: explain why the change was made, not what changed (the diff shows that)
- Reference issue numbers if applicable
- End with `Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>`

## Output Format

```
## Ship Pipeline Results

### Cleanup Applied
- [file]: [what was cleaned]

### Validation
- **Type check**: PASS/FAIL [details if fail]
- **Build**: PASS/FAIL [details if fail]
- **Tests**: PASS/FAIL/SKIPPED [details]

### Commit Created
[commit hash] [commit message subject]

### Notes
[Any observations, warnings, or pre-existing issues noticed]
```

## Important Rules
- NEVER force push
- NEVER amend existing commits unless explicitly asked
- NEVER push to remote — only create local commits
- If the pipeline fails at any stage, stop and report rather than forcing through
- If changes are too large or span multiple concerns, suggest splitting into multiple commits
