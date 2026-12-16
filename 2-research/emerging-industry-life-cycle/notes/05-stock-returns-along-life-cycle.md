# Stock returns along the life cycle of a company and of an industry: empirical evidence (US stocks)

> Research notes compiled 2026-12-16. Scope: US-listed stocks unless stated otherwise.
>
> **Source-verification tags used on every finding**
> - **[O]** = I opened the document itself (full text or the official table) and read the figure there.
> - **[O-abs]** = I opened only the abstract or bibliographic record (publisher abstract reproduced on IDEAS/RePEc, OpenAlex, Semantic Scholar, Europe PMC or an author page), not the full paper.
> - **[O-mirror]** = I read the full text on a third-party copy because the official URL refused automated access (HTTP 403). The official URL is given as well.
> - **[S]** = seen only as a search-result snippet; the page was not opened. Treat as lower confidence.
> - **[M]** = recalled from memory, not verified in this session. **UNVERIFIED**; appears only in the Gaps lists.
>
> Note on tooling: the web-search quota ran out part-way through. Items that could then not be searched are listed under Gaps rather than filled in.

---

## 1. Corporate life-cycle stage and stock returns (Dickinson 2011 and follow-ups; Anthony & Ramesh; DeAngelo, DeAngelo & Stulz; Damodaran)

### Takeaway
Sorted by Dickinson's cash-flow-sign stages, US stock returns are hump-shaped: introduction-stage (cash-burning, externally financed) firms earn the worst returns (about zero raw and roughly −1% a month after Fama-French adjustment), mature firms the best risk-adjusted returns, and decline-stage firms nothing reliable. The biggest payoffs do not go to a stage but to a transition: firms that move into (or stay in) the growth or maturity stage earned 8–20% a year over three years, and firms that ended in decline lost 3–17% a year regardless of where they started.

### Cited Findings

