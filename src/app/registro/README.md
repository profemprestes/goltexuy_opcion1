# Register Route

## Overview
App Router page for `/registro` redirecting authenticated users and rendering `<RegisterForm />` inside `<AuthCard />`.

## Interface
- `[page.tsx:metadata]` — Page title metadata
- `[page.tsx:RegisterPage]` — Async Server Component accepting `searchParams: Promise<{ callbackUrl?: string }>` and rendering `<RegisterForm />`

## Invariants
- `[page.tsx:RegisterPage]` — Sanitizes `callbackUrl` via `sanitizeCallbackUrl(params.callbackUrl)` and redirects authenticated users to `callbackUrl`

## Side Effects
- `[page.tsx:RegisterPage]` — Calls `auth()` and may invoke Next.js `redirect()`

## Verification
- Run: `pnpm test`
