# Account API

## Overview
REST route handler for `/api/account` enabling authenticated users to read their profile and recent orders, or update shipping/profile fields.

## Interface
- `[route.ts:GET]` — Returns `{ user }` including profile fields and up to 20 recent `orders` ordered by `createdAt` desc
- `[route.ts:PATCH]` — Updates `name` and optional `phone`, `department`, `locality`, `address`, `docCi`, returning `{ ok: true, user }`

## Invariants
- `[route.ts:GET]` — Requires authenticated `session?.user?.id`, returning HTTP 401 otherwise
- `[route.ts:PATCH]` — Requires authenticated `session?.user?.id`, validates `name` via `validateName(name)`, and truncates optional string fields (`phone` 60, `department` 80, `locality` 120, `address` 500, `docCi` 40)

## Side Effects
- `[route.ts:GET]` — Queries `prisma.user.findUnique`
- `[route.ts:PATCH]` — Mutates user record via `prisma.user.update`

## Verification
- Run: `pnpm test`
