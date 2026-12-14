# Public Sorteo API

## Overview
REST route handler for `/api/sorteo` providing participant count/campaign status and validated giveaway registration with referral tracking and optional Club Goltex opt-in.

## Interface
- `[route.ts:GET]` — Returns `{ count, closed }` combining `SORTEO_CONFIG.baseParticipantsCount` and database entry count
- `[route.ts:POST]` — Validates and registers a giveaway entry, returning `{ ok, alreadyRegistered, entry }` with HTTP 201 (or HTTP 200 if already registered)

## Invariants
- `[route.ts:POST]` — Enforces per-IP rate limit of 10 requests per 60 seconds (`sorteo:${ip}`) and referral validation rate limit of 5 requests per 60 seconds (`sorteo-ref:${ip}:${rawRef || 'none'}`)
- `[route.ts:POST]` — Rejects closed campaigns (`isCampaignClosed()`), honeypot-filled payloads (`body.sitio_web`), invalid emails (`EMAIL_REGEX`), non-Uruguayan WhatsApp numbers (`normalizeUyWhatsapp`), and `mayor18 !== true`
- `[route.ts:POST]` — Validates `referredByCode` belongs to `SORTEO_CONFIG.campaignSlug` and does not share the same `whatsapp` number
- `[route.ts:hashClientIp]` — Hashes IP with `SORTEO_IP_SALT` via SHA-256 (returns `null` if `SORTEO_IP_SALT` is unset)

## Side Effects
- `[route.ts:GET]` — Queries `prisma.giveawayEntry.count`
- `[route.ts:POST]` — Queries `prisma.giveawayEntry.findUnique` and creates `giveawayEntry` (and `subscriber` when `consentimiento === true` and not already subscribed) inside `prisma.$transaction`

## Verification
- Run: `pnpm test`
