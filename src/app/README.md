# App Router Root (`src/app`)

## Overview
Next.js App Router root directory defining the global HTML shell, providers, home page, loading skeleton, `robots.txt`, `sitemap.xml`, and all storefront, auth, admin, and API route subtrees.

## Interface
- `[layout.tsx:metadata]` — Root metadata (`metadataBase: https://goltexuy.vercel.app`, OpenGraph, Twitter card, Apple Web App, Google verification)
- `[layout.tsx:RootLayout]` — Root layout configuring Google Fonts (`Syne`, `Plus_Jakarta_Sans`, `JetBrains_Mono`), `AuthProvider`, `ThemeProvider`, `StoreProvider`, `<ScrollToTop />`, `<Header />`, `<Footer />`, `<StoreOverlays />`, `<MobileBottomNav />`, `<ZernioTracker />`, and `<MetaPixelTracker />`
- `[loading.tsx:HomeLoading]` — Home page loading skeleton with `aria-busy="true"`
- `[page.tsx:dynamic]` — Route segment config set to `'force-dynamic'`
- `[page.tsx:HomePage]` — Async Server Component fetching giveaway participant count and active products to render `<HomeView />`
- `[robots.ts:robots]` — Generates `/robots.txt` disallowing `/admin`, `/api/`, `/checkout`, `/cuenta`, `/login`, `/registro`, `/recuperar-contrasena`, `/restablecer-contrasena`, and `/og-image`
- `[sitemap.ts:sitemap]` — Generates `/sitemap.xml` for `/` and `/catalogo`
- Subdirectories:
  - `./admin/README.md` — Admin dashboard, product CRUD, and campaign prompts (`/admin`)
  - `./api/README.md` — REST API route handlers (`/api/*`)
  - `./catalogo/README.md` — Catalog page and loading skeleton (`/catalogo`)
  - `./checkout/README.md` — Checkout and WhatsApp handoff page (`/checkout`)
  - `./condiciones/README.md` — Terms of Service page (`/condiciones`)
  - `./contacto/README.md` — Contact and WhatsApp support page (`/contacto`)
  - `./cuenta/README.md` — Authenticated customer account dashboard (`/cuenta`)
  - `./db-uploads/README.md` — Legacy database-stored product image route (`/db-uploads/[...path]`)
  - `./login/README.md` — User sign-in page (`/login`)
  - `./og-image/README.md` — Open Graph image capture page (`/og-image`)
  - `./privacidad/README.md` — Privacy Policy page (`/privacidad`)
  - `./producto/README.md` — Dynamic product detail routes (`/producto/[slug]`)
  - `./recuperar-contrasena/README.md` — Password recovery request page (`/recuperar-contrasena`)
  - `./registro/README.md` — Customer registration page (`/registro`)
  - `./restablecer-contrasena/README.md` — Password reset confirmation page (`/restablecer-contrasena`)
  - `./sorteo/README.md` — Giveaway landing page and legal rules (`/sorteo`, `/sorteo/bases`)

## Invariants
- `[layout.tsx:RootLayout]` — Calls `validateEnv()` at module evaluation time before rendering
- `[page.tsx:dynamic]` — Home page is always dynamically rendered (`'force-dynamic'`) and falls back to `rawCount = 0` if `prisma.giveawayEntry.count` fails

## Side Effects
- `[layout.tsx:RootLayout]` — Executes `validateEnv()` at startup and mounts client analytics trackers (`<ZernioTracker />`, `<MetaPixelTracker />`)
- `[page.tsx:HomePage]` — Queries `prisma.giveawayEntry.count` and `getActiveProducts()`

## Verification
- Run: `pnpm test`
