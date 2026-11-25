# The Standard Model

Every edition of Mining Intelligence is derived with the same model, so days can be compared and graded.

## Revenue

Expected coins come from first principles: the machine's share of the network hashrate, the block reward, and the emission schedule. Gross revenue is those coins at an executable price — a price checked against the order book, not a headline quote.

## Adjustments

- Adjusted revenue = gross revenue × 0.98 uptime × (1 − pool fee). Miner software fees are charged the same way when they apply.
- Energy per day = power draw in kW × 24 × 0.98.
- Operating net = adjusted revenue − electricity cost.
- Wear (depreciation) per day = purchase price ÷ useful life: 1,095 days for a new ASIC, 730 days for used machines and bought GPUs. A machine already owned is graded on operating net, with its resale value stated separately.
- Economic net = operating net − wear. The leaderboard ranks by economic net.

## The comparison set

Each board entry is graded on: net per day, net per kWh, net per device-hour, net per $1,000 invested, break-even electricity price, break-even coin price, cash payback period, and the downside case. The reference electricity price is $0.10/kWh, with a ladder from $0.02 to $0.20.

## Liquidity grading

A coin is graded on the depth of its buy book near the price (±2%), its spread, and its daily volume:

- **Liquid** — a day's output from the board's machines sells at the quote.
- **Thin** — fine at one machine's size; a farm would move the price.
- **Very thin** — a day's output cannot be sold at the quote. The coin comes off the board, with the depth figure printed.

Pool reality is graded too: the fee, the payout threshold, and the days until a single machine's first withdrawal.

## Rentals

Rental income is graded on what hosts report earning, never on list prices at full use. A listed machine earns nothing until it rents; idle time is the rental frontier's standing risk.

## Accountability

Calls are written into `series-ledger.md` on the day they are made — the leaderboard, the verdict, and the outlook. The next edition opens by grading them against fresh reads. Misses stay in the ledger, corrected in the open.
