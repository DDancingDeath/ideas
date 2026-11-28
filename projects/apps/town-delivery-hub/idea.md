# Town Delivery Hub

> One shared delivery app for my whole small town: any local shop - grocery,
> restaurant, pharmacy, dairy, stationery - can register and sell through it,
> and residents order everything from one place with town-local delivery
> riders.

## Problem

- Big delivery apps (Swiggy, Zomato, Blinkit, Zepto) don't serve small towns,
  or serve only a handful of restaurants at high commission.
- Local shops take orders over phone calls and WhatsApp. Orders get lost,
  there is no catalogue, no order status, and every shop has to arrange its
  own delivery boy.
- Residents have to call several shops for one day's needs (sabzi, dairy,
  medicine, dinner) and have no way to track any of it.

## Target users

| Role | Who | What they need |
| --- | --- | --- |
| Customer | Residents of the town | One app to order from any local shop, pay by UPI or cash, track delivery. |
| Shop (merchant) | Any local shop: kirana/grocery, restaurant/dhaba, sweets, bakery, dairy, fruits & vegetables, pharmacy, stationery, hardware | Register in minutes, list products, receive and accept orders, no tech skill needed. |
| Rider | Local delivery partners (shared pool) or a shop's own delivery person | See assigned orders, pickup/drop route, mark delivered, collect cash. |
| Town admin | Me / an operator team | Approve shops and riders, set delivery zones and fees, resolve disputes, see daily numbers. |

**Anti-users:** large cities and national chains; inter-city shipping
(courier/parcels).

## What success looks like

- A new shop goes from download to first live product in under 10 minutes.
- A customer can order from any registered shop in under 2 minutes.
- Most orders delivered within the town in under 45 minutes.
- Merchant charges clearly lower than big-app commissions, so local shops
  actually prefer it.
- Works on cheap Android phones and patchy 3G/4G.

## Constraints

- Hindi + English UI (simple, large-text, voice/photo friendly for shop
  owners).
- Payments: UPI and cash on delivery from day one.
- Low running cost - free / low-tier hosting until order volume justifies
  more.
- Single town first, but the data model must allow adding more towns later.
- Indian compliance: FSSAI licence for food sellers, drug licence +
  prescription upload for pharmacy, GST where applicable.

## Non-goals (v1)

- Inter-city shipping or courier.
- Shops' in-store billing / inventory (POS) - possibly a later integration.
- Dark stores or company-owned inventory - the app is a marketplace only.
- Ads and sponsored listings.

## Inspiration / prior art

- Swiggy / Zomato / Blinkit / Zepto - customer UX benchmark.
- ONDC (Open Network for Digital Commerce) - possible way to list town shops
  on a national network later.
- Dunzo (pick-up-and-drop anything) - "send a package within town" idea.

## Open questions

- [ ] Which town (name, pincodes, rough population, number of shops)?
- [ ] Riders: shared town pool, shops' own delivery staff, or both?
- [ ] Business model: per-order commission, flat monthly fee for shops,
      delivery fee from customer, or a mix?
- [ ] Who runs it day-to-day (me, a local partner, a shop association)?
- [ ] Multi-shop cart (one order from grocery + pharmacy together) in v1?
- [ ] Order by WhatsApp chat / voice note in addition to the app?
- [ ] Pick-up-and-drop service (send a parcel/tiffin within town)?
