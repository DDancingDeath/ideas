# Town Delivery Hub

> One shared delivery app for my whole small town: any local shop - grocery,
> restaurant, pharmacy, dairy, stationery - can register and sell through it,
> and residents order everything from one place with town-local delivery
> riders.

---

## The idea

Small towns are not served well by the big delivery apps. Local shops take
orders on phone calls and WhatsApp, every shop arranges its own delivery, and
residents call five shops for one day's needs. Town Delivery Hub is **one
common app for the whole town**: any shop can register and sell, any resident
can order from any shop, and a shared pool of local riders delivers it.

- **Customers** - residents ordering groceries, food, medicine, dairy, etc.
- **Shops** - any local merchant; onboarding must be self-serve and simple.
- **Riders** - local delivery partners shared across shops.
- **Town admin** - approves shops/riders, sets zones and fees, handles issues.

Success: a shop goes live in under 10 minutes, a customer orders in under
2 minutes, most orders arrive within 45 minutes, and shops pay less than on
big apps. Full detail in [`idea.md`](./idea.md).

Non-goals (v1): inter-city courier, in-store POS, own inventory/dark stores,
ads.

---

## How it works

1. **Shop registers** - phone OTP, shop name, category, location pin, timings,
   licence uploads (FSSAI / drug licence where needed). Admin approves.
2. **Shop lists products** - photo + name + price + unit; categories like
   Grocery, Food, Dairy, Fruits & Vegetables, Medicine, Stationery.
3. **Customer orders** - browses by category or shop, adds to cart, picks
   address, pays by UPI or cash on delivery.
4. **Shop accepts** - confirms availability and preparation time, or rejects.
5. **Rider assigned** - nearest available rider picks up and delivers;
   customer sees live status.
6. **Settlement** - platform fee/commission and rider payout are calculated;
   shops are settled periodically.

Three apps (or one app with roles): Customer, Shop, Rider - plus an Admin
web panel.

---

## What it does today (and what's next)

Status: **building M1** - stack chosen 2026-11-28 (Mercur base + own rider app); walking skeleton in progress.

Next: answer the open questions in [`idea.md`](./idea.md) (town, rider
model, business model), then fill [`spec/`](./spec/README.md) and pick a
stack. Roadmap in [`plan/`](./plan/README.md).

---

## Tech stack

Mercur (multi-vendor marketplace on MedusaJS) + PostgreSQL backend with a custom delivery module; Next.js customer storefront; Mercur vendor and admin panels; a mobile-first rider web app. Details in [`spec/README.md`](./spec/README.md#tech-stack).

---

## Reading order for an agent

1. `idea.md` - vision, users, constraints, open questions.
2. `spec/` - source of truth for **what to build**. Start at
   `spec/README.md`.
3. `plan/` - status, roadmap, known issues.
4. `prompts/production-build-brief.md` - the production requirements brief; `prompts/build-from-spec.md` - generic build prompt.

## Layout

```
town-delivery-hub/
├── README.md           ← (this doc) the narrative entry point
├── idea.md             ← vision in detail
├── spec/               ← functional source of truth
├── plan/               ← roadmap + known issues
├── prompts/            ← ready-to-paste agent prompts
└── assets/             ← mockups, screenshots, diagrams
```

## Recent changes

- _2026-11-29_ · orchestration prompt added (`prompts/autonomous-software-factory.md`)
- _2026-11-29_ · brief addendum 1: multi-vertical marketplace — electronics, home and personal services (providers, scheduling, quotes), unified customer experience
- _2026-11-29_ · production build brief added (prompts/production-build-brief.md): all three delivery modes, ledger, dispatch engine, multi-town, assisted ordering
- _2026-11-28_ · customer surface: website first (Zomato/Swiggy-style), with Android and desktop apps wrapping it
- _2026-11-28_ · tech stack decided: Mercur/Medusa base, web storefront, vendor/admin panels, rider PWA
- _2026-11-28_ · initial idea capture (users, flows, constraints, open questions)
