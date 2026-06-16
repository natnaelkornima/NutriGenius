# Palette's UX & Accessibility Journal

This journal contains critical learnings regarding UX and accessibility improvements in the NutriGenius application.

## 2025-05-22 - Semantic Buttons and Phrasing Content
**Learning:** Interactive elements like cards or selection grids should be implemented as `<button>` elements for keyboard accessibility. When using buttons, block-level elements like `<div>`, `<h4>`, or `<p>` inside them are invalid HTML; they should be replaced with `<span>` elements using utility classes like `block` to maintain layout.
**Action:** Always refactor interactive containers to `<button>` and ensure internal content uses phrasing elements like `<span>`.
