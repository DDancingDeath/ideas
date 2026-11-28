# Functional spec — Town Delivery Hub

This is the **source of truth for what to build**. Written to the crispness
contract in [`AGENTS.md`](../../../../AGENTS.md). The single changelog lives
in the project README.

> Status: early draft. Values marked `required — no default` and
> `TODO(spec)` entries must be resolved before the milestone they block.

## Reading order

1. This file (overview, glossary, configuration, data model).
2. `capabilities.md` — feature inventory (to be written).
3. `page-specs/` — one file per screen (to be written).

## Overview

A multi-vendor, single-town delivery marketplace. Any approved shop lists
products; any customer in the town's delivery zone orders from any shop;
riders deliver; an admin operates the town.

Primary journeys:

1. Shop onboarding: register → upload documents → admin approves → list products → go online.
2. Customer order: browse → cart → address → pay (UPI / COD) → track → delivered → rate.
3. Shop order handling: new order alert → accept with prep time, or reject → mark ready.
4. Rider delivery: receive assignment → accept → pick up → deliver → collect COD if any.
5. Admin: approve shops/riders, set zones and fees, handle cancellations/refunds, view daily report.

## Tech stack

| Layer | Choice |
| --- | --- |
| Marketplace backend | Mercur 2.x (multi-vendor layer on MedusaJS v2), Node.js, PostgreSQL |
| Delivery | Custom module on the same backend: riders, deliveries, delivery state machine |
| Customer | Website (Next.js) in the style of Zomato / Swiggy; installable PWA. Android app (Capacitor) and Windows desktop app (Electron) load the same website |
| Shop | Mercur vendor panel (web) |
| Rider | Mobile-first web app (PWA), wrapped as an Android app (Capacitor) |
| Admin | Mercur admin panel (web), plus Riders and Deliveries pages |

## Glossary and vocabulary

| Term | Definition |
| --- | --- |
| Town | One operating area. All other entities belong to exactly one town. |
| Zone | A delivery area inside a town (pincodes or polygon) with its own delivery fee. |
| Shop | A registered merchant. Has one category set, location, timings, approval state. |
| Shop category | One of: Grocery, Food, Sweets & Bakery, Dairy, Fruits & Vegetables, Medicine, Stationery, Hardware, Other. |
| Product | An item a shop sells: name, photo, unit, price, in-stock flag. |
| Customer | A resident who places orders. |
| Rider | A delivery person assigned to orders. |
| Admin | Operator of a town. |
| Order | One customer purchase from **one** shop. |

### Order states (the only order state machine)

| State | Meaning | Next states |
| --- | --- | --- |
| `placed` | Customer submitted; waiting for shop. | `accepted`, `rejected`, `cancelled` |
| `accepted` | Shop confirmed; preparing. | `ready`, `cancelled` |
| `rejected` | Shop declined. Terminal. | — |
| `ready` | Packed; waiting for rider pickup. | `picked_up` |
| `picked_up` | Rider has the order. | `delivered`, `failed` |
| `delivered` | Handed to customer. Terminal. | — |
| `failed` | Delivery could not be completed. Terminal. | — |
| `cancelled` | Cancelled by customer or admin. Terminal. | — |

### Shop / rider approval states

`pending` → `approved` | `rejected`; `approved` → `suspended` → `approved`.

## Constants and configuration (single home)

| Key | Scope | Type / unit | Default | Editable by | Used by |
| --- | --- | --- | --- | --- | --- |
| `minOrderValuePaise` | per shop | integer, paise | `required — no default` | Shop | Cart |
| `deliveryFeePaise` | per zone | integer, paise | `required — no default` | Admin | Checkout |
| `platformCommissionPercent` | per town | decimal, % | `required — no default` | Admin | Settlement |
| `shopAcceptTimeoutMinutes` | per town | integer, minutes | `required — no default` | Admin | Order auto-cancel |
| `settlementPeriodDays` | per town | integer, days | `required — no default` | Admin | Settlement |
| `codMaxOrderValuePaise` | per town | integer, paise | `required — no default` | Admin | Checkout |

## Data model (high level)

- **Town** — name, zones, configuration values above.
- **Shop** — owner phone, name, categories, location, timings, documents (FSSAI / drug licence / GST), approval state, online flag.
- **Product** — shop, name, photo, unit, price, in-stock flag, category.
- **Customer** — phone, name, saved addresses.
- **Order** — customer, shop, line items (product snapshot + qty + price), address, payment method, fees, state, timestamps per state.
- **Rider** — phone, name, vehicle, documents, approval state, online flag, current location.
- **Payment / Settlement** — per order collection; periodic payout per shop and rider.

## Non-functional requirements

- Runs on low-end Android phones and slow networks.
- UI in Hindi and English.
- Phone-number + OTP sign-in for every role.
- Money stored as integer paise.
- Customer phone/address visible to shop and rider only for active orders.

## Open questions

- `TODO(spec, blocks: M2)` — Rider model: shared pool, shop's own rider, or both? **Default:** both; shop can self-deliver, otherwise pool rider.
- `TODO(spec, blocks: M2)` — Rider assignment: auto-nearest or admin manual? **Default:** admin manual in M2, auto-nearest later.
- `TODO(spec, blocks: M2)` — Multi-shop cart? **Default:** no; one order = one shop.
- `TODO(spec, blocks: M3)` — UPI integration: payment gateway or UPI intent to shop's VPA? **Default:** payment gateway with split settlement.
- `TODO(spec, blocks: M3)` — Business model values for the configuration table above. **Default:** decided with first shops in pilot.

## Out of scope

Inter-city courier, in-store POS, ads, own inventory.
