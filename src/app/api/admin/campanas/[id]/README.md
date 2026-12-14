# Admin Campaign Prompt Item API

## Overview
REST route handler for `/api/admin/campanas/[id]` to delete a saved campaign prompt by ID.

## Interface
- `[route.ts:DELETE]` — `DELETE` handler accepting `context: { params: Promise<{ id: string }> }` and returning `{ ok: true }` or JSON error

## Invariants
- `[route.ts:DELETE]` — Requires a valid admin session via `requireAdminSession()` before processing
- `[route.ts:DELETE]` — Rejects empty/whitespace-only `id` with HTTP 400

## Side Effects
- `[route.ts:DELETE]` — Deletes the campaign prompt record via `deleteCampaignPrompt(id.trim())`

## Verification
- Run: `pnpm test`
