# Types (`src/types`)

## Overview
Global TypeScript module augmentations for third-party libraries.

## Interface
- `[next-auth.d.ts:declare module "next-auth"]` — Augments `Session` (`user: { id: string; role: UserRole } & DefaultSession['user']`) and `User` (`role?: UserRole`) using `UserRole` from `@/generated/prisma/client`.

## Invariants
- None

## Side Effects
- None

## Verification
- Run: `pnpm test`
