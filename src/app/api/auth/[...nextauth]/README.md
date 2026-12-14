# NextAuth Catch-All Route

## Overview
App Router catch-all handler for `/api/auth/[...nextauth]` delegating to Auth.js `handlers` with rate limiting on credentials callbacks.

## Interface
- `[route.ts:GET]` — Re-exported `handlers.GET` from `@/auth`
- `[route.ts:POST]` — `POST` handler applying rate limiting to `/callback/credentials` before delegating to `handlers.POST`

## Invariants
- `[route.ts:POST]` — Enforces IP-based rate limit of 5 attempts per 15 minutes (`auth-credentials:${ip}`) on `/callback/credentials`

## Side Effects
- `[route.ts:GET]` — Delegates to NextAuth/Auth.js session and OAuth handlers
- `[route.ts:POST]` — Delegates to NextAuth/Auth.js sign-in/sign-out/callback handlers and updates in-memory rate limiter

## Verification
- Run: `pnpm test`
