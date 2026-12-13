# PhysicsWallah and the cheap tutor problem

*How a low-cost Indian exam-prep company used AI from 2023 to 2026, and what it could build next*

**Author:** Vinitkumar Prajapati · December 2026

## Files in this repository

- `Vinitkumar_Prajapati_PhysicsWallah_AI_Case_Study.pdf`: the full case study as a designed PDF, with charts
- `Vinitkumar_Prajapati_PhysicsWallah_Case_Study_Deck.pptx`: a magazine-style slide deck of the case study
- `README.md`: the case study in Markdown (this page)

## A note before you read

I chose PhysicsWallah because it doesn't fit the usual story about Indian edtech. Most of the sector shrank after 2022. PW kept growing, listed on the stock market in November 2025, and now tells investors that AI will help it reach Rs 9,000 to 10,000 crore of revenue by FY30.

Over the same period, OpenAI and Google started handing Indian students capable AI tutors for free. That is the question this study tries to answer: how does a company whose whole promise is a low price compete when the cheapest tutor costs nothing?

Sections 1 to 6 use public information only: PW's results, stock exchange filings and named press coverage, each listed with its date at the end. Section 7 is my own product proposal. PhysicsWallah has not built it, and the targets in it are my estimates, not company data.

## Where PW stands in December 2026

PW is profitable in its strongest quarters, still loses money in its weakest, and is growing more slowly than it did a year ago. Its fiscal year runs from April to March, so Q2 FY27 means July to September 2026. That is the newest quarter with results, reported on 4 November 2026.

| Measure | Latest figure | Period |
| --- | --- | --- |
| Revenue from operations | Rs 1,242 crore, up 18% | Q2 FY27 |
| Net profit | Rs 143.6 crore, about double a year earlier | Q2 FY27 |
| Online revenue | Rs 693.5 crore, up 26% | Q2 FY27 |
| Offline revenue | Rs 540.9 crore, up 9% | Q2 FY27 |
| Offline centres | 370 | 30 Sep 2026 |
| Full-year revenue | Rs 3,900 crore, up 35% | FY26 |
| Full-year net loss | Rs 24 crore (Rs 243 crore in FY25) | FY26 |
| Paid users | 5.34 million | FY26 |
| Daily active users | 4 million | Q1 FY27 |
| Share price | Rs 145.78 close (IPO price Rs 109) | 11 Dec 2026 |
| Market value | about Rs 42,349 crore | 11 Dec 2026 |
| Target for FY30 | Rs 9,000 to 10,000 crore revenue, EBITDA margin above 20% | Set 18 Nov 2026 |

Reported net profit for Q2 FY27 differs slightly by source: Inc42 gives Rs 143.6 crore, while other summaries give Rs 142 crore to Rs 161 crore depending on how minority interests are counted. Results for October to December 2026 should come out in early February 2027.

## 1. A YouTube channel that outgrew the edtech crash

Alakh Pandey started teaching physics on YouTube in 2016. In 2020 he and Prateek Maheshwari turned the channel into a company with its own app, selling full exam-prep courses for JEE, NEET and school boards at a fraction of what coaching institutes charged.

In June 2022 PW raised its first outside money, $100 million, at a valuation of over $1.1 billion, and opened its first offline centre, Vidyapeeth, in Kota. That was the same year India's edtech boom turned. Funding dried up, Byju's sank into debt and governance trouble, and Unacademy struggled to make money.

PW went the other way. It kept online batches cheap and added physical centres, betting that many families still wanted a classroom. Growth came quickly, and so did the bill. FY24 revenue was Rs 1,940.7 crore, but the net loss reached Rs 1,131.1 crore. Inc42 puts the loss at about Rs 376 crore once one-time costs are removed.

The road wasn't smooth. In March 2023 several teachers left and started a rival YouTube channel, criticising teaching at the Kota centre. In November 2023 PW laid off roughly 120 to 150 people for performance reasons. In September 2024 it raised $210 million at a $2.8 billion valuation, led by Hornbill Capital. FY25 revenue grew 49% to Rs 2,886.6 crore, and the loss fell to Rs 243.3 crore.

## 2. The AI timeline, 2023 to 2026

