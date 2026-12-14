# Reset Password API

## Overview
REST route handler for `/api/auth/reset-password` that validates a reset token (including expiration, single-use, IP, and User-Agent binding) and updates the user's password.

## Interface
- `[route.ts:POST]` — `POST` handler accepting `{ token?, password? }` and returning `{ ok: true }`

## Invariants
- `[route.ts:POST]` — Enforces per-IP rate limit of 10 requests per 60 seconds (`checkRateLimit`)
- `[route.ts:POST]` — Rejects missing, expired, or already-used tokens (`usedAt !== null || expires < now`), and validates `ipHash`/`uaHash` binding when present
- `[route.ts:POST]` — Atomically marks token `usedAt` (`updateMany` where `usedAt: null`) and updates `passwordHash` and `passwordChangedAt` inside `prisma.$transaction`

## Side Effects
- `[route.ts:POST]` — Queries `prisma.passwordResetToken.findUnique` and updates `passwordResetToken` + `user` in `prisma.$transaction`

## Verification
- Run: `pnpm test`
