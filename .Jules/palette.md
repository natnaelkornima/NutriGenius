## 2025-05-14 - Semantic Interactive Containers in Tailwind 4
**Learning:** Refactoring clickable `div` elements into semantic `<button>` components requires replacing nested block-level elements (like `h4`, `p`) with `span` elements using the `block` or `inline-block` utility classes. This maintains HTML validity (buttons only allow phrasing content) while preserving the original layout and providing native keyboard accessibility.

**Action:** When converting interactive cards or containers to buttons, audit the internal DOM structure for block-level elements and swap them for styled spans to ensure both accessibility and standard compliance.
