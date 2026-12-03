# Edition #9 — Derivation Record
1OF1 Research Daily Global Mining Intelligence — Thu Dec 3, 2026
All figures read live 2026-12-03, about 08:44-09:00 CST (14:43-15:00 UTC), sources per line.

## Standard model
Adjusted revenue = gross x 0.98 uptime x (1 - pool fee); Energy/day = kW x 24 x 0.98; Operating net = adjusted revenue - electricity; Depreciation/day = price / useful life (1095d new ASICs, 730d used or bought GPUs); Economic net = operating net - depreciation. Reference $0.10/kWh.

## Global conditions
- $BTC about $53,100 (Finnhub/Binance snapshot $53,078.64 at 14:43 UTC, Dec 3; open $59,427, low $50,855 — a fall of about 10.7% on the day; CoinDesk Dec 3: lowest since August 2024, on NSA and Cloudflare cryptography warnings).
- Difficulty 145.09T, unchanged since Nov 27. Network hashrate about 964-969 EH/s (Simple Mining 963.8, ING Mining 969, Dec 3).
- Next adjustment: block 979,776, about Dec 11-12; estimates -5.4% to -5.6% (Simple Mining -5.63% with 1,151 blocks to go, btc.network -5.5%, ING/mempool -5.45%) — carried as -5.4% to -5.6%, about 43% of the period elapsed.
- Hashprice about $23.10/PH/day (btc.network $23.12; Bitcoin Magazine about $23.08 early Thursday). Pass 2 cross-check: Joulemath's Dec 3 03:48 UTC derivation gave $25.90 at $BTC $59,293; scaled to $53,079 that is about $23.19 — the two camps agree once the price move is carried. Simple Mining's $24.61 (01:00 CT read) sits between, on an earlier price.
- $ZEC: board read $714.66 (CoinWarz Z15 Pro page, Dec 3 11:29 UTC). Later Finnhub read $866.75 at 14:43 UTC (day range $683-$890) — $ZEC rose while $BTC fell; the spread is printed, the board keeps the timestamped miner-page read. Network about 37.8 GSol/s (MiningStore, Dec 3 04:34 CT).
- $PRL network about 99-105 EH/s (MinerList 99 EH/s, Dec 3 crawl; WhatToMine Dec 2 about 104.9). $PRL about $1.47 (MinerList).
- $XMR CPU mining only (Edition 2 correction stands).

## Accountability — grading Edition 8
- Hashprice near $26 if $BTC holds near $59,600: PARTLY CORRECT in the morning, then the condition failed hard — $BTC fell about 11% to about $53,100 and hashprice fell to about $23.10.
- December difficulty -6.6% to -7.2% at 35.1% elapsed: CHANGED — now -5.4% to -5.6% at about 43% elapsed; the range keeps narrowing as the period fills.
- Leaderboard Z15 Pro #1 / RTX 4090 on $PRL #2: HOLDS.
- S21 XP loses $1.75/day at $0.10, break-even about $0.080: HOLDS in direction, CHANGED in size — today -$2.52, break-even about $0.071, because the price fall cut revenue while the power bill stood still.
- $ZEC near $796 as the leader's variable: CHANGED in direction again — $ZEC's board read eased to $714.66 on the miner page, while a later exchange read rose to $866.75; either way $ZEC held up far better than $BTC today.
- Vast verified host about $6/day: HOLDS as the series verified figure; list typical about $0.49/hr on demand (Dec 2 19:20 UTC read), spot typical about $0.39 (Dec 3 11:20 UTC).
- NOTE on Edition 8's own posting: its ledger note was still pending at this run's start and its posts file still carried no paid footer — the Dec 2 build fix had not reached that file. Recorded plainly; Edition 9 is built with the footer in place from the start, and Edition 8's gap is not hidden.

