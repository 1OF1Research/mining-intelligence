# Edition #13 — Derivation Record
1OF1 Research Daily Global Mining Intelligence — Mon Dec 7, 2026
All figures read live 2026-12-07, about 08:45-09:00 CST (14:49-14:52 UTC), sources per line. Ledger sweep reads from earlier today are cited with their own times where used.

## Standard model
Adjusted revenue = gross x 0.98 uptime x (1 - pool fee); Energy/day = kW x 24 x 0.98; Operating net = adjusted revenue - electricity; Depreciation/day = price / useful life (1095d new ASICs, 730d used or bought GPUs); Economic net = operating net - depreciation. Reference $0.10/kWh.

## Global conditions
- $BTC about $46,480 (Finnhub/Binance, Dec 7 14:49 UTC: open $46,068, high $48,767, low $45,552, +0.9% on the day read; Dec 6 close $46,429). Other same-day reads $46,935-$47,568 by source and hour — the board prints the latest timestamped read and names the spread.
- Difficulty 145.09T, unchanged since Nov 27. Network hashrate about 986-990 EH/s (Simple Mining 985.5 EH/s 7-day; ING/mempool 990 EH/s, Dec 7).
- Next adjustment: block 979,776, about Dec 12; estimates -5.5% to -6.0% (mempool -5.76% to -6.01%; Simple Mining -5.92% in 620 blocks), carried as a range at about 69% of the period elapsed (ledger sweep reads Dec 7: -5.49% to -5.83% through the morning, 67.7%-69.2% elapsed).
- Hashprice: firsthand difficulty-implied derivation $20.65 fee-inclusive / $20.52 subsidy-only (mempool feeds, Dec 7 12:21 UTC, ledger note 204); node cross-check $20.56-$20.58 (StartMining node vs mempool, Dec 7); Luxor index $21.00 (Simple Mining, Dec 7 01:00 CT). Board uses $20.60, inside every current read, method named. Price eased after the 12:21 UTC derivation, so $20.60 is if anything kind.
- $ZEC about $766 (Finnhub $765.63 at 14:49 UTC and $762.39 at 14:52 UTC, -8.9% on the day, range $762-$855). Network about 38.52 GSol/s (MillionMiner, Dec 7 07:00 UTC) — down from about 40.6 yesterday, so each machine earns more coins even as price falls. See deep research.
- $PRL network about 95-100 EH/s. RTX 4090 revenue reads: WhatToMine $4.25, MinerList $4.32 gross. WhatToMine used for continuity.
- $XMR CPU mining only (Edition 2 correction stands).

## Accountability — grading Edition 12
- Hashprice near $19-$21 if $BTC held near $46,000: CORRECT — $BTC about $46,480; hashprice $20.56-$21.00 across methods.
- December difficulty -6.5% to -6.6%: CHANGED, softer — now -5.5% to -6.0% at about 69% elapsed. The morning sweep reads had already signalled the softening (-5.49% to -5.83%).
- Leaderboard Z15 Pro #1 / RTX 4090 on $PRL #2: HOLDS.
- S21 XP loses $3.52/day at $0.10, break-even about $0.059: HOLDS in direction, CHANGED in size — today -$3.18, break-even about $0.063, on the higher hashprice.
- $ZEC price and network as the leader's variables: CORRECT — both moved today, in opposite directions (price -9%, network -5%); see deep research.
- Vast verified host about $6/day: HOLDS as the series verified figure; list typical $0.47/hr on demand (Dec 7 10:20-12:20 UTC, 286-287 offers), interruptible typical $0.40.

