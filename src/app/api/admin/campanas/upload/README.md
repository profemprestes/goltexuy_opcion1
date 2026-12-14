# Admin Campaign Image Upload API

## Overview
REST route handler for `/api/admin/campanas/upload` that validates and stores campaign reference images in Vercel Blob or returns a base64 data URL fallback.

## Interface
- `[route.ts:POST]` — `POST` handler accepting `multipart/form-data` with `file` and returning `{ url }` with HTTP 201

## Invariants
- `[route.ts:POST]` — Requires a valid admin session via `requireAdminSession()`
- `[route.ts:ALLOWED_MIME_TYPES]` — Only accepts `image/webp`, `image/png`, `image/jpeg`, `image/jpg`
- `[route.ts:MAX_FILE_BYTES]` — Rejects files larger than `3 * 1024 * 1024` bytes (3 MB) with HTTP 400

## Side Effects
- `[route.ts:POST]` — Uploads image bytes to Vercel Blob under `campanas/` when `BLOB_READ_WRITE_TOKEN` is set; otherwise encodes as a `data:` URI

## Verification
- Run: `pnpm test`
