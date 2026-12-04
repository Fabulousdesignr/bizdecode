---
name: supabase-migration
description: Use when the owner types /supabase-migration (manual skill, never automatic). Do not load for reading or writing data through existing tables, app code, or any task the owner did not start with /supabase-migration. Covers supabase/migrations, src/types/database.ts, tests/unit/rls.
---

Load when: the owner types `/supabase-migration` (manual only).
Skip when: the task only reads or writes data through existing tables, or another skill needs a table (stop and name this skill instead).

# Supabase migration (manual)

## Purpose
Change the database in small, reviewed steps that the owner approves, that every user's data stays private through, and that never touch production.

## Steps
1. Write a plain-English plan and show it to the owner before any file is created:
   - What changes (table, column, index, policy) and which feature ID needs it.
   - Which fields describe or identify a person. Each must appear in the PRD 4.1 "Data collected" row; a personal field not on that list is a blocker.
   - Which fields are records the system keeps (IDs, costs, counts, times, safety results, Pro intent answers). List them; they are allowed, and the final message names any not yet in the PRD.
   - Whether anything is dropped, renamed, or changed in type. Each of these needs its own separate "yes".
2. Wait for "yes". Then run `supabase migration new <short_snake_name>`.
3. Write the SQL in that 1 new file:
   - Every new table gets row level security (rules that limit each user to their own rows) turned on in the same file.
   - Read policy: a signed-in user reads only rows where `user_id = auth.uid()`.
   - Write policy: only if the feature needs the user to write (for example task ticks). Tables the server fills (spend, safety results, flags, counters) get no user write policy; the server writes them with the secret key.
   - Tables holding user data get `user_id references auth.users on delete cascade`, so account deletion (AC-04) removes them.
   - Add an index on every foreign key column.
   - Plan for doubles and races: add a "only once" rule (a unique key) wherever something must exist once, for example 1 section per report, 1 cost per request ID, 1 Pro answer per user. For any limit, add a database function that checks and adds in 1 step, so 2 requests at the same moment cannot both get through.
   - Never edit a migration file that already exists; write a new one.
4. Run `supabase start` if the local database is not running, then apply with `pnpm db:migrate`. If it fails, fix the new file and run again; never reset the local database without asking.
5. Regenerate types: `supabase gen types typescript --local > src/types/database.ts` (confirm).
6. Write `tests/unit/rls/<table>.test.ts` against the local database:
   - User A creates or is given a row; user B cannot read, change, or delete it.
   - For server-filled tables, user A cannot change their own row either.
   - A signed-out request reads 0 rows.
   - Deleting user A removes their rows.
   - Saving the same "only once" item twice leaves 1 row.
   - 2 calls at the same moment to a limit function with 1 place left: exactly 1 succeeds.
7. Run `pnpm typecheck` and `pnpm test`.
8. Stop. Applying to production (`supabase db push`) is the owner's job. Give them the file name and the command.

## Done checklist
- [ ] Owner approved the plan, plus a separate "yes" for any drop, rename, or type change.
- [ ] Exactly 1 new file in `supabase/migrations/`; no existing file edited.
- [ ] Row level security on for every new table; server-filled tables have no user write policy.
- [ ] User data cascades on account deletion.
- [ ] Every "only once" item has a unique key, every limit uses a 1-step function, and both have passing tests.
- [ ] Applied locally; types regenerated; RLS tests pass.
- [ ] Nothing pushed to production; final message gives the owner the push command and any system records not yet in the PRD.

## Example
Owner types `/supabase-migration` for AI spend tracking (needed by AD-02).
- Plan shown: new table `ai_usage` with `user_id`, `report_id`, `model`, `cost_usd`, `created_at`. No personal fields; all are system records. No drops.
- Owner says yes. File: `supabase/migrations/<timestamp>_add_ai_usage.sql`, with row level security on, an own-rows read policy, no user write policy, cascade on delete, and indexes on `user_id` and `report_id`.
- RLS test: user B sees 0 of user A's rows, and user A cannot lower their own `cost_usd`. Final message: "Ready for production: run `supabase db push` when you approve. Not yet in PRD 4.1 Data collected: AI usage records."
