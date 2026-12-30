---
name: amazon-store-checkup
description: Audit an Amazon store from end to end, outside advertising — where to start in a store of any size, products that lose money, listings that cannot be bought or are hidden from search, a lost Buy Box, products that must be reordered now, shipment units to claim, stock Amazon lost and did not reimburse, review requests not sent, stock that does not sell, products that stopped selling, and housekeeping such as missing product costs, account health problems and Amazon's deadlines. Use when an Amazon seller asks how their store is doing, for a store audit or health check, what to fix first, where they are losing money, or what they are missing.
---

# Amazon store check-up

A store has a dozen reports and no order to open them in, so the loudest problem gets the attention and the expensive one waits. The check-up has already read the store's reports together and says where the money is.

It covers the store outside advertising. For the ad account, `get_ads_checkup` does the same job.

## Steps

1. Call `get_store_checkup`. Give the frame in one or two sentences: sales, net profit and margin, and how they moved against the previous period. If the frame says profit rests on missing or placeholder product costs, say that before anything else.
2. Take the leaks in the order of `start_here`: the ones with measured money first, largest first, then the ones that are only counted. For each one say the count, and the money when it has one, then call the tool named in its `next` and report what that lists.
3. Then the money left on the table: review requests not sent, stock that does not sell, ageing stock, pages that get visits and no order. Same way: the count, then `next`.
4. Then what changed against the previous period: products that stopped selling, are falling, or are rising. These are units, not money. For one product, `get_sku_trend` shows what moved first; a product that is rising needs its stock checked.
5. Housekeeping in a few lines, open items only. Product costs that are missing come first, because every profit figure rests on them.
6. Say what the check-up reports about drafts waiting for approval and about changes already applied: how many worked, how many made it worse and how many are still being measured. Name the ones that made it worse before proposing anything new. When an item carries `was`, say how its count moved since the last check-up.
7. Say a clean item in a few words; do not skip it silently. A tool listed in `not_read` could not be read this time: say that it was not looked at, never that it is clean.
8. Change nothing on your own. Each open item names in `do` what fits it. If this connection has draft tools, ask the seller item by item and file only the drafts they agree to; then tell them to approve in AgentXray, and offer to set a follow-up so the result is read. When `do` points to Seller Central (a claim, a case, a promotion), tell the seller where to do it and never say it was done.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- A count is what the tool in `next` lists. Do not add counts from two items together: one product can be in both.
- A draft is a proposal. Never say a price, listing or shipment was changed on Amazon.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
