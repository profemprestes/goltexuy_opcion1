# Orders API

## Overview
REST route handler for `/api/orders` that creates order inquiries, prevents PII spoofing for authenticated users, and dispatches `Lead` conversion events.

## Interface
- `[route.ts:POST]` — `POST` handler accepting `Partial<CreateOrderInput>` and returning `{ order }` with HTTP 201

## Invariants
- `[route.ts:POST]` — Enforces per-IP rate limit of 15 requests per 60 seconds (`checkRateLimit`)
- `[route.ts:POST]` — When `session?.user?.id` is present, verifies any provided buyer profile fields (`buyerName`, `buyerEmail`, `buyerPhone`, `docCi`, `department`, `locality`, `address`) match the persisted `user` record and uses `user` fields as source of truth

## Side Effects
- `[route.ts:POST]` — Reads `_zid` cookie and `auth()` session, queries `prisma.user.findUnique`, creates order via `createOrderInquiry()`, and schedules `after()` call to `sendZernioServerEvent()` with `eventName: "Lead"`

## Verification
- Run: `pnpm test`
