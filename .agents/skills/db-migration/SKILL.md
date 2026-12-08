---
name: db-migration
description: Use when the owner types /db-migration (manual skill, never automatic). Do not load for reading or writing data through existing tables, app code, or any task the owner did not start with /db-migration. Covers prisma/schema.prisma, prisma/migrations, tests/unit/rls.
---

Load when: the owner types `/db-migration` (manual only).
Skip when: the task only reads or writes data through existing tables, or another skill needs a table (stop and name this skill instead).

# Database migration with Prisma (manual)

## Purpose
Change the database tables in small steps that the owner approves first, that keep every user's data private, and that never touch the live database.

## Steps
1. Write a plain-English plan and show it to the owner before changing any file:
   - What changes (table, column, index, rule) and which PRD feature ID needs it.
   - Which fields describe or identify a person. Each must appear in the PRD 4.1 "Data collected" row; a personal field not on that list is a blocker.
   - Which fields are records the system keeps (IDs, costs, counts, times, safety results, Pro intent answers). List them; they are allowed.
   - Whether anything is dropped, renamed, or changed in type. Each needs its own separate "yes".
2. Wait for "yes". Then edit `prisma/schema.prisma` only for the planned change.
3. Create the migration file without running it: `pnpm prisma migrate dev --create-only --name <short_snake_name>`.
4. Add these by hand to the new SQL file in `prisma/migrations/`, because Prisma cannot write them itself:
   - A link from each user column to `auth.users` with `on delete cascade`, so deleting an account (AC-04) removes the user's rows.
   - Row level security turned on for every new table, with a read rule that lets a signed-in user see only rows where `user_id = auth.uid()`. This is a second lock; the first lock is the user ID filter in every Prisma query (AGENTS.md Layer 3).
   - No user write rule on tables the server fills (spend, safety results, flags, counters).
   - For any limit, a database function that checks and adds in 1 step, so 2 requests at the same moment cannot both get through.
5. In the schema, add an "only once" rule (`@@unique`) wherever something must exist once, for example 1 section per report, 1 cost per request ID, 1 Pro answer per user. Add `@@index` on every column that links to another table.
6. Never edit a migration file that already ran; write a new one.
7. Make sure the local database is running (`supabase start`), then apply with `pnpm db:migrate` and refresh the Prisma client with `pnpm db:generate`. If it fails, fix the new files and try again; never reset the local database without asking.
8. Write `tests/unit/rls/<table>.test.ts` against the local database:
   - Through the app's server code, user B gets 0 of user A's rows, and cannot change or delete them.
   - For server-filled tables, user A cannot change their own row either.
   - Saving the same "only once" item twice leaves 1 row.
   - 2 calls at the same moment to a limit function with 1 place left: exactly 1 succeeds.
   - Deleting user A removes their rows.
9. Run `pnpm typecheck` and `pnpm test`.
10. Stop. Applying to the live database (`pnpm prisma migrate deploy`) is the owner's job. Give them the migration name and the command.

## Done checklist
- [ ] Owner approved the plan, plus a separate "yes" for any drop, rename, or type change.
- [ ] Exactly 1 new folder in `prisma/migrations/`; no migration that already ran was edited.
- [ ] Every new table has row level security on, a read rule tied to `auth.uid()`, and no user write rule if the server fills it.
- [ ] User rows link to `auth.users` with `on delete cascade`.
- [ ] Every "only once" item has `@@unique`, every limit uses a 1-step function, and both have passing tests.
- [ ] Applied locally, Prisma client refreshed, RLS tests pass.
- [ ] Nothing applied to the live database; final message gives the owner the deploy command and any system records not yet in the PRD.

## Example
Owner types `/db-migration` for AI spend tracking (needed by AD-02).
- Plan shown: new model `AiUsage` with `userId`, `reportId`, `requestId`, `model`, `costUsd`, `createdAt`. No personal fields. No drops.
- Owner says yes. Schema gets `@@unique([requestId])` and `@@index([userId])`. The SQL file adds the `auth.users` link with cascade, row level security, an own-rows read rule, and no user write rule.
- RLS test: user B sees 0 of user A's rows, and user A cannot lower their own `costUsd`. Final message: "Ready for the live database: run `pnpm prisma migrate deploy` when you approve."
