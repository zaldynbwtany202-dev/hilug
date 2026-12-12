---
id: "389e027f-9042-48a7-bad4-0e112370475d"
title: "Arabic RTL bookstore demo: static storefront build, verification, and production gate"
description: "Implementation handoff for the static Arabic RTL bookstore in \"New folder (8)\": file layout, pricing/cart rules, verification evidence, bugs fixed, and the open owner decision on real payments."
status: "active"
created_at: "2026-12-12T01:30:26.546Z"
updated_at: "2026-12-12T01:30:26.546Z"
content_hash: "9e467823c195453594cd2616dfcb149ad8f6cab00f44711d634ff526a02ff000"
source_paths:
  - "index.html"
  - "style.css"
  - "app.js"
  - "README.md"
session_ids:
  - "mnemon-review-v1-5c9352f6-6377-4f14-9c98-74e4ee006b24"
memory_body_ids:
  []
---

# Arabic RTL bookstore demo — build, verification, and open gate

Source project: `C:\Users\Admin\Downloads\New folder (8)` (LoopX goal `new-folder-8-goal`, agent `lead-dsh-books-store`).

## Shape

Dependency-free static site, opened by double-clicking `index.html`:

- `index.html` — 23 element ids, RTL Arabic layout
- `style.css` — `:root` variables, responsive grid
- `app.js` — catalog, search/filter/sort, cart, rendering
- `README.md` — how to open, what is demo vs real, path to a real store
- `vision.json` — LoopX goal vision patch (not part of the site)

## Behavior and rules

- 12 book titles, 5 categories; search by title/author, sort by price/rating.
- Cart with quantities, persisted in `localStorage`.
- Shipping: free at or above 150 SAR, otherwise 15 SAR (`SHIPPING_FREE_FROM` / `SHIPPING_COST` in `app.js`).
- Cart drawer traps Tab focus, returns focus to the cart button, closes on Escape.
- Self-check: open `index.html?selftest` → `✓ selfTest passed` in the console.

## Verification (real browser, headless run)

`errors: []`, `selfTest: true`, `cards: 12`, drawer opens, subtotal `٥٢ ر.س`, checkout message `تم تسجيل طلب توضيحي بقيمة ٦٧ ر.س — لا يتم أي دفع فعلي.`, empty-cart state shown. Static id audit: no HTML ids missing from JS references.

Bugs found and fixed during that verification:

1. Cart drawer rendered open on load — `[hidden]` was overridden by `display:flex`; needs an explicit `[hidden]` guard in CSS.
2. Header copy said "3 sections" while the filter had 5 categories.
3. Grid collapsed to a single column on mobile.

## Hard ceiling

Checkout is illustrative only: no payment provider, no inventory, no database. README documents the three-step route to a real store.

## Open owner decision (P0)

Whether to wire real payment and stock (Stripe or Mada + database + hosting) or keep the page as a demo. Verification for the "yes" path: a test order must pass through the provider in a test environment. Until answered, the goal sits behind an operator gate with no further autonomous work.
