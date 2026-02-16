---
name: linear-agentic-issues
description: Create self-contained Linear issues with complete agentic coding prompts. Use when creating development issues, tickets, or tasks that will be executed by AI coding agents. Provides two patterns - Ralph Wiggum loops for mechanical tasks and Opus-plans-Haiku-executes for architectural decisions.
---

# Linear Claude Code Issue Methodology

Create Linear issues that are complete, self-contained prompts for Claude Code execution.

## Two Execution Patterns

### Pattern A: Ralph Wiggum Loop
For mechanical tasks with verifiable completion. Named after Geoffrey Huntley's methodology.

**Philosophy:** "Deterministically bad in an undeterministic world" - failures are predictable and informative. Define the end state, let the agent iterate until done.

**Best for:**
- Database migrations and schema changes
- Test coverage expansion
- CRUD implementations
- Refactors with clear before/after
- Documentation generation
- Lint/format fixes
- UI component implementation

**Structure:**
```bash
/ralph-loop "
TASK: [One sentence description]

REQUIREMENTS:
1. [Specific requirement with file path]
2. [Specific requirement]
3. [Specific requirement]

VERIFICATION:
[Commands to run after each iteration]
bun run typecheck
bun test
bun run lint

GUARDRAILS:
- [What NOT to do]
- [Scope limits]
- [Architecture constraints]

SUCCESS STATE:
- [ ] [Binary criterion 1]
- [ ] [Binary criterion 2]
- [ ] [Binary criterion 3]

Output <promise>COMPLETE</promise> when done.
" --max-iterations [15-50] --completion-promise "COMPLETE"
```

**Iteration Limits by Task Type:**
| Task | Max Iterations |
|------|---------------|
| Simple migrations | 15-20 |
| Test coverage | 25-30 |
| Full features | 40-50 |
| Complex refactors | 50-75 |

### Pattern B: Opus-Plans-Haiku-Executes
For architectural decisions requiring judgment and high-context planning.

**Best for:**
- System design and architecture
- Complex debugging with unknown causes
- Performance optimization
- Security architecture
- API design decisions
- Integration planning

**Structure:**
```
STEP 1: PLANNING (spawn Opus subagent)
claude --model opus "You are planning [TASK] for [PROJECT].

CONTEXT:
- [File locations]
- [Previous results]
- [Key constraints]

TASKS:
1. Review existing code/state
2. Plan implementation approach
3. Plan validation strategy

Return a concrete execution plan with specific commands to run."

STEP 2: EXECUTION (spawn Haiku subagents)

SUBAGENT 1 - [Task name]:
claude --model haiku "[Specific instructions]
- [Concrete step]
- [Concrete step]
- Report: [deliverable]"

SUBAGENT 2 - [Task name]:
claude --model haiku "[Specific instructions]..."
```

## Pattern Selection Matrix

| Situation | Pattern | Why |
|-----------|---------|-----|
| "Add RLS policies to 5 tables" | Ralph | Mechanical, verifiable |
| "Design authentication flow" | Opus→Haiku | Needs architectural judgment |
| "Write tests for UserService" | Ralph | Mechanical, verifiable |
| "Debug intermittent failure" | Opus→Haiku | Unknown cause, needs investigation |
| "Migrate from REST to GraphQL" | Hybrid | Opus plans, Ralph executes phases |
| "Add CRUD for new entity" | Ralph | Mechanical, known pattern |
| "Optimize slow queries" | Opus→Haiku | Needs analysis and judgment |

## System Flow

```
Linear (work queue) → Claude Code (execute) → Linear (report)
```

## Issue Structure

Every issue needs these sections:

### 1. Objective
One sentence. What we're building.

### 2. Context
- File paths, previous results, checkpoints
- Key constraints and targets
- Dependencies on other issues

### 3. Claude Code Instructions

Choose pattern based on task type. Can be hybrid (multiple phases mixing patterns).

**Ralph Loop Example:**
```bash
/ralph-loop "
TASK: Create inbox_items table with RLS

REQUIREMENTS:
1. Create migration: supabase/migrations/[timestamp]_create_inbox_items.sql
2. Table: inbox_items with columns: id, user_id, type, raw_content, parsed_content, etc.
3. RLS policies: SELECT, INSERT, UPDATE, DELETE all checking auth.uid() = user_id
4. Generate types: bun run db:types

VERIFICATION:
supabase db reset --local
bun run db:types
bun run typecheck

GUARDRAILS:
- Don't modify existing tables
- Use existing Supabase client pattern
- RLS must use auth.uid() pattern

SUCCESS STATE:
- [ ] Table created
- [ ] All 4 RLS policies active
- [ ] Types generated
- [ ] No TypeScript errors

Output <promise>COMPLETE</promise> when done.
" --max-iterations 20 --completion-promise "COMPLETE"
```

