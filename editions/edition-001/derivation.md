# Edition #1 — Derivation Record
1OF1 Research Daily Global Mining Intelligence — Tue Nov 25, 2026
All source figures read live 2026-11-25, ~11:02–11:05 AM CST (17:02–17:05 UTC).

## Standard model (applied to every candidate)
- Revenue adjusted = site gross × 0.98 uptime × 0.99 (1% pool fee)
- Energy/day = kW × 24 × 0.98
- Operating net = adjusted revenue − electricity
- Depreciation/day = purchase price / useful life (1095 days new ASICs, 730 days used)
- Economic net = operating net − depreciation
- Reference electricity price for the leaderboard: $0.10/kWh (the aggregators' own assumption)

## Global conditions (sources)
- Hashprice $27.19/PH/day (Luxor via simplemining.io, Nov 25 9:00 AM CT); cross-check $27.30 (mempool-derived, joulemath). Posted: $27.2.
- 24h change −1.1% (Firsthand Bitcoin series). 30d: −24.7% (Luxor).
- BTC $58,594 (Binance via Finnhub, 16:58 UTC).
- Difficulty 134.82T (set Nov 14, −9.13%). Next adjustment forecast +8.46% to +9.01% across five sources, ~Nov 26–27 → posted ~+8.8%.
- Network hashrate ~1,041 EH/s (7d avg).
- Average reward 3.1434 BTC per unit of work-cycle over last 144 (joulemath/mempool) → fees ≈ 0.0184, ≈0.6% of reward.
- Global daily mining revenue $26.87M (Nov 24 full day, maketo.com); cross-checks $26.82M / $27.68M.

## Leaderboard derivations
1. **Antminer X9 — RandomX — XMR.** Gross $34.25/day (asicminervalue, $0.10 assumption). Adjusted revenue $33.23. Power 2.472 kW → 58.14 kWh/day → $5.81 at $0.10. Operating net $27.42. Price $5,370 (AsicProfit lowest seller) → depreciation $4.90/day → **economic net $22.52/day**. Net/kWh (economic) $0.39. Break-even power (economic) $0.49/kWh. Cash payback 5,370 / 27.42 ≈ 196 days. Capital efficiency: $4.19/day per $1,000.
2. **Antminer Z15 Pro — Equihash — ZEC.** Gross $22.29 → adjusted $21.61. Power 2.780 kW → 65.39 kWh → $6.54. Operating net $15.07. Price $6,504 (OneMiners Black Friday, through Nov 30; list prices run $10,199–$10,474) → depreciation $5.94 → **economic net $9.13/day**. Net/kWh $0.14. Break-even power $0.24/kWh. Cash payback ≈ 432 days.
3. **RTX 4090 — Pearl — PRL (card already owned).** Gross $5.57/day at the tuned profile (308 TH/s @ 280 W, hashrate.no measured) → adjusted $5.40. Energy 6.59 kWh → $0.66. **Operating net $4.74/day** (no depreciation — capital already sunk). Net/kWh $0.72 — the highest per unit of electricity on the board. WhatToMine's untuned profile (330 TH/s @ 370 W, $6.08 gross) nets less per kWh; the tuned profile is the honest pick.

## Electricity frontier (operating net/day, X9 — it leads every tier today)
$0.02 → $32.07 · $0.05 → $30.32 · $0.08 → $28.58 · $0.10 → $27.42 · $0.15 → $24.51 · $0.20 → $21.60
Bitcoin reference: Antminer S21 XP (270 TH/s, 3,645 W, gross $7.38 → adjusted $7.16, 85.73 kWh/day): break-even power $0.084/kWh; at $0.10 operating net −$1.41/day (CoinWarz agrees: −$1.50 at their defaults). Best BTC unit overall, S23 Hyd (1.16 PH/s, 11,020 W): site net $5.49/day at $0.10 on $28,599 capital — payback over 14 years at that rate; not a board entry.

## Rental frontier (sources: nicehash.com, miningrigrentals.com, vast.ai listings/trackers — read ~11:03–11:05 CST)
- NiceHash SHA-256 market: 0.4708 BTC/EH/day ≈ $0.0281/TH/day ≈ 3% over hashprice ($0.0273).
- MiningRigRentals SHA-256 AsicBoost: floor 0.00047000 BTC/PH/day; 20-rental average 0.00054652 ≈ $0.0326/TH/day ≈ 19% over hashprice — thin market.
- Vast.ai RTX 4090 on-demand: $0.49–$0.91/hr → $11.8–$21.8/day at full use, vs $4.74/day net mining its best coin → renting the card out pays ~2.5–4.6× mining it. Utilization is not guaranteed; the comparison is labeled at full use.
- Maximum profitable price to BUY SHA-256 hashrate ≈ hashprice $0.0273/TH/day; both marketplaces sit at or above it → buying hashrate to mine BTC does not pay today.

## Winners
- ASIC: Antminer X9. GPU: Pearl on RTX 4090. CPU: Xelis on Ryzen 9 7950X (gross $1.39 @ 223 W, profit-mine at $0.05 assumption → adjusted $1.35; at the $0.10 reference, energy 5.24 kWh = $0.52 → operating net ≈ $0.82/day).
- FPGA: no verified opportunity today — labeled as such.
- Coin: Monero (XMR), via the RandomX ASIC economics above.
- Energy efficiency: RTX 4090 on Pearl, $0.72 net/kWh.
- Capital efficiency: X9, $4.19/day per $1,000 deployed.
- Emerging: Pearl (launched Apr 27, 2026, zero premine; network ~99 EH/s; listed on Coinbase and Kraken Nov 13) and Quantus (QPoW, post-quantum signatures, #2 GPU revenue).

## Forward outlook (derived)
- Difficulty +~8.8% on Nov 26–27 → hashprice → ~$24.9/PH/day at a flat BTC price (27.3 / 1.088).
- Hashprice −24.7% over 30 days; BTC under $60K keeps the pressure on.
- Pearl: network hashrate ~99 EH/s and climbing → per-card revenue compresses as more cards arrive.

## Accountability
Edition #1 — no yesterday. Methodology improvement #1: site "profit" is treated as gross-minus-power only and re-derived under the standard model before anything is ranked; every figure carries two sources where two exist.

## Verdict
Mine (RandomX / Equihash ASICs) · Rent out (every spare GPU) · Sell hashrate (market pays over hashprice) · Do not buy (BTC ASICs at $0.10 power; hashrate at market).

Image: edition-001-image.png — generated in the owner's ChatGPT (conversation 6b071513-aa7c-83e9-9eb5-980f02ef5a7b), opener first, full recipe, high thinking.


---

## Deep round — 2026-11-25 afternoon (the board Edition 1 posted with)

Sources: 1OF1 Research deep research round (Nov 25, 2026); CoinGecko order-book depth reads (Nov 25, ~13:50–14:55 CST); MiningBoard census (Nov 2026) and AsicProfit (Nov 25, 16:00 UTC); eBay sold listings, pool pages, and the EIA release of Nov 24, 2026.

Corrections to the morning board:
- Antminer X9: Bitmain has NOT started delivering; every offer is a pre-order (AsicProfit). Board keeps it at #1 with the flag in the post itself.
- Z15 Pro street price: $4,900 low read (not $6,504). CoinWarz Nov 25 18:18 UTC: revenue $22.85/day at ZEC ~$740.
- RTX 4090 used SOLD price: ~$2,300–3,100 (trackers read Nov 7–17, 2026); working figure $2,700.
- Vast: hosts really earn ~$6/day per verified 4090 (guide model $4.96 net; fleet self-report ~$6.6/day). The morning draft's full-use $11.8–21.8/day is not income. Inefficiency post rewritten to the Pearl depth lesson.
- Xelis removed from the board: total ±2% buy depth ~$432 (CoinLore, Nov 25 15:18 UTC); a day's output cannot be sold at the quote.
- Scrypt L9 added: gross ~$6.08–6.46/day, DOGE ~75–85% of it; break-even $0.0754/kWh; loses at $0.10.
- FPGA: MiningBoard census — 16 tracked, 0 cover power at $0.10. One derived exception (Osprey E300 on Quantus ~+$0.40/day) too thin to post beyond the one line.

Derivations (standard model; $0.10/kWh):
- X9: gross 34.28 × 0.98 (P2Pool 0% fee) = 33.59; energy 2.472 kW × 24 × 0.98 = 58.1 kWh = $5.81; operating 27.78; wear 5370/1095 = 4.90; economic $22.88/day; $0.39/kWh economic; ladder (operating): 2¢ 32.43 / 5¢ 30.68 / 10¢ 27.78 / 15¢ 24.87 / 20¢ 21.96.
- Z15 Pro: revenue 22.85 × 0.98 × 0.96 (ViaBTC PPS+ 4%) = 21.50; energy 2.78 × 24 × 0.98 = 65.4 kWh = $6.54; operating 14.96; wear 4900/1095 = 4.47; economic $10.49/day; cash payback 4900/14.96 ≈ 328 days (~11 months); at $9,700 ≈ 648 days.
- RTX 4090 on Pearl (tuned 308 TH/s, 280 W): gross 5.57 × 0.98 × 0.97 (1% pool + 2% miner fee) = 5.30; energy 0.28 × 24 × 0.98 = 6.59 kWh = $0.66; operating $4.64/day; $0.70/kWh; bought used at $2,700: wear 3.70/day, payback ≈ 582 days.
- CPU $XMR (9950X class): gross $0.71–0.84; net at $0.10 ≈ +$0.27–0.36 → post says "about $0.30 a day."
- Liquidity verdicts: ZEC LIQUID (−2% depth $2.63M, Binance); XMR LIQUID ($451.7K, KuCoin); PRL THIN but fine at miner size (Gate −2% $16.3K; BigONE −$45.0K); QUANTUS THIN (1–2%+ selling cost; SafeTrade deposits under 0.1 QTC are not credited); XEL VERY THIN.
- Pools: X9 via P2Pool — no minimum, same-day. Z15 Pro via ViaBTC — 0.001 ZEC auto-withdrawal, first money in hours; F2Pool/2Miners 0.1 ZEC ≈ 8.5 days. Pearl via 2Miners — 1 PRL minimum, ~8 hours for one 4090.
- Electricity: EIA Sep 2026 — residential 18.17¢, industrial 9.52¢ (released Nov 24, 2026).