## Leaderboard derivations (Pass 2 verified)
1. Antminer Z15 Pro — $ZEC. Gross $23.68 (CoinWarz miner page, Dec 3 11:29 UTC, 0.033138 ZEC/day at $714.66; typical price $9,700). Pool 1%: adjusted 23.68 x 0.98 x 0.99 = $22.97. Power 2.78 kW -> 65.39 kWh -> $6.54. Operating $16.44 (CoinWarz's own ranking page prints $16.44 net at $0.10 — match). Depreciation $9,700/1095 = $8.86. Economic net $7.58/day at the typical price. Stress: covers power down to $ZEC about $204; covers power plus machine cost down to about $479.
2. RTX 4090 — $PRL, owned card. Gross $4.70 (WhatToMine, Dec 3 crawl, 330 TH/s at 370W; second reads MinerList $4.65 revenue, MiningBoard $4.88 income — range $4.65-$4.88, the WhatToMine read used as in prior editions). Pool 3%: adjusted 4.70 x 0.98 x 0.97 = $4.47. Energy 8.70 kWh -> $0.87. Operating $3.60/day. Owned card at $2,700 -> depreciation $3.70, economic -$0.10 — the card's mining day no longer quite covers its own cost; it still pays its power bill many times over (break-even power $0.51/kWh).
$BTC reference S21 XP (270 TH/s, 3.645 kW): gross $6.24 (hashprice $23.12 x 0.27); adjusted (1% pool) $6.06; energy 85.73 kWh $8.57; operating -$2.52/day at $0.10. Break-even power about $0.071/kWh.

## $BTC break-even prices (standing direction, Dec 1)
Assumption stated plainly: network difficulty and the machine's share of revenue held at today's read, so the target moves with the $BTC price alone. Used median price $2,349, 730-day life -> depreciation $3.22/day.
- S21 XP operating break-even $BTC: about $75,100 (revenue must rise from $6.06 to the $8.57 power bill).
- S21 XP full-cost break-even $BTC: about $103,300 (revenue must reach $8.57 + $3.22 = $11.79).
- If the December cut lands near -5.5% at a flat price: about $71,000 operating, about $97,700 full-cost.

## Electricity frontier (Z15 Pro operating net/day)
$0.02 -> $21.67 · $0.05 -> $19.71 · $0.08 -> $17.74 · $0.10 -> $16.44 · $0.15 -> $13.17 · $0.20 -> $9.90

## Rental frontier
Vast.ai RTX 4090 on-demand typical about $0.49/hr (Dec 2 19:20 UTC, 205 offers); spot typical about $0.39/hr (Dec 3 11:20 UTC). List price is not host income; verified host earnings remain about $6/day (Edition 1). Renting out still rivals mining $PRL ($3.60 operating) when the card actually rents.

## Winners
ASIC: Z15 Pro ($ZEC). GPU: $PRL on RTX 4090 (operating only; full-cost now slightly under water). Coin: $ZEC, which held up on a day $BTC fell about 11%. Per-kWh: RTX 4090 on $PRL ($0.51 break-even power). Capital: Z15 Pro at the typical $9,700. FPGA: no verified board entry today.

## Emerging / inefficiency
- Inefficiency of the day: throttling. Trade-press reporting of industry data (Bitcoin Magazine / Coinotag, Dec 3) puts a low-power S21 Pro profile at about 176 TH/s and 2,340 W against 234 TH/s and 3,510 W stock — revenue per kWh rises, and the power price the machine can cover lifts from about $72/MWh to about $81/MWh. Real, and small: about a cent per kWh of headroom. It does not reach 10-cent power. Full working in the deep research round.
- News of the day: $BTC fell about 11% to a low near $50,926, its weakest since August 2024, as NSA and Cloudflare cryptography warnings landed on a market already in extreme fear (CoinDesk, Dec 3). Hashprice printed about $23.08, down about 29.7% in a month; December's average so far is $26.18 against November's $30.08.
- Public miners lean on more than $4 billion of fresh debt near 8% to fund power and data-centre builds (Bitcoin Magazine, Dec 3); Hut 8 announced an 18-year, $7.2 billion AI lease on Dec 1 (CoinShares 2027 Outlook, Dec 2). Mining and hosting are separating, in public, at scale.
- Fees were about 0.9% of miner rewards over the last 144 blocks — revenue is the subsidy and the price, almost nothing else.
- Why people run underwater machines anyway (unprofitable-mining report, best-supported reasons): hardware already bought and sunk, industrial power near $0.045, curtailment credits, heat reuse in season; today add throttling — running slower at a better rate per watt while waiting for the difficulty cut. Price hope is speculation, labelled as speculation: at $0.10 power an S21 XP now needs $BTC near $75,100 to cover its bill.

## News hunt (Dec 3)
Big story: the price fall and the hashprice squeeze (above). Second: the debt-and-AI-lease build-out (above). Third: the coming difficulty cut, now -5.4% to -5.6%, partly reversing Nov 27's +7.61%. Reddit mining forums: the search route again returned guides and roundups instead of direct forum threads — recorded honestly as a gap for a sixth day; no community figure is carried from it.

## Wildcard of the day — $ERG, Ergo
Mechanism: Ergo is a proof-of-work chain mined on ordinary graphics cards with Autolykos v2, a memory-hard design that keeps large ASICs out and home cards in. A reader starts with a GPU of 6-8 GB or more, a wallet such as Nautilus, and a miner such as lolMiner, TeamRedMiner or Rigel, pointed at a pool (project and guide pages read Dec 3).
Honest label: at $0.10/kWh a card grosses only about $0.26 a day on $ERG (CoinCalculators, Dec 1) and loses after power; break-even power is under $0.04/kWh. $ERG trades near $0.20 (Dec 3 reads). People mine it for the design and the community, and as speculation on its future price — labelled as speculation. The money today is not the reason. Previous wildcard was $GRC, so no repeat.

## Deep research
research_notes/mining-throttling-break-even-20261203/report.md — whether running slower saves a $BTC fleet at a $23 hashprice. Finding: throttling lifts the coverable power price by about $9/MWh on the reported profile — real, modest, and still short of $0.10/kWh. Firmware figures rest on trade-press reporting, labelled as such; per-fleet adoption is unpublished.

## Forward outlook
24h: hashprice near $23 if $BTC holds near $53,100; a further price slide moves it first.
7d: the December estimate stays a range (-5.4% to -5.6% today) and should keep narrowing as the period fills.
30d: $ZEC's price remains the leader's main variable; its full-cost cushion at the typical machine price runs to about $479.
90d: older $BTC fleets face shutdown prices at $0.06+ power; throttling and AI leases, not new $BTC machines, are where the industry's money is going.

## Verdict
Mine $ZEC where power is kind. Own a GPU: mine $PRL for the operating day, or rent the card out — its full-cost day is now slightly under water. Do not buy $BTC machines at 10-cent power — at that power an S21 XP needs $BTC near $75,100 to cover its bill and near $103,300 to cover its full cost. $ERG is a design worth knowing, not an income today.

## Pass 2 corrections
- Hashprice: three camps ($23.08-$23.12 current, $24.61 early-morning, $25.90 pre-fall derivation) reconciled by carrying the price move — the current $23.10 figure is used and the reconciliation is printed.
- Z15 Pro gross: CoinWarz's calculator page ($25.98 revenue at a higher $ZEC read) and its miner page ($23.68 at $714.66) spread again; the miner-page read is used, as in Edition 8, and the later $866.75 exchange read is printed in global conditions.
- RTX 4090 on $PRL: reads spread $4.65-$4.88; the WhatToMine $4.70 read is used for continuity.
- S21 XP: the standard model's break-even power ($0.0706) sits inside Bitcoin Magazine's reported hosting break-even band (6.5-8 cents) — consistent.
- Character counts checked by script for every post: X <=280, Bluesky <=300 (see posts file).

## Method improvement of the day
On a fast-moving day the board now reconciles its hashprice camps by carrying the intraday price move through the earlier derivation, instead of picking one camp and discarding the others — the disagreement itself became a check.
