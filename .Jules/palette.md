# Palette's UX & Accessibility Journal

This journal records critical UX/accessibility learnings, reusable patterns, and surprising user behaviors discovered during the development of NutriGenius.

---

## 2026-06-27 - Semantic Selection Buttons
**Learning:** Interactive containers (cards/divs) in a list should be implemented as semantic `<button type="button">` elements to ensure keyboard accessibility and consistent interaction patterns. When refactoring these, nested block-level elements (h4, p) must be replaced with `span` elements (using `block` or `inline-block` classes) to maintain valid HTML phrasing content.
**Action:** Always prefer `<button>` for interactive items and use `focus-visible:ring-2` for accessible focus indicators.
