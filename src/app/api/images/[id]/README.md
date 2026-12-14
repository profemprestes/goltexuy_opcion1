# Public Product Image API

## Overview
REST route handler for `/api/images/[id]` that serves binary product images from the database with ETag support, safely redirects allowlisted external URLs, or falls back to the placeholder image.

## Interface
- `[route.ts:GET]` — `GET` handler accepting `params: { id: string }` and returning binary image bytes, HTTP 304, HTTP 307 redirect, or placeholder redirect

## Invariants
- `[route.ts:GET]` — Rejects missing or `> 120`-char `id` values by redirecting to `PLACEHOLDER_IMAGE_SRC`
- `[route.ts:SAFE_ALLOWED_HOSTS]` — External redirects are restricted to `https:` URLs on `picsum.photos` or `lh3.googleusercontent.com`
- `[route.ts:GET]` — Downgrades SVG MIME types to `application/octet-stream` and enforces `X-Content-Type-Options: nosniff` and `Content-Security-Policy: default-src 'none'; sandbox`

## Side Effects
- `[route.ts:GET]` — Queries image data via `getPublicProductImage(id)`

## Verification
- Run: `pnpm test`
