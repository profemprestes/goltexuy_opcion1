# Checkout Subcomponents (`src/components/checkout`)

## Overview
Subcomponents for the multi-step checkout experience: a modal for editing jersey customization (dorsal name/number and Copa América patch) on an existing cart item, and the order confirmation view with WhatsApp handoff.

## Interface
- `[src/components/checkout/CheckoutEditModal.tsx:CheckoutEditModal]` — Modal dialog component accepting `CheckoutEditModalProps` (`editingItem: CartItem | null`, `editDorsalEnabled`, `setEditDorsalEnabled`, `editPlayerName`, `setEditPlayerName`, `editPlayerNumber`, `setEditPlayerNumber`, `editCopaPatch`, `setEditCopaPatch`, `onClose`, `onSave`) to edit customization options on a cart item.
- `[src/components/checkout/CheckoutSuccessView.tsx:ConfirmedOrderSnapshot]` — Exported interface (`orderCode`, `total`, `itemsCount`, `paymentLabel`, `deptName`, `methodLabel`, `buyerName`, `buyerEmail`, `whatsappUrl`).
- `[src/components/checkout/CheckoutSuccessView.tsx:CheckoutSuccessView]` — Confirmation view component accepting `{ confirmedOrder: ConfirmedOrderSnapshot, onWhatsAppHandoff?: () => void, onEditOrder?: () => void }`.

## Invariants
- `[src/components/checkout/CheckoutEditModal.tsx:CheckoutEditModal]` Renders only when `editingItem` is truthy, with `role="dialog"`, `aria-modal="true"`, and `aria-labelledby="edit-custom-modal-title"`.
- `[src/components/checkout/CheckoutEditModal.tsx:CheckoutEditModal]` Player name input (`#edit-player-name`) enforces `maxLength={14}` and uppercases input via `e.target.value.toUpperCase()`.
- `[src/components/checkout/CheckoutEditModal.tsx:CheckoutEditModal]` Player number input (`#edit-player-number`) enforces `maxLength={2}`, `inputMode="numeric"`, and strips non-digits via `e.target.value.replace(/\D/g, '')`.
- `[src/components/checkout/CheckoutEditModal.tsx:CheckoutEditModal]` Dorsal name and number inputs render only when `editDorsalEnabled` is `true`.
- `[src/components/checkout/CheckoutEditModal.tsx:CheckoutEditModal]` `useReducedMotion()` disables scale transform animation and sets transition duration to `0.15`.
- `[src/components/checkout/CheckoutSuccessView.tsx:CheckoutSuccessView]` `firstName` defaults to `'Crack'` when `confirmedOrder.buyerName.trim().split(' ')[0]` is empty.
- `[src/components/checkout/CheckoutSuccessView.tsx:CheckoutSuccessView]` Edit order button renders only when `onEditOrder` is defined; WhatsApp handoff anchor enforces `target="_blank"` and `rel="noopener noreferrer"`.
- `[src/components/checkout/CheckoutSuccessView.tsx:CheckoutSuccessView]` `useReducedMotion()` disables `translate3d` transform animation and sets transition duration to `0.15`.

## Side Effects
- `[src/components/checkout/CheckoutEditModal.tsx:useEffect]` Registers a `keydown` listener on `window` when `editingItem` is truthy to invoke `onClose()` on `Escape`, and removes it on cleanup.
- `[src/components/checkout/CheckoutEditModal.tsx:CheckoutEditModal]` Invokes `onClose` on backdrop/close/cancel, `onSave` on form submit, and state setters on input changes.
- `[src/components/checkout/CheckoutSuccessView.tsx:CheckoutSuccessView]` Invokes `onWhatsAppHandoff?.()` on WhatsApp link click and `onEditOrder` on edit order button click.

## Verification
- Run: `pnpm test`
