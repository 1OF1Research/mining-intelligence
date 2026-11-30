# Edition #6 — Derivation Record
1OF1 Research Daily Global Mining Intelligence — Mon Nov 30, 2026
All figures read live 2026-11-30, ~08:44-09:05 CST (14:44-15:05 UTC), sources per line.

## Standard model
Adjusted revenue = gross x 0.98 uptime x (1 - pool fee); Energy/day = kW x 24 x 0.98; Operating net = adjusted revenue - electricity; Depreciation/day = price / useful life (1095d new ASICs, 730d used GPUs); Economic net = operating net - depreciation. Reference $0.10/kWh.

## Global conditions
- $BTC about $59,300 (Simple Mining $59,248 Nov 30 06:03 CT; ASICMetrics $59,398 Nov 30 12:41 UTC; CoinLab/Binance $59,413 Nov 30 07:45 ET).
- Difficulty 145.09T, unchanged since the +7.61% landing Nov 27 (block 977,760). Network hashrate ~984-989 EH/s (ASICMetrics 984.46 EH/s Nov 30 12:41 UTC; Simple Mining 7-day 988.8 EH/s) against 1,039 EH/s implied by difficulty (NexusPool derivation, Nov 29).
- Next adjustment: block 979,776, about Dec 12; estimate -11.54% (mempool via Bitcoin Prime, fetched Nov 30 13:04 UTC) to -11.78% (Simple Mining, Nov 30 06:03 CT); 1,580 blocks left, epoch progress 21.6%, average block interval this epoch 10.98 min. See deep research round.
- Hashprice ~$27.4/PH/day derived firsthand: block reward ~3.146 BTC (3.125 subsidy + ~0.021 fees, ASICMetrics Nov 30) x 144 blocks x $59,398 / ~984 EH/s = ~$27.3-27.4. Second reads: toolz.trade $27.37 (Nov 30), live-maths read $27.56 at 982 EH/s. Pass 2 match within 1%.
- $ZEC $769.05 (CoinWarz, Nov 30 13:06 UTC; earlier snapshot $768.55 at 11:48 UTC). Network implied by Z15 Pro yield 0.03166 ZEC/day.
- $PRL about $1.64-1.71 (BackPow spot $1.64; MinerList implies ~$1.71); network ~99.4-100 EH/s (WhatToMine 99,433-99,977 PH/s).
- $XMR CPU mining only (the X9 never shipped — Edition 2 correction stands).

## Accountability — grading Edition 5
- Hashprice near $26 if $BTC holds near $59,400: PARTLY CORRECT — price held (~$59,300), hashprice came in higher at ~$27.4 because hashrate fell further than the call allowed for. The call beat in the reader's favour; graded honestly as partly correct, not exact.
- December difficulty cut -7.0% to -7.6% at ~13% elapsed: CHANGED — now -11.5% to -11.8% at 21.6% elapsed. Direction held, size deepened. Deep research round explains the mechanism.
- Leaderboard Z15 Pro #1 / RTX 4090 on $PRL #2: HOLDS on fresh reads.
- S21 XP loses $1.78/day at $0.10, break-even $0.079: CHANGED in size — today -$1.39, break-even $0.084, because hashprice rose. Still under water at $0.10; the standing call (do not buy at 10-cent power) holds.
- $ZEC network as a live variable beside its price: CORRECT in form — today the price moved instead ($727 to $769, +5.8%) and carried the board.
- Vast verified host ~$6/day still the honest figure: HOLDS as the verified figure; list typical rose to $0.52/hr (aliteq hourly read, Nov 30 12:20 UTC; was $0.48).

## Leaderboard derivations (Pass 2 verified)
1. Antminer Z15 Pro — $ZEC. Gross $24.35 (CoinWarz, Nov 30 13:06 UTC, 0.031658 ZEC/day at $769.05; second snapshot $25.65 at 11:48 UTC — same range, latest used). Pool 1%: adjusted 24.35 x 0.98 x 0.99 = $23.63. Power 2.78 kW -> 65.39 kWh -> $6.54. Operating $17.09. Best verified offer $6,899 (CoinWarz stores, Nov 30; typical $9,700) -> depreciation $6.30. Economic net $10.79/day at the best offer; $8.23 at the typical $9,700. Break-even power $0.361/kWh. Stress at $6,899: operating break-even $ZEC near $213; economic break-even near $418.
2. RTX 4090 — $PRL, owned card. Gross $5.01 at 308 TH/s, 280W (AsicProfit, Nov 30; second reads WhatToMine $5.15-$5.20 at 330 TH/s / 370W, MinerList $5.52 — consistent range, series-consistent spec used). Pool 3%: adjusted 5.01 x 0.98 x 0.97 = $4.76. Energy 6.59 kWh -> $0.66. Operating $4.10/day. Owned used $2,700 -> depreciation $3.70, economic $0.40. Break-even power $0.722/kWh.
$BTC reference S21 XP (270 TH/s, 3.645 kW): gross 270 x 0.0274 = $7.40; adjusted (1% pool) $7.18; energy 85.73 kWh $8.57; operating -$1.39/day at $0.10. Break-even $0.084/kWh.

