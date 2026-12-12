# Edition #17 — Derivation Record
1OF1 Research Daily Global Mining Intelligence — Fri Dec 11, 2026
Live reads taken Dec 11, 2026, sources and times per line. Text and derivation only in this pass: not yet posted, images not made, and a live-feed duplicate guard is required before any send on either platform.

## Standard model
Adjusted revenue = gross x 0.98 x (1 - pool fee); energy/day = kW x 24 x 0.98; operating net = adjusted - electricity; depreciation = price/life (1095d new ASICs, 730d used or bought GPUs). Reference $0.10/kWh. Gross is never upgraded to net.

## Global conditions
- $BTC $46,824.14 (Finnhub/Binance, Dec 11 10:27:55 UTC, -2.1412%).
- Difficulty 145.09T. Next retarget at height 979,776, about Dec 12. Estimates: -6.46% (toolz.trade from mempool data, Dec 11 08:54; 111 entries left, 94.5% elapsed) to -6.61% (bitcoinhub from mempool data, Dec 11 08:35 London; 116 entries left). 7-day hashrate 971.3 EH/s.
- Hashprice about $20.45/PH/day, difficulty-implied: Edition 16's $20.75 at $BTC $47,514 scaled to $46,824, difficulty unchanged. Cross-check: Firsthand Bitcoin $21 on Dec 11 by a different method — close, named, not blended in.
- $ZEC $723.06 (Finnhub, Dec 11 10:27:55 UTC, -7.37%). Network 36.81 GSol/s (MillionMiner, Dec 11 08:00 UTC). Second source: CoinWarz 41.9 GSol/s and 0.02890 ZEC/day for the same machine class. The spread is real and material; MillionMiner is used for continuity with recent editions, and the sensitivity is printed below rather than hidden.
- $PRL RTX 4090 gross $4.37-$4.39 on WhatToMine, $4.38 used; MinerList $4.62. 330 TH/s, 370W. WhatToMine used for continuity.

## Accountability — Edition 16
- 24h hashprice near $20-$22 while $BTC holds: CORRECT in range. Hashprice reads about $20.45 even though $BTC fell to $46,824.
- December cut -6.7% to -6.95%: CHANGED, softer. Today's reads give -6.46% to -6.61%, landing about Dec 12.
- Leaderboard order, Z15 Pro first and RTX 4090 on $PRL second among verified entries: HOLDS.
- S21 XP under water at $0.10: HOLDS, wider (-$3.21 today vs -$3.14 in Edition 16).

## Leaderboard (Pass 2 verified)
1. Z15 Pro $ZEC: 0.03286 ZEC/day on the MillionMiner network read. Gross $23.76 at $723.06. Adjusted (1% pool, 0.98 uptime) $23.05. Energy 65.39 kWh, $6.54 at $0.10. Operating $16.51. Depreciation $9,700/1095 = $8.86. Economic $7.65/day. Covers power down to about $205 $ZEC; power plus machine cost down to about $483, other things held.
   Sensitivity, printed plainly: on CoinWarz's 41.9 GSol/s and 0.02890 ZEC/day, gross would be $20.90, adjusted $20.27, operating $13.73, and economic $4.87/day. The lead holds on either network read; its size does not. $ZEC price fell 7.37% and the MillionMiner network grew from 35.96 to 36.81 GSol/s, so both causes narrowed the lead today.
2. RTX 4090 $PRL, owned: gross $4.38, adjusted (3% pool) $4.16, power $0.87, operating $3.29, depreciation $3.70, economic -$0.41/day. Source spread $4.37-$4.62 printed; one card is the unit here, and a thin book still means a fleet should not expect the quoted day.

$BTC S21 XP: gross about $5.52, adjusted $5.36, power $8.57 at $0.10, operating -$3.21/day, break-even power about 6.3 cents/kWh. Break-even $BTC about $74,900 for power alone and about $103,100 for power plus machine cost; about $70,000 and $96,400 if a -6.5% cut lands and other things hold. A -6.5% cut would lift difficulty-implied hashprice from about $20.45 to about $21.87 if price holds — relief, still short at 10-cent power.

