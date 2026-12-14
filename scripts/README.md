# scripts

## Overview
Standalone CLI maintenance and migration scripts for Goltex.uy. This package provides utilities for exporting and verifying route migration documentation (`export-migration.ts`), linking Vercel Blob product images into PostgreSQL (`link-blob-images.ts`), and organizing legacy `public/nuevas` assets alongside redirects and database URLs (`organize-public-images.ts`).

## Interface
- `[scripts/export-migration.ts:parseCliArgs]` CLI flags: `--check` (verify disk files without writing), `--no-clean` (disable stale-file detection/removal), `--out <dir>` | `--out=<dir>` (default `docs/migracion`), `--app-dir <dir>` | `--app-dir=<dir>` (default `src/app`).
- `[scripts/link-blob-images.ts:main]` CLI flag: `--dry-run` (logs matches without DB writes); reads `.env` via `dotenv/config`.
- `[scripts/organize-public-images.ts:main]` No CLI flags; operates on `process.cwd()/public/nuevas`, `process.cwd()/src/lib/nuevas-redirects.ts`, and `process.env.DATABASE_URL` (loaded via `dotenv/config`).

## Invariants
- `[scripts/export-migration.ts:parseCliArgs]` `--out` and `--app-dir` require non-empty values not starting with `-`; unknown flags starting with `-` and positional arguments throw an `Error`.
- `[scripts/export-migration.ts:buildExpectedFilesMap]` Duplicate relative output paths throw an `Error`; all generated contents are normalized to LF line endings via `normalizeLf`.
- `[scripts/export-migration.ts:run]` Every exported page is validated with `validateExportCompleteness(pageExport)`; if `outDirAbs` exists and is not a directory, an `Error` is thrown.
- `[scripts/export-migration.ts:verifyAgainstDisk]` `--check` mode compares disk files against expected UTF-8 bytes via `actualBuffer.equals(expectedBuffer)` and sets `process.exitCode = 1` on any missing, drifted, or stale file.
- `[scripts/link-blob-images.ts:normalizeTokens]` Matching tokens are lowercased, NFD-normalized with diacritics removed, split on non-alphanumeric characters, filtered to length >= 2, and exclude `NOISE_TOKENS` (`entrega`, `inmediata`, `version`, `ultima`, `talle`, `post1`, `post2`, `post3`).
- `[scripts/link-blob-images.ts:main]` Token matching enforces exact 4-digit year subset matching when both folder and product contain year tokens, and requires `overlap / f.tokens.size >= 0.8` and `overlap >= Math.min(2, f.tokens.size)`; fallback matches existing URLs against folder or filename.
- `[scripts/link-blob-images.ts:main]` When not `--dry-run`, DB writes run inside `prisma.$transaction`, set `mimeType = 'image/webp'` and `isCover = (!hasCover && idx === 0)` on new `ProductImage` rows, and only update `product.image_link` if empty, containing `placeholder`, or starting with `/nuevas/`.
- `[scripts/organize-public-images.ts:IMAGE_EXTENSIONS]` Only files with extensions `.webp`, `.png`, `.jpg`, `.jpeg`, or `.avif` (case-insensitive) are processed.
- `[scripts/organize-public-images.ts:getGroupKey]` Root images are grouped by filename stem minus trailing `_\d+`; target subfolders are named `${String(nextIndex).padStart(3, "0")}_${firstStem}` starting at `existingSubdirs.length + 1`.
- `[scripts/organize-public-images.ts:main]` Existing subfolders under `public/nuevas` are scanned into `urlMap` before moving root files so redirect and DB synchronization remain idempotent.
- `[scripts/organize-public-images.ts:updateDatabaseUrls]` Skips DB updates if `DATABASE_URL` is unset/empty or `urlMap.size === 0`; only updates `productImage.url` and `product.image_link` values starting with `/nuevas/` that have a different mapped URL.

## Side Effects
- `[scripts/export-migration.ts:run]` When `--check` is not set, creates `outDirAbs` and `outDirAbs/prompts`, writes `<slug>.json`, `README.md`, `PROMPTS.md`, and `prompts/<slug>.md`, and deletes stale root `.json`/`.md` and `prompts/*.md` files when `--no-clean` is not set.
- `[scripts/export-migration.ts:run]` Logs status/errors to stdout/stderr and sets `process.exitCode = 1` on check failure or error.
- `[scripts/link-blob-images.ts:main]` Queries Vercel Blob via `listNuevasBlobsFromVercel()` and PostgreSQL via `prisma.product.findMany`; when `--dry-run` is false, upserts `ProductImage` rows and updates `Product.image_link` in PostgreSQL, then disconnects Prisma; exits with code `1` on error.
- `[scripts/organize-public-images.ts:main]` Creates numbered subdirectories under `public/nuevas` and moves top-level image files into them via `fs.renameSync`.
- `[scripts/organize-public-images.ts:updateRedirectsFile]` Modifies `src/lib/nuevas-redirects.ts` via `fs.writeFileSync` when matching `destination: "<oldUrl>"` entries are replaced.
- `[scripts/organize-public-images.ts:updateDatabaseUrls]` Updates `productImage.url` and `product.image_link` in PostgreSQL via `PrismaClient` (`PrismaPg`) and disconnects; exits with code `1` on uncaught error in `main()`.

## Verification
- Run: `pnpm test`
