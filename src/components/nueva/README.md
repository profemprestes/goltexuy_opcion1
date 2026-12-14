# Home Sections (`src/components/nueva`)

## Overview
Modular client-side landing-page sections composed by `HomeView`: hero showcase/giveaway stage, interactive category card stack, featured filterable catalog, teams marquee ticker, height-based size guide, WhatsApp quick-order form, reviews, trust strip, recently viewed history, and FAQ accordion.

## Interface
- `[src/components/nueva/NuevaHeroStage.tsx:NuevaHeroStage]` — Hero stage accepting `{ showcaseProducts: Product[], totalCount?: number, immediateCount?: number, sorteoCount?: number, sorteoClosed?: boolean, defaultHeroMode?: 'sorteo' | 'productos' }`.
- `[src/components/nueva/NuevaCategoryBento.tsx:NuevaCategoryBento]` — Interactive draggable/auto-rotating category card stack (no props).
- `[src/components/nueva/NuevaFeaturedCatalog.tsx:HomeFilterTab]` — Exported union `'todos' | 'ofertas' | 'la-celeste' | 'clubes-uy' | 'internacionales' | 'retro' | 'shorts-conjuntos'`.
- `[src/components/nueva/NuevaFeaturedCatalog.tsx:NuevaFeaturedCatalog]` — Filterable featured catalog section accepting `{ products: Product[], featuredProducts: Product[] }`.
- `[src/components/nueva/NuevaTeamsTicker.tsx:NuevaTeamsTickerProps]` — Internal props interface `{ products: Product[] }`.
- `[src/components/nueva/NuevaTeamsTicker.tsx:NuevaTeamsTicker]` — Pauseable marquee ticker of `/producto/${product.slug}` links.
- `[src/components/nueva/NuevaSizeGuide.tsx:NuevaSizeGuide]` — Size guide (`#guia-talles`) with version cards, garment tabs, and height slider (no props).
- `[src/components/nueva/NuevaWhatsAppOrderSection.tsx:NuevaWhatsAppOrderSection]` — Purchase steps (`#como-comprar`) and WhatsApp quick-inquiry form (no props).
- `[src/components/nueva/NuevaReviewsSection.tsx:NuevaReviewsSection]` — Customer reviews grid with `JerseyImage` avatars (no props).
- `[src/components/nueva/NuevaTrustStrip.tsx:NuevaTrustStrip]` — Four-item trust `<dl>` strip (no props).
- `[src/components/nueva/NuevaRecentlyViewedSection.tsx:NuevaRecentlyViewedSection]` — Recently viewed products grid accepting `{ recentlyViewedProducts: Product[] }`.
- `[src/components/nueva/NuevaFaqSection.tsx:NuevaFaqSection]` — Single-open FAQ accordion (no props).

## Invariants
- `[src/components/nueva/NuevaHeroStage.tsx:NuevaHeroStage]` `heroMode` initializes to `'sorteo'` when `showcaseProducts.length === 0` regardless of `defaultHeroMode`, and falls back to `'sorteo'` when `!featuredProduct`; `safeIndex` clamps to `0` if out of bounds; numeric counts render only when both `immediateCount` and `totalCount` are numbers; product tablist wraps circularly on `ArrowRight`/`ArrowLeft` and jumps on `Home`/`End`.
- `[src/components/nueva/NuevaCategoryBento.tsx:NuevaCategoryBento]` `sendTopCardToBack` leaves stack unchanged when `prev.length <= 1`; `3800ms` auto-rotation pauses when `isPaused`, `drag.active`, or `prefers-reduced-motion: reduce`; `handlePointerDown` ignores `<a>`/`<button>` targets; `handlePointerEnd` rotates only when `dist > 110 || dist < 6`; `rotX`/`rotY` clamp to `[-22, 22]` and `baseOpacity` floors at `0.45`.
- `[src/components/nueva/NuevaFeaturedCatalog.tsx:NuevaFeaturedCatalogInner]` `'ofertas'` tab is included only when a product has `originalPriceUYU > priceUYU`; initial `?tab=` falls back to `'todos'` if invalid; `visibleProducts` uses `featuredProducts` when query is empty and `activeTab === 'todos'` (else `products`), capped at `8` items.
- `[src/components/nueva/NuevaTeamsTicker.tsx:NuevaTeamsTicker]` Filters out `/images/jersey-placeholder.svg` (falling back to all products if `< 6` remain), caps at `12` items, returns `null` if empty, sets `--ticker-duration` to `Math.max(22, carouselProducts.length * 2.6).toFixed(1) + 's'`, and marks duplicated `<ul>` `aria-hidden="true"`.
- `[src/components/nueva/NuevaSizeGuide.tsx:NuevaSizeGuide]` Height slider is bounded to `[155, 200]` (`step={1}`, default `176`), formatted to 2 decimals (`es-UY`) and mapped via `getRecommendedSizeByHeight`; tablist supports `ArrowRight`/`ArrowLeft`/`Home`/`End`.
- `[src/components/nueva/NuevaWhatsAppOrderSection.tsx:handleSubmit]` Uses `noValidate` and requires non-empty `modelQuery.trim()` before tracking or opening WhatsApp; defaults `selectedSize='M'`, `zone='Montevideo'`.
- `[src/components/nueva/NuevaReviewsSection.tsx:NuevaReviewsSection]` Google Reviews link renders only when `GOOGLE_REVIEWS_URL.startsWith('http')`; first card spans `md:col-span-2`; all reviews display 5 stars.
- `[src/components/nueva/NuevaRecentlyViewedSection.tsx:NuevaRecentlyViewedSection]` Clear button and grid render only when `recentlyViewedProducts.length > 0`.
- `[src/components/nueva/NuevaFaqSection.tsx:NuevaFaqSection]` `openIndex` initializes to `0` and allows at most one item open at a time.

## Side Effects
- `[src/components/nueva/NuevaCategoryBento.tsx:useEffect]` Registers a `3800ms` `window.setInterval` and calls `setPointerCapture` on pointer down.
- `[src/components/nueva/NuevaFeaturedCatalog.tsx:syncUrlParams]` Calls `window.history.replaceState(null, '', nextUrl)` to sync `?tab=` and `?q=`.
- `[src/components/nueva/NuevaHeroStage.tsx:handleHeroAddToCart]` Calls `recordRecentlyViewed(product.id)` and `addToCart({ ..., openDrawer: true })` via `StoreContext`, and `.focus()` on tab refs during keyboard navigation.
- `[src/components/nueva/NuevaTeamsTicker.tsx:NuevaTeamsTicker]` Calls `recordRecentlyViewed(product.id)` on product link click.
- `[src/components/nueva/NuevaSizeGuide.tsx:NuevaSizeGuide]` Calls `tabRefs.current[nextIdx]?.focus()` on tab keyboard navigation.
- `[src/components/nueva/NuevaWhatsAppOrderSection.tsx:handleSubmit]` Calls `trackZernioEvent('Lead', ...)` and `window.open(url, '_blank', 'noopener,noreferrer')` (or focuses `modelInputRef` if empty).
- `[src/components/nueva/NuevaRecentlyViewedSection.tsx:NuevaRecentlyViewedSection]` Calls `clearRecentlyViewed()` on clear click.

## Verification
- Run: `pnpm test`
