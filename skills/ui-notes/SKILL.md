---
name: ui-notes
description: Lookup UI/UX engineering rules, component choices, and interaction references from https://ui.im0o.top/llms.txt, or route to a UI Notes workflow skill. Use when building or reviewing frontend UI, resolving a layout/focus/motion/copy detail, or when the user mentions ui-notes or ui.im0o.top.
---

Entry point for [UI Notes](https://ui.im0o.top/).

## Quick lookup

Start at `https://ui.im0o.top/llms.txt` and follow the reading instructions there to fetch only the entries relevant to the current task.

## Recommended flows

Use a workflow skill when the task is larger than a single lookup:

- **Review a diff, component, page, or screenshot against bad cases** → `ui-notes-review`
- **Set up minimal tokens and UI rules for a new project** → `ui-notes-bootstrap`

## Landing changes

Adapt what you read to the host repo's own tokens and components. Verify visual changes in a real browser when available; if rendering is unavailable, state what was not verified.
