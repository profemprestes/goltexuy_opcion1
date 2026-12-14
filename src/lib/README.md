# Lib (`src/lib`)

## Overview
Core domain logic, data access, validation, security, storage, analytics, and migration utilities for Goltex.uy. Houses the single source of truth for commerce rules, cart pricing, catalog queries, order state transitions, Auth.js validation, AES-256-GCM field encryption, rate limiting, and Vercel Blob integration.

## Interface
- `[admin-auth.ts:requireAdminSession]` — `async () => Promise<NextResponse | null>` returning `401`/`403` `NextResponse` or `null`.
- `[admin-nuevas.ts:NuevasImageAsset]`, `[admin-nuevas.ts:getPublicNuevasImages]` — Lists promotional assets from Vercel Blob or `public/nuevas`.
- `[admin-products.ts:AdminProductDTO]`, `[admin-products.ts:AdminProductImageDTO]`, `[admin-products.ts:AdminProductInput]`, `[admin-products.ts:AdminValidationError]`, `[admin-products.ts:getAdminProducts]`, `[admin-products.ts:getAdminProductByUid]`, `[admin-products.ts:createAdminProduct]`, `[admin-products.ts:updateAdminProduct]`, `[admin-products.ts:deleteAdminProduct]`, `[admin-products.ts:uploadAdminProductImage]`, `[admin-products.ts:getPublicProductImage]`, `[admin-products.ts:revalidateCatalogPaths]`, `[admin-products.ts:getAdminErrorResponse]` — Admin product/image CRUD and public image resolution.
- `[auth-validation.ts:PASSWORD_PATTERN]`, `[auth-validation.ts:PASSWORD_REGEX]`, `[auth-validation.ts:EMAIL_REGEX]`, `[auth-validation.ts:normalizeEmail]`, `[auth-validation.ts:validateEmail]`, `[auth-validation.ts:validateName]`, `[auth-validation.ts:validateNewPassword]`, `[auth-validation.ts:sanitizeCallbackUrl]` — Credential input validation and open-redirect sanitization.
- `[blob-storage.ts:getBlobReadWriteToken]`, `[blob-storage.ts:isVercelBlobUrl]`, `[blob-storage.ts:toBlobProxyUrl]`, `[blob-storage.ts:uploadProductImageToBlob]`, `[blob-storage.ts:getPrivateBlobByPathname]`, `[blob-storage.ts:listNuevasBlobsFromVercel]`, `[blob-storage.ts:deleteBlobByUrl]` — Private Vercel Blob storage and `/api/blob/*` proxy helpers.
- `[campaign-prompt-types.ts:CAMPAIGN_CATEGORIES]`, `[campaign-prompt-types.ts:CAMPAIGN_ASPECT_RATIOS]`, `[campaign-prompt-types.ts:CAMPAIGN_PLATFORMS]`, `[campaign-prompt-types.ts:DEFAULT_REFERENCE_GALLERY]`, `[campaign-prompt-types.ts:CampaignPromptDTO]`, `[campaign-prompt-types.ts:CreateCampaignPromptInput]` — Shared campaign prompt constants and DTOs.
- `[campaign-prompts.ts:isValidReferenceImage]`, `[campaign-prompts.ts:listCampaignPrompts]`, `[campaign-prompts.ts:createCampaignPrompt]`, `[campaign-prompts.ts:deleteCampaignPrompt]` — Campaign prompt persistence and validation.
- `[cart.ts:CartCustomization]`, `[cart.ts:CartProductVersion]`, `[cart.ts:CartItem]`, `[cart.ts:ShippingMethodId]`, `[cart.ts:SHIPPING_METHODS]`, `[cart.ts:FREE_SHIPPING_THRESHOLD]`, `[cart.ts:DORSAL_PRICE]`, `[cart.ts:PATCH_PRICE]`, `[cart.ts:MAX_ITEM_QUANTITY]`, `[cart.ts:getCustomizationExtra]`, `[cart.ts:resolveProductVersion]`, `[cart.ts:buildCartItemId]`, `[cart.ts:addOrMergeCartItem]`, `[cart.ts:updateCartItemQuantity]`, `[cart.ts:calculateCartSummary]` — Cart line-item merging and UYU total calculation.
- `[catalog.ts:JerseySize]`, `[catalog.ts:ProductType]`, `[catalog.ts:SportId]`, `[catalog.ts:CollectionId]`, `[catalog.ts:EditionType]`, `[catalog.ts:Product]`, `[catalog.ts:ProductGalleryItem]`, `[catalog.ts:ReviewItem]`, `[catalog.ts:URUGUAY_DEPARTMENTS]`, `[catalog.ts:PLAYER_PRESETS]`, `[catalog.ts:CATEGORY_BENTO]`, `[catalog.ts:PRODUCTS]`, `[catalog.ts:HOME_REVIEWS]`, `[catalog.ts:PRODUCT_REVIEWS]`, `[catalog.ts:formatUYU]`, `[catalog.ts:formatUYUShort]`, `[catalog.ts:getInstallmentUYU]`, `[catalog.ts:getProductBySlug]` — Catalog domain types, static fallback data, and UYU formatters.
- `[commerce.ts:PaymentMethodId]`, `[commerce.ts:WHATSAPP_PHONE]`, `[commerce.ts:WHATSAPP_DISPLAY]`, `[commerce.ts:CONTACT_EMAIL]`, `[commerce.ts:PAYMENT_METHODS]`, `[commerce.ts:PAYMENT_TRUST_LABELS]`, `[commerce.ts:LOGISTICS_AGENCIES]`, `[commerce.ts:WHATSAPP_FLOW_NOTE]`, `[commerce.ts:JERSEY_VERSIONS]`, `[commerce.ts:FAQ_ITEMS]`, `[commerce.ts:SIZE_GUIDE_SPECS]`, `[commerce.ts:buildWhatsAppOrderUrl]`, `[commerce.ts:buildWhatsAppInquiryUrl]`, `[commerce.ts:buildWhatsAppContactMessage]`, `[commerce.ts:buildWhatsAppContactUrl]`, `[commerce.ts:buildMailtoContactUrl]`, `[commerce.ts:getRecommendedSizeByHeight]` — Single source of truth for payments, logistics, size guide, and WhatsApp-first handoff URLs.
- `[encryption.ts:encryptField]`, `[encryption.ts:decryptField]`, `[encryption.ts:isEncrypted]`, `[encryption.ts:generateEncryptionKey]` — AES-256-GCM field-level PII encryption (`enc:v1:...`).
- `[env-validation.ts:EnvValidationResult]`, `[env-validation.ts:validateEnv]`, `[env-validation.ts:generateSecureKey]` — Runtime environment variable validation.
- `[image-utils.ts:PLACEHOLDER_IMAGE_SRC]`, `[image-utils.ts:isPlaceholderImage]`, `[image-utils.ts:classifyImageSrc]` — Shared `next/image` URL and optimization classifier.
- `[meta-pixel.ts:META_PIXEL_ID]`, `[meta-pixel.ts:trackMetaPageView]`, `[meta-pixel.ts:trackMetaViewContent]`, `[meta-pixel.ts:trackMetaAddToCart]`, `[meta-pixel.ts:trackMetaInitiateCheckout]`, `[meta-pixel.ts:trackMetaLead]`, `[meta-pixel.ts:trackMetaPurchase]` — Meta Pixel browser tracking helpers.
- `[migration-export.ts:routeAndSlugFromPagePath]`, `[migration-export.ts:discoverPublicPages]`, `[migration-export.ts:extractImportSpecifiers]`, `[migration-export.ts:resolveLocalSpecifier]`, `[migration-export.ts:buildPageMigrationExport]`, `[migration-export.ts:exportAllPublicPages]`, `[migration-export.ts:validateExportCompleteness]` — Public route AST/dependency exporter for Stitch migration.
- `[migration-prompts.ts:STITCH_MIGRATION_AGENTS]`, `[migration-prompts.ts:renderMigrationReadme]`, `[migration-prompts.ts:renderPromptsCatalog]`, `[migration-prompts.ts:renderPerPagePromptFile]` — Markdown prompt and catalog renderers for exported pages.
- `[motion.ts:MOTION_EASE]`, `[motion.ts:MOTION_DURATION]`, `[motion.ts:MOTION_SPRING_DRAWER]` — Shared animation timing and spring tokens.
- `[nuevas-redirects.ts:NUEVAS_REDIRECTS]` — Permanent (`permanent: true`) legacy asset redirects.
- `[order-types.ts:OrderStatus]`, `[order-types.ts:ORDER_STATUS_LABELS]`, `[order-types.ts:ALLOWED_ORDER_TRANSITIONS]`, `[order-types.ts:canTransitionOrderStatus]`, `[order-types.ts:OrderItemInput]`, `[order-types.ts:OrderDTO]` — Order state machine and DTO types.
- `[orders.ts:OrderError]`, `[orders.ts:CreateOrderInput]`, `[orders.ts:createOrderInquiry]`, `[orders.ts:listOrders]`, `[orders.ts:transitionOrderStatus]` — Server-side order creation, listing, and optimistic status transitions.
- `[prisma.ts:prisma]` — Shared `PrismaClient` instance with `@prisma/adapter-pg`.
- `[product-card-utils.ts:DEFAULT_JERSEY_SIZES]`, `[product-card-utils.ts:getProductBadgeClass]`, `[product-card-utils.ts:buildQuickAddCustomization]` — Product card UI helpers.
- `[products.ts:ProductDTO]`, `[products.ts:mapPrismaProductToDTO]`, `[products.ts:getActiveProducts]`, `[products.ts:getActiveProductSlugs]`, `[products.ts:getActiveProductsForSitemap]`, `[products.ts:getAllProducts]`, `[products.ts:getProductBySlugFromDB]`, `[products.ts:getProductsByCollectionFromDB]`, `[products.ts:getProductByIdentifierFromDB]` — Storefront product queries and DTO mapping.
- `[rate-limit.ts:getClientIp]`, `[rate-limit.ts:RateLimitResult]`, `[rate-limit.ts:checkRateLimit]`, `[rate-limit.ts:rateLimitResponse]` — In-memory sliding/fixed-window rate limiter returning HTTP `429`.
- `[sorteo.ts:SORTEO_CONFIG]`, `[sorteo.ts:EMAIL_REGEX]`, `[sorteo.ts:normalizeUyWhatsapp]`, `[sorteo.ts:suggestEmailTypo]`, `[sorteo.ts:generateReferralCode]`, `[sorteo.ts:isSorteoClosed]`, `[sorteo.ts:buildSorteoWhatsAppShareUrl]` — Giveaway campaign config, Uruguayan mobile normalization, and referral helpers.
- `[text-utils.ts:slugifyText]` — Accent-stripping URL slug generator.
- `[utils.ts:cn]` — Tailwind class merger (`clsx` + `tailwind-merge`).
- `[zernio-client.ts:createZernioEventId]`, `[zernio-client.ts:trackZernioEvent]`, `[zernio-client.ts:identifyZernioUser]` — Client-side Zernio analytics wrappers.
- `[zernio-server.ts:SendZernioServerEventInput]`, `[zernio-server.ts:sendZernioServerEvent]` — Server-side Zernio HTTP event dispatcher.

