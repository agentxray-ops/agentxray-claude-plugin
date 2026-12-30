---
name: amazon-ppc-waste
description: Audit Amazon Sponsored Products, Brands and Display advertising for wasted spend — where to start in an account of any size, campaigns, keywords and search terms with clicks but no orders, campaigns and ad groups that lose money after fees, ACoS and TACoS against the seller's own break-even, and what earlier ad changes did. Use when an Amazon seller asks about PPC, ad waste, ACoS, TACoS, negative keywords, bids, budgets, which campaigns to cut, how their ads are doing or what to look at first.
---

# Amazon PPC waste audit

ACoS alone does not say whether an ad pays. The test is the seller's own break-even: the ACoS at which an ad-driven sale still covers Amazon's fees and product cost. AgentXray measures that from the seller's settlements.

An account can hold thousands of campaigns, so do not page through them looking for the problem. The check-up has already read every campaign and every target and says where the money is.

## Steps

1. Call `get_ads_checkup`. Give the frame in one or two sentences: spend, ad sales and ACoS against the break-even, and how that moved against the previous period.
2. Take the leaks in the order of `start_here`, largest first. For each one say the count and the money, then call the tool named in its `next` and report what that lists. Say a clean item in a few words; do not skip it silently.
3. For targets that spend with no order, `next` is `get_ads_recommendations`: it returns a ready pause for each target past the store's own evidence bar, and groups the rest by campaign. Never judge one of the rest alone: a keyword with a handful of clicks has not had the chance to sell.
4. Call `get_ads_search_term_verdicts`. Report the wasted search terms and what they cost together, then the converting terms worth targeting exactly.
5. Then the growth side: campaigns that sell under the break-even line and run out of budget. Say that whether more budget would sell at the same rate is not measured.
6. Say what the check-up reports about ad changes already applied: how many worked, how many made it worse and how many are still being measured. Name the ones that made it worse before proposing anything new. When an item carries `was`, say how its count moved since the last check-up.
7. Call `get_ads_recommendations` for the remaining changes and present them in order, each with its evidence and its risks word for word. For a closer look at one area, `get_ad_group_profit` and `get_ads_by_product` name the ad groups and products whose net contribution is negative.
8. Change nothing on your own. Each open item names in `do` the draft that fits it. If this connection has draft tools, ask the seller item by item and file only the drafts they agree to; then tell them to approve in AgentXray, and offer to set a follow-up for the date the item gives so the result is read. Without draft tools, say the changes can be made in AgentXray.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- A draft is a proposal. Never say a bid, budget or keyword was changed on Amazon.
- If a result says Amazon Ads is not connected, give the link it carries.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
