# Admin Campaign Upload Route

## Overview
App Router page for `/admin/campanas/cargar` that renders the campaign prompt creation form.

## Interface
- `[page.tsx:metadata]` — Page metadata with `robots: { index: false, follow: false }`
- `[page.tsx:AdminCampaignUploadPage]` — Default React Server Component rendering `<CampaignPromptForm />`

## Invariants
- `[page.tsx:metadata]` — Indexing and link following are disabled (`robots: { index: false, follow: false }`)

## Side Effects
- None

## Verification
- Run: `pnpm test`
