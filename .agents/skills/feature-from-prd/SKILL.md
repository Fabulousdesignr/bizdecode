---
name: feature-from-prd
description: Use when a task names a Bizdecode feature ID (ON-, IN-, IP-, CU-, MK-, RK-, RM-, SH-, EX-, CP-, AC-, FB-, SP-, AD-). Keywords - feature ID, done when, acceptance test, edge case, analytics event. Covers tests/unit/<feature-id>.test.ts, tests/e2e/<feature-id>.spec.ts, and feature code outside the paths other skills own.
---

Load when: a task names a feature ID from PRD 3.2.
Skip when: no feature ID is named, or the task only changes prompts, AI calls, the database, or the AI test set (other skills own those).

# Feature from PRD

## Purpose
Turn 1 feature row into tested, working code. The "done when" text becomes the test list before any code is written, so "finished" means "every clause passes".

## Steps
1. Open `doc/Bizdecode-prd-v0.4.md` and find the feature ID in section 3.2. Read its row only.
2. Collect what else touches this ID:
   - Screens in PRD 3.4 whose Features column lists the ID.
   - Rows in PRD 5.3 whose Feature column lists the ID.
   - Pro marking: if the AC-07 row names this feature, it needs the Pro badge.
3. Split the "done when" into clauses. One clause = one thing a tester can see or measure.
   Write them as a numbered list in a comment at the top of the test file: `// DW-1 ... DW-n`.
4. Pick the test type for each clause:
   - Something a user sees, taps, or waits for: Playwright in `tests/e2e/<feature-id>.spec.ts`.
   - A rule, limit, or count: Vitest in `tests/unit/<feature-id>.test.ts`.
   - Each PRD 5.3 edge case for this ID gets its own test, named `EC: <scenario>`.
   - Add 3 "bad day" tests even if PRD 5.3 lists none, named `BAD: <what>`: the user taps the main button twice; the internet drops during the action; the server answers with an error. Each must end with the user's work saved and counted once.
5. Run the new tests and confirm they fail for the right reason (missing code, not a typo).
6. Build the least code that makes them pass. Hand off parts that belong to other skills:
   - A new or changed page: follow `build-screen`.
   - A prompt or report section: follow `report-prompts`.
   - A Gemini or Tavily call: follow `gemini-client`.
   - A new table or column: needs the manual skill `supabase-migration` (see AGENTS.md Skill triggers).
7. Add tracking events: open `doc/context/analytics-events.md` and add only the events listed for this ID.
   If the file does not exist, add no events; list the events you would add in your final message instead.
8. Run the checks named in AGENTS.md Layer 4 for this kind of change.
9. Write the final message using the template below.

## Final message template
```
Feature: <ID> <name>
| Clause | Test file and name | Result |
| DW-1 | ... | pass |
Edge cases covered: <count>   Bad-day tests: 3
Events added: <names or "none, file missing: proposed X, Y">
Hand-offs: <skills used or "none">
<pasted pass summaries>
```

## Done checklist
- [ ] Every "done when" clause has 1 test, and the comment block maps DW numbers to tests.
- [ ] Every PRD 5.3 edge case for this ID has a test, plus the 3 `BAD:` tests.
- [ ] Tests failed before the code and pass after it.
- [ ] Pro badge present if the AC-07 row names this feature.
- [ ] `git diff --stat` (or the changed file list) shows no file for another feature ID, or the final message names it.
- [ ] Final message follows the template.

## Example
Task: "Build IN-01."
- Clauses found: DW-1 problem/product switch sits inside the text box, 1 option on; DW-2 problem guidance text; DW-3 product guidance text; DW-4 switching swaps the guidance with no page load; DW-5 range and live count shown; DW-6 accepts 20 to 1,500 characters; DW-7 under 20 or over 1,500 shows an inline message; DW-8 Submit stays off for both.
- Tests: `tests/e2e/IN-01.spec.ts` with 8 tests, plus `EC: empty idea or a 1-word idea` from PRD 5.3, plus `BAD: double tap on Submit`, `BAD: offline while submitting`, `BAD: server error on submit`.
- Hand-off: none (no AI call in this feature).
