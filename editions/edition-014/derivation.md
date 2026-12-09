# Edition #14 — Derivation Record
1OF1 Research Daily Global Mining Intelligence — Tue Dec 8, 2026
All figures read live 2026-12-08, about 08:44-09:00 CST (14:41 UTC price reads), sources per line.

## Standard model
Adjusted revenue = gross x 0.98 uptime x (1 - pool fee); Energy/day = kW x 24 x 0.98; Operating net = adjusted revenue - electricity; Depreciation/day = price / useful life (1095d new ASICs, 730d used or bought GPUs); Economic net = operating net - depreciation. Reference $0.10/kWh.

## Global conditions
- $BTC about $47,080 (Finnhub/Binance, Dec 8 14:41 UTC: open $46,533.60, high $48,266.67, low $46,293.68, +1.17%). Other same-day reads $47,609-$47,780 by source and hour — the board prints the latest timestamped read and names the spread.
- Difficulty 145.09T, unchanged since Nov 27. Network hashrate about 988.6 EH/s (Simple Mining 7-day, Dec 8).
- Next adjustment: block 979,776, about Dec 12; estimates -6.47% in 487 blocks (Simple Mining), -6.48% (mempool via JouleMath, Dec 8 09:18 UTC), -6.64% in 495 blocks (Miners.pl live, Dec 8). Range -6.5% to -6.6% used, about 76% of the period elapsed.
- Hashprice: $20.89 (Luxor via Simple Mining, Dec 8 05:00 CT), $20.90 (mempool-derived, JouleMath Dec 8 09:18 UTC), $22.00 (Firsthand Bitcoin daily, Dec 8). Board uses $20.90, the two closest methods agreeing. Context: Luxor read $19.04 on Dec 6, first under $20, about 27% below the Nov 29 record low of $25.93.
- $ZEC about $745.22 (Finnhub, Dec 8 14:41 UTC, -3.14% on the day, range $722-$793). Network about 38.2 GSol/s (equihash.com, Dec 8 14:08 UTC); other reads 37.6-38.4 GSol/s the same day.
- $PRL network about 102 EH/s (WhatToMine, Dec 8 crawl). RTX 4090 revenue reads: WhatToMine $4.13, MinerList $4.47 gross. WhatToMine used for continuity.
- $XMR CPU mining only (Edition 2 correction stands).

## Accountability — grading Edition 13
- Hashprice near $20-$22 if $BTC held near $46,000-$47,000: CORRECT — $BTC about $47,080; hashprice $20.89-$22.00 across methods.
- December difficulty -5.5% to -6.0%: CHANGED, firmer — now -6.5% to -6.6% at about 76% elapsed.
- Leaderboard Z15 Pro #1 / RTX 4090 on $PRL #2: HOLDS.
- S21 XP loses $3.18/day at $0.10, break-even about $0.063: HOLDS in direction, near in size — today -$3.10, break-even about $0.064.
- $ZEC price and network as the leader's variables: CORRECT in form — today price eased about 3% and the network held near 38.2-38.5 GSol/s, so the day followed the price leg.
- Vast verified host about $6/day: HOLDS as the series verified figure; list typical $0.52/hr on demand (Dec 8 13:20 UTC, 207 offers), interruptible typical $0.40.

## Leaderboard derivations (Pass 2 verified)
1. Antminer Z15 Pro — $ZEC. Coins/day derived firsthand: 840,000 / 38,200,000,000 x 1,440 $ZEC/day to miners (NU7: 3,456 blocks x 0.41666668 to miner) = 0.03166 $ZEC/day. Gross 0.03166 x $745.22 = $23.60. Pool 1%: adjusted 23.60 x 0.98 x 0.99 = $22.89. Power 2.78 kW -> 65.39 kWh -> $6.54. Operating $16.35. Depreciation $9,700/1095 = $8.86. Economic net $7.49/day at the typical price. Second camp: MiningReturns Dec 8 snapshot ($744.47, 37.9 GSol/s) put the same machine near 0.0316 $ZEC/day — agreement. Order-book depth: $ZEC trades at scale (market cap about $13.0B, Finnhub Dec 8) — deep enough that one machine's daily $ZEC sells at the quoted price; no thin-book flag. Stress: covers power down to $ZEC about $213; covers power plus machine cost down to about $501.
2. RTX 4090 — $PRL, owned card. Gross $4.13 (WhatToMine, Dec 8 crawl, 330 TH/s at 370W). Pool 3%: adjusted 4.13 x 0.98 x 0.97 = $3.93. Energy 8.70 kWh -> $0.87. Operating $3.06/day. Owned card at $2,700 -> depreciation $3.70, economic -$0.64. Break-even power about $0.45/kWh. Depth note: $PRL 24h volume about $0.99M (MinerList, Dec 8) — thin beside $ZEC; a single card's daily coins still sell, a fleet's would move it.
$BTC reference S21 XP (270 TH/s, 3.645 kW): gross $5.64 (hashprice $20.90 x 0.27); adjusted (1% pool) $5.48; energy 85.73 kWh $8.57; operating -$3.10/day at $0.10. Break-even power about $0.064/kWh.

## $BTC break-even prices
Difficulty held at today's read, S21 XP depreciation $3.22/day ($2,349 used price, 730 days):
- Operating break-even $BTC: about $73,700.
- Full-cost break-even $BTC: about $101,400.
- If the December cut lands near -6.5%: about $68,900 operating, about $94,800 full-cost.

