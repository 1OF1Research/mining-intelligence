# Edition #5 — Derivation Record
1OF1 Research Daily Global Mining Intelligence — Sun Nov 29, 2026
All figures read live 2026-11-29, ~08:50-09:00 CST (14:00-15:00 UTC), sources per line.

## Standard model
Adjusted revenue = gross x 0.98 uptime x (1 - pool fee); Energy/day = kW x 24 x 0.98; Operating net = adjusted revenue - electricity; Depreciation/day = price / useful life (1095d new ASICs, 730d used GPUs); Economic net = operating net - depreciation. Reference $0.10/kWh.

## Global conditions
- $BTC about $59,400 (Simple Mining $59,002 Nov 29 06:04 CT; Finnhub/Binance $60,079 Nov 29 14:43 UTC; CoinWarz $59,313 Nov 29 12:31 UTC).
- Difficulty 145.09T, unchanged since the +7.61% landing Nov 27. Network hashrate ~990-1,040 EH/s depending on window (btc.network 1,038.6 EH/s difficulty-derived; Simple Mining 7-day 1,006.3 EH/s). Next adjustment: block 979,776, about Dec 12; estimate -7.0% (btc.network) to -7.6% (mempool via CoinLab, Nov 29), 1,711 blocks left, only ~13% of the period elapsed — early-epoch range, not a single figure (deep research round).
- Hashprice $25.91/PH/day (Luxor via Simple Mining, Nov 29 01:00 CT); second read $25.61 (btc.network, Nov 29). Pass 2 match within 1.2%.
- $ZEC $727.12 (CoinWarz, Nov 29 14:01 UTC); network 34.80 GSol/s, down 7.44% on the day (MillionMiner live table, Nov 29 11:10 UTC) vs ~37.6 yesterday.
- $XMR CPU mining only (the X9 never shipped — Edition 2 correction stands).
- $PRL about $1.69 (BackPow spot, Nov 29); network ~101-102 EH/s (WhatToMine 101,751 PH/s), broadly flat.
- $ETC $5.64 (CoinWarz, Nov 29 12:06 UTC); network ~178 TH/s (MillionMiner) to 192 TH/s (CoinWarz Nov 27 close).

## Accountability — grading Edition 4
- Hashprice holds near $26 if $BTC holds near $59,900: CORRECT — $BTC ~$59,400, hashprice $25.91.
- Next adjustment about -5% around Dec 11: CHANGED — now tracking -7.0% to -7.6% for about Dec 12, with only ~13% of the period elapsed; the direction held, the size grew. Graded honestly as changed, and the deep research round explains why early estimates swing.
- Leaderboard Z15 Pro #1 / RTX 4090 on $PRL #2: HOLDS on fresh reads.
- S21 XP loses $1.76/day at $0.10, break-even $0.080: HOLDS — today -$1.78, break-even $0.079.
- $ZEC price, not its flat network, is the main variable: PARTLY CHANGED — price was flat ($724 to $727); today the network moved instead, down 7.44%.
- Vast verified host ~$6/day still the honest figure: HOLDS — list typical $0.48/hr today (was $0.51).

## Leaderboard derivations (Pass 2 verified)
1. Antminer Z15 Pro — $ZEC. Gross $22.91 (CoinWarz, Nov 29 14:01 UTC, 0.0315 ZEC/day at $727.12; second snapshot $23.90 at 11:34 UTC — same range). Pool 1%: adjusted 22.91 x 0.98 x 0.99 = $22.23. Power 2.78 kW -> 65.39 kWh -> $6.54. Operating $15.69. Best verified offer now $6,899 (CoinWarz stores, Nov 29; typical $9,700) -> depreciation $6.30. Economic net $9.39/day at the best offer; $6.83 at the typical $9,700. Break-even power $0.340/kWh. NOTE: the $4,800 best offer from Editions 3-4 is gone — the cheapest verified offer rose about $2,100 in a day; the posts state this plainly. Stress at $6,899: operating break-even $ZEC near $214; economic break-even near $420.
2. RTX 4090 — $PRL, owned card. Gross $4.91 at 308 TH/s, 280W (AsicProfit, Nov 29 13:00 UTC; second reads WhatToMine $5.07-$5.25 at 330 TH/s / 370W — consistent range). Pool 3%: adjusted 4.91 x 0.98 x 0.97 = $4.67. Energy 6.59 kWh -> $0.66. Operating $4.01/day. Owned used $2,700 -> depreciation $3.70, economic $0.31. Break-even power $0.709/kWh (AsicProfit $0.731 at its own figures — close).
$BTC reference S21 XP (270 TH/s, 3.645 kW): gross 270 x 0.02591 = $7.00; adjusted (1% pool) $6.79; energy 85.73 kWh $8.57; operating -$1.78/day at $0.10. Break-even $0.079/kWh.

## Electricity frontier (Z15 Pro operating net/day)
$0.02 -> $20.92 · $0.05 -> $18.96 · $0.08 -> $17.00 · $0.10 -> $15.69 · $0.15 -> $12.42 · $0.20 -> $9.15

## Rental frontier
Vast.ai RTX 4090 on-demand typical $0.48/hr, from $0.24, 197 offers (aliteq hourly read, Nov 29 13:20 UTC). List price is not host income; verified host earnings remain about $6/day (Edition 1). Renting out still rivals mining $PRL ($4.01 operating) when the card actually rents.