## Leaderboard derivations (Pass 2 verified)
1. Antminer Z15 Pro — $ZEC. Coins/day derived firsthand: miner share of issuance = 840,000 / 38,520,000,000 x 1,440 $ZEC/day to miners (NU7: 3,456 blocks x 0.41666668 to miner) = 0.03140 $ZEC/day. Gross 0.03140 x $765.63 = $24.04. Pool 1%: adjusted 24.04 x 0.98 x 0.99 = $23.32. Power 2.78 kW -> 65.39 kWh -> $6.54. Operating $16.78. Depreciation $9,700/1095 = $8.86. Economic net $7.92/day at the typical price. Second camp: CoinWarz at $779.86 (Dec 7 14:18 UTC) printed $19.55 operating net on 0.03399 $ZEC/day — a higher price and a kinder network read; spread printed, freshest network read at the latest price used. Order-book depth: $ZEC trades about $1.0B/day (CoinGecko read, Dec 7) with about $24.9M within 2% of price across exchanges (CoinSpectrum 30-day median, Dec 7 build) — deep enough that one machine's daily $ZEC sells at the quoted price. Stress: covers power down to $ZEC about $215; covers power plus machine cost down to about $505.
2. RTX 4090 — $PRL, owned card. Gross $4.25 (WhatToMine, Dec 7 crawl, 330 TH/s at 370W). Pool 3%: adjusted 4.25 x 0.98 x 0.97 = $4.04. Energy 8.70 kWh -> $0.87. Operating $3.17/day. Owned card at $2,700 -> depreciation $3.70, economic -$0.53. Break-even power about $0.46/kWh. Depth note: $PRL 24h volume about $0.88M (MinerList, Dec 7) — thin beside $ZEC; a single card's daily coins still sell, a fleet's would move it. Labelled in the posts by the operating-only framing.
$BTC reference S21 XP (270 TH/s, 3.645 kW): gross $5.56 (hashprice $20.60 x 0.27); adjusted (1% pool) $5.40; energy 85.73 kWh $8.57; operating -$3.18/day at $0.10. Break-even power about $0.063/kWh.

## $BTC break-even prices
Difficulty held at today's read, S21 XP depreciation $3.22/day ($2,349 used price, 730 days):
- Operating break-even $BTC: about $73,800.
- Full-cost break-even $BTC: about $101,600.
- If the December cut lands near -5.8%: about $69,500 operating, about $95,700 full-cost.

## Electricity frontier (Z15 Pro operating net/day)
$0.02 -> $22.01 / $0.05 -> $20.05 / $0.08 -> $18.09 / $0.10 -> $16.78 / $0.15 -> $13.51 / $0.20 -> $10.24

## Rental frontier
Vast.ai RTX 4090 on-demand typical $0.47/hr (Dec 7 10:20 and 12:20 UTC reads, 286-287 offers); interruptible typical $0.40. List price is not host income; verified host earnings remain about $6/day (Edition 1). Renting still rivals mining $PRL ($3.17 operating) when the card actually rents.

## Winners
ASIC: Z15 Pro ($ZEC). GPU: $PRL on RTX 4090 (operating only). Coin: $BTC steadied; $ZEC fell. Per-kWh: RTX 4090 on $PRL (about $0.46 break-even power). Capital: Z15 Pro at the typical $9,700. FPGA: no verified board entry today.

## Emerging / inefficiency
- Inefficiency of the day: reading a coin's price fall as a miner's income fall, one for one. Today $ZEC fell about 9% and the leader's operating day fell about 16% from Edition 12's $19.94 to $16.78 — more than price alone, because Edition 12's network spike had already thinned coins per machine; against yesterday's network, today's easing returned part of it. Price and network are two legs; the deep research round separates them.
- News of the day: BitFuFu's November report (GlobeNewswire, Dec 7): production 160 $BTC, holdings up about 24% to 1,801 $BTC, hashrate under management 18.8 EH/s, sales paused at lower prices — a public miner holding rather than selling into the low. Hashprice still near record lows ($19.28-$21.00 by method across Dec 6-7 reporting).
- Why people run underwater machines anyway (unprofitable-mining report, best-supported reasons): hardware already bought and sunk, cheap or curtailed power, heat reuse in season, hosting lock-in. Price hope is speculation, labelled as speculation: at $0.10 an S21 XP needs $BTC near $73,800 to cover its bill today.

