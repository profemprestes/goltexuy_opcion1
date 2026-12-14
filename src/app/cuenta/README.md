# Account Route

## Overview
App Router protected page for `/cuenta` that loads the authenticated user's profile and recent order history into `<AccountDashboard />`.

## Interface
- `[page.tsx:dynamic]` — Route segment config set to `'force-dynamic'`
- `[page.tsx:metadata]` — Page title metadata
- `[page.tsx:AccountPage]` — Async Server Component querying `prisma.user.findUnique` (with up to 20 recent `orders`) and rendering `<AccountDashboard />`

## Invariants
- `[page.tsx:dynamic]` — Always dynamically rendered (`'force-dynamic'`)
- `[page.tsx:AccountPage]` — Unauthenticated requests redirect to `/login?callbackUrl=/cuenta`; missing user record redirects to `/login`

## Side Effects
- `[page.tsx:AccountPage]` — Calls `auth()`, queries `prisma.user.findUnique`, and may invoke Next.js `redirect()`

## Verification
- Run: `pnpm test`
