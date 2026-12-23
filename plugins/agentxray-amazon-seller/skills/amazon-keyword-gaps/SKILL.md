---
name: amazon-keyword-gaps
description: Find Amazon search terms and keywords a brand is missing — Brand Analytics terms where the product gets clicks but fewer orders than competitors, terms buyers use that the listing does not contain, how search terms moved week to week, and which competitors show up. Use when a brand-registered Amazon seller asks about keyword research on their own data, search query performance, ranking, organic search, or competitors.
---

# Amazon keyword and search-term gaps

Brand Analytics tells a brand-registered seller which searches lead to its products and where a competitor converts better on the same search. That separates a keyword problem from a detail-page problem.

## Steps

1. Call `list_my_marketplaces`, then `get_my_brands`. If the account is not brand-registered, say Brand Analytics is not available to it and offer the ad search-term view instead (`get_ads_search_terms`).
2. Call `get_brand_keyword_gaps`. Report first the terms with clicks but a lower conversion share than a competitor (a detail-page problem: price, reviews, images), then the terms buyers use that the listing text does not contain.
3. Call `get_search_query_performance` for the product the seller cares about, and `get_brand_search_terms` for how terms moved against last week.
4. Call `get_competitors` when the seller asks who they are up against.
5. If the seller wants the listing changed and drafting is allowed, propose it with `draft_listing_update`; new ad keywords with `draft_add_keywords`.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- Changes are drafts: nothing reaches Amazon until the seller approves it in the AgentXray app.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Setup guide: https://agentxray.ai/connect/claude. Then offer to run the question again once it is connected.
