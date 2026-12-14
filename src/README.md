# Source (`src`)

## Overview
Application source root for Goltex.uy containing Next.js App Router routes and API handlers (`app/`), UI components (`components/`), client state providers (`context/`), hooks (`hooks/`), domain/server utilities (`lib/`), TypeScript augmentations (`types/`), Auth.js v5 configuration (`auth.ts`), and request security proxy (`proxy.ts`).

## Interface
- `[auth.ts:isGoogleAuthConfigured]` — Boolean indicating whether Google OAuth credentials (`AUTH_GOOGLE_ID`/`GOOGLE_CLIENT_ID` and `AUTH_GOOGLE_SECRET`/`GOOGLE_CLIENT_SECRET`) are configured.
- `[auth.ts:handlers,auth,signIn,signOut]` — NextAuth v5 route handlers, session helper, `signIn`, and `signOut` exported from `NextAuth(authConfig)`.
- `[auth.ts:authConfig]` — Configures `PrismaAdapter(prisma)`, JWT sessions, `/login` signIn/error pages, conditional Google provider, Credentials provider, and `jwt` / `redirect` / `session` callbacks.
- `[proxy.ts:proxy]` — Request proxy returning `NextResponse.next()` with per-request CSP nonce and security headers.
- `[proxy.ts:config.matcher]` — Route matcher excluding `api/`, `_next/static`, `_next/image`, `favicon.ico`, `sitemap.xml`, `robots.txt`, `logos`, `images`, `iconos`, and `nuevas`.
- `./app/README.md` — App Router pages, layouts, and `/api/*` Route Handlers.
- `./components/README.md` — Storefront, checkout, auth, sorteo, and admin UI components.
- `./context/README.md` — Client-side `StoreContext` and `ThemeContext` providers.
- `./hooks/README.md` — Shared React hooks (`useIsMobile`).
- `./lib/README.md` — Domain logic, Prisma queries, commerce rules, encryption, and storage helpers.
- `./types/README.md` — Global TypeScript module augmentations (`next-auth.d.ts`).

## Invariants
- `[auth.ts:authConfig.session.strategy]` — Session strategy is fixed to `"jwt"` even with `PrismaAdapter(prisma)`.
- `[auth.ts:Credentials.authorize]` — Normalizes email via `normalizeEmail`, enforces `checkRateLimit("auth-email:<email>", 5, 15 * 60_000)` with a `100ms` delay when blocked, and always runs `bcrypt.compare` against `user?.passwordHash ?? dummyHash` to prevent timing-based email enumeration.
- `[auth.ts:callbacks.jwt]` — Invalidates the session (`null`) if the user no longer exists or `dbUser.passwordChangedAt > token.authTime`, and refreshes `token.role` from `dbUser.role`.
- `[auth.ts:callbacks.redirect]` — Sanitizes relative URLs via `sanitizeCallbackUrl`, allows absolute URLs only when `parsed.origin === baseUrl`, and otherwise falls back to `${baseUrl}/cuenta`.
- `[proxy.ts:generateNonce]` — Generates a 16-byte (32-hex-char) cryptographic CSP nonce per request via `crypto.getRandomValues`.
- `[proxy.ts:proxy]` — Enforces `Content-Security-Policy` (`default-src 'self'`, nonce-gated `script-src`, `frame-ancestors 'none'`, `object-src 'none'`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy`.

## Side Effects
- `[auth.ts:Credentials.authorize,callbacks.jwt]` — Queries `prisma.user.findUnique`, mutates in-memory rate-limit buckets, and awaits `setTimeout(100)` on rate-limit denial.
- `[auth.ts:PrismaAdapter]` — Reads/writes OAuth `User` and `Account` records in PostgreSQL via Prisma.
- `[proxy.ts:proxy]` — Sets `x-csp-nonce` and security headers on outgoing `NextResponse` objects.

## Verification
- Run: `pnpm test`
