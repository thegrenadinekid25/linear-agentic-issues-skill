# Task-Specific Patterns

## Database/Schema Changes (Ralph Loop)

```bash
/ralph-loop "
TASK: Add [table_name] table with RLS

REQUIREMENTS:
1. Create migration: supabase/migrations/[timestamp]_create_[table].sql
2. Table schema:
   - id uuid primary key default gen_random_uuid()
   - user_id uuid not null references profiles(id) on delete cascade
   - [columns...]
   - created_at timestamptz default now()
   - updated_at timestamptz default now()

3. RLS policies (all 4 required):
   - [table]_select: SELECT using (auth.uid() = user_id)
   - [table]_insert: INSERT with check (auth.uid() = user_id)
   - [table]_update: UPDATE using (auth.uid() = user_id)
   - [table]_delete: DELETE using (auth.uid() = user_id)

4. Indexes for common queries
5. Generate types: bun run db:types

VERIFICATION:
supabase db reset --local
bun run db:types
bun run typecheck

GUARDRAILS:
- Don't modify existing tables
- Use existing naming conventions
- RLS must check auth.uid() = user_id

SUCCESS STATE:
- [ ] Migration runs without errors
- [ ] All 4 RLS policies created
- [ ] Types generated and exported
- [ ] No TypeScript errors

Output <promise>COMPLETE</promise> when done.
" --max-iterations 15 --completion-promise "COMPLETE"
```

## Feature Implementation (Hybrid)

### Phase 1: Design (Opus)
```
STEP 1: PLANNING
claude --model opus "Design [feature] implementation.

CONTEXT:
- Existing files: [paths]
- Database schema: [tables]
- UI patterns: [component library]

TASKS:
1. Review existing patterns in codebase
2. Design data flow (DB → hooks → components)
3. Plan component hierarchy
4. Identify reusable pieces

Return:
- File structure with purposes
- Data flow diagram
- Component props interfaces"
```

### Phase 2: Implementation (Ralph)
```bash
/ralph-loop "
TASK: Implement [feature] data layer

REQUIREMENTS:
1. Create src/hooks/use[Feature].ts:
   - use[Feature]() → { data, loading, error, mutations }
   - Real-time subscriptions
   - Optimistic updates

2. Create src/types/[feature].ts:
   - Type definitions from schema
   - Zod validation schemas

3. Export from src/hooks/index.ts

VERIFICATION:
bun run typecheck
bun test src/hooks/use[Feature].test.ts

SUCCESS STATE:
- [ ] Hook returns typed data
- [ ] Real-time updates work
- [ ] Optimistic mutations work
- [ ] Tests pass

Output <promise>COMPLETE</promise> when done.
" --max-iterations 25 --completion-promise "COMPLETE"
```

### Phase 3: UI (Ralph)
```bash
/ralph-loop "
TASK: Build [Feature] UI components

REQUIREMENTS:
1. Create src/components/[feature]/[Feature]List.tsx
2. Create src/components/[feature]/[Feature]Card.tsx
3. Create src/components/[feature]/[Feature]Form.tsx
4. Use existing design system components
5. Follow project design system (colors, shadows, typography)

VERIFICATION:
bun run typecheck
bun run lint
Visual inspection in Storybook or app

GUARDRAILS:
- Use Tailwind, no inline styles
- Memoize expensive renders
- Handle loading/error/empty states

SUCCESS STATE:
- [ ] List renders items
- [ ] Card shows details
- [ ] Form creates/edits
- [ ] Responsive design
- [ ] Accessibility basics

Output <promise>COMPLETE</promise> when done.
" --max-iterations 30 --completion-promise "COMPLETE"
```

## AI/ML Features (Opus→Haiku)

