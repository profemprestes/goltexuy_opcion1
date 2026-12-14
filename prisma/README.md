# prisma

## Overview
Database schema definition, PostgreSQL migration history, and operational TypeScript scripts for seeding, normalizing, and backing up the Goltex.uy PostgreSQL database via Prisma (`prisma-client` generated into `../src/generated/prisma`).

## Interface
- `[schema.prisma:generator client]` Prisma client generator (`provider = "prisma-client"`, `output = "../src/generated/prisma"`).
- `[schema.prisma:datasource db]` PostgreSQL datasource (`provider = "postgresql"`).
- `[schema.prisma:OrderStatus]` Enum (`INQUIRY`, `PENDING_PAYMENT`, `CONFIRMED`, `NOT_COMPLETED`).
- `[schema.prisma:UserRole]` Enum (`CUSTOMER`, `ADMIN`).
- `[schema.prisma:Product]` Model mapped to `"products"` (`uid` PK, `id` unique, `slug` unique nullable, `images` relation, indexes on `[active, updatedAt(Desc)]`, `[brand, availability]`, `[collection, active]`, `[product_type, active]`, `[sport, active]`, `[team]`, `[item_group_id]`, `[price_uyu]`).
- `[schema.prisma:ProductImage]` Model mapped to `"product_images"` (`id` PK, `productId` FK -> `Product.uid`, unique `[productId, url]`, indexes on `[productId, position]`, `[fileName]`).
- `[schema.prisma:Order]` Model mapped to `"orders"` (`id` PK, `orderCode` unique, `status`, optional `userId` FK -> `User.id`, `items` Json, indexes on `[status, createdAt(Desc)]`, `[buyerEmail]`, `[userId]`).
- `[schema.prisma:User]` Model mapped to `"users"` (`id` PK, `email` unique, `role`, `passwordChangedAt`, relations `accounts`, `sessions`, `orders`, `passwordResetTokens`).
- `[schema.prisma:Account]` Model mapped to `"accounts"` (composite PK `[provider, providerAccountId]`, `userId` FK -> `User.id`).
- `[schema.prisma:Session]` Model mapped to `"sessions"` (`sessionToken` unique, `userId` FK -> `User.id`).
- `[schema.prisma:VerificationToken]` Model mapped to `"verification_tokens"` (composite PK `[identifier, token]`).
- `[schema.prisma:PasswordResetToken]` Model mapped to `"password_reset_tokens"` (`id` PK, `userId` FK -> `User.id`, `tokenHash` unique, index `[userId]`).
- `[schema.prisma:Subscriber]` Model mapped to `"subscribers"` (`id` PK, `email` unique, `consentimiento`, `consentAt`, `origen`, index `[createdAt(Desc)]`).
- `[schema.prisma:GiveawayEntry]` Model mapped to `"giveaway_entries"` (`id` PK, `campaignSlug`, `referralCode` unique, unique `[campaignSlug, email]`, indexes on `[campaignSlug, createdAt(Desc)]`, `[referredByCode]`).
- `[schema.prisma:CampaignPrompt]` Model mapped to `"campaign_prompts"` (`id` PK, `title`, `category`, `aspectRatio`, `platform`, `promptText`, `negativeNotes`, `referenceImages`, `active`, indexes on `[category, active]`, `[createdAt(Desc)]`).
- `[backup.ts:createBackupClient]`, `[backup.ts:serializeProductImage]`, `[backup.ts:main]` Database snapshot CLI exporting 10 tables to JSON.
- `[normalize-products.ts:BASE_URL]`, `[normalize-products.ts:CLUBES_UY_SLUGS]`, `[normalize-products.ts:RETRO_SLUGS]`, `[normalize-products.ts:SELECCIONES_SLUGS]`, `[normalize-products.ts:INACTIVE_DRAFT_SLUGS]`, `[normalize-products.ts:createClient]`, `[normalize-products.ts:main]`, `[normalize-products.ts:--dry-run]` Product catalog normalization CLI with `--dry-run` preview mode.
- `[seed-campanas.ts:INITIAL_PROMPT]`, `[seed-campanas.ts:main]` Idempotent seed CLI for `"campaign_prompts"`.
- `[seed.ts:ExportImage]`, `[seed.ts:ExportProduct]`, `[seed.ts:DbExport]`, `[seed.ts:createSeedClient]`, `[seed.ts:toProductData]`, `[seed.ts:main]` Catalog seed CLI reading `docs/db-export.json`.
- `migrations`: [./migrations/README.md](./migrations/README.md) - PostgreSQL migration history (`20261130032056_init` through `20261214000000_add_campaign_prompts`).

