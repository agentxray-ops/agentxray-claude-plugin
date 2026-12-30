# AgentXray for Claude — Amazon Seller Central & Amazon Ads

A Claude plugin for Amazon sellers (FBA and FBM). It connects your own Amazon Seller Central and Amazon Ads accounts to Claude through the AgentXray remote MCP server, and adds nineteen skills so Claude knows how to answer seller questions with your measured numbers.

Ask in plain language:

- "What did I actually make last month after Amazon fees and ads?"
- "Which search terms are wasting ad money?"
- "Why is this listing suppressed, and how do I fix it?"
- "When do I need to reorder this SKU?"
- "How is today going?"

## Get it

Add AgentXray from the Claude directory: https://claude.ai/directory/agentxray

Setup guide: https://agentxray.ai/connect/claude

The first time Claude uses it, you sign in to AgentXray and authorize Amazon on Amazon's own page. New accounts get a 14-day trial.

## Skills

| Skill | Use it for |
|---|---|
| `amazon-profit-check` | Net profit after Amazon fees, refunds, ad spend and product cost, per account and per SKU, from your settlement reports |
| `amazon-ppc-waste` | Where an ad account of any size loses money: campaigns, targets and search terms that spend without paying back, against your own break-even ACoS |
| `amazon-store-checkup` | Where to start in a store of any size: products losing money, listings that cannot be bought, lost Buy Box, reorders due, shipment claims, lost stock, review requests, housekeeping |
| `amazon-ads-growth` | Where more budget or a higher bid would pay: campaigns that run out of budget, Top of Search, TACoS, Sponsored Brands and Display, hours, a first campaign |
| `amazon-cash-payout` | Payout balance and what Amazon deducted, the next payouts, cash for the next stock order, all stores in one total, tax lines for the accountant |
| `amazon-listing-fix` | Suppressed, inactive or flagged listings ranked by sales at risk, with a fix plan and an image review |
| `amazon-restock` | Days of cover, stock-out dates, reorder quantity and date, inbound shipments, aging inventory |
| `amazon-daily-brief` | Today's orders, sales and ad spend in one paragraph |
| `amazon-account-health` | Amazon's Account Health rating, open problems and what Amazon asks you to fix, by due date |
| `amazon-buy-box-price` | Who holds the Buy Box, the price that wins it, and whether your margin can afford it |
| `amazon-promotions` | Coupons and deals running or scheduled, and whether a past promotion made money |
| `amazon-keyword-gaps` | Brand Analytics search terms you are missing or converting worse on than competitors |
| `amazon-returns` | Return rate per product, the reasons customers gave, and what refunds cost |
| `amazon-change-results` | Whether a price, bid or listing change worked, judged by net contribution after 14 days |
| `amazon-sales-drop` | Why a product's sales fell: visitors, conversion, Buy Box, stock, listing and ads compared day by day |
| `amazon-competitors` | Watched competitors' price, stock and weak moments, next to your own rank and your ads on their pages |
| `amazon-fba-shipments` | Inbound shipments: units sent against received, shortfalls, and whether stock arrives before the shelf runs empty |
| `amazon-review-requests` | Amazon's own Request a Review: what was sent, which orders can still be asked, and a draft to ask them |
| `amazon-seller-start` | What AgentXray can do on your account and how to connect it |

The server itself offers 56 read tools, 7 memory tools and 18 draft tools. The plugin lives in [`plugins/agentxray-amazon-seller`](plugins/agentxray-amazon-seller).

## How it handles your account

- **Read-only by default.** Drafting is a separate permission you choose on the consent screen.
- **Drafts, not changes.** With drafting allowed, Claude can only file proposals: bids, budgets, negative keywords, prices, listing text and images. Nothing reaches Amazon until you approve it in the AgentXray app. Claude's connection cannot approve.
- **Measured numbers only.** Every answer states where the number came from and what is missing. Gaps are reported, not estimated.
- **No buyer personal data.** Orders are read by day and SKU, without buyer details.

## Links

- Website: https://agentxray.ai
- Setup guide: https://agentxray.ai/connect/claude
- Privacy: https://agentxray.ai/privacy
- Support: info@avantaglobalgroup.com

MIT License. "Amazon", "Seller Central" and "Amazon Ads" are trademarks of Amazon.com, Inc. or its affiliates. AgentXray is an independent product and is not affiliated with or endorsed by Amazon.
