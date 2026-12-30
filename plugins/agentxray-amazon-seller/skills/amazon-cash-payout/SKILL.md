---
name: amazon-cash-payout
description: Explain an Amazon seller's cash — the payout balance and why it moved, what Amazon deducted, when the next payouts are expected and how much, whether there is money for the next stock order, the whole business across every store in one currency, and the tax lines Amazon reported for the accountant. Use when an Amazon seller asks when they get paid, why a payout is lower than their sales, why the balance is negative, about cash flow, whether they can afford to reorder, their total across all marketplaces, or VAT, GST or sales tax numbers.
---

# Amazon cash and payouts

Profit and cash are different questions. A store can be profitable and still short of money the week a stock order is due, because Amazon pays on its own calendar and holds part of the balance. These answers come from Amazon's settlement lines and the seller's own saved costs, not from an estimate of fees.

## Steps

1. Call `list_my_marketplaces`, then `get_payout_balance`. Report what the current settlement started from, what is released and what is held now, then the last settlements by bucket. Name each advertising invoice, debt adjustment and carried balance with its posting date. When the seller asks why a payout is lower than sales, say what stood between the two: fees, refunds, advertising billed and money Amazon is holding.
2. Call `get_cash_forecast`. Report week by week when Amazon is expected to pay and the low, expected and high amount, against what has to be paid: stock orders that are due and the monthly costs the seller saved. The range is measured from this account's own last payouts; say so. For a running balance the tool needs the seller's bank balance today: ask for it, never assume it.
3. When the seller has more than one store, or asks about the whole business, call `get_business_total`. Report each store in its own currency, then the one converted total with the date of the exchange rates it used. Ad spend is per currency, not per store, because Amazon bills it to the account.
4. For a tax or accountant question, call `get_tax_report`. Report, per store and month, the tax lines Amazon listed: tax on sales, tax Amazon remitted itself, tax Amazon charged on its fees and tax deducted at source. It counts only what Amazon lists as its own line. Where a price includes tax and Amazon reports one sale line, there is no tax line to report: say that, and do not work the tax out yourself.
5. Close with the dated decisions: the week cash runs tight, the stock order that falls in it, and what could move.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- A forecast is a range, not a promise. Give the low and the high with the expected amount.
- Never add amounts in different currencies yourself; use the converted total the tool gives.
- These are the numbers Amazon reported, not tax or accounting advice. Say so when the seller is about to file something.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
