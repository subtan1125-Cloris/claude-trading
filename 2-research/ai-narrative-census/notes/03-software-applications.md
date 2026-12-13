# AI narrative census — cluster 03: software and applications

Research date: 13 Dec 2026. Roughly 50 searches and page fetches.

**Conventions**
- [OPENED] = page opened and the fact seen; [SNIPPET] = search-result text only; [DERIVED] = my arithmetic; UNVERIFIED = weak or single secondary source; [BACKGROUND, UNVERIFIED] = from the model's background knowledge of pre-2026 events, not checked in this session.
- **Price data are for the close of Friday 11 Dec 2026.** Neither data site prints a date. The date is inferred: StockAnalysis and Finviz show identical prices, and a Morningstar quote gives Accenture at $238.93 "as of December 11, 2026" [SNIPPET], the same price both sites show.
- In every price table: price, market cap, trailing P/E and YTD come from the StockAnalysis comparison page named under the table [OPENED]; forward P/E and the 3-month change come from the Finviz screener [OPENED]. The StockAnalysis YTD column sits under a table labelled "Average Return" (same caveat as in the earlier notes). Finviz's "Perf YTD" matches it to within 0.6 points for all 20 tickers checked, but the two sites may share a data vendor.
- The software names fell further in the week of 7–11 Dec. The 7 Dec figures in `munger-surfing-companies/notes/methods-and-ai-wave.md` (CRM −32%, NOW −46%) are now CRM −37%, NOW −51%.

**One-paragraph map of the cluster**
The market split software in 2026 by how a company charges and what it owns. Seat-priced application vendors (Intuit, ServiceNow, Adobe, Salesforce, HubSpot, monday.com) lost 37–58% and trade on 7–16 times forward earnings while still growing revenue 9–20%. Consumption-priced data platforms (Snowflake) and security vendors (Palo Alto, Okta, Fortinet, CrowdStrike) gained 20–140% on 44–170 times forward earnings. The fear spread in February to information services, brokers, insurance brokers and freight, most of which have since recovered; it did not recover for Gartner, Thomson Reuters, Figma, Reddit or The Trade Desk. In nearly every seat-priced name the evidence so far is slower growth and guidance cuts, not shrinking revenue.

---

## 1. "AI replaces application software" (the "SaaSpocalypse")

### Takeaway
Label: "SaaSpocalypse", "AI disruption", "seat compression". Members: INTU, NOW, ADBE, CRM, WDAY, TEAM, HUBS, MNDY, ADSK (DOCU is the exception, +20%). The trigger chain is verified: Claude Cowork launched 12 Jan 2026, eleven plugins followed on 30 Jan, and the index fell 4% four days later. The second leg came in the fourth quarter, on results: ServiceNow −27% in a day (29 Oct), Intuit −11% (20 Nov), Salesforce −11% after hours (2 Dec), Adobe guiding recurring revenue to about 3% growth (9 Dec). Filings prove deceleration and guidance below consensus. They do not yet show falling revenue at any of the large names.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | Last 3 months |
|---|---|---|---|---|---|---|
| INTU | $277.49 | $73.11B | 15.80 | 10.73 | −57.52% | −18.18% |
| HUBS | $167.28 | $8.17B | 40.87 | 10.01 | −58.32% | −33.25% |
| MNDY | $63.41 | $2.68B | 20.97 | 8.45 | −57.03% | −34.02% |
| NOW | $75.55 | $78.41B | 54.34 | 15.73 | −50.68% | −46.93% |
| ADBE | $207.89 | $80.91B | 11.38 | 6.81 | −40.60% | −21.73% |
| CRM | $164.55 | $130.98B | 14.77 | 10.18 | −37.46% | −36.57% |
| TEAM | $122.23 | $30.78B | 356.52 | 18.23 | −24.61% | −36.59% |
| WDAY | $163.99 | $39.03B | 33.48 | 12.50 | −23.65% | −15.56% |
| ADSK | $229.44 | $47.72B | 26.11 | 16.17 | −22.49% | +0.22% |
| DOCU | $81.94 | $15.18B | 45.23 | 15.79 | +19.80% | +17.46% |

