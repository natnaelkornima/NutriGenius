## 2025-05-14 - [Semantic Button Refactoring]
**Learning:** Refactoring interactive `div` containers into semantic `<button>` elements is critical for keyboard accessibility, but requires converting nested block-level elements (like `h4`, `p`) into `span` elements with appropriate display classes (e.g., `block`) to maintain valid HTML phrasing content and layout.
**Action:** When refactoring clickable cards, always audit nested tags for HTML compliance and use `span` for all internal text elements.