## Electricity frontier (Z15 Pro operating net/day)
$0.02 -> $21.58 / $0.05 -> $19.62 / $0.08 -> $17.66 / $0.10 -> $16.35 / $0.15 -> $13.08 / $0.20 -> $9.81

## Rental frontier
Vast.ai RTX 4090 on-demand typical $0.52/hr (Dec 8 13:20 UTC read, 207 offers); interruptible typical $0.40. List price is not host income; verified host earnings remain about $6/day (Edition 1). Renting still rivals mining $PRL ($3.06 operating) when the card actually rents.

## Winners
ASIC: Z15 Pro ($ZEC). GPU: $PRL on RTX 4090 (operating only). Coin: $BTC steadied up about 1%; $ZEC eased about 3%. Per-kWh: RTX 4090 on $PRL (about $0.45 break-even power). Capital: Z15 Pro at the typical $9,700. FPGA: no verified board entry today.

## Emerging / inefficiency
- Inefficiency of the day: counting a difficulty cut as a rescue without sizing it. A -6.5% cut lifts revenue about 7% at a flat price; an S21 XP $3.10 under water improves only to about -$2.72. See deep research.
- News of the day: hashprice's first trip under $20 (Luxor $19.04, Dec 6) and its steadying near $20.90 today; the December cut firming to -6.5%/-6.6%; Foundry PPLNS beside FPPS (standing register note) remains the pool-shape story to watch for a fee figure.
- Why people run underwater machines anyway (unprofitable-mining report, best-supported reasons): hardware already bought and sunk, cheap or curtailed power, heat reuse in season, hosting lock-in. Price hope is speculation, labelled as speculation: at $0.10 an S21 XP needs $BTC near $73,700 to cover its bill today.

## News hunt (Dec 8)
Big story: hashprice under $20 for the first time (Dec 6) and what the December cut can and cannot do about it. Second: the cut estimate firming from -5.5%/-6.0% to -6.5%/-6.6% as the period reached about 76%. Third: $ZEC easing about 3% on a steady network. Reddit mining forums: direct forum threads were not reached firsthand in this run's searches — recorded honestly as a gap, as in recent editions; community signal instead came from the December GPU roundups miners compare (CoinCalculators Dec 1: only Vertcoin among established GPU coins paid on every card tested; Suprnova Dec 6: $PRL leads, the old favourites lose) — a cross-check that the GPU board outside $PRL is thin. People noted for the lane's relationship work: the GPU miners comparing December numbers card by card, and the analysts publishing per-machine shutdown ladders — both rooms the series can help with per-machine figures.

## Wildcard of the day — $VTC, Vertcoin
Mechanism: Vertcoin is a proof-of-work chain mined with Verthash, a memory-hard algorithm built to keep ASICs out and home graphics cards in. A reader starts with the project's One-Click Miner, or VerthashMiner, and a pool such as Suprnova's. Honest label: small money, and the recent reads disagree — CoinCalculators (Dec 1) put an RTX 4090 at +$0.52/day at $0.10/kWh, while Suprnova's Dec 6 snapshot put an RTX 4070 under water and MinerList reads $VTC near $0.023 with about $17 of 24h volume on its page — very thin. No single current dollar figure is carried in the posts; the split in the reads is stated plainly. Previous wildcard was $ERG, so no repeat. Reason for the pick: it is the established home-mining coin the December roundups keep returning to, and its split reads are exactly the kind of figure a reader should check on the day.

## Deep research
research_notes/mining-difficulty-cut-rescue-20261208/report.md — will the December difficulty cut rescue $BTC miners? Finding: a -6.5% cut lifts revenue about 7% at a flat price, moving an S21 XP at $0.10 from -$3.10 to about -$2.72/day. Helpful, not a rescue; break-even power rises only from about $0.064 to about $0.068/kWh.

## Forward outlook
24h: hashprice near $20-$22 if $BTC holds near $47,000.
7d: the December cut lands near Dec 12, in the -6.5% to -6.6% range on today's read, and should keep narrowing.
30d: $ZEC's price and network remain the leader's two variables; its full-cost cushion at the typical machine price runs to about $501.
90d: the $BTC fleet sorts by power price — machines on 10-cent power wait for about $73,700 or stay off; machines near 6 cents keep running through this price.

## Verdict
Mine $ZEC where power is kind. Own a GPU: mine $PRL for the operating day, or rent the card out. Do not buy $BTC machines at 10-cent power.

## Pass 2 corrections
- Hashprice: three methods ($20.89 Luxor via Simple Mining, $20.90 mempool-derived, $22.00 daily series) reconciled — $20.90 used, spread printed, method named.
- Z15 Pro gross: derived firsthand from NU7 issuance and the live network read; MiningReturns' independent Dec 8 snapshot (0.0316 $ZEC/day) agrees.
- RTX 4090 on $PRL: reads spread $4.13-$4.47 gross; the WhatToMine $4.13 read is used for continuity.
- $ZEC price: Finnhub $745.22 at 14:41 UTC used; the day move is stated as about 3%, not a false-precise figure.
- $VTC wildcard: Dec 1 and Dec 6 reads disagree; no single figure carried, the split stated in the posts.
- Character counts checked by script for every post: X <=280, Bluesky <=300 (see posts file).

## Method improvement of the day
A scheduled network event is now always sized against the board's deepest loss before it is named in the posts — the cut's 7% lift was worked against the S21 XP's $3.10 gap in the deep research round, so help is never again stated without its size.
