# Workspace test: questions and answers

Updated 5 December 2026 to match Bizdecode PRD v1.6 and AGENTS.md.

## Question 1: What is this project?

Bizdecode is a mobile-friendly web app that lets someone test a business idea before they spend money on it. A switch inside the text box lets the user choose to describe either a problem they have found or a product they have in mind. They describe it in 20 to 1,500 characters. The AI then gives back a structured validation report and a 90-day roadmap of tasks with dates that they can tick off.

Who it's for: working professionals aged 22 to 45 who earn a salary, and founders whose business is less than a year old. They start in Nigeria, then the rest of Africa. Side hustlers and small business owners adding a new product, service, or location are the secondary groups.

The problem it solves: founders put their savings into stock, equipment, or rent before checking whether anyone will buy. They often skip required registrations such as CAC or NAFDAC. The tools they use now don't fit them: global validators charge in US dollars, and ChatGPT gives general answers with no Nigerian context. Bizdecode bases each report on the user's location, using Naira prices, Nigerian regulators, and how local customers behave.

Main v1.0 (MVP) goals:

- A full report in under 60 seconds.
- An average AI cost of no more than US$0.05 per report, and no more than US$10 a month across all users during early access. When the US$10 runs out, new reports stop for everyone until the 1st of the next month.
- No payments in v1.0. Every user gets the Pro features free, each marked as Pro, and the app asks whether they would pay the planned ₦3,500 a month. The target is 100 users saying "yes" by day 90.

Tech stack: Next.js (App Router) with TypeScript, Tailwind and shadcn/ui, Supabase for the database and sign-in, and Google Gemini through @google/genai. Next.js and Supabase are final (owner decision, 4 December 2026). Web search comes from Tavily on its free plan. Resend (email), PostHog (analytics), Sentry (error tracking), and Vercel (hosting) are planned but not set up yet; the app runs without them.

Where it stands now: no code has been written yet. Local git is set up on the `feature/project-setup` branch, and the repo holds only planning material. The `src/` folder, `package.json`, and the context files listed in AGENTS.md don't exist yet. The next step is setting up the Next.js project skeleton.

## Question 2: Can you build this completely right now? If not, what is missing?

No. Much of it can be built now, but not all of it. Some pieces need things only the owner can provide, and some need the owner's approval under AGENTS.md.

### 1. Accounts and keys

- The owner will set up Supabase and Google AI Studio (with billing on, so Google does not use prompts for training) and type the keys into `.env.local`. Keys are never pasted in chat.
- Google sign-in has to be set up inside Supabase for ON-01.
- Tavily runs on the free plan: 1,000 searches a month, with up to 5 searches per report.
- GitHub, Vercel, Resend, PostHog, and Sentry are not used for now. Each one turns off cleanly when its key is missing.

Until the Supabase and Gemini keys are in place, AI reports, sign-in, and saving can't run for real.

### 2. Content files the PRD says to create (none exist yet)

- **Viability score rubric:** what each of the 5 bands means for each sub-score. Without it the score is a guess.
- **Blocked ideas list:** what the safety filter refuses.
- **Nigerian regulator links:** official pages for CAC, NAFDAC, SON, CBN, and state permit offices.
- **AI prompts and report templates,** plus 100 test ideas to check the AI's output.
- **Privacy Policy and Terms,** reviewed against Nigeria's Data Protection Act (NDPA).
- **Brand guidelines and Figma designs** for screens S01 to S23.
- **Analytics event plan,** and a pricing file listing which features carry the Pro badge.

Drafts of the rubric, the blocked ideas list, the regulator links, and the 100 test ideas come after the project skeleton is set up, for the owner to review.

### 3. Decisions still open in the PRD

14 open questions remain (PRD 5.4). These affect the build most:

- **Q5:** Who reviews NDPA compliance and the Privacy Policy?
- **Q6:** Which exact Gemini model versions are final, and at what price per request? The model IDs in AGENTS.md are all marked "(confirm)".
- **Q18:** Details of the problem or product switch: which option is selected first, whether typed text stays when the option changes, whether the example ideas change, and whether a saved draft keeps the choice.
- **Q19:** How a "Describe a problem" entry fits the AI steps, which expect an "offer" that a problem does not have yet.

Closed on 4 December 2026:

- **Q1:** there is no separate engineering lead; the owner builds with a coding agent.
- **Q3:** the share link (EX-02) ships as a Should have, with a limit of 5 active links per user.
- **Q4:** Next.js and Supabase are final.
- **Q16:** the AI budget is US$10 a month for all users together.

### 4. Machine setup

- Node 26 is the chosen version (owner decision, 4 December 2026). pnpm 10 is installed.
- Docker Desktop and the Supabase CLI are still needed for the local database. The owner will install them.
- Local git is set up. Work happens on `feature/` or `fix/` branches and is never pushed.

### 5. Things that need the owner's "yes" under AGENTS.md

Installing, removing, or upgrading any package, editing `.env.example`, changing model IDs or prompts, and deleting or renaming files all need approval first. Database changes need the owner to start `/supabase-migration`.

### 6. Size

Version 1.0 has 40 features (25 Must have, 12 Should have, 3 Later) across 23 screens. The PRD timeline gives the build about 5 weeks, from 4 January to 5 February 2027. That is realistic in stages, not in one session.

### What happens next

1. Set up the Next.js project skeleton with folders, scripts, and test tools (approved; waiting on the owner's yes to the package list).
2. Build the screens with placeholder styling and fake AI responses, so the flow can be clicked through end to end.
3. Draft the missing content files for the owner to review.

Once the keys are in place and the open decisions are made, the real AI, sign-in, and database get connected.
