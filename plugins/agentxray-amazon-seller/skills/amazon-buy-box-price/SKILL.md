---
name: amazon-buy-box-price
description: Explain Amazon Buy Box and pricing — which products are losing the Buy Box and to whom, the price that would win it, how many other sellers are on a listing, and what a price change would do to profit per unit. Use when an Amazon seller asks why they lost the Buy Box, what price to set, who else sells their product, whether to match a competitor, or whether they can afford a lower price.
---

# Amazon Buy Box and price

Winning the Buy Box at a price that loses money is not a win. The useful answer puts the winning price next to the seller's own break-even.

## Steps

1. Call `list_my_marketplaces`, then `get_buybox_status`. Report the win rate, the products losing the Buy Box now, the price gap, and who holds it.
2. Call `get_price_to_win` for those products: the price at or below which the offer can expect to win, and the reference prices Amazon keeps.
3. Call `get_profit_by_sku` and compare each winning price with what the seller keeps per unit after Amazon's fees and product cost. Say which products can afford the price and which cannot.
4. If the seller wants a change and drafting is allowed, propose it with `draft_price_change` and say it waits for their approval.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- Changes are drafts: nothing reaches Amazon until the seller approves it in the AgentXray app.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Setup guide: https://agentxray.ai/connect/claude. Then offer to run the question again once it is connected.
