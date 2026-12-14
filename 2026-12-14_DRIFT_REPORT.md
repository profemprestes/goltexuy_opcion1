# EGM Drift Report — 2026-12-14

Audit of generated and updated `README.md` contracts against the current `D:\repositorios\goltexuy_opcion1` codebase.

## README.md

* **[Medium] Missing Routes**: The "Rutas principales de la aplicación" table omits `/admin/campanas`, `/admin/campanas/cargar`, and `/og-image`.
  * Design: `README.md:50-61` lists `/admin`, `/admin/productos/nuevo`, `/admin/productos/[uid]` and other routes without `/admin/campanas`, `/admin/campanas/cargar`, or `/og-image`.
  * Code: `src/app/admin/campanas/page.tsx:1`, `src/app/admin/campanas/cargar/page.tsx:1`, `src/app/og-image/page.tsx:1`.
  * Priority: Developers looking up admin or utility App Router pages in the root README will miss the campaign management routes.
  * Proposed action: Design correction

* **[Medium] Missing API Endpoints**: The "Endpoints de API" table omits the three `/api/admin/campanas*` route handlers.
  * Design: `README.md:88-110` lists `/api/admin/*` endpoints up to `/api/admin/subscribers`, omitting `/api/admin/campanas`, `/api/admin/campanas/[id]`, and `/api/admin/campanas/upload`.
  * Code: `src/app/api/admin/campanas/route.ts:9,24` (`GET`/`POST`), `src/app/api/admin/campanas/[id]/route.ts:5` (`DELETE`), `src/app/api/admin/campanas/upload/route.ts:14` (`POST`).
  * Priority: API consumers and maintainers cannot discover the admin campaign endpoints from the root API table.
  * Proposed action: Design correction

* **[Low] Stale Project Structure Tree**: The "Estructura del proyecto" tree omits `CampaignPrompt` from `prisma/schema.prisma`, lists a nonexistent `public/portadas/` directory (omitting `fondos/`, `iconos/`, `referencias/`), and omits `src/hooks/`, `src/types/`, `src/auth.ts`, and `src/proxy.ts` from the `src/` block.
  * Design: `README.md:68-82` (`# Modelos: Product, ... GiveawayEntry`, `nuevas/, portadas/, images/`, and `src/` subdirectories).
  * Code: `prisma/schema.prisma:258` (`model CampaignPrompt`), `public/` (`fondos`, `iconos`, `images`, `logos`, `nuevas`, `referencias`), and `src/` (`src/hooks/use-mobile.ts`, `src/types/next-auth.d.ts`, `src/auth.ts`, `src/proxy.ts`).
  * Priority: Minor documentation inconsistency within the root README tree (partially mitigated by the EGM Blueprint section below it).
  * Proposed action: Design correction

## src/components/README.md

* **[Medium] Unverified claim**: `HomeView` is documented as composing `HomeSorteoModal` from `./sorteo/README.md`, but `HomeView.tsx` does not import or render `HomeSorteoModal`.
  * Design: `src/components/README.md:7` states `HomeView` is "composing sections from `./nueva/README.md` and `HomeSorteoModal` from `./sorteo/README.md`."
  * Code: `src/components/HomeView.tsx:1-84` only imports and renders sections from `./nueva/` (and does not import or render `HomeSorteoModal`).
  * Priority: Medium impact because it misleads agents about where the home giveaway modal is mounted.
  * Proposed action: Design correction

* **[Medium] Wrong invariant**: `JerseyImage` is documented as setting `unoptimized` when `priority` is `true`, whereas `unoptimized` comes from `classifyImageSrc(src)`.
  * Design: `src/components/README.md:35` states "`JerseyImage` ... sets `unoptimized` and `fetchPriority="high"` when `priority` is `true`."
  * Code: `src/components/JerseyImage.tsx:28,69-70` sets `const { valid, unoptimized } = classifyImageSrc(src);`, `fetchPriority={priority ? 'high' : undefined}`, and `unoptimized={unoptimized}`.
  * Priority: Medium impact because it misstates image optimization behavior for priority images.
  * Proposed action: Design correction

## src/app/README.md

