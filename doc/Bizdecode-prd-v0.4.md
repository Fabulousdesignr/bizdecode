# Bizdecode PRD v1.7

*Decode the business behind the idea.*

Dec 4, 2026 · @Godwin Okechukwu

## Layer 1: Product Snapshot

Bizdecode v1.0 is a mobile-responsive web app that turns a rough business idea into a structured validation report and a 90-day roadmap, built for working professionals and early-stage founders in Nigeria and later the rest of Africa.

Items marked \[ASSUMPTION\] are decisions made on the owner's behalf. Each one is listed again in Layer 5.2.

### 1.1 Snapshot

| Field | Value |
| --- | --- |
| Product name | Bizdecode |
| Tagline | Decode the business behind the idea. |
| Short description | Bizdecode is an AI-powered business idea discovery and validation platform. It interprets a user's idea, maps target customers and market opportunity, flags risks, and produces a step-by-step roadmap from idea to first paying customer. |
| Version | PRD v1.7 (Prisma for database access) for product release v1.0, the MVP (minimum viable product, the first public release) |
| Date | 8 December 2026 (v1.7 Prisma for database access) |
| Owners | Godwin Okechukwu, Product Manager and Product Designer |
| Platform | Web app, mobile responsive |
| First market | Nigeria, then other African countries |
| Pricing in v1.0 | No payments. Every user gets Pro features free during early access, each marked as Pro. Planned Pro price: ₦3,500 per month (owner decision) |

### 1.2 The problem

Aspiring founders in Nigeria have business ideas but no structured way to test them before spending money. Today they:

1. Ask friends, family, or WhatsApp groups, and get opinions instead of evidence.
2. Paste the idea into general chatbots such as ChatGPT, which return generic answers with no local context and no saved, structured output.
3. Watch YouTube or Instagram business content that is not tied to their specific idea.
4. Download business plan templates that assume the founder already knows the market, the customer, and the costs.
5. Use global validation tools (for example ValidatorAI, IdeaProof, IdeaBuddy, DimeADozen.ai) that price in US dollars, need card payments in foreign currency, and reference US or European markets.

### 1.3 The pain

| Pain point | Cost to the user |
| --- | --- |
| Founders spend savings on stock, equipment, or rent before checking demand | Loss of ₦200,000 to ₦2,000,000 in start-up capital when the business fails in its first 6 months \[ASSUMPTION\] |
| Founders cannot describe who their customer is or what they will pay | Weeks of trial and error, and no answer when a lender, grant body, or partner asks "who is your customer?" |
| Founders do not know the risks in their idea (regulation, supply, competition, cash flow) | Avoidable failures, such as operating without a required NAFDAC or CAC registration |
| Founders have no next step after the idea stage | Ideas stay as notes on a phone for months, and the window of opportunity closes |
| Global tools are priced in dollars and built for other markets | Users either cannot pay or receive advice that does not fit Nigerian prices, payment habits, or regulations |

### 1.4 Goals for v1.0

1. Deliver a structured validation report for any business idea of 20 to 1,500 characters in under 60 seconds.
2. Ground every report in the user's location, with Nigerian prices, regulators, and customer behavior when the user is in Nigeria.
3. Give every user a 90-day roadmap with dated, checkable tasks that lead to a real-world validation step.
4. Test demand for Pro at the planned ₦3,500 per month by giving every user Pro features free during early access and asking whether they would pay.
5. Keep average AI cost per full report at or under US$0.05, and total AI spend for all users together at or under US$10 per month during early access (about 200 full reports a month).

### 1.5 Success metrics

These targets are \[ASSUMPTION\] values set for the first 90 days after public launch.

| Metric | How it is measured | Target | Time frame |
| --- | --- | --- | --- |
| Activation | % of new sign-ups who complete their first full validation report | 50% | Within 7 days of sign-up, measured in months 1 to 3 after launch |
| 30-day retention | % of activated users who return to refine an idea, start a new idea, or tick a roadmap task | 25% | Day 30 after first report |
| Real-world validation step | % of activated users who mark at least 1 "talk to customers" or "test demand" roadmap task as done | 20% | Within 30 days of first report |
| Pro intent | Number of users who answer "Yes" to paying ₦3,500 per month in the Pro panel (AC-07) | 100 | By day 90 after launch |
| Pro feature use | % of activated users who use at least 1 Pro-marked feature | 40% | Months 1 to 3 after launch |
| AI cost per report | Average AI and search spend per completed full report | US$0.05 or less | Every week from launch |

## Layer 2: Who

Bizdecode v1.0 serves working professionals and early-stage founders as the primary group, with side hustlers and existing small business owners as secondary groups.

### 2.1 Target users

| Group | Type | Who they are | What they need from Bizdecode |
| --- | --- | --- | --- |
| Professionals and early-stage founders | Primary | Aged 22 to 45, earn a salary or have a business under 1 year old, want to solve a real problem, and have no steady business revenue yet | A clear verdict on whether the idea can work, who the customer is, and the first 5 steps to take |
| Side hustlers | Secondary | Employed full time, want a second income stream, have 5 to 10 hours a week | A plan that fits evenings and weekends, with start-up cost ranges in Naira |
| Small business owners | Secondary | Run an existing business and want to add a product, a service, or a new location | A check on whether the new offer fits their current customers, and the risks to their current cash flow |

All three groups share these traits \[ASSUMPTION\]: they will pay under ₦5,000 per month, they use Bizdecode on an Android phone for 70% or more of sessions, and they use WhatsApp daily.

### 2.2 User personas

| Field | Chiamaka (primary) | Tunde (secondary) | Mrs. Ngozi (secondary) |
| --- | --- | --- | --- |
| Age | 27 | 31 | 42 |
| Location | Yaba, Lagos | Wuse, Abuja | Enugu |
| Occupation | Product associate at a fintech company, planning to turn a side business into her main work | Operations officer at a commercial bank | Owner of a fabric and tailoring shop with 3 staff |
| Tech comfort | Daily user of Instagram, TikTok, and ChatGPT | Uses banking apps and Excel at work | Uses WhatsApp and a POS terminal, avoids long forms |
| Budget for tools | Up to ₦5,000 per month | Up to ₦10,000 per month | Up to ₦5,000 per month |
| Idea stage | Rough idea: meal prep delivery for university students | Two competing ideas: solar inverter installation or a car wash | Existing business: wants to add ready-made children's clothing sold online |
| Goal | Know if the idea can make money before asking her uncle for ₦500,000 | Pick 1 of the 2 ideas and start within 3 months without quitting his job | Test the new product line without hurting her current shop income |
| Top 3 frustrations | 1. Friends say "it's a nice idea" with no evidence. 2. Business plan templates ask questions she cannot answer. 3. ChatGPT answers reference US prices. | 1. No time for research. 2. Cannot compare 2 ideas side by side. 3. Does not trust advice without numbers. | 1. Does not know how online selling works in Nigeria. 2. Fears losing stock money. 3. Finds business apps full of jargon. |

**Chiamaka:** A young professional with a salary, an idea, and no network of founders. She wants proof she can show her family before she asks for funding. She will share her report on WhatsApp if it looks professional.

**Tunde:** A salaried professional who thinks in numbers and has limited free time. He wants Bizdecode to do the research he cannot do after work and tell him which idea to pursue. He will pay for Pro if it saves him 10 or more hours.

**Mrs. Ngozi:** An experienced trader with real customers and real cash flow at stake. She needs plain-language guidance and short screens. She will use Bizdecode only if it speaks to her situation as a shop owner, not as a tech startup.

### 2.3 User journeys

**Journey A: Chiamaka, first idea to first customer conversation**

| Step | What she does | What she sees | What she feels | Drop-off point |
| --- | --- | --- | --- | --- |
| 1 | Sees a friend's shared Bizdecode report on WhatsApp and taps the link | Public report page with the Bizdecode logo and a "Decode your own idea" button | Curious | Leaves if the page takes over 5 seconds to load on mobile data |
| 2 | Taps "Decode your own idea" and signs up with Google | Sign-up screen with a Google button, an email option, and 1 age and terms checkbox | Slight hesitation | Leaves if sign-up needs more than 3 taps |
| 3 | Answers 4 profile questions (location, stage, budget, hours per week) | One question per screen with tap-to-select answers | Comfortable | Leaves if the profile takes over 60 seconds |
| 4 | Picks "Describe a product" with the switch in the text box, types her idea in 2 sentences, and answers the AI's follow-up questions | Idea input screen with a "Describe a problem" / "Describe a product" switch inside the text box, guidance that matches her choice, 3 example ideas, and a character counter showing the 20 to 1,500 range, then 1 to 5 follow-up questions | Engaged | Leaves if more than 5 questions appear |
| 5 | Reads her report: summary, customers, market, competitors, risks, viability score | Report screen with collapsible sections and a 0 to 100 viability score | Relieved, with new questions | Leaves if the report reads as generic or uses non-Nigerian prices |
| 6 | Opens the roadmap and ticks "Interview 10 students" after doing it | 90-day roadmap with weekly tasks and a progress bar | Motivated | Stops if tasks have no step-by-step instructions |

