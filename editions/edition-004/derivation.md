# Edition #4 — Derivation Record
1OF1 Research Daily Global Mining Intelligence — Sat Nov 28, 2026
All figures read live 2026-11-28, ~06:57–07:15 CST, sources per line.

## Standard model
Adjusted revenue = gross x 0.98 uptime x (1 - pool fee); Energy/day = kW x 24 x 0.98; Operating net = adjusted revenue - electricity; Depreciation/day = price / useful life (1095d new ASICs, 730d used GPUs); Economic net = operating net - depreciation. Reference $0.10/kWh.

## Global conditions
- $BTC about $59,900 (Simple Mining $59,266 Nov 28 04:33 CT; CoinWarz $59,919 Nov 28 11:11 UTC; Toscale/CoinGecko $59,933 Nov 28 00:46 UTC).
- Difficulty 145.09T, unchanged since the +7.61% landing at block 977,760 on Nov 27. Network hashrate ~1,008–1,028 EH/s (hashratelearn 1,007.71 EH/s Nov 28; Simple Mining 7-day 1,027.7 EH/s). Next adjustment est. -4.51% (Simple Mining) to -5.5% (btc.network), block 979,776, about Dec 11.
- Hashprice $26.02/PH/day (Luxor via Simple Mining, Nov 28 01:00 CT); second reads $26.04 (btc.network) and ~$26.15 derived from the day's 140 blocks / 441.12 BTC total reward (Toscale, Nov 28). Pass 2 match.
- $ZEC $723.68 (CoinWarz, Nov 28 11:03 UTC); network ~37.59 GSol/s (MillionMiner live table, Nov 28 11:40 UTC), flat vs ~38.4 yesterday.
- $XMR about $433–$435 (LiveCoins $433.18; XMRList $435.47 Kraken, Nov 28); network ~5.96 GH/s (XMRList live). CPU mining only — the X9 never shipped (Edition 2 correction stands). A 10 kH/s CPU grosses about $0.32/day (XMRList).
- $PRL about $1.73 (redpearlminer live table, Nov 28); network ~97.1 EH/s (WhatToMine 97,104 PH/s), flat vs 95–100 yesterday.
- $LTC $44.12 (CoinWarz, Nov 28 09:28 UTC); $DOGE about $0.0568 (CoinClass, Nov 28 09:31 UTC). Litecoin network ~2.42 PH/s (MillionMiner).

## Accountability — grading Edition 3
- Hashprice near $27 if $BTC holds near $61,500: PARTLY CORRECT — the condition failed ($BTC fell to ~$59,900) and hashprice landed just under the range at $26.02. The offsetting-variable framing did its job: the miss is explained by price, not difficulty.
- Next adjustment about -5% around Dec 11–12 (early): ON TRACK — today's estimates -4.51% to -5.5%, block 979,776, about Dec 11.
- Leaderboard Z15 Pro #1, RTX 4090 on $PRL #2: HOLDS today on fresh reads.
- S21 XP loses $1.53/day at $0.10, break-even $0.082: HOLDS in shape — today -$1.76, break-even $0.080 on the lower hashprice.
- $ZEC network growth the main threat to Z15 Pro margins: CHANGED in form — the network is flat (~37.6 GSol/s); the pressure came from the $ZEC price instead ($754.88 yesterday to $723.68 today, and far below early-November levels). See the deep research round.
- Vast verified host ~$6/day still the honest figure: HOLDS — list typical rose to $0.51/hr (aliteq, Nov 28 08:20 UTC, 200 offers), but a list price is still not host income.

## Leaderboard derivations (Pass 2 verified)
1. Antminer Z15 Pro — $ZEC. Gross $23.16 (CoinWarz, Nov 28 11:03 UTC; second source AsicProfit income $22.78, Nov 28 08:00 UTC — close match). Pool 1%: adjusted 23.16 x 0.98 x 0.99 = $22.47. Power 2.78 kW -> 65.39 kWh -> $6.54. Operating $15.93. Best street $4,800 (AsicProfit best offer; typical offers run $7,799–$9,700 on CoinWarz — the gap is stated in the posts) -> depreciation $4.38. Economic net $11.55/day. Break-even power $0.344/kWh (AsicProfit $0.3415 — match).
2. RTX 4090 — $PRL, owned card. Gross $5.25 at 308 TH/s, 280W (AsicProfit, Nov 28 09:00 UTC; second read WhatToMine $5.19–$5.32 at 330 TH/s / 370W — consistent). Pool 3%: adjusted 5.25 x 0.98 x 0.97 = $4.99. Energy 6.59 kWh -> $0.66. Operating $4.33/day. Owned used $2,700 -> depreciation $3.70, economic $0.63. Break-even power $0.758/kWh (AsicProfit $0.782 at its own income figure — close).
$BTC reference S21 XP (270 TH/s, 3.645 kW): gross 270 x 0.02602 = $7.03; adjusted (1% pool) $6.82; energy 85.73 kWh $8.57; operating -$1.76/day at $0.10. Break-even $0.080/kWh.

## Electricity frontier (Z15 Pro operating net/day)
$0.02 -> $21.16 · $0.05 -> $19.20 · $0.08 -> $17.24 · $0.10 -> $15.93 · $0.15 -> $12.66 · $0.20 -> $9.39

