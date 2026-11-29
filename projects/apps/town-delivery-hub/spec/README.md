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
| Rider | A delivery person. Either a **town rider** (shared platform pool, dispatched by the platform) or a **shop rider** (belongs to one shop, sees only that shop's orders). |
| Admin | Operator of a town. |
| Parent order | One customer checkout. May contain items from several shops. |
| Shop order | The part of a parent order that one shop fulfils. Each shop order is accepted, prepared, delivered, refunded and settled independently. |
| Delivery mode | How a shop order is delivered — see [Delivery modes](#delivery-modes). |

### Delivery modes

| Mode | Who delivers | Escalation |
| --- | --- | --- |
| Shop delivery | The shop's own shop riders | None |
| Town Hub delivery | Town riders dispatched by the platform | None |
| Shop first, Town Hub backup | Shop riders first | Escalates to Town Hub when configured criteria are met (timeout, no shop rider available) |

A delivery is actively owned by at most one rider at any time.

### Shop order states (draft)

Draft for a single shop order. The full parent-order, shop-order and delivery state machines (payment, partial cancellation, refunds, escalation) are being designed in the production architecture and will replace this table.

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
- **Parent order** — customer, payment, shop orders. **Shop order** — shop, delivery mode, line items (product snapshot + qty + price), address, payment method, fees, state, timestamps per state.
- **Rider** — phone, name, vehicle, documents, approval state, online flag, current location.
- **Payment / Settlement** — per order collection; periodic payout per shop and rider.

## Non-functional requirements

- Runs on low-end Android phones and slow networks.
- UI in Hindi and English.
- Phone-number + OTP sign-in for every role.
- Money stored as integer paise.
- Customer phone/address visible to shop and rider only for active orders.

## Open questions

- `TODO(spec, blocks: M3)` — UPI integration: which payment gateway? **Default:** an Indian gateway with UPI; use split/route settlement only if the chosen gateway and merchant arrangement support it, otherwise platform collects and settles via the ledger.
- `TODO(spec, blocks: M3)` — Business model values for the configuration table above. **Default:** decided with first shops in pilot.

## Out of scope

Inter-city courier, ads, own inventory (dark stores), ultra-fast delivery promises. In-store POS is an optional integration, not a built-in POS.