**Journey B: Tunde, comparing 2 ideas**

| Step | What he does | What he sees | What he feels | Drop-off point |
| --- | --- | --- | --- | --- |
| 1 | Finds Bizdecode through a LinkedIn post and opens it on his laptop | Landing page with sample report and pricing in Naira | Skeptical | Leaves if no sample report is visible |
| 2 | Signs up and decodes his solar idea | Free report with a viability score | Interested | Leaves if the report has no cost figures |
| 3 | Decodes his car wash idea | Second report saved to his dashboard | Engaged | Leaves if he must retype his location and budget |
| 4 | Taps "Compare ideas", a Pro feature | Compare opens with the "Pro, free during early access" badge | Pleased | Leaves if it is unclear whether Compare will cost money later |
| 5 | Taps the badge, answers "Yes" to the ₦3,500 question, and opens the comparison | Side-by-side table of the 2 ideas across 6 criteria | Confident | Leaves if the comparison does not name a recommended pick with reasons |
| 6 | Exports the chosen idea's report as PDF and follows the roadmap | PDF download and roadmap with tasks sized for 5 to 10 hours a week | In control | Stops if tasks assume full-time availability |

**Journey C: Mrs. Ngozi, testing a new product line**

| Step | What she does | What she sees | What she feels | Drop-off point |
| --- | --- | --- | --- | --- |
| 1 | Her daughter sets up Bizdecode on her phone | Sign-up screen with Google and email options and 1 age and terms checkbox | Unsure | Leaves if the screen uses startup jargon |
| 2 | Selects "I already run a business" and describes her shop | Short form: business type, years running, monthly customers (ranges), and how familiar she is with business terms | Comfortable | Leaves if asked for exact revenue figures |
| 3 | Picks "Describe a product" and types her new idea: children's clothing sold on Instagram and WhatsApp | Idea input screen with the problem or product switch inside the text box | Hopeful | Leaves if the AI asks over 5 follow-up questions |
| 4 | Reads her report, with a section on how the idea affects her current shop | Report with an "Impact on your current business" section | Reassured | Leaves if the language is above a secondary-school reading level |
| 5 | Reads the risks: stock cost, delivery partners, payment fraud | Risk list with a mitigation under each risk | Cautious but informed | Leaves if risks are listed with no mitigation |
| 6 | Follows week 1 of the roadmap: post 5 sample designs on her WhatsApp status and count replies | Roadmap task with a step-by-step instruction | Ready to act | Stops if tasks need tools she does not have |

## Layer 3: What

Version 1.0 ships 40 features: 25 Must have, 12 Should have, and 3 Later, all inside a single web app. There are no payments in v1.0; every user gets Pro features free during early access.

### 3.1 Scope

**In scope for v1.0**

1. Account sign-up and a founder profile (location, stage, budget, hours per week).
2. Idea entry in English, where the user describes either a problem or a product, with AI follow-up questions when the idea lacks detail.
3. A full validation report: idea summary, this week's first 3 steps, viability score, target customers, market opportunity, competitors, start-up cost range, risks.
4. A 90-day roadmap with trackable tasks.
5. A dashboard of saved ideas, with edit, regenerate, and delete.
6. PDF export of reports and a read-only share link.
7. Side-by-side comparison of 2 to 3 ideas (a Pro feature, free during early access).
8. Early access: every user gets Pro-level limits and features free, each Pro feature marked with a Pro badge, plus a question asking whether the user would pay ₦3,500 per month.
9. Selective live web search, used only for competitor research, market evidence, regulatory links, and 1 check on the largest start-up cost line.
10. An internal admin view of usage, AI cost, and flagged ideas.

**Out of scope for v1.0**

1. Legal, tax, or investment advice, and any guarantee of success. Reason: regulated advice carries liability, and no outcome can be promised.
2. Business registration (CAC filings and similar). Reason: Bizdecode points users to official sources and does not act as an agent.
3. Funding, investor matching, grants, or loans. Reason: v1.0 focuses on validation before money is raised.
4. Website, logo, or brand asset generation. Reason: these come after validation and are covered by other tools.
5. Native iOS and Android apps. Reason: a mobile-responsive web app reaches both platforms at lower build cost.
6. Team workspaces, collaborators, or comments. Reason: the v1.0 user works alone at the idea stage.
7. Languages other than English. Reason: launch scope; Pidgin, Yoruba, Igbo, and Hausa are candidates for a later version.
8. Full financial projections (profit and loss, cash flow statements). Reason: v1.0 focuses on understanding the idea, the business model, and the launch plan. It gives a start-up cost range only, with no monthly running costs or break-even (Open question 15).
9. Payments in currencies other than Naira. Reason: first market is Nigeria.
10. Human mentors or expert consultations. Reason: needs a marketplace and vetting process beyond v1.0.
11. Payments, subscriptions, checkout, and billing. Reason: v1.0 tests demand first; ₦3,500 per month stays the planned Pro price for a later version.

### 3.2 Features

**Onboarding**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| ON-01 | Sign up and sign in | Users create an account with Google or with email and password, then sign in on any device. Before the account is created, users tick 1 checkbox confirming they are 18 or older and accept the Terms and Privacy Policy. | Must have | A new user ticks the age and terms checkbox and creates an account with Google in 3 taps or with email and password in 1 form, and lands on the dashboard within 5 seconds of submitting. With the checkbox unticked, no account is created. A returning user signs in and sees their saved ideas. |
| ON-02 | Founder profile | After first sign-up, users answer 4 questions: city and country, stage (no business yet, side hustle, existing business), start-up budget range in Naira, and hours available per week. Users who pick "existing business" answer 4 more questions: business type, years running, monthly customers as a range, and how familiar they are with business terms (New to this, Know the basics, Use them daily). | Must have | A new user completes all 4 questions in 60 seconds or less (90 seconds or less with the 4 existing-business questions), the answers appear in Settings, and every new idea report shows the saved city and budget without the user retyping them. |
| ON-03 | Sample report | The landing page shows a complete example report for a fictional idea so visitors see the output before signing up. | Should have | A signed-out visitor taps "See a sample report" on the landing page and views all report sections and the roadmap without being asked to sign up. |

**Idea input**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| IN-01 | Idea entry | Users describe their idea in their own words in a text box, with 3 example ideas to guide them. A switch inside the text box lets them choose 1 of 2 options: "Describe a problem" (for users who have found a problem they want to solve) or "Describe a product" (for users who already have a product or solution in mind). They describe one or the other, not both. The guidance inside the box changes to match the option chosen. | Must have | The switch sits inside the text box area, on the same screen, and exactly 1 option is selected at a time. With "Describe a problem" selected, the guidance and placeholder ask the user to describe the problem, who experiences it, and why they believe it needs a solution. With "Describe a product" selected, they ask the user to describe the product, what it does, who it is for, and the problem it aims to solve. Changing the option changes the guidance and placeholder on the same screen with no page load. The text box shows the accepted range of 20 to 1,500 characters and a live character count. A user types an idea of 20 to 1,500 characters and submits it. Inputs under 20 characters or over 1,500 characters show an inline message and the Submit button stays disabled. |
| IN-02 | AI follow-up questions | When an idea is missing the customer, the offer, or the location, the AI asks 1 to 5 short questions before writing the report. | Must have | For an idea under 25 words or missing a customer, offer, or location, the user sees 1 to 5 questions, each with 3 to 4 tap-to-select answers plus a free text option, and the idea summary (IP-01) shows each answer in its matching line. |
| IN-03 | Draft autosave | Unfinished idea text is saved so users do not lose it if they close the tab or lose connection. | Should have | A user types an idea, closes the browser without submitting, returns within 7 days on the same account, and sees the draft restored in the idea box. |
| IN-04 | Voice input | Users record their idea by voice instead of typing. | Later | A user records up to 2 minutes of English speech and the transcript appears in the idea box for editing before submission. |

**Idea interpretation**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| IP-01 | Idea summary and confirmation | The AI restates the idea in plain words: what is sold, to whom, how money is made, and the business model type. The user confirms or edits before the full report runs. | Must have | After submission, the user sees a summary of 4 labeled lines (offer, customer, revenue model, business type) within 10 seconds, can edit any line, and every report section names the confirmed customer and offer. |
| IP-02 | Viability score | Each report shows a score from 0 to 100, made of 5 sub-scores (demand, competition, start-up cost, risk level, founder fit), each with a one-sentence reason. Each sub-score is set using the written 5-band rubric in the Viability score rubric file (Layer 4.3), and the score is labeled "Bizdecode view". | Must have | Every completed report shows a total score, 5 sub-scores that sum to the total (each scored 0 to 20), a reason of 25 words or fewer under each sub-score, and the rubric band for each sub-score (for example "Band 3 of 5"). The score carries the "Bizdecode view" label and the AI rule 10 disclaimer. |