```
STEP 1: PLANNING
claude --model opus "Design AI [feature] for [product].

CONTEXT:
- User data available: [tables/fields]
- AI service: Claude API
- Response requirements: [latency, format]

TASKS:
1. Design prompt template with examples
2. Define input/output JSON schemas
3. Plan error handling and fallbacks
4. Design caching/rate limiting strategy
5. Plan learning/feedback loop

Return:
- Prompt template with few-shot examples
- JSON schemas for request/response
- Service architecture diagram
- Caching strategy"

STEP 2: EXECUTION

SUBAGENT 1 - AI Service:
claude --model haiku "Create src/services/ai/[feature]Service.ts:
- analyze[Feature](input) → Analysis
- Use Claude API with designed prompt
- Handle rate limiting with exponential backoff
- Cache responses by content hash
- Log for learning loop"

SUBAGENT 2 - Integration:
claude --model haiku "Create src/hooks/use[Feature]Analysis.ts:
- use[Feature]Analysis(item) → { analysis, loading, error, refresh }
- Trigger analysis on demand
- Cache in React Query
- Handle stale data"

SUBAGENT 3 - UI:
claude --model haiku "Create src/components/ai/[Feature]Suggestion.tsx:
- Display analysis results
- Accept/modify/dismiss actions
- Confidence indicator
- Loading skeleton"
```

## Testing (Ralph Loop)

```bash
/ralph-loop "
TASK: Add test coverage for [module]

REQUIREMENTS:
1. Create src/[module]/__tests__/[file].test.ts
2. Test cases:
   - Happy path for each function
   - Edge cases (empty, null, large inputs)
   - Error conditions
   - Async behavior

3. Mock external dependencies:
   - Supabase client
   - Claude API
   - Date/time

4. Target: >80% coverage for [module]

VERIFICATION:
bun test src/[module] --coverage
Coverage report shows >80%

GUARDRAILS:
- Don't test implementation details
- Mock at boundaries only
- Use realistic test data

SUCCESS STATE:
- [ ] All functions have tests
- [ ] Edge cases covered
- [ ] Mocks work correctly
- [ ] Coverage >80%

Output <promise>COMPLETE</promise> when done.
" --max-iterations 25 --completion-promise "COMPLETE"
```

## UI Components (Ralph Loop)

```bash
/ralph-loop "
TASK: Build [Component] with project design system

REQUIREMENTS:
1. Create src/components/[path]/[Component].tsx:
   - Props interface with defaults
   - Variants: [primary, secondary, etc.]
   - States: default, hover, active, disabled
   - Responsive behavior

2. Styling:
   - Use project design tokens/theme variables
   - Semantic color names (primary, secondary, accent, text)
   - Consistent spacing and shadow system

3. Accessibility:
   - Proper ARIA attributes
   - Keyboard navigation
   - Focus indicators

4. Export from src/components/index.ts

VERIFICATION:
bun run typecheck
Visual inspection of all variants
Keyboard navigation test

GUARDRAILS:
- Use Tailwind only
- No hardcoded colors (use design tokens)
- Memoize if has children

SUCCESS STATE:
- [ ] All variants render correctly
- [ ] Hover/active states work
- [ ] Keyboard accessible
- [ ] Responsive on mobile
- [ ] Exported from index

Output <promise>COMPLETE</promise> when done.
" --max-iterations 20 --completion-promise "COMPLETE"
```

## External Integrations (Hybrid)

### Phase 1: Architecture (Opus)
```
STEP 1: PLANNING
claude --model opus "Design [Service] integration.

CONTEXT:
- API docs: [URL or summary]
- Auth method: [OAuth, API key, etc.]
- Data to sync: [what and how often]
- Existing patterns: src/services/integrations/

TASKS:
1. Review API capabilities and limits
2. Design OAuth flow (if applicable)
3. Plan data sync strategy (full vs incremental)
4. Design error handling and retry logic
5. Plan webhook handling (if applicable)

Return:
- Auth flow diagram
- Sync architecture
- Error handling strategy
- API rate limit handling"
```

### Phase 2: Auth (Ralph)
```bash
/ralph-loop "
TASK: Implement [Service] OAuth

REQUIREMENTS:
1. Add OAuth config to Supabase Auth
2. Create src/services/integrations/[service]/auth.ts:
   - initiateOAuth() → redirect URL
   - handleCallback(code) → tokens
   - refreshToken(refresh_token) → tokens
   - revokeAccess() → void

3. Store tokens securely in profiles table
4. Handle token refresh automatically

VERIFICATION:
bun run typecheck
Manual test: complete OAuth flow

GUARDRAILS:
- Never log tokens
- Use secure token storage
- Handle all OAuth error states

SUCCESS STATE:
- [ ] OAuth flow completes
- [ ] Tokens stored securely
- [ ] Refresh works
- [ ] Revoke clears tokens

Output <promise>COMPLETE</promise> when done.
" --max-iterations 25 --completion-promise "COMPLETE"
```