* **[Low] Missing component mention**: `RootLayout` also renders `<ScrollToTop />` inside `<StoreProvider>`, which is omitted from the `RootLayout` component list.
  * Design: `src/app/README.md:8` lists `AuthProvider`, `ThemeProvider`, `StoreProvider`, `<Header />`, `<Footer />`, `<StoreOverlays />`, `<MobileBottomNav />`, `<ZernioTracker />`, and `<MetaPixelTracker />`.
  * Code: `src/app/layout.tsx:129-131` mounts `<ScrollToTop />` inside `<Suspense>` before `<Header />`.
  * Priority: Minor documentation omission with no functional impact.
  * Proposed action: Design correction

## src/components/auth/README.md

* **[Low] Wrong symbol visibility**: Three props interfaces are documented as exported when they are module-private.
  * Design: `src/components/auth/README.md:10,14,16` lists `AuthCardProps`, `GoogleSignInButtonProps`, and `LoginFormProps` as "Exported props interface".
  * Code: `src/components/auth/AuthCard.tsx:8`, `src/components/auth/GoogleSignInButton.tsx:7`, and `src/components/auth/LoginForm.tsx:12` declare those interfaces without `export`.
  * Priority: Low impact because consumers use the exported components directly, though type-only imports of those props interfaces would fail.
  * Proposed action: Design correction

## src/components/nueva/README.md

* **[Low] Wrong symbol visibility**: `NuevaTeamsTickerProps` is documented as an exported props interface, but it is not exported.
  * Design: `src/components/nueva/README.md:11` lists `[src/components/nueva/NuevaTeamsTicker.tsx:NuevaTeamsTickerProps] — Exported props interface { products: Product[] }.`
  * Code: `src/components/nueva/NuevaTeamsTicker.tsx:10-12` declares `interface NuevaTeamsTickerProps` without `export`.
  * Priority: Low impact because `NuevaTeamsTicker` is imported without needing the props type externally.
  * Proposed action: Design correction

## docs/README.md

* **[Low] Missing coverage**: `docs/README.md` only documents the `referencia` subdirectory and omits `agents/`, `media-catalog/` (gitignored), `migracion/` (gitignored), `superpowers/` (non-code), and root documentation/data files in `docs/`.
  * Design: `docs/README.md:6-7` lists only `- [referencia](./referencia/README.md)` under `Subdirectories & Boundaries`.
  * Code: `docs/` contains `agents/`, `media-catalog/`, `migracion/`, `superpowers/`, and root docs/data files (`DESIGN.md`, `BRAND_CONTEXT.md`, `WEBSITE.md`, `db-export.json`).
  * Priority: Low operational impact because the gitignored/non-code subdirectories were pruned by `egm-bootstrap`, though `docs/README.md` is incomplete as a human directory index.
  * Proposed action: Design correction

## docs/referencia/README.md

* **[Low] Missing coverage**: `docs/referencia/README.md` does not mention `globals.css` or `product_template.csv` present in `docs/referencia/`.
  * Design: `docs/referencia/README.md:6-17` lists interfaces for `.tsx` files without mentioning `globals.css` or `product_template.csv`.
  * Code: `docs/referencia/globals.css` and `docs/referencia/product_template.csv` exist on disk.
  * Priority: Low impact since these are static reference assets rather than exported TypeScript symbols.
  * Proposed action: Design correction

## src/README.md
No drift detected.

## src/context/README.md
No drift detected.

## src/hooks/README.md
No drift detected.

## src/types/README.md
No drift detected.

## src/lib/README.md
No drift detected.

## scripts/README.md
No drift detected.

## prisma/README.md
No drift detected.

## prisma/migrations/README.md
No drift detected.

## src/app/admin/* README.md (6 files)
No drift detected.

## src/app/api/* README.md (21 files)
No drift detected.

## src/app/* Storefront, Auth & Asset Route README.md (sampled)
No drift detected.

## src/components/admin/README.md
No drift detected.

## src/components/catalog/README.md
No drift detected.

## src/components/checkout/README.md
No drift detected.

## src/components/sorteo/README.md
No drift detected.

## src/components/ui/README.md
No drift detected.
