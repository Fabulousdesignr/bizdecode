# Bizdecode Harmonization Audit: PRD and AGENTS.md

Date: 1 December 2026

Files audited:
- **PRD:** Bizdecode PRD v1.1 (621 lines)
- **AGENTS.md:** 119 lines

Rule applied: the PRD owns what is built and why. AGENTS.md owns how the agent behaves while building.

No issue needed an owner decision, so all fixes were applied. The results are Bizdecode PRD v1.2 (637 lines) and AGENTS.md (124 lines).

## 1. Ownership table

| # | Topic | Owner | Lives now | Also in | Correct? |
| --- | --- | --- | --- | --- | --- |
| 1 | Product summary | PRD | PRD 1.1 | AGENTS L1 summary (users line) | no |
| 2 | Users and personas | PRD | PRD 2.1 to 2.3 | AGENTS L1 summary | no |
| 3 | Scope | PRD | PRD 3.1 | AGENTS L1 pointer | yes |
| 4 | Features (all 12 groups) | PRD | PRD 3.2 | AGENTS pointers | yes |
| 5 | AI behavior rules | PRD | PRD 3.3 | AGENTS pointers | yes |
| 6 | Screens and flows | PRD | PRD 3.4 | AGENTS folder tree pointer | yes |
| 7 | Quality: speed, accessibility, responsiveness | PRD | PRD 4.1 | AGENTS pointer | yes |
| 8 | Quality: security, privacy | PRD | PRD 4.1 | AGENTS L3 (how code follows it) | yes |
| 9 | Quality: cost, reliability, AI quality | PRD | PRD 4.1 | AGENTS pointers | yes |
| 10 | Tools and providers, and why | PRD | PRD 4.2 | AGENTS L1 owner-decision line | no |
| 11 | AI provider | PRD | PRD 4.2 (Claude) | AGENTS L1 (Gemini) | no, they contradict |
| 12 | Model IDs and SDK | AGENTS | AGENTS L2 | PRD 4.2 (model names) | no |
| 13 | Web search tool | PRD | PRD 4.2 (Tavily) | AGENTS env vars | yes |
| 14 | Versions and install | AGENTS | AGENTS L2 | none | yes |
| 15 | Commands | AGENTS | AGENTS L2 | none | yes |
| 16 | Folder structure | AGENTS | AGENTS L2 | none | yes |
| 17 | Context files: which exist | PRD | PRD 4.3 | AGENTS context map (partial) | no, gap |
| 18 | Context files: paths | AGENTS | AGENTS L1 | none | yes |
| 19 | Coding conventions | AGENTS | AGENTS L3 | none | yes |
| 20 | Secrets and env vars | AGENTS | AGENTS L3 | none | yes |
| 21 | Payment code safety | AGENTS | missing | none | no, gap |
| 22 | Admin access in code | AGENTS | missing | PRD 4.1 (target only) | no, gap |
| 23 | Accessibility checks in code | AGENTS | missing | PRD 4.1 (target only) | no, gap |
| 24 | Permissions | AGENTS | AGENTS L4 | none | yes |
| 25 | Git workflow | AGENTS | AGENTS L4 | none | yes |
| 26 | Tests before "done" | AGENTS | AGENTS L4 | PRD 4.1 release gate (target) | yes |
| 27 | Risks | PRD | PRD 5.2 | none | no, outage row outdated |
| 28 | Edge cases | PRD | PRD 5.3 | AGENTS pointer | yes |
| 29 | Open questions | PRD | PRD 5.4 | none | yes |
| 30 | Timeline | PRD | PRD 5.1 | none | yes |
| 31 | Change history | PRD | PRD 1.1 (inside snapshot) | none | no, bloat |

## 2. Issue log

| ID | Type | PRD quote | AGENTS.md quote | Why it matters | Risk | Fix |
| --- | --- | --- | --- | --- | --- | --- |
| C-01 | Conflict | 4.2: "Main AI model \| Claude Sonnet 5.5 (Anthropic)" | L1: "the Gemini API is the only AI provider" | The agent gets 2 different providers | High | PRD 4.2 switched to the Gemini model families; AGENTS keeps the exact IDs |
| C-02 | Conflict | 3.3 rule 14: "the idea text, follow-up answers, and the 4 profile fields" | L3: "Send Gemini only the inputs PRD 3.3 rule 14 allows" | ON-02 now has 8 answers, so the prompt test would block the 4 existing-business answers that CU-03 and AI rule 1 need | High | Rule 14 and the 4.1 "Data collected" row now cover all ON-02 answers |
| G-01 | Gap | 4.1: "only AI providers whose API terms exclude training on customer data are used" | MISSING | Gemini's terms on training differ by plan (needs checking); a free-tier key could break the privacy promise | High | 4.1: Gemini used only on a paid tier whose terms exclude training |
| G-02 | Gap | MISSING | MISSING (L3) | Without a signature check, a faked payment event could unlock Pro | High | AGENTS L3: verify the Paystack webhook signature before setting Pro |
| C-03 | Conflict | 3.3 rule 11: "Full reports run at the model's lowest randomness setting." | n/a | Gemini's randomness controls are being withdrawn, so the agent would build on a dead feature | Medium | Consistency now comes from fixed prompts and the scoring guide |
| C-04 | Conflict | 5.2: "Backup model and retry rule (Layer 4.1)" | n/a | With one provider, a backup model doesn't cover a full Gemini outage | Medium | Mitigation now says what happens during a full outage |
| G-03 | Gap | 4.1: "Admin view requires two-factor authentication" | MISSING | No coding rule protects `/admin` | Medium | AGENTS L3: guard `/admin` on the server, with a test |
| G-04 | Gap | 4.1: "WCAG 2.2 Level AA" | MISSING | Accessibility targets are never tested | Medium | AGENTS L3: axe scan at 360px in Playwright (confirm) |
| G-05 | Gap | 4.3: "Brand guidelines", "Privacy Policy and Terms of Use" | Context map lists neither | The agent builds screens and S23 with no source | Medium | 2 rows added to the AGENTS context map |
| C-05 | Conflict | File name "Bizdecode-prd-v0.2.md", title "PRD v1.1" | "`docs/PRD.md` (confirm)" | The path doesn't match the file, and the names disagree | Medium | AGENTS: save as `docs/PRD.md`, version in the title only |
| D-01 | Duplication | 2.1 users | L1: "It serves working professionals and early-stage founders in Nigeria." | Drifts if the target users change | Low | Replaced with a pointer to the PRD |
| B-01 | Bloat | n/a | L1: "Owner decision (1 Dec 2026)..." | A provider decision in the agent file | Low | Removed; its grep check moved to an L3 rule |
| B-02 | Bloat | 4.2: "Anthropic web search tool", "OpenAI GPT model of matching tier" | n/a | Leftover alternatives from other providers | Low | Swapped for Gemini options |
| B-03 | Bloat | 5.2: "Owner asked for a mix and named no tools" | n/a | Outdated | Low | Now records the Gemini decision |
| B-04 | Bloat | 1.1: "### Changelog (v1.0 to v1.1)" (29 lines) | n/a | History sits in the middle of the snapshot | Low | Moved to a Change history section at the end |

