# Admin Campaigns Route

## Overview
App Router page for `/admin/campanas` that lists saved campaign prompts and links to the prompt upload sub-route.

## Interface
- `[page.tsx:dynamic]` — Route segment config set to `'force-dynamic'`
- `[page.tsx:metadata]` — Page metadata with `robots: { index: false, follow: false }`
- `[page.tsx:AdminCampaignsPage]` — Async Server Component fetching `listCampaignPrompts()` and rendering `<CampaignPromptsGallery />`
- Subdirectories:
  - `./cargar/README.md` — Campaign prompt upload page (`/admin/campanas/cargar`)

## Invariants
- `[page.tsx:dynamic]` — Always dynamically rendered (`'force-dynamic'`)
- `[page.tsx:metadata]` — Search engine indexing and following are disabled (`robots: { index: false, follow: false }`)

## Side Effects
- `[page.tsx:AdminCampaignsPage]` — Queries campaign prompts via `listCampaignPrompts()`

## Verification
- Run: `pnpm test`
