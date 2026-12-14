# Admin Sorteo API

## Overview
REST route handler for `/api/admin/sorteo` allowing admins to list/export giveaway participants (JSON or CSV) and batch-register entries (e.g., from Instagram).

## Interface
- `[route.ts:GET]` — Lists `giveawayEntry` records for `SORTEO_CONFIG.campaignSlug` with computed `referralsCount`, `extraChances`, and `totalChances`; returns CSV attachment when `?format=csv`
- `[route.ts:POST]` — Accepts a single entry or `{ entries: AdminSorteoEntryInput[] }` (1–200 items) and returns `{ ok, createdCount, skippedCount, created, skipped }` with HTTP 201

## Invariants
- `[route.ts:GET]` — Requires a valid admin session via `requireAdminSession()`; limits query to `take: 2000`
- `[route.ts:POST]` — Requires a valid admin session via `requireAdminSession()`; enforces batch size `1..200`, deduplicates by `(campaignSlug, email)` and in-batch normalized WhatsApp
- `[route.ts:escapeCsvCell]` — Prefixes formula-leading characters (`=`, `+`, `-`, `@`, `\t`, `\r`) with `'` to prevent CSV formula injection

## Side Effects
- `[route.ts:GET]` — Queries `prisma.giveawayEntry.findMany`
- `[route.ts:POST]` — Queries and inserts `prisma.giveawayEntry` records with generated unique `referralCode`

## Verification
- Run: `pnpm test`
