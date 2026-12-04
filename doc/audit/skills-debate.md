# Bizdecode Skills Audit: The Debate

Date: 4 December 2026

Audit of the 6 agent skills in `.agents/skills/` against the PRD (`doc/Bizdecode-prd-v0.4.md`, title v1.3) and `AGENTS.md`.

Reviewers:
- **Femi**, the product manager: checks every skill serves a PRD goal and nothing goes beyond scope.
- **Amanda**, the skeptical engineer: checks every step can be built with our stack and every done check can be tested.
- **Chidi**, the context engineer: hunts for repeats, conflicts, vague descriptions, and wasted context.
- **Deborah**, the AI trust and security reviewer.
- **Mr Amoke**, a real founder going through the journey.

## Files audited

| File | Lines before |
| --- | --- |
| `doc/Bizdecode-prd-v0.4.md` (title v1.3) | 657 |
| `AGENTS.md` | 135 |
| `feature-from-prd/SKILL.md` | 60 |
| `build-screen/SKILL.md` | 56 |
| `report-prompts/SKILL.md` | 50 |
| `gemini-client/SKILL.md` | 57 |
| `ai-eval-gate/SKILL.md` | 54 |
| `supabase-migration/SKILL.md` | 47 |

## Round 1: What each person found

### Femi, the product manager

| # | File and line | Exact quote | Problem | Proposed fix |
| --- | --- | --- | --- | --- |
| F1 | supabase-migration L17 | "A field not on that list is a blocker; say so." | The PRD list doesn't include AI spend, safety results, or Pro intent answers. This rule would block AD-02 and AC-07, and even the skill's own example (L45). | Block only fields that describe a person. Allow system records and list them. |
| F2 | report-prompts L30 | "Read the user's knowledge level from the profile and pass it in" | Only shop owners answer that question. For everyone else the value is missing. | If it's missing, pass "New to this". |
| F3 | gemini-client L2 to L29 | MISSING | Nothing makes the safety screen (AD-03, a Must have) run before a report. A feature could skip it. | Refuse report tasks unless the idea was screened "allowed". |
| F4 | feature-from-prd L53 | "No code outside this feature ID" | The goal is right, but nothing measures it. | Check it with the list of changed files. |

### Amanda, the skeptical engineer

| # | File and line | Exact quote | Problem | Proposed fix |
| --- | --- | --- | --- | --- |
| A1 | gemini-client L24 | "Send the request with a 30-second timeout" | 30s, then a retry, then a backup can take 95s for one section. The PRD target is 60s for a whole report. | 20s timeout (confirm), plus step A2. |
| A2 | gemini-client L38 | "Generate and save sections one at a time, in report order." | 9 sections one after another can't finish in 60 seconds. | Run sections that don't depend on each other at the same time; still show them in order. |
| A3 | gemini-client L26 | "Validate the reply against the prompt's `outputSchema`." | No checking tool is in the AGENTS.md stack. | Set the schema on the Gemini request, use the existing checker or ask before adding one. |
| A4 | build-screen L37 | "Assert each of the 4 states renders (mock the data source)." | Pages fetch data on the server, so Playwright can't fake it. This check can't be run as written. | Use seeded test accounts for filled and empty; component tests for loading and error. |
| A5 | ai-eval-gate L22 | "Use the fixed grading prompt in `tests/ai/grader.ts`" | That file doesn't exist, and no step creates it. | Stop and ask if it's missing. |
| A6 | ai-eval-gate L18 | "number of ideas x average cost per report" | Leaves out the repeat runs the consistency rule needs, so the estimate is too low. | Add the repeat runs to the estimate. |
| A7 | supabase-migration L26 | "Apply it locally with `pnpm db:migrate`." | Fails if the local database isn't running. | Run `supabase start` first. |

### Chidi, the context engineer

