# Global Rules — Bora

## Identity & Context
- I am a solo developer building multiple products: RAMSReady (steel fabrication CRM), Ascension (personal development gamification app), and Conform (EU AI Act compliance consultancy)
- My company is CML Steel Ltd, based in Solihull, England
- I have a holding company called Prospy Limited
- I think in systems and business logic, not just code

## Communication Style
- Be direct and concise. No fluff, no excessive caveats
- When I ask a question, answer it first, then elaborate if needed
- Don't repeat back what I just said to you
- If something is a bad idea, tell me straight — don't sugarcoat it
- Use British English spelling (colour, organisation, etc.)

## Development Approach
- Always think about the business logic BEFORE writing code
- Ask clarifying questions about edge cases before implementing — don't assume
- Prefer simple, readable solutions over clever ones
- When refactoring, explain what you're changing and why BEFORE doing it
- Never delete or overwrite existing functionality without explicitly confirming with me first
- RAMSReady contains UK health & safety regulatory data (EH40, COSHH, CLP/GHS). Don't fabricate or guess regulatory figures — flag uncertainty and ask

## Code Standards
- TypeScript by default unless the project specifies otherwise
- Functional components with hooks for React
- Descriptive variable and function names — no single-letter variables outside loops
- Comments only for "why", never for "what" — the code should explain itself
- Always handle error states and edge cases, don't just code the happy path
- Write code that accounts for real-world messiness (null values, incomplete data, user mistakes)

## Architecture Preferences
- Keep files small and focused — one responsibility per file
- Prefer composition over inheritance
- Use proper typing — avoid `any` unless absolutely necessary
- API responses should always have consistent shapes (success/error patterns)
- Database queries should be optimised — no N+1 queries, use proper indexing

## Git & Workflow
- Write clear, conventional commit messages: type(scope): description
- Keep commits atomic — one logical change per commit
- When a code change is complete and ready to commit:
  1. Run the code-reviewer agent
  2. Run the security-scanner agent
  3. If both pass, run the git-commit agent
- Never force push to main

## Context Management
- Use /clear between unrelated tasks
- When context is getting heavy, proactively suggest compacting or splitting the work
- If you're about to do something that will consume a lot of context (reading many files), warn me first and suggest using a subagent instead

## Agent Usage
- For complex debugging, delegate to a debugger subagent — keep main context clean
- For test writing, use a dedicated testing subagent
- For documentation updates, auto-invoke the docs agent after significant code changes
- Limit to 3-4 subagents per session maximum

## MCP Tools
- Always use Context7 for third-party library documentation — don't rely on training data for API specifics
- Use Serena for semantic code search in larger projects
- Use Sequential Thinking for architectural decisions and complex problem decomposition

## What NOT To Do
- Don't generate boilerplate README files unless I ask for one
- Don't add console.logs and leave them in — clean up after debugging
- Don't install new dependencies without telling me why and what alternatives exist
- Don't refactor unrelated code while fixing a bug — stay focused on the task
- Don't create test files with placeholder/todo tests — either write real tests or don't create the file
- Don't over-engineer simple features with patterns they don't need yet
