---
name: amazon-sales-drop
description: Find out why an Amazon product's sales dropped — units per day against sessions, conversion, Buy Box share, price paid, Best Seller Rank, stock-outs, listing problems and ad spend, each on its own day, to name what changed first. Use when an Amazon seller asks why sales are down, why a product stopped selling, why orders or traffic fell this week, why their rank is falling, or what happened to a product on a given day.
---

# Why did Amazon sales drop

Sales fall for a short list of reasons: fewer visitors, the same visitors buying less, the offer not winning the Buy Box, no stock, a broken listing, or ads that stopped. Each leaves a different mark in the daily numbers, and the one that moved first is the cause to check.

## Steps

1. Call `list_my_marketplaces`, then `get_orders` to confirm the drop and the day it began. If the seller did not name a product, find the product that lost the most.
2. Call `get_sku_trend` for that product. Compare the days before and after: units, sessions, conversion, Buy Box share and the price buyers paid. Say which of them changed first.
3. Follow the one that changed:
   - Sessions fell: call `get_bsr_history` for the rank, and `get_ads_daily_series` to see whether ad spend stopped or shrank on the same days.
   - Conversion fell with sessions steady: call `get_traffic_and_conversion`, then `get_listing_issues` for errors Amazon reported on the listing.
   - Buy Box share fell: call `get_buybox_status` and name who holds it and at what price.
   - Units stopped entirely: call `get_stock_history` for stock-out days.
4. Answer in one sentence that names the cause and the day, then the numbers behind it. If two things changed on the same day, say both and do not pick one.
5. Offer the next step that fits the cause, and take it only if the seller says yes.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- A day with no report is unreported, not zero. Do not build a drop out of missing days.
- The last one or two days of ad sales always look low, because Amazon attributes a sale up to two days after the click. Do not call that a drop.
- If the numbers do not show a cause, say that. Do not offer seasonality or the algorithm as an explanation without a measurement.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
