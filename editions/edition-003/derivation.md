# Edition #3 — Derivation Record
1OF1 Research Daily Global Mining Intelligence — Fri Nov 27, 2026
All figures read live 2026-11-27, ~08:44-09:05 CST, sources per line.

## Standard model
Adjusted revenue = gross x 0.98 uptime x (1 - pool fee); Energy/day = kW x 24 x 0.98; Operating net = adjusted revenue - electricity; Depreciation/day = price / useful life (1095d new ASICs, 730d used GPUs); Economic net = operating net - depreciation. Reference $0.10/kWh.

## Global conditions
- $BTC about $61,500 (Simple Mining $61,513 Nov 27 06:27 CT; joulemath $61,563 10:05 UTC; CoinWarz $61,441 12:57 UTC).
- Difficulty 145.09T after +7.61% at block 977,760 Nov 27 (mempool via CoinLab/Eyeto). Network hashrate ~1,028-1,038 EH/s. Next adjustment est. about -5% around Dec 11-12 (early estimate, can swing).
- Hashprice $26.95/PH/day ($0.0269/TH/day) — Luxor via Simple Mining; second derivation joulemath from mempool raw figures $0.0269. Pass 2 match.
- $ZEC $754.88 (CoinWarz Nov 27 09:51 UTC); network ~38.4 GSol/s (MiningStore).
- $XMR about $439-$445, down about 15% in 24h (MiningBoard); network ~6.7 GH/s. CPU mining only on this board — the X9 never shipped (Edition 2 correction stands).
- $PRL about $1.75-$1.77 (MiningBoard / profit-mine); network ~95-100 EH/s, broadly flat vs ~102 EH/s yesterday.

## Accountability — grading Edition 2 (corrected calls)
- Difficulty +9.5% tonight: PARTLY CORRECT — landed Nov 27 at +7.61%, direction and timing right, size high by about 2 points.
- Hashprice $26-$27 after: CORRECT — $26.95 today.
- Leaderboard Z15 Pro #1, RTX 4090 on $PRL #2: HOLDS today on fresh reads.
- S21 XP loses about $1.16/day at $0.10, break-even about $0.086: HOLDS in shape — today -$1.53, break-even $0.082 on the new hashprice.
- $PRL network ~102 EH/s and rising: CHANGED — today ~95-100 EH/s, broadly flat.
- Vast verified 4090 host about $6/day: still the honest earnings figure; list medians today $0.47/hr on-demand (aliteq hourly read Nov 27 11:20 UTC, 158 offers) are list prices, not earnings.

## Leaderboard derivations (Pass 2 verified)
1. Antminer Z15 Pro — $ZEC. Gross $25.85 (CoinWarz Nov 27 09:51 UTC; second source AsicProfit income $25.77 Nov 27 13:15 UTC — match). Pool 1%: adjusted 25.85 x 0.98 x 0.99 = $25.08. Power 2.78 kW -> 65.39 kWh -> $6.54. Operating $18.54. Best street $4,800 (AsicProfit) -> depreciation $4.38. Economic net $14.16/day. Break-even power $0.38/kWh (AsicProfit $0.386 — match).
2. RTX 4090 — $PRL, owned card. Gross $5.41 at 308 TH/s, 280W (AsicProfit Nov 27 11:00 UTC; second read WhatToMine $5.43 revenue at 330 TH/s — consistent). Pool 3%: adjusted 5.41 x 0.98 x 0.97 = $5.14. Energy 6.59 kWh -> $0.66. Operating $4.48/day. Owned used $2,700 -> depreciation $3.70, economic $0.78. Break-even power $0.78/kWh.
$BTC reference S21 XP (270 TH/s, 3.645 kW): gross 270 x 0.0269 = $7.26; adjusted (1% pool) $7.04; energy 85.73 kWh $8.57; operating -$1.53/day at $0.10. Break-even $0.082/kWh (joulemath $0.083 — match).

