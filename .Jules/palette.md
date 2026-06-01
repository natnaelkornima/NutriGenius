## 2025-05-15 - Interactive Semantic Refactoring
**Learning:** Refactoring clickable `div` containers into semantic `button` elements is critical for keyboard accessibility, but requires replacing nested block-level elements (like `h4`, `p`) with `span` elements (using utility classes like `block`) to maintain valid HTML phrasing content.
**Action:** Always check the internal structure of containers being converted to buttons and ensure children are valid phrasing content.
