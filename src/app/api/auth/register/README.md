# Auth Register API

## Overview
REST route handler for `/api/auth/register` that validates registration fields, hashes passwords, and creates a `CUSTOMER` user account.

## Interface
- `[route.ts:POST]` — `POST` handler accepting `{ name?, email?, password? }` and returning `{ ok: true, user }` with HTTP 201

## Invariants
- `[route.ts:POST]` — Enforces per-IP rate limit of 5 requests per 60 seconds (`checkRateLimit`)
- `[route.ts:POST]` — Validates `name`, `email`, and `password` via `validateName`, `validateEmail`, `validateNewPassword`; rejects duplicate emails with HTTP 409
- `[route.ts:POST]` — Assigns `role: "CUSTOMER"` and hashes password with `bcrypt.hash(password, 12)`

## Side Effects
- `[route.ts:POST]` — Queries `prisma.user.findUnique` and inserts a new row via `prisma.user.create`

## Verification
- Run: `pnpm test`
