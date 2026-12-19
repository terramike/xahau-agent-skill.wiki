# The Liquidation Watch

A standing pattern for hunting One Xahau liquidations with an agent —
the reference deployment runs exactly this, caged exactly this way.
Steal it.

## The pattern

1. **Poll** `onexah_liquidatable_positions` on a fixed interval
   (15 minutes in the reference deployment).
2. **Dedupe** against saved state. An empty board is the normal
   state; silence is the correct output.
3. **Alert only on a NEW target**, with product, target wallet,
   pid/pair, and the tool's estimated liquidator reward.
4. **Draft once** (if pre-armed, below) and attach the Xaman sign
   link to the alert. The human's phone tap is the whole remaining
   sequence.
5. **Exclude your own wallet.** If the operator's own position goes
   underwater, the alert is a warning — never a draft against it.

## The pre-arm cage

Drafting is not signing, but an agent that *can* draft should be
caged like one that can act. The reference terms:

- The MCP client's allowlist holds the read tools plus **exactly
  one** draft tool: `onexah_liquidate`. No swaps, no perps open or
  close, no LP moves, no DAO actions.
- Only the watch may call it, only when a new liquidatable position
  appears, and only to build the sign link for that alert.
- Nothing the agent does signs or submits. The phone tap is the sole
  trigger, every time.
- Revocation is one allowlist line — or kill the connection entirely
  in One Xahau under Profile → AI.

Why pre-arm at all: without it, acting on an alert takes two human
steps in sequence (approve the draft tool, then tap) — pure latency
in a first-call-wins race. The draft tool cannot move funds; the
approval it skips was never the security boundary. The tap is.

## Why the client allowlist, not the server grant

Verified live on 2026-12-19: a connection requested with the `read`
scope was issued a grant reporting `read` + `trade` with drafting
enabled. Server grants can be wider than what you asked for. The
allowlist in *your* client is the boundary you actually control —
keep it exact, and audit it like one.

## Failure behavior

- Board read fails → retry per the connector's recovery notes; tell
  the human **once**, not every interval, and reset the flag on the
  next success.
- Draft fails → still send the alert with the target details; say
  the draft failed and why. Never loop-retry a draft.
- Target disappears between alert and tap → the sign request simply
  won't validate as expected; `onexah_tx_status` and the Hook return
  strings tell the truth about what happened.

See also: [[One Xahau MCP]] · [[Liquidations]]
