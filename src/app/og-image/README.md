# OG Image Preview Route

## Overview
Client page at `/og-image` rendering a fixed `1200x630` social share card for Open Graph image capture while hiding global chrome (`header`, `footer`, `.ds-scroll-progress`).

## Interface
- `[page.tsx:OgImagePage]` — Client Component rendering the `1200px x 630px` Open Graph composition with `<GoltexLogo />` and `/images/og-stage-jerseys.webp`

## Invariants
- `[page.tsx:OgImagePage]` — Enforces `1200px` width by `630px` height container and hides global `header`, `footer`, and dev overlays via global styled-jsx

## Side Effects
- None

## Verification
- Run: `pnpm test`
