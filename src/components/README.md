# Storefront & Shared Components (`src/components`)

## Overview
Root UI layer for Goltex.uy containing storefront views (`HomeView`, `CatalogView`, `ProductDetailView`, `CheckoutView`, `ContactView`), global chrome and overlays (`Header`, `Footer`, `MobileBottomNav`, `CartDrawer`, `StoreModals`, `StoreOverlays`, `ScrollToTop`), shared display primitives (`GoltexLogo`, `JerseyImage`, `ProductCard`), analytics trackers (`MetaPixelTracker`, `ZernioTracker`), and links to specialized component subpackages.

## Interface
- `[src/components/HomeView.tsx:HomeView]` — Home page orchestrator accepting `{ products?: Product[], sorteoCount?: number, sorteoClosed?: boolean }`, composing sections from `./nueva/README.md`.
- `[src/components/CatalogView.tsx:CatalogView]` — Client catalog view accepting `{ products?: Product[] }` and composing filter/toolbar/pagination subcomponents from `./catalog/README.md`.
- `[src/components/ProductDetailView.tsx:ProductDetailView]` — Client product detail view accepting `{ product: Product; products?: Product[] }`.
- `[src/components/ProductCard.tsx:ProductCard]` — Reusable product card accepting `ProductCardProps` (`product: Product`, `variant?: 'home' | 'catalog'`, `viewMode?: 'grid' | 'list'`).
- `[src/components/CheckoutView.tsx:CheckoutView]` — 4-step checkout flow (`CheckoutStep = 1 | 2 | 3 | 4`) composing `CheckoutEditModal` and `CheckoutSuccessView` from `./checkout/README.md`.
- `[src/components/CartDrawer.tsx:CartDrawer]` — Slide-over cart drawer reading `StoreContext` (`useStore()`).
- `[src/components/ContactView.tsx:ContactView]` — Client `/contacto` view with inquiry form, WhatsApp/email handoff, and FAQ accordion.
- `[src/components/Header.tsx:Header]` — Sticky site header with navigation, search, theme toggle, cart/favorites triggers, and `UserAccountMenu` from `./auth/README.md`.
- `[src/components/Footer.tsx:Footer]` — Site footer displaying logistics agencies, payment trust labels, and WhatsApp contact info.
- `[src/components/MobileBottomNav.tsx:MobileBottomNav]` & `[src/components/MobileBottomNav.tsx:isMobileBottomNavSuppressed]` — Mobile bottom navigation bar and route suppression helper.
- `[src/components/StoreModals.tsx:StoreModals]` — Favorites and account modals (`role="dialog"`, `aria-modal="true"`).
- `[src/components/StoreOverlays.tsx:StoreOverlays]` — Client overlay wrapper dynamically loading `CartDrawer` and `StoreModals` with `{ ssr: false }`.
- `[src/components/GoltexLogo.tsx:GoltexLogo]` — Brand logo component accepting `GoltexLogoProps` (`variant?: 'horizontal' | 'circular'`, `surface?: 'dark' | 'light' | 'mono'`, `alt?`, `className?`, `priority?`, `sizes?`).
- `[src/components/JerseyImage.tsx:JerseyImage]` — Resilient `next/image` wrapper accepting `JerseyImageProps` (`src`, `alt`, `className?`, `fallbackTitle?`, `priority?`, `sizes?`, `compact?`).
- `[src/components/ScrollToTop.tsx:ScrollToTop]` — Client scroll-reset helper on route/query changes.
- `[src/components/MetaPixelTracker.tsx:MetaPixelTracker]` — Meta Pixel script and page-view tracker.
- `[src/components/ZernioTracker.tsx:ZernioTracker]` — Zernio analytics script loader.
- Subdirectories:
  - `./admin/README.md` — Admin dashboard, orders panel, product form, image picker, and campaign prompt tools.
  - `./auth/README.md` — Authentication forms, accessible validation hook, session provider, account menu, and account dashboard.
  - `./catalog/README.md` — Catalog constants, filters, active chips, toolbar, and pagination.
  - `./checkout/README.md` — Checkout customization modal and order confirmation view.
  - `./nueva/README.md` — Modular landing-page sections rendered by `HomeView`.
  - `./sorteo/README.md` — Giveaway registration card, landing view, and home modal.
  - `./ui/README.md` — Shared `Badge`, `Button`, and `Input` primitives.

