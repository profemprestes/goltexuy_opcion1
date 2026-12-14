# Admin Subscribers API

## Overview
REST route handler for `/api/admin/subscribers` allowing admins to list or export Club Goltex subscribers in JSON or CSV format.

## Interface
- `[route.ts:GET]` — Lists up to 2,000 subscribers ordered by `createdAt` desc; returns `{ subscribers }` JSON or CSV attachment when `?format=csv`

## Invariants
- `[route.ts:GET]` — Requires a valid admin session via `requireAdminSession()`
- `[route.ts:escapeCsvCell]` — Prefixes formula-leading characters (`=`, `+`, `-`, `@`, `\t`, `\r`) with `'` to prevent CSV formula injection

## Side Effects
- `[route.ts:GET]` — Queries `prisma.subscriber.findMany`

## Verification
- Run: `pnpm test`
