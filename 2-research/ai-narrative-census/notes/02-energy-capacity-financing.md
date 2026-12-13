# AI narrative census, cluster 02: energy, capacity providers and financing structures

Research notes, written 13 Dec 2026. Raw material for the narrative library, not a framework document.

**Scope.** Eight concepts not yet covered by the library's first eight narratives: nuclear and SMRs; on-site power, gas and grid equipment; neoclouds and converted bitcoin miners; data-center REITs; political backlash and power-market rules; private credit and off-balance-sheet financing; GPU depreciation; space-based data centers. Section C9 lists concepts I added.

**Evidence tags.**
- [OPENED]: I opened the page and saw the fact.
- [SNIPPET]: search-result text only; the page was not opened or refused the request.
- [DERIVED]: my arithmetic from tagged inputs.
- UNVERIFIED: rests on a weak or single secondary source.
- [MEMORY]: pre-2026 history recalled from training knowledge and not re-checked in this session. Used only under "prior disappointments". No 2026 fact carries this tag.

**Price data.** All prices, market caps, P/E ratios, debt and short-interest figures are from StockAnalysis statistics pages (`https://stockanalysis.com/stocks/<ticker>/statistics/`), fetched 13 Dec 2026 and stamped "Dec 11, 2026, 4:00 PM EST" [OPENED]. YTD figures are from four StockAnalysis comparison pages [OPENED], which show them under a table the site labels "Average Return"; treat as price-based YTD. One cross-check passed: Trefis gives Constellation −35.7% YTD on 11 Dec against StockAnalysis's −35.66%.

**The library's 7 Dec prices are already stale.** Between the 7 Dec and 11 Dec closes: CEG $243.23 to $225.93 (−7.1%), VST $129.21 to $125.45 (−2.9%), GEV $731.42 to $684.93 (−6.4%), CRWV $45.23 to $40.75 (−9.9%), ORCL $94.80 to $97.18 (+2.5%) [DERIVED].

**Sources that refused the request** (facts from them are SNIPPET only): Tikr (429), Forbes (403), Texas Tribune (403), S&P Global (403), Community Impact (403), The 19th (402), ts2.tech (410).

---

## C1. Nuclear: merchant nuclear owners, restarts, SMR developers and the fuel chain

### Takeaway
"Nuclear for AI" split into two groups in 2026 and both lost money. The pre-revenue SMR developers (Oklo −75%, NuScale −81%, Nano Nuclear −71%) and the enrichment name Centrus (−71%) collapsed as the AI trade unwound and dilution continued. The merchant owners with real earnings (Constellation −36%, Vistra −22%) fell for a different, now-sourced reason: policy. A White House and governors' intervention in PJM on 16 Jan 2026 cost Constellation 9.8% in a day; the PJM capacity price has been capped for three auctions; the November election and a Republican moratorium bill added to it; and AI credit stress did the rest. Earnings did not fall: Constellation raised 2026 guidance. Talen (−4%) is the exception.

### Cited Findings

**Label and members.** The market's labels are "nuclear stocks", "AI power trade" and "independent power producers (IPPs)". Three sub-groups:
- Merchant owners with hyperscaler contracts: CEG, VST, TLN (NRG is treated as a peer in one source).
- Pre-revenue reactor developers: OKLO, SMR, NNE.
- Fuel and components: CCJ (uranium, Westinghouse stake), LEU (enrichment), BWXT (naval reactors, components).

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 52-week | Short % float |
|---|---|---|---|---|---|---|---|
| CEG | $225.93 | $79.44B | 17.86 | 18.73 | −35.66% | −37.60% | 3.28% |
| VST | $125.45 | $42.58B | 16.99 | 13.67 | −21.90% | −24.05% | 2.89% |
| TLN | $360.81 | $15.70B | n/a | 13.39 | −3.74% | +0.64% | 10.33% |
| BWXT | $125.85 | $11.53B | 30.92 | 25.30 | −26.71% | −29.95% | 4.13% |
| CCJ | $63.53 | $27.70B | 100.50 | 43.85 | −30.38% | −32.24% | 2.93% |
| LEU | $70.94 | $1.46B | 20.82 | 19.40 | −70.78% | −73.19% | 30.43% |
| OKLO | $18.13 | $3.54B | n/a | n/a | −74.74% | −81.98% | 20.84% |
| SMR | $2.74 | $1.18B | n/a | n/a | −80.66% | −86.52% | 24.32% |
| NNE | $6.92 | $373.55M | n/a | n/a | −71.18% | −81.02% | 43.02% |

