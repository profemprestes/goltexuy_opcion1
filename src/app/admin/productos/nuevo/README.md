# Admin New Product Route

## Overview
App Router page for `/admin/productos/nuevo` that loads available public `/nuevas` images and renders the product creation form.

## Interface
- `[page.tsx:dynamic]` — Route segment config set to `'force-dynamic'`
- `[page.tsx:AdminNewProductPage]` — Async Server Component fetching `getPublicNuevasImages()` and rendering `<AdminProductForm mode="create" />`

## Invariants
- `[page.tsx:dynamic]` — Page is always dynamically rendered on request (`'force-dynamic'`)

## Side Effects
- `[page.tsx:AdminNewProductPage]` — Reads public `/nuevas` image list via `getPublicNuevasImages()`

## Verification
- Run: `pnpm test`