## Electricity frontier (Z15 Pro operating net/day)
$0.02 -> $22.32 · $0.05 -> $20.36 · $0.08 -> $18.40 · $0.10 -> $17.09 · $0.15 -> $13.82 · $0.20 -> $10.55

## Rental frontier
Vast.ai RTX 4090 on-demand typical $0.52/hr, from $0.24, 211 offers (aliteq hourly read, Nov 30 12:20 UTC). List price is not host income; verified host earnings remain about $6/day (Edition 1). Renting out still rivals mining $PRL ($4.10 operating) when the card actually rents.

## Winners
ASIC: Z15 Pro ($ZEC). GPU: $PRL on RTX 4090. Coin: $ZEC. Per-kWh: RTX 4090 on $PRL ($0.722 break-even). Capital: Z15 Pro at the $6,899 best offer — at the typical $9,700 the economic net falls to $8.23. FPGA: no verified board entry today.

## Emerging / inefficiency
- Inefficiency of the day: the December difficulty estimate deepened from -7.6% to about -11.6% in one day at only 21.6% elapsed — the same trap as Edition 5, one step larger. Anyone who bought December power on yesterday's range holds a stale plan today. See the deep research round.
- Hashprice rose about $1.50 while $BTC stood still — hashrate leaving is income arriving, for everyone who stayed on.
- Why people run underwater machines anyway (unprofitable-mining report, best-evidenced): hardware already sunk, industrial power near $0.045, curtailment credits, heat reuse in season. Price hope is speculation, labelled as speculation. Applies today to the S21 XP at $0.10.

## News hunt (Nov 30)
Big story: the December difficulty estimate deepening to -11.5% to -11.8% (mempool-derived, two trackers). Second: November was the hardest month for $BTC miners in years — hashprice touched a record low near $26 and AntPool pulled dead even with Foundry USA at about 22.2% each on the weekly boards (Hoge.gg, Nov 2026, read firsthand in the lane register round). Third: $ZEC up about 5.8% on the day carried the board. Reddit mining forums: the search route again returned video and guide roundups instead of direct forum threads — recorded honestly as a gap for the third day; community signal from those roundups (labelled secondhand): $PRL is still drawing GPU miners back, and home $BTC machines keep running at a known small loss. BMM's Nov 30 pool review was still unpublished at the lane's last check this morning. Otherwise a quiet news day: no hardware launch verified firsthand.

## Wildcard of the day — $HNT, Helium (owner's pick, 2026-11-29)
Mechanism: Helium pays people for real wireless coverage, not hashes. A hotspot provides LoRaWAN coverage for small devices or venue Wi-Fi through Helium Plus, carries real traffic, and earns $HNT for coverage and data transfer; carriers offload traffic onto the network (58,000+ access points carrying carrier traffic and deployer earnings up 41% in the project's own third-quarter summary, from the Nov 29 sweep). Start: a LoRaWAN hotspot in a good spot, or a venue offering its Wi-Fi through Helium Plus. $HNT price $0.217 (CoinGecko-derived reads, Nov 30: $0.2162-$0.2179 across three sources; market value about $44.4M; 24h volume about $1.33-1.4M; 30-day change about -39%).
Honest label: small money for a well-placed hotspot. The traffic story and the price point opposite ways — coverage and earnings grew while the coin fell about 39% in a month — and the edition states both plainly. No daily dollar figure is derived: earnings vary by placement and traffic, and no live read this run carries a per-hotspot figure a seller could truly get.

## Deep research
the deep research report for this edition (kept with the series records) — why the December estimate deepened from -7.6% to about -11.6% in a day: at 21.6% elapsed the average block interval (10.98 min) still moves fast, hashrate reads ~984 EH/s against 1,039 EH/s difficulty-implied, and hashprice rising on a flat price confirms machines are off. The surviving rule is folded into the outlook: estimates stay a range with the elapsed share.

## Forward outlook
24h: hashprice near $27 if $BTC holds near $59,300 and hashrate stays off.
7d: the December estimate stays a range (-11.5% to -11.8% today) and should narrow as the period fills; expect movement, not belief.
30d: $ZEC's price is the leader's main variable again today; its full-cost cushion runs to about $418 at the $6,899 best offer.
90d: older $BTC fleets keep facing shutdown prices at $0.06+ power; efficient machines and cheap or flexible power win.

## Verdict
Mine $ZEC where power is kind. Own a GPU: mine $PRL or rent the card out. Do not buy $BTC machines at 10-cent power. Coverage pays small money on $HNT today — the mechanism is the story.

## Pass 2 corrections
- Hashprice: the tracker headline near $26 (Hoge.gg, November average) was not used; the board's $27.4 is derived from raw subsidy, fees, price and hashrate, and matches two independent reads within 1%.
- Z15 Pro gross: two CoinWarz snapshots today ($25.65 at 11:48 UTC, $24.35 at 13:06 UTC) — the latest is used and the range is stated here.
- Edition 5's difficulty range graded CHANGED and its S21 XP loss graded CHANGED in size; neither quietly held.
- Character counts checked by script for every post: X <=280, Bluesky <=300 (see posts file build note).

## Method improvement of the day
Hashprice is now derived firsthand from raw network figures (subsidy, fees, price, hashrate) as the primary figure, with tracker reads as the check — the reverse of earlier editions — because today the trackers disagreed by over a dollar and the raw derivation settled which camp was current.