## Invariants
- `[schema.prisma:Product]` `Product.id` and non-null `Product.slug` must be unique; `[schema.prisma:ProductImage]` `(productId, url)` must be unique and deleting `Product` cascades to `ProductImage`.
- `[schema.prisma:Order]`, `[schema.prisma:User]`, `[schema.prisma:Account]`, `[schema.prisma:Session]`, `[schema.prisma:VerificationToken]`, `[schema.prisma:PasswordResetToken]` `Order.orderCode`, `User.email`, `Session.sessionToken`, and `PasswordResetToken.tokenHash` must be unique; `Account` enforces composite PK `(provider, providerAccountId)` and `VerificationToken` enforces composite PK `(identifier, token)`. Deleting `User` sets `Order.userId` to `NULL` and cascades to `Account`, `Session`, and `PasswordResetToken`.
- `[schema.prisma:Subscriber]`, `[schema.prisma:GiveawayEntry]` `Subscriber.email`, `GiveawayEntry.referralCode`, and `(GiveawayEntry.campaignSlug, GiveawayEntry.email)` must be unique.
- `[backup.ts:createBackupClient]`, `[normalize-products.ts:createClient]`, `[seed-campanas.ts:main]`, `[seed.ts:createSeedClient]` Require `process.env.DATABASE_URL`; otherwise throw `Error('DATABASE_URL environment variable is not set')`.
- `[backup.ts:main]` Reads 10 tables (`products`, `productImages`, `orders`, `users`, `accounts`, `sessions`, `verificationTokens`, `passwordResetTokens`, `subscribers`, `giveawayEntries`) in a single `RepeatableRead` transaction (`30_000` ms timeout); `campaign_prompts` is not included in the snapshot.
- `[normalize-products.ts:main]`, `[normalize-products.ts:--dry-run]` Runs inside a single `prisma.$transaction` (`30_000` ms timeout); `--dry-run` performs no writes or deletes, draft deletion only targets `INACTIVE_DRAFT_SLUGS` with `active: false`, and link backfill only updates rows with non-null `slug` and `link === ''`.
- `[seed-campanas.ts:main]` Skips insertion when `prisma.campaignPrompt.count() > 0`.
- `[seed.ts:toProductData]`, `[seed.ts:main]` Maps legacy `category` to `collection` when `p.collection` is absent, defaults `product_type` to `'camiseta'` and `sport` to `'futbol'`, and upserts `Product` by `uid` and `ProductImage` by `productId_url`.
- `[backup.ts:main]`, `[normalize-products.ts:main]`, `[seed-campanas.ts:main]`, `[seed.ts:main]` Disconnect `PrismaClient` in `finally` and call `process.exit(1)` on unhandled errors.

## Side Effects
- `[schema.prisma:generator client]` Outputs generated Prisma client artifacts to `../src/generated/prisma`.
- `[backup.ts:main]` Reads `process.env.DATABASE_URL`, queries 10 PostgreSQL tables, creates `prisma/backups` recursively, and writes `backup-<timestamp>.json`.
- `[normalize-products.ts:main]` Reads `process.env.DATABASE_URL` and `process.env.APP_URL`, updates product fields/links, and deletes matching inactive drafts in PostgreSQL (unless `--dry-run` is passed).
- `[seed-campanas.ts:main]` Reads `process.env.DATABASE_URL`, counts `campaignPrompt` rows, and inserts `INITIAL_PROMPT` when empty.
- `[seed.ts:main]` Reads `process.env.DATABASE_URL` and `docs/db-export.json`, and upserts `Product` and `ProductImage` records in PostgreSQL.

## Verification
- Run: `pnpm test`