| Date | What happened | Why it mattered |
| --- | --- | --- |
| Dec 2023 | PW launches Alakh AI: AI Guru (a 24-hour tutor), Sahayak (practice, revision and study plans), NCERT Pitara (questions generated from NCERT books) and a doubt engine. | 1.5 million users in under two months, as reported on 1 Mar 2024. |
| 2024 to 2025 | PW's technology head says the tools run on OpenAI's GPT-4o with PW's own retrieval layer over about a million questions and 20,000 lecture videos. 85% of doubts are answered in real time; human experts used to take about 10 hours. | Doubt solving, PW's most labour-heavy service, becomes close to instant. |
| 4 Nov 2025 | OpenAI gives new users in India a free year of ChatGPT Go, normally Rs 399 a month. | A strong general tutor becomes free for PW's own audience. |
| 18 Nov 2025 | IPO raises Rs 3,480.7 crore at Rs 109 a share. The stock lists at Rs 145, up 33%. The issue was subscribed 1.92 times, retail only 1.06 times. | Rs 200.1 crore of the proceeds is set aside for servers and cloud. |
| Jan 2026 | Google adds free JEE practice tests with instant explanations to Gemini. A PW engineering leader says free AI has made basic learning content a commodity. | PW names the threat itself: students will pay for structure and accountability, not content alone. |
| 5 Feb 2026 | Q3 FY26: revenue Rs 1,082 crore, up 34%; profit Rs 102 crore. The AI line-up is now AI Guru, Ask AI, AI Grader, AI Mentor and AI Books. PW Talks, an AI spoken-English app, passes 1 million sign-ups. | AI is now part of every paid batch rather than a side product. |
| Feb to Mar 2026 | The share lock-in ends on 12 Feb. The stock falls to Rs 89 on 26 Feb and to a 52-week low of Rs 77.72 on 4 Mar. | Below the IPO price, about 45% under its peak. |
| May 2026 | FY26 results: revenue Rs 3,900 crore, loss Rs 24 crore. Over 100 million AI queries so far, 91% of code written with AI help, and AI voice bots handling 6,000 counselling calls a day at about 75% lower cost. | AI shows up in the cost base, not only in features. |
| Aug 2026 | Q1 FY27: revenue Rs 1,054 crore, up 24%; loss Rs 88 crore. A one-on-one AI tutor enters beta: in a pilot with 300+ students, PW reports 95% lesson-level accuracy, errors below 1% and about $0.20 per hour of voice tutoring. | A tutoring hour now costs cents. |
| 4 Nov 2026 | Q2 FY27: profit Rs 143.6 crore. AI streams live classes in 12 Indian languages. Employee and faculty numbers fall quarter on quarter for the first time. Tutor delivery cost is under Rs 20 an hour, about 4,000 students use it, and its price is expected at about twice the online batch average. | AI starts to change headcount and reach at the same time. |
| 18 Nov 2026 | Investor day: FY30 target of Rs 9,000 to 10,000 crore, with online at about two-thirds of revenue. The AI tutor, AI Tuto, is demonstrated with three learning modes, and 20 languages are planned. | The tutor becomes part of the long-term plan, with pricing still open. |
| Dec 2026 | Board approves stakes in College Vidya and TeamLease EdTech (1 Dec) and names Puneet Kala as CTO (8 Dec). The stock rises as much as 9% on 9 Dec and closes at Rs 145.78 on 11 Dec. | PW buys into online higher education and strengthens its tech leadership. |

One naming note: coverage of the Q2 FY27 call calls the tutor both "AI Tuto" and "Socrates". I use AI Tuto, the name on its public web page.

## 3. Growth is real, and it is slowing

Over three years the shape is clear. Revenue roughly doubled from Rs 1,940.7 crore in FY24 to Rs 3,900 crore in FY26, and the annual loss shrank from Rs 1,131.1 crore to Rs 24 crore. EBITDA in FY26 was Rs 549 crore, a 14% margin, up from 7% a year earlier.

| Quarter | Months | Net result |
| --- | --- | --- |
| Q2 FY26 | Jul to Sep 2025 | Profit Rs 69.7 crore |
| Q3 FY26 | Oct to Dec 2025 | Profit Rs 102.3 crore |
| Q4 FY26 | Jan to Mar 2026 | Not confirmed by my sources |
| Q1 FY27 | Apr to Jun 2026 | Loss Rs 88.3 crore |
| Q2 FY27 | Jul to Sep 2026 | Profit Rs 143.6 crore |

