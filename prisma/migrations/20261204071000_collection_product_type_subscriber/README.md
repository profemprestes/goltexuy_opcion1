# 20261204071000_collection_product_type_subscriber

## Overview
Schema and data migration that renames `"products"."category"` to `"collection"`, adds `"product_type"`, normalizes legacy product metadata, updates product indexes, and creates the `"subscribers"` table.

## Interface
- `[migration.sql:products.collection]` Renamed from `"category"` on `"products"` with `DEFAULT 'actual'`.
- `[migration.sql:products.product_type]` Added column `VARCHAR(40) NOT NULL DEFAULT 'camiseta'` on `"products"`.
- `[migration.sql:products_collection_active_idx]` Index on `"products"("collection", "active")` (replacing `[migration.sql:products_category_active_idx]`).
- `[migration.sql:products_product_type_active_idx]` Index on `"products"("product_type", "active")`.
- `[migration.sql:products_sport_active_idx]` Index on `"products"("sport", "active")`.
- `[migration.sql:subscribers]` Table `"subscribers"` (`id` TEXT NOT NULL, `nombre` VARCHAR(160) NOT NULL, `email` VARCHAR(200) NOT NULL, `whatsapp` VARCHAR(60), `favorito` VARCHAR(160), `consentimiento` BOOLEAN NOT NULL DEFAULT false, `consentAt` TIMESTAMP(3) NOT NULL, `origen` VARCHAR(80) NOT NULL DEFAULT 'club-goltex-home', `unsubscribedAt` TIMESTAMP(3), `createdAt` TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP) with `[migration.sql:subscribers_pkey]` PRIMARY KEY (`id`).

## Invariants
- `[migration.sql:products.collection]` `"products"."collection"` defaults to `'actual'` and existing rows are normalized into `'selecciones'`, `'retro'`, `'actual'`, `'clubes-uy'`, or `'clubes-int'`.
- `[migration.sql:products.product_type]` `"products"."product_type"` is `NOT NULL DEFAULT 'camiseta'`.
- `[migration.sql:subscribers]` `"id"`, `"nombre"`, `"email"`, `"consentimiento"` (default `false`), `"consentAt"`, `"origen"` (default `'club-goltex-home'`), and `"createdAt"` (default `CURRENT_TIMESTAMP`) are `NOT NULL`.

## Side Effects
- `[migration.sql:products.collection]` Alters `"products"` to rename `"category"` to `"collection"`, set default `'actual'`, and remap existing `"collection"` values via `UPDATE`.
- `[migration.sql:products.product_type]` Alters `"products"` to add `"product_type"` and backfills empty/`NULL` rows with `'camiseta'`.
- `[migration.sql:products.sport]` Backfills empty/`NULL` `"sport"` rows with `'futbol'`.
- `[migration.sql:products.active]` Sets `active = false` for `id` or `slug` in `('noruega-2026-braut-haaland-9-v2', 'noruega-2026-braut-haaland-9-v3')`.
- `[migration.sql:products.description]` Strips `'marca <Brand>'` substrings from `"description"` using `REGEXP_REPLACE` and `TRIM`.
- `[migration.sql:products_category_active_idx]` Drops `"products_category_active_idx"` if present and creates `"products_collection_active_idx"`, `"products_product_type_active_idx"`, and `"products_sport_active_idx"`.
- `[migration.sql:subscribers]` Executes `CREATE TABLE IF NOT EXISTS "subscribers"`.

## Verification
- Run: `pnpm test`