## News hunt (Dec 7)
Big story: $ZEC's 9% fall against a steadier $BTC, and what it does to the one profitable board. Second: BitFuFu holding coins and pausing sales (Dec 7 filing). Third: the December difficulty estimate softening from -6.5%/-6.6% to -5.5%/-6.0% as blocks arrived. Reddit mining forums: direct forum threads were not reached firsthand in this run's searches — recorded honestly as a gap, as in recent editions; community signal instead came from the December GPU roundups miners are comparing (CoinCalculators, Dec 1 data: at $0.10 only Vertcoin among established GPU coins paid on every card tested; Suprnova's Dec 6 snapshot: $PRL and newer small coins lead GPU tables, the old favourites lose) — a cross-check that the GPU board outside $PRL is thin. People noted for the lane's relationship work: the GPU miners comparing December numbers card by card, and the analysts publishing per-machine shutdown ladders — both rooms the series can help with per-machine figures.

## Wildcard of the day — $ERG, Ergo
Mechanism: Ergo is a proof-of-work chain mined with Autolykos v2, a memory-hard algorithm built to keep ordinary graphics cards competitive and ASICs out. A tuned RTX 4090 runs about 260 MH/s near 200W; untuned it draws far more for little extra. A reader starts with a wallet such as Nautilus, a miner such as lolMiner or Rigel, and a pool. Honest label: small money, and under water at 10-cent power today — a December snapshot put a 4090 near $0.20 gross a day before power on one read, losing after the bill; the tuned, low-power shape is the story, not an income. Previous wildcard was $QRL, so no repeat. Reason for the pick: it is the classic GPU coin miners reach for when every other established coin loses more, and its low-power tuning is a real skill a reader can use today.

## Deep research
research_notes/mining-zec-fall-network-offset-20261207/report.md — when $ZEC falls 9% in a day, how much does the leader actually lose? Finding: less than the headline on the network leg, more than price alone against Edition 12's printed day, because Edition 12's network spike was part of that day. At today's network (38.52 GSol/s) the Z15 Pro earns 0.03140 $ZEC/day; at yesterday's 40.6 it would earn about 0.02979 — the easing returns about 5% of coins, offsetting roughly half the price fall on a like-for-like network basis. The cushion still holds: full-cost break-even near $505 against a $766 price.

## Forward outlook
24h: hashprice near $20-$22 if $BTC holds near $46,000-$47,000.
7d: the December estimate stays a range (-5.5% to -6.0% today) and should keep narrowing toward Dec 12.
30d: $ZEC's price and network remain the leader's two variables; its full-cost cushion at the typical machine price runs to about $505.
90d: the $BTC fleet sorts by power price — machines on 10-cent power wait for about $73,800 or stay off; machines near 5-6 cents keep running through this price.

## Verdict
Mine $ZEC where power is kind. Own a GPU: mine $PRL for the operating day, or rent the card out. Do not buy $BTC machines at 10-cent power.

## Pass 2 corrections
- Hashprice: three methods ($20.52 subsidy-only, $20.65 fee-inclusive difficulty-implied, $21.00 Luxor index, $20.56-$20.58 node) reconciled — $20.60 used, spread printed, method named.
- Z15 Pro gross: derived firsthand from NU7 issuance and the live network read, instead of carrying CoinWarz's 0.03399 $ZEC/day, which rests on a higher price and kinder network read; the spread is printed in the leaderboard.
- RTX 4090 on $PRL: reads spread $4.25-$4.32 gross; the WhatToMine $4.25 read is used for continuity.
- $ZEC price: two Finnhub reads three minutes apart ($765.63, $762.39) — the earlier is used and the fall is stated as about 9%, not a false-precise figure.
- Character counts checked by script for every post: X <=280, Bluesky <=300 (see posts file).

## Method improvement of the day
The leader's day is now decomposed into its price leg and its network leg in the deep research round, so a price move is never again read as an income move one for one.