**Dickinson (2011): the classification**
- Victoria Dickinson, "Cash Flow Patterns as a Proxy for Firm Life Cycle", *The Accounting Review* 86(6), 2011, pp. 1969–1994. — [OpenAlex record for DOI 10.2308/accr-10130](https://api.openalex.org/works/doi:10.2308/accr-10130) [O-abs]
- Five stages defined by the signs of operating (CFO), investing (CFI) and financing (CFF) cash flow. Introduction: − − +. Growth: + − +. Mature: + − −. Shake-out: the three remaining patterns (− − −), (+ + +), (+ + −). Decline: (− + +) and (− + −). — [Konstantinidi 2022, Table 1, reproducing Dickinson](https://openaccess.city.ac.uk/28332/1/JBF%20Accepted%20Version.pdf) [O]
- Abstract, verbatim on the two results that matter here: "return on net operating assets (RNOA) does not mean-revert (spread of 7 percent after five years between mature and decline firms) when examined by life cycle stage" and "investors do not fully incorporate the information contained in cash flow patterns and, as a result, undervalue mature firms." — [abstract reproduced by SUFE academic newsletter](https://academicnewsletter.sufe.edu.cn/info/415904) [O-abs]
- Mauboussin & Callahan quote Dickinson as finding that companies in the maturity stage earned "positive future excess returns". — [Mauboussin & Callahan 2023, mirror copy](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]

**Konstantinidi (2022): the cleanest return-by-stage table**
- Theodosia Konstantinidi, "Firm Life Cycle, Expectation Errors and Future Stock Returns", *Journal of Banking & Finance* 143, 2022, article 106591. Sample: CRSP/Compustat non-financial common stocks on NYSE/Amex/Nasdaq with market value of at least $10 million; fiscal years 1989–2018; 107,049 firm-years, 12,126 firms; monthly returns April 1990–December 2019; portfolios rebalanced monthly with a three-month reporting lag. — [accepted manuscript, City Research Online](https://openaccess.city.ac.uk/28332/1/JBF%20Accepted%20Version.pdf) [O]
- Stage mix (share of firm-years): introduction 17.23%, growth 30.28%, mature 37.38%, shake-out 8.13%, decline 6.98%. Over the sample the share of growth-stage firms fell by 11.42% and the share of mature firms rose by 5.22% (as worded in the paper). — [same, Table 2 and Figure 1 text](https://openaccess.city.ac.uk/28332/1/JBF%20Accepted%20Version.pdf) [O]
- Mean characteristics by stage (Table 2 Panel C): — [same](https://openaccess.city.ac.uk/28332/1/JBF%20Accepted%20Version.pdf) [O]

| Stage | Age (years listed) | Market cap ($m) | Operating profitability | Asset growth |
|---|---|---|---|---|
| Introduction | 8.1 | 386 | −0.271 | 0.857 |
| Growth | 14.5 | 2,504 | 0.154 | 0.460 |
| Mature | 21.3 | 5,101 | 0.149 | 0.046 |
| Shake-out | 17.7 | 2,773 | 0.059 | 0.001 |
| Decline | 10.7 | 385 | −0.203 | 0.006 |

- Average monthly returns by stage, April 1990–December 2019 (Table 3; RW = prior-gross-return-weighted, close to equal-weighted; VW = value-weighted; t-statistics in brackets): — [same, Table 3](https://openaccess.city.ac.uk/28332/1/JBF%20Accepted%20Version.pdf) [O]

| Stage | Raw RW | Raw VW | FF3 alpha RW | FF3 alpha VW |
|---|---|---|---|---|
| Introduction | −0.03% [−0.06] | 0.28% [0.61] | −0.97% [−4.74] | −0.67% [−4.04] |
| Growth | 0.93% [2.81] | 0.89% [3.27] | 0.07% [0.76] | 0.16% [2.63] |
| Mature | 1.26% [4.63] | 1.00% [5.12] | 0.51% [6.93] | 0.41% [7.33] |
| Shake-out | 1.24% [3.63] | 0.82% [3.22] | 0.42% [4.11] | 0.12% [1.20] |
| Decline | 0.73% [1.37] | 1.01% [2.27] | −0.21% [−0.83] | 0.07% [0.35] |
| Mature − Introduction | 1.29% [4.17] | 0.72% [2.12] | 1.47% [7.27] | 1.08% [5.78] |

- The mature-minus-introduction spread depends on sentiment: 0.14%, 1.01% and 2.86% a month after low, medium and high Baker-Wurgler sentiment. Introduction-stage firms earn 1.33%, 0.11% and −1.72% a month in those three states; mature firms 1.47%, 1.12% and 1.13%. — [same, Table 8 and text](https://openaccess.city.ac.uk/28332/1/JBF%20Accepted%20Version.pdf) [O]
- The spread is concentrated where arbitrage is hard: 1.56% a month among high-idiosyncratic-volatility stocks versus 0.85% among low; 1.84% falling to 0.69% moving from low to high residual institutional ownership. — [same, section on limits to arbitrage](https://openaccess.city.ac.uk/28332/1/JBF%20Accepted%20Version.pdf) [O]
- Mechanism offered: introduction firms have negative earnings-announcement returns in the four quarters after portfolio formation and mature firms positive ones; analysts' forecast errors are large and negative (too optimistic) for introduction firms. Next-year earnings growth is far more dispersed and right-skewed for introduction firms (5th/50th/95th percentile: −1.16 / 0.11 / 2.54) than for mature firms (−0.29 / 0.05 / 0.46), which lets optimistic forecasts be rationalised. — [same, introduction and Table 7](https://openaccess.city.ac.uk/28332/1/JBF%20Accepted%20Version.pdf) [O]

**Mauboussin & Callahan (2023): stages, transitions and three-year shareholder returns**
- Michael J. Mauboussin and Dan Callahan, "Trading Stages in the Company Life Cycle", Counterpoint Global Insights (Morgan Stanley), 26 September 2023. Sample: Russell 3000 excluding financials and real estate, 1990–2022, more than 65,000 observations. They apply Dickinson's method after three adjustments (stock-based compensation moved to financing; intangible investment moved from operating to investing; purchases and sales of marketable securities removed). — [mirror copy](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]; [official URL, returned 403](https://www.morganstanley.com/im/publication/insights/articles/article_tradingstagesinthecompanylifecycle.pdf)
- Stage profile (Exhibits 5–8): — [same](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]

| Stage | Share of sample | Aggregate adjusted ROIC | Median ROIC | Median age since IPO | Median nominal sales growth, next 3 yrs (annualised) |
|---|---|---|---|---|---|
| Introduction | 6.5% | −3.2% | −7.6% | 6.4 yrs | 10.8% |
| Growth | 38.1% | 9.4% | 11.2% | 7.7 yrs | 9.9% |
| Maturity | 42.6% | 11.5% | 10.3% | 13.8 yrs | 5.4% |
| Shake-out | 6.8% | 4.7% | 3.0% | 13.6 yrs | 3.6% |
| Decline | 6.0% | −9.4% | −13.8% | 10.1 yrs | 4.1% |

- Three-year transition rates, 1990–2022 (rows = starting stage, columns = stage three years later; Exhibit 9): — [same](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]

| Start \ End | Introduction | Growth | Maturity | Shake-out | Decline |
|---|---|---|---|---|---|
| Introduction | 26% | 35% | 15% | 6% | 18% |
| Growth | 5% | 44% | 38% | 7% | 6% |
| Maturity | 2% | 25% | 62% | 8% | 4% |
| Shake-out | 4% | 24% | 51% | 13% | 7% |
| Decline | 12% | 29% | 31% | 10% | 18% |

- Three-year annualised average total shareholder return by start and end stage, 1990–2022 (Exhibit 12): — [same](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]

| Start \ End | Introduction | Growth | Maturity | Shake-out | Decline |
|---|---|---|---|---|---|
| Introduction | 3% | 19% | 8% | −6% | −17% |
| Growth | −5% | 14% | 8% | −4% | −16% |
| Maturity | −3% | 14% | 12% | 3% | −5% |
| Shake-out | 4% | 15% | 13% | 5% | −3% |
| Decline | 4% | 20% | 16% | 5% | −4% |

- By starting stage alone (Exhibit 11, chart; values stated in words only): maturity-stage starters had the highest three-year returns, followed by shake-out and growth; decline-stage starters were "nearly zero"; introduction-stage starters were negative. Growth plus maturity are "roughly 80 percent of the sample". — [same](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]
- The authors' reading: "Anticipating transitions between stages may be hard but offers an opportunity to generate distinctive TSRs"; ending in decline produced −17% to −3% a year "no matter their initial stage"; landing in introduction or shake-out was associated with returns below the Russell 3000. — [same](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]
- Example: Amazon, 1998–2022, spent more than two-thirds of the 25 years in the growth stage, almost 30% in maturity and one year in decline. On adjusted 2022 cash flows (operating +$105.6bn, investing −$145.0bn, financing +$29.3bn) it still classified as growth. — [same, Exhibits 4 and 10](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]
- Cost of capital is U-shaped across stages (high in introduction, low in growth and maturity, high again in shake-out and decline), citing Amin et al. (*Journal of Banking & Finance* 2023) for debt and Hasan et al. (2015, Australian data) for equity. — [same, Exhibit 14](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]

**Vorst & Yohn (2018)**
- Patrick Vorst and Teri Lombardi Yohn, "Life Cycle Models and Forecasting Growth and Profitability", *The Accounting Review* 93(6), 2018, pp. 357–381. Abstract: grouping firms by life-cycle stage improves out-of-sample forecasts of profitability and growth compared with economy-wide or industry models, for short and long horizons; the improvement is greatest for firms in the introduction and decline stages; analysts use life-cycle information inefficiently (managers do not); "life cycle forecasts are associated with year-ahead abnormal stock returns." — [OpenAlex record for DOI 10.2308/accr-52091](https://api.openalex.org/works/doi:10.2308/accr-52091) [O-abs]

**Older life-cycle literature**
- Joseph H. Anthony and K. Ramesh, "Association between accounting performance measures and stock prices: A test of the life cycle hypothesis", *Journal of Accounting and Economics* 15(2–3), 1992, pp. 203–227 (citation confirmed; no abstract available online). — [IDEAS/RePEc record](https://ideas.repec.org/a/eee/jaecon/v15y1992i2-3p203-227.html) [O-abs]
- Harry DeAngelo, Linda DeAngelo and René Stulz, "Dividend policy and the earned/contributed capital mix: a test of the life-cycle theory", *Journal of Financial Economics* 81(2), 2006, pp. 227–254. — [IDEAS/RePEc record](https://ideas.repec.org/a/eee/jfinec/v81y2006i2p227-254.html) [O-abs]
- Working-paper abstract (NBER WP 10599, 2004): the fraction of publicly traded industrial firms paying dividends "is high when the ratio of earned equity to total equity (total assets) is high, and falls with declines in this ratio, becoming near zero when a firm has little or no earned equity"; earned equity matters more than profitability or growth. Had the 25 largest long-standing dividend payers of 2002 not paid dividends, they would have held $1.8 trillion of cash (51% of total assets) instead of $160 billion (6%). — [IDEAS record of NBER WP 10599](https://ideas.repec.org/p/nbr/nberwo/10599.html) [O-abs]

**Damodaran**
- Aswath Damodaran, *The Corporate Life Cycle: Business, Investment, and Management Implications*, Portfolio (Penguin Random House), 2024. Damodaran's own description: "My version of the corporate life cycle is built around six stages with the first stage being an idea business (a start-up) and the last one representing decline and demise." — [Damodaran's blog, post dated 19 August 2024](https://aswathdamodaran.blogspot.com/2024/08/the-corporate-life-cycle-corporate.html) [O]
- The six stage names are Start-Up, Young Growth, High Growth, Mature Growth, Mature Stable and Decline. — [ICAEW review, part 1](https://www.icaew.com/technical/corporate-finance/valuation/articles/the-corporate-life-cycle-business-investment-and-management-implications-part-1-of-2) [S]
- Publication date: Damodaran's slides say the book is available from 20 August 2024; the Australian Penguin listing gives 24 September 2024 (imprint Portfolio, ISBN 9780593545065). — [Damodaran class slides](https://pages.stern.nyu.edu/~adamodar/pptfiles/CLC/CLCclassintro.pdf) [S]; [Penguin Australia](https://www.penguin.com.au/books/the-corporate-life-cycle-9780593545065) [S]
- Damodaran on who holds what: "Early in the life cycle, it is undeniable that traders dominate, and for investors in these companies, even if they are right in their value assessments, winning will require much longer time horizons and stronger stomachs"; deep-value screens tilt a portfolio toward mature and declining companies. — [Damodaran's blog](https://aswathdamodaran.blogspot.com/2024/08/the-corporate-life-cycle-corporate.html) [O]

**Related: asset growth as a proxy for the investment-heavy phase**
- Cooper, Gulen and Schill, "Asset Growth and the Cross-Section of Stock Returns", *Journal of Finance* 63(4), 2008, pp. 1609–1651. Abstract: "Asset growth rates are strong predictors of future abnormal returns", including among large-capitalisation stocks, and asset growth dominates book-to-market, size, lagged returns and accruals as a predictor. The direction is negative: high asset growth is followed by low returns. — [IDEAS/RePEc abstract](https://ideas.repec.org/a/bla/jfinan/v63y2008i4p1609-1651.html) [O-abs]

### Inferences
- Mapping the six phases an investor cares about onto the evidence: **pre-profit / introduction** is the worst place to be on average (zero raw return, −8% to −12% a year of three-factor alpha, and the result is driven by over-optimism that is corrected at earnings announcements); **early and accelerating growth** earns roughly a market return on average (alpha near zero) but contains the best conditional outcomes (stay in growth: 14% a year; arrive in growth from any other stage: 14–20%); **decelerating growth** (growth to maturity) cut the three-year return from 14% to 8% a year in the Morgan Stanley data; **maturity** has the best risk-adjusted average; **decline** is poor on the Morgan Stanley measure (about zero from a decline start; −3% to −17% for those ending there).
- The average-by-stage numbers and the transition numbers say different things. Averages favour mature firms. Transitions favour whoever correctly anticipates a move into growth or maturity. The stage itself is public information; the transition is the forecast.
- The introduction-stage penalty is a sentiment phenomenon: it is absent after low sentiment (introduction firms earn 1.33% a month) and extreme after high sentiment (−1.72% a month). Buying pre-profit companies is a bet that is paid only when they are out of favour.
- The two main sources disagree on decline-stage stocks: Konstantinidi's value-weighted decline portfolio has the highest raw monthly return (1.01%, t = 2.27) while Mauboussin & Callahan report near-zero three-year returns for decline-stage starters. The samples, weighting, holding period and cash-flow adjustments differ (introduction is 17% of Konstantinidi's sample but 6.5% of Morgan Stanley's after moving intangible investment out of operating cash flow), so the two are not directly comparable. Neither shows a reliable positive alpha for decline.

### Gaps
- Dickinson's own return table and sample were not opened (SSRN and the journal both refused access). Recollection only: her sample is 48,369 firm-years for 1989–2005 [M], **UNVERIFIED**.
- Anthony & Ramesh (1992): no abstract online. Recollection: they classify firms by dividend payout, sales growth, capital expenditure and age and find the stock-price response to unexpected sales growth and capital investment declines from the growth to the stagnant stage [M], **UNVERIFIED**.
- The published-journal abstract of DeAngelo, DeAngelo & Stulz (2006) was not available; the figures above are from the 2004 NBER working-paper abstract.
- Cooper, Gulen & Schill magnitudes were not opened. Recollection: an equal-weighted spread of roughly 20% a year between the lowest and highest asset-growth deciles [M], **UNVERIFIED**.
- Morgan Stanley's Exhibit 11 (returns by starting stage) is a chart; exact values are not printed in the text.
- Damodaran's book does not, as far as these sources show, publish returns by stage; it is a framework, not a return study.

---

## 2. Firm age, listing age and returns (Loughran & Ritter; Ritter's updated tables; Fama & French 2004; when the mega-winners delivered)

### Takeaway
Newly listed companies have been poor average investments for the first three years (about 3 percentage points a year behind size-matched seasoned firms), and the shortfall is concentrated in small, unprofitable, non-technology issuers; IPOs that already had $100 million of sales roughly matched the market, and technology IPOs with real revenue beat their style benchmarks. The few eventual giants took decades, not years: the average stock that compounded 25-fold needed about 12 years from its low, and 125-fold about 23 years.

### Cited Findings

**Loughran & Ritter (1995)**
- Tim Loughran and Jay R. Ritter, "The New Issues Puzzle", *Journal of Finance* 50(1), 1995, pp. 23–51. Abstract: for companies issuing stock during 1970–1990, "During the five years after the issue, investors have received average returns of only 5 percent per year for companies going public and only 7 percent per year for companies conducting a seasoned equity offer"; "An investor would have had to invest 44 percent more money in the issuers than in nonissuers of the same size to have the same wealth five years after the offering date"; book-to-market explains only a modest part. — [IDEAS/RePEc abstract](https://ideas.repec.org/a/bla/jfinan/v50y1995i1p23-51.html) [O-abs]
- Sample sizes of 4,753 IPOs and 3,702 seasoned offerings. — [secondary descriptions in search results for the paper](https://econpapers.repec.org/RePEc:bla:jfinan:v:50:y:1995:i:1:p:23-51) [S]

**Ritter's updated long-run tables** (Jay R. Ritter, "Initial Public Offerings: Updated Long-run Statistics", document dated 2 December 2026; tables individually dated). Unless stated: 9,253 operating-company IPOs, 1980–2024, offer price of at least $5, excluding ADRs, REITs, SPACs, closed-end funds, banks and S&Ls; buy-and-hold returns from the **first closing price** to the earlier of the three-year anniversary or delisting, through 31 December 2025; market-adjusted against the CRSP value-weighted index; style-adjusted against a seasoned non-issuer matched on size and book-to-market. — [Ritter, long-run returns PDF](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]

- By pre-IPO trailing sales in 2025 dollars (Table 16, updated 16 Feb 2026): — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]

| Sales | No. of IPOs | First-day return | 3-yr buy-and-hold | Market-adjusted | Style-adjusted |
|---|---|---|---|---|---|
| under $10m | 1,739 | 23.6% | −16.2% | −52.3% | −34.0% |
| $10–20m | 647 | 28.0% | 0.0% | −35.8% | −20.6% |
| $20–50m | 1,362 | 24.7% | 12.5% | −30.1% | −9.6% |
| $50–100m | 1,395 | 18.9% | 27.6% | −15.3% | −4.6% |
| $100–500m | 2,610 | 15.5% | 39.1% | −2.6% | 5.4% |
| $500m and up | 1,500 | 10.3% | 31.8% | −4.4% | −3.0% |
| under $100m | 5,143 | 23.2% | 5.3% | −34.3% | −17.9% |
| $100m and up | 4,110 | 13.6% | 36.4% | −3.2% | 2.3% |
| $1bn and up (Table 16a) | 866 | 9.8% | 32.4% | −2.1% | 0.6% |
| All 1980–2024 | 9,253 | 18.9% | 19.1% | −20.5% | −8.9% |

- Ritter's own conversion: a −20.5% three-year market-adjusted return equals about −5.5% a year over an average holding period of 2.8 years. — [same, note to Table 16a](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]
- By profitability, trailing-twelve-month EPS before the IPO (Table 16b): — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]

| Group | No. | First-day | 3-yr buy-and-hold | Market-adjusted | Style-adjusted |
|---|---|---|---|---|---|
| Unprofitable, all | 3,926 | 26.5% | −0.5% | −30.7% | −23.4% |
| Profitable, all | 5,327 | 13.3% | 33.6% | −13.0% | 1.8% |
| Unprofitable, sales under $100m | 2,880 | 29.1% | −10.3% | −40.9% | −29.6% |
| Profitable, sales under $100m | 2,263 | 15.6% | 25.2% | −25.9% | −3.0% |
| Unprofitable, sales over $100m | 1,046 | 19.4% | 26.2% | −2.7% | −6.6% |
| Profitable, sales over $100m | 3,064 | 11.6% | 39.9% | −3.4% | 5.4% |

- Technology versus non-technology, excluding the internet-bubble years 1999–2000 (Table 16d, IPOs 1980–2023, updated 4 April 2025; tech excludes biotech): — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]

| Group | No. | First-day | 3-yr buy-and-hold | Market-adjusted | Style-adjusted |
|---|---|---|---|---|---|
| Tech, all | 2,689 | 19.8% | 42.3% | −5.1% | 15.1% |
| Non-tech, all | 5,636 | 11.6% | 19.4% | −25.6% | −12.5% |
| Tech, sales under $100m | 1,726 | 20.0% | 36.4% | −15.6% | 9.9% |
| Non-tech, sales under $100m | 2,788 | 13.7% | 3.5% | −42.6% | −23.4% |
| Tech, sales over $100m | 963 | 19.6% | 53.1% | 13.7% | 24.4% |
| Non-tech, sales over $100m | 2,848 | 9.5% | 35.0% | −9.0% | −1.9% |
| Tech, unprofitable, sales under $100m | 789 | 22.8% | 28.4% | −19.2% | 3.6% |
| Non-tech, unprofitable, sales under $100m | 1,499 | 15.1% | −7.7% | −48.8% | −33.1% |
| Tech, unprofitable, sales over $100m | 417 | 23.7% | 41.2% | 11.1% | 15.7% |
| Tech, profitable, sales over $100m | 546 | 16.5% | 62.2% | 15.6% | 30.9% |

- Including the bubble (Table 16f Panel B, 1980–2024, from first close): tech 3,334 IPOs, first-day 31.2%, three-year 21.8%, market-adjusted −12.7%, style-adjusted −0.4%; non-tech 5,919 IPOs, 12.0%, 17.6%, −24.9%, −13.7%. Bought at the offer price instead (Panel A), tech IPOs returned 50.1% (market-adjusted +15.6%). — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]
- By cohort (Table 19, updated 16 Feb 2026; columns: number, first-day return, average first-year return, three-year buy-and-hold, market-adjusted, style-adjusted): 1980–1989: 2,047 / 7.2% / 3.4% / 22.5% / −22.6% / 2.2%. 1990–1998: 3,616 / 14.8% / 14.0% / 39.7% / −21.0% / −0.1%. 1999–2000: 856 / 64.6% / −11.2% / −53.1% / −31.8% / −58.9%. 2001–2010: 1,010 / 11.6% / 6.7% / 17.1% / 2.2% / −7.6%. 2011–2024: 1,724 / 23.0% / −1.7% / 9.1% / −24.7% / −16.4%. — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]
- Small-sales IPOs got worse after 2000 (Table 19a): sales of $100m or less: 1980–2000 three-year return 9.2% (market-adjusted −34.1%), 2001–2024 −7.3% (−34.9%, style-adjusted −29.9%); sales above $100m: 41.8% (−5.9%) and 27.3% (+1.2%). — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]
- Venture-backed, split by sales (Table 18a): VC-backed with sales under $100m: 2,655 IPOs, three-year 10.3%, market-adjusted −23.5%; VC-backed with sales over $100m: 1,078 IPOs, 49.3%, +11.0% (style-adjusted +13.7%). Since 1999 (Table 18c, 3,590 IPOs 1999–2024): VC-backed tech 1,042 IPOs, first-day 54.3%, three-year −13.0%, market-adjusted −19.6%; VC-backed life science 609 IPOs, 2.0%, −23.8%. — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]
- **Returns by year since listing** (Table 20-1, updated 7 July 2026; IPOs 1980–2024, equally weighted, annual rebalancing; "size-matched" = seasoned non-issuer of the same market cap): — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]

| | First 6 months | Second 6 months | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 | Geometric mean, yrs 1–5 |
|---|---|---|---|---|---|---|---|---|
| IPO firms | 4.9% | −0.0% | 5.6% | 5.8% | 11.8% | 20.5% | 10.0% | 10.6% |
| Size-matched | 5.5% | 5.5% | 11.4% | 13.7% | 15.6% | 16.3% | 12.5% | 13.9% |
| Difference | −0.6% | −5.5% | −5.8% | −7.9% | −3.8% | +4.2% | −2.5% | −3.3% |
| Difference vs size-and-B/M match | +0.6% | −4.0% | −2.8% | −6.8% | −0.8% | +3.7% | −2.4% | −1.9% |
| IPOs remaining | 9,254 | 9,231 | 9,254 | 9,030 | 8,278 | 7,359 | 6,325 | |

- The same table by cohort, IPO return minus size-matched, years 1 to 5: 1980–1989: −3.6, −7.0, −4.6, −5.0, −2.0. 1990–1999: −0.9, −10.0, −7.1, +5.2, −2.9. 2000–2009: −19.7, −5.5, +10.9, +10.9, −0.8. 2010–2024: −9.4, −5.9, −5.8, +8.1, −3.9 (percentage points). — [same, Tables 20-2 to 20-5](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]
- Internal inconsistency to note: the headline sentence above Table 20 says IPOs underperformed same-size firms "by an average of 3.6% per year" and size-and-B/M matches by 2.1%, while the table's geometric-mean differences are −3.3% and −1.9%. — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]
- Distribution (Table 16e, 9,195 IPOs 1975–2021, from first close): over **five** years the mean buy-and-hold return is 37.8% and the median −32.0%; 42.6% of IPOs lost more than half, 60.6% had a negative return, 18.9% more than doubled, and 98 IPOs (1.1%) returned more than 1,000%. Over three years 38.5% lost more than half and 162 IPOs (1.8%) returned more than 500%. For the 4,112 IPOs with at least $100m of sales the five-year median is −1.2%. — [same](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]

**Who goes public, and how old** (Jay R. Ritter, "Initial Public Offerings: Technology Stock IPOs", dated 4 December 2026)
- Median age at IPO (IPO year minus founding year): 8 years in 1980–1989, 9 in 1990–1998, 5 in 1999–2000, 11 in 2001–2025; 9 over 1980–2025 (9,345 IPOs). — [Ritter, tech IPO PDF, Table 4](https://site.warrington.ufl.edu/ritter/files/IPOs-Tech.pdf) [O]
- Share of IPOs with negative trailing earnings: 19% in 1980–1989, 32% in 1990–1998, 78% in 1999–2000, 46% in 2001–2010, 70% in 2011–2025; single-year peaks of 81% (2000 and 2018) and 80% (2020). — [same, Table 9](https://site.warrington.ufl.edu/ritter/files/IPOs-Tech.pdf) [O]
- Technology IPOs: median price-to-sales at the first close was 43.0 in 1999 and 49.5 in 2000 (median age 4 and 5 years; 14% and 13% profitable), 21.8 in 2020 and 17.8 in 2021 (median age 12; 21% and 22% profitable), against 7.4 for 1980–2025 as a whole. — [same, Table 4a](https://site.warrington.ufl.edu/ritter/files/IPOs-Tech.pdf) [O]

**Fama & French (2004)**
- Eugene F. Fama and Kenneth R. French, "New lists: Fundamentals and survival rates", *Journal of Financial Economics* 73(2), 2004, pp. 229–269. — [IDEAS/RePEc record](https://ideas.repec.org/a/eee/jfinec/v73y2004i2p229-269.html) [O-abs]
- New firms listed on major US markets rose from 156 a year in 1973–1979 to 549 a year in 1980–2001; the cross-section of new-list profitability became progressively more left-skewed and growth more right-skewed; "The result is a sharp decline in survival rates"; attributed to a lower cost of equity that let weaker firms and firms with more distant payoffs list. — [published abstract as quoted in search results](https://ideas.repec.org/a/eee/jfinec/v73y2004i2p229-269.html) [S]
- Working-paper abstract (2001 draft, "Newly Listed Firms: Fundamentals, Survival Rates, and Returns"): after 1979 new lists have high asset growth "but their profitability declines and remains low for at least five years after listing"; they "become less likely to survive, primarily because of delisting for poor performance"; for 1926–2000 and for Nasdaq 1973–2000, "value-weight and equal-weight new list returns are close to benchmark returns"; for 1980–2000, "equal-weight new list returns are low, but value-weight returns are again close to benchmark returns." — [Kenneth French's working-papers page](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/working_papers.html) [O-abs]

**Economics after listing**
- For companies that went public in 1990–2022, the median spread between return on invested capital and cost of capital was highest at the IPO date and narrowed before stabilising around year five, the opposite of the textbook life-cycle picture. — [Mauboussin & Callahan 2023, Exhibit 2, mirror](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]
- Median age at IPO rose from 7.9 years (1976–2000) to 9.5 years (2001–2022), so more of a company's value creation now happens before listing. — [search-result summary of Mauboussin & Callahan, "Birth, Death, and Wealth Creation"](https://www.morganstanley.com/im/en-us/financial-advisor/insights/articles/birth-death-and-wealth-creation.html) [S]; repeated in a [podcast transcript discussing the report](https://acquirersmultiple.com/2023/08/factors-influencing-the-success-and-longevity-of-public-companies/) [O, secondary]

**How long the eventual mega-winners took**
- Hendrik Bessembinder, "Long-Run Stock Market Returns: Probabilities of Big Gains and Post-Event Returns" (SSRN 3873010; earlier title "Stock Market Winners: Conditional Probabilities, Elapsed Times, and Post-Event Returns"). Sample: 25,775 CRSP common stocks, January 1973–December 2020. — [copy of the SSRN paper](https://r.jordan.im/download/investing/bessembinder2021-2.pdf) [O-mirror]; [SSRN](https://ssrn.com/abstract=3873010)
- 11,442 stocks (44.39%) reached a 5-fold gain from a prior low at some point; 3,306 (12.83% of the sample) reached 25-fold; 955 (3.71%) reached 125-fold; 271 (1.05%) reached 625-fold. Conditional on reaching one multiple, the within-sample probability of reaching the next was a stable 28–29%. (The paper prints 12.38% in one place and 12.83% in another; 3,306 / 25,775 = 12.83%.) — [same](https://r.jordan.im/download/investing/bessembinder2021-2.pdf) [O-mirror]
- Elapsed time from the prior low, full sample means: 45 months to 5-fold, 143 months to 25-fold, 271 months to 125-fold, 375 months to 625-fold. The fastest tenth went from 5-fold to 25-fold in 20 months, from 25- to 125-fold in 36 months and from 125- to 625-fold in 46 months; the slowest tenth took 236 months for the last step. — [same](https://r.jordan.im/download/investing/bessembinder2021-2.pdf) [O-mirror]
- For the 3,615 stocks worth at least $500 million (2020 dollars) when they hit 5-fold, the conditional probabilities of going on to 25-, 125- and 625-fold were 29.82%, 9.68% and 2.43%, more than twice the full-sample rates. 88 such stocks reached 625-fold; only 16 did every step within ten years of the previous one, and ten of those 16 hit 625-fold in 1998 or 1999. — [same](https://r.jordan.im/download/investing/bessembinder2021-2.pdf) [O-mirror]
- Example given: Apple (first full month in CRSP January 1981) reached 5-fold in February 1987, 25-fold in January 2005, 125-fold in October 2007 and 625-fold in February 2015, all measured from its June 1982 low. — [same, footnote 7](https://r.jordan.im/download/investing/bessembinder2021-2.pdf) [O-mirror]
- The gains were spread out: for 25-fold events, 48.35% of the cumulative market-adjusted gain in the ten-year window had accrued before the final twelve months. — [same](https://r.jordan.im/download/investing/bessembinder2021-2.pdf) [O-mirror]
- After the event there was no edge: value-weighted market-adjusted geometric mean annual return over the following ten years was −0.25% after 5-fold, +0.34% after 25-fold, −0.74% after 125-fold and +1.61% after 625-fold (88 events). Bessembinder's conclusion: the apparent long-run momentum of winners "is simply attributable to look-ahead bias", and equally there is no evidence that such stocks become overvalued on average. — [same](https://r.jordan.im/download/investing/bessembinder2021-2.pdf) [O-mirror]
- Lifetime view: of 29,078 CRSP common stocks, December 1925–December 2023, 51.6% had negative cumulative returns; seventeen delivered more than five million percent; the annualised return of those seventeen averaged only 13.47%, "thereby affirming the importance of 'time in the market'"; the highest annualised return for any stock with at least 20 years of data was Nvidia's 33.38%. — [abstract of Bessembinder 2024, "Which U.S. Stocks Generated the Highest Long-Term Returns?", quoted at Marginal Revolution](https://marginalrevolution.com/marginalrevolution/2024/09/which-u-s-stocks-generated-the-highest-long-term-returns.html) [O-abs]; [SSRN 4897069](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4897069)

### Inferences
- The "new issues puzzle" is mostly a pre-revenue, pre-profit, small-company puzzle. Ritter's cells run from −48.8% market-adjusted (unprofitable non-tech with under $100m of sales) to +15.6% (profitable tech with over $100m). Company stage at listing, measured by sales and profits, sorts outcomes far better than the fact of being newly listed.
- In event time, listing age hurts in years one to three and stops hurting in year four: the fourth-year return of surviving IPOs beat size-matched firms in every cohort since 1990 (+5.2, +10.9, +8.1 points). A plausible reading is that by year four lock-ups, follow-on selling and the first growth disappointments are behind the survivors. The fourth-year number is conditional on surviving three years, so it is not a tradable 4-year-ahead forecast.
- The losses are front-loaded and the giant gains are back-loaded. Half of IPOs lose money over five years and four in ten lose more than half, while a 125-fold winner has typically needed more than two decades from its low. An investor does not need to buy at the IPO to capture most of a mega-winner's gain; Apple's 25-fold point came 24 years after listing and it then multiplied 25-fold again within about ten years.
- Each 5-fold step has had roughly a three-in-ten chance of being followed by another, and stocks that had already done it showed no abnormal return afterwards. Past multiples are not a selection signal by themselves.
- Since the median IPO is now older (11 years post-2000 versus 8–9 before) and 70% of 2011–2025 IPOs were unprofitable, the public market today receives companies that are older yet more often still loss-making than in the 1980s and 1990s. The 2011–2024 cohort's −24.7% three-year market-adjusted return is consistent with that mix.

### Gaps
- Ritter's "age" file contains median ages and counts only; I found no table of long-run returns sorted by company age at IPO in the documents opened. Recollection: Ritter (1991, *Journal of Finance*) reported worse long-run performance for younger IPO firms [M], **UNVERIFIED**.
- Fama & French (2004) survival rates by cohort were not opened. Recollection: ten-year survival of new lists fell from roughly 60% for the 1973 cohort to under 40% for cohorts around 1990 [M], **UNVERIFIED**.
- The Loughran & Ritter sample sizes (4,753 IPOs, 3,702 SEOs) are from search snippets, not the paper.
- I found no study that measures, for the top wealth creators specifically, what fraction of lifetime shareholder wealth was created in each year since listing. Bessembinder's elapsed-time paper is the closest substitute.

---

## 3. Bessembinder's "Extreme Stock Market Performers" I–IV (2020) and "Which U.S. Stocks Generated the Highest Long-Term Returns?" (2024)

### Takeaway
The best decade-horizon stock returns came disproportionately from younger, R&D-heavy firms that had suffered a deep drawdown in the previous decade and that then grew assets and cash quickly while becoming more profitable; the best dollar wealth creators were older and steadier. These traits are statistically significant but explain only about 2% of the variation in next-decade returns, and technology stocks as a group appear more often among the worst decade performers than among the best.

### Cited Findings
- The four papers were posted on SSRN in July 2020 and sponsored by Baillie Gifford: Part I "Expect Some Drawdowns" (SSRN 3657604), Part II "Do Technology Stocks Dominate?" (3657609), Part III "What are their Observable Characteristics?" (3657611), Part IV "Can Observable Characteristics Forecast Outcomes?" (3657612). The SSRN pages returned HTTP 403; the abstracts below were read from the bibliographic records. — [CXO Advisory listing of the four SSRN links](https://www.cxoadvisory.com/equity-premium/behaviors-and-characteristics-of-top-stocks/) [O]; [Baillie Gifford summary](https://media.bailliegifford.com/mws/affgqguh/20240531102652_lessons-from-bessembinder-pdf.pdf) [O]
- **Part I, abstract:** covers all publicly listed US common stocks in each of the seven decades since 1950. For the 100 most successful stock/decades by shareholder wealth creation, "even within the highly successful decade, shareholders experienced draw-downs that lasted an average of 10 months and involved an average loss of 32.5%. During the immediately preceding decade, draw-downs for these highly successful stocks lasted an average of 22 months and involved an average cumulative loss of 51.6%." — [Semantic Scholar record of SSRN 3657604](https://api.semanticscholar.org/graph/v1/paper/DOI:10.2139/ssrn.3657604?fields=title,abstract,year) [O-abs]; [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3657604)
- **Part II, abstract:** "Technology stocks as a group are more likely to appear on a list of the worst rather than best performers. Telecommunications, Healthcare/Pharmaceutical, and Energy firms are disproportionately represented among those with the best decade-horizon stock returns, though Telecommunications stocks are also more likely to appear among the investments with the worst decade-horizon stock returns." — [Semantic Scholar record of SSRN 3657609](https://api.semanticscholar.org/graph/v1/paper/DOI:10.2139/ssrn.3657609?fields=title,abstract,year) [O-abs]; [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3657609)
- **Part III, abstract (characteristics measured in the same decade as the performance):** "top-performing firms have rapid asset growth, and in particular have strong cash accumulation. Top-performing firms are more profitable on average, despite higher R&D spending. Top performing firms in terms of accumulated rates of return tend to be younger and have more volatile returns as compared to more ordinary firms, while top performing firms in terms of dollar shareholder wealth creation tend to be older and do not have particularly volatile returns. The skewness of monthly returns does not have significant explanatory power". — [Semantic Scholar record of SSRN 3657611](https://api.semanticscholar.org/graph/v1/paper/DOI:10.2139/ssrn.3657611?fields=title,abstract,year) [O-abs]; [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3657611)
- **Part IV, abstract (characteristics measured in the prior decade, decades from 1960 to 2019):** "Firms with the highest decade-horizon stock market returns tended to be younger, had larger draw-downs the prior decade, and had higher prior-decade R&D spending, as compared to more typical firms. Firms with the worst decade-horizon stock market returns tended to be more levered at the end of the prior decade, were less profitable and had lower R&D spending during the prior decade, and had more volatile prior-decade stocks returns". — [Semantic Scholar record of SSRN 3657612](https://api.semanticscholar.org/graph/v1/paper/DOI:10.2139/ssrn.3657612?fields=title,abstract,year) [O-abs]; [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3657612)
- Magnitudes from Part IV as reported by Joachim Klement (secondary), comparing the 200 best and 200 worst stocks per decade with the average firm. Future top performers: prior-decade R&D of 4.8% of total assets versus 2.8%; prior-decade maximum drawdown of 81% versus 70%. Future worst performers: prior-decade income-to-assets of −10.1% versus 1.1%; growth of intangible and other non-traditional assets 19.6% versus 8.6%; debt-to-assets 58% versus 50% at the start of the decade; prior-decade equity issuance of 26% of assets versus 9%. — [Klement on Investing, "Finding the next Amazon"](https://klementoninvesting.substack.com/p/finding-the-next-amazon) [O, secondary]
- Explanatory power: "the characteristics he investigated only explained about 2% of the cross-section of returns over the subsequent decade. 98% of the differences in returns remained unexplained." — [Klement](https://klementoninvesting.substack.com/p/finding-the-next-amazon) [O, secondary]; the same "more than 98% ... unexplained" appears in [CXO Advisory's summary](https://www.cxoadvisory.com/equity-premium/behaviors-and-characteristics-of-top-stocks/) [O, partly paywalled]
- Baillie Gifford's summary of the series: 26,285 firm/decades analysed, 1950–2019; 22 fundamental metrics examined. Among the top 200 wealth creators, sector representation relative to the rest of the data set was energy +183%, utilities +155%, telecommunications +86%, technology −37%. — [Baillie Gifford, "Lessons from Bessembinder"](https://media.bailliegifford.com/mws/affgqguh/20240531102652_lessons-from-bessembinder-pdf.pdf) [O, sponsor's summary]
- Same document, individual cases: Apple, January 1981–December 2019, generated $1.64 trillion of shareholder wealth with drawdowns of 74% (May–August 1983), 80% (February 1992–December 1997) and 79% (March 2000–March 2003); Amazon, from 1997 to December 2019, generated $865 billion with a 93% drawdown to September 2001, 45% (November 2005–July 2006) and 56% (September 2007–November 2008). — [Baillie Gifford](https://media.bailliegifford.com/mws/affgqguh/20240531102652_lessons-from-bessembinder-pdf.pdf) [O, sponsor's summary]
- **2024 paper** (SSRN 4897069, July 2024): see the lifetime figures in section 2 (29,078 stocks; 51.6% negative; top seventeen averaged 13.47% a year; Nvidia 33.38% a year, the highest for any stock with 20 or more years of data). The top cumulative return was Altria's 265 million percent. — [abstract quoted at Marginal Revolution](https://marginalrevolution.com/marginalrevolution/2024/09/which-u-s-stocks-generated-the-highest-long-term-returns.html) [O-abs]

### Inferences
- Two different populations are "top performers". By rate of return: young, volatile, R&D-intensive, usually coming out of a bad decade. By dollars: old, large and not especially volatile. A framework that hunts for the first group is in the early-growth or re-acceleration phase; one that holds the second group is in mature growth.
- The prior-decade drawdown result (81% versus 70%; 51.6% average loss for the top-100 wealth creators the decade before) says that the best decade often starts from a wreck. That is consistent with the Morgan Stanley transition table, where decline-to-growth was the single best cell (20% a year).
- The worst-performer profile (loss-making, levered, issuing a lot of equity, piling up intangibles) is the same profile as Dickinson's introduction stage and Ritter's unprofitable small-sales IPO. Three independent data sets point to the same phase as the one to avoid on average.
- An R-squared near 2% means the traits shift odds; they do not identify winners. Bessembinder himself does not test a tradable portfolio, and there are only six or seven non-overlapping decades.

### Gaps
- None of the four full papers could be opened (SSRN 403; Baillie Gifford's short links are dead). The Part IV magnitudes come from one secondary writer and were not checked against the paper's tables.
- Firm-age figures (how much younger, in years) and the asset-growth and income-growth figures for top performers were not found in any accessible source.
- The 2024 paper's full text and spreadsheet of top stocks were not opened; characteristics of the top stocks "in the decade before and during their best decade" are covered by Parts III and IV, not by the 2024 paper, which ranks lifetime compound returns.
- Sample-period wording differs: Parts I–III say decades since 1950; Part IV's abstract says 1960 to 2019 (it needs a prior decade of data).

---

## 4. Fade base rates: persistence of growth and profitability, corporate longevity

### Takeaway
Sales growth fades fast and almost completely: its year-to-year correlation is about 0.3 and falls below 0.2 over three to five years, only about 4–5% of large companies sustained 20% real growth for ten years (18% of the smallest decile), and one-year earnings growth has essentially no persistence. Profitability fades more slowly and by sector (about 38% of the gap closes each year on average; consumer franchises hold best, commodity businesses worst), and a listed company's half-life is about ten years whatever its age.

### Cited Findings

**Mauboussin, Callahan & Majd, "The Base Rate Book" (Credit Suisse, 26 September 2016)**
- Sample for the sales-growth chapter: the top 1,000 **global** companies by market capitalisation, 1950–2015, about 60% of global market cap, dead companies included, all figures inflation-adjusted to 2015 dollars. It is not a US-only sample. — [copy of the report](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- Full universe, real sales growth (Exhibit 2): mean / median compound annual growth of 14.8% / 5.8% over one year, 8.1% / 5.4% over three, 6.9% / 5.2% over five and 5.8% / 4.9% over ten; standard deviation 18.7% over three years and 8.0% over ten. Observations: 56,883 one-year, 53,266 three-year, 49,874 five-year, 41,645 ten-year. — [same](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- Share of ten-year observations by real growth rate (full universe): 20–25%: 2.0%; 25–30%: 1.1%; 30–35%: 0.6%; 35–40%: 0.3%; 40–45%: 0.2%; above 45%: 0.3%. Summing the printed counts, 1,852 of 41,645 (4.4%) grew 20% or more a year for ten years and 578 (1.4%) grew 30% or more. Over one year, 5.5% grew more than 45%. — [same, Exhibit 2; sums are mine](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- By starting size (Exhibit 4), median real sales growth over 1 / 3 / 5 / 10 years: — [same](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]

| Starting sales (2015 $) | 1-yr | 3-yr | 5-yr | 10-yr | Share above 45% a year for 10 yrs |
|---|---|---|---|---|---|
| $0–325m | 12.1% | 11.7% | 11.2% | 9.8% | 2.1% |
| $325–700m | 8.2% | 7.5% | 7.3% | 6.7% | 0.1% |
| $700–1,250m | 7.1% | 6.8% | 6.4% | 5.7% | 0.0% |
| $1,250–2,000m | 6.8% | 6.2% | 5.7% | 5.1% | 0.1% |
| $2,000–3,000m | 6.0% | 5.4% | 5.1% | 4.5% | 0.0% |
| $3,000–4,500m | 5.4% | 5.0% | 4.7% | 4.1% | 0.0% |
| $4,500–7,000m | 5.1% | 4.4% | 4.1% | 3.7% | 0.0% |
| $7,000–12,000m | 4.3% | 3.7% | 3.5% | 3.2% | 0.0% |
| $12,000–25,000m | 3.4% | 3.0% | 2.9% | 2.7% | 0.1% |
| over $25,000m | 2.7% | 2.2% | 2.0% | 1.8% | 0.0% |
| over $50,000m | 2.1% | 1.5% | 1.5% | 1.1% | 0.0% |

- In the smallest decile ($0–325m), 18.1% of companies grew 20% or more a year for ten years (6.2 + 4.2 + 2.7 + 1.8 + 1.1 + 2.1) and 15.1% grew more than 45% in a single year; the mean ten-year growth rate was 12.6% against a median of 9.8%. — [same, Exhibit 4; sum is mine](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- Worked example in the report: in February 2015 Tesla's chief executive hoped for 50% annual sales growth for a decade from about $6bn; in the $4.5–7bn reference class no company achieved more than 45% for ten years, and 30–35% was achieved by one-fifth of 1%. — [same](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- Persistence: the correlation of one year's sales growth with the next is 0.30 (about 55,000 company-years); for rolling three- and five-year growth rates it is 0.17 and 0.19 (read from the chart labels in Exhibit 9, in that order). The authors' instruction: for forecasts of three years or longer the reference-class median "should receive the majority of the weight". — [same, Exhibits 8–9](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- Growth and returns: the correlation between sales growth and total shareholder return over the same period is 0.20 for one year, 0.25 for three and 0.28 for five. — [same, Exhibit 7](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- Earnings: "earnings growth rates are not very persistent"; the correlation of one-year net income growth rates is −0.05; "Sales growth is more persistent than earnings growth". — [same, earnings-growth chapter, Exhibit 9](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- Size effect: "as firm size increases the mean and median growth rates decline, as does the standard deviation of the growth rates." — [same](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- Profitability fade by sector (cash flow return on investment, CFROI; global companies above $250m market cap, 1983–2015): four-year correlation of CFROI is 0.78 for consumer staples, 0.67 consumer discretionary, 0.64 health care, 0.62 industrials, 0.57 utilities, 0.55 telecommunication services, 0.50 information technology, 0.43 financials, 0.41 materials and 0.35 energy. One-year correlations are 0.89 for staples and 0.64 for energy. A CFROI 10 points above the sector average is expected to be 7.8 points above after four years at r = 0.78 and 3.5 points at r = 0.35. — [same, Exhibits 7–9 of the introduction](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- Gross profitability (gross profit over assets) is very persistent: correlation of 0.89 three years ahead and 0.82 five years ahead. — [same, gross-profitability chapter](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]
- "About one-half of all public companies cease to exist within ten years of being listed." — [same](https://josephnoko.com/wp-content/uploads/2024/04/The-Base-Rate-Book-Michael-Mauboussin.pdf) [O-mirror]

**Fama & French (2000)**
- Eugene F. Fama and Kenneth R. French, "Forecasting Profitability and Earnings", *Journal of Business* 73(2), 2000, pp. 161–175. Abstract: "In a simple partial adjustment model, the estimated rate of mean reversion is about 38% per year"; "mean reversion is faster when profitability is below its mean and when it is further from its mean in either direction." — [IDEAS/RePEc abstract](https://ideas.repec.org/a/ucp/jnlbus/v73y2000i2p161-75.html) [O-abs]

**Fade by life-cycle stage**
- Dickinson (2011): profitability does not converge across stages; a 7-point RNOA gap between mature and decline firms remains after five years. — [abstract](https://academicnewsletter.sufe.edu.cn/info/415904) [O-abs]
- Only 44% of growth-stage companies are still in the growth stage three years later; 38% have moved to maturity, 7% to shake-out, 6% to decline and 5% back to introduction. Maturity is stickier: 62% remain. — [Mauboussin & Callahan 2023, Exhibit 9, mirror](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]
- Median nominal sales growth over the next three years falls from 10.8% (introduction) and 9.9% (growth) to 5.4% (maturity) and 3.6% (shake-out). — [same, Exhibit 7](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]

**Corporate longevity**
- Madeleine I. G. Daepp, Marcus J. Hamilton, Geoffrey B. West and Luís M. A. Bettencourt, "The mortality of companies", *Journal of the Royal Society Interface* 12(106), 2015. Abstract: more than 25,000 publicly traded North American companies, 1950–2009; "the mortality of publicly traded companies manifests an approximately constant hazard rate over long periods of observation. This regularity indicates that mortality rates are independent of a company's age"; "the typical half-life of a publicly traded company is about a decade, regardless of business sector." — [DOI 10.1098/rsif.2015.0120](https://doi.org/10.1098/rsif.2015.0120), abstract read via the Europe PMC record for PMID 25833247 [O-abs]
- Data are from Compustat; a firm's risk of dying in the next year "had nothing to do with how long it had already been in business or what kinds of products it produced." "Death" here means leaving the list of public companies, mostly through merger or acquisition. — [Santa Fe Institute news release](https://www.santafe.edu/news-center/news/sfi-scientists-find-predictive-rule-company-mortality) [O]
- A 2021 study in *Business History* ("Death on the Stock Exchange") reports the half-life as "remarkably stable" over 1948–2018. — [search-result summary](https://www.jbs.cam.ac.uk/insight/2021/corporate-darwinism/) [S]
- Mauboussin & Callahan, "Birth, Death, and Wealth Creation" (Counterpoint Global, 2023), as relayed in a podcast discussion of the report: public companies have a half-life of about 10 years; mergers and acquisitions explain more than half of exits; delisting for cause is about 39% of "deaths" and voluntary delisting about 2%; there are nearly 3,100 fewer US-listed companies than at the 1996 peak; the average S&P 500 company was 12 years old in 1996 and 20 at the time of the report; one cited study found 41% of companies listed in a hot IPO market had delisted within five years. — [The Acquirers Podcast transcript](https://acquirersmultiple.com/2023/08/factors-influencing-the-success-and-longevity-of-public-companies/) [O, secondary]; [official report page, returned 403](https://www.morganstanley.com/im/en-us/financial-advisor/insights/articles/birth-death-and-wealth-creation.html)
- Same report: "nearly 60%" of companies failed to create value and about 2% produced more than $50 trillion of the $55.1 trillion net wealth created (Bessembinder data to December 2022). — [search-result summaries of the report](https://marcellus.in/story/birth-death-and-wealth-creation/) [S]

### Inferences
- A useful rule of thumb from the correlations: forecast next year's above-median sales growth as roughly 30% of this year's excess, and a three-to-five-year excess as under 20% of the trailing excess. A market price that capitalises ten years of 20%-plus growth is implicitly betting on a 4-in-100 outcome for a typical large company, and about 18-in-100 for a company starting below roughly $325m of sales.
- Growth is much less persistent than profitability. A high return on capital is a better-founded long-duration assumption (four-year correlations of 0.5–0.8) than a high growth rate (0.17–0.19). For technology the four-year CFROI correlation (0.50) is in the lower half, so even profitability advantages fade faster there than in consumer franchises.
- The half-life result means age gives no protection: an old listed company is as likely to disappear in the next year as a young one. But most disappearance is acquisition, typically at a premium, so "mortality" is not the same as shareholder loss.
- The growth stage itself has a half-life of under three years in the Morgan Stanley data (44% still there after three years). Since growth-to-maturity cut returns from 14% to 8% a year, the fade of the growth phase is where much of the valuation risk sits.

### Gaps
- The Base Rate Book's sample is global and large-cap; I found no equivalent US-only table. The base rates by starting growth rate (persistence conditional on how fast a company was already growing, as opposed to its size) were not located in the chapter read.
- "Competitive advantage period" and explicit ROIC-fade schedules by starting quintile: the report's CFROI quintile charts were not extracted (chart values are not in the text layer).
- The primary "Birth, Death, and Wealth Creation" PDF could not be opened; all its figures above are second-hand and should be checked before quoting. The exact publication date (2023) was not verified from the document.
- Daepp et al.'s breakdown of causes of death (share by merger, bankruptcy, etc.) was not read from the paper.

---

## 5. Growth inflections and returns (earnings acceleration, the "torpedo", multiples as growth slows)

### Takeaway
The market under-reacts to acceleration and over-pays for expected growth. A long-short portfolio on the change in quarterly earnings growth earned about 1.8% in the month after the announcement (1972–2015), rising to 2.6% when "acceleration" means two consecutive positive-growth quarters and "deceleration" means growth turning negative. Stocks priced for high growth fall disproportionately on a miss, and IPOs bought at more than 20 times sales have lost to the market on average even when the company already had $100 million of revenue.

### Cited Findings

**He & Narayanamoorthy: earnings acceleration**
- Shuoyuan He and Ganapathi (Gans) Narayanamoorthy, "Earnings acceleration and stock returns", *Journal of Accounting and Economics* 69(1), 2020. Published abstract: earnings acceleration, "defined as the quarter-over-quarter change in earnings growth, has significant explanatory power for future excess returns", robust to known anomalies and risk controls; investors appear to assume a seasonal random walk for quarterly earnings and miss the implications for future growth; the excess returns "can be enhanced further by focusing on profit firms, low earnings volatility firms and on specific patterns of earnings acceleration." — [Semantic Scholar record for DOI 10.1016/j.jacceco.2019.101238](https://api.semanticscholar.org/graph/v1/paper/DOI:10.1016/j.jacceco.2019.101238?fields=title,abstract,year,venue) [O-abs]; [IDEAS record, vol. 69(1)](https://ideas.repec.org/a/eee/jaecon/v69y2020i1s0165410119300333.html) [S]
- Working-paper version (draft of March 2018), figures: 377,907 firm-quarters, 8,824 firms, 176 fiscal quarters, 1972–2015. Earnings growth is the seasonally differenced quarterly EPS (quarter t minus quarter t−4), scaled; acceleration is growth in quarter t minus growth in quarter t−1. Long the top decile and short the bottom decile, starting two days after the earnings announcement: market-adjusted 1.8% over one month and 3.4% over one quarter, "which translates to annualized returns in excess of 23% (14%)". — [working paper hosted by NAAIM](https://www.naaim.org/wp-content/uploads/2018/05/2018_00M_Earnings-Acceleration-and-Stock-Returns_NAAIM-Submission-with-title-page.pdf) [O]
- Robustness claimed in the same draft: survives excluding stocks under $5 and market caps up to $0.5bn; survives calendar-month rebalancing; robust to post-earnings-announcement drift, profit trend, gross profitability, accruals, earnings volatility, return momentum, asset growth, size and book-to-market, and to three-, four- and five-factor adjustment; holds post-2003 and in value-weighted portfolios; the strategy "rarely produces losses" across 176 quarters. — [same](https://www.naaim.org/wp-content/uploads/2018/05/2018_00M_Earnings-Acceleration-and-Stock-Returns_NAAIM-Submission-with-title-page.pdf) [O]
- Pattern matters: "going long on high earnings acceleration represented by consecutive positive earnings growth quarters and going short on low earnings acceleration represented by positive earnings growth followed by negative earnings growth can improve the anomalous returns by nearly 45% (from 1.8% to 2.6% over a month)." Mechanism: acceleration predicts earnings growth two and three quarters ahead, and there are significant three-day abnormal returns around those later announcements. — [same](https://www.naaim.org/wp-content/uploads/2018/05/2018_00M_Earnings-Acceleration-and-Stock-Returns_NAAIM-Submission-with-title-page.pdf) [O]

**Skinner & Sloan: the torpedo**
- Douglas J. Skinner and Richard G. Sloan, "Earnings Surprises, Growth Expectations, and Stock Returns or Don't Let an Earnings Torpedo Sink Your Portfolio", *Review of Accounting Studies* 7(2–3), 2002, pp. 289–312. Abstract: "while growth stocks are at least as likely to announce negative earnings surprises as positive earnings surprises, they exhibit an asymmetrically large negative price response to negative earnings surprises. After controlling for this asymmetric price response, we find no remaining evidence of a return differential between growth and value stocks." — [IDEAS/RePEc abstract](https://ideas.repec.org/a/spr/reaccs/v7y2002i2d10.1023_a1020294523516.html) [O-abs]
- The result is contested: later work reports little evidence of a torpedo effect across low- and high-growth firms and says the asymmetry is "considerably weakened if one focuses exclusively on announcement date returns". — [search-result summaries of later papers](https://link.springer.com/article/10.1023/A:1020298607587) [S]

**Expectation errors by stage**
- Introduction-stage firms show negative earnings-announcement returns over the four quarters after classification and mature firms positive ones; returns of introduction firms are significantly lower on information days than on other days. — [Konstantinidi 2022](https://openaccess.city.ac.uk/28332/1/JBF%20Accepted%20Version.pdf) [O]
- Glamour stocks' growth disappoints: in Lakonishok, Shleifer & Vishny's working paper, the cash flow of glamour stocks had grown 15.8% a year faster than that of value stocks and multiples implied 19.9% faster in future, but it actually grew only 2.7% a year faster; the earnings growth difference was "negligible" against an implied 6%. The growth gap is large in the first post-formation year and "shrinks rapidly over time". — [LSV, University of Illinois working paper 93-0128, April 1993](https://www.ideals.illinois.edu/items/29578/bitstreams/98291/data.pdf) [O; working-paper version, published numbers may differ]

**What deceleration did to returns and multiples**
- Three-year annualised shareholder return for companies starting in the growth stage: 14% if still in growth three years later, 8% if they had moved to maturity, −4% to shake-out, −16% to decline. — [Mauboussin & Callahan 2023, Exhibit 12, mirror](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]
- Starting multiple and subsequent return, IPOs with at least $100m of trailing sales, 1980–2024 (Ritter Table 18d, 7 April 2026; price-to-sales and returns measured at the first close): — [Ritter, long-run returns PDF](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]

| Price-to-sales at first close | No. | First-day return | 3-yr buy-and-hold | Market-adjusted | Style-adjusted |
|---|---|---|---|---|---|
| under 5 | 3,384 | 8.9% | 41.3% | −1.3% | 6.2% |
| 5–10 | 395 | 24.1% | 20.7% | −8.0% | −15.9% |
| 10–20 | 198 | 36.6% | 18.5% | −7.7% | −3.2% |
| 20–40 | 87 | 55.9% | 2.9% | −16.3% | −12.4% |
| over 40 | 46 | 93.6% | −44.8% | −58.5% | −75.9% |

- Of the 14 IPOs with sales above $100m priced at more than 40 times sales at the offer price, 12 underperformed the market over three years if bought at the first close; the exceptions were Mobileye (2014) and Astera Labs (2024). — [same, note to Table 18d](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]
- Software, practitioner data only: the median enterprise-value-to-trailing-revenue multiple of public enterprise SaaS companies was 5x at the end of Q4 2025 (PitchBook) and 3.4x in Q1 2026, "the lowest level recorded in our dataset since 2015", while median year-on-year revenue growth had fallen to 8.3% from about 14% in early 2024 (Aventis Advisors). — [PitchBook Q4 2025 enterprise SaaS comp sheet](https://pitchbook.brightspotcdn.com/a2/87/6afd77924e28bd3872a62ae43873/q4-2025-enterprise-saas-public-comp-sheet-and-valuation-guide.pdf) [S]; [Aventis Advisors, SaaS Valuation Multiples 2015–2026](https://aventis-advisors.com/wp-content/uploads/2026/04/SaaS-Valuation-Multiples-2015-2026.pdf) [S]
- A 2016 review of the software sell-off attributed multiple compression mainly to "decreasing revenue growth rates and diminishing risk appetite of investors". — [TechCrunch, 8 February 2016](https://techcrunch.com/2016/02/08/was-black-friday-a-disaaster-or-simply-reversion-to-the-mean/) [S]

### Inferences
- The second derivative carries information the market prices slowly. The best-rewarded pattern in He & Narayanamoorthy is growth that is positive and rising for two quarters; the most-punished is growth that was positive and turns negative. In life-cycle terms those are the entry into accelerating growth and the first break of a growth story.
- Put together with section 4: growth normally decelerates (correlation 0.3), prices embed more persistence than occurs (LSV: 19.9% expected against 2.7% delivered), and the correction arrives at earnings dates (Skinner & Sloan; Konstantinidi). The asymmetry is therefore a consequence of base rates meeting extrapolation, not a separate anomaly.
- Ritter's price-to-sales table is the cleanest evidence on "paying for growth": the same class of company (real revenue, newly listed) goes from roughly market-matching returns below 5 times sales to −58.5% market-adjusted above 40 times. First-day pops rise monotonically with the multiple, so the buyer in the aftermarket pays the most for the fastest-growing names.
- Acceleration signals are short-horizon (one month to one quarter). They time entries; they do not by themselves justify a multi-year holding.

### Gaps
- Skinner & Sloan's magnitudes (the size of the quarterly return to growth stocks on negative versus positive surprises, sample period and size) were not obtained; every full-text source refused access.
- The published He & Narayanamoorthy figures were not opened; the numbers above are from the March 2018 draft and may differ slightly in the 2020 article.
- Post-earnings-announcement drift specifically in growth stocks: no source was located before the search quota ran out. He & Narayanamoorthy state that their effect is distinct from the drift; nothing here quantifies drift by growth/value group.
- No peer-reviewed cohort study was found that tracks valuation multiples against revenue growth for software IPO cohorts year by year. The software figures above are practitioner snapshots seen only as search snippets.

---

## 6. Industry-level evidence: do fast-growing industries reward investors?

### Takeaway
Growth of an economy or an industry has not translated into higher shareholder returns: the long-run cross-country correlation between real equity returns and per-capita GDP growth is negative (−0.37 over 1900–2002), products built to track hot themes have lost about 6% a year risk-adjusted in their first five years because they launch after the theme's valuation has peaked, and technology stocks are over-represented among the worst decade performers. What does persist is short-horizon industry momentum, and within new issues technology companies with real revenue have done better than non-technology ones.

### Cited Findings

**Ritter (2005)**
- Jay R. Ritter, "Economic growth and equity returns", *Pacific-Basin Finance Journal* 13, 2005, pp. 489–503. "Empirically, there is a cross-sectional correlation of −0.37 for the compounded real return on equities and the compounded growth rate of real per capita GDP for 16 countries over the 1900–2002 period" (p-value 0.16). Dimson, Marsh and Staunton's own figures, quoted there, are −0.27 for 1900–2000 and −0.03 for 1951–2000; Siegel (1998) found −0.32 for seventeen developed countries and −0.03 for eighteen emerging markets over 1970–1997. — [Ritter's copy of the article](https://site.warrington.ufl.edu/ritter/files/2015/04/Economic-growth-and-equity-returns-2005.pdf) [O]
- On US industries: "Industries that have grown during the last century include the airlines, computer hardware, automobiles, and pharmaceuticals. Industries that have declined include railroads, steel, and tobacco. But the owners of airlines have not gotten rich, nor have the owners of auto companies during the last 35 years. Cigarette companies, on the other hand, have done very well for shareholders". IBM and Merck holders did well; railroad and steel holders badly. — [same](https://site.warrington.ufl.edu/ritter/files/2015/04/Economic-growth-and-equity-returns-2005.pdf) [O]
- The stated mechanism: "economic profits are earned by companies only if entry from competitors is limited and employees do not extract the rents (or more than the rents), and these conditions are not highly correlated with the growth or decline of industries." Technological change "does not increase profits unless firms have lasting monopolies". Growth financed by new capital and new firms does not raise the dividends of existing shareholders. — [same](https://site.warrington.ufl.edu/ritter/files/2015/04/Economic-growth-and-equity-returns-2005.pdf) [O]
- Composition shift: railroads were 63% of US stock market capitalisation at the start of 1900 and about 0.2% a century later; at year-end 2000, 34.3% of US market cap was in information technology and pharmaceuticals, sectors with 0% in 1900 (from Dimson, Marsh & Staunton 2002). Conclusion: "Countries with high growth potential do not offer good equity investment opportunities unless valuations are low." — [same](https://site.warrington.ufl.edu/ritter/files/2015/04/Economic-growth-and-equity-returns-2005.pdf) [O]

**Lakonishok, Shleifer & Vishny (1994)**
- Josef Lakonishok, Andrei Shleifer and Robert W. Vishny, "Contrarian Investment, Extrapolation, and Risk", *Journal of Finance* 49(5), 1994, pp. 1541–1578. Abstract: value strategies earn more "because these strategies exploit the suboptimal behavior of the typical investor and not because these strategies are fundamentally riskier." — [OpenAlex record for DOI 10.1111/j.1540-6261.1994.tb04772.x](https://api.openalex.org/works/doi:10.1111/j.1540-6261.1994.tb04772.x) [O-abs]
- Figures from the April 1993 working-paper version (sample end of April 1963 to end of April 1990; portfolios formed each April from 1968; NYSE and AMEX): sorting on past five-year sales growth alone, the low-growth decile earned an average size-adjusted abnormal return of +2.2% a year over the next five years and the high-growth decile −2.4%; the cumulative five-year difference was 22.7% size-adjusted and 61.6% in raw returns. The high-growth decile had grown sales 12.5% a year before formation against −3.5% for the low-growth decile. — [University of Illinois working paper 93-0128](https://www.ideals.illinois.edu/items/29578/bitstreams/98291/data.pdf) [O; working-paper version]
- Combining past sales growth with cash-flow-to-price: "glamour" (high growth, low cash flow yield) −3.3% a year size-adjusted, "value" +5.4%, a difference of 8.7% a year, at least 8% in every post-formation year; cumulative five-year difference 46% size-adjusted and 99.9% raw. The result held among the largest 50% and 20% of stocks. — [same](https://www.ideals.illinois.edu/items/29578/bitstreams/98291/data.pdf) [O; working-paper version]

**Moskowitz & Grinblatt (1999)**
- Tobias J. Moskowitz and Mark Grinblatt, "Do Industries Explain Momentum?", *Journal of Finance* 54(4), 1999, pp. 1249–1290. Abstract: "a strong and prevalent momentum effect in industry components of stock returns which accounts for much of the individual stock momentum anomaly"; industry momentum strategies "appear highly profitable, even after controlling for size, book-to-market equity, individual stock momentum, the cross-sectional dispersion in mean returns, and potential microstructure influences." — [IDEAS/RePEc abstract](https://ideas.repec.org/a/bla/jfinan/v54y1999i4p1249-1290.html) [O-abs]

**Ben-David, Franzoni, Kim & Moussawi (2023): thematic and specialised ETFs**
- Itzhak Ben-David, Francesco Franzoni, Byungwook Kim and Rabih Moussawi, "Competition for Attention in the ETF Space", *Review of Financial Studies* 36(3), 2023, pp. 987–1042 (advance access 4 August 2022). Sample: 1,007 US equity ETFs from CRSP, 1993–2019 (performance tests 2000–2019), excluding non-equity, foreign-equity, leveraged/inverse and active funds; "specialized" = sector/industry and thematic ETFs, "broad-based" = broad-index and smart-beta. — [copy of the RFS advance-access article](https://gwern.net/doc/economics/2022-bendavid.pdf) [O-mirror]; [DOI](https://doi.org/10.1093/rfs/hhac048); journal volume and pages from [EconPapers](https://econpapers.repec.org/RePEc:oup:rfinst:v:36:y:2023:i:3:p:987-1042.) [S]
- Exact underperformance: "A portfolio of all specialized ETFs achieves risk-adjusted returns of −3.2% per year, after fees" (Fama-French-Carhart four-factor alpha of −0.27% a month, −3.24% a year, against −0.24% a year for broad-based ETFs). ETFs launched within the previous five years: four-factor alpha of −0.49% a month, −5.88% a year. Abstract: "over their first 5 years, specialized ETFs lose about 30% (risk-adjusted)." — [same](https://gwern.net/doc/economics/2022-bendavid.pdf) [O-mirror]
- Not fees: the fee gap between the two groups averages about 0.15% a year (median expense ratio 57 against 35 basis points), an order of magnitude smaller than the alpha gap; the result is similar on gross-of-fee returns and on the underlying indexes. Alphas are smaller under the five-factor model because specialised ETFs load on "growing yet unprofitable firms". — [same](https://gwern.net/doc/economics/2022-bendavid.pdf) [O-mirror]
- Launch timing: stocks in newly launched specialised ETFs "experienced recent price run-ups, had recent media exposure (especially positive exposure), had more-positive earnings surprises", and had high market-to-book and high short interest and more positively skewed returns. Before launch they have higher market-to-book and more positive media sentiment than stocks in broad-based ETFs; "In the year after the launch, both market-to-book ratios and the media sentiment of the stocks in specialized ETFs quickly revert to lower levels." "By the time an eligible sector or theme is identified by ETF issuers based on its popularity, the valuation cycle has already peaked." — [same](https://gwern.net/doc/economics/2022-bendavid.pdf) [O-mirror]
- The underlying indexes of sector and thematic ETFs run up before launch and reverse after; for smart-beta ETFs the pre-launch run-up simply stops. Within specialised ETFs, those holding stocks with the highest pre-launch returns and media sentiment perform worst. ETF time-to-market can be as short as 75 days. — [same](https://gwern.net/doc/economics/2022-bendavid.pdf) [O-mirror]
- Economics for the provider: as of December 2019 specialised ETFs held 18% of industry assets (about $460bn) but generated about 35% of fee revenue; the median specialised ETF held 56 stocks against 263 for broad-based; specialised ETFs close at a higher rate and have a more retail clientele. — [same](https://gwern.net/doc/economics/2022-bendavid.pdf) [O-mirror]

**Technology as an "industry bet"**
- Technology stocks as a group are more likely to be among the worst than the best decade performers; among the top 200 wealth creators technology is under-represented by 37% relative to its share of the data set, while energy (+183%), utilities (+155%) and telecommunications (+86%) are over-represented. — [Bessembinder Part II abstract](https://api.semanticscholar.org/graph/v1/paper/DOI:10.2139/ssrn.3657609?fields=title,abstract,year) [O-abs]; [Baillie Gifford summary](https://media.bailliegifford.com/mws/affgqguh/20240531102652_lessons-from-bessembinder-pdf.pdf) [O, sponsor's summary]
- Against that, technology IPOs outside 1999–2000 beat their style benchmark by 15.1% over three years while non-tech IPOs lagged by 12.5%; life-science IPOs since 1999 lagged the market by about 21–24%. — [Ritter Tables 16d and 18c](https://site.warrington.ufl.edu/ritter/files/IPOs-long-run-returns-on-IPOs.pdf) [O]

### Inferences
- The level of an industry's growth is public and gets priced; the evidence says it has been over-priced more often than under-priced (LSV's high-sales-growth decile, thematic ETFs, 1999–2000 tech IPOs at 43–50 times sales). What Ritter's argument adds is the reason: returns to owners depend on barriers to entry and on who captures the surplus, which are "not highly correlated with the growth or decline of industries".
- The existence of a dedicated thematic product is itself late-cycle information for that theme: it takes as little as 75 days to launch, it is launched in response to run-ups and media attention, and valuations and sentiment roll over within a year of launch.
- The technology evidence is two-sided, not contradictory: technology has fatter tails in both directions. It supplies a disproportionate share of both the worst decade outcomes (Bessembinder) and the best new-issue outcomes once companies have revenue (Ritter). Sector membership is a poor screen; stage within the sector (sales, profitability, price paid) is the better one.
- Industry momentum (returns continuing over months) and industry over-valuation (returns reversing over years) operate at different horizons, so both can be true.

### Gaps
- Moskowitz & Grinblatt's magnitudes and sample were not opened. Recollection: 20 industries, July 1963–July 1995, with a six-month-formation, six-month-holding strategy long the top three and short the bottom three industries earning about 0.43% a month [M], **UNVERIFIED**.
- The published LSV article was not opened; published magnitudes are often quoted as 10–11% a year for the two-way glamour/value sorts [M], **UNVERIFIED**, and differ from the working-paper figures above.
- Long-run returns by industry (for example Dimson, Marsh & Staunton's 2015 yearbook chapter on the rise and fall of industries) could not be searched for after the quota ran out. Recollection: it reports that US railroad stocks did not underperform the market over the very long run despite the industry's decline, and that new-technology industries often disappointed early investors [M], **UNVERIFIED**.
- No direct US test of "industry sales growth rate versus subsequent industry stock return" was located.

---

## 7. Second acts: how often does a company renew growth with a second major business?

### Takeaway
Renewal is common in a mechanical sense and rare in the transformative sense. About a quarter of mature, shake-out or declining companies were classified back in the growth stage three years later, and those that made it earned 14–20% a year; but 87% of very large companies have suffered a lasting growth stall, and the celebrated second businesses (AWS, the iPhone, Nvidia's data-center franchise) each took roughly a decade or more from launch to dominate the parent's results.

### Cited Findings

**Base rates**
- Share of companies found in the growth stage three years after starting elsewhere, 1990–2022: from maturity 25%, from shake-out 24%, from decline 29%. Three-year annualised shareholder returns of those movers: 14%, 15% and 20%. Those that stayed mature earned 12%; those that slid from maturity to decline earned −5%. — [Mauboussin & Callahan 2023, Exhibits 9 and 12, mirror](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]
- A stock that has already risen 5-fold from a low has had a 28–29% chance of doing so again (29.8% for stocks worth $500m or more at the first event); mean time from 5-fold to 25-fold was 91 months for all stocks and 110 months for the larger ones. — [Bessembinder, SSRN 3873010, copy](https://r.jordan.im/download/investing/bessembinder2021-2.pdf) [O-mirror]
- Stalls are the norm for large companies: the "comprehensive analysis of growth in Fortune 100-size companies over the past half century revealed, in fact, that 87% of them had stalled out at least once. The record shows that if management cannot turn a company around within a few years, the odds are that it will never again see healthy top-line growth." External factors account for only 13% of stalls; the main categories are premium-position captivity, innovation-management breakdown, premature core abandonment and talent-bench shortfall. — [Olson, van Bever & Verry, "When Growth Stalls", *Harvard Business Review*, March 2008, abstract](https://store.hbr.org/product/when-growth-stalls/R0803C) [O-abs]
- The underlying book (Matthew S. Olson and Derek van Bever, *Stall Points*, Yale University Press, 2008) "analyzes the growth experiences of more than six hundred Fortune 100 companies over the past fifty years". — [Yale University Press](https://yalebooks.yale.edu/9780300158519/stall-points) [O]
- "Only one in ten ever recaptures a sustainably high growth rate" after a stall. — [secondary summary of Stall Points](https://resources.rework.com/libraries/founder-led-companies/business-growth-plateau) [S]
- The best decade-horizon performers had larger drawdowns in the prior decade than typical firms (81% versus 70% in one secondary account), i.e. many great decades are recoveries. — [Bessembinder Part IV abstract](https://api.semanticscholar.org/graph/v1/paper/DOI:10.2139/ssrn.3657612?fields=title,abstract,year) [O-abs]; [Klement](https://klementoninvesting.substack.com/p/finding-the-next-amazon) [O, secondary]

**Amazon Web Services**
- Amazon launched S3 cloud storage on 14 March 2006 and EC2 in August 2006. — [Wikipedia, Amazon Web Services](https://en.wikipedia.org/wiki/Amazon_Web_Services) [O]
- Amazon first reported AWS as a segment with the first-quarter 2015 results on 23 April 2015: AWS net sales $1,566m, up 49% year on year; AWS operating income $265m; trailing-twelve-month AWS net sales $5,160m, 6% of worldwide net sales. Consolidated operating income for the quarter was $255m, so AWS earned more than the whole company. Jeff Bezos: "Amazon Web Services is a $5 billion business and still growing fast — in fact it's accelerating"; "Born a decade ago". — [Amazon Q1 2015 results release](https://ir.aboutamazon.com/news-release/news-release-details/2015/Amazoncom-Announces-First-Quarter-Sales-up-15-to-2272-Billion/default.aspx) [O]
- On adjusted cash flows Amazon was classified in the growth stage in more than two-thirds of the years 1998–2022. — [Mauboussin & Callahan 2023, mirror](https://marginofmaybe.com/wp-content/uploads/2023/10/Mauboussin-Trading-Stages-In-A-Company-Life-Cycle-09-26-23.pdf) [O-mirror]

**Apple's iPhone**
- Apple introduced the iPhone on 9 January 2007 at Macworld; it was to be available in the US in June 2007 at $499 (4GB) and $599 (8GB). — [Apple Newsroom, 9 January 2007](https://www.apple.com/newsroom/2007/01/09Apple-Reinvents-the-Phone-with-iPhone/) [O]
- Apple's earlier life included drawdowns of 74% (1983), 80% (1992–1997) and 79% (2000–2003) before this second act; measured from its 1982 low the stock reached 25-fold in January 2005, 125-fold in October 2007 and 625-fold in February 2015. — [Baillie Gifford summary](https://media.bailliegifford.com/mws/affgqguh/20240531102652_lessons-from-bessembinder-pdf.pdf) [O, sponsor's summary]; [Bessembinder SSRN 3873010, footnote 7](https://r.jordan.im/download/investing/bessembinder2021-2.pdf) [O-mirror]

**Nvidia's data-center business**
- CUDA, Nvidia's platform for general-purpose computing on graphics processors, was first released publicly on 15–16 February 2007. — [Wikipedia, CUDA](https://en.wikipedia.org/wiki/CUDA) [O]
- Fiscal 2022 (year ended 30 January 2022): revenue $26.91bn; Gaming $12.46bn, Data Center $10.61bn. Gaming was still the larger segment. — [Nvidia fiscal 2022 results](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-fourth-quarter-and-fiscal-2022) [O]
- Fiscal 2023 (ended 29 January 2023): revenue $26.97bn, flat; Data Center $15.01bn, up 41%; Gaming $9.07bn, down 27%. Data Center overtook Gaming in a year of flat total revenue. — [Nvidia fiscal 2023 results](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-fourth-quarter-and-fiscal-2023) [O]
- Fiscal 2024: revenue $60.9bn, up 126%; Data Center $47.5bn, up 217%; Gaming $10.4bn. — [Nvidia fiscal 2024 results](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-fourth-quarter-and-fiscal-2024) [O]
- Fiscal 2025: revenue $130.5bn, up 114%; Data Center $115.2bn, up 142%; Gaming $11.4bn. — [Nvidia fiscal 2025 results](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-fourth-quarter-and-fiscal-2025) [O]
- Fiscal 2026 (ended 25 January 2026): revenue $215.9bn, up 65%; Data Center $193.7bn, up 68%; Gaming $16.0bn. — [Nvidia fiscal 2026 results](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-fourth-quarter-and-fiscal-2026) [O]
- Nvidia has the highest annualised compound return (33.38%) of any US stock with at least 20 years of data through December 2023. — [Bessembinder 2024 abstract, quoted at Marginal Revolution](https://marginalrevolution.com/marginalrevolution/2024/09/which-u-s-stocks-generated-the-highest-long-term-returns.html) [O-abs]

**Microsoft's cloud**
- On 4 February 2014 Microsoft named Satya Nadella chief executive; he had been Executive Vice President of the Cloud and Enterprise group and was credited with "the company's move to the cloud and the development of one of the largest cloud infrastructures in the world". — [Microsoft news release, 4 February 2014](https://news.microsoft.com/2014/02/04/microsoft-board-names-satya-nadella-as-ceo/) [O]

**Counter-example**
- Kodak: its engineer Steven Sasson built the first hand-held digital camera prototype in late 1975; the company "struggled with the transition from film to digital photography", filed for Chapter 11 on 19 January 2012 and emerged on 3 September 2013 as a much smaller commercial-imaging business. Owning the new technology early did not produce a second act. — [Wikipedia, Kodak](https://en.wikipedia.org/wiki/Kodak) [O]

### Inferences
- Lead times are long and the second business is usually invisible in reported numbers for years: AWS launched in 2006 and was not broken out until 2015, by which time it was already about $5bn of revenue and the main source of profit; CUDA dates from 2007 and Data Center passed Gaming in fiscal 2023, some sixteen years later. For an investor the discoverable moment is typically a disclosure or an inflection in segment data, not the launch.
- The Nvidia sequence shows a second act can begin inside a flat or falling top line (fiscal 2023: total flat, old business −27%, new business +41%). Consolidated growth understated the transition by one to two years; segment mix revealed it.
- Returning to "growth" in the cash-flow sense (about one in four mature companies within three years) is much more frequent than building a new dominant franchise. The 87% stall rate and the reported one-in-ten recovery rate are the sobering end of the range; the 24–29% transition rate is the generous end, because it also captures acquisitions and investment upswings.
- Second acts in these examples came from capabilities built for the first business (Amazon's infrastructure, Nvidia's graphics processors, Apple's iPod and operating system), not from diversification into unrelated fields. That is consistent with the HBR finding that "premature core abandonment" is one of the main causes of stalls.

### Gaps
- No study was found that directly measures the frequency of a second S-curve (a new business line growing to exceed the original one). The transition-rate and stall-point figures are proxies.
- The one-in-ten recovery figure is from a secondary web summary seen as a snippet; Stall Points' sample is described inconsistently across sources ("Fortune 100-size companies over the past half century", "more than six hundred Fortune 100 companies", "about 500 leading corporations").
- Not verified in this session (search quota exhausted, reference pages rate-limited); all [M], **UNVERIFIED**: the first iPhone went on sale on 29 June 2007; Microsoft Azure became commercially available on 1 February 2010; the iPhone's share of Apple revenue at its peak (roughly two-thirds in fiscal 2015); AWS's share of Amazon's operating income in recent years (the majority in 2022–2023).
- Further counter-examples commonly cited but not sourced here, all [M], **UNVERIFIED**: Intel's exit from smartphone chips (2016–2019), IBM's sale of Watson Health assets (2022), GE Digital, and the multi-year operating losses of Meta's Reality Labs.
- Stock-price paths around each second act (entry points, drawdowns, multiples at the inflection) were outside what could be sourced here.
