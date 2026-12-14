# Admin Order Item API

## Overview
REST route handler for `/api/admin/orders/[id]` that transitions order status and dispatches server-side conversion events on confirmation.

## Interface
- `[route.ts:PATCH]` — `PATCH` handler accepting `{ status?: string }` and `context: { params: Promise<{ id: string }> }`, returning `{ order }`

## Invariants
- `[route.ts:PATCH]` — Requires a valid admin session via `requireAdminSession()`
- `[route.ts:VALID_STATUSES]` — `body.status` must be a valid `OrderStatus` enum value; otherwise returns HTTP 400

## Side Effects
- `[route.ts:PATCH]` — Updates order status in database via `transitionOrderStatus(id, status)`
- `[route.ts:PATCH]` — When `order.status === "CONFIRMED"`, schedules `after()` background call to `sendZernioServerEvent()` with `eventName: "Purchase"`

## Verification
- Run: `pnpm test`
