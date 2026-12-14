# 20261214000000_add_campaign_prompts

## Overview
Migration creating the `"campaign_prompts"` table and its category/active composite index.

## Interface
- `[migration.sql:campaign_prompts]` Table `"campaign_prompts"` (`id` TEXT NOT NULL, `title` VARCHAR(180) NOT NULL, `category` VARCHAR(60) NOT NULL DEFAULT `'producto-3d'`, `aspectRatio` VARCHAR(20) NOT NULL DEFAULT `'4:5'`, `platform` VARCHAR(80) NOT NULL DEFAULT `'Instagram Post'`, `promptText` TEXT NOT NULL, `negativeNotes` TEXT NOT NULL DEFAULT `''`, `referenceImages` TEXT[] DEFAULT `ARRAY[]::TEXT[]`, `active` BOOLEAN NOT NULL DEFAULT `true`, `createdAt` TIMESTAMP(3) NOT NULL DEFAULT `CURRENT_TIMESTAMP`, `updatedAt` TIMESTAMP(3) NOT NULL).
- `[migration.sql:campaign_prompts_pkey]` Primary key on `"campaign_prompts"("id")`.
- `[migration.sql:campaign_prompts_category_active_idx]` Index on `"campaign_prompts"("category", "active")`.

## Invariants
- `[migration.sql:campaign_prompts_pkey]` Primary key uniqueness and non-nullability enforced on `"id"`.
- `[migration.sql:campaign_prompts]` `NOT NULL` enforced on `"id"`, `"title"`, `"category"`, `"aspectRatio"`, `"platform"`, `"promptText"`, `"negativeNotes"`, `"active"`, `"createdAt"`, and `"updatedAt"`.
- `[migration.sql:campaign_prompts]` Length limits: `"title"` (`VARCHAR(180)`), `"category"` (`VARCHAR(60)`), `"aspectRatio"` (`VARCHAR(20)`), `"platform"` (`VARCHAR(80)`).
- `[migration.sql:campaign_prompts]` Defaults: `"category"`=`'producto-3d'`, `"aspectRatio"`=`'4:5'`, `"platform"`=`'Instagram Post'`, `"negativeNotes"`=`''`, `"referenceImages"`=`ARRAY[]::TEXT[]`, `"active"`=`true`, `"createdAt"`=`CURRENT_TIMESTAMP`.
- `[migration.sql:campaign_prompts]` No foreign key constraints are defined.

## Side Effects
- `[migration.sql:campaign_prompts]` Creates PostgreSQL table `"campaign_prompts"`.
- `[migration.sql:campaign_prompts_category_active_idx]` Creates PostgreSQL index `"campaign_prompts_category_active_idx"` on `("category", "active")`.

## Verification
- Run: `pnpm test`