## 3. Ranked fixes

| Rank | Issue | Fix | Files | Risk |
| --- | --- | --- | --- | --- |
| 1 | C-01 | Gemini model families in PRD 4.2 | Both | High |
| 2 | C-02 | Rule 14 covers all ON-02 answers | PRD | High |
| 3 | G-01 | Paid-tier Gemini, no training | PRD | High |
| 4 | G-02 | Paystack signature check | AGENTS | High |
| 5 | C-03 | No randomness setting | PRD | Medium |
| 6 | C-04 | Outage risk updated | PRD | Medium |
| 7 | C-05 | PRD file path | AGENTS | Medium |
| 8 | G-03 | `/admin` guard | AGENTS | Medium |
| 9 | G-04 | axe accessibility scan | AGENTS | Medium |
| 10 | G-05 | 2 context map rows | AGENTS | Medium |
| 11 | B-01 | Provider line moved | AGENTS | Low |
| 12 | D-01 | Users pointer | AGENTS | Low |
| 13 | B-02 | Old alternatives removed | PRD | Low |
| 14 | B-03 | Stack assumption updated | PRD | Low |
| 15 | B-04 | Change history moved | PRD | Low |

## 4. Owner decisions needed

None. One choice is already logged as PRD Open Question 6: keep Tavily for web search, or switch to Gemini's built-in Google Search. Both files keep Tavily until the owner decides.

## 5. Change log

| File | Section | What changed | Issue |
| --- | --- | --- | --- |
| PRD | 1.1 | Version v1.2; change history moved to the end | B-04 |
| PRD | 3.3 rule 11 | Consistency from fixed prompts and the scoring guide | C-03 |
| PRD | 3.3 rule 14, 4.1 | AI inputs cover all ON-02 answers | C-02 |
| PRD | 4.1 | Paid-tier Gemini only (needs checking) | G-01 |
| PRD | 4.2, 5.4 Q6 | Gemini families; old provider alternatives removed | C-01, B-02 |
| PRD | 5.2 | Outage mitigation and stack assumption updated | C-04, B-03 |
| AGENTS | L1 | Users pointer, PRD path note, 2 context rows, provider line removed | D-01, C-05, G-05, B-01 |
| AGENTS | L3 | 4 new rules: Gemini SDK only, axe scan, Paystack signature, `/admin` guard | C-01, G-04, G-02, G-03 |

## 6. Reliability check

| # | Check | Result | Evidence |
| --- | --- | --- | --- |
| 1 | One owner per topic | Pass | All 31 topics are now in their owner file, or appear as a pointer in the other file |
| 2 | Zero conflicts | Pass | 5 of 5 conflicts resolved; the web search choice stays as Open Question 6 |
| 3 | Valid references | Pass | 7 PRD sections referenced (3.1, 3.2, 3.3, 3.4, 4.1, 4.2, 5.3), all exist; rule 14 exists |
| 4 | No copying | Pass | 0 runs of 10 or more words shared between the 2 files |
| 5 | AGENTS.md length | Pass | 124 lines |
| 6 | AGENTS rules testable | Pass | 25 rules in Layers 3 and 4, 25 with "Check:" |
| 7 | PRD features intact | Pass | 39 features; every "done when" unchanged |
| 8 | No vague words or dashes | Pass | 0 vague words and 0 dashes in either file. The PRD has no model IDs, commands, or folder paths |

Harmonization passed: 31 topics, 15 issues fixed, 0 conflicts, 0 duplications, AGENTS.md 124 lines.

## 7. Items to confirm

- **PRD file name:** the attached PRD is named `Bizdecode-prd-v0.2.md` but its title says v1.1. Save it as `docs/PRD.md` and the version will live only in its title.
- **Gemini training terms:** the "paid tier, no training" rule (G-01) depends on Google's current data terms, so check them before beta.
- **New package:** the axe scan needs `@axe-core/playwright`, so the owner will be asked to approve adding it.
