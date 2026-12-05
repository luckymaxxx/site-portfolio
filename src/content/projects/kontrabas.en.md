---
title: 'Kontrabas'
tagline: 'A bilingual online ordering site for a pizzeria, with a staff admin panel'
lang: en
slug: 'kontrabas'
featured: true
order: 4
draft: false

role: 'Full-Stack Developer · UI/UX Designer · Tester · System Administrator'
periodStart: '2026-10'
periodEnd: null
status: 'in progress'
domain: 'Food ordering'
teamSize: 1
cover: null
links:
  - { label: 'Website', url: 'https://kontrabas.com.ua' }

lede: 'An online ordering site for a pizzeria in Yavoriv: visitors build a cart from the menu, choose **delivery or pickup and a time slot**, and pay in cash or by card on receipt. Staff run **orders and the whole menu** from an admin panel. There is no application server: the order rules live in **PostgreSQL functions**. My own product, built solo.'

figures:
  - label: 'Pull requests'
    value: '28'
    note: '27 merged'
  - label: 'DB migrations'
    value: '27'
    note: 'plain SQL, 11 tables'
  - label: 'Dishes in the menu'
    value: '111'
    note: 'across 13 categories, in the seed data'
  - label: 'Duration'
    value: '≈1 mo'
    note: 'from the first commit to the latest'

pains:
  - pain: 'The total can surprise the customer'
    solution: 'Dishes, packaging, delivery and discount are separate lines; the menu is reloaded before submit, and a changed total needs a second confirmation'
  - pain: 'A lost network response can create a duplicate order'
    solution: 'The client sends a `request_id` with every attempt, and the database returns the already-created order on a retry'
  - pain: 'Fake or spam orders without online payment'
    solution: 'A phone number is required, orders are limited to 3 per phone per hour, and staff phone each customer to confirm'
  - pain: 'Travellers do not know local street names'
    solution: 'QR codes preselect the delivery address for three partner venues, and the whole site is available in English'
  - pain: 'Staff can miss a new order'
    solution: 'A live order board with a sound alert, plus a Telegram channel message'
  - pain: 'Staff can tap the wrong status'
    solution: 'A 5-second undo before the change is sent; statuses only move forward (or to Cancelled)'
  - pain: 'Two staff members can overwrite each other''s edits'
    solution: 'A version check rejects a stale save, and the admin panel warns about unsaved changes'
  - pain: 'Nobody knows who changed a price or an order'
    solution: 'Database triggers write an append-only audit log, shown in a History tab'

glossary:
  - term: 'Set lunch'
    definition: 'A dish in a lunch-only category. If the cart holds one, the whole order must be timed between 12:00 and 14:00.'
  - term: 'Packaging'
    definition: 'A per-unit charge chosen by mode (by size, by weight, soup, main, lunch, none). It is excluded from the pickup discount and the free-delivery threshold.'
  - term: 'Salad range'
    definition: 'A packaging row with a minimum and a maximum weight: a salad''s weight selects its packaging price. Ranges cannot overlap, which the database enforces.'
  - term: 'Variant'
    definition: 'A required single choice on a non-pizza dish (a dressing, a juice flavour, a beer volume), each with its own full price.'
  - term: 'Venue preset'
    definition: 'A QR code parameter that preselects a partner venue as the delivery address for the browser session.'
  - term: 'ASAP'
    definition: 'An order with no chosen time, allowed only from 10:00 to 22:00 (from 12:00 to 14:00 for a lunch).'
  - term: 'Change from'
    definition: 'The optional banknote amount a cash customer will pay with; it cannot be lower than the order total.'
  - term: 'Stale orders'
    definition: 'Active orders created before today (Kyiv time). The admin panel lists them separately, and staff close them manually.'

