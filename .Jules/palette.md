## 2025-05-15 - [Semantic Buttons for Cards]
**Learning:** Refactoring interactive card-like containers (originally 'div') to semantic 'button' elements improves keyboard accessibility and screen reader support. However, to maintain HTML validity, internal block-level elements (h4, p, div) must be converted to 'span' elements with 'block' or 'inline-block' Tailwind classes.
**Action:** Always verify nested content when changing a container to a 'button' and use 'span' with appropriate display classes to preserve the original design.
