# Private Blob Proxy API

## Overview
REST route handler for `/api/blob/[...path]` that streams private Vercel Blob assets with ETag caching, strict security headers, and placeholder fallback.

## Interface
- `[route.ts:GET]` — `GET` handler accepting `params: { path: string[] }` and streaming the blob or redirecting (HTTP 307) to `PLACEHOLDER_IMAGE_SRC`

## Invariants
- `[route.ts:GET]` — Strips `.` and `..` path segments and rejects empty or `> 500`-char pathnames by redirecting to `PLACEHOLDER_IMAGE_SRC`
- `[route.ts:GET]` — Downgrades SVG MIME types (`contentType.includes("svg")`) to `application/octet-stream` and sets `X-Content-Type-Options: nosniff` and `Content-Security-Policy: default-src 'none'; sandbox`

## Side Effects
- `[route.ts:GET]` — Fetches blob stream/metadata via `getPrivateBlobByPathname(pathname, ifNoneMatch)`

## Verification
- Run: `pnpm test`
