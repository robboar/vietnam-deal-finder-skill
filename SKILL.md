---
name: vietnam-deal-finder
description: "Identifies best deals, lower-priced alternatives, and applicable discount codes for products in Vietnam only. Use when the user requests deals, price comparisons, cheaper options, vouchers, or mã giảm giá on Vietnamese sites."
type: workflow
lifecycle: active
---

# Vietnam Deal Finder — Best Deals, Alternatives & Coupons

Finds the most advantageous deals for any product request, restricted to Vietnam. Compares prices across major local marketplaces, locates lower-priced similar alternatives, and searches for current discount codes/vouchers. Currency is always AUD (convert from VND using a current approximate rate and note the rate used). Prefer Hanoi / Thường Tín area when local pickup or delivery speed matters.

## Core Workflow

1. **Parse the request**
   - Extract product name, key specs, budget (if any), preferred condition (new/used), and urgency.
   - Default location bias: Hanoi / Northern Vietnam if shipping or pickup is relevant. User is in Thường Tín, Hanoi.
   - If critical details are missing and would change results significantly, ask one clarifying question. Otherwise proceed.

2. **Parallel search across Vietnamese platforms**
   Run web searches (and browser when pages are dynamic) for these sites in parallel:
   - Shopee.vn (primary — highest volume)
   - TikTok Shop Vietnam
   - Lazada.vn
   - Tiki.vn
   - Chợ Tốt (chotot.com) for second-hand / local
   - Facebook Marketplace Vietnam (Hanoi / national)
   - Official brand sites or big retailers (FPT Shop, Thế Giới Di Động, etc.) when relevant

   Useful search patterns:
   - `site:shopee.vn PRODUCT`
   - `site:lazada.vn PRODUCT`
   - `PRODUCT giá rẻ Vietnam` or `PRODUCT mã giảm giá`
   - `PRODUCT Shopee OR Lazada OR Tiki`

3. **Extract and normalize offers**
   For each strong listing capture:
   - Title + key specs
   - Price (AUD, with VND original noted if useful)
   - Shipping cost / free-ship status
   - Seller rating / sold count
   - Condition
   - Location / delivery estimate
   - Direct link
   - Any visible voucher or flash sale

4. **Find lower-priced alternatives**
   - Search for similar models, previous-gen versions, or functionally equivalent products.
   - Compare total landed cost (item + shipping − discounts).
   - Flag clearly if alternative is a different brand or lower spec.

5. **Search for discount codes**
   - Query: `mã giảm giá PRODUCT`, `voucher Shopee PRODUCT`, `mã giảm giá Lazada`, site-specific coupon pages.
   - Check recent sale events (9.9, 10.10, 11.11, 12.12, monthly campaigns).
   - Note voucher conditions (min spend, expiry, new user, etc.).
   - Prefer verified or currently active codes; mark unverified ones.

6. **Rank and present**
   Rank by total effective cost, then reliability (seller rating + sold volume), then speed.
   Present top 3–5 options in a clear table or list with:
   - Platform
   - Price + shipping
   - Effective price after known vouchers
   - Why it ranks
   - Link
   - Alternative note if applicable

7. **Optional persistence**
   - Save a markdown summary to `/workspace/artifacts/vietnam-deals/YYYY-MM-DD-product-slug.md` when the user wants records.
   - Can commit results to the user’s GitHub repo `robboar/vietnam-deal-finder-skill` if requested.

## Hard Rules

- Vietnam only. Ignore or clearly label any non-Vietnamese offer.
- Currency: AUD. Convert from VND using a recent rate (state the approximate rate used). Show AUD as primary.
- Do not invent prices, links, or voucher codes. If unknown, state “not found”.
- Prefer free-shipping or low-shipping options for Hanoi delivery.
- Never attempt login to any marketplace.
- When results are thin, return the direct search URLs so the user can open them in the app.

## Common Search URLs (direct links)

Always prefer these exact search endpoints (replace QUERY with URL-encoded product name):

- **Shopee**: `https://shopee.vn/search?keyword=QUERY`
- **Lazada**: `https://www.lazada.vn/catalog/?q=QUERY`
- **Tiki**: `https://tiki.vn/search?q=QUERY`
- **Chợ Tốt**: `https://www.chotot.com/toan-quoc/mua-ban?q=QUERY`
- **Facebook Marketplace (Hanoi)**: `https://www.facebook.com/marketplace/hanoi/search/?query=QUERY`
- **Klook (activities / rentals)**: `https://www.klook.com/search/?query=QUERY`
- **KKday**: `https://www.kkday.com/en/search?q=QUERY`

For services (tours, rentals, experiences):
- Search Klook, KKday, Tripmap, GetYourGuide, Viator in parallel with marketplace searches.
- Direct example patterns:
  - Motorbike rental Sapa: `https://www.klook.com/activity/43941-motorbike-rental-sapa/`
  - Half-day dirt bike Sapa: `https://www.kkday.com/en-nz/product/924484`

See `references/platforms.md` for full platform list, strengths, and more direct links.
