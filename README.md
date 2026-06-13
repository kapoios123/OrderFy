# Reserv — QR Ordering & Floor Operations for Hospitality

A web system where a customer scans the QR code on their table, opens a session, orders from the menu, and tracks their order live — while staff screens (intake, kitchen, service) coordinate the order flow in real time. Built for small/medium hospitality venues — restaurants, cafés, beach bars.

> **Status: in active development** (running locally, not yet deployed). The core ordering loop works end-to-end; see the roadmap below for what's still in progress.

🎥 **Demo video:** [add link]

---

## Screenshots

<!-- Σύρε εδώ: Customer — table landing / menu -->
<!-- Σύρε εδώ: Customer — live order status -->
<!-- Σύρε εδώ: Kitchen screen με τα timers -->
<!-- Σύρε εδώ: Service screen -->
<!-- Σύρε εδώ: Owner — floor-plan editor / QR generation -->

---

## What it does

**Customer**
- Scan the table QR → table landing page
- Claim the table (party size) → opens a session, pending staff approval
- Browse the menu, add to cart, place an order tied to the session
- Re-open the session later to see the running bill
- Live order-status tracker: Received → Preparing → Ready → Delivered
- Call staff (service / water / bill)

**Owner / staff**
- Shop setup: zones, tables, QR generation, floor-plan editor
- Menu management (categories + items)
- **Intake screen** — accept incoming orders, in real time
- **Kitchen screen** — incoming orders with per-order timers and colour escalation, one-tap "Ready"
- **Service screen** — ready-to-deliver orders + active service calls, with aging timers and acknowledge/resolve/deliver
- Every staff screen updates live, no refresh

---

## Tech stack

- **Frontend:** Next.js (App Router) + React + TypeScript
- **Backend / DB:** Supabase — PostgreSQL, Auth, Realtime, Row Level Security
- **No custom server:** the client talks to Supabase directly; all integrity and security live in the database (RLS policies + triggers)
- **Libraries:** `@supabase/supabase-js`, `qrcode.react`

---

## Engineering highlights

The interesting part of this project is that there's **no application server** — correctness and security are pushed entirely into the database. That makes the Postgres-level design the real work:

**1. Database-enforced order numbering.**
Each order gets a per-shop, per-day sequential number. A `BEFORE INSERT` trigger assigns it using `pg_advisory_xact_lock(shop)` to serialise numbering under concurrent inserts, backed by a unique index on `(shop_id, business_date, daily_number)` — so even if the lock logic were bypassed, the database itself rejects any duplicate number. Every order also carries a globally unique UUID.

**2. Optimistic concurrency on order state.**
Two staff members can be looking at the same order at once. State changes use conditional updates — `UPDATE ... WHERE status = <expected>` — so the row-level lock makes the transition atomic: the first actor wins, the second matches zero rows and is told it was already handled. No double-delivering, no double-acknowledging.

**3. Real-time coordination.**
The kitchen and service screens subscribe to Postgres changes via Supabase Realtime, so an order moving to "ready" appears on the service screen instantly — no polling, no manual refresh.

**4. Security by Row Level Security, not by client code.**
Because there's no trusted server layer, security can't depend on the UI. Every table has RLS policies: a customer can only touch their own sessions, orders and service calls; an owner can only manage data for a shop where `shops.owner_id = auth.uid()`. The client is a thin UI over an RLS-protected database — bypassing the app gains you nothing.

---

## Roadmap

Honest status — what's built vs. what's next.

**Working end-to-end:** auth, shop/zones/tables/QR setup, floor-plan editor, menu management, the full customer flow (claim → order → live bill + status → call staff), the order lifecycle across all screens in real time, unique daily numbering, and the concurrency guards on the service screen.

**In progress / planned:**
- Extend the concurrency guard to the kitchen "Ready" action and to order cancellation
- **Staff accounts & roles** (waiter / kitchen / cashier) with per-staff accountability — currently all staff screens run under the owner account
- A hard DB constraint preventing two customers from claiming the same table at once
- Multi-tenant routing (subdomain/path) and PWA (installable, fullscreen)
- Payments — cash/POS "mark paid" and online via Stripe (columns exist, unused)
- Greek fiscal/receipt integration (myDATA), reporting, and deployment

---

*Built by Ioannis Kermizidis.*
