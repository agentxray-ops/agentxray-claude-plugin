---
name: amazon-competitors
description: Track the competitors of an Amazon seller's products — each watched competitor ASIN's Buy Box price, offer count, availability, rating and review count, recent weakness (out of stock, lost Buy Box, price jump), the seller's own Best Seller Rank next to it, and whether ads on competitor product pages pay. Use when an Amazon seller asks what their competitors are doing, whether a competitor is out of stock or changed price, who is taking their rank, or which competitor ASINs to target with ads.
---

# Amazon competitor watch

A competitor matters at the moment it is weak: out of stock, off the Buy Box, or suddenly more expensive. That is when the seller's own listing and ads can take its buyers. AgentXray reads the competitors it watches for this seller; it does not research the whole market.

## Steps

1. Call `list_my_marketplaces`, then `get_competitors`. For each watched competitor report its latest price, offer count, availability, rating and review count where read, and every weakness event of the last 30 days with its date.
2. Call `get_bsr_history` for the seller's own products. Say which are rising, steady or dropping, and set a sharp drop next to any competitor event from the same days. Lower rank is better.
3. Call `get_product_target_performance`. Name the competitor ASINs the seller already advertises on, with clicks, orders, spend and the measured break-even cost per click against the bid. Point out a targeted competitor that is weak right now.
4. If the seller asks about matching a competitor's price, call `get_price_to_win` once without a product so it covers every listing, and report the price next to the seller's own contribution per unit at that price.
5. Close with the one competitor worth acting on now and why. If this connection has draft tools and the seller agrees, file the proposal with `draft_add_product_targets` and tell them to approve it in AgentXray.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- Only watched competitors are covered. If the list is empty or misses a rival the seller names, say so; do not describe a competitor from general knowledge.
- A product target with no impressions can mean Amazon does not find the two products related. Say that before suggesting a higher bid.
- A draft is a proposal. Never say a target or a price was changed on Amazon.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