### Phase 3: Sync (Ralph)
```bash
/ralph-loop "
TASK: Implement [Service] data sync

REQUIREMENTS:
1. Create src/services/integrations/[service]/sync.ts:
   - fullSync(userId) → SyncResult
   - incrementalSync(userId, since) → SyncResult
   - Use syncToken/etag for efficiency

2. Create Supabase Edge Function:
   - supabase/functions/sync-[service]/index.ts
   - Triggered by cron or webhook
   - Handle rate limits with backoff

3. Map external data to local schema
4. Handle conflicts (last-write-wins or merge)

VERIFICATION:
bun run typecheck
supabase functions serve
Test: trigger sync, verify data

GUARDRAILS:
- Respect API rate limits
- Don't duplicate data
- Log sync stats

SUCCESS STATE:
- [ ] Full sync works
- [ ] Incremental sync works
- [ ] Rate limits respected
- [ ] Data maps correctly

Output <promise>COMPLETE</promise> when done.
" --max-iterations 35 --completion-promise "COMPLETE"
```

## Refactoring (Ralph Loop)

```bash
/ralph-loop "
TASK: Refactor [module] from [old pattern] to [new pattern]

REQUIREMENTS:
1. Identify all usages of [old pattern]:
   - grep -r '[pattern]' src/
   - List files to modify

2. For each file:
   - Update imports
   - Replace [old] with [new]
   - Maintain existing behavior

3. Update tests to use new pattern
4. Remove deprecated code

VERIFICATION:
bun run typecheck
bun test
git diff --stat (review changes)

GUARDRAILS:
- Don't change behavior, only structure
- Keep backwards compatibility if public API
- One file at a time, commit frequently

SUCCESS STATE:
- [ ] No usages of old pattern
- [ ] All tests pass
- [ ] No TypeScript errors
- [ ] Behavior unchanged

Output <promise>COMPLETE</promise> when done.
" --max-iterations 40 --completion-promise "COMPLETE"
```

## Performance Optimization (Opus→Haiku)

```
STEP 1: ANALYSIS
claude --model opus "Analyze performance of [feature/page].

CONTEXT:
- Current metrics: [load time, FPS, bundle size]
- Target metrics: [goals]
- Profiling data: [if available]

TASKS:
1. Identify bottlenecks from profiling
2. Analyze bundle size contributors
3. Check for unnecessary re-renders
4. Review database query efficiency
5. Prioritize optimizations by impact

Return:
- Ranked list of optimizations
- Expected impact of each
- Implementation approach for top 3"

STEP 2: EXECUTION

SUBAGENT 1 - Quick Wins:
claude --model haiku "Implement low-effort optimizations:
- Add React.memo to [components]
- Lazy load [routes/components]
- Optimize images [specific files]
Report: before/after metrics"

SUBAGENT 2 - Database:
claude --model haiku "Optimize database queries:
- Add indexes for [queries]
- Rewrite N+1 queries
- Add query result caching
Report: query times before/after"

SUBAGENT 3 - Bundle:
claude --model haiku "Reduce bundle size:
- Code split [modules]
- Replace heavy dependencies
- Tree shake unused exports
Report: bundle size before/after"
```

## Migration (Ralph Loop)

```bash
/ralph-loop "
TASK: Migrate [X] from [old] to [new]

REQUIREMENTS:
1. Create migration script: scripts/migrate-[x].ts
2. Migration steps:
   - Read all [old] data
   - Transform to [new] format
   - Write to [new] location
   - Verify count matches

3. Rollback script: scripts/rollback-[x].ts
4. Run on staging first

VERIFICATION:
bun run scripts/migrate-[x].ts --dry-run
Verify counts match
Check data integrity

GUARDRAILS:
- Always dry-run first
- Keep old data until verified
- Log every transformation
- Stop on first error

SUCCESS STATE:
- [ ] Dry run succeeds
- [ ] Counts match
- [ ] Data integrity verified
- [ ] Rollback tested

Output <promise>COMPLETE</promise> when done.
" --max-iterations 20 --completion-promise "COMPLETE"
```
