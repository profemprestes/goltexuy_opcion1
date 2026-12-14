# Admin Orders API

## Overview
REST route handler for `/api/admin/orders` to list orders with optional status filtering, plus child endpoint for status transitions.

## Interface
- `[route.ts:GET]` — `GET` handler accepting optional `?status=` query parameter and returning `{ orders }`
- Subdirectories:
  - `./[id]/README.md` — Order status transition endpoint (`PATCH /api/admin/orders/[id]`)

## Invariants
- `[route.ts:GET]` — Requires a valid admin session via `requireAdminSession()`
- `[route.ts:VALID_STATUSES]` — If `status` query parameter is provided, it must be a valid `OrderStatus` enum value; otherwise returns HTTP 400

## Side Effects
- `[route.ts:GET]` — Queries orders from the database via `listOrders(status)`

## Verification
- Run: `pnpm test`
