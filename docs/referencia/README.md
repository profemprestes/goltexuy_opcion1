# Design System Reference (`docs/referencia`)

## Overview
Reference implementation for the Goltex.uy Design System showcase page, interactive semantic color token explorer, multi-state component workbench, theme shell, and motion primitives.

## Interface
- `[page.tsx:metadata]`: Exported Next.js `Metadata` object defining the Design System page title and description.
- `[page.tsx:DesignSystemPage]`: Default-exported Next.js page component rendering `DesignSystemThemeShell` with hero, `TokenExplorer`, `ComponentWorkbench`, typography scale, spacing/radius tokens, and Figma component ledger.
- `[DesignSystemThemeShell.tsx:DesignSystemTheme]`: Exported type alias (`SiteTheme`) re-exported from `@/context/ThemeContext`.
- `[DesignSystemThemeShell.tsx:useDesignSystemTheme]`: Exported hook delegating to `useTheme()` from `@/context/ThemeContext`.
- `[DesignSystemThemeShell.tsx:DesignSystemThemeShell]`: Exported Client Component wrapping children in a themed container (`dark` | `light`).
- `[DesignSystemThemeShell.tsx:ThemeModeSwitch]`: Exported Client Component rendering the `'dark'` / `'light'` theme toggle group.
- `[MotionPrimitives.tsx:LiveSyncPulse]`: Exported `React.memo` Client Component rendering a pulsing live-sync badge (`{ label: string }`).
- `[MotionPrimitives.tsx:MagneticActionProps]`: Internal/component props interface (`children`, `href?`, `target?`, `rel?`, `onClick?`, `variant?`, `className?`, `type?`).
- `[MotionPrimitives.tsx:MagneticAction]`: Exported Client Component rendering a magnetic-hover `<a>` or `<button>`.
- `[ComponentWorkbench.tsx:ComponentWorkbench]`: Exported Client Component (`'use client'`, no props) rendering a 5-state interactive component sandbox, density selector, Figma node link, and engineering spec breakdown.
- `[TokenExplorer.tsx:TokenExplorer]`: Exported Client Component (`'use client'`, no props) rendering a searchable and filterable semantic color token explorer, skeleton toggle, sticky token inspector, and hairline token ledger.
- `[globals.css]` & `[product_template.csv]`: Static reference stylesheet and CSV product template assets.

## Invariants
- `[DesignSystemThemeShell.tsx:'use client']`: Client-component boundary is required for `useTheme()` and `framer-motion`.
- `[DesignSystemThemeShell.tsx:DesignSystemThemeShell]`: Root wrapper `div` binds `data-ds-theme={theme}`.
- `[DesignSystemThemeShell.tsx:ThemeModeSwitch]`: Enforces mutually exclusive `aria-pressed` state (`theme === 'dark'` | `theme === 'light'`) and shared `layoutId="ds-theme-pill"` inside `role="group"`.
- `[MotionPrimitives.tsx:'use client']`: Client-component boundary is required for Framer Motion hooks and DOM ref/mouse handlers.
- `[MotionPrimitives.tsx:LiveSyncPulse]`: Memoized via `React.memo` and hides the pulsing animation ring under `prefers-reduced-motion` via `motion-reduce:hidden`.
- `[MotionPrimitives.tsx:MagneticAction]`: Disables cursor-tracking motion when `useReducedMotion()` is `true` or `ref.current` is `null`; scales spring displacement by `0.22` outside React state via `useMotionValue`/`useSpring`/`useTransform`; renders `<a>` when `href` is provided, otherwise `<button type={type}>` (`type` defaults to `'button'`, `variant` defaults to `'primary'`).
- `[page.tsx:DesignSystemPage]`: Clamps spacing preview bar width via `Math.min(sp.px * 2.5, 140)` and sets `rel="noopener noreferrer"` on `target="_blank"` Figma links.
- `[ComponentWorkbench.tsx:activeTabMeta]`: Falls back to `STATE_TABS[0]` if `STATE_TABS.find(...)` returns `undefined`.
- `[ComponentWorkbench.tsx:isFieldInvalid]`: Requires `formInput.trim().length >= 2` (`minLength={2}`, `required` on `#workbench-query`); `showFieldError` is `true` only when `formTouched && isFieldInvalid`.
- `[ComponentWorkbench.tsx:density]`: Density controls render only when `activeState === 'default'`; stage container always binds `data-density={density}` and CSS custom property `'--density': density`.
- `[TokenExplorer.tsx:selectedToken]`: Initializes to `COLOR_TOKENS.find((t) => t.id === 'brand-primary-container') ?? COLOR_TOKENS[0]`.
- `[TokenExplorer.tsx:hasValidationError]`: True only when `hasInteracted && trimmed.length === 1`; `filteredTokens` applies text needle matching only when `trimmed.length >= 2`.
- `[TokenExplorer.tsx:activeHex]`: Selects `selectedToken.lightHex` when `theme === 'light'`, otherwise `selectedToken.hex`.
- `[TokenExplorer.tsx:useEffect]`: CSS Custom Highlight API (`'token-match'`) runs only when `window`, `CSS`, `'highlights' in CSS`, and `Highlight` are defined, and sets highlights only when `trimmed.length >= 2 && !simulateLoading && listRef.current && ranges.length > 0`.

## Side Effects
- `[DesignSystemThemeShell.tsx:ThemeModeSwitch]`: Invokes `setTheme('dark')` or `setTheme('light')` from `useTheme()` on button click.
- `[MotionPrimitives.tsx:MagneticAction]`: Mutates Framer Motion values `rawX` and `rawY` via `.set(...)` in `handleMouseMove`, resets both to `0` in `handleMouseLeave`, and invokes optional `onClick` when rendered as `<button>`.
- `[ComponentWorkbench.tsx:handleQuickAdd]`: Calls `announcePolite(...)` and schedules `window.setTimeout(..., 1400)` to reset `isAdded`.
- `[ComponentWorkbench.tsx:handleFieldBlur]`: Calls `announcePolite(...)` when `formInput.trim().length < 2`.
- `[ComponentWorkbench.tsx:handleFormSubmit]`: Calls `e.preventDefault()`, focuses `inputRef.current` on invalid submit, calls `announcePolite(...)`, and schedules `window.setTimeout(..., 2000)` to reset `submittedNotice` on valid submit.
- `[ComponentWorkbench.tsx:onChange]`: Calls `announcePolite('')` on `#workbench-query` when `e.target.value.trim().length >= 2`.
- `[ComponentWorkbench.tsx:onClick]`: `'Simular error'` button focuses `inputRef.current` and calls `announcePolite(...)`.
- `[TokenExplorer.tsx:useEffect]`: Mutates global `CSS.highlights` registry (`'token-match'` delete/set) and deletes `'token-match'` on cleanup.
- `[TokenExplorer.tsx:handleCopy]`: Writes to `navigator.clipboard.writeText(value)`, calls `announcePolite(...)`, and schedules `window.setTimeout(..., 1500)` to clear `copiedKey`.
- `[TokenExplorer.tsx:resetFilters]`: Calls `announcePolite('Filtros restablecidos')`.
- `[TokenExplorer.tsx:handleSearchBlur]`: Calls `announcePolite(...)` when `trimmed.length === 1`.

## Verification
- Run: `pnpm test`
