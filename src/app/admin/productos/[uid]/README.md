# Admin Edit Product Route

## Overview
App Router dynamic page for `/admin/productos/[uid]` that enforces admin authorization, loads the target product and `/nuevas` images, and renders the edit form.

## Interface
- `[page.tsx:dynamic]` — Route segment config set to `'force-dynamic'`
- `[page.tsx:AdminEditProductPage]` — Async Server Component accepting `params: Promise<{ uid: string }>` and rendering `<AdminProductForm mode="edit" />`

## Invariants
- `[page.tsx:AdminEditProductPage]` — Unauthenticated requests redirect to `/login?callbackUrl=%2Fadmin`
- `[page.tsx:AdminEditProductPage]` — Authenticated users without `session.user.role === 'ADMIN'` redirect to `/cuenta`
- `[page.tsx:AdminEditProductPage]` — Missing product triggers `notFound()`
- `[page.tsx:dynamic]` — Always dynamically rendered (`'force-dynamic'`)

## Side Effects
- `[page.tsx:AdminEditProductPage]` — Calls `auth()`, `getAdminProductByUid(uid)`, `getPublicNuevasImages()`, and triggers Next.js `redirect()` or `notFound()`

## Verification
- Run: `pnpm test`
