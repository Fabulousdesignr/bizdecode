---
name: gemini-client
description: Use when writing or changing code that calls Gemini or Tavily for Bizdecode, or that tracks AI spend, limits, retries, backup models, safety screen order, or partial reports, including double taps, races between requests, lost connections, and duplicate replies. Keywords - Gemini, @google/genai, Tavily, search, retry, backup model, timeout, cost, usage, cap, monthly limit, streaming, resume. Covers src/lib/ai-client.ts, src/lib/search-client.ts, src/ai/models.ts, src/ai/pricing.ts, src/server/reports.
---

Load when: a task adds, changes, or debugs a Gemini or Tavily call, or touches spend tracking and limits.
Skip when: only the wording or schema of a prompt changes (use `report-prompts`).

# Gemini client

## Purpose
Every AI and search call in Bizdecode goes through 2 small modules. Retries, the backup model, spend limits, safety order, and partial saves then live in one place instead of in every feature.

## The 2 modules
- `src/lib/ai-client.ts` exports `generate({ task, userId, reportId, prompt, input })`.
- `src/lib/search-client.ts` exports `search({ reportId, query, purpose })`.
No other file imports `@google/genai` or calls Tavily.

## Steps for `generate`
1. Look up the model for `task` in `src/ai/models.ts`.
2. Safety first: for any report or Compare task, refuse with `{ error: "NOT_SCREENED" }` unless the current version of the idea has a stored safety result of `allowed`.
3. Check limits before calling:
   - User's monthly spend against the cap in PRD 4.1. At the cap, return `{ error: "MONTHLY_LIMIT" }` and send nothing.
   - This report's running spend against the per-report hard stop in PRD 4.1.
4. Send the request with the prompt's `outputSchema` set as the response schema, and a 20-second timeout (confirm against the PRD 4.1 speed rows).
5. On failure, apply the PRD 4.1 retry and backup rule. Record which model answered.
6. Check the reply before anyone sees it:
   - It must parse and match `outputSchema`, using the validator in `package.json` (ask before adding one).
   - Every `sourceUrl` must match a URL that `search` returned for this report. Drop any that do not, and set that item's label to "Estimate".
   - Treat every text field as plain text when shown; never render it as HTML.
   A reply that fails the schema counts as a failure for step 5.
7. Read token counts from the response's usage data. Compute cost with the per-token prices in `src/ai/pricing.ts` (prices marked "(confirm)" until PRD Open question 6 is closed).
8. Save the cost against `userId` and `reportId` before returning. If no usage table exists, the manual skill `supabase-migration` is needed (see AGENTS.md Skill triggers).
9. If both models fail, return `{ error: "AI_UNAVAILABLE" }` and give back the report count in the same server action.

## Steps for `search`
1. Count searches already made for `reportId`. If the count has reached the cap in PRD 4.1, return `{ error: "SEARCH_LIMIT" }`.
2. Accept only the `purpose` values PRD 3.3 rule 7 allows; anything else throws.
3. Strip HTML and scripts from each result, cut each to 1,500 characters, and keep its URL.
4. On a Tavily error or 0 results, return an empty list. The report goes on, as PRD 5.3 describes.

## Partial reports
- After the summary, start sections that do not depend on each other at the same time; save each one as it finishes.
- Show sections in the fixed report order; a section still running shows its loading state.
- On restart, read which sections are saved and run only the missing ones.

## When things go wrong
Real users have bad networks and tap buttons twice. Plan for these 3 problems in every change.
If the database is missing what a fix needs, ask the owner to run the manual skill `supabase-migration`.

1. Two requests at the same time
   Example: a user has 1 report left and taps "Generate" twice, or uses 2 tabs. Both see "1 left".
   - Do not check the count and then save it in a second step. Do both in 1 database step that only works if there is still room.
   - Before each Gemini call, hold back the expected cost. After the reply, swap it for the real cost. If the call fails, give it back.
   - If there is no room, return `MONTHLY_LIMIT` and do not call Gemini.
2. The user loses their connection
   Example: mobile data drops halfway through a report.
   - Save a report record first. Then do the work on the server, so it keeps going without the browser (for example Next.js `after()`; confirm how long the host lets it run).
   - The screen shows progress from that record. A reload, or another phone, shows the same report.
   - Each tap on "Generate" sends its own ID. If the same ID comes in twice, return the report already made and count it once.
3. The same answer arrives twice
   Example: a Gemini call is slow, we try again, and then both calls finish.
   - Save each section only once per report. Ignore a second save of the same section.
   - Record each cost only once per request ID.
   - v1.0 has no payment messages from Paystack. When payments come, use the same rule: keep each message ID once and ignore repeats.

## Tests (Vitest, SDK and Tavily mocked)
`tests/unit/ai-client.test.ts` and `tests/unit/search-client.test.ts` must cover: success; 1 retry then success; backup model answers; both fail with the report count given back; monthly limit blocks the call; per-report stop blocks the call; unscreened idea blocked; schema failure triggers retry; unknown `sourceUrl` dropped; search limit; disallowed purpose; Tavily error returns an empty list; resume runs only missing sections; 2 taps on the last free report make only 1 report; the same request ID counts once; a second save of a section is ignored; a lost connection still ends with a saved report.

## Done checklist
- [ ] `grep -rln "@google/genai" src` lists only `src/lib/ai-client.ts`.
- [ ] Safety result and limits are checked before any network call.
- [ ] Cost is saved for every successful call, with the model that answered.
- [ ] All 17 test cases above pass.
- [ ] Every path that starts a report uses the 1-step count update; none checks the count and saves it separately.
- [ ] No name, email, or payment field reaches `generate` (prompt builder test passes).

## Example
A full report for 1 idea:
- The safety screen returned `allowed`, so report sections may run.
- Customers, market, competitors, costs, and risks start together after the summary; spend is checked before each call.
- `search` runs 4 times (competitors 2, market 1, largest cost line 1); a 6th call would be refused.
- The competitors reply cites a URL search never returned; it is dropped and that item is labeled "Estimate".
- The tab closes with 2 sections missing; the server task finishes them, and the reloaded page shows the full report.
- The user taps "Generate" twice on their 15th report: only 1 report is made, and the counter shows 15 of 15.