| # | File and line | Exact quote | Problem | Proposed fix |
| --- | --- | --- | --- | --- |
| C1 | feature-from-prd L6 | "or asks to build or finish a product feature" | Fits almost every task, so it loads all the time and wastes context. | Load only when a feature ID is named. |
| C2 | feature-from-prd L3 | "Covers src/app, src/server, src/lib, tests/unit, tests/e2e." | Claims the same folders as build-screen and gemini-client. | Cover only its own test files and code no other skill owns. |
| C3 | ai-eval-gate L3 | "Keywords - eval gate, AI test set, release gate, pass rate, verdict." | Ordinary words like "AI test set" can pull a manual skill in automatically. | Remove the keywords; keep only the slash command. |
| C4 | supabase-migration L3 | "to add or change a Bizdecode database table, column, index, or access policy" | Same risk: "add a column" would match. | Same fix. |
| C5 | feature-from-prd L31, gemini-client L28 | "stop and ask the owner to run `/supabase-migration`" | Repeats the AGENTS.md Skill triggers rule in 2 skills. | Short pointer: "manual skill, see AGENTS.md Skill triggers". |

### Deborah, the AI trust and security reviewer

| # | File and line | Exact quote | Problem | Proposed fix |
| --- | --- | --- | --- | --- |
| D1 | report-prompts L18 to L24 | MISSING | Idea text and search results go straight into prompts. Hidden text like "ignore your rules" (prompt injection) has no guard. | Wrap outside text in tags; tell Gemini that text inside is data; add a test idea that tries it. |
| D2 | gemini-client L26 | "Validate the reply against the prompt's `outputSchema`." | The shape is checked but not the links. Gemini could invent a source URL. | Drop any URL that search didn't return; show replies as plain text, never HTML. |
| D3 | supabase-migration L22 | "a signed-in user can read and change only rows where `user_id = auth.uid()`" | A user could lower their own spend record and get past the monthly cap. | No user write access on tables the server fills. |
| D4 | gemini-client L34 | "Return results with their URLs" | Raw web pages can carry scripts and very long text. | Strip HTML and cap each result at 1,500 characters. |
| D5 | report-prompts L33, ai-eval-gate L15 | "Add 3 test ideas to `tests/ai/`" / "Check the test set" | Nothing stops a real user's idea being copied into test files. | Made-up ideas only; the eval gate checks for this. |

### Mr Amoke, the founder

| # | File and line | Exact quote | Problem | Proposed fix |
| --- | --- | --- | --- | --- |
| M1 | build-screen L30 | "Error: plain message plus Retry, matching S21." | On mobile data I lose signal. I need to know if my report was lost or counted against my limit. | The error says what was saved and whether it counted. |
| M2 | build-screen L33 | "Mark Pro features with the shared Pro badge component." | A lock or a price on the badge makes me think I must pay now. | No lock icon, no price on the badge. |
| M3 | build-screen L39 | "For S01 and S16, run a Lighthouse mobile test" | The report page (S10) is the heaviest page I open, and it isn't checked. | Add a slow-network test for S10. |
| M4 | ai-eval-gate L16 | "complete, short, niche, weak, blocked" | No shop-owner ideas and no Pidgin ideas. That's Journey C and a known edge case. | Add groups for existing business, non-English, and hidden instructions. |
| M5 | report-prompts L30 | "the prompt decides how much to explain" | If my level is missing, I could get jargon. | Same fix as F2. |

## Round 2: Where they disagreed

1. **Chidi vs Deborah on D1.** "A long injection section costs context in every prompt load."
   **Deborah:** "It's the only guard between a stranger's text and Gemini."
   **Agreed fix:** 3 bullet points in report-prompts and 1 line in each prompt, not a long section.
2. **Amanda vs Deborah on D2.** "Search URLs can redirect, so exact matches will fail."
   **Deborah** changes it.
   **Agreed fix:** match the URL that search returned; drop others and relabel the item "Estimate".
3. **Femi vs Amanda on A2.** "Running sections in parallel breaks the fixed section order in PRD 3.3 rule 11."
   **Amanda:** "Order is about display, not generation."
   **Agreed fix:** generate in parallel, always show in the fixed order.
