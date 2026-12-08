# AGENTS.md: Bizdecode

## Layer 1: What this project is

### Project summary
Bizdecode helps a founder test a business idea before spending money: the AI reads the idea and returns a report plus a launch plan.
Users, scope, and features: see the PRD. Current release: v1.0 MVP.
The PRD at `doc/Bizdecode-prd-v0.4.md` is the only source of truth for what to build. Its title holds the current version; ignore the version in the file name.

### Context map
| File | What it is for | Read it when |
| --- | --- | --- |
| `doc/Bizdecode-prd-v0.4.md` | Scope, features, AI rules, quality targets | Before every task |
| `doc/context/viability-rubric.md` (not created) | Bands for each viability sub-score | Changing score logic |
| `doc/context/blocked-ideas.md` (not created) | Ideas the safety filter declines | Changing the safety filter |
| `doc/context/regulatory-sources.md` (not created) | Official regulator links | Changing the regulatory checklist |
| `doc/context/pricing-and-plans.md` (not created) | Early access limits, planned Pro price, Pro-marked features | Changing limits or Pro badges |
| `doc/context/analytics-events.md` (not created) | Event names and properties | Adding tracking |
| `src/ai/prompts/` (not created) | Prompt library and report templates | Changing any AI output |
| `tests/ai/` (not created) | AI test idea set | Running or extending AI tests |
| `doc/context/brand-guidelines.md` (not created) | Colors, type, voice and tone | Building any screen |
| `doc/context/privacy-and-terms.md` (not created) | Privacy Policy and Terms text | Building S03 or S23 |
| Figma file (link not provided) | Screens and design system | Building any screen |

PRD section to open for each task:
- Is it in scope? PRD 3.1. Which feature, and when is it done? PRD 3.2.
- AI output or prompts: PRD 3.3. Screens, routes, and flows: PRD 3.4.
- Speed, privacy, cost, accessibility, and reliability targets: PRD 4.1. Tools and providers: PRD 4.2. Edge cases: PRD 5.3.

## Layer 2: How the project is built

### Tech stack, versions and installation
| Tool | Version | Purpose |
| --- | --- | --- |
| Node.js | 26 (owner decision, 4 Dec 2026) | Runtime |
| pnpm | 10 | Package manager |
| Next.js | Latest stable at setup, App Router, exact version pinned in `package.json` | Framework |
| TypeScript | Strict mode on | Language |
| Tailwind CSS, shadcn/ui | Versions pinned in `package.json` | Styling and components |
| `@google/genai` | Latest stable at setup (confirm) | Gemini SDK |
| Supabase CLI and Docker Desktop | Latest stable (confirm) | Local database, sign-in, and storage |
| Prisma, `@prisma/client` | Latest stable at setup (confirm) | Database access and table changes (owner decision, 8 Dec 2026) |
| Vitest, Playwright | Latest stable at setup | Unit and end-to-end tests |
| Testing Library for React, jsdom | Latest stable at setup (confirm) | Component tests for loading and error states |
| zod | Latest stable at setup (confirm) | Checks Gemini replies against each output schema |
| Lighthouse | Latest stable, run with `pnpm dlx lighthouse` (confirm) | Mobile speed checks for S01 and S16 |
| ESLint (Next.js config), Prettier | Latest stable at setup | Lint and format |

| AI task | Gemini model ID |
| --- | --- |
| Full reports | `gemini-3.8-flash` (confirm) |
| Follow-up questions, idea summary, safety screen | `gemini-3.5-flash-lite` (confirm) |
| Backup when the main call fails twice | `gemini-3.6-flash` (confirm) |
- Keep every model ID in `src/ai/models.ts` only. Check: `grep -rn "gemini-" src --include=*.ts --include=*.tsx` matches only that file.

Install on a fresh machine, in order:
1. Install Node.js 26, pnpm 10, Docker Desktop, and the Supabase CLI.
2. Run `pnpm install`.
3. Copy `.env.example` to `.env.local` and ask the owner for the values.
4. Run `supabase start`, then `pnpm db:migrate`.
5. Run `pnpm dev` and open the local URL it prints.

