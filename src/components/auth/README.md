# Authentication & Account Components (`src/components/auth`)

## Overview
Client components and hooks for authentication flows (login, registration, password reset, Google OAuth, NextAuth session provider), accessible HTML5/ARIA form validation, account menu, and the customer account dashboard.

## Interface
- `[src/components/auth/AccountDashboard.tsx:AccountOrderSummary]` — Exported interface summarizing customer order fields (`id`, `orderCode`, `status`, `totalUyu`, `shippingMethod`, `paymentMethod`, `department`, `itemsCount`, `createdAt`).
- `[src/components/auth/AccountDashboard.tsx:AccountProfileData]` — Exported interface for authenticated user profile and orders (`id`, `name`, `email`, `image`, `role: 'CUSTOMER' | 'ADMIN'`, `phone`, `department`, `locality`, `address`, `docCi`, `orders`).
- `[src/components/auth/AccountDashboard.tsx:AccountDashboard]` — Client dashboard component accepting `{ initialProfile: AccountProfileData }`.
- `[src/components/auth/AuthCard.tsx:AuthCardProps]` — Internal props interface (`title`, `subtitle`, `children`, `footer?`).
- `[src/components/auth/AuthCard.tsx:AuthCard]` — Shared card wrapper for auth pages.
- `[src/components/auth/AuthProvider.tsx:AuthProvider]` — Client wrapper providing NextAuth `SessionProvider`.
- `[src/components/auth/ForgotPasswordForm.tsx:ForgotPasswordForm]` — Client form for requesting password reset emails.
- `[src/components/auth/GoogleSignInButton.tsx:GoogleSignInButtonProps]` — Internal props interface (`callbackUrl?`, `label?`, `disabled?`).
- `[src/components/auth/GoogleSignInButton.tsx:GoogleSignInButton]` — Google OAuth sign-in button (`callbackUrl = '/cuenta'`, `label = 'Continuar con Google'`, `disabled = false`).
- `[src/components/auth/LoginForm.tsx:LoginFormProps]` — Internal props interface (`googleEnabled`, `callbackUrl?`, `initialError?`).
- `[src/components/auth/LoginForm.tsx:LoginForm]` — Credentials and optional Google login form (`callbackUrl = '/cuenta'`, `initialError = null`).
- `[src/components/auth/PasswordField.tsx:PasswordField]` — Accessible password input with visibility toggle accepting `PasswordFieldProps`.
- `[src/components/auth/RegisterForm.tsx:RegisterForm]` — Registration form accepting `RegisterFormProps` (`googleEnabled`, `callbackUrl = '/cuenta'`).
- `[src/components/auth/ResetPasswordForm.tsx:ResetPasswordForm]` — Password reset form accepting `ResetPasswordFormProps` (`token: string`).
- `[src/components/auth/useAccessibleFormValidation.ts:useAccessibleFormValidation]` — Hook accepting `formRef: React.RefObject<HTMLFormElement | null>` to synchronize `aria-invalid`, `aria-describedby`, and a polite live region.
- `[src/components/auth/UserAccountMenu.tsx:UserAccountMenu]` — Header account dropdown accepting `UserAccountMenuProps` (`compact = false`).

