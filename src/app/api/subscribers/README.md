# Public Subscribers API

## Overview
REST route handler for `/api/subscribers` registering users into the Club Goltex newsletter/updates list.

## Interface
- `[route.ts:POST]` — `POST` handler accepting `{ nombre, email, whatsapp?, favorito?, consentimiento, origen? }` and returning `{ ok: true, subscriber }` with HTTP 201 (or `{ ok: true, alreadySubscribed: true }` with HTTP 200)

## Invariants
- `[route.ts:POST]` — Enforces per-IP rate limit of 10 requests per 60 seconds (`subscribers:${ip}`)
- `[route.ts:POST]` — Requires `nombre.length >= 2`, valid `email` (`EMAIL_RE`), and `consentimiento === true`; truncates optional fields (`whatsapp` 60, `favorito` 160, `origen` 80, `nombre` 160, `email` 200)

## Side Effects
- `[route.ts:POST]` — Queries `prisma.subscriber.findUnique` and inserts via `prisma.subscriber.create`

## Verification
- Run: `pnpm test`
