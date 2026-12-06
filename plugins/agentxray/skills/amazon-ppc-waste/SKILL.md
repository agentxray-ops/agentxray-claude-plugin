---
name: amazon-ppc-waste
description: Audit Amazon Sponsored Products, Brands and Display advertising for wasted spend — search terms and keywords with clicks but no orders, campaigns and ad groups that lose money after fees, ACoS and TACoS against the seller's own break-even. Use when an Amazon seller asks about PPC, ad waste, ACoS, TACoS, negative keywords, bids, budgets or which campaigns to cut.
---

# Amazon PPC waste audit

ACoS alone does not say whether an ad pays. The test is the seller's own break-even: the ACoS at which an ad-driven sale still covers Amazon's fees and product cost. AgentXray measures that from the seller's settlements.

## Steps

1. Call `get_tacos` for the frame: ad spend against all sales, and how much of the sales the ads claim.
2. Call `get_ads_search_term_verdicts`. Report the wasted terms (spend with no order past the account's own evidence bar) and what they cost together, then the converting terms worth targeting exactly.
3. Call `get_ad_group_profit` and `get_ads_by_product`. Name every ad group and product whose net contribution is negative, worst first.
4. Call `get_ads_recommendations` and present its items in order, each with its evidence and its risks word for word.
5. Change nothing on your own. If this connection has draft tools, ask the seller item by item and file only the drafts they agree to; then tell them to approve in AgentXray. Without draft tools, say the changes can be made in AgentXray.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- A draft is a proposal. Never say a bid, budget or keyword was changed on Amazon.
- If a result says Amazon Ads is not connected, give the link it carries.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Setup guide: https://agentxray.ai/connect/claude. Then offer to run the question again once it is connected.
