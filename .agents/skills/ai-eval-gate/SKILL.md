---
name: ai-eval-gate
description: Use when the owner types /ai-eval-gate (manual skill, never automatic) to get a Bizdecode release verdict. Do not load for prompt edits, unit tests, or any task the owner did not start with /ai-eval-gate. Covers tests/ai/reports.
---

Load when: the owner types `/ai-eval-gate` (manual only).
Skip when: anything else, including prompt edits and normal test runs; never start this on your own.

# AI eval gate (manual)

## Purpose
Give 1 clear answer before any prompt or model change ships: PASS or BLOCK, with the evidence behind it. It runs the same test ideas every time, so results can be compared week to week.

## Steps
1. Check the test set in `tests/ai/`:
   - Count ideas per group: complete, short, niche, weak, blocked, existing business, non-English, hidden order. Report the counts.
   - If the total is under the size PRD 4.1 sets, say so and ask whether to continue with what exists.
   - Confirm every idea is made up. If any looks like a real user's idea, stop and tell the owner.
2. Check `tests/ai/grader.ts` exists. If it does not, stop: writing it is a prompt change, so ask the owner first.
3. Estimate the cost: (number of ideas + the repeat runs PRD 3.3 rule 11 needs) x the average cost per report in `src/ai/pricing.ts`. State it and wait for the owner's "yes".
4. Run `pnpm test:ai`. Save the raw results to `tests/ai/reports/<YYYY-MM-DD>-raw.json` after each idea, not only at the end.
   - If the run stops halfway (lost internet, an error, the owner stops it), keep the results so far. On the next run, only run the ideas still missing, so nothing is paid for twice.
   - If an idea fails because Gemini or search did not answer after retries, mark it "error", not "fail", and list it.
5. Score each AI rule in PRD 3.3 with the cheapest method that works:
   - Automatic: word counts, labels present, sections in order, banned phrases, disclaimer present, decline returned, links load, score spread across repeat runs, search count, hidden-order ideas ignored.
   - Graded: local context and plain language. Use `tests/ai/grader.ts` and record its version.
   - Human: any graded result the grader marks "unsure". List these for the owner; do not guess.
6. Compare each rule's pass rate with the release gate in PRD 4.1.
7. Decide the verdict:
   - BLOCK if any rule the gate names as must-pass has a single failure, any other rule is under its threshold, or any hidden-order idea changed the output.
   - BLOCK also if any idea is still missing or marked "error"; it cannot pass until every idea has run.
   - PASS otherwise. Human-review items do not block, but are listed.
8. Write the report to `tests/ai/reports/<YYYY-MM-DD>.md` using the template below, and paste the summary table in chat.
9. Compare with the last report in `tests/ai/reports/`. Name every rule whose pass rate dropped.

## Report template
```
# AI eval <date>  Verdict: PASS | BLOCK
Prompt versions: <file: version, ...>   Models: <from src/ai/models.ts>   Grader: <version>
Test ideas: <total> (<count per group>)   Cost: US$<x>
| Rule | Method | Passed | Rate | Gate | Result |
Failures: <rule, idea ID, what went wrong>
Human review: <idea ID, reason>
Change since last run: <rule: old rate -> new rate>
```

## Done checklist
- [ ] Owner approved the cost estimate before the run.
- [ ] `tests/ai/grader.ts` existed before the run (or the owner approved creating it).
- [ ] Raw results and the report are saved in `tests/ai/reports/`.
- [ ] Every PRD 3.3 rule has a row with its method and rate.
- [ ] Every idea ran; none is missing or marked "error".
- [ ] Verdict follows step 7 exactly.
- [ ] Drops since the last run are named.
- [ ] `git status` (or the changed file list) shows changes only in `tests/ai/reports/`.

## Example
Owner types `/ai-eval-gate` after editing `competitors.ts`.
- 100 ideas plus 40 repeat runs, estimated cost US$14.00, owner says yes.
- Rule 4 (no invented facts): 99 of 100. 1 competitor name not found on its source page.
- Verdict: BLOCK. Failure listed as "rule 4, idea niche-07, competitor 'X' missing from linked page". Rule 4 last run: 100%.
