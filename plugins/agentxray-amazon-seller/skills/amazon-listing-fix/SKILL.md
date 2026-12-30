---
name: amazon-listing-fix
description: Find and fix problems on Amazon listings — suppressed, inactive or search-suppressed listings, missing attributes, policy and compliance flags, image issues — ranked by the sales at risk, with a fix checked against Amazon's product-type rules; also A+ content status and drafts, and variation families. Use when an Amazon seller asks why a listing is suppressed, inactive or not showing, what is wrong with their listings, how to improve their product images, which products have no A+ content, or how to combine sizes or colours into one listing.
---

# Amazon listing fix

Amazon reports listing issues by code, spread over many pages of Seller Central. The useful order is by money: fix first what blocks the products that sell.

## Steps

1. Call `get_listing_issues` to see every issue Amazon reports, ranked by sales at risk.
2. For the listing the seller cares about (or the top one), call `get_listing_fix_plan`. Explain each fix in plain words: which field, what value, and why Amazon wants it.
3. If the question is about images, call `get_listing_images` and look at each picture. Report sizes, empty slots and anything Amazon flagged, then which of these jobs the images do: main image, what's in the box, the key difference, infographic, lifestyle, and an image answering the usual objection.
4. If this connection has draft tools and the seller agrees, file the fix as a draft (`draft_listing_fixes`, `draft_listing_update` or `draft_image_swap`) and tell them to approve it in AgentXray. Never invent an image URL.
5. For brand content, call `get_aplus_status`: it lists each A+ document with its status and the products that have none. `draft_aplus_content` drafts text modules for a product; a product shows one A+ document, so new content replaces what is there once Amazon approves it. Say that before drafting, and write only facts the listing already states.
6. To put listings the seller already has on one page with a size or colour picker, or to add one to a family, use `draft_variation_family`.

## Reporting rules

- When a result has a `narrative` field, read it as the answer and do not recompute its numbers.
- State each number's `basis`, repeat the `gaps`, and never estimate.
- Text or graphics on a main image can get a listing suppressed; say so when relevant.
- Some fixes exist only in Seller Central (for example, appeals). When a tool says so, tell the seller where to do it and never say it was done.

## If AgentXray is not connected yet

If the AgentXray tools are not available, or a tool says sign-in is needed or no Amazon account is connected, do not answer from general knowledge as if it were the seller's data. Tell the seller, in one or two sentences, that this needs their own Amazon numbers, and how to get them: connect AgentXray in Claude (the Connect button on the AgentXray connector), sign in or start the 14-day trial, and authorize Amazon on Amazon's own page. Then offer to run the question again once it is connected.