The quarters tell a less comfortable story. Year-on-year growth fell from 34% in Q3 FY26 to 24% in Q1 FY27 and 18% in Q2 FY27. PW blames a delayed NEET cycle: online NEET collections fell 7% and enrolments 13%, and government exam enrolments fell 24%. The business also swings with the exam calendar, so the April to June quarter tends to lose money.

Online is now the engine. In Q2 FY27 it grew 26% while offline grew 9%. The offline business still lost Rs 108 crore at the pre-Ind AS EBITDA level in the first half of FY27, and breakeven for the full year is described as an aim, not a promise. One more caution: other income, money earned outside the core business, was Rs 92 crore in Q2 FY27, about 40% of profit before tax.

## 4. Where AI has worked for PW

**It made the most expensive service cheap.** Answering doubts used to need subject experts and took about 10 hours. Now 85% are answered in real time, grounded in PW's own question bank and lectures rather than a general chatbot's memory.

**It lowered the cost of running the company.** AI voice bots take more than 6,000 counselling calls a day at about a quarter of the old cost. AI now helps write content, check quality, set test papers and grade written answers, and staff numbers fell quarter on quarter for the first time in Q2 FY27. EBITDA margin rose from 21.7% to 28% over the year to that quarter.

**It opened new languages without new teachers.** Live classes stream in 12 Indian languages through AI, which PW says adds reach without adding academic cost. Indian-language courses were 9 to 10% of first-half FY27 revenue, and vernacular enrolments grew 77%.

**It kept students on the app.** About 33 lakh students spent more than an hour a day on PW in FY26. Average daily users in the first nine months of FY26 stayed for over 106 minutes.

**It may have found a tutor price that works.** At under Rs 20 an hour, a one-on-one AI tutor costs a small fraction of a human tutor. If the reported 95% accuracy holds outside a pilot, PW can offer personal tutoring to students who could never pay for a human one.

## 5. Where AI hasn't helped, or has made things harder

**Free rivals arrived at PW's price point.** ChatGPT Go free for a year and free JEE tests in Gemini aim straight at PW's core student. PW's own engineering leader has said free AI turns basic content into a commodity. A low-price brand has less room when the competitor's price is zero.

**AI hasn't fixed the dependence on the exam calendar.** Growth slowed from 34% to 18% in three quarters, mainly because of NEET and government exam timing. Better tools can't make an exam come sooner.

**The heaviest part of the business is the part AI touches least.** Offline centres carry rent and teachers, grew only 9% in Q2 FY27, and are still loss-making. AI savings so far sit mostly on the online side.

**The tutor isn't a business yet.** About 4,000 students use AI Tuto, pricing is "unfinished", and management expects very limited revenue from it this year. Pricing it at about twice the online batch average could make it a niche product.

**Investors are not sure what they're paying for.** The stock fell from a post-listing high of Rs 161.99 to Rs 77.72 in under four months, then recovered to about Rs 146. With other income at about 40% of profit before tax, analysts such as MarketsMojo question how much of the profit comes from the core business.

**Teachers are the brand.** PW exists because students trusted Alakh Pandey and its faculty. Falling faculty numbers and AI-taught classes in new languages are efficient, but they put that trust at risk if students feel the teacher has been replaced. The founders seem aware of this. In the FY26 results they said: "AI is not a replacement for our teachers."

## 6. What a product manager can take from this

**Who PW serves.** Students preparing for JEE, NEET, government jobs and school exams, many of them price-sensitive and many learning in Hindi or another Indian language. Parents pay and want results. Teachers are both the product and the brand.

**The real problem.** Once a free chatbot can explain any physics question, explanation is no longer what students pay for. They pay for someone to tell them what to study next, to check they did it, and to show that their marks are moving. PW's own team says the same: structure, prioritisation and accountability.

**What PW has that a free chatbot doesn't.** A question bank of about a million items, about 20,000 lecture videos it can point into by timestamp, its own test series, 370 physical centres, and teachers students already trust. That combination is hard to copy.

