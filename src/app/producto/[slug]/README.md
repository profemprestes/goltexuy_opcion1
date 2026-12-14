# Product Detail Route

## Overview
App Router dynamic page and loading skeleton for `/producto/[slug]`, rendering SEO metadata and `<ProductDetailView />`.

## Interface
- `[loading.tsx:ProductDetailLoading]` — Loading skeleton UI with `aria-busy="true"` for gallery and purchase controls
- `[page.tsx:dynamic]` — Route segment config set to `'force-dynamic'`
- `[page.tsx:generateMetadata]` — Async metadata generator setting title, description, canonical URL, OpenGraph, and `robots: { index: false, follow: true }` (or `index: false, follow: false` when missing)
- `[page.tsx:ProductDetailPage]` — Async Server Component fetching product by `slug` and all active products, rendering `<ProductDetailView />` inside `<Suspense>`

## Invariants
- `[page.tsx:dynamic]` — Always dynamically rendered (`'force-dynamic'`)
- `[page.tsx:ProductDetailPage]` — Calls `notFound()` when `getProductBySlugFromDB(slug)` returns null/undefined

## Side Effects
- `[page.tsx:generateMetadata]` — Queries `getProductBySlugFromDB(slug)`
- `[page.tsx:ProductDetailPage]` — Queries `getProductBySlugFromDB(slug)` and `getActiveProducts()`, and may invoke `notFound()`

## Verification
- Run: `pnpm test`