- [OPENED] — [comparison page](https://stockanalysis.com/stocks/compare/oklo-vs-smr-vs-ceg-vs-tln-vs-bwxt-vs-ccj-vs-leu-vs-be-vs-vst/); statistics pages for [CEG](https://stockanalysis.com/stocks/ceg/statistics/), [VST](https://stockanalysis.com/stocks/vst/statistics/), [TLN](https://stockanalysis.com/stocks/tln/statistics/), [OKLO](https://stockanalysis.com/stocks/oklo/statistics/), [SMR](https://stockanalysis.com/stocks/smr/statistics/); NNE YTD from the [second comparison page](https://stockanalysis.com/stocks/compare/eqix-vs-dlr-vs-owl-vs-apo-vs-kkr-vs-bx-vs-ares-vs-nne-vs-irm/).
- Implied year-start prices: CEG about $351, VST about $161 [DERIVED from price and YTD]. CEG's 50-day average is $261.55 and its 200-day average $274.98 [OPENED].

**Why Constellation and Vistra fell in 2026 (the gap in the existing notes)**

1. *16 Jan 2026, PJM intervention.* Constellation "tumbled 9.8% to close at $307.71" on Friday 16 Jan 2026 after the White House pressed PJM to hold an emergency procurement auction and to cap what existing plants earn in the capacity market; Vistra fell about 7.4%. Pennsylvania Governor Josh Shapiro, at the White House event, called PJM "too damn slow". Capstone analysts said the statement "lacks binding authority" and an auction was unlikely for six to twelve months. [SNIPPET; both pages returned 410/were not opened] — [ts2.tech on CEG](https://ts2.tech/en/constellation-energy-stock-tumbles-nearly-10-as-pjm-power-price-curbs-enter-the-frame/); [ts2.tech on VST](https://ts2.tech/en/why-vistra-stock-sank-7-friday-as-a-pjm-emergency-auction-idea-spooked-power-names/)
2. *Capacity price cap.* PJM's 2028/2029 auction (results 14 Jul 2026) cleared at the $325/MW-day cap; the uncapped simulation was about $555. See C5. [OPENED] — [Utility Dive, 15 Jul 2026](https://www.utilitydive.com/news/pjm-capacity-prices-hit-price-cap-reserve-shortfall/825282/)
3. *September 2026, FERC suspension.* "In September 2026, FERC ordered PJM to suspend the process for five months until Feb. 28, 2027"; Constellation closed 4% lower on 30 Sep. Twelve-month share changes at that date: Vistra −30%, Constellation −22%, NRG −41%, Talen −28%. The snippet does not say which filing was suspended. [SNIPPET, UNVERIFIED in detail; page returned 403] — [S&P Global Market Intelligence, 1 Oct 2026](https://www.spglobal.com/market-intelligence/en/news-insights/articles/2026/10/pjm-auction-delay-complicates-independent-power-producers-stock-price-recovery-106494914)
4. *Texas pause.* From 3 Aug 2026 ERCOT stopped approving large-load interconnections of 75 MW or more. See C5. [OPENED] — [Sidley, 23 Sep 2026](https://energyinfrastructurepulse.sidley.com/2026/09/23/governor-abbotts-environmental-permitting-freeze-expands-pause-on-texas-data-center-development-to-all-texas-data-centers-pending-statewide-audit/)
5. *AI credit contagion and the election.* On the 9 Nov 2026 earnings call Constellation's management said debt-market worries had "rattled" AI-linked power stocks including its own, and called the reaction to the election an "overreaction driven by fear that Democrats won't let data centers get built." The same article: 2026 adjusted EPS guidance raised to about $12.65 at the midpoint from $12; revenue up about 38% for the twelve months to September 2026; total debt about $23 billion at end-September against about $9 billion a year earlier, driven by the Calpine acquisition, which closed early in 2026; the stock made its lowest close of the year on Thursday 10 Dec; the decline is "the stock's own rather than part of a broad market sell-off." [OPENED] — [Trefis, 11 Dec 2026](https://www.trefis.com/stock/ceg/articles/633975/how-much-further-could-constellation-energy-stock-fall/2026-12-11)
6. *4 Dec 2026.* Constellation fell 5.9% and Vistra 3.5% while NextEra, Duke, Southern and Exelon moved less than 1%; no company filing accompanied the move. Tikr adds that the stock fell 12% in a month with no bad news of its own and names Senator Hawley's moratorium plan as a risk shared with Vistra. [SNIPPET] — [Trefis, 7 Dec 2026](https://www.trefis.com/articles/631858/why-did-constellation-energy-stock-fall/2026-12-07); [Tikr](https://www.tikr.com/blog/constellation-energy-sinks-12-in-a-month-as-the-ai-sell-off-drags-power-stocks-time-to-load-up)
7. Share count: Constellation's shares outstanding rose 10.21% year on year [OPENED] — [StockAnalysis](https://stockanalysis.com/stocks/ceg/statistics/).

**Hyperscaler contracts**
- Meta, 9 Jan 2026: agreements with Vistra, TerraPower and Oklo that "could support up to 6.6 GW by 2035". Vistra: 20-year power purchase agreements for 2,176 MW from operating Ohio plants (Perry and Davis-Besse are named), plus uprates. TerraPower: up to eight Natrium reactors. Oklo: a 1.2 GW campus in Pike County, Ohio. [SNIPPET] — [American Nuclear Society, 12 Jan 2026](https://www.ans.org/news/2026-01-12/article-7666/meta-strikes-deals-with-vistra-oklo-terrapower/); [Power Magazine](https://www.powermag.com/meta-locks-in-up-to-6-6-gw-of-nuclear-power-through-deals-with-vistra-oklo-and-terrapower/)
- Earlier deals still in force: Amazon–Talen, 1.9 GW from Susquehanna (June 2025); Microsoft–Constellation, 20 years, Crane (September 2024); Google–NextEra, 25 years, Duane Arnold (October 2025). [SNIPPET for the first; OPENED for the other two] — [Carnegie Endowment, June 2026](https://assets.carnegieendowment.org/files/Pendleton%20Schussler_Hyperscaler_final.pdf); [Discovery Alert, 17 Oct 2026](https://discoveryalert.com/analysis/nuclear-plant-restart-palisades-crane-duane-arnold-october-2026/)
- No cancelled or renegotiated hyperscaler nuclear contract was found.

**Restart schedules** [OPENED unless marked] — [Discovery Alert, 17 Oct 2026](https://discoveryalert.com/analysis/nuclear-plant-restart-palisades-crane-duane-arnold-october-2026/)
- *Crane (Three Mile Island Unit 1), Constellation, 835 MW.* Target 2027, moved up from 2028. NRC finding of no significant impact issued September 2026. Still needed: NRC approvals and FERC approval to transfer Eddystone capacity rights. DOE loan of $1 billion closed November 2025; restart budget $1.6 billion. A tracker gives "second-half 2027" and says remaining NRC items are an exemption and three licence amendments [SNIPPET] — [Nuclear News Network tracker](https://www.nuclearnewsnetwork.com/industry-trackers/nuclear-plant-restarts/crane-clean-energy-center).
- *Palisades, Holtec (private), about 805 MW.* Fuel loading began 30 Aug 2026 and paused after one assembly tilted. On 13 Oct 2026 the NRC approved a one-time licence amendment to move it. The 2026 restart target is gone; power purchase agreements require service by March 2027. Another source says there was no restart date as of 30 Nov 2026 [SNIPPET].
- *Duane Arnold, NextEra, 615 MW.* Target no later than Q1 2029; NRC decision expected around January 2028; DOE financing of up to $1.9 billion closed 8 Sep 2026.

**SMR developers: 2026 evidence**
- Oklo Q3 2026 (reported 6 Nov): revenue $1.86 million, net loss $41.7 million, cash about $3.13 billion at 30 Sep; "raised $2.3 billion through at-the-market offerings in the first three quarters of 2026". The stock rose 19% on the day. Aurora start-up at Idaho targeted for 2028–2029 per an older summary. [SNIPPET] — [Oklo 10-Q for 30 Sep 2026](https://www.sec.gov/Archives/edgar/data/0001849056/000162828026071319/oklo-20260930.htm); [24/7 Wall St., 6 Nov 2026](https://247wallst.com/investing/2026/11/06/oklo-jumps-19-on-narrower-than-expected-loss-as-nuclear-stocks-rebound-nuscale-power-surges-15-nano-nuclear-energy-jumps-9/)
- NuScale Q3 2026 (reported 5 Nov): revenue $281,000 after engineering work on Romania's RoPower project ended in late 2025; loss $0.11 a share; about $1.90 billion of cash and investments built through equity sales. [SNIPPET] — [24/7 Wall St., 25 Nov 2026](https://247wallst.com/investing/2026/11/25/oklo-and-nuscale-power-retreat-8-as-ai-power-selloff-deepens-energy-fuels-drops-6/)
- 25 Nov 2026: Oklo and NuScale each fell 8% "as the AI selloff spread to nuclear stocks", both down more than 75% for the year. In August they were down 38% and 31%. Reasons cited across the year: rotation out of AI-linked trades, dilution, NuScale's project delay, analyst downgrades. [SNIPPET] — same source; [Motley Fool, 2 May 2026](https://www.fool.com/investing/2026/05/02/oklo-vs-nuscale-both-are-falling-in-2026-but-on); [Stocktwits](https://stocktwits.com/news-articles/markets/equity/why-did-oklo-xe-smr-nne-uec-stocks-tumble-on-thursday/cZZ74pnR7ta)
- Trailing twelve months: Oklo revenue $3.07 million, free cash flow −$452 million; NuScale revenue $2.73 million, free cash flow −$608 million; Nano Nuclear revenue $1.20 million. Net cash: Oklo $2.50 billion, NuScale $927 million, Nano Nuclear $563 million. [OPENED] — StockAnalysis statistics pages. Nano Nuclear's net cash exceeds its $374 million market cap [DERIVED].

**Regulation**
- The NRC completed the final safety evaluation for TerraPower's construction permit application in December 2025; TerraPower expects completion in 2030. On 8 Jan 2026 the NRC issued sunset rules under Executive Order 14270 with a default sunset date of 8 Jan 2027 for certain regulations unless extended. [SNIPPET] — [ANS, 13 Jan 2026](https://www.ans.org/news/2026-01-13/article-7672/metas-new-nuclear-deals-with-oklo-and-terrapower-the-details/); [Perkins Coie](https://perkinscoie.com/insights/update/nuclear-industry-kicks-2026-major-public-and-private-sector-announcements-0)

**Checkpoints**

| Date | Event | Status |
|---|---|---|
| 8 Jan 2027 | Default sunset date for certain NRC regulations | Confirmed by snippet only |
| February 2027 | Constellation year-end call; 2027 and 2028 guidance update | Estimated (Trefis) |
| 28 Feb 2027 | End of the FERC suspension of a PJM process | Snippet; subject unclear |
| March 2027 | Palisades PPA service deadline | Confirmed by opened secondary source |
| 2027 (possibly second half) | Crane restart | Company target |
| January 2028 | NRC decision on Duane Arnold | Estimated |

### Inferences

**Bullish story (merchant owners).** Data-center load grows faster than supply; existing nuclear is the only firm, carbon-free capacity that can be contracted today; hyperscalers sign 20-year contracts above market prices; capacity prices stay at the cap; earnings rise for years. Constellation's raised guidance and Meta's January contracts support the first links.

**Bearish story (merchant owners).** The same scarcity makes household bills rise; politicians respond by capping capacity prices, making large loads pay for new supply, and pausing new connections; the scarcity premium is transferred from generators to ratepayers by regulation; and if AI credit stress slows building, the load forecast itself falls. Each 2026 drop in Constellation and Vistra matches one link in this chain, and none matches an earnings miss.

**Bullish story (SMR developers).** Hyperscaler offtake agreements plus federal support let first units be built around 2028–2030; early movers earn a scarcity multiple. **Bearish story.** No revenue, licences not yet granted, cash raised by issuing shares into a falling price, and customers who are themselves under financing pressure.

**Proven versus forecast.** Proven: Constellation's guidance raise and debt level; the PJM clearing prices; the NRC's September 2026 environmental finding for Crane; Palisades' missed 2026 target; Oklo's and NuScale's revenue and share issuance. Forecast only: every restart date, every SMR start-up date, the 6.6 GW Meta figure (a ceiling by 2035).

**Price recognition.** Constellation on 17.9 times the 2026 guidance midpoint [DERIVED: $225.93 ÷ $12.65] and Vistra on 13.7 times forward are priced like ordinary utilities or below; the AI premium has been removed. Oklo's enterprise value is about $1.0 billion on StockAnalysis's net cash figure [DERIVED], against a market cap that started the year near $14 billion [DERIVED from −74.74% YTD; share count changed through issuance, so this is rough]. For the developers the price now recognises little beyond cash.

**Falsifiers.**
- Bull case for merchant owners fails if: FERC or PJM adopts a lasting cost-based or materially lower capacity price (Jefferies expects a move toward a "continuing operating cost model with materially lower prices", per Utility Dive); a hyperscaler cancels or reprices a nuclear contract; Constellation cuts 2027–2028 guidance in February 2027; Crane slips beyond 2027.
- Bear case fails if: the December 2026 auction clears at the cap and the collar is not extended downward; Texas resumes approvals in January 2027 without a new moratorium; Hawley's bill gains no cosponsors; credit spreads for AI borrowers narrow.
- Bull case for developers fails if: Palisades misses March 2027 (it tests whether the NRC and operators can deliver even a restart); Oklo's or TerraPower's licence timetable slips; further at-the-market issuance at these prices.

**Prior disappointments** [MEMORY]. NuScale's first US project with UAMPS was cancelled in November 2023 after subscription fell short and cost estimates rose. V.C. Summer was abandoned in 2017 and Vogtle 3 and 4 finished years late and far over budget. FERC rejected the expanded Talen–Amazon interconnection agreement at Susquehanna in November 2024, the first sign that co-location would be contested. Merchant generators have gone bankrupt at cycle lows before (Energy Future Holdings 2014, Talen 2022).

### Gaps
- The exact content of FERC's September 2026 order suspending a PJM process until 28 Feb 2027 was not opened. It probably concerns the reliability backstop auction, but that is my guess.
- The January 2026 PJM intervention is snippet-only; the proposal's terms (who pays, contract length, which delivery years) were not confirmed.
- Vistra-specific commentary is thin. No source separates the Texas effect from the PJM effect on Vistra.
- No source explains the falls in Cameco (−30%), BWXT (−27%) or Centrus (−71%). Centrus's free cash flow is −$296 million and 30% of the float is short; the cause was not researched.
- Sources conflict on cash: StockAnalysis shows Oklo net cash of $2.50 billion and NuScale $927 million; press snippets say about $3.13 billion and about $1.90 billion. The second NuScale figure would exceed its market cap. Not reconciled; check the 10-Qs.
- Whether the NRC issued TerraPower's construction permit in 2026, and the status of Oklo's licence application, were not found.
- Talen's 2026 results and why it held up were not researched.
- The existing library's Constellation and Vistra entries should be re-read against items 1–6 above.

---

## C2. On-site power, fuel cells, gas and grid equipment

### Takeaway
"Speed to power" was the one energy story that paid in 2026, and it paid unevenly. Bloom Energy doubled (+102%) because fuel cells can be commissioned in about 90 days while grid connections take years; its Q3 revenue rose 138% and it raised guidance three times. The grid builders (Quanta +41%, Powell +40%) and gas pipelines (+17% to +22%) also rose. The engine makers and broad electrical names did not (Caterpillar −7%, Cummins −15%, Eaton +2%, Vertiv +6%, GE Vernova +5%). Bloom has fallen about 42% from its mid-year level, and about 100 GW of planned behind-the-meter gas compares with roughly 2 GW running.

### Cited Findings

**Label and members.** "Behind-the-meter power", "speed to power", "bring your own generation". Fuel cells: BE. Turbines: GEV (already in the library), Siemens Energy, Mitsubishi Heavy. Gas pipelines: WMB, KMI, ET. Engines and gensets: CAT, CMI. Grid equipment and builders: POWL, ETN, VRT, PWR, Hitachi Energy (unlisted unit of Hitachi), Siemens Energy.

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 52-week |
|---|---|---|---|---|---|---|
| BE | $175.94 | $52.02B | 102.52 | 36.08 | +102.49% | +73.70% |
| PWR | $596.07 | $89.81B | 53.94 | 28.34 | +41.34% | +28.96% |
| POWL | $148.78 | $5.42B | 24.63 | 19.05 | +40.28% | +24.04% |
| ET | $18.72 | $65.10B | 12.41 | 11.71 | +21.79% | +13.80% |
| WMB | $68.64 | $85.81B | 27.03 | 27.35 | +17.57% | +13.46% |
| KMI | $31.03 | $69.13B | 19.26 | 20.63 | +17.13% | +16.70% |
| VRT | $172.29 | $66.34B | 32.21 | 18.54 | +6.48% | −5.24% |
| GEV | $684.93 | $180.33B | 17.90 | 29.05 | +5.05% | −5.27% |
| ETN | $320.37 | $124.46B | 32.00 | 19.99 | +1.74% | −9.36% |
| CAT | $530.00 | $242.31B | 20.81 | 17.58 | −6.70% | −13.87% |
| CMI | $425.55 | $58.33B | 17.76 | 13.23 | −15.33% | −18.87% |

- [OPENED] — [comparison page](https://stockanalysis.com/stocks/compare/gev-vs-wmb-vs-kmi-vs-et-vs-cat-vs-cmi-vs-powl-vs-etn-vs-vrt-vs-pwr/); statistics pages, e.g. [BE](https://stockanalysis.com/stocks/be/statistics/), [GEV](https://stockanalysis.com/stocks/gev/statistics/).

**Bloom Energy**
- Q3 2026 (released 22 Oct 2026): revenue $1,235.8 million, up 138.1%; product revenue $1,073.6 million, up 179.4%; GAAP gross margin 33.8%; GAAP operating income $225.4 million; net income $250.3 million against a $23.1 million loss a year earlier; non-GAAP EPS $0.94. Cash flow from operations was −$27.1 million; capital expenditure $153.5 million; cash $2,486.7 million. Full-year 2026 guidance: revenue $4.4–4.6 billion, non-GAAP operating income $960–1,030 million, non-GAAP EPS $3.10–3.40. No backlog figure. Brookfield is named as a joint-venture partner. [OPENED] — [Bloom Energy 8-K exhibit](https://www.sec.gov/Archives/edgar/data/0001664703/000162828026066890/ex991_q326financialresults.htm)
- Guidance was $3.90–4.20 billion before; this was the third raise of the year; management said "backlog is continuing to expand faster than our revenue"; operating cash flow was +$226.4 million in Q2; the shares fell 8.7% in the regular session that day. [SNIPPET] — [FourWeekMBA](https://fourweekmba.com/ai-bloom-energy-revenue-jumps-138-to-1-24b-lifts-guide-again/); [Crypto Briefing](https://cryptobriefing.com/bloom-energy-revenue-soars-cash-flow-dips/)
- Price path: +248.4% in the first half of 2026 (S&P Global Market Intelligence data); about +109% in April alone, the best large-cap that month; joined the S&P 500 on 21 Sep 2026; one writer noted a beta of 3.8 and a forward P/E above 100 at the time. [SNIPPET] — [Motley Fool, 23 Jul 2026](https://www.fool.com/investing/2026/07/23/why-bloom-energy-stock-soared-248-in-the-first-hal/); [IO Fund](https://io-fund.com/ai-stocks/bloom-energy-best-performing-stock-april-2026); [Stocktwits](https://stocktwits.com/news-articles/markets/equity/be-stock-outpaces-clean-energy-et-fs-is-wall-street-repricing-bloom-energy-as-ai-infrastructure-play/cZteHTURJyY)
- Implied year-start price about $86.9 and mid-year price about $303; the fall from mid-year to 11 Dec is about −42% [DERIVED from +102.49% YTD and +248.4% first half]. On the FY2026 EPS guidance midpoint ($3.25) the P/E is about 54 [DERIVED].

**Gas turbines, gensets, transformers**
- "Roughly 100 gigawatts' worth of behind-the-meter gas power has been planned or permitted specifically for US data centers, but only 2 GW is currently up and running" (a Bloomberg report of July 2026 relayed by a newsletter). GE Vernova at Q2 2026 (reported 22 Jul): gas backlog plus slot reservations up from 100 GW to 116 GW (53 GW firm, 63 GW reservations); output target about 20 GW a year in Q3 2026, 30 GW in 2030. [SNIPPET, UNVERIFIED] — [Qntum newsletter](https://qntum.substack.com/p/122-gw-of-gas-demand-20-gw-of-output)
- Lead times per trade blogs: diesel gensets above 3 MW at 90–110 weeks against 60–70 weeks in 2024; large power transformers about 36 months; fuel cells commissioned in as little as 90 days; Cummins sold out of high-horsepower gensets through 2028; Caterpillar backlog $63 billion at Q1 2026 (all segments). [SNIPPET, UNVERIFIED] — [Savrn](https://savrn.com/blog/ai-data-center-supply-chain); [Safeguard](https://safeguard.sh/resources/blog/gas-turbines-and-behind-the-meter-power-for-ai-data-centres)
- On-site generation is not exempt from politics. Texas's 21 Sep 2026 directive paused all TCEQ permits for data-center projects, and counsel advised that it reaches data centers with behind-the-meter generation, those under 75 MW and those outside ERCOT; the governor's office "declined to answer questions" on self-sourced power projects. [OPENED] — [Sidley, 23 Sep 2026](https://energyinfrastructurepulse.sidley.com/2026/09/23/governor-abbotts-environmental-permitting-freeze-expands-pause-on-texas-data-center-development-to-all-texas-data-centers-pending-statewide-audit/)
- Earlier in 2026 Hawley introduced a bill, joined by Sen. Blumenthal, that would require data centers to use power sources separate from the grid. [SNIPPET; the originating article was not identified among the search results] — related headline: [Axios, 5 Feb 2026](https://axios.com/2026/02/05/hawley-data-center-costs-bill)

**Checkpoints (StockAnalysis dates; treat as estimated until companies confirm)**

| Date | Event |
|---|---|
| 20 Jan 2027 | Kinder Morgan Q4 results |
| 27 Jan 2027 | GE Vernova Q4 results and 2027 outlook |
| 28 Jan 2027 | Caterpillar Q4 results |
| 2 Feb 2027 | Eaton and Powell results |
| Early February 2027 (not found) | Bloom Q4 results and first 2027 guidance |

### Inferences

**Bullish story.** Grid connection takes three to seven years; a data center without power earns nothing; so developers pay a premium for any generation that arrives sooner (fuel cells in months, engines in under two years, turbines in three or more); equipment makers with open capacity take share and price. Political pressure to keep data centers off the grid strengthens the case, since "bring your own power" is the compromise both parties accept.

**Bearish story.** On-site power is the most expensive power; it is ordered by the most financially stretched builders (neoclouds, developers financed by private credit); when credit tightens those orders are the first to be deferred; and permits are now a constraint in Texas even for self-supplied sites. Bloom's negative operating cash flow in a record quarter shows working capital is being extended to customers.

**Why the group split** (my reading). Stocks that rose are paid on work already under contract and physically under way (pipelines with take-or-pay contracts, Quanta's and Powell's backlogs) or showed triple-digit growth (Bloom). Stocks that lagged have large non-data-center cyclical businesses (Caterpillar, Cummins) or had already been re-rated in 2025 (GE Vernova, Vertiv, Eaton). GE Vernova's trailing P/E (17.9) is below its forward P/E (29.1), so trailing earnings include items analysts do not expect to recur; use the forward figure.

**Proven versus forecast.** Proven: Bloom's reported revenue, margin and guidance; the PJM and Texas rules. Forecast or unverified: the 100 GW pipeline, slot reservations (not firm orders), every lead-time figure.

**Falsifiers.** Bull case fails if Bloom's 2027 guidance implies growth well below 2026's or operating cash flow stays negative; if GE Vernova's slot reservations stop converting to firm orders or are cancelled; if a named data-center customer defers an on-site power order. Bear case fails if Bloom's backlog is disclosed and covers 2027, and if turbine and genset lead times keep lengthening through mid-2027.

**Prior disappointments** [MEMORY]. Fuel cells have had two earlier manias (1999–2000 and 2020–2021) that ended in large losses for Plug Power, Ballard and FuelCell Energy; Bloom itself lost money for years after its 2018 listing. GE's power division overbuilt gas-turbine capacity into the 2017–2018 downturn, which is why turbine makers are now slow to add capacity.

### Gaps
- "Bloom was a top-ten S&P 500 performer in 2026" was not verified. At +102% it sits below Micron (+138%) and about level with AMD (+100%) in the library's own tables; no ranking was found.
- Bloom's customers, backlog in dollars and manufacturing capacity were not found in the release. Reports link Bloom to Oracle and AEP; not checked.
- GE Vernova's Q3 2026 orders, Williams's behind-the-meter projects, Caterpillar's and Cummins's data-center revenue, and anything on Hitachi Energy or Siemens Energy were not found. Reasons for Caterpillar's and Cummins's declines were not researched.
- The 100 GW and 2 GW figures come from a newsletter's account of a Bloomberg report.

---

## C3. Neoclouds and bitcoin miners converted to AI hosting

### Takeaway
This is where the credit story reached equity. Since early October 2026 the group has lost roughly half its value; for the year IREN is −68%, Galaxy −59%, Applied Digital −57%, Cipher −55%, CoreWeave −43%. Nine companies carry about $131 billion of debt against about $77 billion of market value, and eight of them burned about $53 billion of free cash flow in twelve months. No contract cancellation by a hyperscaler was found. The damage came from financing: lenders stopped funding companies whose only income is AI capacity.

### Cited Findings

**Label and members.** "Neoclouds" (GPU cloud sellers: CRWV, NBIS, IREN) and "AI hosting" or "HPC colocation" (former bitcoin miners that lease powered shells: CIFR, WULF, CORZ, APLD, HUT, GLXY). The trade press also uses "data center stocks".

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Total debt | Debt ÷ market cap | TTM free cash flow | YTD 2026 | Short % float |
|---|---|---|---|---|---|---|---|
| CRWV | $40.75 | $22.66B | $66.22B | 2.9 | −$20.42B | −43.09% | 28.73% |
| NBIS | $84.29 | $24.69B | $16.10B | 0.7 | −$12.42B | +0.70% | 22.27% |
| IREN | $12.06 | $5.12B | $10.22B | 2.0 | −$6.39B | −68.07% | 31.63% |
| HUT | $55.92 | $6.71B | $7.66B | 1.1 | −$1.22B | +21.72% | 18.26% |
| WULF | $9.24 | $4.63B | $5.26B | 1.1 | −$3.35B | −19.58% | 36.40% |
| GLXY | $9.15 | $3.53B | $9.32B | 2.6 | −$2.14B | −59.08% | 21.07% |
| CORZ | $10.79 | $3.48B | $4.41B | 1.3 | −$2.00B | −25.89% | 27.01% |
| APLD | $10.67 | $3.22B | $6.48B | 2.0 | −$4.46B | −56.50% | 26.10% |
| CIFR | $6.62 | $3.02B | $5.62B | 1.9 | −$3.08B | −55.15% | 25.39% |

- [OPENED] — [comparison page](https://stockanalysis.com/stocks/compare/nbis-vs-iren-vs-cifr-vs-wulf-vs-corz-vs-apld-vs-glxy-vs-hut-vs-crwv/) and each ticker's statistics page. Ratios are [DERIVED]. Galaxy is a financial firm and its debt includes trading liabilities, so its ratio is not comparable.
- Trailing P/E is not meaningful for any except Nebius (200.10). Forward P/E is shown only for Cipher (19.55) and Core Scientific (38.06). Interest coverage is negative for all eight operating companies (CoreWeave −0.02). On 11 Dec alone: IREN −12.23%, Cipher −10.30%, TeraWulf −9.41%, Applied Digital −8.38%, Galaxy −8.22%, CoreWeave −7.24%, Nebius −6.58%. [OPENED]
- Totals: debt about $131.3 billion, market cap about $77.1 billion; free cash flow of the eight excluding Galaxy about −$53.3 billion [DERIVED].

**Contracts on the books** [OPENED] — [Trending Topics, 6 Nov 2026](https://www.trendingtopics.eu/historically-low-hashprice-bitcoin-miners-quit-and-pivot-to-ai/)
- Microsoft–IREN: $9.7 billion. IREN's AI cloud revenue rose 182% to about $200 million; mining revenue fell 88%; net loss $263 million.
- AWS–Cipher: 300 MW; Cipher's AI contracts total $9.3 billion; a Fluidstack agreement is backstopped by Google.
- TeraWulf: $12.8 billion of HPC contracts with Fluidstack and Core42.
- Hut 8: a 15-year lease with Anthropic and Fluidstack worth $7 billion.
- Applied Digital: about $11 billion of leases with CoreWeave.
- Core Scientific: CoreWeave contracts covering 590 MW across six sites (about 485 MW billed); AMD, 530 MW across five campuses, delivery from the first half of 2027 to end-2028; about 1.1 GW in total, expected to yield about $1.8 billion of annual revenue once built.
- Other terms: Microsoft–IREN is described as five years and AWS–Cipher as 15 years and about $5.5 billion; TeraWulf's first Anthropic delivery is scheduled for the second half of 2027. [SNIPPET] — [Forbes, 24 Nov 2026](https://www.forbes.com/sites/rscottraynovich/2026/11/24/whats-next-for-ai-clouds-and-neoclouds/); [24/7 Wall St., 15 Sep 2026](https://247wallst.com/investing/2026/09/15/terawulf-falls-5-as-ai-infrastructure-names-extend-a-month-long-slide-iren-drops-4-applied-digital-declines-3/)

**The 2026 path**
- July: IREN, TeraWulf and Applied Digital each fell more than 30% in a month on capex fatigue and rising financing costs; IREN fell 41% in a month by 16 Jul. Late August: IREN −13% in a day after fiscal-year results. [SNIPPET] — [24/7 Wall St., 29 Jul 2026](https://247wallst.com/investing/2026/07/29/iren-terawulf-and-applied-digital-are-all-down-30-in-a-month-is-more-pain-coming-for-data-center-stocks/); [24/7 Wall St., 28 Aug 2026](https://247wallst.com/investing/2026/08/28/applied-digital-sinks-7-iren-tumbles-13-as-data-center-selloff-broadens-past-one-name/?.tsrc=rss)
- Since early October (as of 6 Nov): CoreWeave −52%, Nebius −52%, IREN −56%, Cipher −64%, Hut 8 −50%, Applied Digital −44%, Core Scientific −32%; on Thursday 5 Nov the group fell 10% to 17%. [OPENED] — [Trending Topics](https://www.trendingtopics.eu/historically-low-hashprice-bitcoin-miners-quit-and-pivot-to-ai/)
- Elon Musk predicted "guppy-level death and consolidation" for the "200+ neoclouds" and said credit markets had stopped lending to companies without income outside AI data centers. [OPENED, same source]. The comment is dated 25 Oct 2026 by another source. [SNIPPET] — [TFTC](https://www.tftc.io/ai-debt-markets-closed-musk-neocloud-collapse-bitcoin)
- Exit from mining: Core Scientific's CEO said "We will complete our exit from Bitcoin mining by year end"; IREN aims "to substantially complete this transition by December 31, 2026". Core Scientific wrote down $266.5 million of mining assets in Q1 and booked a $41.9 million loss on terminating a hardware agreement with Block in Q2. [OPENED, same source]
- Forecasts: Gartner projects more than 80% of neocloud providers will stop operating independently by 2030; VanEck estimated a $50 billion funding gap for miners moving into AI. [SNIPPET] — [Forbes, 24 Nov 2026](https://www.forbes.com/sites/rscottraynovich/2026/11/24/whats-next-for-ai-clouds-and-neoclouds/)
- CoreWeave's bond and CDS levels are in C6.

**Checkpoints**

| Date | Event | Status |
|---|---|---|
| 6 Jan 2027 | Applied Digital results | StockAnalysis date, estimated |
| 2 Feb 2027 | Galaxy results | StockAnalysis date, estimated |
| February 2027 | CoreWeave, Nebius, IREN, Cipher, TeraWulf, Core Scientific Q4 results | Estimated; dates not found |
| First half 2027 | Core Scientific begins AMD deliveries | Company schedule |
| Second half 2027 | TeraWulf's first Anthropic delivery | Company schedule, snippet |

### Inferences

**Bullish story.** Hyperscalers and labs cannot build fast enough; whoever holds powered land and can deliver is paid under long leases; the leases are signed by or backstopped by investment-grade names (Microsoft, AWS, Google, Anthropic after its IPO); so project debt is safe and equity is a levered claim on contracted rent. Hut 8 (+22%) and Nebius (flat) are the 2026 evidence that the market still distinguishes by counterparty.

**Bearish story.** The lease is signed years before the building exists; the developer must borrow the whole construction cost first; when lenders withdraw, a signed contract cannot be turned into a delivered site; delay gives the tenant termination rights; and the equity is diluted or wiped out before the rent begins. The table shows the mechanism: negative interest cover everywhere and free cash outflow many times revenue.

**Proven versus forecast.** Proven: the contracts as announced, the debt, the cash burn, the price falls, the exits from mining. Forecast: every contract's lifetime value (they are multi-year totals conditional on delivery), Core Scientific's $1.8 billion revenue figure, the Gartner and VanEck projections. Not proven either way: that credit is "shut" (it rests on Musk's statement and on bond prices).

**Price recognition.** Debt exceeds market value at eight of nine (all but Nebius). Equity now trades as an option on completing construction. Short interest of 18–36% of float means the bear view is consensus and crowded.

**Falsifiers.** Bear case fails if any of these companies closes a large construction financing or investment-grade-backed bond at single-digit yields in early 2027, or if a tenant prepays. Bull case fails on the first tenant termination for late delivery, the first missed interest payment or covenant waiver, or an equity raise at these prices larger than a quarter of market cap.

**Prior disappointments** [MEMORY]. The same companies were over-levered in the last cycle: Core Scientific filed for Chapter 11 in December 2022 and several miners restructured when bitcoin fell and power costs rose. In 2001–2002 the first data-center landlords (Exodus Communications among them) failed with contracted customers because tenants themselves failed.

### Gaps
- No December 2026 article on the group was found; the cause of the 11 Dec fall (−7% to −12%) is unsourced.
- Financing terms (coupons, covenants, maturities, delivery deadlines) were not found for any contract. This is the single most useful missing fact.
- Galaxy's Helios lease with CoreWeave and anything specific to Galaxy in 2026 were not found.
- Forbes says Nebius and IREN have "more modest debt levels", while StockAnalysis shows IREN with $10.22 billion of total debt against a $5.12 billion market cap. Not reconciled; the figure may include leases or convertibles.
- Cipher's forward P/E of 19.55 alongside a trailing loss of $1.08 billion looks unreliable.
- Nebius's 2026 contracts and why it held flat were not researched.

---

## C4. Data-center REITs

### Takeaway
The listed landlords were a haven inside the AI theme. Equinix is +31% and Iron Mountain +26%; Digital Realty is +7%. Equinix raised guidance three quarters running on record bookings. They own interconnection-heavy, multi-tenant sites with diversified tenants, fund themselves at investment grade and are not exposed to one lab's solvency.

### Cited Findings

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 52-week |
|---|---|---|---|---|---|---|
| EQIX | $985.81 | $97.58B | 59.16 | 52.34 | +31.29% | +34.23% |
| DLR | $162.65 | $62.62B | 68.06 | 63.39 | +7.28% | +1.97% |
| IRM | $102.46 | $30.52B | 66.97 | n/a | +26.35% | +23.87% |

- [OPENED] — [comparison page](https://stockanalysis.com/stocks/compare/eqix-vs-dlr-vs-owl-vs-apo-vs-kkr-vs-bx-vs-ares-vs-nne-vs-irm/); [EQIX](https://stockanalysis.com/stocks/eqix/statistics/); [DLR](https://stockanalysis.com/stocks/dlr/statistics/). P/E is a poor measure for REITs; price to AFFO was not found.
- Equinix Q3 2026 (28 Oct 2026): record annualised gross bookings of $533 million, up 35%; revenue $2.571 billion, up 11%; AFFO per share $11.64, up 18% as reported and 12% excluding a one-time atNorth joint-venture fee; full-year revenue guidance raised to $10.325–10.365 billion from $10.205–10.285 billion, the third consecutive raise; more than 13,000 cabinets expected in Q4, a record. [SNIPPET of the company release] — [Equinix 8-K exhibit](https://www.sec.gov/Archives/edgar/data/0001101239/000110123926000178/a991eqix-q326xpr.htm)
- Free cash flow after capex is negative at both (Equinix −$2.49 billion, Digital Realty −$1.47 billion, trailing twelve months). [OPENED]

### Inferences
- **Bullish story:** demand shifts from training campuses to inference close to users and networks; that favours metro interconnection sites; landlords with diversified tenants and investment-grade funding gain while leveraged developers cannot build. **Bearish story:** hyperscalers self-build, new supply from distressed developers reprices rents, and the REITs' own capex outruns AFFO.
- **Price recognition:** Equinix at a record-type multiple after +31% already carries the haven premium. Digital Realty, with more wholesale and hyperscale exposure, has not been paid for it.
- **Falsifier:** bookings growth turning negative, or a guidance cut, at Equinix in February 2027; for the bear view, a fourth and fifth consecutive raise.
- **Prior disappointment** [MEMORY]: in 2022–2023 short sellers argued that hyperscaler self-build made these REITs obsolete; the stocks fell and then recovered when AI leasing arrived.

### Gaps
- Digital Realty's Q3 2026 results, both companies' AFFO multiples and next earnings dates were not found. The reason for Iron Mountain's rise was not researched.

---

## C5. Political backlash, electricity prices and power-market rules

### Takeaway
In 2026 the backlash stopped being local. A Republican governor paused data-center grid approvals and environmental permits across Texas from August; Democrats won both chambers of Congress and the Texas governorship in November, and the Texas governor-elect has pledged a moratorium; a Republican senator filed a one-year national moratorium bill on 9 Dec; PJM's capacity price has cleared at a regulatory cap three times while the region is 6.8 GW short. Opposition is now bipartisan, which is what makes it a durable risk to every stock in this cluster and to the capex narrative itself.

### Cited Findings

**Label.** No ticker label. The market trades it through the IPPs (C1), on-site power (C2), Texas-exposed developers (C3) and regulated utilities.

**Texas (verifying the library's entry)**
- *Governor.* Democrat Gina Hinojosa is projected by the Associated Press to have defeated Greg Abbott; she had 52.8% in early counts; she criticised his "handling of AI data center development". [OPENED] — [Fox 4, 3 Nov 2026](https://www.fox4news.com/news/texas-governors-race-2026-hinojosa-defeats-abbott-become-states-first-democratic-governor-decades.amp). James Talarico won the US Senate seat over Ken Paxton. [SNIPPET] — [KUT](https://www.kut.org/text/texas/2026-11-03/texas-nov-midterm-statewide-election-results)
- *Moratorium pledge.* The article reports that Hinojosa has pledged to implement a data-center moratorium when she takes office in January 2027 (paraphrase, not a direct quote from her). [OPENED] — [Yahoo News / KVUE, 10 Dec 2026](https://www.yahoo.com/news/us/articles/ercot-release-audit-results-hundreds-234427441.html)
- *The pause already happened under Abbott.* 3 Aug 2026: directive to the PUC and ERCOT to audit data-center applicants; ERCOT halted approvals to energise large loads of 75 MW or more (data centers and crypto mining) and suspended its "Batch Zero" study. 14 Sep: water audit added. 21 Sep: TCEQ told to pause "all permits related to data center projects" until the audits finish, which reaches behind-the-meter, sub-75 MW and non-ERCOT sites. [OPENED] — [Sidley, 23 Sep 2026](https://energyinfrastructurepulse.sidley.com/2026/09/23/governor-abbotts-environmental-permitting-freeze-expands-pause-on-texas-data-center-development-to-all-texas-data-centers-pending-statewide-audit/)
- *Audit result, 10 Dec 2026.* 429 facilities surveyed, over 177,000 MW requested, 93% responded. Of 252 facilities in Batch Zero, 234 totalling 155,555 MW qualified. Developers are to be notified by Monday 14 Dec; ERCOT presents to the PUC on 17 Dec; the study resumes in January (it was due to finish in April before the pause). Large-load requests totalled 474,000 MW in June, about 90% data centers and crypto. Only six projects had agreed to public disclosure a week earlier. The article does not say the TCEQ permit pause has been lifted. [OPENED] — [Yahoo News / KVUE, 10 Dec 2026](https://www.yahoo.com/news/us/articles/ercot-release-audit-results-hundreds-234427441.html)
- A different count: 344 of 362 projects passed, and the audit did not check for customers. One report says the moratorium has been lifted; another says timing is unclear. [SNIPPET, conflicting] — [Crypto Briefing](https://cryptobriefing.com/texas-ercot-data-center-audit-no-customers/); [Texas Policy Research](https://www.texaspolicyresearch.com/ercot-audit-raises-questions-about-data-center-pause/)
- A 400 MW Texas AI data center paused construction, its operator complaining of ERCOT reclassification. [SNIPPET, headline only] — [Tom's Hardware](https://tomshardware.com/tech-industry/data-centers/400-megawatt-texas-ai-data-center-pauses-construction-amid-uncertainty-about-electrical-grid-connection-operator-complains-of-unfair-ercot-reclassification-following-governor-abbot-moratorium)
- *Bills for the 2027 session.* Filing opened 9 Nov 2026; the session starts 12 Jan 2027. SB 296 (Sen. Roland Gutierrez): a two-year pause on new data centers of 20 MW or more, then local votes and annual payments to county residents. SB 293 and HB 167: repeal the data-center sales-tax exemption, described as a $3.3 billion tax break. SB 32 (Sen. Charles Perry): cooling requirements for large loads. HB 587: county permits. The state Senate stays Republican. "April or May 2027 is probably the earliest a new data center guardrail bill could go into effect" absent a special session. [SNIPPET] — [The Texas Dispatch](https://thetexasdispatch.com/sb-296-data-center-moratorium-local-vote-resident-payments/); [Foley, Nov 2026](https://www.foley.com/insights/publications/2026/11/texas-lawmakers-file-to-repeal-the-data-center-sales-tax-exemption/); [Click2Houston, 30 Nov 2026](https://www.click2houston.com/enough/2026/11/30/texas-lawmakers-target-33-billion-data-center-tax-break-whats-at-stake/); [E&E News](https://www.eenews.net/articles/push-to-regulate-texas-data-centers-crimped-by-calendar/); [Forbes, 30 Nov 2026](https://www.forbes.com/sites/frankahrens/2026/11/30/will-the-midterms-stall-the-data-center-boom-what-the-vote-changed/)
- The regular session, at 140 days, would end 31 May 2027 [DERIVED from the 12 Jan start; the 140-day length is from MEMORY].
- Austin enacted a data-center moratorium until summer 2027 in the first week of December 2026 and Kyle ordered a citywide ban. [SNIPPET of a social-media post, UNVERIFIED] — [X post](https://x.com/jamesdickey/status/2129291133469544714)

**November 2026 elections**
- Democrats won both chambers of Congress per NPR's tally of AP calls; the House stood at 228–139 with races outstanding and one source gave Democrats 54 Senate seats, with Mississippi and Alaska uncalled; Senate flips listed: North Carolina, South Carolina, Ohio, Texas, Kansas, Iowa, Maine. [SNIPPET, election-week counts] — [OPB / NPR, 4 Nov 2026](https://www.opb.org/article/2026/11/04/2026-midterms-democrats-win-the-senate/); [Cox Media](https://www.wpxi.com/news/trending/election-2026-democrats-capture-both-houses-congress/5ILOWTVABVDPZFYP7VBBCX4EWE/?outputType=amp)
- A CBS exit poll found 76% of voters oppose a data center in their own community, including 62% of Republicans. Ohio Governor-elect Acton supported a moratorium before the vote and faces Republican majorities in both chambers. Democrats won a 3–2 majority on the Georgia Public Service Commission. A Dallas Fed working paper estimates data centers raised wholesale power prices 6.9%; FactCheck.org found fuel and wires are the larger national drivers, with data centers likely raising bills in PJM. [SNIPPET, UNVERIFIED] — [Forbes, 30 Nov 2026](https://www.forbes.com/sites/frankahrens/2026/11/30/will-the-midterms-stall-the-data-center-boom-what-the-vote-changed/); [The 19th](https://19thnews.org/2026/11/women-midterms-energy-bills-data-centers/); [Forbes, 2 Nov 2026](https://www.forbes.com/sites/maryroeloffs/2026/11/02/data-centers-are-key-issue-in-midterm-battleground-states-as-household-electric-rates-soar/)

**Federal bills**
- Sen. Josh Hawley's Moratorium on AI Data Centers Act, introduced Wednesday 9 Dec 2026: a one-year restriction on new data centers and upgrades, with an exemption for facilities meeting five conditions (builder pays the full cost of its utilities; eminent domain at 150% of fair market value; public hearings; disclosure of all incentives; no non-disclosure agreements with local bodies). Many Republican colleagues oppose it; no action is likely before the new year. [OPENED] — [News Tribune, 11 Dec 2026](https://www.newstribune.com/news/2026/dec/11/hawley-proposes-nationwide-data-center-moratorium/)
- The threshold is 20 MW; the bill has no cosponsors; a spokesperson for Majority Leader Thune said there were no imminent plans to bring data-center bills forward; a presidential veto is likely. Sanders's S.4214 was introduced 25 Mar 2026 with a House companion, H.R.9442. [SNIPPET] — [Bloomberg Law](https://news.bloomberglaw.com/ip-law/gop-senator-hawley-presses-for-moratorium-on-ai-data-centers); [FourWeekMBA](https://fourweekmba.com/ai-hawley-backs-data-center-pause-senate-bill-has-0-cosponsors/)

**PJM**
- 2028/2029 auction (results 14 Jul 2026): cleared at the $325/MW-day cap across the region; uncapped simulation about $555 region-wide and $777 in the ComEd zone; cost $16.4 billion against $29.7 billion uncapped; about 6.8 GW short of the 20% reserve-margin target, up from 6.5 GW; only about 525 MW of new resources; a roughly 2 GW rise in forecast demand "largely caused by data center development". Aurora's Julia Hoos: "the current system doesn't work to bring online new capacity"; she warned of "an intervention doom loop". Jefferies expects reform toward a "continuing operating cost model with materially lower prices." [OPENED] — [Utility Dive, 15 Jul 2026](https://www.utilitydive.com/news/pjm-capacity-prices-hit-price-cap-reserve-shortfall/825282/)
- 2029/2030 auction: scheduled for December 2026; cap $337.83, floor $181.91; expected to clear at the cap a fourth time. Sources conflict on dates (a window from 9 Dec, or bidding from 15 Dec with results about 22 Dec). The backstop auction has stalled at FERC and will not add capacity that counts in this auction. PJM has proposed leaving new large loads above the 2028/2029 forecast out of auction demand until they bring capacity; a proposed non-firm service is dated 16 Mar 2027. [SNIPPET, UNVERIFIED] — [Energy News Beat](https://energynewsbeat.co/electrical-generation/pjms-2029-30-auction-is-expected-to-clear-at-the-cap-and-fall-short-again/); [Aegean Intel](https://aegeanintel.com/research/the-fourth-cap-pjm-s-december-2029-2030-capacity-auction/); [DC Market Insights](https://www.dcmarketinsights.com/news/pjm-is-6-8-gw-short-and-its-backstop-is-stalled-the-29-october-filing-decides-who-pays)
- Ohio and twelve other states are expected to pay $5–10 billion more because of data-center load forecasts in the capacity auction. [SNIPPET] — [Toledo Blade, 10 Dec 2026](https://toledoblade.com/local/politics/2026/12/10/ohio-electric-bills-increasing-data-centers/stories/20261210088)

**FERC**
- No uniform final rule was issued. The Energy Secretary had asked for one by 30 Apr 2026. On 18 Jun 2026 FERC issued show-cause orders to the six RTOs and ISOs to justify or revise their large-load tariffs, proposed defining a large load as at least 50 MW at 69 kV or above, and said it would not mandate one framework. Responses were due 17 Aug 2026. [SNIPPET, consistent across four law-firm notes] — [FERC news release](https://www.ferc.gov/news-events/news/ferc-launches-aggressive-targeted-action-speed-large-load-integration); [White & Case](https://www.whitecase.com/insight-alert/ferc-orders-grid-operators-promptly-revise-or-justify-interconnection-rules-data); [Orrick, Jul 2026](https://www.orrick.com/en/Insights/2026/07/FERC-Show-Cause-Orders-Signal-Broad-Reform-to-Large-Load-Interconnection-Policies)

**States generally**
- As of early 2026 no state had enacted a moratorium, though cities and counties had; bills were pending in New York (at least three years, 20 MW and above) and Vermont (through July 2030); at least a dozen states were pursuing separate, higher rates for data centers. [SNIPPET] — [NCSL](https://ncsl.org/state-legislatures-news/details/why-states-are-considering-temporary-bans-on-new-data-centers); [Stateline, 5 Feb 2026](https://stateline.org/2026/02/05/with-electricity-bills-rising-some-states-consider-new-data-center-laws/)

**Checkpoints**

| Date | Event | Status |
|---|---|---|
| 14 Dec 2026 | ERCOT notifies Batch Zero developers | Confirmed (opened) |
| 17 Dec 2026 | ERCOT presents audit to the Texas PUC | Confirmed (opened) |
| Mid to late December 2026 | PJM 2029/2030 auction results | Scheduled; exact date conflicting |
| Early January 2027 | New Congress seated with Democratic majorities | Estimated |
| 12 Jan 2027 | Texas 90th Legislature convenes | Snippet |
| January 2027 | Hinojosa takes office; ERCOT Batch Zero study resumes | Confirmed month (opened); day not found |
| 28 Feb 2027 | FERC suspension of a PJM process ends | Snippet; subject unclear |
| 16 Mar 2027 | PJM proposed non-firm service date | Snippet, unverified |
| April–May 2027 | Earliest effective date for a Texas data-center bill | Snippet |
| 31 May 2027 | Texas regular session ends | Derived |

### Inferences

**The bearish causal chain.** Data-center load raises capacity and wholesale prices; households see it on bills; three-quarters of voters oppose a local data center; politicians of both parties respond; the responses (price caps, pauses, audits, loss of tax exemptions, "pay your own way" conditions) raise the cost and lengthen the schedule of building; capex is deferred or moved; suppliers' order books follow.

**The bullish reading.** Almost nothing has been enacted. No state has a statutory moratorium; the Texas audit qualified 234 of 252 projects and 155.6 GW; Hawley's bill has an exemption wide enough that compliant projects continue, no cosponsors and a likely veto; the Texas Senate is Republican. On this reading the outcome is "bring your own power and pay full cost", which the largest buyers can afford and which helps on-site generation.

**What is real in the library's Texas entry.** A new governor in January 2027: confirmed, and she is a Democrat who pledged a moratorium. A possible moratorium bill: confirmed (SB 296), with weak odds in a Republican Senate. What the library lacked: an executive pause was already in force from 3 Aug 2026 until at least the December audit report under a Republican governor, covering grid approvals and then all TCEQ permits (sources conflict on whether it has now been lifted). That precedent matters more than the bill, because it shows a Texas governor can stop approvals by directive without the legislature. Whether Hinojosa uses the same route in January is the checkpoint.

**Proven versus forecast.** Proven: the Texas directives and audit numbers, the PJM clearing prices and shortfall, the election outcome, the text of Hawley's bill. Forecast: the December auction result, any 2027 legislation, how Hinojosa implements the pledge.

**Falsifiers.** Bear chain fails if ERCOT resumes approvals in January, the TCEQ pause is lifted and Hinojosa's moratorium is narrow or delayed past the session; if no state legislature passes a moratorium in its 2027 session; if FERC accepts RTO tariffs that speed connection. It is confirmed if a second large state follows Texas, if Hawley's bill gains Democratic cosponsors in the new Congress, or if a hyperscaler names permitting as the reason for cutting 2027 capex.

**Prior disappointments.** The backlash thesis itself "disappointed" bears through 2024–2025: local fights did not slow aggregate capex, and the existing notes record capex guidance still rising [existing notes, B2]. What changed in 2026 is the level of government acting.

### Gaps
- Final certified election counts, the party balance of the Texas House (one headline calls the Legislature "divided"), and Hinojosa's inauguration date were not found.
- Whether the Texas TCEQ pause and ERCOT energisation halt have formally ended is unresolved; sources conflict.
- What the six RTOs filed on 17 Aug 2026 and how FERC ruled were not found. The term "connect and manage" appears in Utility Dive's July article as a PJM plan; its FERC status is unknown.
- The PJM December auction dates and whether it has run were not confirmed from PJM's own site.
- Utility rate cases were not researched. Exit-poll and Dallas Fed figures are snippet-only.
- Virginia, Arizona, Georgia, Indiana and other state-level actions in the second half of 2026 were not researched individually.

---

## C6. Private credit and off-balance-sheet financing of data centers

### Takeaway
Credit is where the AI bear case is being priced most explicitly. Oracle's five-year CDS reached a record of about 400 basis points on 7 Dec 2026; CoreWeave's reached about 1,233 in October with its 2032 bonds below 80 cents; banks have begun to take losses on and sell data-center loans; the alternative managers that financed the campuses are down 17% to 35% for the year. No default by a listed AI borrower was found. The open question is whether the structures that kept this debt off hyperscaler balance sheets (Meta's Hyperion vehicle, Oracle's leased campuses) hold their value when the tenant's credit is questioned.

### Cited Findings

**Label and members.** "AI debt", "data-center credit", "private credit". Managers: OWL, APO, KKR, BX, ARES. Borrowers and tenants: ORCL, CRWV, the C3 names, Meta through the Hyperion vehicle (Beignet Investor).

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 52-week | Short % float |
|---|---|---|---|---|---|---|---|
| OWL | $8.92 | $13.98B | 64.69 | 9.44 | −35.04% | −46.14% | 14.08% |
| KKR | $90.10 | $80.38B | 26.40 | 10.12 | −28.77% | −36.34% | 1.89% |
| BX | $113.25 | $140.82B | 25.25 | 17.27 | −23.50% | −27.68% | 2.91% |
| APO | $110.85 | $65.45B | n/a | 10.95 | −22.09% | −25.64% | 4.96% |
| ARES | $129.74 | $42.86B | 105.21 | 19.98 | −16.95% | −27.23% | 6.41% |
| ORCL | $97.18 | $302.98B | 15.24 | 11.40 | about −49.5% [DERIVED] | −56.42% | 2.68% |

- [OPENED] — [comparison page](https://stockanalysis.com/stocks/compare/eqix-vs-dlr-vs-owl-vs-apo-vs-kkr-vs-bx-vs-ares-vs-nne-vs-irm/); statistics pages for [OWL](https://stockanalysis.com/stocks/owl/statistics/) and [ORCL](https://stockanalysis.com/stocks/orcl/statistics/). Oracle: total debt $169.14 billion, trailing free cash flow −$28.72 billion; next earnings shown as Monday 14 Dec 2026. Oracle's YTD is derived from the existing notes' −50.71% at $94.80 on 7 Dec and the 11 Dec price.

**Oracle**
- Five-year CDS at a record 399.7 basis points on 7 Dec 2026, implying a 29% default probability over five years; the trigger was the report that OpenAI ended November at about $50 billion of annualised revenue, nearly 20% below its target. Same day: SpaceX 279, Broadcom 181.6, Nvidia 136.5 basis points. The page names no data source. Related items listed on the page: on 17 Nov 2026 HSBC took a $45 million loss on a $300 million Oracle AI data-center loan; on 5 Nov 2026 ING was reported to be selling a $500 million portfolio of data-center debt. [OPENED; the two bank items are headlines only, UNVERIFIED] — [Tilt, 7 Dec 2026](https://tilt.now/news/story/2026-12-07-oracles-5-year-cds-hits-record-399-7-bps-as-ai-credit-risk-3rbzcbjeyqfnhebfyswvo6rs4)
- Other readings: above 404 basis points later that week, with a sector CDS index at a record 545 earlier; 384.87 on Markit data. [SNIPPET] — [GlobalEye24](https://globaleye24.com/news/credit-stress-builds-as-oracle-cds-tops-404bps-5093); [Crypto Briefing](https://cryptobriefing.com/oracle-credit-default-swaps-record-high/)
- 25 Nov 2026: a claim that Oracle's CDS trades wider than Bear Stearns's did in January 2008; Blue Owl's funds anchored the roughly $15 billion Abilene campus Oracle rents, with construction loans led by JPMorgan; Oracle expects positive free cash flow in the second half of fiscal 2028 and "its mid-December report is the next test". [SNIPPET, UNVERIFIED; the comparison is attributed to ZeroHedge] — [Tikr, 25 Nov 2026](https://www.tikr.com/blog/oracles-credit-swaps-blow-out-blue-owl-anchored-the-15-billion-campus-it-rents)

**CoreWeave**
- October 2026: five-year CDS widened to 1,232.6 basis points, the record, pricing a default probability above 60–65% over five years; the 2032 notes yielded above 15% and traded below 80 cents four months after issue; later readings of about 1,155 and 1,145. Bloomberg's weekly credit column ran under the headline "CoreWeave Woes Risk Shutting Down AI Junk Market". No rating downgrade was found. [SNIPPET] — [Bloomberg Tax](https://news.bloombergtax.com/bankruptcy-law/coreweave-risk-gauge-hits-record-pricing-60-odds-of-default); [AI Weekly](https://aiweekly.co/alerts/coreweave-five-year-cds-blows-out-to-1233bp-as-ai-credit-trade-cracks-oracle); [Bloomberg Government](https://news.bgov.com/bankruptcy-law/coreweave-woes-risk-shutting-down-ai-junk-market-credit-weekly)
- Earlier: data-center-linked bonds slid on 28 Apr 2026 after the OpenAI revenue report. [SNIPPET] — [Bloomberg, 28 Apr 2026](https://www.bloomberg.com/news/articles/2026-04-28/data-center-linked-bonds-slide-as-openai-report-fuels-worries)

**Blue Owl and peers** (dates within 2026 unclear in the snippets)
- Blue Owl sold about $1.4 billion of loans and permanently stopped redemptions in one fund; redemption requests at two funds totalled $5.4 billion and withdrawals were capped; one technology fund saw redemptions of 15.4% in January; Apollo, Ares, BlackRock and KKR also limited redemptions. A report that Blue Owl had trouble funding a $4 billion Pennsylvania data center drew the reply that the project "is fully funded, on time and on budget". [SNIPPET, UNVERIFIED] — [Yahoo Finance](https://finance.yahoo.com/news/blue-owl-1-4-billion-044801547.html); [AOL](https://www.aol.com/articles/blue-owl-facing-5-4-213346791.html); [Finimize](https://finimize.com/content/blue-owls-private-credit-jitters-rattle-alternative-assets)

**Meta's Hyperion vehicle**
- Structure: joint venture 80% Blue Owl funds, 20% Meta; $27.3 billion of 144A bonds issued by Beignet Investor, due 2049, priced 16 Oct 2025, anchored by PIMCO, rated A+ by S&P, off Meta's balance sheet. The bond "fell to 94.4 cents on the dollar, the lowest since it was sold"; the date of that price is not given. [SNIPPET] — [Private Credit Prep](https://privatecreditprep.com/deals/meta-hyperion-27bn-off-balance-sheet); [Forbes, 17 Jun 2026](https://www.forbes.com/sites/daraabasiita/2026/06/17/how-a-27-billion-bond-deal-quietly-funds-big-techs-ai-build-out/)

**Company statement.** Constellation's management said on 9 Nov 2026 that debt-market worries had "rattled" AI-linked power stocks. [OPENED] — [Trefis, 11 Dec 2026](https://www.trefis.com/stock/ceg/articles/633975/how-much-further-could-constellation-energy-stock-fall/2026-12-11)

**Checkpoints**

| Date | Event | Status |
|---|---|---|
| 14 Dec 2026 | Oracle fiscal Q2 results | StockAnalysis date; "mid-December" per Tikr; confirm |
| 28 Jan 2027 | Blackstone results | Estimated |
| Early February 2027 | Blue Owl, Apollo, KKR, Ares results; quarterly redemption windows | Estimated; dates not found |
| February 2027 | CoreWeave Q4 results | Estimated |

### Inferences

**Bullish story.** The debt is secured on leases to the best credits in the world; Meta's residual-value guarantee or Oracle's rent makes the paper investment grade; spreads are wide because of sentiment and offer equity-like returns; the managers earn fees on the fastest-growing asset class. **Bearish story.** The tenant's promise is only as good as the tenant's customer; Oracle's rent depends on OpenAI's revenue; when the end customer misses targets the lease, the bond and the manager's fund are repriced together; retail private-credit funds face redemptions they cannot meet from illiquid loans; new financing stops; and construction that depends on rolling financing stops with it.

**Proven versus forecast.** Proven: Oracle's debt and negative free cash flow; the managers' share-price falls. Reported but not verified against primary data: every CDS level, the bank loss and loan sale, Blue Owl's redemption figures. Forecast: default probabilities implied by CDS (they include a risk premium and overstate true odds).

**Price recognition.** Oracle equity at 11.4 times forward earnings and CDS near 400 say equity and credit agree. Blue Owl at 9.4 times forward with 14% of float short says the market doubts the fee stream. A 94-cent price on an A+ bond due 2049 is mostly duration, so that figure alone is not evidence of distress.

**Falsifiers.** Bear chain fails if Oracle's 14 Dec results show customer prepayments covering capex and CDS falls back below about 250; if CoreWeave refinances in public markets; if Blue Owl's funds meet redemptions without gates in the first quarter of 2027. It is confirmed by a first payment default or restructuring at a listed neocloud, a rating cut of Oracle to junk (it is BBB- at S&P since 9 Jul 2026 per the existing notes), or a failed or pulled data-center bond or ABS deal.

**Prior disappointments** [MEMORY]. Telecom vendor and project financing in 1999–2001; the 2007 experience that off-balance-sheet vehicles return to the sponsor when funding fails; non-traded REIT and BDC gates in 2022–2023.

### Gaps
- No primary CDS or bond-price source was opened. Oracle CDS figures range from 385 to 404 basis points across sources in one week.
- Nothing was found on data-center ABS or CMBS issuance or spreads in 2026, on GPU-backed loans, or on any outright default or pulled deal.
- Oracle's fiscal Q2 result (due about 14 Dec) is not yet out; the date needs confirming.
- The Blue Owl items are undated in the snippets and some may be from early 2026. The Apollo and Blackstone data-center exposures were not researched.
- The HSBC and ING items are headlines on an aggregator page.
- CoreWeave's 2032 notes are called "BB+ rated" in one snippet, which looks too high; not checked.

---

## C7. GPU depreciation and useful life

### Takeaway
The debate is alive but no 2026 event has settled it. No hyperscaler was found to have shortened server lives in 2026 and no GPU impairment was found. The argument has moved from accounting to cash: with capex at 38–53% of revenue and financed by debt, what matters is whether a three-year-old GPU still earns rent, and the evidence for that is the neoclouds' pricing, which was not found.

### Cited Findings
- Michael Burry argues economic life is two to three years against the four to six years booked, and estimates hyperscalers understate depreciation by about $176 billion over 2026–2028. Nvidia and CoreWeave defend four to six years. One commentary projects a 15–25% cut to Microsoft's and Alphabet's 2026–2028 EPS if lives were forced to two to three years. [SNIPPET] — [Yahoo Finance](https://finance.yahoo.com/news/fast-does-ai-chip-depreciate-164511602.html); [Dave Friedman](https://davefriedman.substack.com/p/the-176-billion-accounting-question)
- Policies: Microsoft, Alphabet, Oracle and CoreWeave use six years; Meta raised most servers and network equipment to 5.5 years in 2025, cutting depreciation by $2.3 billion in the first nine months of that year; Amazon shortened a subset of servers in 2025; Nebius moved from four to five years from January 2026. [SNIPPET; the Nebius item UNVERIFIED] — [National Law Review](https://natlawreview.com/article/deep-quarry-useful-lives-gpus-key-considerations); [Tom's Hardware](https://www.tomshardware.com/tech-industry/gpu-depreciation-could-be-the-next-big-crisis-coming-for-ai-hyperscalers-after-spending-billions-on-buildouts-next-gen-upgrades-may-amplify-cashflow-quirks)
- One tracker states that no new useful-life changes were disclosed in 10-Ks or 10-Qs filed after 5 May 2026 by Microsoft, Alphabet, Amazon, Meta or Oracle. Another source describes a Meta change in Q1 2026 that may be misattributed. [SNIPPET, UNVERIFIED, conflicting] — [Shaping Tomorrow scan, 11 Jul 2026](https://decision-intel.shapingtomorrow.com/scans/ai-automation/2026-07-11-gpu-depreciation-reset/scan.html)
- Already in the existing notes: Alphabet's Q3 2026 depreciation rose about 49% to $8.369 billion; Microsoft said about three-quarters of capex went to short-lived assets [existing notes, B2].
- The only 2026 write-down found is not GPUs: Core Scientific's $266.5 million on mining assets in Q1. [OPENED] — [Trending Topics, 6 Nov 2026](https://www.trendingtopics.eu/historically-low-hashprice-bitcoin-miners-quit-and-pivot-to-ai/)

### Inferences
- **Bearish chain:** Nvidia ships a new generation each year; older chips earn less per hour; if booked lives exceed economic lives, reported earnings are overstated and lenders' collateral is worth less than loan balances; impairments and covenant problems follow at the weakest owners first. **Bullish chain:** inference demand absorbs older chips; fully depreciated GPUs still rent; hyperscalers' six-year lives have held through two generations.
- The decisive observable is rental price per GPU-hour for prior-generation chips and renewal terms on expiring neocloud contracts, not the footnote in a 10-K.
- **Falsifiers:** bear view is confirmed by a second hyperscaler shortening lives, an impairment at a neocloud, or a lender marking down GPU collateral; bull view by renewals of older-generation capacity at prices near the original.
- **Prior disappointment** [MEMORY]: hyperscalers lengthened server lives in 2020–2023, which lifted earnings; the bears' 2025 call for imminent write-downs has not been met by a filing so far.

### Gaps
- No filing was opened. Whether any hyperscaler, Oracle or CoreWeave changed a useful life or took an impairment in 2026 remains unconfirmed.
- GPU rental-price data and second-hand values in late 2026 were not researched.

---

## C8. Space-based data centers

### Takeaway
Status only: filings and prototypes, no revenue, and no listed pure play found. It matters to this cluster only as a signal of how severe the terrestrial power and permitting constraint is perceived to be.

### Cited Findings
- SpaceX has sought approval for a constellation of up to one million satellites; the FCC reportedly approved "hundreds of thousands" of small orbital data centers; the plan is tied to SpaceX's merger with xAI; no launch date is disclosed. [SNIPPET, UNVERIFIED] — [Fierce Network](https://www.fierce-network.com/cloud/space-data-centers-starcloud-spacex-and-project-suncatcher-explained); [Quartz, 12 May 2026](https://qz.com/google-spacex-orbital-data-centers-talks-051226)
- Google's Project Suncatcher: two prototype satellites by early 2027 to test whether its TPU chips survive radiation; an analyst note dated 4 Dec 2026 says a first prototype mission confirmed TPUs can run AI workloads in space; a launch agreement with Blue Origin targets the first quarter of 2029. [SNIPPET, UNVERIFIED and partly inconsistent] — [ABI Research](https://www.abiresearch.com/market-research/insight/7788788-orbital-data-centers-move-from-filings-to-)
- Starcloud: its first satellite carried an Nvidia H100; it filed for 88,000 satellites (second filing 3 Feb 2026); a second satellite was planned for October 2026, with no confirmation found. Blue Origin's Project Sunrise: 51 satellites, deployment targeted for late 2027. [SNIPPET] — [Introl](https://introl.com/blog/orbital-data-centers-space-computing-race-2026); [Quartz, 15 Jun 2026](https://qz.com/orbital-data-center-startups-competitive-landscape-061526?.tsrc=rss)
- Economics: Google researchers put break-even at about $200 per kilogram to orbit; Falcon 9 costs about $2,700 per kilogram. [SNIPPET] — [Bisnow](https://www.bisnow.com/news/national/data-center-development/orbital-data-centers-gain-momentum-but-doubts-persist)
- SpaceX's five-year CDS was quoted at 279 basis points on 7 Dec 2026. [OPENED] — [Tilt](https://tilt.now/news/story/2026-12-07-oracles-5-year-cds-hits-record-399-7-bps-as-ai-credit-risk-3rbzcbjeyqfnhebfyswvo6rs4)

### Inferences
- The story is a response to C5: if land, power and permits on the ground are politically rationed, compute moves where there are no neighbours. The cost gap (roughly 13 times on launch cost alone) means it cannot affect 2027–2028 supply.
- **Falsifier of the hype:** no Starcloud-2 or Suncatcher prototype result by mid-2027. **Falsifier of the dismissal:** a hyperscaler signs a paid capacity contract for orbital compute.

### Gaps
- Whether Starcloud-2 launched, the FCC decision's actual scope, and SpaceX's listing or debt status were not verified.

---

## C9. Concepts I added

1. **Grid builders and electrical contractors as the winning sub-group** (PWR +41%, POWL +40%; see C2). In a year when the AI power trade lost money, the companies paid to build transmission and switchgear under contract outperformed the companies that own generation. Not researched beyond prices.
2. **Bank exposure to data-center loans** (HSBC's reported $45 million loss on a $300 million Oracle-linked loan, 17 Nov 2026; ING's reported sale of $500 million of data-center debt, 5 Nov 2026; both headline-only, UNVERIFIED). If confirmed, losses have moved from bondholders to bank balance sheets, which is a later stage of a credit cycle.
3. **Repeal of data-center tax exemptions** (Texas SB 293 and HB 167, a $3.3 billion break; snippet-only). A cheaper political tool than a moratorium and more likely to pass; it raises site costs without stopping construction.
4. **"Bring your own power and pay full cost"** as the emerging bipartisan settlement (the five conditions in Hawley's bill; PJM's proposal to exclude new large loads from auction demand; Abbott's audit criteria). It is bullish for on-site generation and bearish for merchant generators' scarcity rents.

---

## Cross-cluster calendar through mid-2027

| Date | Event | Concepts | Status |
|---|---|---|---|
| 14 Dec 2026 | Oracle results; ERCOT Batch Zero notices | C6, C5 | First estimated, second confirmed |
| 17 Dec 2026 | ERCOT audit presented to Texas PUC | C5, C1 | Confirmed |
| By about 22 Dec 2026 | PJM 2029/2030 capacity auction results | C5, C1 | Scheduled; date conflicting |
| Early Jan 2027 | New Congress seated | C5 | Estimated |
| 6 Jan 2027 | Applied Digital results | C3 | Estimated |
| 8 Jan 2027 | NRC regulation sunset date | C1 | Snippet |
| 12 Jan 2027 | Texas Legislature convenes | C5 | Snippet |
| January 2027 | Hinojosa takes office; ERCOT study resumes | C5, C1, C2, C3 | Confirmed month |
| 27–28 Jan 2027 | GE Vernova, Caterpillar, Blackstone results | C2, C6 | Estimated |
| February 2027 | Constellation 2027–2028 guidance; neocloud, Bloom, Equinix, alt-manager Q4 results | C1–C6 | Estimated |
| 28 Feb 2027 | FERC suspension of a PJM process ends | C5, C1 | Snippet; subject unclear |
| March 2027 | Palisades PPA deadline; PJM non-firm service date (16 Mar) | C1, C5 | Opened secondary; snippet |
| April–May 2027 | Earliest Texas data-center law takes effect; Q1 results | C5 | Snippet; estimated |
| 31 May 2027 | Texas session ends | C5 | Derived |
| First half 2027 | Core Scientific–AMD deliveries begin; Suncatcher prototypes | C3, C8 | Company schedules |

## Cross-cluster inferences
- One mechanism links six of the eight concepts: the end customer's revenue (OpenAI's reported shortfall) reprices the tenant's credit (Oracle, CoreWeave), which closes financing for builders (C3), which removes the buyers of on-site power (C2) and the growth premium in generators (C1), while lenders and their managers take the marks (C6). Constellation's own management named this chain on 9 Nov 2026.
- A second, independent mechanism is political (C5) and it hits the same stocks from the other side. A position in merchant generators is exposed to both at once; a position in grid builders or REITs is exposed to neither directly. The 2026 return table is consistent with that sort.
- Within every concept the 2026 winners were paid on delivered, contracted cash flow and the losers on forecasts: Bloom and Quanta against Oklo; Equinix against Applied Digital; pipelines against merchant power.
- Dates that can change the reading soonest: Oracle's results (about 14 Dec), the PJM auction (by about 22 Dec), and what the Texas governor-elect does in January.