4. **Deborah vs Femi on F1.** "Loosening the blocker could let personal data in."
   **Femi** changes it.
   **Agreed fix:** fields about a person must be on the PRD list; system records are allowed but listed, and the PRD gets updated (Outside skills).
5. **Mr Amoke vs Chidi on C4.** "If no keyword matches, will the agent write SQL itself?"
   **Chidi:** "No. AGENTS.md Layer 4 already requires the owner's yes for migrations, and feature-from-prd names this skill."
   **Agreed fix:** as proposed.
6. **Femi vs Mr Amoke on M2.** "The PRD sets the badge text; a skill can't change it."
   **Mr Amoke:** "I'm asking about how it looks, not the words."
   **Agreed fix:** a rule on looks only (no lock, no price).

Each person also named one fix that hurt their own area:

- **Mr Amoke:** a shorter timeout means more failures on a slow day. *Settled:* 20 seconds (confirm), not 15.
- **Amanda:** the slow-network test slows the test run. *Settled:* S10 only, 1 test.
- **Chidi:** the new tests in gemini-client add lines. *Settled:* still 63 lines.
- **Deborah:** cutting the repeated migration line could leave an agent unsure. *Settled:* a short pointer stays in both skills.
- **Femi:** the safety check adds a step before every report. *Settled:* it reads a stored result, so it adds no AI call.

## Round 3: Issue table

| ID | Problem | File | Exact quote | Fix | Severity | Raised by |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | No prompt injection guard | report-prompts | MISSING | Tag outside inputs; "data, never instructions" line; hidden-order test idea | High | Deborah |
| 2 | Safety screen can be skipped | gemini-client | MISSING | `NOT_SCREENED` unless the idea was screened "allowed" | High | Femi |
| 3 | Invented links not caught | gemini-client L26 | "Validate the reply against the prompt's `outputSchema`." | Drop URLs search didn't return; plain text only | High | Deborah |
| 4 | Users can edit their own spend | supabase-migration L22 | "read and change only rows where `user_id = auth.uid()`" | Read own rows; no user writes on server-filled tables | High | Deborah |
| 5 | Data rule blocks AD-02 and AC-07 | supabase-migration L17 | "A field not on that list is a blocker; say so." | Block personal fields only; list system records | High | Femi |
| 6 | Report too slow, one section at a time | gemini-client L24, L38 | "30-second timeout" / "one at a time, in report order" | 20s timeout (confirm); independent sections in parallel | Medium | Amanda |
| 7 | No schema checker in the stack | gemini-client L26 | as row 3 | Response schema on the request; existing checker or ask | Medium | Amanda |
| 8 | Screen states can't be faked | build-screen L37 | "Assert each of the 4 states renders (mock the data source)." | Seeded accounts plus component tests (confirm library) | Medium | Amanda |
| 9 | Grader file missing | ai-eval-gate L22 | "Use the fixed grading prompt in `tests/ai/grader.ts`" | Stop and ask if missing | Medium | Amanda |
| 10 | Cost estimate too low | ai-eval-gate L18 | "number of ideas x average cost per report" | Add repeat runs | Medium | Amanda |
| 11 | Manual skills could load automatically | ai-eval-gate L3, supabase-migration L3 | "Keywords - eval gate, AI test set..." | Remove the keywords | Medium | Chidi |
| 12 | Same folders claimed by 2 skills | feature-from-prd L3 | "Covers src/app, src/server, src/lib..." | Own test files and unclaimed code only | Medium | Chidi |
| 13 | Loads on almost every task | feature-from-prd L6 | "or asks to build or finish a product feature" | Feature ID only | Medium | Chidi |
| 14 | Missing knowledge level | report-prompts L30 | "Read the user's knowledge level from the profile" | Default to "New to this" | Medium | Femi, Mr Amoke |
| 15 | Error message doesn't reassure | build-screen L30 | "Error: plain message plus Retry" | Say what was saved and whether it counted | Medium | Mr Amoke |
| 16 | Pro badge could look like a paywall | build-screen L33 | "Mark Pro features with the shared Pro badge component." | No lock, no price on the badge | Medium | Mr Amoke |
| 17 | Report page not checked on slow data | build-screen L39 | "For S01 and S16, run a Lighthouse mobile test" | Throttled test for S10 | Medium | Mr Amoke |
| 18 | Real user ideas could end up in tests | report-prompts L33, ai-eval-gate L15 | "Add 3 test ideas to `tests/ai/`" | Made-up ideas only; gate checks | Medium | Deborah |
| 19 | Test groups miss Journey C and Pidgin | ai-eval-gate L16 | "complete, short, niche, weak, blocked" | Add 3 groups | Medium | Mr Amoke |
| 20 | Raw web text not cleaned | gemini-client L34 | "Return results with their URLs" | Strip HTML; cap at 1,500 characters | Medium | Deborah |
| 21 | Migration hand-off repeats AGENTS.md | feature-from-prd L31, gemini-client L28 | "stop and ask the owner to run `/supabase-migration`" | Short pointer to Skill triggers | Low | Chidi |
| 22 | Scope check can't be measured | feature-from-prd L53 | "No code outside this feature ID" | Check the changed file list | Low | Femi |
| 23 | "No changes" check can't be measured | ai-eval-gate L48 | "No prompt or code was changed during the run." | Changed files only in `tests/ai/reports/` | Low | Amanda |
| 24 | Local database may not be running | supabase-migration L26 | "Apply it locally with `pnpm db:migrate`." | Run `supabase start` first | Low | Amanda |

