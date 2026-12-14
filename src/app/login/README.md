# Login Route

## Overview
App Router page for `/login` handling already-authenticated redirects, OAuth error mapping, and rendering `<LoginForm />` inside `<AuthCard />`.

## Interface
- `[page.tsx:metadata]` — Page title metadata
- `[page.tsx:LoginPage]` — Async Server Component accepting `searchParams: Promise<{ callbackUrl?: string; error?: string }>` and rendering `<LoginForm />`

## Invariants
- `[page.tsx:LoginPage]` — Sanitizes `callbackUrl` via `sanitizeCallbackUrl(params.callbackUrl)` and redirects authenticated users to `callbackUrl`

## Side Effects
- `[page.tsx:LoginPage]` — Calls `auth()` and may invoke Next.js `redirect()`

## Verification
- Run: `pnpm test`
