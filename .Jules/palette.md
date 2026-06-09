## 2025-05-14 - Semantic Interactive Components
**Learning:** Using semantic `<button>` tags instead of `<div>` with `onClick` handlers is critical for keyboard accessibility. However, buttons cannot contain block-level elements like `<h4>` or `<p>`.
**Action:** Always refactor internal block-level elements to `<span>` with `block` or `inline-block` classes when converting containers to buttons to maintain valid HTML while preserving visual layout.