highlights:
  - title: 'Server-authoritative ordering in the database'
    meta: '7 RPC functions'
    intro: 'There is no application server, so all order logic runs in PostgreSQL functions called from the browser.'
    points:
      - '`place_order` recomputes prices, toppings, variants and packaging from database rows; prices sent by the client are not trusted'
      - 'It validates the phone, address, payment, change amount and delivery time in the `Europe/Kyiv` zone, with limits of 30 lines, quantity 20 and 10 toppings'
      - 'A rate limit of 3 orders per phone per rolling hour, serialized with an advisory lock'
      - 'Idempotency through `request_id`, a unique index and a second advisory lock, so concurrent retries return one order'
      - 'Order lines store snapshots of names and prices, so later menu edits do not rewrite history'

  - title: 'A static site with live data'
    meta: 'static export + PostgREST'
    intro: 'The site is a static export, but staff edits must appear without a rebuild.'
    points:
      - 'Menu, prices and photos are rendered into HTML at build time, then refetched in the browser'
      - 'Anonymous reads go straight to PostgREST with the public key; row-level security limits what that key can see'
      - 'Time slots are computed on the client, mirroring the database rule, with a 2-minute margin and daylight saving handling'
      - 'Account data is cached per user with optimistic updates and rollback'

  - title: 'Admin order board'
    meta: 'built for use during a shift'
    intro: 'It has to survive missed events and mis-taps.'
    points:
      - 'Realtime changes reload the single affected order; reconnecting, tab focus and going back online refetch everything'
      - 'New orders play a sound'
      - 'Status changes are optimistic with a 5-second undo: the request goes out only after the window closes'
      - 'An order can be edited only while it is New; kept lines keep their old price, new lines take the current one'
      - 'A save based on an outdated version is rejected'

  - title: 'Menu management, packaging and audit log'
    meta: '6 admin tabs'
    intro: 'Non-developers maintain the whole menu.'
    points:
      - 'A kanban board with drag-and-drop ordering of categories, dishes and toppings'
      - 'Photos are resized in the browser to 1200 px and encoded to WebP (JPEG as a fallback) before upload'
      - 'Database triggers enforce the rules: packaging mode, salad weight ranges, size rules, and no deletion of dishes or toppings that were ordered'
      - 'Audit triggers record who changed what, old to new, and API roles have no write access to the log'

  - title: 'Telegram notification with outbox and retry'
    meta: 'pg_cron · pg_net'
    intro: 'The database call is fire-and-forget, and one order message was once lost to a timeout.'
    points:
      - 'An insert trigger sends the message asynchronously, and a failure never blocks the order'
      - 'Every send is stored in an outbox table; a job checks the responses every minute and resends on no response, 429 or 5xx, up to 5 attempts'
      - 'Rows are locked with `for update skip locked`, and old rows are deleted after 7 days'
      - 'The bot token lives in Supabase Vault, and warnings log only a status code so the token cannot leak'

stack:
  - group: 'Frontend'
    items:
      - { name: 'TypeScript', key: true }
      - { name: 'React 19', key: true }
      - { name: 'Next.js 16 (static export)', key: true }
      - { name: 'Plain CSS' }
      - { name: 'dnd-kit' }
      - { name: 'Radix Select' }
      - { name: 'Downshift' }
      - { name: 'react-day-picker' }
      - { name: 'typed i18n dictionaries' }
  - group: 'Backend'
    items:
      - { name: 'PostgreSQL functions (PL/pgSQL)', key: true }
      - { name: 'Row-level security', key: true }
      - { name: 'Supabase Auth', key: true }
      - { name: 'Database triggers' }
      - { name: 'Supabase Realtime' }
  - group: 'Data'
    items:
      - { name: 'Supabase Postgres', key: true }
      - { name: 'Supabase Storage' }
      - { name: 'Supabase Vault' }
      - { name: 'pg_net' }
      - { name: 'pg_cron' }
      - { name: 'outbox table' }
  - group: 'Infrastructure'
    items:
      - { name: 'Cloudflare Workers static assets', key: true }
      - { name: 'Cloudflare DNS' }
      - { name: 'Resend SMTP' }
      - { name: 'Telegram Bot API' }
  - group: 'Testing & tooling'
    items:
      - { name: 'Vitest', key: true }
      - { name: 'SQL test scripts' }
      - { name: 'ESLint 9' }
      - { name: 'bash scripts for migrate / seed' }

resumeBlock:
  role: 'Full-Stack Developer · UI/UX Designer · Tester · System Administrator'
  period: 'October 2026 - Present'
  summary: 'My own bilingual online ordering site for a pizzeria in Yavoriv, with a staff admin panel for orders and the menu. Built solo, with the order rules in PostgreSQL functions instead of an application server.'
  bullets:
    - 'Designed and built the whole product alone: UI/UX, the customer site, the admin panel, the database and the deployment.'
    - 'Put the order logic into **PostgreSQL functions**: server-side price recomputation, validation, a per-phone rate limit and **idempotent order placement**.'
    - 'Built an **admin order board** with realtime updates, a sound alert, optimistic status changes with undo and a version check against conflicting edits.'
    - 'Built a **kanban menu editor** with drag-and-drop, in-browser photo resizing and an audit log written by database triggers.'
    - 'Added a **Telegram notification with an outbox and retry** that never blocks an order.'
  stackLine: 'TypeScript · React 19 · Next.js 16 · PostgreSQL · PL/pgSQL · Supabase · Cloudflare Workers · Vitest'

description: 'A solo-built bilingual ordering site for a pizzeria in Yavoriv, with order rules in PostgreSQL functions, a staff order board and a menu editor.'
ogImage: null
---

## Who the product is for

The customers are locals, travellers, guests of partner venues and pickup customers of a pizzeria
in Yavoriv. They build a cart, choose delivery or pickup and a time slot, and pay in cash or by card
on receipt; there is no online payment.

Staff use a Ukrainian-only admin panel to take orders, confirm them by phone, change statuses and edit
the menu, prices, photos, packaging and admin roles. Only a superadmin manages roles.

## About the numbers

The figures are counts from the repository as of 5 December 2026. The menu size is counted from the
seed data. The project is under active development and has no usage or revenue figures here.
