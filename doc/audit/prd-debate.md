# Bizdecode PRD Audit: The Debate

Audit of Bizdecode PRD v1.0, held on 1 December 2026.

Reviewers:
- **Ada**, the first-time founder: speaks for the user.
- **Chief Emeka**, the veteran trader: checks the advice against real life in Nigeria.
- **Kemi**, the AI quality lead: checks that the AI is correct, steady, and within cost.
- **Barrister Zainab**, the risk and compliance adviser: protects users and Bizdecode from harm.

## Round 1: What each person found

### Ada, the first-time founder

| # | Where | What the PRD says | What's wrong | How bad | Fix |
| --- | --- | --- | --- | --- | --- |
| A1 | 3.2 | MISSING | The report gives a 90-day plan but doesn't say what to do this week. | High | Put 3 small tasks at the top of every report. Each one takes 2 hours or less and costs ₦0. |
| A2 | 2.3 | "Sign-up screen with Google and phone number options" | The app has no phone sign-up. Only Google and email. | Medium | Change it to "Google and email". |
| A3 | 2.3 | "Short form: business type, years running, monthly customers" | No feature asks these questions. | Medium | Ask shop owners 3 extra questions when they sign up. |
| A4 | 2.2 and 3.2 | "Under ₦3,000 per month" and "A user pays ₦3,500" | Our main user can't afford Pro. | Medium | Write it down as a risk and decide the price soon. |
| A5 | 2.3 | "Sees a friend's shared Bizdecode report on WhatsApp" | Our main way of getting new users depends on sharing, and sharing is not a must-have. | Medium | Make sharing a must-have. |
| A6 | 3.4 | "Wait or leave and get notified on the dashboard" | It doesn't say how I find out my report is ready. | Low | Show "Report ready" on the idea card. |

### Chief Emeka, the veteran trader

| # | Where | What the PRD says | What's wrong | How bad | Fix |
| --- | --- | --- | --- | --- | --- |
| E1 | 3.2 IP-02 | "5 sub-scores that sum to the total" | This only checks that the numbers add up. Nothing says how the AI picks them, so no one with money will trust the score. | High | Write a scoring guide for each part of the score. Mark the score as "Bizdecode view". |
| E2 | 3.2 MK-03 | "5 to 10 cost lines" | It only shows the money to start. It doesn't show monthly costs like fuel and transport, or how many customers you need to cover them. | High | Add monthly costs, fuel and transport, and "customers needed each month". |
| E3 | 3.3 rule 7 | "use the model's reasoning only" | The AI guesses prices from memory. Prices in Nigeria change every month. | High | Put the month and year on every price. Let the AI search the web for the biggest cost. |
| E4 | 1.5 | "Paying users: 300" | Where will 300 paying users come from? No one did the math. | Medium | Write the math down and ask how we will find users. |
| E5 | 5.1 | "4 Jan to 5 Feb 2027" | Five weeks to build, and there's no developer yet. | Medium | Start the dates only after a developer joins. |

### Kemi, the AI quality lead

| # | Where | What the PRD says | What's wrong | How bad | Fix |
| --- | --- | --- | --- | --- | --- |
| K1 | 4.1 and 3.2 | "Pro plan cap US$2.00" and "20 reports... 30 section regenerations" | 20 reports already use up the whole US$2.00. A user who pays gets stopped before using what they paid for. | High | Give Pro 15 reports and 20 rewrites. |
| K2 | 3.3 rule 4 | "or the AI labels it 'Estimate'" | The AI can make up a competitor and just call it an estimate. | High | Competitors must come only from a real web search. |
| K3 | 3.2 IN-02, IP-01, CU-02 | "reflects the answers" / "uses the confirmed version" / "tied to the idea" | A tester can't say yes or no to these. | High | Rewrite each one so a tester can see it on screen. |
| K4 | 3.3 rule 11 | "Submit the same idea 5 times" | Testing one idea proves little, and a 10-point change in score is too big. | Medium | Test 10 ideas, 5 times each. Scores may change by no more than 8 points. |
| K5 | 4.1 | MISSING | Nothing checks the AI's quality after launch. | High | Test the AI before every change, and check 20 real reports every week. |
| K6 | 5.3 | "Same idea submitted twice" | It never says what makes two ideas "the same", and 3 rows point to the wrong feature. | Low | Say what "the same" means and fix the 3 rows. |

### Barrister Zainab, the risk and compliance adviser

| # | Where | What the PRD says | What's wrong | How bad | Fix |
| --- | --- | --- | --- | --- | --- |
| Z1 | 4.2 | "indexable by search engines" | Someone's private idea could show up on Google. | High | Hide shared reports from Google, use a long random link, and don't show the owner's name. |
| Z2 | 4.1 | MISSING | User data goes to companies outside Nigeria, and the PRD says nothing about it. | High | Name those companies in the privacy policy and sign data agreements with them. The exact law needs checking. |
| Z3 | 3.2 ON-01 | MISSING | There's no age limit, but we target students. | High | Users must confirm they are 18 or older. |
| Z4 | 3.2 | MISSING | Users can delete their data but can't ask for a copy of it. | Medium | Add "Request my data" and send the copy within 30 days. Needs checking. |
| Z5 | 3.3 rule 10 | "Regulatory and financial sections end with" | The score and the "which idea is better" result have no warning. | Medium | Add the warning to both. Add "This list may be incomplete" to the permits list. |
| Z6 | 3.3 rule 9 | "unlicensed financial schemes" | The list of blocked ideas misses some scams. | Medium | Also block pyramid schemes, "fixed return" investments, fake documents, and selling people's data. |
| Z7 | 3.2 AC-04 | "cannot sign in again with the same account" | It sounds like a ban forever, and there's no refund rule. | Low | Explain it clearly and decide a refund rule. |

