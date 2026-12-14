# 20261130032056_init

## Overview
Initial PostgreSQL schema migration creating the core catalog tables (`products` and `product_images`) and their lookup indexes.

## Interface
- `[migration.sql:products]` Table `"products"` (`uid` TEXT PK, `id` VARCHAR(100) UNIQUE, `slug` VARCHAR(160) UNIQUE, `title`, `description`, `availability`, `condition`, `price`, `price_uyu`, `link`, `image_link`, `brand`, `team`, `season`, `player_number`, `category`, `sport`, `kit_version`, `delivery_mode`, `active`, `source_ref`, `google_product_category`, `fb_product_category`, `quantity_to_sell_on_facebook`, `sale_price`, `sale_price_effective_date`, `item_group_id`, `gender`, `color`, `size`, `age_group`, `material`, `pattern`, `shipping`, `shipping_weight`, `offer_disclaimer`, `offer_disclaimer_url`, `video_url`, `video_tag`, `gtin`, `product_tags`, `style`, `createdAt`, `updatedAt`).
- `[migration.sql:product_images]` Table `"product_images"` (`id` TEXT PK, `productId`, `url`, `fileName`, `mimeType`, `sizeBytes`, `data` BYTEA, `position`, `isCover`, `createdAt`).
- `[migration.sql:products_pkey]` Primary key on `"products"("uid")`.
- `[migration.sql:product_images_pkey]` Primary key on `"product_images"("id")`.
- `[migration.sql:products_id_key]` Unique index on `"products"("id")`.
- `[migration.sql:products_slug_key]` Unique index on `"products"("slug")`.
- `[migration.sql:products_active_updatedAt_idx]` Index on `"products"("active", "updatedAt" DESC)`.
- `[migration.sql:products_brand_availability_idx]` Index on `"products"("brand", "availability")`.
- `[migration.sql:products_category_active_idx]` Index on `"products"("category", "active")`.
- `[migration.sql:products_team_idx]` Index on `"products"("team")`.
- `[migration.sql:products_item_group_id_idx]` Index on `"products"("item_group_id")`.

## Invariants
- `[migration.sql:products_pkey]` `"products"."uid"` is `NOT NULL` and serves as the primary key.
- `[migration.sql:product_images_pkey]` `"product_images"."id"` is `NOT NULL` and serves as the primary key.
- `[migration.sql:products_id_key]` `"products"."id"` is unique and `NOT NULL`.
- `[migration.sql:products_slug_key]` `"products"."slug"` is unique when non-null.
- `[migration.sql:products]` `"sport"` defaults to `'futbol'`, `"active"` defaults to `true`, `"product_tags"` defaults to `ARRAY[]::TEXT[]`, `"createdAt"` defaults to `CURRENT_TIMESTAMP`, and `"updatedAt"` is `NOT NULL` without a SQL default.
- `[migration.sql:product_images]` `"position"` defaults to `0`, `"isCover"` defaults to `false`, `"createdAt"` defaults to `CURRENT_TIMESTAMP`, and `"productId"` and `"url"` are `NOT NULL`.
- `[migration.sql:foreign_keys]` No SQL foreign key constraints are defined in this migration.

## Side Effects
- `[migration.sql:products]` Executes `CREATE TABLE "products"` in PostgreSQL.
- `[migration.sql:product_images]` Executes `CREATE TABLE "product_images"` in PostgreSQL.
- `[migration.sql:products_id_key]` Creates unique index `"products_id_key"`.
- `[migration.sql:products_slug_key]` Creates unique index `"products_slug_key"`.
- `[migration.sql:products_active_updatedAt_idx]` Creates index `"products_active_updatedAt_idx"`.
- `[migration.sql:products_brand_availability_idx]` Creates index `"products_brand_availability_idx"`.
- `[migration.sql:products_category_active_idx]` Creates index `"products_category_active_idx"`.
- `[migration.sql:products_team_idx]` Creates index `"products_team_idx"`.
- `[migration.sql:products_item_group_id_idx]` Creates index `"products_item_group_id_idx"`.

## Verification
- Run: `pnpm test`