- [OPENED] — [StockAnalysis comparison](https://stockanalysis.com/stocks/compare/crm-vs-adbe-vs-now-vs-intu-vs-wday-vs-team-vs-hubs-vs-mndy-vs-docu-vs-adsk/); [Finviz valuation view](https://finviz.com/screener.ashx?v=121&t=CRM,ADBE,NOW,INTU,WDAY,TEAM,HUBS,MNDY,DOCU,ADSK,PANW,OKTA,FTNT,CRWD,ZS,NET,SNOW,MDB,DDOG,PLTR,GTLB,FROG); [Finviz performance view](https://finviz.com/screener.ashx?v=141&t=PANW,OKTA,FTNT,CRWD,ZS,NET,CRM,ADBE,NOW,INTU,WDAY,TEAM,HUBS,MNDY,DOCU,ADSK,SNOW,MDB,DDOG,PLTR)
- Six-month change (Finviz): TEAM +38.08%, WDAY +25.37%, DOCU +81.97%, ADSK +15.63%, CRM −0.81%, ADBE +1.90%, INTU +0.27%, HUBS −11.01%, MNDY −18.25%, NOW −26.04%. [OPENED] Set against the three-month column, this says most names rallied from mid-year and gave the gain back in the fourth quarter (my reading; Salesforce's June low is cited below).
- Other multiples quoted in the press: Salesforce 11 times forward earnings at the 9 Dec close against a five-year average of 27 and a December 2024 peak of 34; ServiceNow 19 times against a five-year average of 51, with a five-year low set on 7 Dec; Adobe 7.3 times. [OPENED] — [Yahoo Finance/TIKR, 11 Dec 2026](https://finance.yahoo.com/markets/stocks/articles/adobe-poster-child-ai-disruption-143650018.html); [Yahoo Finance/TIKR, 11 Dec 2026](https://finance.yahoo.com/markets/stocks/articles/tired-every-ceo-trumpeting-ai-141737109.html)

**Trigger events, in order**
- 12 Jan 2026: Anthropic launched Claude Cowork, "an agent designed for professional work." 30 Jan: eleven open-source plugins (sales, legal review and others). Four days later the S&P Software & Services index fell 4%, erasing more than $285 billion; JPMorgan's software index fell 7%; LegalZoom fell nearly 20% and Thomson Reuters 16%. The index lost 25% between 12 Jan and 23 Feb. "SaaSpocalypse" was coined by Jeffrey Favuzza of Jefferies. [OPENED] — [The Batch, deeplearning.ai, 27 Feb 2026](https://www.deeplearning.ai/the-batch/claude-cowork-plugins-trigger-a-saas-stock-selloff-but-partnerships-lead-to-slight-rebound). This confirms the 12 Jan launch date that the earlier notes held on snippets only; the selloff itself dates from the plugins, about 3 Feb [DERIVED].
- 24 Feb 2026: Anthropic announced Cowork plugins that connect to Docusign, FactSet, Gmail, Intuit and Salesforce "instead of bypassing their applications"; software shares rose without recovering the losses. [OPENED] — [The Batch](https://www.deeplearning.ai/the-batch/claude-cowork-plugins-trigger-a-saas-stock-selloff-but-partnerships-lead-to-slight-rebound)
- By 13 Feb 2026 (year to date): Atlassian −47%, Intuit −40%, Workday down about a third, Salesforce −30%, Adobe −25%; the software index had lost about $2 trillion since its October 2025 peak, half of it in two weeks. [OPENED] — [Reuters via Yahoo Finance, 13 Feb 2026](https://finance.yahoo.com/news/software-real-estate-u-sectors-154417223.html)
- 25 Aug 2026: Intuit fell about 11% after hours on fiscal 2027 adjusted EPS guidance of $22.88–$23.12 against a consensus of $27.30; causes named were Mailchimp, a declining Desktop base and TurboTax changes that accept lower revenue per customer up front. [SNIPPET] — [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/intuit-shares-plunge-cautious-fiscal-104320782.html); [Investing.com](https://uk.investing.com/news/earnings/intuit-issues-conservative-fullyear-guidance-amid-strategy-shift-4846688)
- 28–29 Oct 2026, ServiceNow: revenue $4.11 billion, up more than 20%, in line with the $4.10 billion consensus; adjusted EPS $1.00 against $1.02; full-year subscription revenue outlook nudged up to $15.78–$15.79 billion; net new AI contract value up 65%. "Shares fell 27% on Thursday, their worst day on record." Citi's Tyler Radke: "I think you got to wait until next year to really see that inflection." [OPENED] — [CNBC, 29 Oct 2026](https://www.cnbc.com/2026/10/29/servicenow-now-earnings-q3-2026.html)
- ServiceNow detail: subscription revenue about $3.99 billion, up 20.5% in constant currency; contracted revenue for the next twelve months guided to grow 18.5% next quarter against 21%; non-GAAP subscription gross margin 80.0% against 83.0% a year earlier; management cited AI investment and "changes in the business model". [SNIPPET] — [INDmoney](https://www.indmoney.com/blog/us-stocks/servicenow-stock-fall-q3-earnings-outlook); [StockStory](https://stockstory.org/us/stocks/nyse/now/news/earnings-call/now-q3-deep-dive-margin-compression-and-ai-investments-weigh-on-market-sentiment). Third-quarter subscription growth of 21% was "helped by its Armis acquisition". [OPENED] — [Yahoo Finance/TIKR](https://finance.yahoo.com/markets/stocks/articles/tired-every-ceo-trumpeting-ai-141737109.html)
- 19–20 Nov 2026, Intuit (quarter ended 31 Oct): revenue $4.35 billion, up 12%; adjusted EPS $2.91, up 56%; QuickBooks Online Accounting up 19%; Credit Karma $708 million, up 9%; TurboTax up 1%. Fiscal 2027 revenue guidance cut to $23.08–$23.37 billion (8–9% growth) from $23.28–$23.51 billion (9–10%); EPS guidance kept. Mailchimp (revenue $313 million, down 1%) to be sold to Bending Spoons for about $3.68 billion, closing early 2027. Shares fell more than 11% in premarket trading on Friday 20 Nov. Mizuho attributed the caution partly to "a faster-than-expected shift toward AI-powered consumer discovery tools" hitting Credit Karma. [OPENED] — [Yahoo Finance, 20 Nov 2026](https://finance.yahoo.com/markets/stocks/articles/intuit-shares-fall-11-company-103434995.html)
- 2 Dec 2026, Salesforce (quarter ended 31 Oct): revenue $11.63 billion, up 13% (about 9% excluding Informatica, which added $470 million); current remaining performance obligation $33.6 billion, up 14%; free cash flow $1.5 billion, down 33%. Fourth-quarter revenue guided to $12.14–$12.29 billion against a $12.34 billion consensus; cRPO growth guided to about 9%. No Agentforce ARR figure; the company reported 7.2 billion "Agentic Work Units" instead. Benioff described "a simpler, more flexible way to pay for that agentic work". Shares fell about 11% in extended trading from a $192.37 close. [OPENED] — [Admirals, 3 Dec 2026](https://admiralmarkets.com/analytics/traders-blog/salesforce-stock-falls-snowflake-mongodb-earnings)
- On 3 Dec Salesforce fell as much as 10% and closed down 4.9% at $182.88. [OPENED] — [Yahoo Finance/TIKR](https://finance.yahoo.com/markets/stocks/articles/tired-every-ceo-trumpeting-ai-141737109.html). From the 2 Dec close to the 11 Dec close the fall is 14.5% [DERIVED].
- 9 Dec 2026, Adobe: fourth-quarter revenue $6.87 billion, up 11%; fiscal 2026 revenue $26.64 billion, up 12%. Fiscal 2027 revenue guided to $27.9–$28.1 billion including an extra week worth about $520 million; ending ARR to grow about 3%; Creativity subscription revenue ($11.89 billion) roughly flat. Shares fell 2% the next day and are down about 60% over two years; seven of the last nine reports were followed by a selloff. CNBC's Oliver Renick: "It's been the poster child of AI disruption". [OPENED] — [Yahoo Finance/TIKR, 11 Dec 2026](https://finance.yahoo.com/markets/stocks/articles/adobe-poster-child-ai-disruption-143650018.html)
- HubSpot, third quarter 2026: revenue up 17% in constant currency; net revenue retention 101%, down about a point on the quarter, with full-year retention now expected down about two points; shares −4.32% on the day. monday.com: revenue $377.5 million, up 19%; net dollar retention 108%; fourth-quarter guidance of $381 million was 1.2% below estimates. [SNIPPET] — [Motley Fool transcript, 5 Nov 2026](https://www.fool.com/earnings/call-transcripts/2026/11/05/hubspot-hubs-q3-2026-earnings-call-transcript/); [monday.com release](https://ir.monday.com/news-and-events/news-releases/news-details/2026/monday-com-Announces-Third-Quarter-2026-Results-new/default.aspx); [FourWeekMBA](https://fourweekmba.com/ai-hubspot-monday-com-halved-in-2026-while-growing-17-19/)
- Workday, fiscal third quarter: subscription revenue $2.532 billion, up 13%; gross revenue retention 97%; shares fell after hours on a cautious near-term outlook. [SNIPPET, UNVERIFIED: the search mixed two fiscal years] — [Investing.com transcript](https://ca.investing.com/news/stock-market-news/earnings-call-transcript-workday-tops-q3-2026-estimates-but-shares-fall-93CH-4979486)

**Buybacks, disposals, take-privates**
- Salesforce completed a $25 billion accelerated repurchase that retired 133 million shares (14% of the count), funded by $25 billion of notes sold in March 2026. [OPENED] — [Admirals](https://admiralmarkets.com/analytics/traders-blog/salesforce-stock-falls-snowflake-mongodb-earnings); [Yahoo Finance/TIKR](https://finance.yahoo.com/markets/stocks/articles/tired-every-ceo-trumpeting-ai-141737109.html)
- Intuit repurchased $1.5 billion in the quarter, has $6.4 billion authorised, and plans to use the Mailchimp proceeds for buybacks. [OPENED] — [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/intuit-shares-fall-11-company-103434995.html)
- Software buyouts were about $50 billion in the first five months of 2026 against $88 billion a year earlier; Thoma Bravo closed its $12.3 billion Dayforce purchase on 4 Feb 2026. [SNIPPET, UNVERIFIED] — [Private Equity Wire](https://www.privateequitywire.co.uk/software-buyout-market-slumps-to-post-pandemic-low-as-ai-disruption-weighs-on-valuations/); [Peak Technology Partners](https://www.peak-tech.com/perspectives/the-february-selloff-was-a-gift/)

**Proven by filings versus fear or forecast**
- Proven: guidance below consensus at Intuit (twice), Salesforce and Adobe; growth slowing to about 9% organic at Salesforce and about 3% ARR growth at Adobe; margin compression at ServiceNow; retention slipping at HubSpot (101%); Salesforce free cash flow down 33% in the quarter.
- Not proven: falling revenue or seat counts. Every large name still reports growth (Adobe +11%, Salesforce +13%, ServiceNow +20%, Intuit +12%, HubSpot +17%, monday.com +19%, Workday subscriptions +13%). No company in this set disclosed a seat count, and no opened source quantified seat losses.

**Checkpoints**
- ServiceNow fourth-quarter results: "late January" 2027 (estimated, per press). Salesforce fourth quarter and fiscal 2028 guidance: "late February" 2027 (estimated, per press); the article's marker is revenue guidance at or above $50.6 billion with organic growth near 9%. [OPENED] — [Yahoo Finance/TIKR](https://finance.yahoo.com/markets/stocks/articles/tired-every-ceo-trumpeting-ai-141737109.html)
- Mailchimp sale closes early 2027 (company statement). [OPENED]
- By usual cadence, not confirmed (my estimates): Atlassian and HubSpot early February 2027; monday.com mid-February; Intuit and Workday late February; Adobe mid-March and mid-June; Salesforce late May; second-quarter season late July 2027.

### Inferences
- **Bear chain.** Agents do the task a seat used to do → customers need fewer seats or negotiate price → vendors move to usage pricing that is lower-margin and less predictable → growth and margins fall together → the multiple moves from growth to value. Each link except the first now has a data point: Salesforce's "Agentic Work Units", ServiceNow's 3-point gross-margin drop tied to "changes in the business model", Intuit's lower up-front TurboTax price, Adobe's 3% ARR guide.
- **Bull chain.** See concept 2.
- **Price recognition.** At 7–16 times forward earnings the market prices these as no-growth or shrinking businesses. On company guidance Salesforce is at about 9.5 times fiscal 2027 EPS ($17.32 midpoint) and Intuit about 12 times ($23.00 midpoint) [DERIVED]. Recognition of the bear story is close to complete for Adobe and Salesforce; ServiceNow's trailing multiple (54) shows it is less complete there.
- **The second leg was about results, not launches.** The February fall followed a product release; the October–December fall followed company numbers. That is the shift from fear to partial evidence.
- **Falsifiers.** The bear story fails if, by mid-2027, Salesforce guides fiscal 2028 organic growth at or above 9%, ServiceNow's cRPO growth re-accelerates above 20% with gross margin stable, or Adobe raises its ARR guide. The bull story fails if any of the large names reports a year-on-year revenue decline or net revenue retention below 100%.
- **Prior episodes.** 30 May 2024: Salesforce fell about 20% in a day on guidance amid "AI is crowding out software budgets"; it reached a record by December 2024 [BACKGROUND, UNVERIFIED; the December 2024 peak multiple of 34 is OPENED above]. December 2024: Satya Nadella's remark that business applications could "collapse" in the agent era seeded the "SaaS is dead" phrase [BACKGROUND, UNVERIFIED]. 2022: software fell on rates, not disruption [BACKGROUND, UNVERIFIED]. Within 2026 the story already disappointed its bears twice (the 24 Feb connector rebound; the June-to-September rally) before the fourth-quarter results revived it.

### Gaps
- No seat-count or seat-churn figure was found for any company.
- Atlassian's latest quarter and stock reaction were not found; the only figure (revenue +32% to $1.8 billion, retention above 120%) is from spring 2026 [SNIPPET].
- Autodesk's results and the reason for DocuSign's +82% six-month rise were not researched.
- No activist stake in any of these names was found; the take-private figures are snippet-only.
- The Salesforce and Adobe figures come from press summaries, not the releases themselves. The Spokesman-Review (Dec 3) and Archyde (Dec 12) pages returned 403.
- IGV's current YTD was not re-fetched; a snippet says the S&P Software & Services index was "down nearly 20% in 2026" at an unstated mid-year date.

---

## 2. Counter-narrative: "incumbents absorb AI; mispriced, not broken"

### Takeaway
Label: "mispriced, not broken", "AI-native SaaS". Same tickers as concept 1, direction bullish. The supporting facts are the systems-of-record argument, the 24 Feb decision by Anthropic to connect to incumbents, and valuations at multi-year lows. The weak point is size: disclosed AI revenue is 2–3% of sales at Salesforce and Adobe, and Salesforce stopped disclosing it in December.

### Cited Findings
- AI revenue disclosed: Salesforce's Agentforce ARR passed $1.5 billion at 31 Jul 2026 after the definition was widened to include Slackbot and Headless 360, about 3% of the $46.3 billion of revenue expected this fiscal year; the figure was omitted on 2 Dec. Adobe's "AI-first" revenue more than tripled to over $450 million in fiscal 2026 (under 2% of revenue) and is guided above $850 million for fiscal 2027. ServiceNow raised its 2026 AI contract value target to $1.7 billion in October. [OPENED] — [Yahoo Finance/TIKR, 11 Dec 2026](https://finance.yahoo.com/markets/stocks/articles/tired-every-ceo-trumpeting-ai-141737109.html); [Yahoo Finance/TIKR](https://finance.yahoo.com/markets/stocks/articles/adobe-poster-child-ai-disruption-143650018.html)
- August 2026: Agentforce ARR above $1.5 billion, up over 240%; Agentforce plus Data 360 ARR nearly $3.9 billion. [SNIPPET] — [FourWeekMBA](https://fourweekmba.com/ai-salesforce-skips-agentforce-arr-work-units-hit-7-2b-in-q3/)
- Bull voices: The Batch (27 Feb 2026): "SaaS isn't dying, it's becoming AI-native." [OPENED] — [deeplearning.ai](https://www.deeplearning.ai/the-batch/claude-cowork-plugins-trigger-a-saas-stock-selloff-but-partnerships-lead-to-slight-rebound). Jefferies' Brent Thill called the concerns overblown (February). [SNIPPET] Wells Fargo kept ServiceNow at Overweight with a $175 target on 9 Dec. [SNIPPET] — [TIKR](https://www.tikr.com/blog/servicenow-has-lost-54-in-a-year-wells-fargo-still-sees-175?tlnk=yf-261211-xvfv6j9r). Interactive Brokers' Steve Sosnick (1 Oct): "A lot of institutions feel they're underinvested in software." [OPENED] — [Reuters via The Star](https://www.thestar.com.my/tech/tech-news/2026/10/02/accenture039s-forecast-eases-ai-disruption-fears-lifts-battered-it-services-stocks). Dan Ives' "mispriced, not broken" is carried over from the earlier notes [SNIPPET].
- Bear voices: Jason Lemkin (20VC, 10 Dec 2026): "I'm tired of every CEO at a struggling old software company. Trumpeting their AI revenue." His test: "Show me the growth." [OPENED] — [Yahoo Finance/TIKR](https://finance.yahoo.com/markets/stocks/articles/tired-every-ceo-trumpeting-ai-141737109.html). Bernstein said Salesforce's outlook would weigh on SaaS broadly (3 Dec). [SNIPPET] — [Spokesman-Review](https://www.spokesman.com/stories/2026/dec/03/salesforce-tumbles-on-gloomy-outlook-drags-down-so/)
- Free cash flow: Salesforce's grew from $5.3 billion (fiscal 2022) to $14.4 billion (fiscal 2026). [OPENED] — [Yahoo Finance/TIKR](https://finance.yahoo.com/markets/stocks/articles/tired-every-ceo-trumpeting-ai-141737109.html)

### Inferences
- **Bull chain.** Agents need governed data, permissions and audit trails → those sit in the system of record → the model labs integrate with incumbents (24 Feb) → incumbents charge for agent work on top of seats → revenue per customer holds while buybacks at 10 times earnings shrink the share count.
- **What would prove it.** AI revenue large enough to move the total. At 2–3% of sales it cannot offset a few points of seat-growth slowdown. Salesforce withdrawing the metric two quarters after widening its definition reads as weakness, whatever the stated reason.
- **Falsifier.** Two more quarters in which AI contract value grows faster than 50% while total growth keeps slowing would show that AI revenue is substitution inside the installed base, not addition.
- The cheapest names are buying back stock with debt (Salesforce's $25 billion). If the bear story is right, this is a leveraged bet on a shrinking business; if wrong, it is the main source of per-share upside. Either way it raises the stakes of the fiscal 2028 guidance.

### Gaps
- Now Assist ACV as a separate figure, Workday and HubSpot AI revenue were not found.
- Thill's and Ives' statements were not opened.
- No customer-level evidence (renewal sizes, seat counts) either way.

---

## 3. Cybersecurity as an AI beneficiary

### Takeaway
Label: "securing the AI era", "cyber mega-theme". Members: PANW, OKTA, FTNT, CRWD, ZS, NET (also S, TENB, SAIL). The YTD figures are verified on two data sites: PANW +139%, OKTA +126%, FTNT +118%, CRWD +97%, NET +57%, ZS +15%. The same group was sold as an AI loser on 20 Feb (Claude Code Security), bottomed on 10 Apr when Anthropic restricted its Mythos model, and then more than doubled. Valuations are the highest in the cluster, and four of the six fell 13–19% in the week of 7–11 Dec.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | Last 3 months | Last week |
|---|---|---|---|---|---|---|---|
| PANW | $439.82 | $361.09B | 778.19 | 89.47 | +138.77% | +17.62% | −5.74% |
| OKTA | $195.50 | $34.21B | 95.22 | 44.22 | +126.09% | +4.85% | −14.41% |
| FTNT | $173.11 | $127.19B | 56.55 | 44.50 | +118.00% | +1.72% | −2.88% |
| CRWD | $231.40 | $238.48B | 2,437.12 | 140.62 | +97.46% | −1.69% | −13.43% |
| NET | $309.43 | $110.90B | n/a | 167.46 | +56.95% | −6.34% | −19.42% |
| ZS | $257.98 | $42.34B | n/a | 45.48 | +14.70% | +34.55% | −13.12% |

- [OPENED] — [StockAnalysis comparison](https://stockanalysis.com/stocks/compare/panw-vs-okta-vs-ftnt-vs-crwd-vs-zs-vs-net/); Finviz views as in concept 1. StockAnalysis and Finviz give identical YTD figures for all six.

**Dated evidence**
- 20 Feb 2026: "After Claude Code Security launched on February 20, security software shares sold off." [OPENED] — [The Batch](https://www.deeplearning.ai/the-batch/claude-cowork-plugins-trigger-a-saas-stock-selloff-but-partnerships-lead-to-slight-rebound). CrowdStrike was −12% year to date on 13 Feb. [OPENED] — [Reuters via Yahoo Finance](https://finance.yahoo.com/news/software-real-estate-u-sectors-154417223.html)
- 10 Apr 2026: a Goldman Sachs cybersecurity basket hit its low "after Anthropic restricted the release of its Mythos AI model" over concerns it could power cyberattacks, and had "more than doubled" by late September. CrowdStrike, Palo Alto and Fortinet each gained more than 130% from 10 Apr, placing them in the S&P 500's top ten over that span. CrowdStrike's August forecast sent it up more than 20% in a day, its largest gain since 2019. Forward multiples in late September: CrowdStrike above 170, Palo Alto 91, Fortinet 48. Bernstein's Peter Weed cut Palo Alto, Okta and SentinelOne on 17 Sep: "Cybersecurity may have gotten over its skis"; growth may be limited by customers' headcount. Bank of America's Tal Liani: "the market is increasingly pricing in a step-function increase in cyber risk". CrowdStrike's George Kurtz: "securing it is the largest market opportunity in our history". [OPENED] — [Bloomberg via Insurance Journal, 25 Sep 2026](https://www.insurancejournal.com/news/national/2026/09/25/886798.htm)
- Fortinet fell about 25% overnight after third-quarter results (from $174.08 to $131.42) despite a beat and raised outlook. [SNIPPET, UNVERIFIED] It is back at $173.11, up 35.14% in the last month. [OPENED, Finviz]
- 2 Dec 2026: an NSA directive on post-quantum encryption; on 3 Dec Palo Alto rose 14.2%, Cloudflare 13.2%, Tenable 12.2%, Fortinet 11.3%. [SNIPPET] — [24/7 Wall St, 3 Dec 2026](https://247wallst.com/investing/2026/12/03/i-identified-7-cybersecurity-stocks-in-september-the-nsa-just-changed-the-investment-thesis/) (page returned 403); [MoneyCheck](https://moneycheck.com/palo-alto-crowdstrike-and-cloudflare-targets-rise-on-post-quantum-security-push-after-selloff/)
- 7–10 Dec 2026 selloff: explanations conflict. Profit-taking after the NSA rally; reports that Michael Burry holds bearish positions in CrowdStrike and Palo Alto; a hawkish Fed decision on 9 Dec; unverified Cloudflare outage reports the company denied. Mizuho raised targets on ten cybersecurity stocks on Monday 7 Dec. [SNIPPET, UNVERIFIED] — [TIKR via Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/zscaler-sinks-7-crowdstrike-slides-191615969.html); [Kalkine](https://kalkine.com/news/general-news/cybersecurity-stock-sell-off-ripples-across-the-sp-500-what-triggered-it)

**Proven versus forecast**
- Proven: one company data point opened (CrowdStrike's August forecast beat). Revenue (trailing twelve months): PANW $12.45 billion, FTNT $7.88 billion, CRWD $5.75 billion, ZS $3.51 billion, OKTA $3.17 billion, NET $2.73 billion. [OPENED, StockAnalysis]
- Forecast: that AI-enabled attacks produce a step change in security budgets. No opened source shows budget data.

**Checkpoints** (usual cadence, not confirmed; my estimates): Fortinet and Cloudflare early February 2027; Palo Alto mid-to-late February; CrowdStrike, Zscaler and Okta early March; RSA Conference in spring 2027.

### Inferences
- **Bull chain.** More capable models lower the cost of attack → every agent is a new identity and a new attack surface → security spend rises faster than IT budgets → platform vendors consolidate it. **Bear chain.** The same models write detection and remediation code → security features move into the model labs' and hyperscalers' own products → and at 45–170 times forward earnings any deceleration is punished.
- The 20 Feb to 10 Apr reversal is the cleanest case in the cluster of one product class being priced first as a casualty and then as a beneficiary within two months. The fundamentals did not change in that window; the story did.
- Price recognition of the bull story is high. Palo Alto's market cap ($361 billion) is about 29 times trailing revenue [DERIVED]. These are the most expensive stocks in the cluster. Whether their growth justifies the gap to concept 1 could not be judged, because their latest growth rates were not opened (see Gaps).
- **Falsifiers.** Bull story: two consecutive quarters without accelerating billings or ARR at Palo Alto and CrowdStrike, or a model lab shipping a security product that wins enterprise budgets. Bear story: 2027 guidance in February–March above 25% growth across the group.
- **Prior episodes.** Palo Alto fell about 28% in a day in February 2024 on a "platformization" guidance cut and recovered within months [BACKGROUND, UNVERIFIED].

### Gaps
- Latest-quarter revenue growth, ARR and guidance for each of the six were not opened.
- The S&P 500 "top ten of 2026" membership was not opened; the YTD figures above are consistent with it.
- A snippet says month-to-date Zscaler is −28% and CrowdStrike more than −20%; this does not reconcile with Finviz (Zscaler +33% over one month, −13% over one week) and is unverified.
- CrowdStrike's price ($231) against its market cap implies roughly a billion shares, so a stock split in 2026 is likely; not verified.
- The Burry report and the content of the NSA directive were not opened.

---

## 4. Data and infrastructure software

### Takeaway
Label: "consumption beats seats", "AI needs data". Members: SNOW, DDOG, MDB, PLTR; Databricks is still private. Snowflake is the strongest fundamental story in the cluster (product revenue growth accelerating from 29% to 45%, retention 129%). MongoDB shows the group is not immune (−19% in a day on a beat). Palantir is flat for the year because revenue roughly doubled while the multiple roughly halved.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | Last 3 months |
|---|---|---|---|---|---|---|
| SNOW | $265.00 | $94.31B | n/a | 84.26 | +20.81% | −20.26% |
| DDOG | $165.35 | $59.70B | 231.07 | 52.61 | +21.59% | −28.12% |
| MDB | $252.28 | $20.31B | 168.65 | 30.89 | −39.89% | −34.01% |
| PLTR | $179.83 | $433.30B | 126.68 | 70.78 | +1.17% | +3.76% |
| MSFT | $439.91 | $3.27T | 22.97 | 18.25 | −8.28% | n/a |
| IBM | $275.30 | $260.19B | 23.48 | 20.74 | −4.51% | n/a |

- [OPENED] — [StockAnalysis comparison](https://stockanalysis.com/stocks/compare/snow-vs-mdb-vs-ddog-vs-pltr-vs-gtlb-vs-frog-vs-msft-vs-ibm/); Finviz views as in concepts 1 and 8.

**Dated evidence**
- Snowflake, 2 Dec 2026 (quarter ended 31 Oct): product revenue $1.68 billion, up 45% (29% a year earlier); net revenue retention 129% (126% the prior quarter); RPO $9.57 billion, up 21%; full-year product revenue guidance raised to $6.232 billion from $6.070 billion; non-GAAP product gross margin 72.6% against 76%; adjusted EPS $0.57 against $0.60 expected; shares +8.6% after hours to $324.50; new CFO from 1 Dec. [OPENED] — [Admirals, 3 Dec 2026](https://admiralmarkets.com/analytics/traders-blog/salesforce-stock-falls-snowflake-mongodb-earnings). It closed at $265.00 on 11 Dec, 18% below that after-hours price [DERIVED].
- MongoDB, 1 Dec 2026: revenue $781.7 million, up 24% (30% the prior quarter); Atlas up 29%; about 1,300 net new Atlas customers, the fewest in two years; Atlas growth guided to about 26%; shares closed −19.38% at $270.88 on 2 Dec; the article lists Dev Ittycheria as interim CEO. [OPENED] — [Admirals](https://admiralmarkets.com/analytics/traders-blog/salesforce-stock-falls-snowflake-mongodb-earnings)
- Palantir, third quarter 2026: revenue $2.31 billion, up 96% year on year and 20% on the quarter; US commercial revenue up 148%; full-year guidance raised to 91% growth; adjusted EPS $0.44 against $0.41. The shares fell 3.08% to $178.44 and a further 3.82% after hours; reports cite valuation. [SNIPPET; the growth rates are in the company's release headline] — [Palantir release via Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/palantir-reports-q3-2026-u-210500819.html); [Investing.com transcript](https://uk.investing.com/news/stock-market-news/earnings-call-transcript-palantir-tops-q3-2026-estimates-but-shares-fall-93CH-4950755)
- Palantir's price-to-sales ratio is 59.45. [OPENED, Finviz]
- Databricks: private. A $5 billion round at a $190 billion valuation in August 2026 (from $134 billion about eight months earlier); run-rate revenue $7 billion, growing more than 80%; no public S-1; a listing is discussed for 2027. [SNIPPET, UNVERIFIED] — [Investing.com](https://www.investing.com/news/stock-market-news/databricks-ipo-outlook-190-billion-valuation-80-growth-and-the-snowflake-comparison-93CH-4858817); [Allied Venture Partners](https://www.allied.vc/articles/databricks-ipo-expectations-key-dates-valuation-risks)

**Checkpoints** (usual cadence, not confirmed; my estimates): Palantir early February 2027; Datadog mid-February; Snowflake late February; MongoDB early March; Snowflake Summit and a possible Databricks filing in mid-2027.

### Inferences
- **Bull chain.** AI workloads run on governed enterprise data → usage-priced platforms bill for every query and agent call → revenue scales with AI activity, not headcount. Snowflake's acceleration and rising retention are filing-level proof. **Bear chain.** Usage pricing cuts both ways, gross margin is falling (Snowflake's by 3.4 points), hyperscalers and model labs bundle the same functions, and the multiples leave no room (Snowflake 84 times forward).
- **Why Palantir is flat.** With the price unchanged and revenue up about 91%, the price-to-sales ratio has fallen by nearly half over the year [DERIVED, ignoring share-count change]. The market stopped paying more per dollar of growth; it did not stop believing in the growth. This is the same multiple-compression pattern as Nvidia in the earlier notes, at a much higher starting multiple.
- MongoDB falling 19% on a beat, and Snowflake giving back its entire post-results gain within seven sessions, show that the fourth-quarter selling was indiscriminate inside software. Datadog's −28% over three months fits the same pattern, though its cause was not researched.
- **Falsifiers.** Bull story: Snowflake's product growth guide for fiscal 2028 below 30%, or retention turning down. Bear story on Palantir: growth above 60% sustained through mid-2027 with the multiple stable.

### Gaps
- Datadog's results and the reason for its fall were not researched.
- One search summary says MongoDB's growth "accelerated to 24%"; the opened page says it slowed from 30%. The opened page is used.
- Databricks figures are from secondary sites; no company statement was opened.
- No opened source explains Palantir's flat year; the explanation above is my inference from the multiple.

---

## 5. IT services, outsourcing and staffing

### Takeaway
Label: "AI eats billable hours", "AI losers: services". Members: ACN, INFY, CTSH, EPAM, GLOB, CNXC, TASK, RHI. Accenture's 1 Oct guidance (3–6% growth) produced its best day ever (+22%) from a position about a third down on the year; it is now −8% YTD. The mid-sized and offshore names are still −24% to −33%. Filings show slower growth and lower prices, with bookings still rising. Staffing (Robert Half +36%) and TaskUs (+27%) contradict the simple version of the story.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 |
|---|---|---|---|---|---|
| ACN | $238.93 | $141.14B | 17.62 | 15.05 | −7.85% |
| INFY (ADR) | $12.88 | $52.79B | 15.70 | 15.32 | −24.96% |
| CTSH | $61.42 | $27.46B | 11.20 | 9.81 | −24.27% |
| EPAM | $155.08 | $7.91B | 19.44 | 10.75 | −24.31% |
| GLOB | $43.87 | $1.89B | 20.25 | 7.17 | −32.89% |
| CNXC | $29.73 | $1.82B | n/a | 2.59 | −24.81% |
| TASK | $9.74 | $893.47M | 8.85 | 6.85 | +26.76% |
| RHI | $34.14 | $3.43B | 27.99 | 17.30 | +35.55% |

- [OPENED] — [StockAnalysis comparison](https://stockanalysis.com/stocks/compare/acn-vs-infy-vs-ctsh-vs-epam-vs-glob-vs-cnxc-vs-task-vs-rhi/); [Finviz valuation view](https://finviz.com/screener.ashx?v=121&t=WDAY,ZS,ACN,INFY,CTSH,EPAM,GLOB,CNXC,TASK,RHI,META,APP,GOOGL,RDDT,PINS,SHOP,DUOL,AMZN,TTD,TRI)

**Dated evidence**
- 3 Feb 2026 (plugin selloff day): EPAM closed down more than 13%. [SNIPPET] — [Barchart via Yahoo Finance](https://finance.yahoo.com/news/stocks-tumble-ai-disruption-fears-212652655.html)
- 1 Oct 2026, Accenture fiscal fourth quarter: sales $18.68 billion against an $18.03 billion estimate; bookings up 4% to $22.17 billion; consulting revenue up 7%; fiscal 2027 growth guided to 3–6% against a 3.9% consensus; pricing "was lower in many areas during the quarter"; about $5 billion of acquisitions planned; an Anthropic partnership in September with each side committing at least $1 billion over five years. Shares rose about 22%, "on track for their best day ever", having been "down about a third" year to date. Cognizant rose about 8%, Infosys and Wipro ADRs 6–7%. [OPENED] — [Reuters via The Star, 2 Oct 2026](https://www.thestar.com.my/tech/tech-news/2026/10/02/accenture039s-forecast-eases-ai-disruption-fears-lifts-battered-it-services-stocks)
- Accenture fiscal 2026: revenue up 6% to $74.2 billion; a record 141 clients with bookings above $100 million; headcount about 814,000; EPS guidance $14.39–$14.81. Its release says AI "could harm the company's business, including by reducing demand for our services." US management and technical consulting employment rose 17,300 in October, the largest gain since December 2024, and 2.5% over the year. [OPENED] — [Motley Fool, 10 Nov 2026](https://www.fool.com/investing/2026/11/10/the-overlooked-ai-trade-hiding-in-a-beaten-down-corner-of-the-market/)
- 9 Dec 2026: Wedbush's Moshe Katri said the worst of AI-led contract repricing may be over and named Accenture, Cognizant and Infosys as preferred. [SNIPPET] — [CNBC TV18 via TradingView](https://www.tradingview.com/news/cnbctv:2bb0058df094b:0/)
- Robert Half, 22–23 Oct 2026: adjusted EPS $0.49 against $0.47; revenue $1.36 billion; talent solutions back to 2% growth; operating income $74.8 million against $13.6 million; shares +21.74% to $45.87 on 23 Oct. US staffing revenue rose 3.3% in the second quarter per the American Staffing Association. [SNIPPET] — [GuruFocus](https://www.gurufocus.com/news/9140802/robert-half-rhi-shares-surge-nearly-22-on-strong-q3-earnings-beat); [Zacks](https://www.metatrader.com/en/news/zacks/5108221-robert-half-stock-surges-54-in-a-year-key-factors-behind)
- TaskUs, 4 Nov 2026: service revenue $314.7 million, up 5.4%; AI Services up 28%; full-year outlook raised by $20 million at the midpoint. [SNIPPET of the 8-K] — [SEC](https://www.sec.gov/Archives/edgar/data/0001829864/000182986426000154/earningsreleaseex991q32026.htm)
- Concentrix, fiscal third quarter: non-GAAP EPS $2.92 (beat by $0.21); revenue $2.45 billion (about $30 million short); shares −9.8% after hours to $22.45; half of revenue now comes from business won in the past three years. [SNIPPET] — [Investing.com](https://www.investing.com/news/company-news/concentrix-q3-2026-slides-ai-milestone-reached-amid-revenue-headwinds-93CH-4923736)

**Checkpoints**
- **Accenture first-quarter fiscal 2027 results: Thursday 17 Dec 2026, call at 8:00 a.m. ET (confirmed).** [SNIPPET of the company notice dated 1 Dec 2026] — [Accenture newsroom](https://newsroom.accenture.com/news/2026/accenture-to-announce-first-quarter-fiscal-2027-results)
- By usual cadence, not confirmed (my estimates): Infosys mid-January 2027; Robert Half late January; Cognizant early February; EPAM and Globant mid-to-late February; Accenture second quarter late March 2027.

### Inferences
- **Bear chain.** AI writes code and handles tickets → clients demand the savings → price per unit of work falls ("lower in many areas") → revenue falls unless volume rises more → labour-arbitrage models lose their margin. **Bull chain.** Enterprises cannot deploy AI alone → integration work rises (record large bookings, consulting hiring up) → firms with client relationships capture the transition spend, as consulting did in the late 1990s.
- What is proven: price deflation (Accenture's own words) and a lower growth guide than last year. What is not: volume loss. Bookings rose.
- The dispersion is the signal. Accenture (−8%) is priced as a survivor; Concentrix at 2.6 times forward earnings and Globant at 7 are priced for decline. If the story is wrong, the mispricing is in the small names; if right, they are where it shows first.
- Robert Half and TaskUs rising undercuts "AI replaces white-collar labour now". Their move looks cyclical (staffing recovery) and specific (AI services growth), not thematic.
- **Falsifiers.** Bear story: Accenture on 17 Dec holding its 3–6% guide with bookings up and no further pricing comment. Bull story: bookings turning negative year on year, or a cut to the guide.
- **Prior episodes.** February 2024: call-centre stocks fell after Klarna said its AI assistant did the work of 700 agents; Klarna later said it had gone too far and resumed human hiring [BACKGROUND, UNVERIFIED].

### Gaps
- Infosys, Cognizant, EPAM and Globant results were not opened. No AI-bookings figure for any company.
- Robert Half's $45.87 close on 23 Oct against $34.14 on 11 Dec implies a 26% fall in seven weeks [DERIVED]; not explained and not verified.
- TaskUs's ownership history (a 2025 buyout proposal) was not checked.
- Concentrix's 2.59 forward P/E may reflect a data error; not cross-checked.

---

## 6. AI in advertising, search and consumer internet

### Takeaway
Label: "AI ad winners versus the open web". Winners: META, with AMZN and SHOP as agentic-commerce beneficiaries. Losers: RDDT (−59%), TTD (−61%), PINS (−21%), CHGG. Contested: GOOGL (−14%), APP (−33%). Meta's advertising grew 26% in the third quarter while Google Search slowed to 12% and blamed lower monetisation in AI Mode. Reddit is the first large company to tell investors that Google's AI answers cut its traffic.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 |
|---|---|---|---|---|---|
| META | $687.34 | $1.76T | 23.44 | 20.20 | +4.40% |
| GOOGL | $268.85 | $3.31T | 14.06 | 17.97 | −13.87% |
| AMZN | $252.39 | $2.73T | 20.40 | 23.50 | +9.35% |
| APP | $448.53 | $148.61B | 30.08 | 21.45 | −33.43% |
| SHOP | $161.28 | $207.49B | 98.74 | 66.36 | +0.19% |
| RDDT | $94.78 | $18.30B | 19.35 | 14.12 | −58.77% |
| PINS | $20.50 | $11.76B | 69.94 | 9.33 | −20.82% |
| TTD | $14.87 | $7.03B | 21.57 | 35.50 | −60.83% |
| DUOL | $166.38 | $7.85B | 56.13 | 48.92 | −5.20% |
| CHGG | $0.46 | $51.38M | n/a | n/a | −50.30% |

- [OPENED] — [StockAnalysis comparison](https://stockanalysis.com/stocks/compare/meta-vs-app-vs-googl-vs-rddt-vs-pins-vs-shop-vs-duol-vs-chgg-vs-amzn-vs-ttd/); Finviz valuation view as in concept 5. On 11 Dec Meta rose 5.85% and Shopify 10.31%; no reason was found.

**Dated evidence**
- Meta, third quarter 2026: advertising revenue $63.06 billion against $50.08 billion, up 26%; impressions up 10%; average price per ad up 14%. [SNIPPET of the company release] — [Meta investor relations](https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-Reports-Third-Quarter-2026-Results/default.aspx)
- Alphabet, third quarter 2026: Search and other revenue $63.35 billion against $56.57 billion, up about 12% and flat on the second quarter (growth was about 17% in the second quarter); paid clicks up 8% after 13% in each of the first two quarters. Philipp Schindler said growth in AI Mode queries weighed "because of the lower monetization we were seeing in AI Mode"; Sundar Pichai said query growth was the highest in five years. No AI Mode revenue figure was given. [SNIPPET, citing the 10-Q and call] — [Relevant Audience](https://www.relevantaudience.com/google-ads-en/alphabet-q3-2026-search-revenue-ai-mode-monetization/); [Alphabet 10-Q](https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000084/goog-20260930.htm)
- Search share: StatCounter has Google at 91.08% worldwide in November 2026. SparkToro and Datos have Google at 73.7% of US desktop searches, down 3.5 points over the year, with AI tools at 3.2% combined. [SNIPPET, UNVERIFIED; methods differ] — [Six Search](https://sixsearch.co.uk/resources/blog/google-search-market-share/)
- Reddit, 29–30 Oct 2026: revenue $895 million, up 53%; shares fell about 29% on 30 Oct after CEO Steve Huffman said Google referral traffic was "down meaningfully in this quarter" because of AI Mode and AI Overviews and that fourth-quarter daily users could fall by a "low double-digit percentage". The stock had already fallen about 44% before the report. [SNIPPET, several outlets agree] — [Quartz](https://qz.com/reddit-stock-google-ai-search-traffic-earnings-103026); [TheStreet via Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/reddit-stock-plunges-28-google-140700166.html)
- The Trade Desk, third quarter 2026: revenue about $736 million against $739 million, its first year-on-year decline since listing in 2016; a $1 billion buyback authorisation. [SNIPPET] — [SaaStr](https://www.saastr.com/whats-hot-in-b2b-adtech-yes-adtech/); [sec-api.io](https://sec-api.io/insights/the-trade-desk-ttd-q3-2026-earnings-revenue-736m-operating-margin-12-6-1bn-buyback-authorization-sec-filing-analysis)
- AppLovin, third quarter 2026: revenue $2.18 billion, up 55.5%; fourth-quarter guidance $2.37–$2.40 billion. [SNIPPET] — [Nasdaq](https://www.nasdaq.com/articles/meta-reddit-or-applovin-why-investors-may-want-pounce-2-these-ad-stocks-right-now-wait)
- Agentic commerce: OpenAI dropped its standalone Instant Checkout in March 2026; since 23 Nov 2026 ChatGPT's agent can buy from eligible Shopify stores through Shopify's agentic checkout. Shopify says orders from AI channels were 6.6 times the 2025 level. Digital Commerce 360: 23% of holiday orders were "influenced" by AI through Thanksgiving. Amazon admits only its own agents; Walmart opened a gateway for outside agents with spending caps. A pre-season tracker expected agent-completed checkout in the low single digits of orders. [SNIPPET, UNVERIFIED; trade blogs] — [The Parameter](https://theparameter.ai/a/black-friday-ai-shopping-agents/); [Sanbi](https://sanbi.ai/blog/ai-shopping-agents-black-friday-cyber-monday-2026); [Modern Retail](https://www.modernretail.co/technology/in-graphic-detail-welcome-to-the-agentic-commerce-quarter/)
- Duolingo, 3 Nov 2026: revenue $309 million; daily active users up 29%; adjusted EPS $0.54 against $0.57; shares rose about 25% the next day. [SNIPPET] — [Zacks via Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/duol-q3-earnings-miss-estimates-121600346.html)

**Checkpoints** (usual cadence, not confirmed; my estimates): Meta and Alphabet late January 2027; Amazon, Reddit, Pinterest early February; Shopify, AppLovin, The Trade Desk mid-February; Google I/O in May 2027. The Reddit–Google data licence ($60 million a year, struck 2024) was up for renewal as of July 2026. [SNIPPET]

### Inferences
- **Winner chain (Meta).** AI ranking and creative tools raise conversion → advertisers pay more per ad (+14%) on more impressions (+10%) → revenue grows 26% inside a closed platform that does not depend on referral traffic. **Loser chain (open web).** AI answers satisfy the query on the results page → fewer clicks out → publishers and the ad-tech that monetises them lose inventory. Reddit's statement and The Trade Desk's first revenue decline are the two filing-level data points.
- **Alphabet is on both sides.** It is the cause of Reddit's problem and it is cannibalising itself: queries at a five-year high, paid-click growth down to 8%. In the third quarter Meta's advertising revenue ($63.06 billion) came within $0.3 billion of Google Search ($63.35 billion) [DERIVED]. A crossover in the fourth quarter would be a visible narrative event.
- Reddit at 14 times forward earnings with revenue up 53% is priced on the assumption that traffic loss turns into revenue loss. That has not yet appeared in revenue.
- Agentic commerce is real in plumbing (Shopify–ChatGPT, Walmart's gateway) and small in orders. Shopify at 66 times forward earnings recognises it; the retailers' ad businesses are where the damage would show if agents bypass sponsored listings.
- **Falsifiers.** Open-web bear story: Reddit's fourth-quarter daily users flat or up. Google bear story: paid-click growth back above 10% with AI Mode ads live. Meta bull story: price per ad growth falling to low single digits while capex stays above 50% of revenue.
- **Prior episodes.** 2 May 2023: Chegg fell about 48% in a day after saying ChatGPT hurt sign-ups; this is the one case where the first scare was simply right, and the stock is now $0.46. 7 May 2025: Alphabet fell about 7% when an Apple executive testified that Safari searches had declined; it went on to record highs later in 2025 [both BACKGROUND, UNVERIFIED].

### Gaps
- Why AppLovin is −33% and why Meta and Shopify jumped on 11 Dec were not found.
- Pinterest and Chegg results were not researched. No reliable figure for ChatGPT's share of queries.
- Meta's and Alphabet's figures were seen in search text quoting the filings, not on the opened filings.
- The Forter share-of-agent-orders figures name agents I could not identify and are omitted.

---

## 7. AI coding tools and agents as a revenue pool

### Takeaway
Label: "agentic coding", "the first AI application with real revenue". Listed exposure: ANT (Anthropic), MSFT (GitHub Copilot), GTLB, FROG; Cursor and OpenAI's Codex are not separately listed. The developer-tool incumbents were expected to be casualties and are instead up (JFrog +66%, GitLab +30%), because more generated code means more artifacts to store, scan and ship. Revenue figures for the coding products themselves stop at February–June 2026 in every source found.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 |
|---|---|---|---|---|---|
| FROG | $103.68 | $12.92B | n/a | 77.64 | +65.99% |
| GTLB | $48.62 | $8.09B | n/a | 49.39 | +29.55% |
| MSFT | $439.91 | $3.27T | 22.97 | 18.25 | −8.28% |

- [OPENED] — [StockAnalysis comparison](https://stockanalysis.com/stocks/compare/snow-vs-mdb-vs-ddog-vs-pltr-vs-gtlb-vs-frog-vs-msft-vs-ibm/); Finviz valuation views. Anthropic (ANT) was $115.68 on 7 Dec per the earlier notes; not re-fetched.

**Dated evidence**
- Claude Code: run-rate above $2.5 billion as of 12 Feb 2026 (Anthropic's Series G announcement), after $1 billion in December 2025 and $500 million in September 2025; no later company figure found. [SNIPPET] — [Gradually.ai](https://www.gradually.ai/en/claude-code-statistics/); [AI Business Weekly](https://aibusinessweekly.net/p/claude-code-statistics)
- Cursor: $2 billion ARR by February 2026; about $4 billion by June 2026. One source says Cursor was acquired by SpaceX for $60 billion in a deal that closed 14 Aug 2026. [SNIPPET, UNVERIFIED; a single weak source, and the search summary did not say which page] — candidate pages: [Analysis Atlas](https://analysis-atlas.com/research/ai-code-generation-developer-tools-market/); [Presenc](https://presenc.ai/research/ai-coding-agent-market-2026)
- GitHub Copilot: 4.7 million paid subscribers, up 75%, as of Microsoft's 28 Jan 2026 report; revenue undisclosed, estimates $0.9–2 billion. OpenAI Codex: about $2.5 billion "reported, secondary". Cognition (Devin): run-rate near $900 million in September 2026 per Reuters. [SNIPPET, UNVERIFIED] — [Axis Intelligence](https://axis-intelligence.com/github-copilot-statistics/); [Presenc](https://presenc.ai/research/ai-coding-agent-market-2026)
- JFrog, 5 Nov 2026: revenue $179.2 million, up about 31%; cloud revenue $101.5 million, up 60%, 57% of the total; shares +22.5% to $91.49. [SNIPPET] — [StockStory via Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/jfrog-nasdaq-frog-delivers-impressive-213022665.html)
- GitLab, fiscal third quarter (ended 31 Oct 2026): revenue $293.6 million, up 20.2%; its first $100 million bookings quarter; closed at $53.71 before a 4.31% after-hours gain. [SNIPPET] — [Investing.com transcript](https://ca.investing.com/news/stock-market-news/earnings-call-transcript-gitlab-surges-on-q3-2026-beat-and-raised-outlook-93CH-4989168)
- Context from the earlier notes: Anthropic's run-rate was about $81 billion at 31 Oct 2026 [SNIPPET, UNVERIFIED], and Noah Smith attributes the faster-than-capex revenue growth to "agentic coding tools" [OPENED there].

**Checkpoints** (not confirmed; my estimates): Anthropic's first results as a public company, likely February–March 2027, should give the first audited coding-revenue split; Microsoft late January 2027; JFrog mid-February; GitLab early March.

### Inferences
- **Bull chain.** Coding is the task where agents are measurably productive → developers and enterprises pay per token → revenue compounds faster than any earlier software category → model labs, not tool vendors, capture it. **Second-order chain.** More code generated → more builds, binaries and vulnerabilities → pipeline and artifact vendors (JFrog, GitLab) grow with volume, as long as they price on usage and not seats.
- JFrog and GitLab are the counterexample to "AI kills developer tools", and the reason is the pricing basis: JFrog's cloud usage revenue grew 60%. This is the same seat-versus-usage divide as concepts 1 and 4.
- This is the revenue pool that links this cluster to the compute chain: if coding revenue is where the labs' growth comes from, then a stall there is the funding problem in library narratives 2 and 4.
- **Falsifiers.** Bull story: Anthropic's first filing showing coding revenue flat on the quarter. Second-order story: JFrog cloud growth falling below 30% while code volume keeps rising, which would mean the labs absorbed the pipeline too.

### Gaps
- No post-June 2026 revenue figure for Claude Code, Cursor, Codex or Copilot. Anthropic's prospectus was not found or opened.
- The SpaceX–Cursor claim needs a primary source before any use.
- Developer hiring and job-posting data were not found.

---

## 8. The "AI scare trade" outside software

### Takeaway
Label: "AI scare trade" (Reuters), "AI doom stocks" (Bespoke), "who is next" (Barclays). Each sector was hit on a specific day in February 2026 by a specific small product launch. Ten months on, the damage persists only where results confirmed slower growth (Gartner −29%, Thomson Reuters −18%) or where the product is the thing AI generates (Figma −58%). Payroll, index providers, FactSet and RELX are positive for the year.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 |
|---|---|---|---|---|---|
| IT (Gartner) | $178.99 | $11.29B | 12.78 | 10.69 | −29.05% |
| TRI | $105.00 | $45.62B | 29.73 | 22.41 | −18.15% |
| SPGI | $459.89 | $133.32B | 27.36 | 22.88 | −6.12% |
| RELX (ADR) | $41.79 | $73.10B | 26.09 | 20.18 | +6.17% |
| FDS | $308.14 | $10.86B | 21.15 | 14.18 | +8.05% |
| MSCI | $640.46 | $45.79B | 33.92 | 28.46 | +13.23% |
| ADP | $311.30 | $122.89B | 27.59 | 23.02 | +24.48% |
| PAYX | $110.62 | $39.38B | 21.94 | 17.27 | +3.01% |
| FIG (Figma) | $15.58 | $8.35B | n/a | 39.02 | −58.31% |
| U (Unity) | $52.69 | $23.39B | n/a | 25.66 | +19.29% |

- [OPENED] — [StockAnalysis comparison](https://stockanalysis.com/stocks/compare/tri-vs-relx-vs-fds-vs-spgi-vs-msci-vs-it-vs-adp-vs-payx-vs-fig-vs-u/); [Finviz valuation view](https://finviz.com/screener.ashx?v=121&t=RELX,FDS,SPGI,MSCI,IT,ADP,PAYX,FIG,U,MSFT,IBM,WTW,AJG,SCHW,LPLA,CHRW,RXO,GETY,LZ,MCO)
- Forward P/E only (YTD not fetched): MCO 25.58; WTW 15.28; AJG 18.64; SCHW 11.53; LPLA 8.60; CHRW 19.23; RXO 44.26; LZ (LegalZoom, $4.28) 5.81. [OPENED, Finviz]

**Which sector, which day, which launch (February 2026)**

| Date | Sector | Trigger | Moves |
|---|---|---|---|
| about 3 Feb | Legal and data | Anthropic's Cowork plugins, including legal review (released 30 Jan) | Thomson Reuters −16%, LegalZoom nearly −20% |
| Mon 9 Feb | Insurance brokers | Insurify's car-insurance comparison app on ChatGPT | S&P 500 insurance index −3.9%; WTW −15% on the week, AJG −15%, Aon −9% |
| Tue 10 Feb | Brokers and wealth managers | Altruist's AI tax-planning tool | LPL, Raymond James, Schwab each more than −7% |
| Wed 11 Feb | Real-estate services | No launch; rotation out of "high-fee, labor-intensive" models (KBW) | CBRE and JLL about −12%, Cushman & Wakefield nearly −14%, CoStar −5.9% |
| Thu 12 Feb | Freight brokers | Algorhythm Holdings' SemiCab claim of 300–400% more freight volume without added headcount | Dow Transports −4.4%; Landstar, C.H. Robinson; RXO −20% |
| February | Ratings and data | S&P Global's downbeat 2026 forecast | S&P Global more than −25% in the month; Moody's, FactSet, MSCI down sharply |

- [OPENED] — [Reuters via Yahoo Finance, 13 Feb 2026](https://finance.yahoo.com/news/software-real-estate-u-sectors-154417223.html); legal row [OPENED] — [The Batch](https://www.deeplearning.ai/the-batch/claude-cowork-plugins-trigger-a-saas-stock-selloff-but-partnerships-lead-to-slight-rebound); RXO's −20% is [SNIPPET]. Weekday-to-date mapping is [DERIVED] from the 13 Feb publication date.
- Same Reuters piece: alternative managers with software loans (Ares, Blackstone, Blue Owl, Apollo, TPG, KKR) were down 13–24% year to date. Barclays: investors are in "sell first think later" mode, asking "who is next". Jefferies on freight: "Proprietary freight data and physical networks remain durable moats". Morgan Stanley on insurance: "Simpler insurance products like term life, personal auto, and home, could see significant AI disruption". [OPENED]
- On what appears to be the same day as the plugin selloff (the article's date was not opened), Gartner closed down more than 21% after fourth-quarter consulting revenue of $133.6 million missed a $157.9 million consensus; Intuit and FactSet fell more than 10%. [SNIPPET] — [Barchart via Yahoo Finance](https://finance.yahoo.com/news/stocks-tumble-ai-disruption-fears-212652655.html)

**Second-half evidence**
- By 2 Jun 2026 Bespoke's "AI Doom" names had bounced: Gartner +22.7% in a month (still −59% over a year), FactSet +19%, Fair Isaac +24%. Gartner's first-quarter revenue was $1.5 billion, down 1.5%, with full-year revenue guidance cut by $60 million to $6.405 billion; FactSet's fiscal second-quarter revenue rose 7.1% to $611 million with guidance raised; Fair Isaac's revenue rose 39%. [OPENED] — [Barchart via Yahoo Finance, 2 Jun 2026](https://finance.yahoo.com/markets/stocks/articles/no-longer-doom-gloom-3-113002941.html)
- From early October to early November Gartner rose 27%, Thomson Reuters 25% and FactSet 29% while the S&P 500 fell 2.2%. On Tuesday 3 Nov Gartner fell 13.2% and Thomson Reuters 9.9% after results. On 6 Nov Barclays cut Gartner to Underweight (target $185): contract value growth is "exiting the year at a low-single-digit rate" and its per-seat research model is exposed. Thomson Reuters' three largest businesses are growing organically near 10%; its data moat "still buys it time to compete with the LegalTechs", with "no room for error". Barclays says the main risk to its cautious calls is "a continued unwind of the AI trade". [OPENED] — [Investing.com via Yahoo Finance, 6 Nov 2026](https://sg.finance.yahoo.com/news/barclays-downgrades-gartner-flags-ai-150811398.html). The 3 Nov date is [DERIVED].
- Figma: third-quarter revenue up 43% to $391.4 million; shares fell 9% on 10 Dec. [OPENED] — [Yahoo Finance/TIKR](https://finance.yahoo.com/markets/stocks/articles/adobe-poster-child-ai-disruption-143650018.html)
- FactSet fell 39% in the six months to March 2026 and private-equity firms weighed bids for data companies. [SNIPPET] — [Reuters via Yahoo Finance](https://ca.finance.yahoo.com/news/analysis-ai-fears-temper-interest-110939627.html)

**Checkpoints** (usual cadence, not confirmed; my estimates): FactSet fiscal first quarter in the week of 14–18 Dec 2026; Paychex about the same week; ADP late January 2027; Gartner, Thomson Reuters, S&P Global, MSCI early-to-mid February; Figma mid-to-late February.

### Inferences
- **Bear chain.** A general agent plus a plugin does the lookup, comparison or first draft a professional intermediary charged for → fee pools built on information asymmetry and labour compress. **Bull chain.** Proprietary data, licences, liability and physical networks are not in the model → incumbents embed the agent and keep the client.
- **The sorting rule the year produced.** Owners of data nobody else has (index providers, ratings, payroll records) recovered. Packagers and interpreters priced per seat (Gartner) did not. Barclays' wording on Gartner is the clearest statement of this.
- **The scare trade is the mirror of the compute trade.** Information services rose 25–29% in October while the market fell, and Barclays names an "unwind of the AI trade" as the risk to being short them. An investor in the compute chain can read this basket as a hedge that already exists in the market.
- Triggers were tiny companies (Insurify, Altruist, Algorhythm) moving large sectors. That marks a market trading the story, not the evidence; ten months later only names with their own weak numbers are still down.
- Figma is the sharp anomaly: revenue +43%, stock −58%, on 39 times forward earnings. Either the market is right that design is what generative tools replace, or this is the largest gap between results and price in the cluster.
- **Falsifiers.** Bear story for a given sector: two quarters of stable organic growth and retention (already met by ADP, MSCI, FactSet). Bull story: contract value or organic growth turning negative, which Gartner is closest to.
- **Prior episodes.** August 2025: Gartner fell sharply in a day after cutting its outlook, an earlier round of the same fear [BACKGROUND, UNVERIFIED].

### Gaps
- YTD figures for insurance brokers, wealth managers and freight brokers were not fetched; Getty Images returned no data; Wolters Kluwer, education and other legal names were not covered.
- Gartner's and Thomson Reuters' third-quarter numbers themselves were not opened, only Barclays' reading of them.
- Whether any private-equity bid for FactSet materialised was not found.

---

## 9. Added concept: private credit and buyout exposure to software

### Takeaway
Label: "software loans", "private credit's software problem". Members named by Reuters: ARES, BX, OWL, APO, TPG, KKR. The story is second-order: if application software cash flows are impaired, the lenders and sponsors who financed software buyouts at 2021 valuations take the loss. It was traded in February; this pass found no second-half evidence.

### Cited Findings
- By 13 Feb 2026 Ares, Blackstone, Blue Owl, Apollo, TPG and KKR were down 13–24% year to date on software-loan exposure. [OPENED] — [Reuters via Yahoo Finance](https://finance.yahoo.com/news/software-real-estate-u-sectors-154417223.html)
- Private credit's exposure to software companies is put at $600–750 billion. [SNIPPET, UNVERIFIED] — [SaaStr](https://www.saastr.com/saas-markets-have-crashed-in-2026-but-is-private-credit-the-even-bigger-risk)
- Software buyout volume fell to about $50 billion in the first five months of 2026 from $88 billion. [SNIPPET, UNVERIFIED] — [Private Equity Wire](https://www.privateequitywire.co.uk/software-buyout-market-slumps-to-post-pandemic-low-as-ai-disruption-weighs-on-valuations/)

### Inferences
- **Bear chain.** Seat compression → lower recurring revenue at sponsor-owned software companies → covenant stress and marks → losses at business-development companies and alternative managers. This connects the software cluster to the library's existing funding narrative: the same lenders also finance data centres.
- **Falsifier.** Default and non-accrual rates on software loans staying at 2025 levels through mid-2027.

### Gaps
- No price snapshot, no default data and no second-half evidence were collected. This section is a pointer for a later pass, not a researched narrative.

---

## Cross-cutting inferences
- **The market is pricing two stories that pull against each other.** In November–December 2026 the compute chain fell on fears that AI revenue is too small to fund the build-out (earlier notes, B2), and application software fell on fears that AI is strong enough to remove seats. Both can hold only if the value goes to the model labs and neither to their suppliers nor to their customers' vendors. Anthropic's market value (about $1.58 trillion on 7 Dec per the earlier notes) is where that reconciliation is being priced.
- **One variable sorts most of the cluster: what the customer pays for.** Per seat (Salesforce, Adobe, Gartner, HubSpot): down. Per unit of usage or data (Snowflake, JFrog, Meta's ads): up or stable. Per unit of risk (security): up most. The exceptions (MongoDB, The Trade Desk, AppLovin) are worth a closer look because they break the rule.
- **Evidence has moved from launches to results.** February's falls followed product announcements by third parties; the fourth quarter's followed the companies' own guidance. A narrative library should date this shift to the period from late August (Intuit's guidance on 25 Aug) to early December as the point where the bear story gained filing-level support. Gartner's guidance cut in the spring was an earlier, isolated case.
- **Valuation has inverted inside software** as it did among the Magnificent 7: 7–16 times forward earnings for the incumbents with the largest cash flows, 44–170 times for the security names and Snowflake.

## Cluster-level gaps
- Prior-episode facts marked [BACKGROUND, UNVERIFIED] come from background knowledge and need a sourcing pass before they enter a framework document.
- All earnings dates except Accenture's are estimates from usual cadence.
- Forward P/E definitions differ by site (Finviz uses next fiscal year; press figures use next twelve months), which explains gaps such as ServiceNow 15.7 versus 19.
- Company releases were mostly not opened directly; figures marked [OPENED] were seen in press articles that quote them.
- Pages that refused access: The Spokesman-Review (3 Dec), Archyde (12 Dec), 24/7 Wall St (3 Dec).
