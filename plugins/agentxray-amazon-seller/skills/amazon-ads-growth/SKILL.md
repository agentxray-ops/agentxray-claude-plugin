---
name: amazon-ads-growth
description: Grow Amazon advertising that already pays — campaigns that sell under the seller's own break-even and run out of budget, Top of Search share and placement results, TACoS and how much each product's sales depend on ads, Amazon's suggested bid range against the break-even bid, Sponsored Brands and Sponsored Display results, the hours of the day ads sell, and a first campaign for a product that has none. Use when an Amazon seller asks how to scale their ads, where to put more budget, whether to raise bids, about TACoS, Top of Search, placements, dayparting, Sponsored Brands or Display, or wants to launch a new campaign.
---

# Amazon ads growth

More budget only helps where an ad-driven sale already pays. The test is the seller's own break-even: the ACoS at which a sale still covers Amazon's fees and product cost, measured from their settlements. Growth starts with the campaigns under that line that stop serving before the day ends, not with the campaign that spends the most.

## Steps

1. Call `get_ads_checkup`. Give the frame in one or two sentences: spend, ad sales and ACoS against the break-even. If `start_here` lists leaks, say what they cost and offer the waste audit before any raise: money added to a leaking account leaks faster.
2. Go to the money left on the table: campaigns that sell under the break-even line and run out of budget. Call the tool named in that item's `next` and name each campaign with its daily budget, how much of it was used and its ACoS against the break-even. Say that whether more budget would sell at the same rate is not measured.
3. Call `get_tacos`. Report TACoS beside ACoS, then the products whose sales depend most on ads and the ones that sell mostly without them. Organic sales here are derived, not reported by Amazon; say so.
4. Call `get_ads_placements`. Report Top of Search impression share per campaign and what each placement spent and sold. A campaign missing from the result has no report rows in the window; that is not zero share.
5. For a bid question, call `get_amazon_bid_recommendations` for the ad group. Amazon's range is what the auction costs now; the break-even bid is what the seller can afford. Report both, say which is which, and never average them.
6. If the seller is brand registered, call `get_sponsored_brands` and `get_sponsored_display`. Report new-to-brand orders, and say that Display sales include purchases after a view, so they do not compare one-to-one with Sponsored Products.
7. For a question about hours or days, call `get_ads_by_hour`. Name a quiet hour only when the result says there are enough orders to judge hours; otherwise say hours cannot be judged yet and suggest nothing by hour.
8. Change nothing on your own. If this connection has draft tools, ask the seller item by item and file only what they agree to: `draft_budget_change` for a campaign that runs out of budget, `draft_placement_modifier` with that placement's own clicks, orders, cost and sales, `draft_ad_schedule` for hours, `draft_add_keywords` for converting terms, and `draft_create_campaign` for a product with no campaign. A new budget is the seller's own number: ask for it, never choose it. A new campaign is created paused and spends nothing until the seller enables it. Then tell them to approve in AgentXray, and offer to set a follow-up so the result is read after 14 days. Without draft tools, say the changes can be made in AgentXray.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- When a draft comes back with a warning, read the warning to the seller word for word before they decide.
- A draft is a proposal. Never say a bid, budget, schedule or campaign was changed or created on Amazon.
- If a result says Amazon Ads is not connected, give the link it carries.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
