---
name: amazon-review-requests
description: Manage Amazon's own Request a Review for a seller's orders — how many review requests were sent, which recent orders can still be asked, why some requests did not go out, and a draft that asks the eligible buyers through Amazon. Use when an Amazon seller asks how to get more reviews, whether their buyers received review requests, how many orders they can still ask, or wants to request reviews for recent orders.
---

# Amazon review requests

The one way to ask a buyer for a review inside Amazon's rules is Amazon's own Request a Review: Amazon emails the buyer once, in its own wording, for an order delivered within a set window. Most sellers leave it unused on most orders.

## Steps

1. Call `list_my_marketplaces`, then `get_review_requests`. Report how many requests were sent in the last 30 days and in total, how many orders can still be asked, why requests did not go out, and whether automatic sending is on.
2. Call `get_profit_by_sku` for the same window and name the products that sell most. Say which of them the askable orders belong to, so the seller sees where new reviews would land.
3. If this connection has draft tools and the seller wants to ask, call `draft_review_requests`. One draft covers at most 30 orders; when more are eligible, say so and offer the next draft after this one is approved.
4. Tell the seller to approve the draft in AgentXray. Until they do, no buyer is contacted.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- A sent request cannot be withdrawn. Say this before filing the draft.
- Never promise a number of reviews, a rating, or that a buyer will answer.
- Never suggest contacting buyers another way, offering anything in exchange for a review, or asking only satisfied buyers. Amazon forbids all three.
- AgentXray holds no buyer names or addresses, so never present any.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
