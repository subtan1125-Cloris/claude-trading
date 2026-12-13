# AI narrative census, cluster 01: infrastructure hardware not yet in the library

Research notes, compiled 13 Dec 2026. Prices are the close of Friday 11 Dec 2026 unless stated. Raw material, not a framework document.

**Scope.** Six hardware concepts outside the eight narratives already in the library: (1) optical interconnect and data-center networking, (2) servers and ODMs, (3) cooling, electrical equipment and construction, (4) semiconductor equipment and advanced packaging, (5) CPUs and merchant accelerator challengers, (6) hard-disk storage. Section 7 lists other hardware concepts noticed on the way.

**Tags.** [OPENED] = page opened and read through the fetch tool. [SNIPPET] = search-result text only. [DERIVED] = my arithmetic. UNVERIFIED = rests on a weak or single secondary source. [BACKGROUND] = pre-2026 history from model memory, not re-verified in this session; check before publishing.

**Method limits.**
- 57 calls were used (38 searches, 19 page fetches; 4 fetches were refused with 403/429). That is above the 30–45 budget; the overrun went on the two price-screen pages and on verifying the 10–11 Dec events.
- The fetch tool reads each page through a small model, so every [OPENED] number is one model's reading of the page. The two price sources (StockAnalysis and Finviz) agree on price and trailing P/E for every ticker, which is a useful cross-check.
- YTD and one-year returns come from StockAnalysis comparison pages, in a table the site labels "Average Return" under a "Total Return (%)" selector. Same caveat as the earlier notes file: treat as YTD return and re-check before publication.
- Forward P/E comes from the Finviz valuation screen (next fiscal year consensus). No timestamp is printed on either site. The as-of date is established indirectly: Reuters and a market wrap give Dell −8.85% to $300.80 and Nvidia +1.56% to $127.53 for Friday 11 Dec 2026, and both sites show exactly those figures.
- Several per-share prices (KLAC $142, APH $75, SNDK $86, LRCX $182) are far below pre-2026 levels while market caps are far higher. Stock splits are the likely reason; not verified.

---

## 0. Backdrop for the week of 7–11 Dec 2026 (cross-cutting)

