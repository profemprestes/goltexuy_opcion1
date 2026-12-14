# 20261207050000_user_password_changed_at

## Overview
Additive migration that adds the nullable `"passwordChangedAt"` timestamp column to the `"users"` table.

## Interface
- `[migration.sql:users.passwordChangedAt]` Nullable `TIMESTAMP(3)` column added to `"users"` via `ALTER TABLE "users" ADD COLUMN IF NOT EXISTS "passwordChangedAt" TIMESTAMP(3)`.

## Invariants
- None

## Side Effects
- `[migration.sql:users.passwordChangedAt]` Alters table `"users"` by adding nullable column `"passwordChangedAt"` (`TIMESTAMP(3)`) if not already present.

## Verification
- Run: `pnpm test`
