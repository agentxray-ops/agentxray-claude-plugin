---
name: amazon-restock
description: Plan Amazon FBA restocking — days of cover, stock-out dates, how many units to reorder and when, inbound shipments on the way, orders placed with suppliers and whether one is late, and aging inventory heading for long-term storage fees. Use when an Amazon seller asks when to reorder, how much to send to FBA, whether they will run out of stock, where a shipment is, what they have on order from a supplier, or which inventory is getting old.
---

# Amazon restock plan

A reorder date depends on three measured things: how fast the product sells, what is already on the way, and the supplier's lead time. Guessing any of them is how sellers run out before a peak season or pay storage on stock that will not sell.

## Steps

1. Call `list_my_marketplaces`, then `get_reorder_plan`. Report, per SKU, the days of cover, the expected stock-out date and the suggested reorder quantity and date, with the sales speed each is based on.
2. Call `get_inbound_shipments` and say what is on the way and when it is expected. Amazon gives no arrival date, so these dates are estimates; say what each estimate is based on.
3. Call `get_suppliers` and say what is on order from suppliers, when each order is expected and whether any is overdue. For one product it also writes the purchase order text for the seller to send themselves.
4. Call `get_inventory_age` and list stock heading for long-term storage, oldest first.
5. Close with the decisions due soonest: what to reorder, what to slow down, and what to discount or remove.
6. If this connection can save, keep what the seller tells you: `save_supplier` for who they buy a product from, the lead time and the minimum order, and `save_supplier_order` when they say they placed an order, it arrived or it is delayed. For stock the seller ships themselves, `draft_stock_quantity` drafts the units for sale; FBA stock changes only when Amazon receives a shipment.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- If the seller has not saved a supplier lead time, ask for it rather than assuming one. Save their own words and numbers; never invent a lead time, a price or a date.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