## Invariants
- `[src/components/Header.tsx:useIsClient]` & `[src/components/MobileBottomNav.tsx:MobileBottomNav]` Use `useSyncExternalStore` (`false` on SSR, `true` on client) so favorites/cart counts render only when `isClient && isHydrated`; `MobileBottomNav` is suppressed on `/admin`, `/producto`, `/checkout`, `/login`, `/registro`, `/recuperar-contrasena`, and `/restablecer-contrasena`.
- `[src/components/JerseyImage.tsx:JerseyImage]` Classifies `src` via `classifyImageSrc(src)` to derive `{ valid, unoptimized }`, renders a `Shield` fallback when `!valid || failedSrc === src`, passes `unoptimized={unoptimized}`, and sets `fetchPriority="high"` when `priority` is `true`.
- `[src/components/GoltexLogo.tsx:LOGO_DIMENSIONS]` Enforces fixed intrinsic dimensions: `horizontal` (`2512x816`, `defaultSizes: '200px'`) and `circular` (`1600x1600`, `defaultSizes: '48px'`).
- `[src/components/CatalogView.tsx:CatalogView]` `CatalogViewInner` is keyed by `searchParams.toString()` (`key={searchKey}`) to reinitialize filter state on URL changes; `initialVisibleLimit` floors at `9`, `maxCatalogPrice` floors at `4500`, and `mapLegacyCompRedirect` maps legacy `?comp=` values deterministically.
- `[src/components/CartDrawer.tsx:CartDrawer]` Free-shipping progress `scaleX` clamps to `[0, 1]`, decrement disables at `quantity <= 1`, checkout disables when `cartItems.length === 0`, and cross-sell excludes cart items and placeholder images (capped at `2`).
- `[src/components/ProductCard.tsx:ProductCard]` Derives `selectedSize` from `sizeSelection.productId === product.id`, falls back to `DEFAULT_JERSEY_SIZES` when empty, and computes `hasSale` only when `originalPriceUYU > priceUYU`.
- `[src/components/ProductDetailView.tsx:ProductDetailView]` Resets `activeImageIdx`, `selectedSize`, and `selectedVersion` during render when `product.id !== prevProductId`; clamps `quantity` to `[1, 10]`; disables sizes not in `product.sizes`; computes `relatedProducts` (max `4`) by club/collection score.
- `[src/components/CheckoutView.tsx:CheckoutView]` `step` resolves to `4` when `confirmedOrder` is non-null, else `urlStep` (`1 | 2 | 3` from `?step=`, `1` on SSR); `'pickup'` is disabled and forced to `'dac'` when `department !== 'montevideo'`; `handleStep2Submit` requires valid `fullName`, `email`, `phone` (`>= 8` digits), and `address` (when `shippingMethod !== 'pickup'`); `handleConfirmOrder` guards against `isSubmittingOrder`, empty cart, or missing contact fields and requires `res.ok && data?.order?.orderCode`.
- `[src/components/ContactView.tsx:validateForm]` Requires non-empty trimmed `name` and `message` before WhatsApp, `mailto:`, or copy actions.
- `[src/components/HomeView.tsx:HomeView]` Prioritizes non-placeholder images for `featuredProducts` (max `8`), slices `3` for `heroShowcase`, and `4` for `recentlyViewedProducts`.
- `[src/components/ScrollToTop.tsx:ScrollToTop]` Skips scroll reset when `window.location.hash` is present.
- `[src/components/MetaPixelTracker.tsx:MetaPixelTracker]` & `[src/components/ZernioTracker.tsx:ZernioTracker]` Suppress tracking scripts on `/admin` (and `ZernioTracker` also on `/login`, `/registro`, `/recuperar-contrasena`, `/restablecer-contrasena`, `/cuenta`); `MetaPixelTracker` skips `trackMetaPageView()` on initial mount.

## Side Effects
- `[src/components/CartDrawer.tsx:CartDrawer]` Mutates `StoreContext` cart/drawer state, saves/restores `document.activeElement`, listens for `Escape` on `window`, and navigates to `/checkout` via `router.push`.
- `[src/components/CatalogView.tsx:CatalogView]` Calls `router.replace` for legacy `?comp=` redirects and `window.history.replaceState` in `syncUrlParams`.
- `[src/components/ProductCard.tsx:handleQuickAdd]` & `[src/components/ProductDetailView.tsx:ProductDetailView]` Call `recordRecentlyViewed`, `toggleFavorite`, `addToCart`, `showToast`, and `trackMetaViewContent`; `ProductDetailView` attaches `window` `keydown` (`Escape`) for modals.
- `[src/components/CheckoutView.tsx:CheckoutView]` Mutates `window.history.replaceState`, dispatches `'checkout-step-change'`, sends `POST /api/orders`, calls `identifyZernioUser`, `trackZernioEvent`, `trackMetaInitiateCheckout`, `trackMetaPurchase`, `window.scrollTo`, and `StoreContext` cart mutations.
- `[src/components/ContactView.tsx:ContactView]` Writes to `navigator.clipboard.writeText`, calls `identifyZernioUser`/`trackZernioEvent`, opens WhatsApp via `window.open`, or sets `window.location.href` for `mailto:`.
- `[src/components/Header.tsx:Header]` & `[src/components/StoreModals.tsx:StoreModals]` Attach `window` `keydown` (`Escape`) listeners and invoke `StoreContext` / `ThemeContext` / `router.push`.
- `[src/components/MetaPixelTracker.tsx:MetaPixelTracker]` & `[src/components/ZernioTracker.tsx:ZernioTracker]` Inject third-party `<Script>` tags and fire `trackMetaPageView()` on route changes.

## Verification
- Run: `pnpm test`