**Opus→Haiku Example:**
```
STEP 1: PLANNING
claude --model opus "Design AI triage system for inbox items.

CONTEXT:
- inbox_items table exists with raw_content
- Need to analyze and suggest: convert to task, file to project, or archive
- Use Claude API for analysis

TASKS:
1. Design prompt template for triage analysis
2. Define confidence scoring (high/medium/low)
3. Plan learning feedback loop

Return: prompt template, JSON schema for suggestions, service architecture"

STEP 2: EXECUTION

SUBAGENT 1 - Triage Service:
claude --model haiku "Create src/services/diane/triageService.ts
- analyzeInboxItem(item) → TriageSuggestion
- Use Claude API with designed prompt
- Return: action, confidence, reasoning"

SUBAGENT 2 - Triage UI:
claude --model haiku "Create src/components/inbox/TriageSuggestion.tsx
- Show suggestion with accept/modify/dismiss
- Confidence indicator
- Learning feedback on user choice"
```

### 4. Success Criteria
Binary checkboxes. Pass/fail conditions.

### 5. When Done
What to report in Linear comments:
- Key metrics
- Artifacts (screenshots, files)
- Iterations taken (for Ralph loops)
- Guardrails added during execution
- Recommendation for next step

### 6. Git Integration

```
GIT WORKFLOW:
1. Create branch: git checkout -b feat/[ISSUE-ID]-short-description
2. Commit with issue ID: git commit -m "feat: description [ISSUE-ID]"
3. Push and create PR with issue ID in title

Example for issue ENG-202:
- Branch: feat/ENG-202-inbox-data-model
- Commit: "feat: add inbox_items table ENG-202"
- PR title: "feat: Inbox data model ENG-202"
```

## Ralph Loop Details

### Completion Promises
Signal when work is done:
- `<promise>COMPLETE</promise>` - Task finished successfully
- `<promise>BLOCKED: reason</promise>` - Cannot proceed, needs help
- `<promise>PHASE1_DONE</promise>` - Multi-phase tasks

### Verification Commands
Run after EVERY iteration:
```bash
# TypeScript/Node
bun run typecheck && bun run lint && bun test

# Python
pytest && mypy . && ruff check .

# Rust
cargo test && cargo clippy
```

### Guardrails Pattern
Start without guardrails. Add them as Ralph fails in specific ways:
```
GUARDRAILS:
- Don't modify existing tables (added after migration broke users table)
- Max 3 retries on API calls (added after infinite retry loop)
- Use existing auth pattern (added after creating duplicate auth)
```

### Execution Modes
- **HITL (Human-in-the-loop):** Watch and steer, learn the task
- **AFK (Away-from-keyboard):** Set running, come back to working code

## Prompt Roles

**Opus subagent:**
- High-level planning and architecture
- Review existing code before planning
- Make judgment calls on approach
- Return concrete execution plan

**Haiku subagent:**
- Single focused task
- Concrete, specific instructions
- Clear deliverable
- Report format specified

**Ralph loop:**
- Self-contained iteration
- Machine-verifiable completion
- Accumulating guardrails
- Progress persists in files/git

## Quality Checklist

Before finalizing:
- [ ] Objective is one sentence
- [ ] Context includes file paths
- [ ] Pattern selected appropriately (Ralph vs Opus→Haiku)
- [ ] Claude Code block is copy-paste ready
- [ ] For Ralph: verification commands included
- [ ] For Ralph: max iterations set appropriately
- [ ] For Ralph: completion promise specified
- [ ] For Opus→Haiku: CONTEXT and TASKS in Opus prompt
- [ ] Guardrails/constraints specified
- [ ] Success criteria are binary checkboxes
- [ ] "When Done" specifies reporting format
- [ ] Git workflow includes issue ID in branch/commits

## Common Patterns

See `references/patterns.md` for task-specific examples:
- Database/Schema Changes (Ralph)
- Feature Implementation (Hybrid)
- AI/ML Features (Opus→Haiku)
- Testing (Ralph)
- UI Components (Ralph)
- Integrations (Hybrid)
