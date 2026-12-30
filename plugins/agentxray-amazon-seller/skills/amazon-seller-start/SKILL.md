---
name: amazon-seller-start
description: Get an Amazon seller started with AgentXray in Claude — what it can do on their account, what is connected and what is not, good first questions, and what only Seller Central can do. Use when an Amazon seller asks what AgentXray can do, how to connect their Amazon Seller Central or Amazon Ads account to Claude, or where to start.
---

# Getting started with AgentXray

## Steps

1. Call `what_can_you_do` and read its `narrative` field word for word.
2. If it names something to connect (Seller Central or Amazon Ads), give that link before anything else. Connecting goes through Amazon's own authorization page.
3. Offer to run one of its `first_questions`. When the seller has no question of their own and asks where to start, call `get_store_checkup` and begin with what `start_here` lists.
4. At the start of a later conversation, call `recall`, `get_follow_ups` and `get_my_changes`, so you know the seller's saved goals and rules, what is due, and which drafts are waiting for approval or still being measured.
5. When the seller wants to come back to something on a date, or when a product's stock drops below a number, and this connection can save, set it with `schedule_follow_up`.

## What to tell a seller who asks how it works

- It reads the seller's own Amazon data; it does not estimate.
- Drafting is optional. Drafts go to the seller's approval queue in AgentXray, and nothing reaches Amazon until they approve it there.
- Some actions exist only in Seller Central (promotions, Seller Support cases, booking a shipment's carrier). When a tool says so, tell the seller where to do it.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
