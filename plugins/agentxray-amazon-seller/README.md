# AgentXray for Claude — Amazon Seller Central & Ads

AgentXray connects your Amazon Seller Central and Amazon Ads accounts to Claude, so you can ask about your store in plain language and get answers from your own data:

- "What did I actually make last month after Amazon fees and ads?"
- "Which search terms are wasting ad money?"
- "Why is this listing suppressed, and how do I fix it?"
- "When do I need to reorder this SKU?"

## What is in this plugin

- **The AgentXray remote server** (`.mcp.json`), the same server as the AgentXray connector in the Claude directory. Signing in uses Amazon's own authorization page; AgentXray never sees your Amazon password.
- **Six skills** that tell Claude how to answer common seller questions with that data:
  - `amazon-profit-check`: real profit after fees, ad spend and product cost
  - `amazon-ppc-waste`: ad spend that does not come back, priced against your break-even
  - `amazon-listing-fix`: suppressed, inactive or flagged listings and their fixes, plus an image review
  - `amazon-restock`: stock-out dates, reorder quantities, aging inventory and inbound shipments
  - `amazon-daily-brief`: how today went, in one paragraph
  - `amazon-seller-start`: what AgentXray can do on your account and how to connect it

## How it behaves

- **Read-only by default.** Drafting is a separate permission you choose on the consent screen.
- **Drafts, not changes.** With drafting allowed, Claude can only file proposals (bids, budgets, negatives, prices, listing text). Nothing reaches Amazon until you approve it in the AgentXray app, and the token Claude holds cannot approve.
- **Measured numbers only.** Every result says where the number came from and what is missing, instead of estimating.

## Requirements

An AgentXray account with Amazon Seller Central connected (Amazon Ads optional). New accounts get a 14-day trial. Setup guide: https://agentxray.ai/connect/claude

## Support

info@avantaglobalgroup.com · Privacy: https://agentxray.ai/privacy
