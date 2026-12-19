# Xahau Agent Skill — Wiki

The GitHub-native mirror of the agent half of the book,
[Xahau, Built in the Open](https://terramike369.gitbook.io/xahau-hooks).

**xahau-agent-skill** lets an AI agent read Xahau accounts and
*propose* payments, Balance Reward claims (XAH and IOU), Remits,
URIToken operations and PWA publishes. Every write is a Xaman
payload the human signs with a phone tap. The skill never holds
seeds and never signs — the tap is the security boundary.

## Pages

- [[Quickstart]] — install, credentials, first reads, first proposal
- [[About the Skill]] — what it does, how proposing works, safety
- [[One Xahau MCP]] — the DeFi companion: One Xahau's MCP server,
  its 47 tools, and how an agent connects
- [[Liquidations]] — how liquidation money moves on One Xahau, and
  who can earn it
- [[The Liquidation Watch]] — the standing watch pattern and the
  pre-arm cage, ready to steal
- [[Releases]] — version history

## The family

- The skill: https://github.com/terramike/xahau-agent-skill
- The companion skill (inspect, verify and explain Hooks on any
  account): https://github.com/terramike/xahau-hooks-skill
- The known-hooks registry (fetchable JSON):
  https://raw.githubusercontent.com/terramike/xahau-hooks-skill/main/registry.json
- The book: https://terramike369.gitbook.io/xahau-hooks
