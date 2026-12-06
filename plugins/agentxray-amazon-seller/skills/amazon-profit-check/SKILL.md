---
name: amazon-profit-check
description: Work out what an Amazon seller actually made — net profit after Amazon referral and FBA fees, refunds, ad spend and product cost — for the whole account or per SKU, from their own settlement reports. Use when an Amazon seller asks how much they really earned or made, whether they are profitable, their margin, which products lose money, or why the payout is lower than sales.
---

# Amazon profit check

Sales minus "estimated fees" is not profit. Amazon's settlement reports show what Amazon actually charged, and ad spend is billed separately from them. Product cost is known only by the seller. A trustworthy profit number combines all three, and says plainly which pieces are missing.

## Steps

1. Call `get_profit_summary` for the period the seller asked about (default 30 days).
2. Call `get_profit_by_sku` for the same period to rank products by net profit.
3. Call `get_ads_overview` for the same period. Ad spend is a separate ledger: show profit **before** and **after** ads, labelled as such, unless the result says ads are already included.
4. Call `get_my_product_costs`. A SKU that sold units but has no saved cost has its profit overstated — name those SKUs and offer to save the cost (`save_product_cost`) if the seller tells you the figure.
5. Close with what the seller should act on: the products that lose money once ads are counted, and the costs still missing.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- Keep currencies apart; never add amounts from two marketplaces in different currencies.
- If a result says no Amazon account is connected, give the connect link it carries first.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Setup guide: https://agentxray.ai/connect/claude. Then offer to run the question again once it is connected.
