# Forgot Password API

## Overview
REST route handler for `/api/auth/forgot-password` that generates a time-limited, IP/User-Agent-bound password reset token without leaking account existence.

## Interface
- `[route.ts:POST]` — `POST` handler accepting `{ email?: string }` and returning `{ ok: true, message }`

## Invariants
- `[route.ts:POST]` — Enforces per-IP rate limit of 5 requests per 60 seconds (`checkRateLimit`)
- `[route.ts:POST]` — Always returns generic success `{ ok: true, message }` regardless of whether the email exists (prevents user enumeration)
- `[route.ts:POST]` — Stores SHA-256 hash of `rawToken` with 1-hour expiration, plus optional SHA-256 `ipHash` and `uaHash` salted with `AUTH_SECRET`

## Side Effects
- `[route.ts:POST]` — Queries `prisma.user.findUnique`, creates `prisma.passwordResetToken`, and logs `resetUrl` to console when `NODE_ENV !== "production"`

## Verification
- Run: `pnpm test`