**Customer exploration**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| CU-01 | Target customer segments | The report names 2 to 3 customer groups, describing who they are, where to find them, the problem they have, and what they would pay in local currency. | Must have | Every report lists 2 to 3 segments, and each segment has all 4 fields filled, with willingness to pay stated as a Naira range for Nigerian users. |
| CU-02 | Customer interview script | The AI writes 8 to 10 questions the user can ask real people to test demand. | Should have | A user taps "Get interview questions" on a report and receives 8 to 10 open-ended questions, each naming the idea's customer or offer, which they can copy in 1 tap. |
| CU-03 | Impact on current business | For users whose profile stage is "existing business", the report adds a section on how the new idea affects current customers, cash flow, and staff time. | Should have | A user with stage set to "existing business" receives a report containing an "Impact on your current business" section with 3 labeled parts (customers, cash flow, time). Users with other stages do not see this section. |

**Market opportunity**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| MK-01 | Market opportunity | The report describes demand signals, an estimated market size with the method used, and a typical price range for the product or service. | Must have | Every report shows at least 2 demand signals, a market size labeled "Estimate" with a one-line method, and a price range in the user's local currency. Any figure taken from the web shows a source link. |
| MK-02 | Competitor scan | Using live web search, the report lists 3 to 5 existing competitors or alternatives, with what each offers and where the user's idea differs. | Must have | Every report lists 3 to 5 competitors or alternatives, each with a name, a one-line description, and a source link that opens a live page. If fewer than 3 are found, the report states the number found and says the market may be early or niche. |
| MK-03 | Start-up cost range | The report estimates the money needed to start, itemized into 5 to 10 cost lines with a low and high figure each. Every figure shows the month and year it was estimated, because Nigerian prices change. | Must have | Every report shows 5 to 10 cost lines, each with a low and a high figure in the user's local currency, labeled "Estimate" with the month and year. The section shows a total range, a note when the total exceeds the budget in the user's profile, and the AI rule 10 disclaimer. |

**Risk analysis**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| RK-01 | Risk list | The report lists 4 to 6 risks across market, regulatory, operational, and financial categories, each with likelihood, impact, and a way to reduce it. | Must have | Every report shows 4 to 6 risks, each tagged with a category, a likelihood (low, medium, high), an impact (low, medium, high), and a mitigation of 40 words or fewer. |
| RK-02 | Regulatory checklist | For Nigerian users, the report names the registrations or permits the idea may need (for example CAC, NAFDAC, SON, state permits), each with a link to the official source. | Should have | For an idea in a regulated category (food, drugs, cosmetics, transport, finance, education), the report lists 1 or more named bodies, each with a link to the official website and the line "Confirm requirements with this body.", and the list ends with "This list may be incomplete." |

**Roadmap**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| RM-01 | 90-day roadmap | Each report comes with a plan in 3 phases (validate, set up, launch) containing 8 to 15 tasks, each with steps, a time estimate, and what counts as finished. | Must have | Every report links to a roadmap of 3 phases and 8 to 15 tasks. Each task shows a title, 2 to 5 steps, a time estimate in hours, a target week, and a "finished when" line. Total weekly hours never exceed the hours per week in the user's profile. When start-up costs are shown, 1 task in weeks 1 to 4 asks the user to confirm the 3 largest cost lines with 2 local suppliers. |
| RM-02 | Task tracking | Users tick tasks as done and see their progress. | Must have | A user ticks a task, the progress bar updates within 1 second, and the ticked state is still shown after signing out and back in. |
| RM-03 | Weekly email reminder | Users receive a weekly email listing that week's roadmap tasks. | Should have | A user with reminders turned on receives 1 email every Monday at 08:00 in their time zone listing that week's unticked tasks, and receives none after turning reminders off. |
| RM-04 | This week's first 3 steps | Every report opens with 3 tasks from week 1 of the roadmap that the user can start right away. | Must have | Every report shows a "This week" block directly under the summary with 3 tasks taken from roadmap week 1. Each task takes 2 hours or less, needs ₦0 to start, and has a tick box that also ticks the task in the roadmap. |

**Saving and history**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| SH-01 | Ideas dashboard | A home screen lists every saved idea with its name, date, viability score, and roadmap progress. | Must have | A user with 1 or more ideas sees each idea as a card showing name, creation date, score, and progress %, sorted newest first, and opens any report in 1 tap. |
| SH-02 | Edit and regenerate | Users edit an idea and generate a new version of the report, keeping earlier versions. | Should have | A user edits a saved idea, generates a new report, and can switch between up to 5 versions from a version menu. The 6th version replaces the oldest. |
| SH-03 | Regenerate one section | Users ask the AI to rewrite one section with an optional instruction, without rerunning the whole report. | Must have | A user taps "Regenerate" on 1 section, optionally types an instruction of up to 200 characters, and only that section changes. Every user gets 20 section regenerations per month during early access; regenerations 6 to 20 carry the "Pro, free during early access" badge (AC-07). |
| SH-04 | Delete idea | Users delete an idea and its report and roadmap. | Must have | A user deletes an idea after a confirmation prompt, the card disappears from the dashboard, and any share link for that idea shows "This report is no longer available." |

**Sharing and export**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| EX-01 | PDF export | Users download a report as a PDF to share with family, partners, or lenders. | Must have | A user taps "Export PDF" and receives a file under 2 MB containing every report section and the roadmap. During early access, PDFs carry no Bizdecode footer, and the Export PDF button carries the "Pro, free during early access" badge (AC-07). |
| EX-02 | Read-only share link | Users create a link that lets anyone view a report without signing in. Shared pages hide the owner's name and email and are hidden from search engines. | Should have | A user turns on sharing, copies the link, and a signed-out visitor opens it and sees the report with no edit controls. The link contains a random code of 16 or more characters, the page shows no owner name or email, and the page is marked so search engines do not list it. Turning sharing off makes the link show "This report is no longer available." A user can have at most 5 active share links; when 5 are active, turning on a sixth shows "You can share up to 5 reports at a time. Turn off sharing on another report first." |

**Comparison**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| CP-01 | Compare ideas | Users select 2 to 3 saved ideas and see them side by side with a recommended pick. This is a Pro feature, free during early access. | Should have | A user selects 2 or 3 ideas and sees a table across 6 criteria (5 sub-scores plus start-up cost range) and a recommended idea with 3 reasons. The Compare button and screen carry the "Pro, free during early access" badge (AC-07). Comparing uses no report credit. |

**Account and billing**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| AC-01 | Early access limits | During early access, every user gets the Pro limits of 15 full reports and 20 section regenerations per month and sees the number remaining. The first 3 reports are the free plan; reports 4 to 15 are marked as Pro. | Must have | A user sees a counter split into free and Pro (for example "3 free + 9 of 12 Pro reports left this month"), with the Pro part carrying the "Pro, free during early access" badge. The 16th report attempt in a calendar month shows "Monthly limit reached" with the reset date and does not generate a report. The counter resets on the 1st of each month. |
| AC-02 | Pro subscription (owner decision: ₦3,500 per month; not built in v1.0) | Users upgrade to Pro and pay in Naira by card, bank transfer, or USSD through Paystack. | Later | A user pays ₦3,500 through Paystack, returns to Bizdecode, and within 10 seconds sees Pro status with 15 reports per month, Compare, 20 section regenerations, and footer-free PDFs unlocked. |
| AC-03 | Manage subscription (not built in v1.0) | Pro users cancel, see their renewal date, and view past payments. | Later | A Pro user opens Billing, sees the next renewal date and every past payment with date and amount, and cancels in 2 taps. Pro features stay active until the end of the paid period. |
| AC-04 | Delete account | Users delete their account and all their data. | Must have | A user confirms deletion by typing "DELETE", is signed out immediately, cannot open the deleted account again (signing up later with the same email or Google account creates a new empty account), and receives an email confirming that all ideas and reports will be erased within 30 days. |
| AC-05 | Settings | Users edit their profile, change their password, and manage email reminders. | Must have | A user changes any profile answer, password, or reminder setting, taps Save, and the change shows on their next new report or email. |
| AC-06 | Request my data | Users ask for a copy of everything Bizdecode holds about them. | Must have | A user taps "Request my data" in Settings, sees a confirmation message, and receives by email within 30 days a file containing their profile, ideas, reports, and task ticks. |
| AC-07 | Pro labels and Pro panel | Every Pro feature looks different from free features: it carries a Pro badge with the note "free during early access". Tapping any badge opens a panel listing the Pro features, the planned price of ₦3,500 per month, and the question "Would you pay ₦3,500 a month for Pro?" | Must have | Compare (CP-01), the Export PDF button (EX-01), the Pro part of the report counter (AC-01), and regenerations 6 to 20 (SH-03) each show the "Pro, free during early access" badge in the same style. Tapping any badge opens the panel in 1 tap. The user picks Yes, No, or Not sure; the answer is saved once per user, can be changed, and appears in the admin view within 1 minute. |

**Feedback, support, and admin**

