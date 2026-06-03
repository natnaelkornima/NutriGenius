## 2025-05-14 - Semantic Interactive Containers
**Learning:** Refactoring interactive `div` containers into `button` elements is essential for keyboard accessibility. However, to maintain HTML validity, internal block-level elements (like `h4`, `p`) must be replaced with `span` elements using utility classes (e.g., `block`, `inline-block`) to preserve the layout without violating phrasing content rules.
**Action:** Always use `button` for clickable cards and ensure nested text elements use semantic `span` tags with appropriate display styles.