## Invariants
- `[admin-auth.ts:requireAdminSession]` — Requires an authenticated session with `user.id` (`401`) and `user.role === 'ADMIN'` (`403`).
- `[admin-products.ts:normalizeImages]` — Guarantees at most one `isCover` image per product (defaulting index `0` when non-empty) and contiguous `0..n-1` positions; `[admin-products.ts:uploadAdminProductImage]` enforces allowed MIME types, `<= 4MB` size, and magic-byte matching.
- `[admin-products.ts:getPublicProductImage]` — Serves images only for `active: true` products.
- `[auth-validation.ts:validateEmail,validateName,validateNewPassword,sanitizeCallbackUrl]` — Enforces normalized emails (`<= 200` chars), trimmed names (`2..160` chars), strong passwords (`8..128` chars with digit/lower/upper/special), and relative/same-origin callback URLs defaulting to `'/cuenta'`.
- `[cart.ts:addOrMergeCartItem,updateCartItemQuantity,calculateCartSummary]` — Caps per-line quantity at `MAX_ITEM_QUANTITY` (`10`) and waives shipping when empty or `subtotalWithCustom >= FREE_SHIPPING_THRESHOLD` (`8290`).
- `[encryption.ts:encryptField,decryptField]` — Requires a 32-byte base64 `ENCRYPTION_KEY`, encrypts with AES-256-GCM (`enc:v1:<iv>:<ct>:<tag>`), and passes through legacy unprefixed strings on decrypt while throwing on malformed/tampered `enc:v1:` payloads.
- `[env-validation.ts:validateEnv]` — Requires `DATABASE_URL` and `AUTH_SECRET` outside Next.js build time (`isBuildTime()`).
- `[image-utils.ts:classifyImageSrc]` — Accepts only `/`, `data:`, `blob:`, or `http(s):` URLs and flags SVG, `/api/images/`, `/api/blob/`, and unconfigured remote hosts as `unoptimized: true`.
- `[migration-export.ts:discoverPublicPages,resolveLocalSpecifier,validateExportCompleteness]` — Excludes `/admin`, `/api`, `_`-prefixed dirs, `.next`, `node_modules`, and `generated`; enforces repo-root containment and complete dependency-graph coverage.
- `[order-types.ts:ALLOWED_ORDER_TRANSITIONS]` — `CONFIRMED` and `NOT_COMPLETED` are terminal; `INQUIRY` transitions only to `PENDING_PAYMENT` or `NOT_COMPLETED`; `PENDING_PAYMENT` transitions only to `CONFIRMED` or `NOT_COMPLETED`.
- `[orders.ts:createOrderInquiry,transitionOrderStatus]` — Recomputes line prices from active DB products, clamps `totalUyu` to `[0, 2_147_483_647]`, encrypts `buyerPhone`, `address`, and `docCi`, and enforces optimistic concurrency on status updates (`409` on conflict).
- `[products.ts:productPublicSelect,mapPrismaProductToDTO]` — Never selects `ProductImage.data` on public queries; filters strictly by `active: true` (except `getAllProducts`), disables customization for `'Retro Histórica'`, and falls back to `DEFAULT_FALLBACK_PRICE_UYU` (`2200`) / `PLACEHOLDER_IMAGE_SRC`.
- `[rate-limit.ts:checkRateLimit]` — Bounds in-memory buckets to `MAX_BUCKETS` (`10_000`) and prunes expired entries at most once per `60s`.
- `[sorteo.ts:normalizeUyWhatsapp,suggestEmailTypo]` — Accepts only Uruguayan `09XXXXXXX` numbers and evaluates all `COMMON_EMAIL_DOMAINS` without early-return to avoid domain enumeration timing leaks.
- `[zernio-client.ts:trackZernioEvent]` & `[zernio-server.ts:sendZernioServerEvent]` — Never throw when analytics globals or `ZERNIO_API_KEY` are absent; server dispatch enforces a `4000ms` timeout.

