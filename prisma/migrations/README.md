# migrations

## Overview
PostgreSQL Prisma Migrate history (`[migration_lock.toml:provider] = "postgresql"`) containing sequential DDL and data migrations for the catalog, subscribers, authentication, orders, giveaways, and campaign prompts.

## Subdirectories & Boundaries
- `20261130032056_init`: [./20261130032056_init/README.md](./20261130032056_init/README.md) - Initial `"products"` and `"product_images"` tables and catalog indexes.
- `20261204071000_collection_product_type_subscriber`: [./20261204071000_collection_product_type_subscriber/README.md](./20261204071000_collection_product_type_subscriber/README.md) - Renames `"category"` to `"collection"`, adds `"product_type"`, normalizes product rows, updates indexes, and creates `"subscribers"`.
- `20261207050000_user_password_changed_at`: [./20261207050000_user_password_changed_at/README.md](./20261207050000_user_password_changed_at/README.md) - Adds nullable `"passwordChangedAt"` column to `"users"`.
- `20261209000000_sync_missing_models`: [./20261209000000_sync_missing_models/README.md](./20261209000000_sync_missing_models/README.md) - Idempotent creation of `OrderStatus`, `UserRole`, `"users"`, `"orders"`, `"accounts"`, `"sessions"`, `"verification_tokens"`, `"password_reset_tokens"`, and `"giveaway_entries"`.
- `20261214000000_add_campaign_prompts`: [./20261214000000_add_campaign_prompts/README.md](./20261214000000_add_campaign_prompts/README.md) - Creates `"campaign_prompts"` table and `"campaign_prompts_category_active_idx"` index.
