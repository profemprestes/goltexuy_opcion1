# 20261209000000_sync_missing_models

## Overview
Idempotent synchronization migration creating enums and tables for authentication, orders, password resets, and giveaway entries (`OrderStatus`, `UserRole`, `users`, `orders`, `accounts`, `sessions`, `verification_tokens`, `password_reset_tokens`, and `giveaway_entries`).

## Interface
- `[migration.sql:OrderStatus]` PostgreSQL enum `('INQUIRY', 'PENDING_PAYMENT', 'CONFIRMED', 'NOT_COMPLETED')`.
- `[migration.sql:UserRole]` PostgreSQL enum `('CUSTOMER', 'ADMIN')`.
- `[migration.sql:users]` Table `"users"` (`id` PK `[migration.sql:users_pkey]`, `name`, `email` UNIQUE `[migration.sql:users_email_key]`, `emailVerified`, `image`, `passwordHash`, `passwordChangedAt`, `role`, `phone`, `department`, `locality`, `address`, `docCi`, `createdAt`, `updatedAt`).
- `[migration.sql:orders]` Table `"orders"` (`id` PK `[migration.sql:orders_pkey]`, `orderCode` UNIQUE `[migration.sql:orders_orderCode_key]`, `status`, `userId` FK `[migration.sql:orders_userId_fkey]`, buyer/shipping/payment/tracking fields, `totalUyu`, `items` JSONB, timestamps) and indexes `[migration.sql:orders_status_createdAt_idx]`, `[migration.sql:orders_buyerEmail_idx]`, `[migration.sql:orders_userId_idx]`.
- `[migration.sql:accounts]` Table `"accounts"` (composite PK `[migration.sql:accounts_pkey]` on `("provider", "providerAccountId")`, FK `[migration.sql:accounts_userId_fkey]` to `"users"("id")`).
- `[migration.sql:sessions]` Table `"sessions"` (`sessionToken` UNIQUE `[migration.sql:sessions_sessionToken_key]`, `userId` FK `[migration.sql:sessions_userId_fkey]` to `"users"("id")`, `expires`, timestamps).
- `[migration.sql:verification_tokens]` Table `"verification_tokens"` (composite PK `[migration.sql:verification_tokens_pkey]` on `("identifier", "token")`, `expires`).
- `[migration.sql:password_reset_tokens]` Table `"password_reset_tokens"` (`id` PK `[migration.sql:password_reset_tokens_pkey]`, `userId` FK `[migration.sql:password_reset_tokens_userId_fkey]`, `tokenHash` UNIQUE `[migration.sql:password_reset_tokens_tokenHash_key]`, `expires`, `usedAt`, `createdAt`) and index `[migration.sql:password_reset_tokens_userId_idx]`.
- `[migration.sql:giveaway_entries]` Table `"giveaway_entries"` (`id` PK `[migration.sql:giveaway_entries_pkey]`, `campaignSlug`, `nombre`, `email`, `whatsapp`, `favorito`, `referralCode` UNIQUE `[migration.sql:giveaway_entries_referralCode_key]`, `referredByCode`, `ipHash`, UTM fields, `mayor18`, `consentimiento`, `consentAt`, `createdAt`, `updatedAt`), unique index `[migration.sql:giveaway_entries_campaignSlug_email_key]`, and indexes `[migration.sql:giveaway_entries_campaignSlug_createdAt_idx]`, `[migration.sql:giveaway_entries_referredByCode_idx]`.

## Invariants
- `[migration.sql:duplicate_object]` Enum creation (`OrderStatus`, `UserRole`) and foreign key additions (`orders_userId_fkey`, `accounts_userId_fkey`, `sessions_userId_fkey`, `password_reset_tokens_userId_fkey`) catch `duplicate_object` to remain idempotent.
- `[migration.sql:IF NOT EXISTS]` All `CREATE TABLE`, `CREATE UNIQUE INDEX`, and `CREATE INDEX` statements use `IF NOT EXISTS`.
- `[migration.sql:users_email_key]` Enforces uniqueness on `"users"("email")`.
- `[migration.sql:orders_orderCode_key]` Enforces uniqueness on `"orders"("orderCode")`.
- `[migration.sql:accounts_pkey]` Enforces composite primary key uniqueness on `"accounts"("provider", "providerAccountId")`.
- `[migration.sql:sessions_sessionToken_key]` Enforces uniqueness on `"sessions"("sessionToken")`.
- `[migration.sql:verification_tokens_pkey]` Enforces composite primary key uniqueness on `"verification_tokens"("identifier", "token")`.
- `[migration.sql:password_reset_tokens_tokenHash_key]` Enforces uniqueness on `"password_reset_tokens"("tokenHash")`.
- `[migration.sql:giveaway_entries_referralCode_key]` Enforces uniqueness on `"giveaway_entries"("referralCode")`.
- `[migration.sql:giveaway_entries_campaignSlug_email_key]` Enforces uniqueness on `"giveaway_entries"("campaignSlug", "email")`.
- `[migration.sql:orders_userId_fkey]` Deleting a referenced `"users"` row sets `"orders"."userId"` to `NULL` (`ON DELETE SET NULL ON UPDATE CASCADE`).
- `[migration.sql:accounts_userId_fkey]` Deleting a referenced `"users"` row cascades deletion to `"accounts"`, `"sessions"` (`[migration.sql:sessions_userId_fkey]`), and `"password_reset_tokens"` (`[migration.sql:password_reset_tokens_userId_fkey]`).

## Side Effects
- `[migration.sql:OrderStatus]` Creates PostgreSQL enum `"OrderStatus"` if absent.
- `[migration.sql:UserRole]` Creates PostgreSQL enum `"UserRole"` if absent.
- `[migration.sql:users]` Creates `"users"` and unique index `"users_email_key"` if absent.
- `[migration.sql:orders]` Creates `"orders"`, its indexes, and foreign key `"orders_userId_fkey"` if absent.
- `[migration.sql:accounts]` Creates `"accounts"` and foreign key `"accounts_userId_fkey"` if absent.
- `[migration.sql:sessions]` Creates `"sessions"`, unique index `"sessions_sessionToken_key"`, and foreign key `"sessions_userId_fkey"` if absent.
- `[migration.sql:verification_tokens]` Creates `"verification_tokens"` if absent.
- `[migration.sql:password_reset_tokens]` Creates `"password_reset_tokens"`, its indexes, and foreign key `"password_reset_tokens_userId_fkey"` if absent.
- `[migration.sql:giveaway_entries]` Creates `"giveaway_entries"` and its four indexes if absent.

## Verification
- Run: `pnpm test`