## Side Effects
- `[prisma.ts:prisma]` — Instantiates `PrismaPg`/`PrismaClient` at module load and caches on `globalThis.prisma` in non-production.
- `[admin-products.ts:*]`, `[products.ts:*]`, `[orders.ts:*]`, `[campaign-prompts.ts:*]` — Read/write PostgreSQL (`Product`, `ProductImage`, `Order`, `CampaignPrompt`) via Prisma.
- `[admin-products.ts:revalidateCatalogPaths]` — Calls Next.js `revalidatePath` for `'/'`, `'/catalogo'`, `'/admin'`, and `'/producto/<slug>'`.
- `[blob-storage.ts:*]` & `[admin-nuevas.ts:getPublicNuevasImages]` — Calls Vercel Blob (`put`, `get`, `list`, `del`) or reads `public/nuevas` on disk.
- `[rate-limit.ts:checkRateLimit]` — Mutates module-level `buckets` `Map` and `lastPruneAt`.
- `[meta-pixel.ts:*]` & `[zernio-client.ts:*]` — Invoke `window.fbq` / `window.zernio` in the browser.
- `[zernio-server.ts:sendZernioServerEvent]` — Sends HTTP `POST` to `https://zernio.com/api/v1/events`.
- `[migration-export.ts:*]` — Reads directory trees and source files from the local filesystem.

## Verification
- Run: `pnpm test`