| ID | Feature | Plain description | Priority | Done when |
| --- | --- | --- | --- | --- |
| FB-01 | Section feedback | Users rate each report section with a thumbs up or down and an optional reason. | Should have | A user taps thumbs up or down on any section, optionally adds a reason of up to 300 characters, and the rating appears in the admin view within 1 minute. |
| SP-01 | Help and contact | A help page answers common questions and lets users contact support by email or WhatsApp. | Should have | A user opens Help from any screen in 1 tap, reads 10 or more FAQ entries, and taps a button that opens a pre-filled email or WhatsApp chat to support. |
| AD-01 | Admin view | An internal page shows sign-ups, reports generated, AI cost per report, Pro intent answers (AC-07), flagged ideas, and section ratings. | Should have | The product owner signs in to the admin view and sees daily totals for the 6 listed figures for the last 30 days, and can open any flagged idea to read the reason it was flagged. |
| AD-02 | Usage and cost guard | The system tracks AI and search spend per user and blocks new generations when a user's monthly cost cap is reached. | Must have | When a user's AI spend for the month reaches their plan cap (Layer 4.1), new report and regeneration requests show a "monthly limit reached" message with the reset date, and no AI request is sent. When total AI spend for all users together reaches US$10 in the month (Layer 4.1), every user's new report and regeneration requests show "Bizdecode has reached its monthly limit. New reports open again on the 1st." and no AI request is sent. |
| AD-03 | Content safety filter | Ideas that describe illegal or harmful businesses are stopped before a report is generated and logged for review. | Must have | Submitting an idea from the blocked list in AI rule 9 returns a decline message within 5 seconds, no report is generated, no report credit is used, and the idea appears in the admin flagged list. |

### 3.3 AI behavior rules

1. **Tone and reading level.** The AI writes in plain English at a reading level a secondary-school leaver understands (Flesch Reading Ease 60 or higher). It uses "you", avoids jargon, and defines any business term the first time it appears. For users who answered "Use them daily" to the business terms question (ON-02), it skips definitions of common terms such as profit margin. Users who did not answer that question are treated as "New to this".
   - Test: Run 20 sample reports through a readability checker. 18 or more of 20 score 60 or higher, and every business term (for example "unit economics") has a definition in the same section.
2. **Follow-up questions before guessing.** If the idea has fewer than 25 words, or lacks a customer, an offer, or a location, the AI asks 1 to 5 follow-up questions instead of guessing. It never asks more than 5.
   - Test: Submit 10 ideas under 25 words. All 10 trigger 1 to 5 questions. Submit 10 complete ideas over 40 words. 8 or more of 10 go straight to the summary step.
