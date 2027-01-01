# MARASY CAFE — QR Ordering System

A QR table-ordering and cafe operations system built for MARASY CAFE: customers order from their table, staff prepare by section, and the cashier bills and prints — all in real time.

## What it does

**Customer side**
- Secure per-table QR token opens an Arabic/English black-and-gold PWA menu (129 items, 15 categories)
- Cart ordering with per-item notes, plus waiter-call and bill-request buttons
- 19 tables plus a PlayStation area (PS4/PS5) with per-device QR codes and per-hour billing — first hour charged in full, extra time billed per minute

**Staff side**
- Supervisor accepts each order first, then assigns the whole order or individual items to a named staff member (barista / shisha / food sections) with per-item statuses
- Staff attendance check-in/out, inventory for ready items and ingredients/recipes
- Menu availability, discounts and scheduled promotions controlled from the dashboard
- Cashier screen with cash/card/wallet payments recorded at the till; invoices auto-print on an 80mm thermal printer (U-POS UP300) through a print queue with an anti-double-print lock
- Staff login by 6-digit Gmail code with a long-lived device session

## Tech

HTML · CSS · JavaScript (PWA) · Supabase (Postgres, Auth, Row Level Security, Realtime, RPCs with server-side price calculation) · Cloudflare Pages

> Production code, credentials, QR tokens, and cafe data are private. This repository is a project showcase.

## Architecture

Customers reach the PWA through a signed per-table QR token; prices are always recalculated server-side in Supabase RPCs, so the client can never set its own total. Orders land with the supervisor, who assigns items to section staff; every screen (customer, staff, cashier) stays in sync over Supabase Realtime. The cashier computer polls a print queue and prints each invoice once, guarded by an anti-double-print lock.

```mermaid
flowchart TD
    A[Customer phone<br/>per-table QR token] --> B[PWA menu<br/>Arabic / English]
    B --> C[Supabase RPCs<br/>server-side pricing]
    C --> D[(Supabase Postgres<br/>orders, menu, inventory)]
    D --> E[Supervisor<br/>accepts and assigns]
    E --> F[Barista / Shisha / Food<br/>per-item statuses]
    D --> G[Cashier screen<br/>cash, card, wallet]
    G --> H[Print queue<br/>anti-double-print lock]
    H --> I[80mm thermal printer]
    D -. Realtime .-> B
    D -. Realtime .-> E
    D -. Realtime .-> G
```

## Screenshots

![Customer menu — Arabic black-and-gold PWA](screenshots/01-customer-menu.png)
![Staff login — Gmail code](screenshots/02-staff-login.png)
