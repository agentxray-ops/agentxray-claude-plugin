---
name: amazon-change-results
description: Check whether changes an Amazon seller made actually worked — bid, budget, negative keyword, price and listing changes applied through AgentXray, each judged by net contribution after 14 days, and which kinds of change have worked on this account. Use when an Amazon seller asks whether a price change, title change or bid change worked, what is still being measured, or what to try next.
---

# Did my changes work

A change is judged by what the seller kept afterwards, not by ACoS or by sales alone, and an honest verdict is often that it is too early or too small to tell.

## Steps

1. Call `get_my_changes`. Report what was applied and when, what is waiting for the seller's approval, and what is still being measured.
2. Call `did_my_changes_work` for the changes whose window has matured, and give each verdict as it stands, including inconclusive ones with the reason.
3. Call `get_change_scorecard` and say which kinds of change have moved net contribution up on this account and which have not.
4. Suggest the next change only from what the scorecard supports, and say a change can be reverted from the AgentXray app.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- Changes are drafts: nothing reaches Amazon until the seller approves it in the AgentXray app.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Setup guide: https://agentxray.ai/connect/claude. Then offer to run the question again once it is connected.
