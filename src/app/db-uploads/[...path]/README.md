# DB Uploads Asset Route

## Overview
Legacy/direct `/db-uploads/[...path]` route handler serving active `ProductImage` binary records by URL path or falling back to the local SVG placeholder.

## Interface
- `[route.ts:GET]` — `GET` handler accepting `params: { path: string[] }` and returning image bytes or `public/images/jersey-placeholder.svg`

## Invariants
- `[route.ts:GET]` — Only serves images where `product: { active: true }`
- `[route.ts:GET]` — Downgrades SVG MIME types to `application/octet-stream` and sets `X-Content-Type-Options: nosniff` and `Content-Security-Policy: default-src 'none'; sandbox`

## Side Effects
- `[route.ts:GET]` — Queries `prisma.productImage.findFirst` and reads `public/images/jersey-placeholder.svg` into module-level `cachedPlaceholderSvg` on fallback

## Verification
- Run: `pnpm test`
