# Admin Images Upload API

## Overview
REST route handler for `/api/admin/images` that validates and uploads product images associated with a product UID.

## Interface
- `[route.ts:POST]` — `POST` handler accepting `multipart/form-data` (`file`, `productUid`, optional `isCover`) and returning `{ image }` with HTTP 201

## Invariants
- `[route.ts:POST]` — Requires a valid admin session via `requireAdminSession()`
- `[route.ts:POST]` — Requires `file` to be a `File` instance, `productUid` to be a non-empty string, and `file.size <= 4 * 1024 * 1024` (4 MB)

## Side Effects
- `[route.ts:POST]` — Stores the uploaded product image via `uploadAdminProductImage()`

## Verification
- Run: `pnpm test`
