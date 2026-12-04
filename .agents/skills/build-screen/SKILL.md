---
name: build-screen
description: Use when creating or changing a Bizdecode page, route, layout, or UI component (screens S01 to S23). Keywords - screen, page, route, layout, component, UI, shadcn, mobile, responsive, loading state, empty state, error state, Pro badge. Covers src/app, src/components, tests/e2e/<screen-id>.spec.ts, tests/unit/components.
---

Load when: a task creates or changes a page, route, layout, or visible component.
Skip when: the change has no visible output (server logic, prompts, AI calls, database, tests only).

# Build screen

## Purpose
Build each screen the same way every time: mobile first, from existing parts, with every state designed, and checked on a small phone before it is called finished.

## Steps
1. Find the screen ID in PRD 3.4. Note its purpose, main action, and feature IDs.
2. Gather the design sources, in this order, and stop at the first that exists:
   - The Figma frame for the screen (ask for the link if the context map shows none).
   - `doc/context/brand-guidelines.md`.
   - The nearest existing screen in `src/app`, copied for spacing and type.
3. List the parts the screen needs. For each part:
   - Use the matching component in `src/components/ui` if it exists.
   - If shadcn/ui has it but the repo does not, ask before adding it (it adds files and may add a package).
   - Only then write a custom component in `src/components`.
4. Plan the route file:
   - `page.tsx` stays a Server Component and fetches data on the server.
   - Interactive pieces go in small client components next to it.
5. Build 4 states for every data area on the screen:
   - Loading: text placeholders first, images and icons after.
   - Empty: one line of guidance plus the screen's main action.
   - Error: a plain message that says what was saved and whether the attempt counted against the monthly limit, plus Retry, matching S21.
   - Filled: the real data.
6. Plan for a bad day on every screen:
   - After the first tap, the main button turns off and shows "Working" until the answer comes back, so a second tap does nothing.
   - If the phone goes offline, show "You are offline. Your work is saved." Keep what the user typed, and try again once the connection is back.
   - If an answer takes longer than 10 seconds, show a message saying it is still working, so the user does not leave.
7. Lay out at 360 pixels wide first, then add rules for wider screens.
8. Mark Pro features with the shared Pro badge component. Never restyle it locally, never pair it with a lock icon, and never show a price on the badge itself (the price lives only in the Pro panel).
9. Test the screen:
   - Playwright, `tests/e2e/<screen-id>.spec.ts`: open the screen at 360 and 1440 pixels wide as a seeded test user; assert the main action is visible and works at both widths; run the axe scan named in AGENTS.md.
   - Filled and empty states: 2 seeded test accounts in the local database, one with data and one without.
   - Loading and error states: Vitest component tests in `tests/unit/components/`. These need a component test library; ask before adding it (confirm).
   - Bad day: in Playwright, tap the main button twice (1 result only), and switch the browser offline mid-action (offline message shows, typed text is kept).
10. Check page weight and speed against the PRD 4.1 speed and responsiveness rows:
   - S01 and S16: run Lighthouse in mobile mode (confirm the tool) and paste the result.
   - S10: add 1 Playwright test with the network throttled to 1.6 Mbps; the first report section must be readable.
11. Report using the checklist below.

## Done checklist
- [ ] Screen ID, purpose, and feature IDs named in the final message.
- [ ] Every part came from `src/components/ui`, or the final message says why a custom part was needed.
- [ ] Loading, empty, error, and filled states each have a passing test.
- [ ] Double tap and offline tests pass; the main button turns off after the first tap.
- [ ] `page.tsx` has no `"use client"`.
- [ ] Pro features use the shared badge only, with no lock icon and no price on it.
- [ ] Playwright test passes at 360 and 1440 pixels with 0 axe violations.
- [ ] S01 and S16: Lighthouse result pasted. S10: throttled test passes.

## Example
Task: "Build S05 Ideas dashboard."
- Features: SH-01, AC-01. Parts: Card, Badge, Button, Skeleton from `src/components/ui`.
- States: loading (3 skeleton cards), empty ("No ideas yet" plus "New idea"), error ("Nothing was lost. Retry"), filled (cards newest first).
- Counter shows the free and Pro split, with the Pro part wrapped in the shared Pro badge and no price shown.
- Tests: `tests/e2e/S05.spec.ts` with 2 seeded accounts at 360 and 1440 pixels plus axe; loading and error in `tests/unit/components/`.
