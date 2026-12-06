---
name: ui-notes-bootstrap
description: Bootstrap verifiable UI guidelines and minimal design tokens for a new frontend project using https://ui.im0o.top. Use when starting a new web app, creating DESIGN.md or tokens.css, or locking UI rules before building pages.
---

Establish a concise, checkable UI spec and minimal token set before building pages.

## 1. Design Read

Inspect the repo first (stack, existing styling/component library, target screens). Write a one-sentence brief covering page type, audience, visual density, motion restraint, and theme mode (single or light/dark). Ask at most one branching question if a key direction is ambiguous.

**Done when**: the design brief and single base styling/component strategy are settled.

## 2. Minimal Semantic Tokens

Define only the tokens the project immediately needs across four groups:

- **Surface & Color**: page background, elevated surface, hover/active surface, three text contrast tiers (body >= 4.5:1, controls/icons >= 3:1), one accent, semantic status colors.
- **Typography**: font stack, 3–4 scale stops with inverse line-height, tight display tracking, loose uppercase label tracking, `tabular-nums` for dynamic or aligned numbers.
- **Spacing & Geometry**: 4/8px scale, ~3x spacing between groups vs within groups, concentric nested radius (`r_in = r_out - padding`).
- **Motion**: purpose-based durations (open 200–250ms, close ~150ms), standard easing curve, and `prefers-reduced-motion` fallback.

**Done when**: the token file (`tokens.css` or theme config) covers all four groups with concrete numeric values.

## 3. Curate Rules from UI Notes

Read `https://ui.im0o.top/llms.txt` and follow its reading instructions to pull the relevant tracks and cases:

- Adopt `foundation` and `anti-slop` as baseline rules; drop items irrelevant to this product and note why.
- Pick 5–10 `craft` defaults that match the product's tone, plus any `usage` rules for recurring controls.
- List at most 2–3 `inspiration` case IDs as optional references.

Write the spec into `DESIGN.md` (or the repo's existing design doc) using numeric thresholds and observable pass/fail checks.

**Done when**: every rule in the spec can be checked directly in code or a browser.

## 4. Validate on the First Screen

Apply the tokens and spec to the first real screen or component you build. When a browser is available, check light/dark themes (if enabled), desktop and narrow viewports, and keyboard Tab focus, then adjust any token or rule that creates friction.

**Done when**: `DESIGN.md` and the token file reflect any adjustments from real usage (or note what could not be checked in a browser).
