# Admin Product Autofill API

## Overview
REST route handler for `/api/admin/products/autofill` that generates scoped product metadata using Google Gemini (`@google/genai`) with deterministic rule-based fallback.

## Interface
- `[route.ts:AutofillScope]` — Exported union type `'identification' | 'attributes' | 'advanced' | 'all'`
- `[route.ts:POST]` — `POST` handler returning `{ scope, fields, sources, mode }` where `mode` is `'ai' | 'deterministic-fallback'`

## Invariants
- `[route.ts:POST]` — Requires a valid admin session via `requireAdminSession()`
- `[route.ts:POST]` — Requires at least `title` or `team` to be non-empty after sanitization, otherwise returns HTTP 400
- `[route.ts:sanitizeForPrompt]` — Strips control characters (`\x00-\x1F\x7F`), escapes quotes/backslashes, and caps field lengths before prompt interpolation
- `[route.ts:pickEnum]` — Constrains AI/fallback outputs to whitelisted enums (`COLLECTIONS`, `PRODUCT_TYPES`, `KIT_VERSIONS`, `AVAILABILITIES`, `DELIVERY_MODES`, `GOOGLE_CATEGORIES`, `FB_CATEGORIES`, `GENDERS`, `AGE_GROUPS`, `PATTERNS`)

## Side Effects
- `[route.ts:POST]` — When `GEMINI_API_KEY` is configured, calls `GoogleGenAI.models.generateContent` (`gemini-2.5-flash`, falling back to `gemini-2.5-flash-lite`)

## Verification
- Run: `pnpm test`
