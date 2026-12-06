---
name: ui-notes-review
description: Review a frontend diff, component, page, or screenshot against https://ui.im0o.top bad cases — foundation baseline first, optional craft and UX path cost second, and anti-slop last. Use when auditing UI changes, checking for bad cases, or polishing an existing interface.
---

Review a scoped UI against [UI Notes](https://ui.im0o.top/) bad cases in three passes: baseline defects first, optional craft and UX path improvements second, and an anti-slop sweep last.

## Core discipline

- **Report before editing**: in an audit, output ranked findings first and wait for the user to pick what to fix (unless they explicitly asked to fix directly).
- **Improve, never redesign**: preserve the host product's palette, typography, density, and tone; snap fixes to existing tokens. A style choice you merely disagree with is not a finding.
- **Evidence or it did not happen**: every finding cites its location, observed state vs expected target, and case slug. List anything you could not run or render under `Not verified`.

## 0. Scope and Scene Inventory

Confirm the target scope (`git diff`, files, components, routes, or screenshot/URL) and read the repo's existing tokens and primitives.

List only the UI scenes actually present in scope (e.g. truncation/overflow, forms/validation, button groups, menus/popovers/modals, scrolling/lists, theme switching, motion, multi-step flows).

**Done when**: scope, host conventions, and active UI scenes are listed.

## 1. Pass 1 — Foundation Bad Cases (Required)

Read `https://ui.im0o.top/llms.txt`, select `foundation` entries matching the inventoried scenes, and fetch only those case docs to verify exact bad-case symptoms and acceptance criteria.

Inspect code and, when available, measure in a real browser (use a deterministic scanner such as `npx pixelwise` or browser DevTools when present for contrast, spacing, and touch targets; check desktop + mobile, light + dark, keyboard Tab, and `0px` CLS). Rank confirmed hits **P0** (task blocker, clipping, keyboard trap) → **P1** (CLS, stacking bleed, form friction, misleading state) → **P2** (minor structural defect).

**Done when**: every matching `foundation` scene is checked and confirmed hits carry concrete evidence.

## 2. Pass 2 — Craft, Expression & UX Path Cost (Optional)

Run only after Pass 1 has no blocking defects, and keep these findings visually separate from Pass 1 bugs:

- **Craft**: pull matching `craft` entries for high-frequency touchpoints (typography balance, optical alignment, easing, scroll edges, touch targets); prefer fixes in shared primitives.
- **Better expression (`usage` / `inspiration`)**: flag mismatched or clunky controls where a clearer pattern fits better; propose before rewriting.
- **First-principles UX path check**: evaluate interaction cost rather than chasing arbitrary click counts — flag frequent primary actions buried past two levels of menus or overlays, vague triggers lacking information scent, or confirmation dialogs interrupting reversible actions.

**Done when**: optional improvements are proposed clearly or intentionally skipped.

## 3. Pass 3 — Final Anti-Slop Sweep (Required, Run Last)

Run after all edits or proposals are ready so it catches both pre-existing slop and anything newly introduced while fixing bugs.

Check the `anti-slop` entries on `https://ui.im0o.top/llms.txt` (button anchor-edge order, decorative accent stripes, redundant borders/badges, model-voice copy and stray punctuation). Re-verify the final rendered result in a browser when available, and summarize what changed, what was verified, and what remains `Not verified`.

**Done when**: the final output passes the `anti-slop` sweep and verification boundaries are reported.
