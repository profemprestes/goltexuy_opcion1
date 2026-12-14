# Admin Products API

## Overview
REST route handler for `/api/admin/products` supporting admin product listing and creation, with child endpoints for item operations and AI autofill.

## Interface
- `[route.ts:GET]` — Returns `{ products }` via `getAdminProducts()`
- `[route.ts:POST]` — Creates a product via `createAdminProduct(body)` and returns `{ product }` with HTTP 201
- Subdirectories:
  - `./autofill/README.md` — AI/rule-based product metadata autofill (`POST /api/admin/products/autofill`)
  - `./[uid]/README.md` — Single product GET/PATCH/DELETE (` /api/admin/products/[uid]`)

## Invariants
- `[route.ts:GET]` — Requires a valid admin session via `requireAdminSession()`
- `[route.ts:POST]` — Requires a valid admin session via `requireAdminSession()`

## Side Effects
- `[route.ts:GET]` — Reads admin products from database via `getAdminProducts()`
- `[route.ts:POST]` — Inserts product in database via `createAdminProduct(body)` and revalidates Next.js cache via `revalidateCatalogPaths(product.slug)`

## Verification
- Run: `pnpm test`