### Cited Findings
- Index moves: on Friday 11 Dec the S&P 500 closed at 7,066.17 (+0.28%), Nasdaq +1.09%, Dow −0.31%. For the week: S&P 500 −3.16%, Nasdaq −2.48%, Dow −3.48%. The Philadelphia Semiconductor Index rose 4.24% on Friday. The Fed's dot plot signalled that two more rate increases may come in 2027. [OPENED] — [BigGo Finance, 12 Dec 2026](https://finance.biggo.com/news/bc329971-cfed-4586-b9c2-3d0308efca92)
- **Nscale pause (the first concrete order pause found in this cluster).** Nscale, which Nvidia backs, "temporarily paused construction" at its flagship Monarch Compute Campus in West Virginia while it works to secure full project financing; it denied reports that it was considering selling the site. Work is expected to resume once financing closes, expected in Q1 2027. The campus is a multiphase development planned for 8 gigawatts with more than $69 billion of projected capital investment. Nscale has equipment leases with Dell Financial Services involving about $2.54 billion of initial-term rent. [OPENED] — [Reuters via Investing.com, 11 Dec 2026](https://investing.com/news/stock-market-news/dell-shares-slide-as-nscale-financing-woes-put-ai-data-center-project-on-hold-5082421). A market wrap describes the paused site as "tied to Anthropic" and says the news helped trigger Thursday's (10 Dec) selloff. [OPENED] — [BigGo Finance](https://finance.biggo.com/news/bc329971-cfed-4586-b9c2-3d0308efca92)
- Nvidia's quarterly filing: Reuters says Nvidia "said in its quarterly filing on Thursday" (10 Dec 2026) that neoclouds have faced delays that could affect its future revenue growth and deployment. [OPENED] — [Reuters via Investing.com](https://investing.com/news/stock-market-news/dell-shares-slide-as-nscale-financing-woes-put-ai-data-center-project-on-hold-5082421). This implies the delayed 10-Q tracked under library narrative 8 has now been filed; the filing itself was not opened.
- Analysts on Nscale: Art Hogan (B. Riley Wealth) said Dell's exposure "is relatively large, both on a vendor financing front"; Gil Luria (D.A. Davidson) said the project "would likely be made whole, but the process may be longer than they would like" and expects it to be assigned to a large hyperscaler. [OPENED] — [Reuters via Investing.com](https://investing.com/news/stock-market-news/dell-shares-slide-as-nscale-financing-woes-put-ai-data-center-project-on-hold-5082421)
- Broadcom rose 8.72% on 11 Dec after fiscal Q4 AI semiconductor revenue grew 245% year on year. Micron +6.62%, Teradyne +6.78%, ASML +5.30%, Applied Materials +4.37%, KLA +4.29%, Western Digital +2.41%, Seagate +0.98%. SanDisk +0.19% after falling more than 8% on Thursday following a UBS forecast cut. [OPENED] — [BigGo Finance](https://finance.biggo.com/news/bc329971-cfed-4586-b9c2-3d0308efca92). Broadcom guided gross margin down to about 71% from 73%. [SNIPPET] — search summary of the same day's coverage.
- A second explanation for Dell's fall: Nvidia "signaled a possible shift toward owning complete AI computing systems rather than selling chips outright." The page was truncated and does not say where Nvidia said this. [OPENED, partial; UNVERIFIED] — [Coinotag, 11 Dec 2026](https://en.coinotag.com/dell-sinks-8-85-nvidia-ai-system-ownership-shift). Another headline refers to "Nvidia Testimony". [SNIPPET, UNVERIFIED] — [Around Prague](https://aroundprague.cz/en/news/us/why-is-dell-stock-down-today-shares-fall-8-52-as-ai-server-stocks-reel-from). A follow-up search found no filing or primary statement.
- 4 Nov 2026 (the day after the US midterm elections): data-center equipment stocks fell together: Vertiv −12.9%, nVent −12.7%, Eaton −9.9%. [OPENED] — [Trefis, 5 Nov 2026](https://www.trefis.com/stock/vrt/articles/622913/what-should-vertiv-stock-holders-take-from-its-third-quarter-report/2026-11-05)

### Inferences
- The late-2026 selling in hardware is about financing and margins, not orders. Where a comparison was found, the companies in this cluster that reported between late October and 10 Dec beat revenue expectations or their own guidance, and most raised guidance; the falls came on margin guidance (Super Micro, HPE, Dell's segment margin, Credo, Broadcom's gross margin), on customer financing (Nscale), and on macro days (4 Nov, the Fed).
- The market is separating suppliers by who their customer is. Names selling to the four hyperscalers and to enterprises held up in the week (Cisco +6.3% from 7 to 11 Dec while the S&P 500 fell 3.2% [DERIVED from $110.64 and $117.58]); names with neocloud and vendor-financing exposure fell (Dell −15% in two days, CoreWeave −7.24% on 11 Dec per the Reuters page ticker).

---

## 1. Optical interconnect and data-center networking

**Market labels.** "Optics" or "AI optics" (LITE, COHR, AAOI, FN; components and transceivers); "co-packaged optics (CPO)" as the next-step story (LITE, COHR, MRVL, AVGO, NVDA; GLW for fibre); "AI networking" or "Ethernet for AI" (ANET, CSCO, plus HPE/Juniper); "connectivity" or "copper versus optics" (CRDO, ALAB, MRVL, APH); "optical transport" (CIEN). Corning (GLW) trades as the fibre and glass supplier to all of them.

### Takeaway
Orders and revenue are still accelerating everywhere in this group (Lumentum +137% year on year, Arista +58.5%, Cisco +24%, Coherent data center +79%), and the group has split in price: system vendors selling to hyperscalers and enterprises are near highs (Cisco +55% YTD, Arista +45%), while component names gave back most of a large rally (Lumentum is about 37% below its pre-deal price, Credo −39% YTD, Fabrinet −27%). The single biggest event is Marvell's $115 billion all-stock agreement to buy Lumentum (2 Nov 2026), which the market punished on both sides. No order cut was found; the nearest things are a Ciena inventory charge on legacy products and Fabrinet's "program transition" dip.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 1 year | 11 Dec |
|---|---|---|---|---|---|---|---|
| CSCO | $117.58 | $463.55B | 31.36 | 19.33 | +55.47% | +49.23% | +1.29% |
| ANET | $189.56 | $239.49B | 50.82 | 31.30 | +44.67% | +43.22% | +0.79% |
| MRVL | $148.86 | $130.73B | 93.22 | 17.37 | +75.47% | +61.25% | +2.54% |
| LITE | $574.78 | $52.12B | n/a | 14.42 | +55.94% | +57.04% | +4.01% |
| COHR | $255.83 | $50.39B | 52.69 | 15.90 | +38.61% | +29.57% | +6.96% |
| GLW | $101.88 | $87.76B | 41.26 | 22.39 | +17.25% | +8.98% | +0.83% |
| CIEN | $243.01 | $34.45B | 41.83 | 13.35 | +3.91% | +9.54% | +4.04% |
| ALAB | $187.07 | $32.70B | 73.83 | 26.42 | +12.45% | +13.85% | +4.22% |
| CRDO | $88.39 | $16.71B | 27.85 | 9.03 | −38.57% | −44.05% | +1.86% |
| FN | $332.90 | $11.89B | 25.13 | 13.94 | −26.88% | −35.56% | +2.18% |
| AAOI | $34.99 | $3.18B | n/a | 8.28 | +0.37% | +0.03% | +1.54% |
| APH | $74.54 | $184.06B | 32.41 | 20.33 | +10.87% | +8.25% | +1.75% |

- Price, market cap, trailing P/E, YTD, 1 year: [OPENED] — StockAnalysis comparison pages [one](https://stockanalysis.com/stocks/compare/lite-vs-cohr-vs-aaoi-vs-crdo-vs-alab-vs-anet-vs-csco-vs-mrvl-vs-glw-vs-cien/), [two](https://stockanalysis.com/stocks/compare/dell-vs-smci-vs-hpe-vs-vrt-vs-etn-vs-fix-vs-eme-vs-pwr-vs-mod-vs-fn/), [three](https://stockanalysis.com/stocks/compare/wdc-vs-sndk-vs-cbrs-vs-nbis-vs-tsm-vs-cls-vs-aph-vs-ter-vs-onto-vs-be/). Forward P/E: [OPENED] — Finviz valuation screens [one](https://finviz.com/screener.ashx?v=121&t=LITE,COHR,AAOI,CRDO,ALAB,ANET,CSCO,MRVL,GLW,CIEN,FN,DELL,SMCI,HPE,VRT,ETN,FIX,EME,PWR,MOD), [two](https://finviz.com/screener.ashx?v=121&t=ASML,AMAT,LRCX,KLAC,TER,AMD,INTC,ARM,QCOM,STX,WDC,CBRS,CLS,APH,BE,ONTO,TSM,SNDK,MU,NVDA).

**Cisco: why the stock is up**
- Fiscal Q1 2027 (quarter ended 24 Oct 2026; released 12 Nov 2026): revenue $18.5 billion, up 24% year on year; fiscal 2027 revenue guidance raised to $74.8–75.8 billion from $72.2–73.4 billion; expected AI infrastructure revenue from hyperscalers raised to $9 billion in fiscal 2027, "more than double the total for FY26". [SNIPPET of the company release] — [Cisco release via Seeking Alpha](https://seekingalpha.com/pr/20725847)
- Described as Cisco's strongest revenue growth in 15 years. Total product orders +21%; networking product orders +28%; product orders excluding hyperscalers +14%; telco orders about +20%. Optics is the tightest area of supply. [SNIPPET; page returned 403] — [Fierce Network](https://www.fierce-network.com/broadband/cisco-posts-strongest-revenue-growth-15-years-ai-demand-fuels-networking-rebound). A second headline cites a "43% networking surge". [SNIPPET; page returned 403] — [24/7 Wall St.](https://247wallst.com/cards/cisco-systems-q1-2027-earnings-csco-01m78sqnrp0b97m9gzxb9k8pfn)
- Prior quarter (fiscal Q4 2026): $4 billion of hyperscale AI infrastructure orders in the quarter, $9.3 billion for the fiscal year. [SNIPPET] — [Nasdaq](https://www.nasdaq.com/articles/cisco-q4-earnings-call-centers-ai-networking-supercycle)
- Margin caveat: one article cites GAAP gross margin of 63.7% against 65.5% a year earlier; the release lists non-GAAP product gross margin of 63.7%. The two measures differ; not reconciled. Management flagged tariffs, supply constraints and concentration in large hyperscaler purchases. [SNIPPET]
- Cisco rose from $110.64 (7 Dec) to $117.58 (11 Dec), +6.3%, in a week when the S&P 500 fell 3.16%. [DERIVED from the earlier notes file and the snapshot above]

**Arista**
- Q3 2026 (released 3 Nov 2026): revenue about $3.66 billion, up 58.5% year on year, against guidance of $3.3 billion; described as the fastest growth since its IPO; non-GAAP EPS $1.20 against consensus $1.08. [SNIPPET] — [Business Wire via Morningstar](https://www.morningstar.com/news/business-wire/20261103862513/arista-networks-inc-reports-third-quarter-2026-financial-results); [Network World](https://www.networkworld.com/article/4244672/arista-posts-record-growth-as-ai-networking-supercycle-accelerates.html)
- Q4 guidance of $3.9–4.0 billion and a 9% after-hours rise come from one low-quality source. [SNIPPET, UNVERIFIED] — [CoinCentral](https://coincentral.com/arista-networks-anet-stock-jumps-9-after-record-revenue-growth-and-2027-outlook)

**Marvell and the Lumentum deal**
- Announced 2 Nov 2026: Marvell to acquire Lumentum in an all-stock deal with an enterprise value of $115 billion. "Lumentum shareholders will receive 4.5 Marvell shares for each share they own", valued by the companies at about $1,132 per share, "a 23.9% premium over the company's unaffected closing price on October 28". Marvell holders would own about 67% and Lumentum holders about 33%. Expected to close "in the first half of 2028"; outside date 1 Nov 2027, extendable to 1 Feb, 1 May and 1 Aug 2028 if approvals are pending. Termination fees: Marvell pays $3.2 billion if the deal fails on regulatory grounds; $5.8 billion (Marvell) or $2.9 billion (Lumentum) for a board change or rival offer. Rationale: Lumentum's indium phosphide laser fabs give Marvell its own front-end manufacturing for optical chips; more than $1 billion of run-rate cost synergies; combined addressable market of about $550 billion by 2030 (company projection). Nvidia had invested $2 billion in Lumentum and $2 billion in Marvell. On 2 Nov Marvell closed down 12.7% at $171.41 and Lumentum fell 18.6% to $684.40. [OPENED] — [Tom's Hardware, 5 Nov 2026](https://www.tomshardware.com/tech-industry/semiconductors/marvell-to-buy-lumentum-in-usd115-billion-all-stock-deal-combined-company-to-supply-scale-up-and-scale-in-optics-for-ai-data-centers). Primary documents exist but were not opened: [Lumentum 8-K exhibit](https://www.sec.gov/Archives/edgar/data/0001633978/000119312526442758/d163169dex991.htm).
- Arithmetic on the deal [DERIVED]: the $1,132 value implies a Marvell reference price of about $251.56 and an unaffected Lumentum price of about $913.64 on 28 Oct. The 2 Nov moves imply prior closes of about $196.35 (Marvell) and $840.79 (Lumentum), so both had already fallen sharply between 28 Oct and the announcement; the article does not explain this. At 11 Dec prices the offer is worth 4.5 × $148.86 = $669.87 per Lumentum share; Lumentum at $574.78 trades 14.2% below that. Lumentum is about 37% below its 28 Oct unaffected price and Marvell about 41% below its reference price.
- Marvell fiscal Q3 2027 (released 1 Dec 2026): revenue a record $3.155 billion, up 52%; data-center revenue up 75% to about $2.65 billion; non-GAAP EPS $1.11. Fiscal Q4 guidance: revenue $3.9 billion ± 5%, non-GAAP EPS $1.47 ± $0.09. Management again raised its fiscal 2028 revenue outlook relative to its 6 Oct investor day; a headline quotes the CEO at "over $22 billion". Custom silicon revenue is expected to more than double in fiscal 2028; scale-out interconnect revenue to roughly double in fiscal 2027 and grow similarly in fiscal 2028. The shares closed at $153.67 before the release and traded at $145.79 after hours (−5.13%); they were then up 81.13% YTD and down 21.76% over the prior month. [SNIPPET] — [Dow Jones via Morningstar, 1 Dec 2026](https://www.morningstar.com/news/dow-jones/202612019356/marvell-reports-higher-3q-revenue-on-strong-data-center-demand-update); [Webull/Motley Fool](https://www.webull.com/news/16023943980606464); [Let's Data Science](https://letsdatascience.com/news/marvell-guides-q4-revenue-to-39-billion-after-record-quarter-e3bc7ea4)

**Lumentum and Coherent**
- Lumentum fiscal Q1 2027 (quarter ended 26 Sep 2026): revenue $1.26 billion, up 25.5% sequentially and 136.5% year on year; non-GAAP EPS $4.57 against $1.10 a year earlier. Fiscal Q2 guidance: revenue $1.575–1.625 billion, non-GAAP operating margin 45–46%, EPS $5.90–6.20. Cash and short-term investments $2.0 billion. [SNIPPET of the company release] — [Lumentum release](https://investor.lumentum.com/financial-news-releases/news-details/2026/Lumentum-Announces-First-Quarter-of-Fiscal-Year-2027-Financial-Results/default.aspx); [SEC exhibit](https://www.sec.gov/Archives/edgar/data/0001633978/000162828026068655/lite_ex991xq1fy27.htm)
- CPO evidence earlier in 2026: Lumentum disclosed an optical circuit switch backlog of more than $400 million and an incremental co-packaged optics order for the first half of calendar 2027. [SNIPPET; undated Zacks piece] — [Nasdaq/Zacks](https://www.nasdaq.com/articles/cpo-moving-hype-backlog-lite-more-upside-ahead). JPMorgan's Samik Chatterjee (11 Jun 2026) called worries about slower CPO adoption overblown and said customers beyond Nvidia are evaluating near-package and co-packaged optics. [SNIPPET] — [MarketWatch via Morningstar](https://www.morningstar.com/news/marketwatch/20260611311/missed-the-rally-in-optical-stocks-coherent-and-lumentum-just-got-more-attractive-according-to-jp-morgan)
- 2 Mar 2026: Nvidia invested $4 billion in Coherent and Lumentum combined, which lifted the sector; on 4 Mar Credo fell 15%, Lumentum 11% and Applied Optoelectronics 7%, with "no company-specific bad news" for the latter two. [OPENED] — [24/7 Wall St. via Yahoo Finance, 4 Mar 2026](https://finance.yahoo.com/news/credo-drops-15-lumentum-11-233131021.html)
- Coherent fiscal Q1 2027 (released 4 Nov 2026): revenue $2,370.3 million, up 49.9% (56% pro forma); Datacenter & Communications $1,951.7 million, up 79% and 82% of revenue; fiscal Q2 guidance $2.55–2.75 billion; fiscal 2027 pro forma growth expected above 60%; first $3 billion quarter expected by the end of fiscal 2027. The shares fell 5.98% to $195.09 that day (single source). [SNIPPET] — [Coherent release via Finviz](https://finviz.com/news/415844/coherent-corp-reports-first-quarter-fiscal-2027-results); [24/7 Wall St.](https://247wallst.com/cards/coherent-q1-2027-earnings-cohr-01m6m6c8nses8fzp5jba8fverb)
- Coherent has since risen to $255.83, about 31% above the 4 Nov close [DERIVED], while Lumentum fell. No source found for the reason.

**Credo and Astera (copper and retimers)**
- Credo fiscal Q1 2027 (early Sep 2026): revenue $479.0 million, up 114.7%; adjusted EPS $1.20, up 130%. The stock fell about 20% that day on customer concentration and valuation worries. [SNIPPET] — [Motley Fool, 2 Sep 2026](https://www.fool.com/investing/2026/09/02/why-credo-technology-stock-plunged-20-today/)
- Credo fiscal Q2 2027 (early Dec 2026; exact date not confirmed): shipped about 1 million active electrical cables, a record; the stock fell more than 11% premarket; lower initial margins on its ZeroFlap optics line "could weigh on overall gross margins in the third and fourth quarters". Marvell has introduced a competing active electrical cable line, sampling now, with general availability expected in Q1 2027. [SNIPPET] — [Webull/Benzinga](https://www.webull.com/news/16023814204449792); [Yahoo Finance](https://finance.yahoo.com/news/credo-falls-10-premarket-despite-163136726.html); [Seeking Alpha headline: "Beat, Raise, Drop 10% - Welcome To The AI Trade Hangover"](https://seekingalpha.com/article/4877838-credo-beat-raise-drop-10-percent-welcome-to-the-ai-trade-hangover)
- Earlier pattern (4 Mar 2026): Credo's fiscal Q3 2026 revenue was $407.0 million; fiscal Q4 gross margin guidance of 64–66% against 68.6% triggered a 15% fall. [OPENED] — [Yahoo Finance](https://finance.yahoo.com/news/credo-drops-15-lumentum-11-233131021.html)
- Astera Labs: prices only; no 2026 evidence researched.

**Ciena, Fabrinet, Corning**
- Ciena fiscal Q4 2026 (released 10 Dec 2026): revenue about $1.80 billion, up 33%, above the $1.75 billion guide; adjusted EPS $1.89 against about $2.05 expected, because of a $128 million non-cash inventory charge on routing and switching products and legacy 6500 equipment; fiscal 2027 revenue guidance raised to $8.60 billion ± $200 million; fiscal Q1 adjusted gross margin 44–45%; new $5 billion buyback. The shares fell on the day (size not found) and rose 4.04% on 11 Dec. [SNIPPET] — [StockAnalysis news](https://stockanalysis.com/news/ciena-q4-fy2026-earnings-raises-outlook/); [Ciena release via Finviz](https://finviz.com/news/432166/ciena-reports-fiscal-fourth-quarter-2026-and-year-end-financial-results)
- Fabrinet (Aug 2026): fell nearly 15% in one session despite a beat and above-consensus guidance; management attributed a datacom dip to "timing and program transitions", not weaker demand. Zacks cites customer concentration and "normalization in NVIDIA-related datacom revenues". [SNIPPET] — [Seeking Alpha](https://seekingalpha.com/news/4634204-fabrinet-stock-tumbles-despite-upbeat-q1-outlook-q4-earnings-beat); [Barchart](https://www.barchart.com/story/news/3994615/fabrinet-just-lost-billions-in-market-value-due-to-nvidia-heres-why-the-reaction-is-overdone)
- Corning: no second-half 2026 evidence found (see Gaps).

**Copper versus optics: where the technology stands**
- Nvidia's Vera Rubin platform "still retains the all-copper design" inside the rack; co-packaged optics is expected first in scale-out (rack-to-rack) switches in the Rubin generation, and in scale-up links around Rubin Ultra or Feynman (2027–2028). TrendForce expects copper to remain dominant for in-rack links through at least 2028. Coherent's management expects 2027 and 2028 to be "very, very big years for near-package optics". [SNIPPET] — [Counterpoint](https://counterpointresearch.com/jp/insights/from-blackwell-to-feynman-analyzing-nvidias-optics-roadmap); [Semiconductor Engineering](https://semiengineering.com/all-ai-data-center-interconnects-will-be-optical-within-5-years/); [SemiAnalysis](https://newsletter.semianalysis.com/p/co-packaged-optics-cpo-book-scaling); [HPCwire, 20 Apr 2026](https://www.hpcwire.com/2026/04/20/inside-nvidias-silicon-photonics-roadmap/)

**Prior disappointments**
- Nvidia's CEO said in 2025 that co-packaged optics "will need to wait for wider use" in GPUs. [SNIPPET, headline] — [Reuters via AOL](https://www.aol.com/news/nvidia-ceo-says-power-saving-033107421.html)
- Arista fell after its Q3 2025 report (4 Nov 2025) on guidance worries despite a beat. [SNIPPET] — [SiliconANGLE](https://siliconangle.com/2025/11/04/arista-networks-beats-expectations-guidance-worries-investors/)
- Fabrinet fell sharply on 20 Nov 2024 on Nvidia-related worries. [SNIPPET, headline] — [Motley Fool](https://www.fool.com/investing/2024/11/20/why-fabrinet-stock-sank-today)
- Optical components went through an inventory correction at telecom and cloud customers in 2022–2023, and the 2001–2002 optical bust (JDS Uniphase, Nortel) is the sector's defining precedent. [BACKGROUND]

**Checkpoints**
- OFC 2027: technical conference 7–11 March 2027, exhibition 9–11 March, Los Angeles. **Confirmed.** [SNIPPET of the official site] — [OFC](https://www.ofcconference.org/about/)
- Marvell active electrical cables: general availability Q1 2027 (company expectation). Lumentum's incremental CPO order ships in the first half of 2027.
- Marvell–Lumentum: shareholder votes (dates not found); outside date 1 Nov 2027; close expected first half of 2028.
- Earnings, **estimated** from this year's dates: Lumentum and Coherent early Feb 2027; Arista and Cisco mid-Feb; Marvell, Credo and Ciena early March; then May–June for the following quarter.
- Nvidia GTC 2027 (usually mid-March): date not found. **Estimated.**

### Inferences

**Bull chain.** Cluster sizes grow and link speeds rise (800G to 1.6T) → optical content per GPU rises faster than GPU units → lasers (indium phosphide) are the scarce input, so suppliers have pricing power (Lumentum's 45–46% operating-margin guide) → CPO and optical circuit switching add a second product cycle in 2027–2028 → on the systems side, Ethernet takes share from InfiniBand and enterprises refresh campus networks, so Cisco and Arista grow without needing the neoclouds.

**Bear chain.** Optics demand is a derivative of accelerator shipments → if hyperscaler or neocloud capex pauses, components see it first and with leverage, because customers hold buffer inventory built during shortage → margins fall as new lines ramp (Credo) and as large customers dual-source (Marvell entering Credo's cable market) → CPO moves value from pluggable-module makers to chip and laser vendors, so some of today's winners are displaced by the next step → Marvell paid in stock at a peak valuation for the scarcest asset, and the acquirer's holders bear that.

**Proven versus forecast.** Proven by filings: revenue growth at Cisco, Arista, Lumentum, Coherent, Marvell, Ciena; the deal terms. Forecast only: Cisco's $9 billion AI revenue for fiscal 2027; Marvell's "over $22 billion" fiscal 2028; Coherent's $3 billion quarter; all CPO volume (backlog exists at Lumentum, revenue does not yet).

**Price recognition.** Systems (CSCO 19 times forward, ANET 31 times) are priced for continuation. Components are priced as cyclicals near peak: CRDO 9, AAOI 8, CIEN 13, FN 14, LITE 14, COHR 16 times forward, on trailing multiples three to five times higher. That gap means consensus has earnings rising steeply and the price does not believe it.

**Falsifiers.**
- Bull story is falsified by: a sequential revenue decline or a guide below the prior quarter at Lumentum or Coherent; Cisco cutting the $9 billion figure or reporting hyperscaler order declines; an inventory charge at a component maker on current-generation (not legacy) products; a hyperscaler announcing a transceiver inventory digestion.
- Bear story is falsified by: component names holding gross margin through the first half of 2027 while revenue keeps rising; CPO revenue showing up as incremental (not substitutive) at OFC 2027; the Nscale financing closing in Q1 2027 without wider cancellations.
- For the Marvell–Lumentum spread: a regulator's second request or a China review would widen it; a narrowing spread below about 5% would say the market expects closure.

**My reading of Cisco.** Cisco's 2026 gain looks like the Apple pattern from the earlier notes applied to hardware: a supplier that benefits from AI spending without funding it or lending to it. This is my inference; no source states it.

### Gaps
- No opened source for Cisco's or Arista's results; both rest on search summaries of company releases.
- Corning's optical segment in 2026, Astera Labs' results and Applied Optoelectronics' flat year were not researched.
- Why Coherent rose about 31% after 4 Nov, and why Marvell and Lumentum fell so far between 28 Oct and 2 Nov, were not found.
- Credo's fiscal Q2 2027 date, revenue and guidance were not found; only the cable count and stock reaction.
- No evidence either way on hyperscaler transceiver inventory levels.
- Regulatory path for Marvell–Lumentum (which jurisdictions, China) was not found.

---

## 2. Servers and ODMs

**Market labels.** "AI servers", "AI factories", "rack-scale systems"; members DELL, SMCI, HPE; adjacent EMS/ODM names CLS (Celestica) and the Taiwanese ODMs (not researched).

### Takeaway
Dell is the 2026 winner of the group (+141% YTD) because revenue doubled and AI orders ran far ahead of shipments: $180 billion booked in four quarters, $66 billion shipped, $132.3 billion of backlog. The market does not capitalise that backlog (forward P/E 8.6), and on 10–11 Dec it showed why: Dell fell 15% in two days when a customer, Nscale, paused its flagship site for lack of financing. The common bear point across all three names is that AI servers are a pass-through business whose margin falls as the mix shifts to large deployments.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 1 year | 11 Dec |
|---|---|---|---|---|---|---|---|
| DELL | $300.80 | $187.56B | 12.70 | 8.56 | +141.48% | +116.15% | −8.85% |
| HPE | $42.14 | $55.46B | 13.74 | 7.01 | +78.17% | +70.44% | −3.70% |
| SMCI | $21.58 | $14.23B | 4.55 | 3.11 | −26.27% | −38.17% | −3.53% |
| CLS | $202.33 | $25.54B | 19.35 | 9.11 | −31.56% | −41.97% | +1.98% |

- Sources as in section 1 (StockAnalysis comparison pages; Finviz for forward P/E). [OPENED]

**Dell**
- Fiscal Q3 2027 (reported 24 Nov 2026): revenue $54.9 billion, up 103%, against $49.27 billion expected; non-GAAP EPS $9.45 against $6.59 expected; AI server orders $60.2 billion in the quarter; AI backlog $132.3 billion; AI-optimised server revenue $22 billion, up 291%. Infrastructure Solutions Group revenue $42 billion and operating income $7.1 billion. Vice chairman Jeff Clarke said the company had booked $180 billion of AI orders over four quarters and shipped nearly $66 billion, with each order "rigorously vetted for customer quality and access to capital, land and power"; "Demand is durable." Fiscal 2027 guidance: revenue $202 billion, up 78%; non-GAAP EPS $29.68. [OPENED] — [Constellation Research, 24 Nov 2026](https://www.constellationr.com/insights/news/dell-delivers-blowout-q3-gains-operating-leverage)
- The fiscal 2027 revenue guide was raised from $192 billion; it was the third raise of the year. Q4 guidance: revenue $56.3 billion, adjusted EPS $8.40. Traditional servers and networking revenue rose 235% to $15.01 billion. The board authorised a $25 billion buyback. Segment operating margin is expected to narrow from 17% in Q3 to just under 15% in Q4 as AI servers dominate the mix. The shares rose about 2% after hours and were then up about 130% YTD. [SNIPPET] — [Stocktwits](https://stocktwits.com/news-articles/markets/equity/dell-stock-gains-after-hours-as-ai-server-boom-leads-record-q3-prompts-third-annual-forecast-hike/cNbsV6sR9lG); [RTTNews](https://www.rttnews.com/3717689/dell-technologies-q3-profit-soars-raises-fy27-outlook.aspx); [AI Weekly](https://aiweekly.co/alerts/dell-q3-revenue-doubles-to-549b-as-ai-server-backlog-hits-1323b-and-fy27)
- Price path around results: fell about 10% on 20 Nov 2026 in the AI selloff, heading for its worst month since relisting in 2018; fell 5.9% on 24 Nov before its own report, tied to HPE's comments on AI server profitability. [SNIPPET] — [24/7 Wall St., 20 Nov 2026](https://247wallst.com/investing/2026/11/20/dell-stock-plunges-10-in-the-ai-selloff-and-heads-for-its-worst-month-since-its-2018-return-to-the-stock-market-earnings-are-tuesday/); [Finviz/Benzinga, 24 Nov 2026](https://finviz.com/news/426818/why-is-dell-technologies-stock-falling-59-today)
- 10–11 Dec 2026: down nearly 9% on Friday and 15% over two days on the Nscale pause; Dell Financial Services leases to Nscale involve about $2.54 billion of initial-term rent. [OPENED] — [Reuters via Investing.com](https://investing.com/news/stock-market-news/dell-shares-slide-as-nscale-financing-woes-put-ai-data-center-project-on-hold-5082421); [BigGo Finance](https://finance.biggo.com/news/bc329971-cfed-4586-b9c2-3d0308efca92)
- Arithmetic [DERIVED]: segment margin 16.9% ($7.1B ÷ $42B); price ÷ fiscal 2027 EPS guide = 10.1; price ÷ annualised Q4 EPS guide = 9.0; backlog equals 65% of guided fiscal 2027 revenue; orders ran at 2.7 times shipments over four quarters; the 9 Dec close was about $354.

**Super Micro**
- Fiscal Q1 2027 (reported 3 Nov 2026): GAAP gross margin 12.7%, against 17.5% in the prior quarter and 9.3% a year earlier; non-GAAP margin down 480 basis points sequentially as sales shifted to large AI deployments. Fiscal 2027 revenue guidance raised to $72–82 billion from $65–72 billion; fiscal Q2 revenue $19.5–21.5 billion with gross margin 12–12.5%; full-year gross margin 11.8–12.2%, implying a weaker second half. One customer drives nearly half of sales; preferred-stock terms dilute the common. The shares rose about 7.2% after hours, having entered the report at their low since the prior report. [SNIPPET] — [Super Micro 8-K](https://www.sec.gov/Archives/edgar/data/0001375365/000137536526000025/smcifirstquarterfy2027busi.htm); [Zacks](https://www.zacks.com/stock/news/3023109/smci-q1-earnings-beat-on-large-ai-deployments-outlook-raised); [Finviz](https://finviz.com/news/415076/supermicro-crushes-revenue-expectations-and-lifts-fy27-outlook-but-margins-concentration-and-cash-remain-the-debate); [Earnings Whispers](https://www.earningswhispers.com/article/SMCI/r1322); [INDmoney](https://www.indmoney.com/blog/us-stocks/supermicro-q1-earnings-ai-growth-stock-outlook)

**HPE**
- Fiscal Q4 2026 (quarter ended 31 Oct 2026; reported about 23 Nov 2026): revenue about $14.5 billion, up 50%, against $14.3 billion expected; adjusted EPS $1.43; fiscal 2027 revenue growth guided at 27–35%, up to $63.1 billion; Cloud & AI operating margin 18.4% in the quarter, guided to about 14% for fiscal 2027; AI networking orders $1.2 billion and backlog $1.7 billion. AI systems backlog is reported as $10.5 billion by one source and $8.8 billion by another. The shares fell 8% after hours; one source had them up 98% YTD before the report. The CEO said supply constraints run through 2028. [SNIPPET] — [Constellation Research](https://www.constellationr.com/insights/news/hpe-q4-shines-ai-infrastructure-spurs-upgrade-cycle); [Futurum](https://futurumgroup.com/?p=99173); [Stocktwits](https://stocktwits.com/news-articles/markets/equity/hpe-stock-drops-8-after-hours-as-q1-outlook-marginally-falls-short-of-expectations/cNbrYexR9jA); [SDxCentral](https://www.sdxcentral.com/news/hpe-ceo-antonio-neri-pins-supply-constraint-plight-through-2028/)

**Celestica**
- Fell sharply after a first-quarter beat and a raised 2026 outlook; RBC said the size of the beat was smaller than its recent trend. The article flags a second-half ramp shortfall and hyperscaler deployment delays as risks. [SNIPPET, date not confirmed; UNVERIFIED] — [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/celestica-craters-10b-earnings-161700775.html)

**Memory-cost squeeze**
- No source found that quantifies memory cost pressure on server margins at Dell, HPE or Super Micro. Indirect evidence: Dell "is prioritizing servers and storage as it allocates scarce components" [SNIPPET, Zacks]; AMD said rising memory prices weighed on PC demand [SNIPPET]; Intel expects the PC slowdown to last at least through the first half of 2027 [SNIPPET]; TSMC's CEO said rising component prices are squeezing consumer and price-sensitive end markets [SNIPPET]. Links in sections 4 and 5.

**Prior disappointments**
- HPE's server margins fell in an earlier period because of excess AI server inventory during the transition to Nvidia's Blackwell. [SNIPPET] — [WWT](https://www.wwt.com/news/how-dell-lenovo-and-supermicro-are-adapting-to-nvidias-fast-ai-chip-transitions)
- Dell fell about 18% in one day on 31 May 2024 on AI server margin worries; Super Micro's 2024 accounting crisis (short-seller report in August, auditor resignation in October, delayed annual report). [BACKGROUND]

**Checkpoints**
- Nscale financing close: Q1 2027 (company expectation, per Reuters). **Company-stated, not a fixed date.**
- Earnings, **estimated**: Super Micro early Feb 2027; Dell late Feb or early March (fiscal Q4 and first fiscal 2028 guide); HPE early March.
- Nvidia's own statements on system ownership: GTC 2027 (date not found).

### Inferences

**Bull chain.** Hyperscalers, sovereigns and enterprises buy complete racks, not parts → integration, liquid cooling, financing and deployment at scale are scarce → Dell wins share and turns a $132 billion backlog into revenue through fiscal 2028 → operating expense falls as a share of revenue, so EPS grows faster than gross profit → at 8–10 times earnings with a $25 billion buyback, the stock is cheap even if growth halves.

**Bear chain.** Most of an AI server's bill of materials is Nvidia's or AMD's silicon plus memory → the integrator earns a thin margin on a pass-through (Super Micro 12%, HPE's AI unit guided to 14%) → backlog is only as good as the customer's financing; neocloud and sovereign orders can be paused (Nscale) → Dell also lends to those customers through its finance arm, so it carries credit exposure on top of order exposure → Nvidia may take more of the system itself → when shipments catch up with orders, revenue falls from a doubled base.

**Proven versus forecast.** Proven: Dell's and Super Micro's revenue and margins; the Nscale leases; the pause. Forecast or unaudited: backlog (a non-GAAP disclosure, cancellable terms unknown), fiscal 2027 guides, the Q1 2027 financing close. Unverified: the Nvidia system-ownership claim.

**Price recognition.** Forward multiples of 3 to 9 on all four names say the market treats current earnings as a peak, the same judgment it makes on Nvidia and Micron in the earlier notes. At under 9 times forward earnings after a 141% gain, Dell's price has followed earnings up without granting them a growth multiple. (Dell's multiple at the start of 2026 was not sourced, so how much of the gain was earnings and how much was multiple is not established.)

**Falsifiers.**
- Bull: backlog falling quarter on quarter while shipments are flat; a second paused or cancelled customer site; Dell disclosing reserves on Dell Financial Services receivables; segment margin below the guided "just under 15%".
- Bear: Nscale's financing closing on schedule and the site being reassigned to a hyperscaler (Luria's expectation); Dell's fiscal 2028 guide showing growth from the $202 billion base; AI server margins stabilising at Super Micro.

### Gaps
- "Top-10 S&P 500 performer" for Dell was not verified; +141% YTD at 11 Dec is.
- No Dell statement on Nscale; total Nscale order value in Dell's backlog not found.
- The Nvidia "own complete systems" claim has no primary source.
- HPE's AI backlog figure is in conflict ($10.5 billion versus $8.8 billion). HPE's exact report date not confirmed.
- Why Super Micro is down 26% YTD on a P/E under 5 was not sourced beyond margins and concentration.
- Customer mix of Dell's backlog (hyperscaler, neocloud, sovereign, enterprise) not found. This is the number that matters most.

---

## 3. Cooling, electrical equipment and data-center construction

**Market labels.** "Picks and shovels", "AI power and cooling", "data-center infrastructure", "electrification"; members VRT, ETN, MOD (equipment); FIX, EME, PWR (contractors); nVent (NVT) appears in the same basket. Bloom Energy (BE) trades as on-site power and overlaps library narrative 6.

### Takeaway
Order books doubled and the large equipment names went nowhere: Vertiv's organic orders rose more than 100% and Eaton's data-center orders more than doubled, yet the two stocks are up 6% and 2% for the year after falling 10–13% on 4 Nov. Contractors and the smaller cooling name did better (Quanta +41%, Modine +106%, Comfort Systems +18%). Vertiv stopped publishing orders and backlog in February 2026, which removes the cleanest leading indicator in the group. No order pause was reported by these companies; the Nscale construction pause (section 0) is the first one on the customer side.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 1 year | 11 Dec |
|---|---|---|---|---|---|---|---|
| VRT | $172.29 | $66.34B | 32.21 | 17.34 | +6.48% | −5.13% | +1.07% |
| ETN | $320.37 | $124.46B | 32.00 | 19.62 | +1.74% | −8.32% | +0.14% |
| MOD | $253.00 | $13.46B | 104.87 | 23.89 | +105.82% | +68.94% | 0.00% |
| FIX | $1,098.47 | $38.37B | 23.72 | 16.40 | +17.97% | +7.80% | +1.84% |
| EME | $639.48 | $28.00B | 18.47 | 15.57 | +4.75% | +2.21% | +1.31% |
| PWR | $596.07 | $89.81B | 53.94 | 27.54 | +41.34% | +29.06% | −0.42% |
| BE | $175.94 | $52.02B | 102.52 | 32.96 | +102.49% | +73.70% | −2.42% |

- Sources as in section 1. [OPENED] Modine's 0.00% daily change suggests its row may be a day stale.

**Vertiv**
- Q3 2026 (reported 28 Oct 2026): sales $4.31 billion, up 61.2%; adjusted EPS $2.21, $0.41 above the midpoint of guidance; orders "more than 100% higher than a year earlier when excluding acquisitions"; $100–150 million of delayed Q2 revenue was recognised in Q3. 2026 guidance raised: net sales $14.5–14.9 billion (midpoint up from $14.0 billion in July); adjusted EPS midpoint $7.15 (from $6.70). Q4 guidance: about $4.41 billion. Vertiv stopped reporting orders and backlog in February 2026 and is "not planning to share orders data going forward". On 2027, management said only that the "order book looks good" and customers "still place orders 12 to 18 months ahead"; the first 2027 guide comes with the February 2027 report. The stock rose 16.5% on 28 Oct and fell 12.9% on 4 Nov, ending 1.4% below its pre-report close; it traded at 37.7 times trailing earnings then. [OPENED] — [Trefis, 5 Nov 2026](https://www.trefis.com/stock/vrt/articles/622913/what-should-vertiv-stock-holders-take-from-its-third-quarter-report/2026-11-05)
- Adjusted operating margin 25.2%; adjusted free cash flow $652 million. [SNIPPET] — [Vertiv release via Finviz](https://finviz.com/news/409734/vertiv-reports-strong-third-quarter-2026-with-net-sales-growth-of-61-organic-orders-growth-over-100-and-diluted-eps-growth-of-91-adjusted-diluted-eps-growth-of-78-raises-full-year-2026-guidance-across-all-key-metrics); [DataCenterDynamics](https://datacenterdynamics.com/en/news/vertiv-shares-jump-14-percent-as-data-center-earnings-beat-expectations)

**Eaton**
- Q3 2026: record sales of $8.9 billion, up 28%; organic growth guidance raised to 13–15%; adjusted EPS $3.68, up 19.9%; data-center revenue up about 65%; data-center orders up more than 100% on a rolling twelve-month basis; total orders up 39% on a twelve-month basis with book-to-bill of 1.3; backlog up 33% (one filing analysis gives Electrical backlog of $20.4 billion, up 46%; the two figures cover different segments). Boyd Thermal (liquid cooling) has been acquired. [SNIPPET] — [Pulse 2.0](https://pulse2.com/eaton-reports-record-8-9-billion-in-third-quarter-2026-sales-up-28-and-raises-organic-growth-guidance/); [Zacks](https://www.zacks.com/stock/news/3022022/eaton-q3-earnings-top-estimates-on-strong-organic-sales-view-up); [call transcript via Webull](https://www.webull.com/news/15860963807028224); [FourWeekMBA](https://fourweekmba.com/ai-eaton-filing-electrical-backlog-reaches-20-4b-up-46/)
- Eaton fell 9.9% on 4 Nov 2026. [OPENED] — [Trefis](https://www.trefis.com/stock/vrt/articles/622913/what-should-vertiv-stock-holders-take-from-its-third-quarter-report/2026-11-05). A headline reads "Eaton's Orders Are Booming, But Its Shares Have Yet To Catch Up". [SNIPPET] — [Finimize](https://finimize.com/content/etn-asset-snapshot)

**Contractors and Modine**
- Comfort Systems: record backlog of $17.8 billion, up 89.8% year on year; shares up 31% in the year to 3 Nov 2026 against 10% for the S&P 500, with a pullback after Q3 results; the CFO retires after year-end results. [SNIPPET] — [Nasdaq/Zacks](https://www.nasdaq.com/articles/can-comfort-systems-record-backlog-keep-demand-pipeline-strong); [Finimize](https://finimize.com/content/fix-asset-snapshot)
- Quanta: record total backlog of $51.9 billion at 30 Sep 2026. [SNIPPET] — [Zacks](https://zacks.com/stock/news/3023121/buy-3-ai-led-construction-stocks-looks-more-promising-on-q3-earnings)
- EMCOR: record remaining performance obligations of $17.14 billion at Q2 2026; mechanical construction revenue up more than 31%. No Q3 figure found. [SNIPPET]
- Modine: AI data-center sales grew 73% in fiscal 2026 to more than $1.1 billion; fiscal 2027 growth expected at 60–80%. [SNIPPET]

**Prior disappointments**
- Vertiv fell roughly 30% on 27 Jan 2025 (the DeepSeek day), and the group sold off again in February 2025 on reports that Microsoft had cancelled data-center leases. [BACKGROUND]
- Two of Vertiv's five largest one-day moves in the past year were the Q3 2026 report day and a week later. [SNIPPET] — search summary of [Finimize](https://finimize.com/content/vrt-asset-snapshot)

**Checkpoints**
- Vertiv's first 2027 guide: with Q4 results, February 2027 (company statement; exact date not set). Eaton Q4 results and 2027 guide: early Feb 2027, **estimated**. Comfort Systems, EMCOR, Quanta: late Feb 2027, **estimated**.
- Nscale financing: Q1 2027.

### Inferences

**Bull chain.** Power density per rack keeps rising (Rubin-generation racks, liquid cooling) → electrical and thermal content per megawatt rises → customers order 12–18 months ahead, so 2026 orders are 2027–2028 revenue → backlogs at record levels with book-to-bill of 1.3 make 2027 the most visible year in the whole AI chain → contractors with scarce skilled labour have pricing power.

**Bear chain.** These are the longest-lead, most cancellable items in a build → orders are placed against sites, and sites depend on power interconnection, local permits and project finance → a financing pause (Nscale) or local political resistance stops the site before equipment ships → because orders doubled in 2026, even a flat 2027 order book is a negative growth rate → the stocks carry industrial multiples of 17–28 times forward, so they have further to fall than the servers on 8 times.

**Proven versus forecast.** Proven: sales, EPS, Eaton's and the contractors' backlog figures. Not auditable: Vertiv's order growth claim (no figures since February 2026). Forecast: all 2027 numbers; none of these companies has guided 2027.

**Price recognition.** Flat prices on doubled orders mean the multiple compressed during 2026: the market already assumes the order rate is a peak. The contractors and Modine have not had that compression.

**Falsifiers.**
- Bull: Eaton's book-to-bill falling below 1.0 or backlog declining; Vertiv guiding 2027 organic growth below about 20% in February; a hyperscaler (not a neocloud) pausing sites.
- Bear: Vertiv guiding 2027 growth above 30% with margins held; contractors' backlog still rising at year-end; Nscale's site financed and resumed.
- The 4 Nov election-day fall suggests a policy channel (permitting, power pricing, local opposition). A federal or state measure restricting data-center interconnection would be a falsifier of the bull story that does not show up in company guidance first.

### Gaps
- Why the midterm elections hit this group on 4 Nov was not explained in any opened source.
- Vertiv's actual backlog is unknown since February 2026.
- EMCOR's and Quanta's Q3 results and stock reactions; Modine's latest quarter; reasons for Modine's and Quanta's outperformance: not found.
- No source on the share of backlog tied to neoclouds versus hyperscalers at any of these companies.
- Bloom Energy's 102% gain was not researched.

---

## 4. Semiconductor equipment and advanced packaging

**Market labels.** "Semicap" or "WFE" (wafer fab equipment): ASML, AMAT, LRCX, KLAC; "advanced packaging" or "CoWoS" and "HBM": TSMC plus AMAT, LRCX, ONTO, and Teradyne (TER) for test.

### Takeaway
The equipment makers say they are the bottleneck: ASML says planned supply for 2027 and 2028 falls short of demand, Applied Materials is investing to double output by 2028, and Lam's industry forecast rises from about $150 billion in 2026 to above $200 billion in 2027. On the question of whether the memory shortage ends: the three memory makers are spending much more (Micron's fiscal 2027 capex is on track to exceed $50 billion against $27.4 billion), but the new cleanrooms mostly arrive from mid-2027 to 2028, and the companies themselves say supply stays tight through 2027. The one cautious voice is TSMC, which gave no 2027 capex figure and described itself as "prudent in our business planning going into 2027".

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 1 year | 11 Dec |
|---|---|---|---|---|---|---|---|
| ASML | $1,313.11 | $499.37B | 34.83 | 20.69 | +23.38% | +17.93% | +5.30% |
| AMAT | $309.87 | $243.91B | 24.55 | 12.40 | +21.19% | +13.19% | +4.37% |
| LRCX | $182.15 | $227.54B | 27.14 | 15.09 | +6.90% | +8.75% | +2.41% |
| KLAC | $142.10 | $185.15B | 35.62 | 20.02 | +17.56% | +15.30% | +4.29% |
| TER | $225.77 | $35.25B | 25.91 | 18.28 | +16.85% | +10.87% | +6.78% |
| ONTO | $172.33 | $8.46B | 56.60 | 13.40 | +9.17% | +2.35% | +2.58% |
| TSM | $330.97 | $1.58T | 22.45 | 14.35 | +9.85% | +7.85% | +2.07% |

- Sources as in section 1. [OPENED] Finviz shows TSM's market cap as $1.72 trillion; the two sites differ. For reference, Finviz shows Micron at a forward P/E of 3.67 and SanDisk at 2.39. [OPENED]

**ASML**
- Q3 2026 (14 Oct 2026): net sales €11.7 billion, gross margin 57.5%, net income €5.0 billion; Q4 guidance €14.2–15.2 billion; full-year 2026 guidance €44–45 billion (from €43–45 billion). ASML "now expects planned supply for 2027 and 2028 to fall short of customer demand"; some customers are asking to place orders for 2029 and 2030; it is studying capacity for 2028 beyond the 30% increase previously communicated. [SNIPPET of the company release] — [ASML 6-K](https://www.sec.gov/Archives/edgar/data/0000937966/000162828026065813/pressreleasefinancialresul.htm)
- Net bookings €5.40 billion against consensus of €5.36 billion; ASML expects China sales to fall "significantly" in 2027, which the CFO called normalisation. [SNIPPET] — [Reuters via Yahoo Finance](https://finance.yahoo.com/news/asmls-third-quarter-bookings-above-051227435.html)

**Applied Materials and Lam**
- Applied Materials fiscal Q4 2026 (12 Nov 2026): record revenue of $10.41 billion, up 53%; fiscal 2026 revenue $34.446 billion, up 21%; fiscal Q1 2027 guidance $11.1 billion ± $0.5 billion and non-GAAP EPS $4.35 ± $0.20 (a 14-week quarter). "We are investing so that we can double equipment output by 2028 from the fiscal fourth quarter of 2026 level." [SNIPPET of the company release] — [Applied Materials](https://ir.appliedmaterials.com/news-releases/news-release-details/applied-materials-announces-fourth-quarter-and-fiscal-year-2026)
- Lam: raised its calendar 2026 industry equipment forecast from $135 billion to $140 billion in April and later to the low (or mid) $150 billions; one piece cites spending "exceeding $200 billion in 2027". Lam expects DRAM to be the fastest-growing segment next year, then leading-edge foundry and logic, then NAND; most of a $40 billion NAND conversion spend is now expected before the end of 2027. [SNIPPET; the 2027 figure's date is unclear, UNVERIFIED] — [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/lam-research-q3-earnings-call-183826332.html); [Nasdaq](https://www.nasdaq.com/articles/lam-research-q4-earnings-call-highlights)

**TSMC: 2027 capex and CoWoS**
- 15 Oct 2026: sixth straight record quarterly profit (net profit T$763.1 billion, up 69%); 2026 revenue growth outlook raised to about 44%; 2026 capex budget unchanged at $60–64 billion; no 2027 capex guidance. Management said capex over 2026–2028 will exceed the previous three years and keep rising with customer demand; demand still far exceeds supply. The CEO cited macro uncertainty and rising component prices squeezing consumer end markets, and described the stance as "prudent in our business planning going into 2027". Allspring's Gary Tan called it "expectation management" but warned it could lead analysts to trim forecasts across the supply chain. [SNIPPET] — [Reuters via BusinessDay, 15 Oct 2026](https://www.businessday.co.za/world/international-companies/2026-10-15-tsmc-sees-record-profit-but-warns-of-2027-caution/); [Focus Taiwan](https://focustaiwan.tw/business/202610150018); [Finimize](https://finimize.com/content/tsmcs-ai-chip-engine-keeps-setting-profit-records); [The Next Web (403)](https://thenextweb.com/news/tsmc-q3-2026-record-profit-prudent-2027)
- Broker estimates of 2027 capex: Goldman Sachs and BofA about $85 billion; UBS about $90 billion (+45%), then $105 billion in 2028. CoWoS: Goldman projects 2.73 million wafers in 2027 (227,500 a month), up 114%; a separate estimate has about 130,000 wafers a month at end-2026 doubling to 260,000 by end-2028. The two CoWoS figures are on different bases. Annual 2-nanometre capacity is to more than double in 2027. [SNIPPET] — [TrendForce, 16 Oct 2026](https://www.trendforce.com/news/2026/10/16/news-after-tsmcs-3q26-earnings-key-brokerage-takeaways-as-2028-capex-forecasts-reach-us105b/); [TrendForce, 14 Sep 2026](https://www.trendforce.com/news/2026/09/14/news-tsmc-reportedly-targets-22-2nm-16-3nm-capacity-boost-by-mid-2027-cowos-to-double-by-2028/)

**Memory makers' capacity and capex (bears on library narrative 5)**
- Micron's CEO: "memory and storage supply-demand conditions could tighten further in fiscal 2027 and 2028 versus 2026"; in June the company had expected supply to "begin improving gradually in 2028". Timing of new capacity: Micron: Singapore HBM packaging early 2027, Idaho ID1 DRAM around mid-2027, Tongluo DRAM (bought from PSMC) around mid-2027, Idaho ID2 and Japan DRAM in the second half of 2028. SK hynix: first Yongin cleanroom pulled forward to February 2027, second fab June 2029; CEO said the shortage "could persist through 2030". Samsung: Pyeongtaek P5 phase 1 tool installation may move to Q2 2027 from Q3, with operations in 2028. TrendForce identifies 2028 as the inflection, with gradual ramps. [OPENED] — [TrendForce, 6 Oct 2026](https://www.trendforce.com/news/2026-10-06/news-micron-sees-tighter-memory-supply-through-fy28-when-will-the-big-threes-new-capacity-arrive/)
- Micron capex: fiscal 2026 $27.37 billion; first-half fiscal 2027 about $25 billion, including about $11.5 billion in the first quarter; second half higher; construction growing faster than equipment, aimed at cleanroom space "in late calendar 2028 and beyond". Bloomberg-based reports put fiscal 2027 on track to exceed $50 billion (a press estimate, not a company guide). The stock fell after hours on the capex figure despite a beat. [SNIPPET] — [Zacks](https://www.zacks.com/stock/news/2998922/mu-q4-earnings-call-points-to-tighter-supply-and-higher-investment); [Zacks](https://zacks.com/stock/news/3036294/micron-s-higher-fy27-capex-can-supply-security-boost-its-growth-further); [Stocktwits](https://stocktwits.com/news-articles/markets/equity/mu-stock-drops-after-hours-micron-s-heightened-capex-forecast-overpowers-q4-beat-expectation-beating-q1-guidance/cZMFVZfRBLS); [Herald Corp](https://biz.heraldcorp.com/article/10890090)
- SK hynix approved $38.3 billion for new fabs in South Korea. TrendForce estimates HBM will take about 30% of the three makers' DRAM capacity in 2027 for 13% of bits. UBS expects DRAM undersupply at least through Q2 2028. A DigiTimes report says all 2027 DRAM and HBM capacity is already allocated (unnamed sources). [SNIPPET; last item UNVERIFIED] — [Motley Fool, 17 Aug 2026](https://fool.com/investing/2026/08/17/why-this-memory-chip-boom-may-have-more-staying-po); [TweakTown](https://www.tweaktown.com/news/113004/memory-capacity-for-all-of-2027-has-reportedly-been-booked-and-sold-with-no-more-dram-or-hbm-available/); [CSIS](https://www.csis.org/analysis/beyond-memory-cycle-ai-hbm-and-new-semiconductor-shortage)
- Samsung and SK hynix shares fell more than 10% around 14–15 Oct 2026 in a selloff tied to worries about further Fed rate increases. [SNIPPET] — Reuters syndication, via search summary.

**Prior disappointments**
- ASML's October 2024 bookings miss and guidance cut (shares fell about 16% in a day); the 2019 and 2022–2023 memory downturns, when memory makers cut capex and equipment orders fell. [BACKGROUND]

**Checkpoints**
- TSMC Q4 2026 results and 2027 capex budget: mid-January 2027, **estimated** (not confirmed). This is the most important single date in this section.
- Micron fiscal Q1 2027 results: second half of December 2026, **estimated**; the date was not found.
- ASML Q4 results and 2027 guidance: late January 2027, **estimated**. Lam and KLA: late January, **estimated**. Applied Materials fiscal Q1: mid-Feb 2027, **estimated**.
- Physical milestones: SK hynix Yongin first cleanroom (Feb 2027); Samsung P5 tool move-in (Q2 2027); Micron ID1 and Tongluo (around mid-2027).

### Inferences

**Bull chain.** AI needs leading-edge logic, HBM and advanced packaging all at once → all three are capacity-constrained → foundries and memory makers raise capex together (the first synchronised logic-plus-memory upcycle in years) → equipment makers are sold out through 2028 and add their own capacity → equipment revenue follows capex with a lag, so 2027 is visible even if end demand softens.

**Bear chain.** Equipment is the most levered link: orders depend on customers' expectations two years out → memory makers are funding record capex out of record prices; if prices turn (UBS cut SanDisk estimates on 10 Dec), capex is the first thing cut, as in 2019 and 2023 → China, a large share of 2024–2026 equipment sales, is declining "significantly" → equipment makers doubling their own output by 2028 is the classic late-cycle capacity response → new cleanrooms arriving in 2028 would then meet a softer market.

**On whether the memory shortage ends in 2027.** The evidence found says no, on supply grounds: almost no new cleanroom output before mid-2027, HBM consuming 30% of capacity for 13% of bits, and the makers' own statements. That makes library narrative 5 a demand question for 2027 and a supply question for 2028. The equipment order pattern (construction ahead of tools at Micron) is the thing to watch: tool orders pulled forward would signal that supply relief is coming sooner.

**Proven versus forecast.** Proven: ASML's, Applied's and TSMC's reported results; Micron's fiscal 2026 capex. Forecast: every 2027 figure (industry spending above $200 billion, TSMC capex of $85–90 billion, Micron above $50 billion).

**Price recognition.** Equipment stocks are up 7–23% YTD on 12–21 times forward earnings: moderate recognition, well below memory's price gains. The market is paying less for the suppliers of the capacity than for the owners of the shortage.

**Falsifiers.**
- Bull: TSMC guiding 2027 capex at or below about $70 billion; a memory maker cutting or deferring capex; ASML bookings falling below about €4 billion for two quarters; DRAM contract prices falling quarter on quarter.
- Bear: TSMC guiding $85 billion or more in January; memory makers pulling tool installation forward again; equipment makers reporting customer prepayments for 2028–2029 slots.

### Gaps
- KLA and Teradyne: prices only; no results or guidance researched.
- No primary source for TSMC's call; CoWoS numbers are broker or press estimates.
- SK hynix and Samsung 2026 and 2027 capex figures were not found.
- Micron's forward multiple of 3.67 and the market-cap discrepancy between sources (Finviz $969 billion at $756.75; the earlier notes had $769.6 billion at $678.12) were not reconciled.
- The date of Lam's "above $200 billion in 2027" statement is unclear.

---

## 5. CPUs and merchant accelerator challengers

**Market labels.** "Nvidia alternatives" or "second source" (AMD; Cerebras; Qualcomm); "Intel turnaround" or "national champion foundry" (INTC); "Arm in the data center" or "agentic CPU demand" (ARM, AMD's EPYC, Intel's Xeon).

### Takeaway
AMD is the one challenger whose story reached reported numbers in 2026: data-center revenue up 97%, the MI450/Helios rack shipping in volume, a Q4 guide of $17 billion and a statement that 2027 revenue could grow more than 80%. Its named AI customers are the two model labs whose funding is the library's bear case (OpenAI and Anthropic) plus Meta, Microsoft and Oracle. Intel's 48% gain rests on a recapitalised balance sheet, server CPU demand and a first unnamed 18A customer; the foundry still loses money. Cerebras went public at $185 in May, closed its first day at $311 and is now at $105.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 1 year | 11 Dec |
|---|---|---|---|---|---|---|---|
| AMD | $420.28 | $696.12B | 91.09 | 23.62 | +96.25% | +89.81% | +3.15% |
| INTC | $54.65 | $290.46B | n/a | 30.47 | +48.10% | +34.01% | +2.57% |
| ARM | $156.95 | $167.94B | 178.66 | 51.30 | +43.58% | +10.90% | +3.18% |
| QCOM | $155.65 | $166.55B | 12.26 | 12.88 | −7.07% | −12.76% | +2.43% |
| CBRS | $105.31 | $25.59B | n/a | n/a | IPO at $185 on 14 May 2026 | n/a | +4.59% |

- Sources as in section 1. [OPENED]

**AMD**
- Q3 2026 (reported 3 Nov 2026): revenue $13.38 billion, up 45%, against consensus of $13.09 billion; non-GAAP EPS $2.09 against $1.94; data-center revenue $8.5 billion, up 97%, and 64% of revenue (47% a year earlier); client and gaming $3.7 billion, down 8%; embedded $1.1 billion, up 29%. AMD began shipping the MI455X in volume in the quarter; lead customers brought first Helios racks online; deployments are expected to rise substantially in Q4 as Dell, HPE, Lenovo and Super Micro begin shipping systems. Customers named: Anthropic, Meta, Microsoft, OpenAI, Oracle. Q4 guidance: revenue $17 billion ± 3% (midpoint +66% year on year). On 2027, the CEO said the company "could grow more than 80%" on current visibility and that the server business should roughly double. Demand exceeds supply. [OPENED] — [Constellation Research, 3 Nov 2026](https://www.constellationr.com/insights/news/amd-q3-shines-data-center-revenue-nearly-doubles)
- Q4 guide compared with a consensus of $16.2 billion; non-GAAP gross margin guided to about 55%; data-center sales expected to grow about 50% sequentially; about 80% of 2027 sales expected from data-center chips; rising memory prices weighed on PC demand; free cash flow fell to $554 million from $1.558 billion. One source says the stock rose 8%. [SNIPPET; stock move UNVERIFIED] — [Tech Insider](https://tech-insider.org/amd-q3-2026-earnings-17b-q4-forecast-data-center-97-percent-2026); [Beinsure](https://beinsure.com/news/amd-stock-jumps-8-as-q3-earnings-beat-estimates-on-ai-demand/); [Xenospectrum](https://xenospectrum.com/en/amd-q3-2026-data-center/)
- Contracts: OpenAI's first 1-gigawatt deployment of MI450 was set to begin in the second half of 2026; AMD issued OpenAI a warrant for up to 160 million shares vesting on milestones. [SNIPPET] — [OpenAI](https://openai.com/index/openai-amd-strategic-partnership). AMD is investing up to $5 billion in Anthropic, which will deploy 2 gigawatts of MI450-series GPUs in Helios racks, the first gigawatt shipping in the first half of 2027. [SNIPPET] — [Fierce Network](https://fierce-network.com/cloud/amd-launches-full-stack-ai-compute-agentic-era)
- Later price path: closed at $489.19 on 19 Nov 2026 (−7.72%), per the earlier notes file; $420.28 on 11 Dec.
- Conflict: one search summary says Helios MI455X mass production slipped to Q2 2027, which contradicts the volume shipments above. Source not identified. [SNIPPET, UNVERIFIED]

**Intel**
- Q3 2026 (29 Oct 2026): revenue $16.5 billion, up 21%; GAAP EPS $0.60; non-GAAP EPS $0.52; Intel Foundry revenue $6.7 billion, up 58%; Data Center and AI revenue up 78% to $7.3 billion; a $23 billion public equity offering completed in the quarter; Q4 revenue guidance $15.0–16.0 billion; the CFO expects the PC slowdown to continue at least through the first half of 2027; Intel 14A 0.9 process design kit released in October. [SNIPPET of the company release] — [Intel 8-K](https://www.sec.gov/Archives/edgar/data/0000050863/000005086326000188/q326earningsrelease.htm); [Verdict](https://www.verdict.co.uk/intel-q3-2026-results/)
- One analysis flags non-GAAP gross margin falling to around 38% as a concern; headlines describe Intel's AI server chips as sold out and quote the CEO: "I just cannot supply enough". [SNIPPET, UNVERIFIED; headlines and a search summary only] — [Verdict](https://www.verdict.co.uk/intel-q3-2026-results/); [Yahoo Finance](https://finance.yahoo.com/news/sold-ai-chips-growing-foundry-155141122.html); [TIKR](https://www.tikr.com/blog/intel-soars-8-on-first-outside-18a-customer-as-ceo-says-i-just-cannot-supply-enough)
- Foundry economics: an operating loss of about $1.85 billion on $6.697 billion of revenue; external foundry revenue only $411 million. [SNIPPET, one source] — [24/7 Wall St., 19 Nov 2026](https://247wallst.com/investing/2026/11/19/intels-ceo-says-it-just-signed-the-first-customer-for-18a/)
- 18 Nov 2026: CEO Lip-Bu Tan said Intel had signed its first external 18A customer (unnamed; the technology chief said it is for 18A-P) and put 18A yields at 70%. The shares rose about 8% (one report) or 4.6% intraday on 19 Nov (another). Fortinet was the first foundry customer, on 21 Jul 2026, on the older Intel 4 process. Management expects outside customers to commit to 14A by mid-2027 and has warned it may pause 14A if demand falls short. [SNIPPET; TIKR page returned 429] — [TIKR](https://www.tikr.com/blog/intel-soars-8-on-first-outside-18a-customer-as-ceo-says-i-just-cannot-supply-enough); [Motley Fool, 19 Nov 2026](https://fool.com/investing/2026/11/19/why-intel-stock-is-gaining-today)
- Government and strategic holders: the US government took a 9.9% stake through an $8.9 billion investment at $20.47 a share (2025), diluted to about 8.4% by March 2026; Nvidia invested $5 billion at $23.28; SoftBank $2 billion. Apple is reportedly evaluating Intel's foundry for low-end M-series chips from 2027. [SNIPPET, UNVERIFIED for the Apple item] — [Yahoo Finance](https://finance.yahoo.com/news/trump-says-proud-intel-buy-191727579.html); [Yahoo Finance](https://finance.yahoo.com/news/sold-ai-chips-growing-foundry-155141122.html)

**Arm**
- Launched its first own data-center chip, the AGI CPU, co-designed with Meta; customer demand reported at more than $2 billion across fiscal 2027 and 2028; shipments expected to begin at the end of 2026. Fiscal Q1 2027 (29 Jul 2026): revenue $1.29 billion, up 22%; the stock fell more than 8%. [SNIPPET] — [DataCenterDynamics](https://www.datacenterdynamics.com/en/news/arm-says-agi-cpu-demand-has-surpassed-2bn-reports-record-royalty-and-licensing-results/); [Arm newsroom](https://newsroom.arm.com/news/arm-q1-fye27-results); [Quartz](https://qz.com/arm-holdings-record-revenue-ai-chip-demand-earnings-073026)

**Qualcomm**
- AI200 racks were due to be commercially available in 2026 and AI250 in 2027; Saudi Arabia's Humain targets 200 megawatts of AI200/AI250 capacity from 2026; a March 2026 company post says AI200 racks "will begin deployment this year". No shipment or revenue figure has been disclosed. [SNIPPET] — [Qualcomm](https://www.qualcomm.com/news/onq/2026/03/ai-inference-that-scales-qualcomm-ai200-infrastructure-management-suite); [DataCenterDynamics](https://www.datacenterdynamics.com/en/news/qualcomm-launches-ai200-and-ai250-chip-offering-targeting-inferencing-workloads-at-rack-scale/)

**Cerebras**
- IPO priced at $185 (range raised from $115–125 to $150–160), 30 million shares, about $5.55 billion raised, more than 20 times oversubscribed, $56.43 billion fully diluted value. First day, 14 May 2026: opened at $350, closed at $311.07 (+68%). OpenAI contract: 750 megawatts of inference capacity, expandable to 2 gigawatts by 2030; value reported as more than $10 billion or more than $20 billion depending on the source. Customer concentration is the flagged risk. [SNIPPET] — [TechCrunch, 14 May 2026](https://techcrunch.com/2026/05/14/cerebras-raises-5-5b-kicking-off-2026s-ipo-season-with-a-bang); [Yahoo Finance](https://finance.yahoo.com/sectors/technology/articles/cerebras-jumps-69-nasdaq-debut-100100124.html); [Quartz](https://qz.com/cerebras-ipo-pricing-185-dollars-ai-chips-051426)
- At $105.31 the stock is 43% below its IPO price and 66% below its first-day close [DERIVED]; trailing revenue $755.77 million [OPENED, StockAnalysis].

**Prior disappointments**
- Intel: repeated process delays (10nm, 7nm), the 2024 dividend suspension and foundry customer slippage. AMD: AI GPU revenue guides in 2024 that trailed investor hopes. Cerebras: a first IPO filing in 2024 that was withdrawn in 2025. [BACKGROUND]

**Checkpoints**
- AMD Q4 2026 results and 2027 guide: early Feb 2027, **estimated**. Intel Q4: late Jan 2027, **estimated**; one source notes Intel has not set a date. Arm and Qualcomm: early Feb, **estimated**.
- AMD–Anthropic first gigawatt: first half of 2027 (company statement). Intel 14A customer commitments: by mid-2027 (management expectation). Arm AGI CPU first shipments: end of 2026.

### Inferences

**Bull chain (AMD).** Large buyers want a second supplier to discipline Nvidia's price and secure supply → the model labs and hyperscalers sign multi-gigawatt commitments → Helios gives AMD a rack-level product for the first time → data-center mix rises to 80% of revenue with operating leverage → Nvidia's governance turmoil (library narrative 8) raises the value of a second source. Agentic workloads also raise general-purpose CPU demand, which helps AMD, Intel and Arm together.

**Bear chain (AMD).** The 2027 growth guide rests on OpenAI and Anthropic deployments → those are financed by the same capital markets that just paused Nscale → AMD has paid for demand with equity (warrants to OpenAI, up to $5 billion into Anthropic), the same circular pattern the library tracks for Nvidia → gross margin near 55% against Nvidia's 70%-plus shows the price AMD pays for entry → at 24 times forward earnings that already assume the 80% growth, a slip in rack deployment timing is not priced.

**Intel.** Bull: government as shareholder, $23 billion of new equity, server CPUs sold out, first 18A customer, 14A decisions by mid-2027. Bear: external foundry revenue of $411 million a quarter against a $1.85 billion quarterly loss; the PC market shrinking because memory is expensive; dilution; 30 times forward earnings for a business whose gross margin is guided toward 38%.

**Proven versus forecast.** Proven: AMD's and Intel's Q3 figures; Cerebras's IPO terms. Forecast: AMD's 2027 growth; all gigawatt schedules; Intel's 14A commitments; Arm's $2 billion of AGI CPU demand; any Qualcomm data-center revenue.

**Price recognition.** AMD (24 times forward, 91 trailing) and Arm (51 forward) are the only names in this whole cluster priced for acceleration; everything else is priced for a peak. That asymmetry is the point made in the earlier notes, and it is now sharper.

**Falsifiers.**
- AMD bull: Q1 2027 guide below Q4's $17 billion; a customer deferring Helios deployments; gross margin below 53%; OpenAI's warrant milestones not vesting.
- AMD bear: 2027 guide formally issued at +80% or higher in February with named non-lab customers taking a growing share.
- Intel bull: no named 18A customer by mid-2027; 14A paused; another equity raise.

### Gaps
- AMD's stock reaction to Q3 and the reason for its fall from $489 to $420 are not sourced beyond market-wide selling.
- The Helios "slip to Q2 2027" claim conflicts with opened evidence and has no identified source.
- Intel's Q3 gross margin, the identity of the 18A customer and Intel's exact 2026 drivers by month were not found; government-stake figures are snippet-only.
- Arm's November 2026 results and the reason for its 44% gain were not found. Qualcomm has disclosed no AI200 numbers.
- Cerebras's results since listing and the reason for its fall were not researched.

---

## 6. Hard-disk storage

**Market labels.** "AI storage", "nearline HDD", "HAMR" (heat-assisted magnetic recording); members STX, WDC. SanDisk (SNDK) belongs to library narrative 5.

### Takeaway
Both hard-drive makers are up about 80% in 2026 on revenue growth near 55–60% and gross margins near 58% (Seagate's was 40% a year earlier). The mechanism is price, not units: Seagate says it is adding capacity through areal density, not more drives, and has contracts fixing configuration and price for all of calendar 2027. Forward multiples near 7.5 say the market treats this as a cyclical peak, the same judgment as on memory.

### Cited Findings

**Price snapshot (close of 11 Dec 2026)**

| Ticker | Price | Market cap | Trailing P/E | Forward P/E | YTD 2026 | 1 year | 11 Dec |
|---|---|---|---|---|---|---|---|
| STX | $509.54 | $116.97B | 26.72 | 7.75 | +85.63% | +71.47% | +0.98% |
| WDC | $303.89 | $113.75B | 11.79 | 7.49 | +76.68% | +67.28% | +2.41% |
| SNDK (reference) | $85.59 | $97.43B | 5.51 | 2.39 | +188.45% | +194.05% | +0.19% |

- Sources as in section 1. [OPENED]

- Seagate fiscal Q1 2027 (quarter ended 2 Oct 2026; reported 27 Oct 2026): revenue $4.2 billion against $2,629 million a year earlier; non-GAAP gross margin 57.8% against 40.1%; operating cash flow $1.7 billion, free cash flow $1.5 billion; gross debt reduced to $2.4 billion. Fiscal Q2 guidance: non-GAAP EPS $9.20 ± $0.20; revenue of $4.8 billion per one source. [SNIPPET] — [Seagate release via Finviz](https://finviz.com/news/409313/seagate-technology-reports-fiscal-first-quarter-2027-financial-results); [24/7 Wall St.](https://247wallst.com/cards/seagate-technology-q1-2027-earnings-stx-01m5zg90mk29dvmt5zgqe2kcj1)
- On the 27 Oct call a Morgan Stanley analyst pressed on pricing; management framed capacity growth as coming from areal density, not higher unit production; HAMR drives are expected to be about half of the nearline exabyte run rate by the end of calendar 2026; the stock fell after hours. [SNIPPET] — [24/7 Wall St., 28 Oct 2026](https://247wallst.com/investing/2026/10/28/seagate-says-it-cant-make-hard-drives-fast-enough-for-ai/)
- July 2026: Seagate has customer contracts "defining product configuration and pricing terms covering the entirety of calendar 2027"; an analyst estimated price per exabyte could rise nearly 20% year on year. [SNIPPET] — [Blocks and Files, 30 Jul 2026](https://www.blocksandfiles.com/disk/2026-07-30/seagate-hamring-customers-generating-more-and-more-/tb/5281058)
- Western Digital fiscal Q1 2027 (quarter ended 2 Oct 2026; reported 21–22 Oct 2026): revenue $4.38 billion, up 55%; non-GAAP gross margin 58.1%; non-GAAP EPS $4.64. Fiscal Q2 guidance: revenue $5.1 billion ± $100 million (up 66–72%), gross margin 60–61%, EPS $5.80 ± $0.20. Dividend raised 17% to $0.175. [SNIPPET of the company release] — [WD 8-K](https://www.sec.gov/Archives/edgar/data/0000106040/000162828026066882/a4ex991-pressreleaseq127.htm); [Business Wire via Morningstar](https://www.morningstar.com/news/business-wire/20261021044277/wd-reports-fiscal-first-quarter-2027-financial-results)
- Western Digital is extending its current recording technology and ships its own HAMR drive in 2027; a Zacks piece notes that new capacity could pressure pricing. [SNIPPET] — [24/7 Wall St., 14 Sep 2026](https://247wallst.com/investing/2026/09/14/seagate-vs-western-digital-one-moved-first-on-ai-storage-demand-the-other-is-playing-it-safe/); [Zacks](https://www.zacks.com/stock/news/3001700/seagate-vs-western-digital-which-hdd-stock-has-more-room-to-run)
- Arithmetic [DERIVED]: Seagate revenue growth about 60%; price ÷ annualised Q2 EPS guide = 13.8 for Seagate and 13.1 for Western Digital. The Finviz forward multiples near 7.5 therefore assume earnings nearly double again from the guided run rate.

**Prior disappointments.** The 2022–2023 nearline downturn, when cloud customers digested inventory and both companies' revenue fell sharply. [BACKGROUND]

**Checkpoints.** Seagate and Western Digital fiscal Q2 results: late January 2027, **estimated** (Seagate reported on 27 Jan in 2026). Western Digital HAMR launch: 2027 (no date).

### Inferences

**Bull chain.** AI training data, logs and generated video are stored on nearline disks because flash is several times dearer per bit and is itself short → two suppliers control the market and neither is adding unit capacity → price per exabyte rises while cost per exabyte falls with HAMR → margins expand and 2027 prices are already under contract.

**Bear chain.** This is the 2021–2022 pattern: tight supply, long contracts, then customers discover they over-ordered → contracts fix price but volume commitments are unknown → Western Digital's HAMR arrival in 2027 adds exabyte capacity just as contracts roll → if NAND prices fall (the UBS cut on SanDisk), flash takes back share at the margin.

**Proven versus forecast.** Proven: both companies' reported revenue and margins. Forecast: fiscal Q2 guides; that contracts hold through 2027.

**Falsifiers.** Bull: gross margin flat or down sequentially at either company; a hyperscaler renegotiating 2027 terms; nearline exabyte shipments falling. Bear: fiscal Q3 guides (given in late January) still rising and 2028 contracts signed at higher prices.

### Gaps
- Seagate's fiscal Q2 revenue guide rests on one source and conflicts with another's account. Neither company's results page was opened.
- No industry data on nearline exabyte shipments or price per terabyte was found.
- Customer inventory levels are unknown.

---

## 7. Other hardware concepts noticed (not researched in depth)

- **Optical consolidation / M&A.** The Marvell–Lumentum deal makes "who is next" a tradable idea; Coherent's 31% rise since 4 Nov fits that, but no source says so. Inference only.
- **EMS and contract manufacturers** (Celestica −32% YTD, Fabrinet −27%): the market treats them as the first to feel program transitions and deployment delays. See sections 1 and 2.
- **Connectors and copper** (Amphenol +11% YTD, 20 times forward): the beneficiary of copper staying inside the rack through 2028. Not researched.
- **On-site power / fuel cells** (Bloom Energy +102% YTD, 33 times forward): belongs with library narrative 6. Not researched.
- **Neocloud construction financing** (Nscale; Nebius +0.7% YTD; CoreWeave): belongs with library narrative 3, but it is now the main transmission channel into hardware names.
- **Test** (Teradyne +17% YTD, +6.8% on 11 Dec): not researched.

---

## 8. Consolidated checkpoint calendar through mid-2027

| When | Event | Status |
|---|---|---|
| Second half of Dec 2026 | Micron fiscal Q1 2027 results (capex, pricing) | Estimated; date not found |
| Mid-Jan 2027 | TSMC Q4 results and 2027 capex budget | Estimated |
| Late Jan 2027 | ASML, Lam, KLA, Intel, Seagate, Western Digital results | Estimated |
| Early Feb 2027 | AMD (2027 guide), Lumentum, Coherent, Super Micro, Eaton, Arm, Qualcomm | Estimated |
| Feb 2027 | Vertiv Q4 and first 2027 guide | Company-stated month |
| Feb 2027 | SK hynix Yongin first cleanroom | Press-reported target |
| Mid-Feb 2027 | Cisco fiscal Q2, Arista Q4, Applied Materials fiscal Q1 | Estimated |
| Late Feb – early Mar 2027 | Dell fiscal Q4 and fiscal 2028 guide; HPE; Marvell; Credo; Ciena; contractors | Estimated |
| Q1 2027 | Nscale project financing expected to close | Company expectation |
| Q1 2027 | Marvell active electrical cables generally available | Company expectation |
| 7–11 Mar 2027 | OFC 2027, Los Angeles (CPO announcements) | Confirmed |
| Mar 2027 (typical) | Nvidia GTC | Date not found |
| First half 2027 | AMD–Anthropic first gigawatt ships; Lumentum CPO order ships | Company statements |
| Q2 2027 | Samsung P5 tool installation | Press-reported |
| Mid-2027 | Micron ID1 and Tongluo DRAM; Intel 14A customer commitments | Company or press expectation |
| 1 Nov 2027 | Marvell–Lumentum outside date (extendable into 2028) | Confirmed in deal terms |

---

## 9. Updates to the earlier notes file

- Nvidia's delayed 10-Q appears to have been filed on Thursday 10 Dec 2026 (Reuters wording, not the filing itself).
- Cisco is now +55.47% YTD at $117.58 (was +46.29% at $110.64 on 7 Dec).
- Micron closed at $756.75 on 11 Dec (was $678.12 on 7 Dec); Nvidia $127.53 (was $130.87); AMD $420.28 (was $428.69).
- Reasons for AMD's 2026 gain, listed as a gap in B4, are now sourced (section 5).
