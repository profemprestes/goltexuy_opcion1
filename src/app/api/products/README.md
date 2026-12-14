# Public Products API

## Overview
REST route handler for `/api/products` exposing paginated and filtered active catalog products.

## Interface
- `[route.ts:GET]` — `GET` handler supporting `?limit=`, `?page=`, `?coleccion=`, `?tipo=`, `?deporte=` and returning `{ products, page, limit }`

## Invariants
- `[route.ts:GET]` — Clamps `limit` (`take`) to `[1, 100]` (default `48`) and `page` to `>= 1` (default `1`)

## Side Effects
- `[route.ts:GET]` — Queries active products via `getActiveProducts()`

## Verification
- Run: `pnpm test`
