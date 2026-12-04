

| \# | Configuration question | Decision | Reason |
| :---: | ----- | ----- | ----- |
| 1 | Where does the PRD live? | Existing Bizdecode project folder on my desktop, inside the documentation structure. | I already have an existing project folder and want the AI to locate and inspect the PRD rather than create duplicates. |
| 2 | Node.js version and package manager | Node.js 24 LTS with pnpm 10\. | I want to use a recent, supported Node.js version with pnpm as my package manager. |
| 3 | Next.js setup | Latest stable Next.js, App Router, TypeScript strict mode enabled. | I want the AI to recommend the best setup for the project. |
| 4 | Unit and end-to-end testing tools | Vitest for unit tests and Playwright for end-to-end tests. | I believe this is a good combination for testing individual functions and complete user journeys. |
| 5 | Linting and formatting | ESLint with Next.js configuration and Prettier. | ESLint helps maintain code quality, while Prettier keeps formatting consistent. |
| 6 | Project commands | Standard pnpm scripts: `dev`, `build`, `lint`, `typecheck`, `test`, `test:e2e`, `test:ai`, `db:migrate`. | I want consistent commands for development, testing and database tasks. |
| 7 | Supabase and database migrations | AI to recommend the best development and migration workflow, subject to my approval. | I want a workflow that suits my development environment and keeps database changes controlled. |
| 8 | AI SDK and model IDs | Gemini API only. AI to recommend the most suitable Gemini SDK and model. | Gemini is my preferred AI provider for Bizdecode. |
| 9 | Environment variables | `.env.local` for local secrets, never committed. `.env.example` committed with empty values. AI proposes variable names for approval. | I want to protect sensitive credentials while documenting the required environment variables. |
| 10 | Git workflow | `feature/short-name` and `fix/short-name` branches, Conventional Commits. Agent may commit but must never push. | I want organised changes while retaining control over pushing to GitHub. |
| 11 | Project folder structure | AI to inspect my existing desktop folder and recommend a suitable Next.js App Router and Supabase structure. | I want to build on my existing project structure rather than create an unrelated one. |
| 12 | Additional development rules | Use shadcn/ui components before creating custom components where suitable. | I want to reuse established components instead of unnecessarily building everything from scratch. |

