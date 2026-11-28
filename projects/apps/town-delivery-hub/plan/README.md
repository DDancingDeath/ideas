# Build plan — Town Delivery Hub

For "what to build", see [`../spec/`](../spec/README.md).

## Current status

Idea captured 2026-11-28. Stack chosen the same day; M1 walking skeleton being built in the private repo [DDancingDeath/town-delivery-hub](https://github.com/DDancingDeath/town-delivery-hub).

## Roadmap

- **M0 — Ground truth**: pick the town; list 20–30 shops willing to try;
  talk to 3–5 possible riders; decide business model and who operates it.
- **M1 — Walking skeleton**: OTP sign-in; shop registers and lists products;
  customer browses and places a COD order; shop accepts; admin approves shops.
- **M2 — Pilot MVP**: rider app, order tracking, push notifications,
  Hindi/English, delivery zones and fees. Pilot with ~10 shops.
- **M3 — Payments & settlement**: UPI online payments, commission,
  shop/rider payouts, daily admin report.
- **M4 — Grow**: ratings, offers, multi-shop cart, WhatsApp ordering,
  pick-up-and-drop, more towns, optional ONDC listing.

## Backlog (unordered)

- Voice / photo-of-list ordering ("send a photo of your kirana list").
- Subscription orders (daily milk, newspaper).
- Shop analytics (top items, busy hours).
- Rider earnings dashboard.

## Known issues / debt

- None yet.

## Decision log

- 2026-11-28 · Build on Mercur (MIT, multi-vendor layer on MedusaJS) plus our own rider module and rider app · Mercur already gives shop sign-up, vendor panel, admin, commissions and payouts; only riders/dispatch are missing · Considered: Enatega (all five apps, but backend is paid/proprietary), plain Medusa or Saleor (single-store, would need the whole marketplace layer), Flutter + Firebase from scratch (cheapest to host, but everything built by hand).