## Electricity frontier (Z15 Pro operating net/day)
$0.02 -> $23.80 · $0.05 -> $21.84 · $0.08 -> $19.88 · $0.10 -> $18.54 · $0.15 -> $15.27 · $0.20 -> $12.00

## Rental frontier
Vast.ai RTX 4090 on-demand typical $0.47/hr, from $0.43, 158 offers (aliteq Nov 27 11:20 UTC). List price is not host income; verified host earnings remain about $6/day (Edition 1). Renting out still rivals mining $PRL ($4.48 operating) when the card actually rents. Buying hashrate at market still does not pay above hashprice.

## Winners
ASIC: Z15 Pro ($ZEC). GPU: $PRL on RTX 4090. Coin: $ZEC. Per-kWh: RTX 4090 on $PRL ($0.78 break-even). Capital: Z15 Pro. FPGA: no verified board entry today.

## Emerging / inefficiency
- Inefficiency of the day: difficulty rose 7.61% while fees stay near 0.4% of reward (0.0127 BTC avg fees/block, ASICMetrics) — no fee cushion; and Braiins reports up to 1.9 EH/s diverted Nov 20 through unencrypted Stratum V1 connections (one firm's count, labelled).
- Texas power lesson (Luxor, Nov 17-20 reads): the Nov 14 difficulty fall was power-driven; curtailment credits are real revenue for flexible fleets.
- Why people run underwater $BTC machines anyway (unprofitable-mining report, best-evidenced): hardware already sunk, industrial power near $0.045, curtailment credits, heat reuse in season. Price hope is speculation, labelled as speculation.

## News hunt (Nov 27)
Big story: the difficulty landing itself, and the first annual hashrate contraction since 2021 (Glassnode via Eyeto — reported, not independently derived). Second story: Braiins hashrate-diversion warning (Nov 25). Reddit forums: no direct thread read landed today — recorded honestly as a gap, not padded. Otherwise a quiet news day: no hardware launch or pool change verified.

## Wildcard of the day — $RVN (Ravencoin), per the standing rotation
KawPow GPU mining, 1-minute blocks, reward 1,250 $RVN, network ~465-526 GH/s, price about $0.0009, market cap about $14.5M, daily emission about 1.8M $RVN worth only about $1,600 a day in total (WhatToMine / BackPoW / CoinCalculators, Nov 27). A 50 MH/s card grosses about $0.16/day and nets about -$0.14 at $0.10 power (BackPoW). Start: a GPU, a KawPow miner, a pool such as RavenMiner at 0.5% fee. Honest label: it does not pay at 10-cent power today; people mine it to hold the asset and keep a small, open GPU network alive — speculation, labelled as speculation.

## Deep research
~/workspace/research_notes/mining-difficulty-squeeze-20261127/report.md — the difficulty squeeze: +7.61% landed, hashprice $26.95 verified two ways, $64,570 $BTC restores prior gross at flat fees.

## Forward outlook
24h: hashprice holds near $27 if $BTC holds near $61,500; no adjustment due.
7d: early next-adjustment estimate about -5% around Dec 11-12 — early, can swing.
30d: $ZEC network growth remains the main threat to Z15 Pro margins; $PRL rewards depend on a flat-to-rising network.
90d: older $BTC fleets keep facing shutdown prices at $0.06+ power (TradingView/Antpool, Nov 22); efficient machines and cheap or flexible power win.

## Verdict
Mine $ZEC where power is kind. Own a GPU: mine $PRL or rent the card out. Do not buy $BTC machines at 10-cent power. $RVN is for holding, not for paying the power bill.

## Pass 2 corrections
- Edition 2's +9.5% difficulty call corrected to the landed +7.61% in grading.
- Z15 pool fee stated at 1% (CoinWarz live model) instead of Edition 2's 4% ViaBTC assumption; the change is noted here, figures derived on the stated fee.
- Character counts checked by script for every post: X <=280, Bluesky <=300 (see posts file build note).

## Method improvement of the day
The difficulty call is now graded against the landed adjustment from mempool-derived reads, and hashprice is derived firsthand from raw network figures as the second source, not only read from an index.
