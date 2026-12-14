# Admin Components (`src/components/admin`)

## Overview
Client components for the store administration panel: product catalog and order management (`AdminDashboard`, `AdminOrdersPanel`), product creation/editing with AI autofill and image management (`AdminProductForm`, `NuevasImagePicker`), and campaign prompt management (`CampaignPromptForm`, `CampaignPromptsGallery`).

## Interface
- `[src/components/admin/AdminDashboard.tsx:AdminDashboard]` — Main admin dashboard accepting `{ initialProducts: AdminProductDTO[]; initialOrders?: OrderDTO[] }` (`initialOrders` defaults to `[]`) with product table, toggle/delete actions, and order tab.
- `[src/components/admin/AdminOrdersPanel.tsx:AdminOrdersPanel]` — Orders management panel accepting `{ initialOrders: OrderDTO[] }` with status filtering and transition buttons.
- `[src/components/admin/AdminProductForm.tsx:AdminProductForm]` — Product create/edit form accepting `AdminProductFormProps` (`mode: 'create' | 'edit'`, `initialProduct?: AdminProductDTO`, `availableNuevasImages?: NuevasImageAsset[]`).
- `[src/components/admin/NuevasImagePicker.tsx:NuevasImagePicker]` — Picker modal/panel for `/nuevas` assets accepting `NuevasImagePickerProps` (`assets`, `selectedUrls`, `onAddImage`, `onClose`).
- `[src/components/admin/CampaignPromptForm.tsx:CampaignPromptForm]` — Form (no props) for creating campaign prompts with reference images, aspect ratio (`4:5`, `9:16`, `1:1`, `16:9`), and platform.
- `[src/components/admin/CampaignPromptsGallery.tsx:CampaignPromptsGallery]` — Filterable gallery of campaign prompt cards accepting `{ initialPrompts: CampaignPromptDTO[] }`.

## Invariants
- `[src/components/admin/AdminDashboard.tsx:AdminDashboard]` `activeTab` defaults to `'products'` unless `?tab=orders`; `statusFilter` defaults to `'all'` unless `'active'`/`'inactive'`; sale pricing is active only when `basePrice > 0 && salePriceNum > 0 && salePriceNum < basePrice`; row actions disable while `busyUid === product.uid`; `handleConfirmDelete` early-returns if `deleteTarget` is `null`.
- `[src/components/admin/AdminOrdersPanel.tsx:AdminOrdersPanel]` `statusFilter` validates `?orderStatus=` against `VALID_ORDER_STATUSES` (`ALL`, `INQUIRY`, `PENDING_PAYMENT`, `CONFIRMED`, `NOT_COMPLETED`), falling back to `'ALL'`; `handleTransition` requires `res.ok && data.order`; `useIsClient` via `useSyncExternalStore` renders ISO slice on SSR and `Intl.DateTimeFormat('es-UY')` on client.
- `[src/components/admin/AdminProductForm.tsx:AdminProductForm]` `buildIdentifiers` strips leading `'camiseta '`, truncates slug to `160` chars and SKU to `'CAM-' + uppercase` (`100` chars); `handleTitleChange` auto-populates slug/SKU only in `mode === 'create'` when untouched; `applyDiscount(pct)` requires `0 < pct < 100` and `baseNum > 0`; `#product-file-upload` renders only when `mode === 'edit'`; `handleAutofill` only overwrites blank fields unless `overwriteAdvanced` is `true` or `allowPlaceholderReplace` replaces `'actual'`/`'A confirmar'`; image removal promotes index `0` to `isCover: true` if no cover remains.
- `[src/components/admin/NuevasImagePicker.tsx:NuevasImagePicker]` Disables and guards buttons whose `asset.url` is already in `selectedUrls`.
- `[src/components/admin/CampaignPromptForm.tsx:CampaignPromptForm]` Caps `referenceImages` at `8` items, skips duplicate URLs, and limits file upload to `4` images (`image/webp,image/png,image/jpeg`).
- `[src/components/admin/CampaignPromptsGallery.tsx:CampaignPromptsGallery]` Clamps `activeIndex` to `[0, Math.max(0, images.length - 1)]` and requires two-step confirmation via `confirmDeleteId` before deleting.

## Side Effects
- `[src/components/admin/AdminDashboard.tsx:AdminDashboard]` Calls `router.replace` for URL params, attaches `document` `keydown` (`Escape`) when `deleteTarget` is set, and sends `PATCH /api/admin/products/${uid}` and `DELETE /api/admin/products/${uid}`.
- `[src/components/admin/AdminOrdersPanel.tsx:AdminOrdersPanel]` Calls `router.replace` for `orderStatus` and sends `PATCH /api/admin/orders/${orderId}`.
- `[src/components/admin/AdminProductForm.tsx:AdminProductForm]` Attaches `window` `beforeunload` when `isDirty` is `true`; sends `POST /api/admin/images`, `POST /api/admin/products/autofill`, and `POST /api/admin/products` or `PATCH /api/admin/products/${uid}` followed by `router.push`/`router.refresh`.
- `[src/components/admin/CampaignPromptForm.tsx:CampaignPromptForm]` Sends `POST /api/admin/campanas/upload` (`FormData`) and `POST /api/admin/campanas`, then navigates to `/admin/campanas` via `router.push` + `router.refresh`.
- `[src/components/admin/CampaignPromptsGallery.tsx:CampaignPromptsGallery]` Copies prompt text via `navigator.clipboard.writeText` with a `2200ms` timeout and sends `DELETE /api/admin/campanas/${id}`.

## Verification
- Run: `pnpm test`
