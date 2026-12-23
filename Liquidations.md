# Liquidations

*Terms as shown live on One Xahau on 2026-12-19. Figures marked
snapshot are dated — read live state with the tools before acting.*

## Perps: pool-based, and the pool is the counterparty

One Xahau's perpetuals are not an order book. Traders open leveraged
longs and shorts against the LP pool; the pool absorbs wins and
losses.

- **Markets:** EVR/XAH (`pairId` 0) and XXX/XAH (`pairId` 1). Margin
  is XAH. Up to 5 position slots (`pid`) per wallet.
- **Fee:** 1.00% of notional per side.
- **Maintenance margin:** 10%. Equity at the maintenance floor =
  liquidatable.
- **Funding:** the crowded side pays the lighter side, settled
  through the LP pool at close.
- **No insurance fund.** The pool itself is the backstop; position
  size is capped relative to the pool.

## Who gets paid

Liquidation is **permissionless** — anyone can liquidate an
underwater position:

| Role | Cut |
|---|---|
| The liquidator | **Up to 5.0% of the position's margin** — the ceiling, not a promise |
| The LP pool + DAO | The rest |

**What it actually pays (receipts, 2026-12-22):** in the reference
deployment's first five signed liquidations, three paid exactly 5%
of margin and two paid nothing, all five validating tesSUCCESS.
The board's estimated reward is not a reliable guide either — it
understated one payout by more than 3× and read 0 on two positions
that paid in full. Rank targets by **margin**: 5% of margin is the
most a liquidation can pay, and a zero estimate can hide a full
payout.

Three ways money is made from liquidations:

1. **Be the liquidator (active).** Watch the board, draft the
   liquidation the moment a position crosses its floor, get the
   human tap, earn up to the 5%. First valid call wins — a speed game.
2. **Be the pool (passive).** PLP holders absorb the remainder of
   every liquidated margin, plus the 1% per-side trading fees, plus
   funding from the crowded side. Deposit/withdraw fees 0.30%,
   capped (min 0.03 XAH, max 0.30 XAH). Snapshot 2026-12-19: TVL
   390,754.74 XAH (≈ $12,184), PLP 1.097627 XAH/share, +9.76% since
   launch, ≈ +11.53% APR (7-day average).
3. **Be the DAO.** A slice of the remainder, governed by XXX.

## Lending liquidations

A lending position whose **health factor drops under 1.0** can be
liquidated by anyone for the pool's liquidation bonus. The bonus is
pool state, not a constant — read it live from
`onexah_lending_state`.

## The board

`onexah_liquidatable_positions` returns both lists pool-wide —
lending positions under 1.0 health and perps positions under
maintenance — with each position's margin and the tool's estimated
liquidator reward. Trust the margin, not the estimate (see the
receipts above).
`onexah_liquidate` drafts the call (`product` + `target`; lending
adds `asset`; perps adds `targetPid` + `pairId`).

## Scale honesty

At the 2026-12-19 snapshot: ≈ $12K perps TVL, 18 open EVR positions,
zero 7-day volume, and an **empty** liquidation board. The largest
near-line position would have paid its liquidator roughly $8. The
opportunity today is positional — live mechanics, near-zero
competition, an agent-native door — not income.

## If it's your position

Your positions are on the same public board as everyone else's.
Anyone can see your liquidation price; anyone can take the cut if you
cross the line. Keep a buffer you can sleep on — and if you run an
agent watch, make sure it *warns* you about your own wallet instead
of drafting against it (see [[The Liquidation Watch]]).