### Commands
| Task | Command | Script runs (confirm) |
| --- | --- | --- |
| Install | `pnpm install` | |
| Dev server | `pnpm dev` | `next dev` |
| Build | `pnpm build` | `next build` |
| Lint and format check | `pnpm lint` | `eslint . && prettier --check .` |
| Type check | `pnpm typecheck` | `tsc --noEmit` |
| Unit tests | `pnpm test` | `vitest run` |
| End-to-end tests | `pnpm test:e2e` | `playwright test` |
| AI test idea set | `pnpm test:ai` | `vitest run tests/ai` |
| Apply local migrations | `pnpm db:migrate` | `prisma migrate dev` |
| Refresh the Prisma client | `pnpm db:generate` | `prisma generate` |
| Check the database connection | `pnpm db:check` | a script that runs 1 read-only query (confirm) |

### Folder structure (proposed; confirm against the existing project folder)
```
bizdecode/
├── AGENTS.md
├── doc/               PRD, context files, and audit/ (past reviews and decisions)
├── src/
│   ├── app/           Routes and pages (App Router), one route per PRD 3.4 screen
│   ├── components/    App components; components/ui holds shadcn/ui
│   ├── ai/            Model IDs (models.ts), prices (pricing.ts), prompts, report templates
│   ├── lib/           Clients for Prisma, Supabase (sign-in, storage), Gemini, Tavily, Resend, PostHog, Sentry
│   └── server/        Server-only actions and services
├── prisma/
│   ├── schema.prisma  Every database table, in 1 file
│   └── migrations/    Table changes (owner approval required)
├── supabase/          Local Supabase settings
├── tests/
│   ├── unit/          Vitest tests, including components/ and rls/
│   ├── e2e/           Playwright tests
│   └── ai/            AI test idea set, grader.ts, and reports/
└── public/            Static files
```

## Layer 3: How code is written

### Coding conventions (clean code)
- Call AI models only through `@google/genai`, the provider named in PRD 4.2. Check: `grep -rniE "anthropic|openai" src` returns 0 lines.
- Render every Pro badge through 1 shared component, `src/components/ProBadge.tsx`, so all Pro features look the same. Check: `grep -rln "free during early access" src` lists only that file.
- Name component files in PascalCase and every other file in kebab-case. Check: `ls src/components` shows no `.tsx` file starting lowercase outside `components/ui`.
- Keep files under 300 lines and functions under 50 lines. Check: ESLint `max-lines` and `max-lines-per-function` pass in `pnpm lint`.
- Use no `any` type. Check: `pnpm typecheck` passes and `grep -rn ": any" src` returns 0 lines.
- Use a shadcn/ui component before building a custom one. Check: every new file in `src/components` (outside `ui`) has a commit message naming the shadcn/ui component checked and why it did not fit.
- Use Server Components by default; add `"use client"` only for state, effects, or event handlers. Check: every `"use client"` file contains `useState`, `useEffect`, or an `on` event handler.
- Store every AI prompt in `src/ai/prompts/`, never inline in components or routes. Check: `grep -rn "generateContent" src/app src/components` returns 0 lines.
- Wrap every Gemini and Tavily call in a function that applies the PRD 4.1 retry and backup rule and returns a typed error. Check: each wrapper has unit tests for success, one retry, and final failure.
- Add a unit test for every new function in `src/lib`, `src/server`, and `src/ai`, and a Playwright test for every new screen. Check: `pnpm test` and `pnpm test:e2e` list a test file for each new file or screen.
- Scan every new screen with axe at 360 pixels wide inside Playwright, per the PRD 4.1 accessibility rows; adding `@axe-core/playwright` needs approval (confirm). Check: `pnpm test:e2e` reports 0 axe violations.

