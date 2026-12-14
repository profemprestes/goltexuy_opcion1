# Catalog Subcomponents (`src/components/catalog`)

## Overview
Modular filter, toolbar, active-chip, pagination, and option-constant building blocks used by the catalog view (`/catalogo`).

## Interface
- `[src/components/catalog/catalog-constants.ts:SortOption]` — Exported union `'popular' | 'price-asc' | 'price-desc' | 'newest' | 'retro'`.
- `[src/components/catalog/catalog-constants.ts:PRODUCT_TYPE_OPTIONS]` — Exported option list (`{ id: ProductType; label: string }[]`).
- `[src/components/catalog/catalog-constants.ts:SPORT_OPTIONS]` — Exported option list (`{ id: SportId; label: string }[]`).
- `[src/components/catalog/catalog-constants.ts:COLLECTION_OPTIONS]` — Exported option list (`{ id: CollectionId; label: string }[]`).
- `[src/components/catalog/catalog-constants.ts:TRENDING_TAGS]` — Exported quick-search tags (`{ label: string; query: string }[]`).
- `[src/components/catalog/catalog-constants.ts:EDITION_OPTIONS]` — Exported edition filter options (`{ id: EditionType; label: string }[]`).
- `[src/components/catalog/catalog-constants.ts:SIZE_OPTIONS]` — Exported `JerseySize[]` (`'S' | 'M' | 'L' | 'XL' | 'XXL' | '3XL' | 'Kids'`).
- `[src/components/catalog/CatalogActiveChips.tsx:CatalogActiveChips]` — Active filter chips bar accepting `CatalogActiveChipsProps`.
- `[src/components/catalog/CatalogFilters.tsx:CatalogFilters]` — Desktop sidebar and mobile filter drawer accepting `CatalogFiltersProps`.
- `[src/components/catalog/CatalogPagination.tsx:CatalogPagination]` — Pagination/load-more footer accepting `CatalogPaginationProps`.
- `[src/components/catalog/CatalogToolbar.tsx:CatalogToolbar]` — Result count, sort selector, grid/list toggle, mobile filter button, and active chips toolbar accepting `CatalogToolbarProps`.

## Invariants
- `[src/components/catalog/CatalogActiveChips.tsx:CatalogActiveChips]` Search chip renders only when `searchQuery.trim()` is truthy; `'Limpiar todos'` renders only when `activeFilterCount > 0`. Chip labels look up `PRODUCT_TYPE_OPTIONS`, `SPORT_OPTIONS`, and `COLLECTION_OPTIONS`, falling back to raw ID if missing.
- `[src/components/catalog/CatalogFilters.tsx:FilterStackContent]` Price range slider enforces `min={690}` and `step={100}` in UYU (`$690` minimum display).
- `[src/components/catalog/CatalogFilters.tsx:FilterStackContent]` Size buttons toggle off when already selected (`onSelectSize(active ? null : sz)`); `'Kids'` renders as `'Niños / Kids'` with `col-span-2`.
- `[src/components/catalog/CatalogFilters.tsx:CatalogFilters]` Mobile filter drawer (`role='dialog'`, `aria-modal='true'`, `lg:hidden`) renders only when `isMobileOpen` is `true`; `'Limpiar'` renders only when `activeFilterCount > 0`.
- `[src/components/catalog/CatalogFilters.tsx:FilterStackContent]` WhatsApp help link targets `https://wa.me/${WHATSAPP_PHONE}` with `target='_blank'` and `rel='noopener noreferrer'`.
- `[src/components/catalog/CatalogPagination.tsx:CatalogPagination]` Previous button is permanently disabled and page indicator is fixed at `'1'` (`aria-current='page'`); `'Cargar más camisetas'` renders only when `visibleLimit < totalFiltered`, otherwise `'Catálogo completo cargado'`.
- `[src/components/catalog/CatalogToolbar.tsx:CatalogToolbar]` Mobile filter badge renders only when `activeFilterCount > 0`; sort `<select>` restricts options to `SortOption`.

## Side Effects
- `[src/components/catalog/CatalogFilters.tsx:CatalogFilters]` `useEffect` attaches a `'keydown'` listener to `window` while `isMobileOpen` is `true` to invoke `onCloseMobile()` on `Escape`, and removes it on cleanup.

## Verification
- Run: `pnpm test`
