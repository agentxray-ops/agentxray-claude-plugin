---
name: amazon-returns
description: Analyse Amazon customer returns and refunds — return rate per product, the most returned products, the reasons Amazon recorded and what customers wrote, what buyers complain about in reviews, and what returns cost in profit. Use when an Amazon seller asks how many returns they have, why customers are returning a product, which product has the most returns, what buyers complain about, or how refunds affect their profit.
---

# Amazon returns

A return rate means little without the same window of sales next to it, and the reasons customers give usually point at the listing or the product, not at Amazon.

## Steps

1. Call `list_my_marketplaces`, then `get_returns`. Report units returned against units sold in the same window, the most returned products, and the recorded reasons with customers' own comments.
2. Call `get_profit_by_sku` for the most returned products and say what refunds took out of their profit.
3. Where the reasons point at the listing (wrong size, not as described), call `get_listing_fix_plan` or `get_listing_images` for that product and name the likely cause.
4. For the most returned product, call `get_review_topics` and set what buyers complain about in reviews beside the return reasons. Amazon serves review topics for brand-registered sellers in some countries only; when the tool says it is not available, say so and move on.
5. Close with the one product where fixing the cause is worth the most.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- Changes are drafts: nothing reaches Amazon until the seller approves it in the AgentXray app.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