### Security and secrets
- Keep secret values only in `.env.local`. Check: `git ls-files | grep -i "\.env"` returns only `.env.example`.
- Commit `.env.example` with every variable name and empty values. Check: every `process.env.` name in `src` appears in `.env.example`.
Proposed variable names (confirm): `NEXT_PUBLIC_APP_URL`, `DATABASE_URL`, `DIRECT_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `GEMINI_API_KEY`, `TAVILY_API_KEY`, `RESEND_API_KEY`, `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_POSTHOG_HOST`, `NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_AUTH_TOKEN`.
- Read secret keys (any name without `NEXT_PUBLIC_`) only in files that import `server-only`. Check: `grep -rln "use client" src | xargs grep -n "process.env.[A-Z]" | grep -v NEXT_PUBLIC_` returns 0 lines.
- Send Gemini only the inputs PRD 3.3 rule 14 allows. Check: a unit test on each prompt builder fails if a name, email, or payment field is present.
- Log no names, emails, or idea text. Check: `grep -rn "console.log" src` returns 0 lines; logging goes through `src/lib/logger.ts`, whose unit test shows those fields removed.
- Guard every `/admin` route on the server for named owner accounts signed in with two-factor authentication. Check: a Playwright test shows a signed-in non-owner is sent away from `/admin`.
- Use Prisma only in server code, and filter every query by the signed-in user's ID taken from the Supabase session, never from the request. Check: `grep -rln "use client" src | xargs grep -ln "@prisma/client"` returns 0 lines, and the `tests/unit/rls` tests show user B gets 0 of user A's rows.
- Turn on row level security for every table, in the same migration that creates it, as a second lock. Check: every migration that creates a table also enables row level security on it.

## Layer 4: Boundaries
- Always run tests before saying "done": run `pnpm lint`, `pnpm typecheck`, and `pnpm test`; add `pnpm test:e2e` when a screen or flow changes and `pnpm test:ai` when `src/ai` changes. Check: the final message pastes the pass summary of each required command.
- Ask for permission first, then stop and wait for "yes" in chat before: deleting or renaming any file or folder; creating, editing, or running a migration; changing or deleting tables or data; adding, removing, or upgrading a dependency; editing `.env.example` or any environment variable; changing a model ID or a file in `src/ai/prompts/`. Check: the chat shows the request and the owner's "yes" before the change appears in `git diff`.
- Never push: commit only on `feature/short-name` or `fix/short-name` branches with Conventional Commits, and never run `git push` in any form. Check: `git branch --show-current` matches `^(feature|fix)/` and `git reflog` shows no push.
- Never push or commit secret keys: never stage `.env.local`, `.env`, or `*.pem`. Before every commit, run `git diff --cached --name-only` and `git diff --cached | grep -E "AIza|tvly-|re_[A-Za-z0-9]{8}"`. If anything matches, stop, unstage it, and tell the owner. Check: `.gitignore` lists `.env*.local` and both commands show no secret on each commit.
- Never build anything outside the PRD: name the PRD 3.2 feature ID before starting a task. If no ID fits, or the task is listed under PRD 3.1 out of scope, stop and ask. Add no extra pages, settings, or features, and no payment, checkout, subscription, or billing code (PRD 3.1 out of scope). Check: every commit message body has a line such as `Refs: IN-01`, and `grep -rniE "paystack|checkout|subscription" src` returns 0 lines.
- Search the existing project before creating a file, and never create a second PRD. Check: `git ls-files | grep -i prd` returns 1 file.

## Skill triggers
Skills live in `.agents/skills/<name>/SKILL.md`. Load the matching skill before starting; if 2 match, load both.
| Skill | Loads | Trigger |
| --- | --- | --- |
| `feature-from-prd` | Automatic | The task names a PRD 3.2 feature ID |
| `build-screen` | Automatic | A page, route, layout, or visible component in `src/app` or `src/components` changes |
| `report-prompts` | Automatic | A file in `src/ai/prompts/` or `src/ai/templates/` changes |
| `gemini-client` | Automatic | Code calls Gemini or Tavily, or touches AI spend, limits, retries, or partial reports |
| `ai-eval-gate` | Manual: `/ai-eval-gate` | Owner only, before releasing a prompt or model change |
| `db-migration` | Manual: `/db-migration` | Owner only, for any change to `prisma/schema.prisma` or `prisma/migrations/` |
- Never start a manual skill yourself; when one is needed, stop and name it. Check: the chat shows the owner typed the command before its files change.
