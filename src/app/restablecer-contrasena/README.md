# Reset Password Route

## Overview
App Router page for `/restablecer-contrasena` extracting the `token` query parameter and rendering `<ResetPasswordForm />` inside `<AuthCard />`.

## Interface
- `[page.tsx:metadata]` — Page title metadata
- `[page.tsx:ResetPasswordPage]` — Async Server Component accepting `searchParams: Promise<{ token?: string }>` and passing `token` to `<ResetPasswordForm />`

## Invariants
- None

## Side Effects
- None

## Verification
- Run: `pnpm test`