Four lessons stand out to me.

1. AI paid off first as a cost tool, then as a feature. Doubt solving, counselling calls and content checks saved money before any AI product earned revenue. That is a sensible order for a low-price business.
2. Grounding beats raw model power. PW's low error rate comes from tying the model to its own content, not from the model alone. Proprietary content is the asset, and AI makes it work harder.
3. Language is the expansion lever. AI-streamed classes in 12 languages reach students that hiring more teachers never could at PW's prices.
4. Be careful about selling AI as a separate premium product. In my Duolingo case study, a premium AI tier slowed the habit loop and was later folded back into the main plan. Pricing AI Tuto at twice the batch average risks the same pattern. The safer path is to put AI inside the batch the student already pays for.

## 7. My proposal: Mock Debrief

This section is my own idea. PhysicsWallah has not built it, and every target below is my estimate.

**The problem.** PW students take many mock tests. After each one they get a score and worked solutions, and then deciding what to fix is up to them. A 17-year-old with 40 wrong answers and two weeks of backlog often doesn't know where to start. A free chatbot will explain each question, but it won't tell the student which three topics cost them the most marks, or check a week later whether they fixed them.

**The idea.** After every mock test, the student gets a 10-minute voice conversation with the AI tutor, in their own language. It names the three topics that cost the most marks, asks two or three quick questions to tell a careless slip from a real gap, and then builds a 7-day plan. The plan points to exact lecture timestamps and a short set of practice questions from PW's own bank. If a student skips two plans in a row, a human mentor or their centre gets a flag to call them.

**Why PW is the right company to build it.** Every piece already exists: the tests, the tagged question bank, AI Guru's ability to find the right minute in a lecture, AI Mentor, and centres with staff who know the students. Mock Debrief connects them around the one moment a student is most motivated to improve, right after a result.

**How it is packaged.** Free inside every paid batch, not sold separately. AI Tuto stays the premium option for open-ended tutoring. The debrief gives every paying student a reason to stay in the batch and a reason to renew.

**Does the cost work?** Using PW's reported delivery cost of under Rs 20 an hour, a 10-minute debrief costs under about Rs 3.50. Four mock tests a month comes to under Rs 14 a month per student. Against PW's FY26 average collection of Rs 4,104 per online user, about Rs 342 a month, that is roughly 4% of revenue per student, before the further cost drop PW expects. This is my own arithmetic from PW's published figures.

**The first test.** JEE batches in Hindi and English only, two online batches, six weeks. Half the students get Mock Debrief after each test; the other half get the current solutions page.

| Metric | Type | My target |
| --- | --- | --- |
| Score change on debriefed topics between mocks | Primary | 10% better than control |
| Students still active in the batch at week 8 | Primary | 3 percentage points higher |
| Renewal into the next batch or year | Secondary | 2 percentage points higher |
| Students who finish at least half their 7-day plan | Secondary | 40% or more |
| Wrong explanations in a human-checked sample | Guardrail | Below 1%, PW's own reported bar |
| AI cost per student per month | Guardrail | Under Rs 15 |
| Live class attendance | Guardrail | No drop against control |
| Mentor flags answered within 48 hours | Guardrail | 90% or more |

**What could go wrong.** The diagnosis could be wrong, so the plan should use only the topic tags on questions the student actually missed, and say why it picked each topic. Mentors could be flooded with flags, so flags should be capped per mentor each week. Students could skip the voice part, so the plan should also work as a text summary. And costs could rise with heavy use, so debriefs stay at one per mock test.

**If the test works.** Extend to NEET, then to the other Indian languages AI already streams in, then to offline centres, where a mentor can go through the debrief with the student in person.

## Sources

All figures are as of 13 December 2026. Rupee figures are as reported. Where sources differ, the text says so.

