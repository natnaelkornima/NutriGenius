## 2025-05-15 - Interactive Card Accessibility Pattern
**Learning:** Refactoring clickable `div` containers into `button` elements significantly improves keyboard accessibility but requires careful handling of nested content. Replacing block-level elements (h4, p) with `span` elements styled as `block` ensures HTML validity within the `button` while preserving visual hierarchy.
**Action:** Always use `button` for interactive cards and ensure nested content uses valid phrasing elements like `span`.
