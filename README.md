# Claude Code Configuration

My personal Claude Code setup — commands, agents, skills, and global instructions.

## Structure

```
.
├── CLAUDE.md          # Global instructions for all projects
├── settings.json      # Plugin and settings configuration
├── commands/          # Slash commands (/audit, /debug, /docs, etc.)
├── agents/            # Custom agents (enterprise-architect-planner)
└── skills/            # Custom skills (frontend-design)
```

## Commands

| Command | Description |
|---------|-------------|
| `/audit` | Codebase health check |
| `/debug` | Debugger / root cause analyser |
| `/docs` | Documentation generator |
| `/improve-instructions` | CLAUDE.md auditor and improver |
| `/loop` | Autonomous loop — full autonomy mode |
| `/plan` | Strategic planning and execution router |
| `/review` | Code reviewer |
| `/security` | Security scanner |
| `/ship` | Git commit / PR handler |
| `/spec` | Specification generator |
| `/swarm` | Parallel multi-agent team |
| `/test` | Test runner / TDD specialist |

## Agents

- **enterprise-architect-planner** — Analyses codebases and produces comprehensive, enterprise-grade implementation plans before any code is written.

## Skills

- **frontend-design** — Creates distinctive, production-grade frontend interfaces with high design quality.

## Installation

Copy the contents into your `~/.claude/` directory:

```bash
cp CLAUDE.md ~/.claude/
cp settings.json ~/.claude/
cp commands/*.md ~/.claude/commands/
cp agents/*.md ~/.claude/agents/
cp skills/*.md ~/.claude/skills/
```