- Inc42, PhysicsWallah returns to the black in Q2, 4 Nov 2026: https://inc42.com/buzz/physicswallah-returns-to-the-black-in-q2-posts-a-profit-of-%E2%82%B9143-6-cr/
- MarketsMojo, Q2 FY27 result analysis, 5 Nov 2026: https://www.marketsmojo.com/news/result-analysis/physicswallah-q2-fy27-profitability-surge-masks-underlying-concerns-4252843
- Investing.com (GuruFocus), Q2 FY27 earnings call highlights, 6 Nov 2026: https://ca.investing.com/news/company-news/physicswallah-ltd-nsepwl-q2-2027-earnings-call-highlights-record-revenue-positive-pat--4940729
- Multibagg, AI Tuto pricing from the Q2 FY27 call, 9 Nov 2026: https://www.multibagg.ai/market-pulse/articles/physics-wallah-ai-tuto-pricing-concall-cmw8xjpxh004l2mph9zkbwodt
- YourStory, PhysicsWallah targets over Rs 9,000 crore revenue by FY30, Nov 2026: https://yourstory.com/2026/11/physicswallah-targets-over-rs-9000-cr-revenue-by-fy30
- Univest, shares near 52-week high, College Vidya and TeamLease EdTech, 9 Dec 2026: https://univest.in/blogs/physicswallah-shares-surge-8-percent-near-52-week-high-college-vidya-teamlease-edtech-fy30-targets-december-9-2026
- Upstox, why the stock rallied on 9 December, 9 Dec 2026: https://upstox.com/news/market-news/stocks/physics-wallah-share-price-why-did-the-ed-tech-stock-rally-over-9-on-december-9/article-204738/
- Angel One, CTO appointment, 9 Dec 2026: https://www.angelone.in/news/stocks/physicswallah-share-price-surges-over-7-allots-shares-grants-esops-and-appoints-puneet-kala-to-senior-management
- Tapetide, closing price and market value, 11 Dec 2026: https://tapetide.com/stocks/PWL
- YourStory, Q1 FY27 results, Aug 2026: https://yourstory.com/2026/08/physicswallah-q1-fy27-revenue-jumps-24-1054-crore-amid-88-crore-net-loss
- Medianama, personal AI tutoring plans, 21 Aug 2026: https://www.medianama.com/2026/08/223-physicswallah-personal-ai-tutoring-services/
- YourStory, FY26 results and AI focus, May 2026: https://yourstory.com/2026/05/physicswallah-fy26-revenue-rises-rs-3900-cr-ai-offline-profitability-focus
- Free Press Journal, shares slip below IPO price, 26 Feb 2026: https://www.freepressjournal.in/business/physicswallah-shares-slip-to-89-stock-down-45-from-high-below-109-ipo-price
- Inc42, Q3 FY26 results, 5 Feb 2026: https://inc42.com/buzz/physicswallah-q3-profit-zooms-33-yoy-to-%e2%82%b9102-cr/
- Digit, Gemini's free JEE prep, 31 Jan 2026: https://www.digit.in/features/general/google-geminis-free-exam-prep-for-jee-and-sat-is-here-and-indias-edtech-industry-cannot-ignore-it.html
- Gulf News, free year of ChatGPT Go in India, 28 Oct 2025: https://gulfnews.com/technology/companies/ai-at-no-charge-openai-hands-india-a-free-year-of-chatgpt-go-1.500323805
- Business Standard, IPO listing at a 33% premium, 18 Nov 2025: https://www.business-standard.com/amp/markets/news/bumper-debut-physicswallah-lists-at-33-premium-beats-gmp-forecasts-125111800212_1.html
- Inc42, Can PhysicsWallah break the Indian edtech jinx, 2025: https://inc42.com/features/can-physicswallah-break-the-indian-edtech-jinx-with-a-blockbuster-ipo
- Analytics India Magazine, how PW uses GPT-4o, updated 24 Dec 2025: https://analyticsindiamag.com/ai-features/how-physicswallah-is-leveraging-openais-gpt-4o-to-make-education-accessible-to-millions-in-india
- Business Today, Alakh AI reaches 1.5 million users, 1 Mar 2024: https://www.businesstoday.in/technology/news/story/physics-wallahs-alakh-ai-records-15-million-users-in-less-than-2-months-419711-2024-03-01
- Wikipedia, Physics Wallah (company history), read Dec 2026: https://en.wikipedia.org/wiki/Physics_Wallah

> PhysicsWallah, Alakh AI and AI Tuto belong to Physicswallah Limited. This is an independent study of public information and is not affiliated with or endorsed by the company.
