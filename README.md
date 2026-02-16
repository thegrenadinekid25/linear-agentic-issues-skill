# Linear Agentic Issues

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) for creating self-contained Linear issues that serve as complete prompts for AI coding agents.

## What it does

When invoked, this skill guides Claude Code to create Linear issues structured for autonomous execution. Each issue is a complete, copy-paste-ready prompt with:

- Clear objective and context
- Execution pattern (see below)
- Verification commands
- Binary success criteria
- Git workflow with issue ID tracking

## Two execution patterns

### Pattern A: Ralph Wiggum Loop

For mechanical tasks with programmatically verifiable completion. Named after [Geoffrey Huntley's methodology](https://ghuntley.com/ralph/).

**Best for:** migrations, test coverage, CRUD, refactors, lint fixes, UI components

The agent iterates autonomously until all success criteria pass, accumulating guardrails from failures.

### Pattern B: Opus-Plans-Haiku-Executes

For architectural decisions requiring judgment and high-context planning.

**Best for:** system design, complex debugging, performance optimization, API design, integrations

Opus subagent plans the approach, then Haiku subagents execute the plan in parallel.

## Installation

Copy the `.skill` file to your Claude Code skills directory:

```bash
# Download the skill file
cp linear-agentic-issues.skill ~/.claude/skills/
```

Or install from the repo:

```bash
# Clone and copy
git clone https://github.com/connorwfspencer/linear-agentic-issues-skill.git
cp linear-agentic-issues-skill/linear-agentic-issues.skill ~/.claude/skills/
```

## Usage

In Claude Code, invoke the skill when creating development issues:

```
Create a Linear issue for adding user authentication
```

The skill will structure the issue with the appropriate execution pattern, verification commands, and success criteria based on the task type.

## Pattern selection

| Task type | Pattern | Why |
|-----------|---------|-----|
| Database migrations | Ralph | Mechanical, verifiable |
| Auth flow design | Opus then Haiku | Needs architectural judgment |
| Test coverage | Ralph | Mechanical, verifiable |
| Debug intermittent failure | Opus then Haiku | Unknown cause, needs investigation |
| REST to GraphQL migration | Hybrid | Opus plans, Ralph executes phases |
| CRUD for new entity | Ralph | Mechanical, known pattern |

## Included templates

The `references/patterns.md` file contains ready-to-use templates for:

- Database/schema changes
- Feature implementation (hybrid: design + data layer + UI)
- AI/ML features
- Testing
- UI components
- External integrations (auth + sync)
- Refactoring
- Performance optimization
- Data migrations

## System flow

```
Linear (work queue) -> Claude Code (execute) -> Linear (report)
```

## License

MIT
