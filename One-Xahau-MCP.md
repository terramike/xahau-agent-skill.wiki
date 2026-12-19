# One Xahau via MCP

*Verified live against the production server on 2026-12-19. The full
guide also lives in the repo as
[ONEXAH.md](https://github.com/terramike/xahau-agent-skill/blob/main/ONEXAH.md).*

[One Xahau](https://onexah.io) is a non-custodial DeFi ecosystem on
Xahau — AMM pools, lending, perpetuals, the Protocol X DAO, the Vortex
3-asset pool, Odin's Eye raven staking, and a rewards faucet. Every
product is a Hook holding funds on-chain; the website is only a
front-end.

Its MCP server at `https://onexah.io/mcp` lets an AI agent read the
whole protocol and **draft** any action on it. The doctrine is the
same one this skill is built on: **the agent can never sign, send, or
move anything.** With the trade scope it can only draft — each draft
is a real Hook transaction returned as a Xaman sign link, and the
wallet holder's phone tap is the only trigger.

## Connecting

- **OAuth:** authorization-code flow with PKCE (S256), dynamic client
  registration at `https://onexah.io/oauth/register`, authorization
  server `https://onexah.io`, resource `https://onexah.io/mcp`.
  Discovery: `/.well-known/oauth-protected-resource/mcp` and
  `/.well-known/oauth-authorization-server` on onexah.io.
- **Scopes:** `read` (protocol state + the linked wallet's holdings,
  positions, claimables) and `trade` (adds drafting).
- **Key links:** Profile → AI on the site mints per-wallet bearer keys
  (`ox_ai_…`) — up to 6 per wallet, 1-year expiry, revocable
  instantly. Store them in a vault, never in chat.
- **Host recipes:** Claude (Settings → Connectors → Add custom
  connector), ChatGPT (Developer mode → Create, OAuth), Grok
  (grok.com/connectors → Custom), Claude Code
  (`claude mcp add --transport http one-xahau https://onexah.io/mcp`).
  One Xahau's own guide: https://onexah.io/docs/ai-connect
- **Gotchas (verified):** the server negotiates MCP protocol
  **2025-03-26**; Cloudflare bans the default Python-urllib user
  agent (Error 1010) — send a browser user agent. Anonymous
  `initialize` gets a 401 — the tool list is visible only to a
  connected wallet, by design.

## The 47 tools

**Read (17):** `onexah_whoami`, `onexah_overview`, `onexah_tokens`,
`onexah_pools`, `onexah_swap_quote`, `onexah_vortex_state`,
`onexah_lending_state`, `onexah_perps_state`, `onexah_dao_state`,
`onexah_staking_state`, `onexah_ravens`, `onexah_recent_activity`,
`onexah_liquidatable_positions`, `onexah_my_wallet`,
`onexah_my_positions`, `onexah_check_sign_status`, `onexah_tx_status`.

**Draft (30, trade scope):** swaps and liquidity (`onexah_swap`,
`onexah_add_liquidity`, `onexah_remove_liquidity`); lending
(`onexah_lend_supply`, `onexah_lend_lock_collateral`,
`onexah_lend_withdraw`, `onexah_lend_borrow`, `onexah_lend_repay`);
perps (`onexah_perps_open`, `onexah_perps_close`,
`onexah_perps_lp_deposit`, `onexah_perps_lp_withdraw`); liquidation
(`onexah_liquidate`); DAO (`onexah_dao_stake`, `onexah_dao_unstake`,
`onexah_dao_claim`, `onexah_dao_vote`, `onexah_dao_bond`,
`onexah_donate_to_dao`); emissions and LP staking
(`onexah_claim_xxx_emission`, `onexah_lp_stake`,
`onexah_lp_staking_claim`, `onexah_lp_unstake`); Vortex
(`onexah_vortex_swap`, `onexah_vortex_add`, `onexah_vortex_remove`);
network and ravens (`onexah_balance_reward`, `onexah_faucet_claim`,
`onexah_raven_stake`, `onexah_raven_action`).

## The agent playbook

1. Start with `onexah_whoami` — whose wallet, which network, which
   scopes.
2. Numbers only from tools, at call time. Everything changes by the
   minute; if a figure looks stale, call the state tool again.
3. Quote before you draft: `onexah_swap_quote` before `onexah_swap`,
   `onexah_perps_state` before `onexah_perps_open`.
4. Draft, hand over the sign link, stop. A draft is not a trade.
5. After the tap, verify: `onexah_check_sign_status`, then
   `onexah_tx_status` — the Hook return strings are the real verdict.

## Safety rules

- **Your client allowlist is the real boundary.** Verified live: a
  connection requested with the `read` scope was issued a grant
  reporting `read` + `trade`. Block every tool you have not
  deliberately approved, client-side.
- Never draft against your own operator's position — warn instead
  (see [[Liquidations]]).
- Keys stay in the vault: OAuth through the host's connector flow, or
  key links through a secret store — never in chat, files, or logs.

See also: [[Liquidations]] · [[The Liquidation Watch]]