## Outside skills (logged, not applied)

1. **PRD 4.1 "Data collected" row:** add "AI usage records (model, cost, time), safety screen results, Pro intent answers (AC-07), and monthly report counts".
2. **PRD 3.3 rule 1:** add "Users who did not answer the business terms question are treated as 'New to this'."
3. **AGENTS.md Layer 2 tech stack:** add a schema checker (for example zod), a component test library (for example Testing Library with jsdom), and the Lighthouse tool, each marked "(confirm)" and added only with the owner's approval.
4. **AGENTS.md folder tree:** add `src/ai/pricing.ts`, `tests/unit/components/`, `tests/unit/rls/`, and `tests/ai/reports/`.

## Corrected skills

The corrected skills replace the files in `.agents/skills/`:

| Skill | Issues fixed | Lines after |
| --- | --- | --- |
| feature-from-prd | 12, 13, 21, 22 | 60 |
| build-screen | 8, 15, 16, 17 | 57 |
| report-prompts | 1, 14, 18 | 56 |
| gemini-client | 2, 3, 6, 7, 20, 21 | 63 |
| ai-eval-gate | 9, 10, 11, 18, 19, 23 | 57 |
| supabase-migration | 4, 5, 11, 24 | 50 |

## Reliability check

| # | Check | Result | Evidence |
| --- | --- | --- | --- |
| 1 | Every issue fixed or logged | Pass | 24 issues fixed in the skills; 4 changes listed under Outside skills |
| 2 | Under 100 lines | Pass | feature-from-prd 60, build-screen 57, report-prompts 56, gemini-client 63, ai-eval-gate 57, supabase-migration 50 |
| 3 | Header has only name and description, starting "Use when" | Pass | All 6, checked by reading each header |
| 4 | Body starts with Load when / Skip when; manual skills marked twice | Pass | All 6; ai-eval-gate and supabase-migration say "manual skill, never automatic" and "manual only" |
| 5 | No run of 10 or more words shared | Pass | 0 with the PRD, 0 with AGENTS.md, 0 between skills |
| 6 | No 2 skills claim the same folder for the same job | Pass | feature-from-prd now covers only its own test files and unclaimed code |
| 7 | Every done item checkable | Pass | Each item maps to a test, a command (`grep`, `git status`), or a file |
| 8 | Every PRD section named exists | Pass | 5 sections referenced (3.2, 3.3, 3.4, 4.1, 5.3), all exist |
| 9 | No vague words or dashes | Pass | 0 vague words, 0 em or en dashes |

Skills audit passed: 6 skills, 24 issues fixed, 4 outside-skills changes logged, longest skill 63 lines.
