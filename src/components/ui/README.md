# UI Primitives (`src/components/ui`)

## Overview
Shared foundational UI primitives (`Badge`, `Button`, `Input`) built with Tailwind CSS class-variance-authority (`cva`) and `cn` class merging for consistent styling and touch-target sizing across the application.

## Interface
- `[src/components/ui/badge.tsx:BadgeProps]` — Exported interface extending `React.HTMLAttributes<HTMLDivElement>` and `VariantProps<typeof badgeVariants>` (`variant?: "default" | "secondary" | "gold" | "destructive" | "valid" | "outline"`).
- `[src/components/ui/badge.tsx:Badge]` — Function component rendering a `<div>` with `cn(badgeVariants({ variant }), className)`.
- `[src/components/ui/badge.tsx:badgeVariants]` — `cva` variant helper for badge styles.
- `[src/components/ui/button.tsx:ButtonProps]` — Exported interface extending `React.ButtonHTMLAttributes<HTMLButtonElement>` and `VariantProps<typeof buttonVariants>` (`variant?: "default" | "destructive" | "outline" | "secondary" | "ghost" | "link"`, `size?: "default" | "sm" | "lg" | "icon"`).
- `[src/components/ui/button.tsx:Button]` — `React.forwardRef<HTMLButtonElement, ButtonProps>` button component.
- `[src/components/ui/button.tsx:buttonVariants]` — `cva` variant helper for button styles and sizes.
- `[src/components/ui/input.tsx:Input]` — `React.forwardRef<HTMLInputElement, React.ComponentProps<"input">>` input component with `Input.displayName = "Input"`.

## Invariants
- `[src/components/ui/badge.tsx:badgeVariants]` `defaultVariants` sets `variant` to `"default"` when unspecified.
- `[src/components/ui/button.tsx:buttonVariants]` `defaultVariants` sets `variant` to `"default"` and `size` to `"default"` when unspecified; all size variants enforce at least `min-h-10` or `h-10 w-10` (`lg` uses `min-h-12`).
- `[src/components/ui/button.tsx:Button]` `type` prop defaults to `"button"` when omitted.
- `[src/components/ui/input.tsx:Input]` `type` prop defaults to `"text"` when omitted; base classes enforce `min-h-11` and `w-full`.

## Side Effects
- None

## Verification
- Run: `pnpm test`
