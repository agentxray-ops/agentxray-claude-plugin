---
name: amazon-fba-shipments
description: Follow an Amazon seller's FBA inbound shipments — which shipments are on the way, units sent against units Amazon has received, status and destination warehouse, closed shipments that came up short, units Amazon has not reconciled, and whether the stock arrives before the shelf runs empty. Use when an Amazon seller asks where their shipment is, whether Amazon received their stock, if units are missing from a shipment, what a stock-out cost, or wants to plan the next FBA shipment.
---

# Amazon FBA shipments

Amazon does not give an arrival date for an inbound shipment. What can be measured is units sent against units received, and how many days of stock are left while the shipment travels.

## Steps

1. Call `list_my_marketplaces`, then `get_inbound_shipments`. For every open shipment report status, destination warehouse, units sent and units received. List closed shipments where Amazon received fewer units than were sent.
2. Call `get_reorder_plan` for the products in those shipments. Say how many days of stock each has left, and whether that is longer or shorter than the shipment still needs. Any arrival date is an estimate: name where it comes from.
3. If units are missing, call `get_inventory_reconciliation`. Report the units Amazon itself marks as unreconciled, with the reference id, date, warehouse and reason for each. These are units, not money.
4. If a product already ran out, call `get_stock_history` for it and report the days out of stock and the lost sales. Lost sales are an estimate: say so.
5. If the seller wants the next shipment and this connection has draft tools, ask for the ship-from address and the carton dimensions, then file `draft_shipment_plan`. Tell them to approve it in AgentXray and to finish packing, placement and carrier in Seller Central.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate a missing number.
- Never invent an address, a carton size or an arrival date.
- A reimbursement claim for missing units is opened by the seller in Seller Central. Give them the reference ids; never say a case was opened.
- Outside the marketplaces where the seller's storage limit is on file, say the limit is unknown instead of saying a plan fits.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