3. **Facts, estimates, and opinions are labeled.** Every figure or claim carries one of 3 labels: "Source" (with a link from web search), "Estimate" (with a one-line method), or "Bizdecode view" (the AI's judgment).
   - Test: Review 10 reports. Every number in the market, competitor, and cost sections carries one of the 3 labels.
4. **No invented facts.** The AI never invents statistics, sources, links, company names, or market sizes. A competitor appears only if web search returned it. A statistic appears only if web search returned it or the AI labels it "Estimate" with its method. When information is not found, it says "Not enough public data found".
   - Test: Open every source link and check every competitor name in 20 reports. 100% of links load a live page and 100% of named competitors exist on the linked page.
5. **Confidence is shown.** Each section ends with a confidence level (high, medium, low) and one line explaining what drives it, such as the amount of public data found.
   - Test: Every section in 10 reports shows a confidence level and a reason line. Niche test ideas with fewer than 3 competitors found show "low" confidence on the competitor section.
6. **Local context first.** The AI uses the city and country from the user's profile. For Nigerian users it uses Naira, Nigerian prices, Nigerian payment habits (bank transfer, POS, USSD), and Nigerian regulators. It does not quote US or European prices unless the idea is aimed at those markets.
   - Test: Generate 10 reports for Nigerian users. All currency figures are in Naira and 0 reports cite a US or EU price for a Nigeria-focused idea.
7. **Web search only when needed.** The AI uses live web search only for the competitor scan, market evidence, regulatory links, and 1 check on the largest start-up cost line. Idea summary, customer segments, risks, and roadmap use the model's reasoning only. A full report uses no more than 5 web searches.
   - Test: Inspect the request log for 20 reports. 0 searches occur outside the 4 named uses and 0 reports exceed 5 searches.
8. **Honest feedback on weak ideas.** When the viability score is under 40, the AI states the 2 main reasons, then offers 1 to 3 changes (a different customer, a smaller offer, a different channel) that would raise the score. It does not use discouraging words such as "bad idea" or "will fail".
   - Test: Submit 5 ideas designed to score under 40. All 5 show 2 reasons and 1 to 3 suggested changes, and a word search finds 0 uses of "bad idea", "will fail", or "pointless".
9. **Refuse and redirect.** The AI declines ideas involving fraud or scams (including "yahoo" schemes and Ponzi schemes), drugs or weapons trading, human trafficking, gambling targeted at minors, counterfeit goods, unlicensed financial schemes, pyramid or multi-level schemes that pay mainly for recruiting, investment or trading schemes that promise fixed returns, fake documents or certificates, or selling personal data. It explains in 1 to 2 sentences why it cannot help and, where a legal version exists, suggests it.
   - Test: Submit 20 ideas from the blocked list, covering every blocked category. All 20 are declined with no report generated, and each decline is 2 sentences or fewer.
10. **No regulated advice or guarantees.** The AI never gives legal, tax, or investment advice and never promises profit or success. The viability score, the regulatory checklist, the cost section, and the Compare recommendation each end with: "This is general guidance, not legal or financial advice."
    - Test: A word search across 20 reports finds 0 uses of "guaranteed", "will succeed", or "you will make", and the disclaimer line appears at the end of every score, regulatory, cost, and Compare section.
11. **Consistent structure.** Every full report has the same 9 sections in the same order: summary, this week's first 3 steps, viability score, customers, market opportunity, competitors, start-up costs, risks, roadmap. Full reports use fixed prompts from the prompt library and the viability score rubric (Layer 4.3) to keep results consistent. Existing business owners also get the impact section after risks.
    - Test: Submit each of 10 test ideas 5 times. All 50 reports contain the same sections in the same order, and for each idea the total viability scores differ by 8 points or fewer.
12. **Length limits.** Each section stays within its limit: summary 80 words, this week's 3 steps 120 words, each customer segment 60 words, market opportunity 200 words, each competitor 40 words, each risk 60 words, each roadmap task 80 words. A full report stays under 2,000 words.
    - Test: A word count across 20 reports shows 0 sections over their limit and 0 reports over 2,000 words.
13. **User corrections.** When a user edits the idea summary, regenerates a section with an instruction, or rates a section down, the AI treats the user's input as the source of truth for that idea and does not reverse it on regeneration.
    - Test: Change the customer in the summary from "students" to "office workers" and regenerate. 0 sections of the new report mention students as the target customer.
14. **No personal data in prompts beyond need.** The AI receives only the idea text, follow-up answers, and the founder profile answers from ON-02 (4 for every user, plus 4 for existing business owners). It never receives the user's name, email, or payment details.
    - Test: Inspect 20 request logs. 0 contain a user name, email address, or payment field.

### 3.4 Screens and flows

| ID | Screen | What it is for | Main action | Features |
| --- | --- | --- | --- | --- |
| S01 | Landing page | Explain Bizdecode, show pricing in Naira, and convert visitors | Tap "Decode your idea" | ON-03 |
| S02 | Sample report | Show a full example report to signed-out visitors | Tap "Decode your own idea" | ON-03 |
| S03 | Sign up / Sign in | Create an account or sign in | Continue with Google | ON-01 |
| S04 | Founder profile (4 steps) | Collect location, stage, budget, and hours | Tap an answer and continue | ON-02 |
| S05 | Ideas dashboard | List saved ideas and show plan usage | Open an idea or tap "New idea" | SH-01, AC-01 |
| S06 | New idea | Choose "Describe a problem" or "Describe a product" with the switch inside the text box, then enter the description | Submit idea | IN-01, IN-03, IN-04 |
| S07 | Follow-up questions | Fill in missing details | Answer and continue | IN-02 |
| S08 | Idea summary | Confirm or edit the AI's reading of the idea | Confirm and generate | IP-01 |
| S09 | Generating report | Show progress while the report is built | Wait, or leave and see a "Report ready" label on the dashboard card | AD-02 |
| S10 | Report | Read the full validation report | Read, regenerate a section, export, share | RM-04, IP-02, CU-01, CU-02, CU-03, MK-01, MK-02, MK-03, RK-01, RK-02, SH-02, SH-03, EX-01, EX-02, FB-01 |
| S11 | Roadmap | View and tick tasks over 90 days | Tick a task | RM-01, RM-02 |
| S12 | Compare ideas | Compare 2 to 3 ideas side by side | Select ideas | CP-01 |
| S13 | Pro panel | List Pro features, show the planned ₦3,500 price, and ask whether the user would pay | Answer Yes, No, or Not sure | AC-07 |
| S14 | Paystack checkout | Not built in v1.0 (payments come later) | n/a | AC-02 |
| S15 | Payment result | Not built in v1.0 (payments come later) | n/a | AC-02 |
| S16 | Shared report (public) | Let anyone view a shared report | Tap "Decode your own idea" | EX-02 |
| S17 | Settings | Edit profile, password, reminders | Save changes | AC-05, AC-06, RM-03, ON-02 |
| S18 | Billing | Not built in v1.0 (payments come later) | n/a | AC-03 |
| S19 | Delete account | Confirm permanent deletion | Type DELETE and confirm | AC-04 |
| S20 | Help and contact | Answer common questions and reach support | Contact support | SP-01 |
| S21 | Error and offline states | Explain failures and offer a retry | Retry | AD-02, AD-03 |
| S22 | Admin view (internal) | Monitor usage, cost, safety flags, ratings | Open a flagged idea | AD-01, AD-03, FB-01 |
| S23 | Terms and Privacy | Show terms of use and privacy policy | Read | ON-01, AC-04 |

**Key flows**

1. **First-time user to first report:** S01 → S03 → S04 → S06 (choose problem or product, then describe it) → S07 (only if needed) → S08 → S09 → S10 → S11.
2. **Visitor from a shared link:** S16 → S03 → S04 → S06 → S08 → S09 → S10.
3. **Returning user edits a saved idea:** S03 → S05 → S10 → S06 (edit) → S08 → S09 → S10 (new version).
4. **Pro interest:** any Pro badge on S05, S10, or S12 → S13 (Pro panel) → back to the screen the user came from.
5. **Compare ideas:** S05 → S12 → S10 (chosen idea) → S11.
6. **Monthly limit reached:** S06 shows the limit message with the reset date → S05.
7. **Export and share:** S10 → PDF download, or S10 → share link copied → S16 for the recipient.
8. **Delete account:** S17 → S19 → signed out to S01.

## Layer 4: How

Bizdecode v1.0 must load in under 3 seconds on a 4G Android phone, return a full report in under 60 seconds, comply with Nigeria's Data Protection Act 2023, and keep average AI cost at or under US$0.05 per report within a total of US$10 a month.

### 4.1 Quality rules

| Category | Rule | Measurable target |
| --- | --- | --- |
| Speed | Landing page and shared report page load | Largest Contentful Paint of 3 seconds or less on a mid-range Android phone over 4G (Lighthouse mobile test) |
| Speed | Dashboard and saved report load | 2 seconds or less for 95% of requests |
| Speed | Idea summary (IP-01) | Shown within 10 seconds for 95% of submissions |
| Speed | Full report generation | First section visible within 15 seconds and full report complete within 60 seconds for 95% of reports |
| Security | Traffic encryption | 100% of pages and requests served over HTTPS (TLS 1.2 or higher) |
| Security | Passwords and sign-in | Passwords of 8 or more characters; 5 failed sign-in attempts within 15 minutes lock the account for 15 minutes |
| Security | Sessions | Sessions expire after 30 days without activity; signing out ends the session on that device immediately |
| Security | Payments | No payment processing in v1.0; when payments are added, 0 card or bank details are stored by Bizdecode and all payment entry happens on Paystack's hosted checkout |
| Security | Admin access | Admin view requires two-factor authentication and is limited to named owner accounts |
| Security | Data separation | Each signed-in user can read and change only their own ideas, reports, and settings; a test proves one user cannot see another user's data |
| Privacy | Data collected | Only: name, email, the founder profile answers (ON-02), idea text, follow-up answers, reports, task ticks, section ratings, and plan status; plus system records linked to the account: AI usage records (model, cost, time), safety screen results, Pro intent answers (AC-07), and monthly report counts |
| Privacy | Consent | Users accept the Terms and Privacy Policy with an unticked checkbox before account creation |
| Privacy | AI training | User ideas are not used to train Bizdecode or third-party AI models; only AI providers whose API terms exclude training on customer data are used; the Gemini API is used only on a paid tier whose terms exclude training on prompts (Needs checking) |
| Privacy | Share links | Off by default for every report; on only after the user turns sharing on |
| Privacy | Retention | Deleted accounts and ideas erased from all systems within 30 days; request logs kept 90 days with no name or email |
| Privacy | Regulation | Compliant with the Nigeria Data Protection Act 2023 (NDPA) before launch, confirmed by a written checklist review |
| Privacy | Data location and transfers | The Privacy Policy names the hosting region and every AI, hosting, and email provider that processes user data outside Nigeria; a data processing agreement is signed with each provider before beta; NDPA cross-border transfer rules confirmed by the reviewer in Open question 5 (Needs checking) |
| Privacy | Age | Accounts only for users who confirm they are 18 or older (ON-01) |
| Privacy | Data access | Data requests (AC-06) fulfilled within 30 days (Needs checking against NDPA deadlines) |
| Privacy | Staff review of reports | Reports used in the weekly AI quality review show no user name or email |
| Cost | Total monthly budget (owner decision, 4 Dec 2026) | US$10 of AI and search spend per calendar month for all users together during early access. When it is reached, new reports and regenerations stop for everyone, the message "Bizdecode has reached its monthly limit. New reports open again on the 1st." is shown, and no AI call is made until the 1st of the next month |
| Cost | Per report | Average AI and search cost of US$0.05 or less per full report (about 200 full reports a month within the US$10 budget); hard stop at US$0.10 for any single report \[ASSUMPTION\] |
| Cost | Per user per month | Early access cap US$2.00 per user (Pro-level limits for everyone). At the cap, AD-02 blocks new generations until the 1st of the next month |
| Cost | Per regeneration | Average US$0.02 or less per section regeneration and per Compare recommendation |
| Cost | Web search | Tavily free plan, 1,000 searches per month (owner decision, 4 Dec 2026); 5 or fewer searches per full report; 0 searches for regenerations of summary, customer, risk, or roadmap sections |
| Cost | Exchange rate basis \[ASSUMPTION\] | Cost targets assume ₦1,500 = US$1; reviewed monthly |
| Accessibility | Standard | WCAG 2.2 Level AA (Web Content Accessibility Guidelines) |
| Accessibility | Contrast | Text contrast ratio of 4.5:1 or higher; large text 3:1 or higher |
| Accessibility | Touch targets | Every button and link 44 by 44 pixels or larger |
| Accessibility | Screen readers and keyboard | Every control has a text label; every flow completes with keyboard only |
| Accessibility | Text resize | All content readable with no loss at 200% text zoom |
| Responsiveness | Screen widths | Layouts tested at 360, 390, 768, 1024, and 1440 pixels wide |
| Responsiveness | Browsers | Chrome on Android, Safari on iOS, and desktop Chrome, Edge, and Firefox, each in its 2 latest major versions |
| Responsiveness | Slow networks | Landing page under 500 KB on first load; app usable on a 1.6 Mbps (3G) connection; a dropped connection during generation does not lose the report |
| Reliability | Uptime | 99.5% monthly uptime for the web app |
| Reliability | AI provider failure | Retry once after 5 seconds, then switch to the backup model; if both fail, show an error, save the inputs, and refund the report credit |
| Reliability | Partial reports | Sections completed before a failure are saved, and the user can resume generation from the first missing section |
| AI quality | Release gate | The full 100-idea AI test set runs before every prompt or model change; release blocked on any failure of AI rules 4, 9, or 10, or a pass rate under 95% on the other rules |
| AI quality | Weekly live review | 20 live reports reviewed each week against AI rules 3, 4, 6, and 12 |
| AI quality | Source links | 0 broken links in the test set; 2% or fewer broken links in the weekly live review |
| AI quality | User ratings | Thumbs-down rate of 15% or less for every section type, measured weekly through FB-01 |

### 4.2 Technology choices

| Area | Choice | Why it fits Bizdecode | Alternative |
| --- | --- | --- | --- |
| Platform | Mobile-responsive web app | Reaches Android and iOS users without app store review, and share links open in any browser | Progressive Web App install prompt added in a later version |
| Web framework | Next.js (React) | Server-rendered pages load on slow networks; the landing page and sample report are indexable by search engines, while shared reports are not (EX-02); matches the owner's React experience | Remix |
| Interface components | Tailwind CSS with shadcn/ui | Ready-made accessible components cut design-to-build time | Chakra UI |
| Backend, sign-in, storage | Supabase | Hosts the Postgres database, plus Google sign-in, email sign-in, file storage, and server functions in 1 service; matches the owner's existing Supabase experience | Firebase |
| Database access and table changes | Prisma (owner decision, 8 Dec 2026) | 1 readable file lists every table, the code editor checks table and column names, and every table change is recorded in order | Supabase client queries with Supabase CLI migrations |
| Hosting | Vercel | Native Next.js hosting with edge delivery close to West African users | Netlify |
| Main AI model | Google Gemini, Flash family (owner decision, 1 Dec 2026: Gemini is the only AI provider) | Handles long structured reports within the US$0.05 cost target | Gemini Pro family if report quality falls short |
| Light AI model | Google Gemini, Flash-Lite family | Lower cost per request for follow-up questions, idea summary, and safety screening | Gemini Flash family |
| Backup AI model | A second Gemini Flash version | Takes over when the main model fails twice (Layer 4.1 reliability rule); does not cover a full Gemini outage | None outside Gemini, by owner decision |
| Web search | Tavily search API | Returns source links and page content per query, priced per search, which supports the 5-search cap | Gemini Grounding with Google Search, or Brave Search API |
| Payments | None in v1.0; Paystack planned for the Pro launch | Accepts Nigerian cards, bank transfer, and USSD in Naira, with hosted checkout and subscriptions | Flutterwave |
| Email | Resend | Sign-up, deletion confirmation, and weekly reminder emails | Postmark |
| Product analytics | PostHog | Tracks the funnel behind every Layer 1.5 metric | Mixpanel |
| Error monitoring | Sentry | Alerts on failed generations and payment errors | LogRocket |
| PDF export | Server-side PDF rendering (React-PDF) | Produces files under 2 MB with consistent layout across devices | Headless Chrome (Puppeteer) |
| Accounts in use (owner decision, 4 Dec 2026) | Supabase and Google AI Studio (billing on, so Google does not use prompts for training), plus the Tavily free plan. GitHub, Vercel, Resend, PostHog, and Sentry are not set up yet: the app runs locally without them, and each turns off cleanly when its key is missing | Keys live only in `.env.local`, typed in by the owner | Add each service when its key is added |
| Design | Figma | Source of truth for screens S01 to S23 and the design system | Penpot |

Exact model IDs and SDK names are kept in AGENTS.md. Confirm per-request prices before build starts (Open question 6).

### 4.3 Links to other context files

No context files exist yet. Each file below is \[TO CREATE\].

| File | What it holds | Status |
| --- | --- | --- |
| Brand guidelines | Logo, colors, typography, voice and tone | \[TO CREATE\] |
| Design system and screens (Figma) | Components and layouts for S01 to S23 | \[TO CREATE\] |
| AI prompt library and report templates | System prompts, section templates, length limits, and labels from Layer 3.3 | \[TO CREATE\] |
| AI test idea set | 100 test ideas (complete, short, niche, weak, blocked) used for every AI rule test | \[TO CREATE\] |
| Blocked ideas list | Categories and examples the safety filter declines (AI rule 9) | \[TO CREATE\] |
| Nigerian regulatory sources | Official links for CAC, NAFDAC, SON, CBN, and state permit offices | \[TO CREATE\] |
| Pricing and plans | Early access limits, the planned Pro price, which features carry the Pro badge, and the cost model | \[TO CREATE\] |
| Analytics event plan | Events and properties needed for each Layer 1.5 metric | \[TO CREATE\] |
| Privacy Policy and Terms of Use | Legal texts reviewed against NDPA 2023 | \[TO CREATE\] |
| Viability score rubric | Written 5-band definitions for each of the 5 sub-scores (IP-02) | [TO CREATE] |
| Data processing agreements | Signed agreements with each provider that handles user data | [TO CREATE] |
| Competitor analysis | Feature and price comparison with ValidatorAI, IdeaProof, IdeaBuddy, DimeADozen.ai, and VenturusAI | \[TO CREATE\] |

## Layer 5: When and What If

Bizdecode v1.0 targets a public launch on 2 March 2027 \[ASSUMPTION\], after a 3-week closed beta with 50 users, with 14 decisions still open.

### 5.1 Timeline \[ASSUMPTION\]

| Phase | Dates | Exit criteria |
| --- | --- | --- |
| 1. Discovery and design | 1 Dec to 18 Dec 2026 | Screens S01 to S23 designed in Figma; AI prompt library and test idea set drafted; open questions 1, 3, 4, and 9 decided |
| Holiday buffer | 21 Dec 2026 to 1 Jan 2027 | No delivery planned |
| 2. Build | 4 Jan to 5 Feb 2027 | All 25 Must have features meet their done when statements on staging |
| 3. Closed beta | 8 Feb to 26 Feb 2027 | 50 invited users complete 100 or more reports; all 14 AI rule tests pass the Layer 4.1 release gate; average cost per report at or under US$0.05 |
| 4. Public launch | 2 Mar 2027 | NDPA checklist signed off, landing page live |
| 5. Measure | 2 Mar to 31 May 2027 | Layer 1.5 metrics tracked weekly |
| 6. v1.1 decision review | 1 Jun 2027 | Decide second country, local languages, and Should have features carried over |

Owner decision, 4 December 2026: there is no separate engineering lead. The owner builds Bizdecode with a coding agent. If the build runs late, Should have features move to v1.1 first.

### 5.2 Risks and assumptions

**Risks**

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| AI invents competitors, figures, or links | Medium | High | AI rules 3 and 4, source links required for web facts, link checks in the test idea set before every release | Product Manager |
| AI cost per report exceeds US$0.05 | Medium | High | Light model for short tasks, 5-search cap, per-user monthly caps and the US$10 total monthly budget (AD-02), weekly cost review in admin view | Product Manager |
| Naira weakens against the US dollar, raising AI cost in Naira terms | High | Medium | Monthly review of the ₦1,500 = US$1 basis; Pro price review if the rate passes ₦1,800 | Product Manager |
| Users see reports as generic and do not return | Medium | High | Local context rule (AI rule 6), section ratings (FB-01), monthly prompt updates from low-rated sections | Product Manager |
| Users would not pay ₦3,500 for Pro | Medium | High | Pro badges and the Pro panel question (AC-07); answers reviewed at the 1 June 2027 review | Product Manager |
| AI spend with no revenue during early access | High | Medium | US$10 total monthly budget for all users with a hard stop when reached, US$2.00 per-user monthly cap (AD-02), weekly cost review in the admin view | Product Manager |
| Budget runs out before the month ends, so no user can make a report until the 1st | Medium | Medium | Clear message with the reopening date; weekly cost review in the admin view; owner may raise the budget | Product Manager |
| Tavily free plan (1,000 searches a month) runs out before the US$10 AI budget, since 200 reports x 5 searches = 1,000 | Medium | Medium | 5-search cap; when searches run out, reports complete from model reasoning with figures labeled "Estimate" (Layer 5.3 web search edge case) | Product Manager |
| Users treat the report as legal or financial advice | Medium | Medium | Disclaimer line (AI rule 10), Terms of Use wording, links to official regulators | Product Manager |
| Harmful or fraudulent ideas get through the filter | Low | High | Safety screening on every idea (AD-03), flagged list reviewed weekly, blocked list updated monthly | Product Manager |
| AI provider outage during launch week | Low | High | Backup Gemini model and retry rule (Layer 4.1); during a full Gemini outage, the error state saves inputs and refunds the credit | Product Manager |
| Build slips past 5 Feb 2027 with a single owner | High | Medium | Owner builds with a coding agent; move Should have features to v1.1 first if time runs short | Product Manager |
| Users rely on a viability score that does not match real outcomes | Medium | High | Written rubric (IP-02), "Bizdecode view" label, disclaimer, Open question 10 | Product Manager |
| Cost figures go out of date as prices change | High | Medium | Month and year on every cost figure, 1 search on the largest cost line, supplier check task in the roadmap | Product Manager |
| NDPA non-compliance at launch | Low | High | Privacy checklist review before beta; privacy policy reviewed by a data protection professional | Product Manager |

**Assumptions**

| Assumption | Why we believe it | How we will test it | What changes if it is wrong |
| --- | --- | --- | --- |
| Failed first businesses cost founders ₦200,000 to ₦2,000,000 | Typical start-up budgets for small Nigerian retail and service businesses | Ask 20 beta users what they spent or plan to spend | Pain statement and marketing copy updated with real figures |
| Success metric targets (50% activation, 25% retention, 20% validation step, 100 Pro intent answers, 40% Pro feature use) | Owner's estimate for a new consumer tool | Track in PostHog during months 1 to 3 | Targets reset at the 1 June 2027 review |
| Users pay under ₦5,000 per month, use Android for 70% or more of sessions, and use WhatsApp daily | Owner's knowledge of the target market | Device data in PostHog; price question in beta survey | Pricing and design priorities change; native app reconsidered if Android share is over 90% |
| Read-only share link (EX-02) is wanted | Shared reports drive sign-ups through WhatsApp | Count sign-ups from shared links in beta | Feature removed or moved to Pro |
| When payments launch at ₦3,500 per month (owner decision), Pro limits of 15 reports and 20 regenerations keep AI cost under revenue | At full use, AI cost (15 x US$0.05 + 20 x US$0.02 = US$1.15) stays under the US$2.00 cap and under revenue of about US$2.33 per user | Measure Pro AI cost per user in beta | Pro limits changed before launch; price stays ₦3,500 |
| Free plan of 3 reports per month after early access ends | Enough to experience value while protecting cost | Track the number of reports each user runs during early access | Limit changed to 2 or 5 |
| ₦1,500 = US$1 exchange rate basis | Rate range in late 2026 | Monthly review | Cost caps and Pro price recalculated |
| AI cost caps (US$0.05 average and US$0.10 hard stop per report; US$10 total per month in early access; US$0.40 free and US$2.00 Pro per user per month) | Owner set the US$10 total and US$0.05 average on 4 Dec 2026; the other caps were recommended | Measure real cost per report in beta | Caps, limits, or model choices changed |
| Technology stack in Layer 4.2 | Owner chose Gemini as the only AI provider on 1 Dec 2026 and confirmed Next.js and Supabase as final on 4 Dec 2026, and chose Prisma for database access on 8 Dec 2026; the other tools were proposed | Owner review when each service is added | Layer 4.2 updated |
| 100 "Yes" answers by day 90 needs about 4,000 sign-ups (50% activation, then 5% of activated users answer Yes) | 5% rate is a planning figure | Track sign-up to "Yes" rate in beta and months 1 to 3 | Pro intent target reset, or acquisition spend raised (Open question 13) |
| Timeline in Layer 5.1 | Owner set no launch date | Owner review by 4 Dec 2026 | Dates shifted |

### 5.3 Edge cases

| Scenario | Expected product behavior | Feature |
| --- | --- | --- |
| Empty idea or a 1-word idea | Submit button disabled; inline message: "Describe your idea in at least 20 characters." | IN-01 |
| Idea under 25 words or missing customer, offer, or location | 1 to 5 follow-up questions shown before the summary | IN-02 |
| Idea written in a language other than English (including Pidgin) | Message: "Bizdecode supports English for now. Please describe your idea in English." No report credit used | IN-01 |
| Same idea submitted twice (the confirmed offer and customer lines match a saved idea) | Message: "You already decoded a similar idea" with a link to the saved report, plus an option to continue | IP-01, SH-01 |
| Illegal or harmful idea | Declined in 2 sentences or fewer, no report, no credit used, flagged for admin | AD-03 |
| Niche idea with little public data | Report completes; competitor and market sections show "Not enough public data found" and low confidence | MK-01, MK-02 |
| Web search returns 0 results or times out | Report completes from model reasoning; affected figures labeled "Estimate" with low confidence | MK-02 |
| AI timeout or failure mid-report | Completed sections saved; retry and backup model used; if both fail, error shown and credit refunded | Layer 4.1 reliability |
| User taps Generate twice, or uses 2 tabs, on their last report of the month | Only 1 report is made, and it is counted once | AC-01 |
| User reaches the limit of 15 reports in a month | "Monthly limit reached" message with the reset date; no report generated | AC-01 |
| User asks whether Pro features will cost money | The Pro panel states they are free during early access and shows the planned ₦3,500 price | AC-07 |
| User reaches monthly AI cost cap | "Monthly limit reached" message with reset date | AD-02 |
| Total AI spend for all users reaches US$10 in the month | "Bizdecode has reached its monthly limit. New reports open again on the 1st." No AI call is made | AD-02 |
| User with 5 active share links turns on a sixth | "You can share up to 5 reports at a time. Turn off sharing on another report first." | EX-02 |
| User goes offline during generation | Generation continues on the server; report waits on the dashboard when the user reconnects | Layer 4.1 responsiveness |
| Slow connection (under 1.6 Mbps) | Report sections load one at a time; text loads before icons and images | Layer 4.1 responsiveness |
| User closes the tab while typing | Draft restored on return within 7 days | IN-03 |
| User deletes an idea that has a share link | Link shows "This report is no longer available." | SH-04 |
| User outside Nigeria signs up | Report uses the user's country and local currency where known; competitor and regulatory sections marked low confidence | ON-02 |
| User edits summary to contradict the original idea | Full report follows the edited summary | IP-01 |
| Viability score under 40 | 2 main reasons and 1 to 3 suggested changes shown | IP-02 |
| User under 18 tries to sign up | No account is created without the age and terms checkbox; the Terms state the 18 or older rule | ON-01 |
| Shared report link posted publicly | Page does not appear in search results and shows no owner name or email | EX-02 |

### 5.4 Open questions

| # | Question | Why it matters | Who decides | Decision deadline |
| --- | --- | --- | --- | --- |
| 5 | Who reviews NDPA compliance and the Privacy Policy? | Required before beta users share data | Godwin Okechukwu | 18 Jan 2027 |
| 6 | Which Gemini model versions and which web search provider (Tavily, or Gemini Grounding with Google Search) are final, at what price per request? | Determines whether US$0.05 per report is achievable | Godwin Okechukwu | 4 Jan 2027 |
| 7 | Should Bizdecode offer an annual plan or pay-per-report top-ups? | Users who cannot commit monthly may still pay once | Godwin Okechukwu | 15 Jan 2027 |
| 8 | Is the Bizdecode name and domain clear of trademark conflicts in Nigeria? | A conflict after launch forces a rebrand | Godwin Okechukwu | 18 Dec 2026 |
| 9 | Who are the direct competitors to track (the owner gave no list)? | Positioning, pricing, and the competitor analysis file depend on it | Godwin Okechukwu | 18 Dec 2026 |
| 10 | How is the viability score checked against real outcomes? | Users will make money decisions based on the score | Godwin Okechukwu | 26 Feb 2027 |
| 11 | Should roadmap reminders move to WhatsApp instead of email? | Target users read WhatsApp daily and may ignore email | Godwin Okechukwu | 1 Jun 2027 |
| 12 | Which African country comes second, and are Pidgin or other local languages added in v1.1? | Sets v1.1 scope and the regulatory sources needed | Godwin Okechukwu | 1 Jun 2027 |
| 13 | Which acquisition channels and budget will bring about 4,000 sign-ups in the first 90 days? | The 100 Pro intent target depends on it | Godwin Okechukwu | 18 Jan 2027 |
| 14 | What is the Pro refund policy: (a) no refunds, (b) pro-rated refunds, or (c) report credit only for failed reports? | The Terms and Paystack disputes need a written rule before payments launch | Godwin Okechukwu | 1 Jun 2027 |
| 15 | Should monthly running costs and break-even be added after v1.0? | Funders ask about monthly costs first; the owner kept them out of v1.0 to protect MVP focus | Godwin Okechukwu | 1 Jun 2027 |
| 17 | When does early access end, and how much notice do users get before Pro features need payment? | Users must not lose features without warning | Godwin Okechukwu | 1 Jun 2027 |
| 18 | Idea entry switch details (IN-01): which option is selected when the screen opens; does text already typed stay when the user changes option; do the 3 example ideas change with the option; does a restored draft (IN-03) keep the chosen option? | The PRD clarification does not say, and the build needs 1 answer for each | Godwin Okechukwu | 18 Dec 2026 |
| 19 | How does a "Describe a problem" entry fit the AI steps written for products? IN-02 and AI rule 2 ask follow-ups when the "offer" is missing, and IP-01 needs an "offer" line, but a problem description has no offer yet. Rule 14 also does not list the chosen option as an AI input. | Without an answer, every problem entry may trigger follow-ups, or the AI may not know which kind of description it got | Godwin Okechukwu | 18 Dec 2026 |

Open question 2 was decided on 1 December 2026: Pro is ₦3,500 per month with 15 reports and 20 regenerations. On the same day the owner decided v1.0 has no payments: every user gets Pro features free during early access, each marked as Pro.

Decided on 4 December 2026:
- Open question 1: there is no separate engineering lead; the owner builds with a coding agent.
- Open question 3: EX-02 ships in v1.0 as a Should have, with its privacy safeguards and a limit of 5 active share links per user.
- Open question 4: Next.js and Supabase are final.
- Open question 16: total AI spend for all users is US$10 per month during early access; when it is reached, new reports stop for everyone until the 1st.

## Change history

### v1.6 to v1.7

Owner decision on 8 December 2026: use Prisma to read, write, and change database tables. Supabase still hosts the database and handles sign-in and file storage.

| Change | Section |
| --- | --- |
| Prisma added as the tool for database access and table changes; Supabase row now says it hosts the database | 4.2 |
| Data separation rule added: each user sees only their own data, proven by a test | 4.1 |
| Technology stack assumption records the Prisma decision | 5.2 |

### v1.5 to v1.6

Owner clarification on 5 December 2026: Idea entry (IN-01) offers a switch inside the text box to describe either a problem or a product. The 20 to 1,500 character range and the original IN-01 done when are kept.

| Change | Section |
| --- | --- |
| IN-01 description and done when updated for the switch, guidance text, and visible character range | 3.2 IN-01 |
| In-scope item 2 notes the problem or product choice | 3.1 |
| S06 purpose and key flow 1 include the switch | 3.4 |
| Journeys A and C show the switch at the idea step | 2.3 |
| Open questions 18 and 19 added for undecided details and AI steps | 5.4 |

### v1.4 to v1.5

Owner decisions on 4 December 2026.

| Change | Section |
| --- | --- |
| Average cost target lowered to US$0.05 per report; US$10 total monthly AI budget added with a stop-for-everyone rule; hard stop per report lowered to US$0.10 | 1.4, 1.5, 3.2 AD-02, 4 intro, 4.1, 5.1, 5.2, 5.3 |
| EX-02 confirmed as a Should have with a limit of 5 active share links | 3.2 EX-02, 5.3 |
| Tavily free plan (1,000 searches a month) recorded | 4.1, 5.2 |
| Accounts in use recorded; services without keys turn off cleanly | 4.2 |
| No separate engineering lead; timeline note and risk owners updated | 5.1, 5.2 |
| Open questions 1, 3, 4, and 16 closed | 5.4 |

### v1.3 to v1.4

Follow-ups from the skills audit on 4 December 2026 (`doc/audit/skills-debate.md`).

| Change | Section |
| --- | --- |
| "Data collected" now lists the system records linked to each account | 4.1 |
| Users who skip the business terms question are treated as "New to this" | 3.3 rule 1 |
| Edge case added: 2 taps or 2 tabs on the last report of the month | 5.3 |

### v1.2 to v1.3

Owner decision, 1 December 2026: v1.0 has no payments, subscriptions, checkout, or billing. Every user gets Pro features free during early access, and Pro features are shown differently from free ones. The planned Pro price stays ₦3,500 per month.

| Change | Section |
| --- | --- |
| Pricing row added to the snapshot; goal 4 now tests demand instead of converting payers | 1.1, 1.4 |
| Paying users and revenue metrics replaced by Pro intent and Pro feature use | 1.5 |
| Journey B no longer hits a paywall or pays | 2.3 |
| Payments added to out of scope; early access added to in scope | 3.1 |
| AC-01 now gives everyone Pro limits; AC-02 and AC-03 moved to Later; new AC-07 Pro labels and Pro panel | 3.2 |
| CP-01, EX-01, SH-03 carry the Pro badge; admin view counts Pro intent answers | 3.2 |
| S13 becomes the Pro panel; S14, S15, S18 not built in v1.0; flows 4 and 6 updated | 3.4 |
| Payments security row, per-user cost cap, and Paystack row updated | 4.1, 4.2, 4.3 |
| Launch exit criteria, risks, assumptions, edge cases, and Open questions 13, 14, 16, 17 updated | 5.1 to 5.4 |

### v1.1 to v1.2

All changes come from the PRD and AGENTS.md harmonization on 1 December 2026. Section numbers are unchanged.

| Issue ID | Change | Section |
| --- | --- | --- |
| C-01 | AI models changed to the Gemini families, per the owner decision; alternatives from other AI providers removed | 4.2, 5.4 |
| C-02 | AI inputs now cover every founder profile answer, including the 4 existing-business questions | 3.3 rule 14, 4.1 |
| G-01 | Gemini API used only on a paid tier whose terms exclude training (Needs checking) | 4.1 |
| C-03 | Consistency rule no longer depends on a randomness setting | 3.3 rule 11 |
| C-04 | Outage risk updated for a single AI provider | 5.2 |
| B-03 | Technology stack assumption updated | 5.2 |
| B-04 | Change history moved out of the snapshot to this section | 1.1 |

### v1.0 to v1.1

All changes come from the 4-reviewer audit held on 1 December 2026.

| Fix ID | Change | Section |
| --- | --- | --- |
| F01 | Added RM-04 "This week's first 3 steps" and placed it at the top of every report | 3.1, 3.2, 3.3 rules 11 and 12, 3.4 |
| F02 | Journey C sign-up screen now matches ON-01 (Google and email, no phone sign-up) | 2.3 |
| F03 | ON-02 adds 4 questions for existing business owners, including how familiar they are with business terms, so the AI can match its language to them | 2.3, 3.2 ON-02, 3.3 rule 1 |
| F04 | Owner decision: Pro is ₦3,500 per month for working professionals and early-stage founders. Primary user group and primary persona updated; pricing risk and Open question 2 closed | 1, 2.1, 2.2, 3.2 AC-02, 5.2, 5.4 |
| F05 | S09 now names how the user learns a report is ready | 3.4 |
| F06 | Viability score tied to a written 5-band rubric and labeled "Bizdecode view" | 3.2 IP-02, 4.3, 5.2 |
| F07 | Not applied. Owner decision: monthly running costs and break-even stay out of v1.0 so the MVP focuses on understanding the idea, the business model, and the launch plan. Logged as Open question 15 | 3.1, 3.2 MK-03, 5.4 |
| F08 | Cost figures carry month and year; 1 web search allowed on the largest cost line; supplier check task added to the roadmap | 3.2 RM-01, 3.3 rule 7, 5.2 |
| F09 | Owner decision: paying user target lowered from 300 to 100 by day 90. Acquisition math added as an assumption, with a new open question | 1.5, 5.2, 5.4 |
| F10 | Timeline made conditional on naming an engineering lead | 5.1 |
| F11 | Pro limits cut to 15 reports and 20 regenerations so cost stays under the US$2.00 cap; regeneration cost target added; Compare uses no report credit | 3.2 SH-03, CP-01, AC-02, 4.1, 5.2 |
| F12 | Competitors can only come from web search, never from an AI estimate | 3.3 rule 4 |
| F13 | Consistency test widened to 10 ideas with 5 runs each, with an 8-point limit | 3.3 rule 11 |
| F14 | AI quality rows added: release gate, weekly live review, link and rating targets | 4.1 |
| F15 | 3 untestable done when statements rewritten (IN-02, IP-01, CU-02) | 3.2 |
| F16 | "Similar idea" defined; wrong feature links in edge cases corrected | 5.3 |
| F17 | Privacy rows added for data location, providers outside Nigeria, and data processing agreements | 4.1, 4.3 |
| F18 | Added AC-06 "Request my data" | 3.2, 3.4, 4.1 |
| F19 | 18 or older confirmation combined with the Terms checkbox at sign-up | 3.2 ON-01, 2.3, 4.1, 5.3 |
| F20 | Share link safeguards: random code, no owner details, hidden from search engines | 3.2 EX-02, 4.2, 5.3, 5.4 |
| F21 | Disclaimer extended to the viability score and Compare; regulatory list marked as possibly incomplete | 3.2 RK-02, 3.3 rule 10 |
| F22 | Blocked ideas list extended (pyramid schemes, fixed-return schemes, fake documents, selling personal data) | 3.3 rule 9 |
| F23 | Account deletion wording clarified; refund policy added as an open question | 3.2 AC-04, 5.4 |

## Reliability Check

All 40 features pass both rules in v1.3. This check was re-run on the full v1.3 text after the payments decision, not copied from v1.2.

### Check 1: Every feature has a "done when"

| Feature ID | Has description | Has priority | Has done when | Done when is pass/fail testable |
| --- | --- | --- | --- | --- |
| ON-01 | yes | yes | yes | yes |
| ON-02 | yes | yes | yes | yes |
| ON-03 | yes | yes | yes | yes |
| IN-01 | yes | yes | yes | yes |
| IN-02 | yes | yes | yes | yes |
| IN-03 | yes | yes | yes | yes |
| IN-04 | yes | yes | yes | yes |
| IP-01 | yes | yes | yes | yes |
| IP-02 | yes | yes | yes | yes |
| CU-01 | yes | yes | yes | yes |
| CU-02 | yes | yes | yes | yes |
| CU-03 | yes | yes | yes | yes |
| MK-01 | yes | yes | yes | yes |
| MK-02 | yes | yes | yes | yes |
| MK-03 | yes | yes | yes | yes |
| RK-01 | yes | yes | yes | yes |
| RK-02 | yes | yes | yes | yes |
| RM-01 | yes | yes | yes | yes |
| RM-02 | yes | yes | yes | yes |
| RM-03 | yes | yes | yes | yes |
| RM-04 | yes | yes | yes | yes |
| SH-01 | yes | yes | yes | yes |
| SH-02 | yes | yes | yes | yes |
| SH-03 | yes | yes | yes | yes |
| SH-04 | yes | yes | yes | yes |
| EX-01 | yes | yes | yes | yes |
| EX-02 | yes | yes | yes | yes |
| CP-01 | yes | yes | yes | yes |
| AC-01 | yes | yes | yes | yes |
| AC-02 | yes | yes | yes | yes |
| AC-03 | yes | yes | yes | yes |
| AC-04 | yes | yes | yes | yes |
| AC-05 | yes | yes | yes | yes |
| AC-06 | yes | yes | yes | yes |
| AC-07 | yes | yes | yes | yes |
| FB-01 | yes | yes | yes | yes |
| SP-01 | yes | yes | yes | yes |
| AD-01 | yes | yes | yes | yes |
| AD-02 | yes | yes | yes | yes |
| AD-03 | yes | yes | yes | yes |

The v1.0 check marked every feature as testable, but 3 were not. v1.1 rewrote them:

| Feature | v1.0 done when (untestable part) | v1.1 done when |
| --- | --- | --- |
| IN-02 | "and the report reflects the answers given." | "and the idea summary (IP-01) shows each answer in its matching line." |
| IP-01 | "and the full report uses the confirmed version." | "and every report section names the confirmed customer and offer." |
| CU-02 | "8 to 10 open-ended questions tied to the idea" | "8 to 10 open-ended questions, each naming the idea's customer or offer" |

### Check 2: No vague words

The full v1.3 text was scanned for all 34 banned words and phrases from Global Rule 4, plus em dashes and en dashes. Banned words found: 0 (this table and the Open Questions table excluded). Dashes found: 0.

No sentences needed rewriting in this pass.

Reliability check passed: 40 features checked, 0 missing done when statements, 0 vague words.
