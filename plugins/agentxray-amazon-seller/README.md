# AgentXray for Claude — Amazon Seller Central & Ads

AgentXray connects your Amazon Seller Central and Amazon Ads accounts to Claude, so you can ask about your store in plain language and get answers from your own data:

- "What did I actually make last month after Amazon fees and ads?"
- "Which search terms are wasting ad money?"
- "Why is this listing suppressed, and how do I fix it?"
- "When do I need to reorder this SKU?"

## What is in this plugin

- **The AgentXray server**, the same one as the AgentXray connector in the Claude directory. You authorize Amazon on Amazon's own page.
- **Nineteen skills** that tell Claude how to answer common seller questions with that data:
  - `amazon-profit-check`: real profit after fees, ad spend and product cost
  - `amazon-ppc-waste`: ad spend that does not come back, priced against your break-even
  - `amazon-store-checkup`: where to start in a store of any size, the leaks ranked by measured money, then what is left on the table, what changed and housekeeping
  - `amazon-ads-growth`: where more budget or a higher bid would pay, Top of Search, TACoS, Sponsored Brands and Display, hours, a first campaign
  - `amazon-cash-payout`: payout balance, the next payouts, cash for the next stock order, all stores in one total, tax lines
  - `amazon-listing-fix`: suppressed, inactive or flagged listings and their fixes, plus an image review
  - `amazon-restock`: stock-out dates, reorder quantities, aging inventory and inbound shipments
  - `amazon-daily-brief`: how today went, in one paragraph
  - `amazon-account-health`: Amazon's own rating, open problems and what Amazon asks you to fix, by due date
  - `amazon-buy-box-price`: who holds the Buy Box, the price that wins it, and whether you can afford it
  - `amazon-promotions`: coupons and deals running or scheduled, and whether a past one made money
  - `amazon-keyword-gaps`: Brand Analytics terms you are missing or converting worse on than competitors
  - `amazon-returns`: return rate, reasons and what refunds cost
  - `amazon-change-results`: whether a price, bid or listing change worked, judged after 14 days
  - `amazon-sales-drop`: why a product's sales fell, by comparing visitors, conversion, Buy Box, stock, listing and ads day by day
  - `amazon-competitors`: watched competitors' price, stock and weak moments, next to your own rank
  - `amazon-fba-shipments`: inbound shipments, units sent against received, and whether stock arrives in time
  - `amazon-review-requests`: Amazon's own Request a Review, what was sent and which orders can still be asked
  - `amazon-seller-start`: what AgentXray can do on your account and how to connect it

## How it behaves

- **Read-only by default.** Drafting is a separate permission you choose on the consent screen.
- **Drafts, not changes.** With drafting allowed, Claude can only file proposals (bids, budgets, negatives, prices, listing text). Nothing reaches Amazon until you approve it in the AgentXray app, and Claude's connection cannot approve.
- **Measured numbers only.** Every result says where the number came from and what is missing, instead of estimating.

## Requirements

An AgentXray account with Amazon Seller Central connected (Amazon Ads optional). New accounts get a 14-day trial. The setup guide is on the AgentXray website.

## Support

info@avantaglobalgroup.com · The privacy policy is on the AgentXray website.
