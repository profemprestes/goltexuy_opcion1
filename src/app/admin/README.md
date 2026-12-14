# Admin Routes

## Overview
App Router admin layout and dashboard entry point enforcing `ADMIN` role authentication for `/admin` and its child routes.

## Interface
- `[layout.tsx:AdminLayout]` — Async Server Component layout wrapping `/admin/*` with session and `ADMIN` role verification
- `[page.tsx:dynamic]` — Route segment config set to `'force-dynamic'`
- `[page.tsx:AdminPage]` — Async Server Component fetching `getAdminProducts()` and `listOrders()` and rendering `<AdminDashboard />`
- Subdirectories:
  - `./campanas/README.md` — Campaign prompt gallery and upload routes (`/admin/campanas`)
  - `./productos/README.md` — Product creation and editing routes (`/admin/productos`)

## Invariants
- `[layout.tsx:AdminLayout]` — Unauthenticated users redirect to `/login?callbackUrl=/admin`; non-`ADMIN` users redirect to `/cuenta`
- `[page.tsx:AdminPage]` — Enforces same session and `ADMIN` role check; always dynamically rendered (`'force-dynamic'`)

## Side Effects
- `[layout.tsx:AdminLayout]` — Calls `auth()` and Next.js `redirect()`
- `[page.tsx:AdminPage]` — Calls `auth()`, `getAdminProducts()`, and `listOrders()`

## Verification
- Run: `pnpm test`
