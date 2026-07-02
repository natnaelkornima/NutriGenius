## 2025-05-14 - Semantic Button Refactoring
**Learning:** Refactoring interactive `div` elements to semantic `button` elements is critical for keyboard accessibility and screen readers. When doing so, nested block-level elements (like `h4`, `p`) must be converted to phrasing content (like `span`) with `display: block` to maintain HTML validity and visual layout.
**Action:** Always audit nested structures when converting containers to buttons. Use `w-full` and `text-left` on buttons to preserve layout intent from original `div` containers.