## Rental frontier
Vast.ai RTX 4090 on-demand typical $0.51/hr, from $0.30, 200 offers (aliteq, Nov 28 08:20 UTC). List price is not host income; verified host earnings remain about $6/day (Edition 1). Renting out still rivals mining $PRL ($4.33 operating) when the card actually rents. Buying hashrate at market still does not pay above hashprice.

## Winners
ASIC: Z15 Pro ($ZEC). GPU: $PRL on RTX 4090. Coin: $ZEC. Per-kWh: RTX 4090 on $PRL ($0.758 break-even). Capital: Z15 Pro at the $4,800 best offer only — at typical $7,799+ offers the payback stretches past 480 days (CoinWarz). FPGA: no verified board entry today.

## Emerging / inefficiency
- Inefficiency of the day: on Nov 26 the chain went 98 minutes without a block (blocks 977,697–977,698, Toscale from mempool data) — variance at this difficulty is real — and fees were only 3.615 of 441.12 BTC paid that day (about 0.8%), so there is still no fee cushion when blocks run slow.
- Older $BTC rigs at shutdown prices: Nov 22–23 reports citing F2Pool/Antpool put S19 XP's shutdown price at $66,089 per $BTC against a ~$60,590 price (KuCoin roundup) — reported, consistent with this board's own S21 XP math, not independently derived.
- Why people run underwater machines anyway (unprofitable-mining report, best-evidenced): hardware already sunk, industrial power near $0.045, curtailment credits, heat reuse in season. Price hope is speculation, labelled as speculation. Applies today to the S21 XP at $0.10 and to the L9 wildcard below.

## News hunt (Nov 28)
Big story: block-time variance — the 98-minute gap on Nov 26 and three other gaps over 68 minutes in four days (Toscale/mempool). Second story: the next difficulty adjustment tracking -4.5% to -5.5% for about Dec 11, which would hand back part of the Nov 27 rise. Third: older-rig shutdown-price reports (above). Reddit mining forums: no direct thread read landed today — the search route returned video and guide roundups instead of forum threads; recorded honestly as a gap, not padded. Community signal from those roundups (labelled secondhand): $PRL is drawing GPU miners back, and home miners keep running small $BTC lottery machines at a known small loss. Otherwise a quiet news day: no hardware launch or pool change verified.

## Wildcard of the day — merged mining: $LTC + $DOGE (owner's pick, 2026-11-28)
Mechanism: Litecoin and Dogecoin share the Scrypt algorithm; since 2014 Dogecoin blocks are merge-mined with Litecoin (AuxPoW) — one machine does the work once and earns both rewards, no extra power, no split of hashrate (Simple Mining L9 review; OneMiners, Sep 2 2026). Antminer L9 16 GH/s, 3,360 W (CoinWarz, Nov 28 09:28 UTC): gross $6.07/day combined — 0.0227 $LTC (~$1.00 at $44.12) plus 89.3 $DOGE (~$5.07 at $0.0568), so $DOGE is about 84% of the money; $LTC alone would gross only about $1. Pool 1%: adjusted $5.89. Energy 79.03 kWh -> $7.90 at $0.10. Operating -$2.01/day at $0.10; break-even power $0.075/kWh. Best street $2,450 (AsicProfit, 16.5 GH/s variant) -> depreciation $2.24, economic -$4.25. Second source: AsicProfit income $6.53 for the 16.5 GH/s variant with break-even $0.080 — consistent. Start: a Scrypt ASIC (L9 or an older L7), a merge-mining pool that pays both coins, wallets for both. Honest label: at 10-cent power it loses money even before the machine's cost; it pays at roughly 7-cent power or below, or as a way to stack both coins — that last reason is speculation, labelled as speculation.

## Deep research
the deep research report for this edition — how far $ZEC can fall before the leader stops paying: operating break-even near $211, economic break-even near $352 at $0.10/kWh, cross-checked against AsicProfit's break-evens. The cushion is real; the speed of this coin's moves is the honest risk.

## Forward outlook
24h: hashprice holds near $26 if $BTC holds near $59,900; no adjustment due.
7d: next adjustment still tracking about -5% around Dec 11 — early, can swing with hashrate.
30d: $ZEC price, not its flat network, is now the main variable for the board's leader; the cushion runs to about $352 on the full-cost test.
90d: older $BTC fleets keep facing shutdown prices at $0.06+ power; efficient machines and cheap or flexible power win.

## Verdict
Mine $ZEC where power is kind. Own a GPU: mine $PRL or rent the card out. Do not buy $BTC machines at 10-cent power. Scrypt merged mining pays only at about 7-cent power or below today.

## Pass 2 corrections
- Edition 3's hashprice call graded partly correct with the failed condition named, not quietly dropped.
- Z15 Pro street price: the board keeps the $4,800 best verified offer but the posts now state the typical $7,799–$9,700 range beside it.
- Character counts checked by script for every post: X <=280, Bluesky <=300 (see posts file build note).

## Method improvement of the day
The winner's post now carries a stress figure — the coin price at which the leader stops paying — derived in the deep research round, so a single day's lead is never stated without its cushion.
