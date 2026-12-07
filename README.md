# RICKZ Laptops & Gadgets — Free Preview Site

Free preview website built for **RICKZ Laptops & Gadgets** (Prosperidad, Tandag, and Cantilan, Mindanao, Philippines) — TechBazaar-style storefront with real products, prices, branch photos, and customer reviews from their Facebook page.

> **Status: PREVIEW ONLY — not yet approved by RICKZ.** Prices, stock, and branch details are from RICKZ's Facebook posts (Tandag on-hand list, Dec 7, 2026) and have not been confirmed by RICKZ. Do not treat this as RICKZ's official website until they approve it.

## What's in here

- `index.html` — the whole site in one self-contained file (all 32 images inlined, 8.8 MB). No build step.
- TechBazaar-style layout: search, sidebar categories, hero, Flash Sale with countdown, Trending / Recommended, My Inquiry (orders via Messenger, no online checkout).
- 20 real products with Tandag prices, downpayment / monthly terms, and real RICKZ slide photos for 17 of 20.
- 3 branches with real storefront photos: Prosperidad Main, Tandag, Cantilan.
- 20 real Facebook reviews in a carousel (Emerson Pastera's is his actual review screenshot; the other 19 are Facebook-style cards linking to the original review posts).
- PHILGEPS section, repair booking form, installment via Home Credit / Skyro / Salmon.

## Deploy

Static site — no server, no build. Deploy the repo root to Vercel (free tier) or any static host; `index.html` is the entry point.

## Notes / open items

- Review cards: only Emerson Pastera's is a real screenshot image. The other 19 are text cards with initials avatars + "View on Facebook" links, because Facebook provides no downloadable screenshot file. To make them real screenshots, screenshot each review and replace the card.
- 3 products still use generic images (Dell Latitude 5310, Lenovo ThinkPad L15, Lenovo ThinkPad L13) — no exact-matching RICKZ slide photo found. The carousel's same-price slides are different models (ThinkPad L490, HP EliteBook 840 G7), so they were not substituted.
- Cantilan branch: plain card only (name + address). No phone number or opening date confirmed; no Opening Soon / Piso Sale text on the site.
