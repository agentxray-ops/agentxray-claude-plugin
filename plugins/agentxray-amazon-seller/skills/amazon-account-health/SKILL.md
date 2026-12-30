---
name: amazon-account-health
description: Check an Amazon seller account's health — Amazon's Account Health rating and status, policy and performance problems with the products they touch, what Amazon itself is asking the seller to do, with due dates, and the Seller Support cases the seller is tracking. Use when an Amazon seller asks whether their account is healthy or at risk of suspension, about policy violations or warnings, what Amazon wants them to fix, or what happened to a case or a reimbursement claim.
---

# Amazon account health

An account rarely gets suspended without warning. The warnings are spread over Account Health, performance notifications and Amazon's own to-do list, and the ones with a deadline matter most.

## Steps

1. Call `list_my_marketplaces`, then `get_account_health`. Report Amazon's own rating and status first, then each open problem with the products it touches and the next step.
2. Call `get_amazon_action_items` and list what Amazon is asking for, soonest due date first, with Amazon's own impact estimate when it gives one and where in Seller Central each is resolved.
3. Call `get_listing_issues` and name any listing that is blocked from selling.
4. Call `get_cases` for the Seller Support cases the seller is tracking. Say which have gone seven days without a reply, where it is the seller's turn, and where Amazon paid less than was asked. Amazon has no way to read a case itself: its status is what the seller saved, and the amount paid is from Amazon's reimbursement report.
5. Close with the one or two items to do today. Say plainly that appeals and Seller Support cases are opened in Seller Central, not here. If this connection can save and the seller says they opened a case or what happened to one, record it with `save_case`; never invent a case number or an amount.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- Changes are drafts: nothing reaches Amazon until the seller approves it in the AgentXray app.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
