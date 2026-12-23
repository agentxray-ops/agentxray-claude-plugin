---
name: amazon-promotions
description: Review Amazon coupons, deals, price discounts and multi-buy promotions — what is running, what is scheduled, when each ends, and whether a past promotion actually made money compared with the days before and after it. Use when an Amazon seller asks about coupons, Lightning Deals, Best Deals, Prime Day or Black Friday deals, whether a promotion was worth it, or which discount to run next.
---

# Amazon promotions

A promotion that raises units can still lower profit per day. The test is the same products, the same number of days before, during and after, at the price buyers actually paid.

## Steps

1. Call `list_my_marketplaces`, then `get_promotions`. Report what is running and when it ends, what is scheduled, and what ended in the last 30 days, with the discount, the budget and the products covered.
2. For a finished promotion, call `get_promotion_results` and report units per day, average price, conversion and profit per day before, during and after. Judge by profit per day, not by units.
3. Call `get_traffic_and_conversion` when the seller asks why a promotion did or did not move sales.
4. Say plainly that promotions are created and changed in Seller Central; AgentXray reads and judges them.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- Changes are drafts: nothing reaches Amazon until the seller approves it in the AgentXray app.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Setup guide: https://agentxray.ai/connect/claude. Then offer to run the question again once it is connected.
