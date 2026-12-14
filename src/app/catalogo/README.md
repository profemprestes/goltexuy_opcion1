# Catalog Route

## Overview
App Router page and loading skeleton for `/catalogo`, loading active products server-side and rendering `<CatalogView />`.

## Interface
- `[loading.tsx:CatalogLoading]` — Loading skeleton UI for header, filter bar, and 6-card product grid
- `[page.tsx:dynamic]` — Route segment config set to `'force-dynamic'`
- `[page.tsx:metadata]` — Page metadata with canonical `/catalogo`
- `[page.tsx:CatalogoPage]` — Async Server Component fetching `getActiveProducts()` and rendering `<CatalogView />` inside `<Suspense>`

## Invariants
- `[page.tsx:dynamic]` — Always dynamically rendered (`'force-dynamic'`)

## Side Effects
- `[page.tsx:CatalogoPage]` — Queries active products via `getActiveProducts()`

## Verification
- Run: `pnpm test`