## Winners
ASIC: Z15 Pro ($ZEC). GPU: $PRL on RTX 4090. Coin: $ZEC. Per-kWh: RTX 4090 on $PRL ($0.709 break-even). Capital: Z15 Pro only at the $6,899 best offer — at the typical $9,700 the payback stretches and the economic net falls to $6.83. FPGA: no verified board entry today.

## Emerging / inefficiency
- Inefficiency of the day: the December difficulty estimate swung from about -5% to about -7.6% in one day with only ~13% of the period gone — anyone planning December power purchases on a single early estimate is planning on noise. See the deep research round.
- $ZEC network fell 7.44% in a day while its price stood still — per-machine rewards rose even as the headline coin did nothing.
- Stratum V1 connection risk (carried from the Nov 28 hunt notes, Braiins first-party alert Nov 25): plain stratum+tcp connections, backups included, can be redirected; Stratum V2 or verified TLS is the fix. Stated plainly in the posts as a safety line.
- Why people run underwater machines anyway (unprofitable-mining report, best-evidenced): hardware already sunk, industrial power near $0.045, curtailment credits, heat reuse in season. Price hope is speculation, labelled as speculation. Applies today to the S21 XP at $0.10 and to most $ETC hardware below.

## News hunt (Nov 29)
Big story: the next difficulty adjustment tracking -7.0% to -7.6% for about Dec 12 — blocks arriving slow, machines switching off (mempool via CoinLab, Nov 29), against the Nov 27 +7.61% rise (Pickaxe, Nov 29). Second: Glassnode hashrate down 8% year over year, the first annual fall since 2021 (via CoinLab, Nov 29). Third: $ZEC network down 7.44% on the day (MillionMiner). Reddit mining forums: the search route again returned video and guide roundups instead of direct forum threads — recorded honestly as a gap for the second day; community signal from those roundups (labelled secondhand): $PRL is still drawing GPU miners back, and small home $BTC lottery machines keep running at a known small loss. Otherwise a quiet news day: no hardware launch or pool change verified firsthand.

## Wildcard of the day — $ETC, Ethereum Classic (owner's pick, 2026-11-28)
Mechanism: $ETC is the largest chain still mined with the Ethash family (Etchash) since Ethereum moved away from mining in 2022. It is mined with Etchash ASICs and, in principle, GPUs; blocks pay 1.6384 $ETC after the July 22, 2026 reward step-down, and fees are only about 0.02% of miner revenue, so the subsidy is effectively the whole income. Start: an Etchash ASIC or a GPU with enough memory for the DAG, an $ETC pool, and a wallet.
Firsthand derivation, best machine: Jasminer X44-P, 23.4 GH/s, 2,550 W. Two calculator camps disagreed — CoinWarz showed 2.16 $ETC/day (gross $12.19) while AsicProfit and MillionMiner both showed about 1.32 $ETC/day (gross about $7.42). The network check settles it: at ~178 TH/s network, a 23.4 GH/s machine earns about 1.3-1.4 $ETC/day from the day's emission — the $7.42 camp is right and the $12.19 figure is not used. Standard model on $7.42: adjusted (1% pool) $7.20; energy 59.98 kWh -> $6.00; operating $1.20/day at $0.10. Best price $10,521 (AsicProfit) -> depreciation $9.61; economic net -$8.41/day. Break-even power $0.120/kWh (AsicProfit $0.1213 — match). A home GPU at ~100 MH/s grosses about $0.03/day — a hobby figure, not an income.
Honest label: even the best $ETC machine clears its power bill by only about a dollar a day and does not pay for itself at today's price. People run $ETC for the home-mining scene, sunk hardware, and hope on the price — that last reason is speculation, labelled as speculation.

## Deep research
the deep research report for this edition (kept with the series records) — why the December difficulty estimate swung from -5% to -7.6% in a day: early-epoch estimates rest on ~13% of the period's blocks, Texas power moves machines hour by hour, and some hashrate leaving for AI work does not come back on the same clock. The surviving rule is folded into the outlook: early estimates are stated as a range with the share of the period elapsed.

## Forward outlook
24h: hashprice holds near $26 if $BTC holds near $59,400; no adjustment due.
7d: the December estimate stays a range (-7.0% to -7.6% today) until more of the period is in; expect it to narrow, not to be believed early.
30d: $ZEC network direction is now a live variable beside its price; the leader's full-cost cushion runs to about $420 at the new $6,899 best offer.
90d: older $BTC fleets keep facing shutdown prices at $0.06+ power; efficient machines and cheap or flexible power win.

## Verdict
Mine $ZEC where power is kind. Own a GPU: mine $PRL or rent the card out. Do not buy $BTC machines at 10-cent power. $ETC is a hobby and a hope today, not an income.

## Pass 2 corrections
- $ETC wildcard: CoinWarz's 2.16 $ETC/day for the X44-P failed the network-emission check; the board uses the AsicProfit/MillionMiner figure (~1.32/day) and says why in this file.
- Z15 Pro street price updated: the $4,800 best offer no longer exists in today's reads; best verified is $6,899, typical $9,700 — both stated in the posts, and the economic net and stress figures re-derived at the new price.
- Edition 4's -5% difficulty call graded CHANGED, not quietly held.
- Character counts checked by script for every post: X <=280, Bluesky <=300 (see posts file build note).

## Method improvement of the day
Early-epoch difficulty estimates are now always carried as a range with the share of the period elapsed, and any calculator figure that disagrees with a second camp gets a network-emission check before it is used — the check that caught the $ETC wildcard figure today.