## Round 2: Where they disagreed

1. **Zainab vs Ada on sharing.** Zainab: "Sharing spreads private ideas before we protect them." Ada agreed to wait.
   **Fix:** Sharing stays a nice-to-have, with Zainab's protections. Whether it ships is the owner's call (Open Question 3).
2. **Kemi vs Emeka on price search.** Kemi: "More searches cost more money." Emeka: "An old price is worse than a slow report."
   **Fix:** 1 search for the biggest cost, still inside the limit of 5 searches.
3. **Zainab vs Emeka on "customers needed".** Zainab: "That sounds like a profit promise."
   **Fix:** Keep the number but mark it "Estimate" and add the warning.
4. **Emeka vs Kemi on fewer Pro reports.** Emeka: "Tunde compares ideas, and fewer reports hurts him."
   **Fix:** Comparing ideas doesn't use up a report.
5. **Ada vs Kemi on the 8-point limit.** Ada: "Is that still too loose?" Kemi: "Any tighter and normal AI changes would fail the test."
   **Fix:** Keep 8 points.
6. **Kemi vs Zainab on "Request my data".** Kemi: "That's extra work to build." Zainab: "The law may require it."
   **Fix:** Send the copy by email within 30 days. No instant download button.

Each person also named one fix that hurt their own area:

- **Ada:** the age check slows sign-up. *Fixed:* one checkbox for age and terms together.
- **Emeka:** fewer Pro reports. *Fixed:* comparing is free.
- **Kemi:** the price search raises cost. *Fixed:* it counts inside the 5-search limit.
- **Zainab:** staff read users' ideas in the weekly check. *Fixed:* names and emails are hidden.

## Round 3: Agreed fixes

There are 23 fixes (F01 to F23). Each one is listed in the Changelog at the top of the v1.1 PRD. All 4 people agreed to every fix. Only one question is still open: whether sharing goes in the first version.

## Scorecard (the first PRD, before fixes)

| Layer | Part | Rating | Why |
| --- | --- | --- | --- |
| 1 | Snapshot | Strong | Everything is filled in |
| 1 | Problem | Strong | Clear and local |
| 1 | Pain | Strong | Costs are shown |
| 1 | Goals | Strong | Can be measured |
| 1 | Success metrics | Weak | No math behind 300 paying users |
| 2 | Target users | Strong | Clear groups |
| 2 | Personas | Strong | Real and local |
| 2 | Journeys | Weak | Promise things the app doesn't have |
| 3 | Scope | Strong | Clear in and out |
| 3 | Features | Weak | 3 can't be tested, and 2 are missing |
| 3 | AI behavior rules | Weak | AI can make up competitors, and prices go stale |
| 3 | Screens and flows | Strong | Complete |
| 4 | Quality rules | Weak | No AI checks, no age limit, no rule for data leaving Nigeria |
| 4 | Technology choices | Weak | Shared reports can show up on Google |
| 4 | Context files | Strong | Complete list |
| 5 | Timeline | Weak | No developer yet |
| 5 | Risks and assumptions | Strong | Detailed |
| 5 | Edge cases | Weak | Some rows point to the wrong feature |
| 5 | Open questions | Strong | Each has an owner and a date |

## Reliability check

| Rule | Result | Why |
| --- | --- | --- |
| Every feature has a "done when" | **Fail** | 3 of them (IN-02, IP-01, CU-02) can't be tested |
| No vague words | **Pass** | None found |

The PRD's own check said everything passed. That was wrong.

## Top 10 fixes, most important first

| Rank | Fix | What it fixes | Why it matters | Work |
| --- | --- | --- | --- | --- |
| 1 | F20 | Shared reports on Google | Private ideas could leak | Small |
| 2 | F17 | Data sent outside Nigeria | Legal risk | Medium |
| 3 | F12 | AI making up competitors | Users decide on fake facts | Small |
| 4 | F19 | No age limit | Legal risk with minors | Small |
| 5 | F21 | Missing warnings | Users treat the score as advice | Small |
| 6 | F06 | No scoring guide | No one can trust the score | Medium |
| 7 | F08 | Old prices | Founders plan with wrong numbers | Small |
| 8 | F11 | Pro limits too high | Paying users get stopped | Small |
| 9 | F15 | 3 untestable features | No one can sign off the build | Small |
| 10 | F01 | No first steps | Users read the report but don't act | Medium |

## Final verdict

**The first PRD was not ready to build.** It had 8 weak parts and failed one check.

**The new PRD (v1.1) passes both checks.** It's ready to build once the owner answers 3 questions by 11 December:

1. Who is the developer?
2. What is the final Pro price?
3. Does sharing go in the first version?
