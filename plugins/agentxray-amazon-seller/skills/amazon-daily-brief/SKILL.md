---
name: amazon-daily-brief
description: Give an Amazon seller a short spoken summary of today — orders and sales so far, what Amazon has posted, today's ad spend by the hour, and anything that needs their attention. Use when an Amazon seller asks how today is going, for a daily summary or morning brief, or how their ads are doing today.
---

# Amazon daily brief

## Steps

1. Call `daily_brief`. Read its `narrative` field as the answer, word for word, and stop there. If it asks which store, ask the seller and call it again with that marketplace.
2. If the seller asks about today's advertising in more detail, call `get_ads_today` and read its narrative. Hours with no record are hours the ads did not run; do not report them as zero sales.
3. If the seller wants more, offer one next question rather than adding numbers of your own.

## Reporting rules

- Do not add a table, a SKU list or any number that is not already in the narrative.
- If a result says no Amazon account is connected, give the connect link it carries first.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Setup guide: https://agentxray.ai/connect/claude. Then offer to run the question again once it is connected.