## Electricity frontier (Z15 Pro operating/day)
$0.02 $21.74 / $0.05 $19.78 / $0.08 $17.82 / $0.10 $16.51 / $0.15 $13.24 / $0.20 $9.97

## Rental frontier, winners, inefficiency, news
Rental: MiningBoard showed a 4090-variant rental listing at $0.52/hour with 1 offer on Dec 11. One listing is a thin read, and listings are not earnings; verified hosts in the series record see about $6/day. No rental income figure is derived from the single listing.
Winners: ASIC Z15 Pro on $ZEC; GPU $PRL on the operating day only; no verified FPGA or CPU board entry in today's reads.
Inefficiency of the day: treating a qualified power queue as power already built. ERCOT's Batch Zero numbers (below) describe projects that qualified for a study batch, 110 already-energized base loads beside study entrants, and not a new power price any miner can buy today.
News: ERCOT Batch Zero, Dec 10 — 344 and 180,072 MW qualified in total including 110 already-energized base loads (234 of 252 verified in ERCOT release); 18 / 11,237 MW did not qualify; PUCT Dec 17. Corrected 2026-12-11 afternoon against ERCOT full report (ledger notes 304/309); findings may change with withdrawals or contested cases. $BTC eased 2.14% and the difficulty cut softened. Reddit mining forums were not reached firsthand this run — search returned calculators — so that community read is a named gap, not filled with a guess.
People noted, in the fields today's work touched: Texas large-load applicants and the miners watching that queue, $ZEC operators comparing network reads that differ by source, card owners weighing $PRL against rental, and GEODNET station hosts. No individual company or person is named from the ERCOT read, because that read did not identify them.
Why under-water rigs run (Nov 25 unprofitable-mining report): hardware already bought and sunk, cheap or curtailed power, heat a room can use, and hosting terms. Price hope is speculation, labelled speculation, never a derived figure.

## Wildcard — $GEOD, GEODNET
GEODNET's official page: a GNSS base station that supplies correction data. Start by checking the hex map for an open place, use a certified station, and register it in the console. Rewards depend on location, uptime, and data quality, and token rewards are not guaranteed cash. Honest money label: location decides; no dollar income claimed, because no live read in this run carries one. Previous wildcard $HNT, no repeat. Chosen because it is mined by placement and uptime rather than by hash, which widens what readers can compare against the board.

## Deep research
research_notes/mining-ercot-batch-zero-20261211/report.md — what Batch Zero qualification does and does not mean for mining power, with weakly supported claims flagged and the unidentified companies named as unverified.

## Forward outlook
24h: hashprice near $20-$22 while $BTC holds near today's read. 7d: the cut lands about Dec 12, -6.46% to -6.61% on today's reads, worth about $21.87 hashprice if price holds. 30d: $ZEC network size, and which network read is right, move the leader as much as its price does. 90d: the $BTC fleet keeps sorting by power price near 6-7 cents, and Texas queue news stays a queue story until sites energize.

## Verdict
Mine $ZEC where power is kind. Own a card: $PRL for the operating day, or rent it out. No $BTC machines at 10-cent power.

## Pass 2 corrections / gaps
Hashprice cross-checked by a second method ($21, Firsthand Bitcoin) and kept difficulty-implied for continuity; $ZEC network spread (36.81 vs 41.9 GSol/s) printed with the full sensitivity day, lead holding on either read; $PRL spread $4.37-$4.62 printed; single rental listing not turned into income; ERCOT companies unidentified and Reddit gap named. Character counts checked by script. Not yet posted; duplicate guard on both live feeds required before any send, and images are not made in this pass. Ledger not edited in this pass.

## Method improvement
When two network reads disagree, the edition now prints the whole sensitivity day on the second read — today $4.87 economic on CoinWarz against $7.65 on MillionMiner — instead of a footnote, so readers see what the disagreement is worth.
