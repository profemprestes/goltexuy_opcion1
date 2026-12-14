# Admin Campaigns API

## Overview
REST route handler for `/api/admin/campanas` managing listing and creation of campaign prompts, with child endpoints for uploads and deletion.

## Interface
- `[route.ts:GET]` — Lists all campaign prompts (`{ prompts }`)
- `[route.ts:POST]` — Creates a new campaign prompt from `CreateCampaignPromptInput` and returns `{ prompt }` with HTTP 201
- Subdirectories:
  - `./[id]/README.md` — Delete campaign prompt by ID (`DELETE /api/admin/campanas/[id]`)
  - `./upload/README.md` — Upload campaign reference image (`POST /api/admin/campanas/upload`)

## Invariants
- `[route.ts:GET]` — Requires a valid admin session via `requireAdminSession()`
- `[route.ts:POST]` — Requires a valid admin session via `requireAdminSession()`

## Side Effects
- `[route.ts:GET]` — Reads campaign prompts via `listCampaignPrompts()`
- `[route.ts:POST]` — Persists a new campaign prompt via `createCampaignPrompt(body)`

## Verification
- Run: `pnpm test`