## Invariants
- `[src/components/auth/AccountDashboard.tsx:ORDER_STATUS_BADGES]` Maps `INQUIRY`, `PENDING_PAYMENT`, `CONFIRMED`, `NOT_COMPLETED`, falling back to `INQUIRY` for unknown statuses; `confirmedOrdersCount` and `totalSpentUyu` filter strictly by `o.status === 'CONFIRMED'`.
- `[src/components/auth/AccountDashboard.tsx:AccountDashboard]` Admin badge and `/admin` link render only when `initialProfile.role === 'ADMIN'`; `useIsClient` uses `useSyncExternalStore` (`false` on server, `true` on client).
- `[src/components/auth/AccountDashboard.tsx:handleSave]` Enforces native HTML5 validity (`account-name` required, `minLength={2}`, `maxLength={160}`) and focuses the first `:invalid` element before submitting.
- `[src/components/auth/ForgotPasswordForm.tsx:handleSubmit]` & `[src/components/auth/LoginForm.tsx:handleSubmit]` Enforce native HTML5 validity on required `type="email"` input, focus `:invalid` on failure, and normalize email via `trim().toLowerCase()`.
- `[src/components/auth/GoogleSignInButton.tsx:GoogleSignInButton]` Ignores clicks when `disabled` or `isLoading` is `true`.
- `[src/components/auth/LoginForm.tsx:LoginForm]` Renders `GoogleSignInButton` only when `googleEnabled` is truthy.
- `[src/components/auth/PasswordField.tsx:PasswordField]` Derives `errorId` as `${id}-error`, sets `aria-invalid='true'` only when `serverError` is truthy, and sets `spellCheck={false}`.
- `[src/components/auth/RegisterForm.tsx:handleSubmit]` Enforces `form.checkValidity()` (`name` `minLength={2}`/`maxLength={160}`, `password` `minLength={8}`/`pattern={PASSWORD_PATTERN}`), trims `name`, and trims+lowercases `email`.
- `[src/components/auth/ResetPasswordForm.tsx:ResetPasswordForm]` Renders an invalid-link alert with link to `/recuperar-contrasena` when `token` is falsy, and a confirmation with link to `/login` when `done` is `true`; enforces `form.checkValidity()` and `PASSWORD_PATTERN`.
- `[src/components/auth/useAccessibleFormValidation.ts:syncAria]` Uses `:user-invalid` when `CSS.supports?.('selector(:user-invalid)')` is `true` else `.user-invalid-fallback`; debounces live-region announcements by `500ms`, deduplicates per field via `WeakSet`, and strips `[aria-hidden="true"]` while expanding `[role="img"][aria-label]`.
- `[src/components/auth/UserAccountMenu.tsx:UserAccountMenu]` Returns `null` when `session?.user` is missing; gates `/admin` menu item on `session.user.role === 'ADMIN'`; falls back display name from `name` to `email` to `'Mi Cuenta'`.
- `[src/components/auth/UserAccountMenu.tsx:handleMenuKeyDown]` Supports `Escape` (closes menu and focuses `triggerRef`) and `ArrowDown`/`ArrowUp`/`Home`/`End` wrap-around navigation across `[role="menuitem"]`.

## Side Effects
- `[src/components/auth/AccountDashboard.tsx:handleSave]` Sends `PATCH /api/account` and calls `useSession().update({ name: name.trim() })` on success; sign-out calls `signOut({ callbackUrl: '/' })`.
- `[src/components/auth/ForgotPasswordForm.tsx:handleSubmit]` Sends `POST /api/auth/forgot-password`.
- `[src/components/auth/GoogleSignInButton.tsx:handleGoogleSignIn]` Calls `signIn('google', { callbackUrl })`.
- `[src/components/auth/LoginForm.tsx:handleSubmit]` Calls `signIn('credentials', { email, password, redirect: false })` and navigates via `router.push(callbackUrl)` + `router.refresh()`.
- `[src/components/auth/RegisterForm.tsx:handleSubmit]` Sends `POST /api/auth/register`, then calls `signIn('credentials', ...)` and navigates to `/login` on sign-in error or `callbackUrl` on success.
- `[src/components/auth/ResetPasswordForm.tsx:handleSubmit]` Sends `POST /api/auth/reset-password`.
- `[src/components/auth/useAccessibleFormValidation.ts:useEffect]` Appends `<div aria-live="polite" className="sr-only">` to `formRef.current`, mutates `aria-invalid`/`aria-describedby`, schedules `setTimeout` (`500ms` / `0ms`), and manages `blur`, `input`, `change`, `invalid`, and `reset` listeners.
- `[src/components/auth/UserAccountMenu.tsx:useEffect]` Registers `document` `mousedown`/`keydown` listeners while `open` is `true`; sign-out item calls `signOut({ callbackUrl: '/' })`.

## Verification
- Run: `pnpm test`
