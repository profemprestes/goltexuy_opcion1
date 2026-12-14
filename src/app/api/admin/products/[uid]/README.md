# Admin Product Item API

## Overview
REST route handler for `/api/admin/products/[uid]` providing authenticated admin read, update, and delete operations for a single product.

## Interface
- `[route.ts:GET]` — Fetches a single admin product by `uid` (`{ product }`) or returns HTTP 404
- `[route.ts:PATCH]` — Updates a product by `uid` with JSON body and returns `{ product }`
- `[route.ts:DELETE]` — Deletes a product by `uid` and returns `{ ok: true }`

## Invariants
- `[route.ts:GET]` — Requires `requireAdminSession()`
- `[route.ts:PATCH]` — Requires `requireAdminSession()`
- `[route.ts:DELETE]` — Requires `requireAdminSession()`

## Side Effects
- `[route.ts:GET]` — Queries product from database via `getAdminProductByUid(uid)`
- `[route.ts:PATCH]` — Mutates product via `updateAdminProduct(uid, body)` and revalidates Next.js cache via `revalidateCatalogPaths(product.slug)`
- `[route.ts:DELETE]` — Deletes product via `deleteAdminProduct(uid)` and revalidates Next.js cache via `revalidateCatalogPaths(deleted.slug)`

## Verification
- Run: `pnpm test`
