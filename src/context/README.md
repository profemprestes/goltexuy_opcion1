# Context (`src/context`)

## Overview
Client-side React context providers managing Goltex.uy storefront state (products, cart, saved items, favorites, recently viewed, shipping selection, toast notifications) and theme/accessibility live announcements.

## Interface
- `[StoreContext.tsx:StoreProvider]` — React provider accepting `{ children: React.ReactNode; initialProducts?: Product[] }` and wrapping children in `MotionConfig reducedMotion="user"`.
- `[StoreContext.tsx:useStore]` — Hook returning `StoreContextValue`.
- `[StoreContext.tsx:StoreContextValue]` — Exposes storefront state (`products`, `cartItems`, `savedItems`, `favorites`, `recentlyViewed`, `isCartOpen`, `isFavoritesOpen`, `isAccountOpen`, `isGiftWrap`, `shippingMethod`, `department`, `locality`, `toastMessage`, `isHydrated`, `lastRemovedItem`), derived totals (`totalItemCount`, `productsSubtotal`, `customizationTotal`, `shippingCost`, `grandTotal`, `remainingForFreeShipping`, `freeShippingProgress`), and actions (`setIsCartOpen`, `setIsFavoritesOpen`, `setIsAccountOpen`, `setIsGiftWrap`, `setShippingMethod`, `setDepartment`, `setLocality`, `addToCart`, `updateQuantity`, `removeCartItem`, `saveForLater`, `moveSavedToCart`, `updateCartItemCustomization`, `clearCart`, `undoRemoveCartItem`, `toggleFavorite`, `recordRecentlyViewed`, `clearRecentlyViewed`, `showToast`).
- `[StoreContext.tsx:CartCustomization|CartItem|ShippingMethodId|SHIPPING_METHODS|FREE_SHIPPING_THRESHOLD|DORSAL_PRICE|PATCH_PRICE|getCustomizationExtra]` — Re-exported types and pricing helpers from `@/lib/cart`.
- `[ThemeContext.tsx:SiteTheme]` — Union type `'dark' | 'light'`.
- `[ThemeContext.tsx:ThemeContextValue]` — Interface `{ theme: SiteTheme; setTheme: (next: SiteTheme) => void; toggleTheme: () => void; announcePolite: (message: string) => void }`.
- `[ThemeContext.tsx:ThemeProvider]` — React provider rendering a page-level `aria-live="polite"` region.
- `[ThemeContext.tsx:useTheme]` — Hook returning `ThemeContextValue`.

## Invariants
- `[StoreContext.tsx:useStore]` — Throws `Error('useStore must be used inside StoreProvider')` if called outside `StoreProvider`.
- `[StoreContext.tsx:StoreProvider]` — Prefers `initialProducts` when `initialProducts.length > 0`; otherwise falls back to `fetchedProducts ?? []`.
- `[StoreContext.tsx:hydrated]` — Storage persistence is gated on `hydrated === true`; initial `localStorage` hydration is deferred via `queueMicrotask`.
- `[StoreContext.tsx:recordRecentlyViewed]` — Records only IDs present in `products` and caps `recentlyViewed` at 8 unique IDs.
- `[StoreContext.tsx:MotionConfig]` — Enforces `reducedMotion="user"` across descendants.
- `[ThemeContext.tsx:useTheme]` — Returns a safe no-op fallback (`theme: 'dark'`) when called outside `ThemeProvider`.
- `[ThemeContext.tsx:getServerTheme]` — SSR snapshot always returns `'dark'`; `readStoredTheme` defaults to `'dark'` unless `localStorage` is strictly `'light'`.

## Side Effects
- `[StoreContext.tsx:useEffect]` — Fetches `GET /api/products` with `AbortController` when `initialProducts.length === 0`.
- `[StoreContext.tsx:STORAGE_KEY]` — Reads and writes `window.localStorage` key `'goltex_uy_store_v1'`.
- `[StoreContext.tsx:RECENTLY_VIEWED_KEY]` — Reads, writes, and removes `window.localStorage` key `'goltex_uy_recently_viewed_v1'`.
- `[StoreContext.tsx:addToCart]` — Fires `trackMetaAddToCart(...)` Meta Pixel event and optionally opens the cart drawer.
- `[StoreContext.tsx:useEffect]` — Schedules `window.setTimeout` (`5000ms` with `lastRemovedItem`, `2800ms` otherwise) to clear `toastMessage` and `lastRemovedItem`.
- `[ThemeContext.tsx:useEffect]` — Mutates `document.documentElement.dataset.theme`, `classList` (`'dark'`), and `style.colorScheme`.
- `[ThemeContext.tsx:subscribeTheme]` — Attaches and cleans up `'storage'` and `'goltex-theme-change'` listeners on `window`.
- `[ThemeContext.tsx:setTheme]` — Persists `'goltex_uy_theme_v1'` to `window.localStorage` and dispatches `new Event('goltex-theme-change')`.
- `[ThemeContext.tsx:announcePolite]` — Schedules a `350ms` `window.setTimeout` to update the `aria-live="polite"` region.

## Verification
- Run: `pnpm test`
