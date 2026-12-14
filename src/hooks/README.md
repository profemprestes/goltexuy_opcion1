# Hooks (`src/hooks`)

## Overview
Shared client-side React hooks for responsive viewport detection.

## Interface
- `[use-mobile.ts:useIsMobile]` — Hook returning `boolean` (`true` when `window.innerWidth < MOBILE_BREAKPOINT`).

## Invariants
- `[use-mobile.ts:MOBILE_BREAKPOINT]` — Breakpoint constant is `768` (`matchMedia('(max-width: 767px)')` and snapshot `window.innerWidth < 768`).
- `[use-mobile.ts:useIsMobile]` — SSR server snapshot in `useSyncExternalStore` always returns `false`.

## Side Effects
- `[use-mobile.ts:subscribe]` — Calls `window.matchMedia('(max-width: 767px)')` and attaches/detaches a `'change'` event listener.

## Verification
- Run: `pnpm test`
