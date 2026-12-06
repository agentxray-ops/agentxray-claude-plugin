# AgentXray for Claude — Amazon Seller Central & Amazon Ads

A Claude plugin for Amazon sellers (FBA and FBM). It connects your own Amazon Seller Central and Amazon Ads accounts to Claude through the AgentXray remote MCP server, and adds six skills so Claude knows how to answer seller questions with your measured numbers.

Ask in plain language:

- "What did I actually make last month after Amazon fees and ads?"
- "Which search terms are wasting ad money?"
- "Why is this listing suppressed, and how do I fix it?"
- "When do I need to reorder this SKU?"
- "How is today going?"

## Install

**Claude Code**

```bash
claude plugin marketplace add agentxray-ops/agentxray-claude-plugin
```

```bash
claude plugin install agentxray-amazon-seller@agentxray
```

**Claude (web, desktop, Cowork)**: add AgentXray from the Claude directory: https://claude.ai/directory/agentxray

The first time Claude uses it, you sign in to AgentXray and authorize Amazon on Amazon's own page. New accounts get a 14-day trial. Step-by-step guide: https://agentxray.ai/connect/claude

## Skills

| Skill | Use it for |
|---|---|
| `amazon-profit-check` | Net profit after Amazon fees, refunds, ad spend and product cost, per account and per SKU, from your settlement reports |
| `amazon-ppc-waste` | Search terms, ad groups and products that spend without paying back, against your own break-even ACoS; TACoS |
| `amazon-listing-fix` | Suppressed, inactive or flagged listings ranked by sales at risk, with a fix plan and an image review |
| `amazon-restock` | Days of cover, stock-out dates, reorder quantity and date, inbound shipments, aging inventory |
| `amazon-daily-brief` | Today's orders, sales and ad spend in one paragraph |
| `amazon-seller-start` | What AgentXray can do on your account and how to connect it |

The server itself offers 56 read tools, 7 memory tools and 18 draft tools. The plugin lives in [`plugins/agentxray-amazon-seller`](plugins/agentxray-amazon-seller).

## How it handles your account

- **Read-only by default.** Drafting is a separate permission you choose on the consent screen.
- **Drafts, not changes.** With drafting allowed, Claude can only file proposals: bids, budgets, negative keywords, prices, listing text and images. Nothing reaches Amazon until you approve it in the AgentXray app. The token Claude holds cannot approve.
- **Measured numbers only.** Every answer states where the number came from and what is missing. Gaps are reported, not estimated.
- **No buyer personal data.** Orders are read by day and SKU, without buyer details.

## Links

- Website: https://agentxray.ai
- Setup guide: https://agentxray.ai/connect/claude
- Privacy: https://agentxray.ai/privacy
- Support: info@avantaglobalgroup.com

MIT License. "Amazon", "Seller Central" and "Amazon Ads" are trademarks of Amazon.com, Inc. or its affiliates. AgentXray is an independent product and is not affiliated with or endorsed by Amazon.
