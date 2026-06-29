## 2025-05-14 - Semantic Selection Cards
**Learning:** Refactoring interactive `div` elements into semantic `button` components improves accessibility by enabling keyboard navigation and providing state communication via `aria-pressed`. When buttons contain nested block-level elements like `h4` or `p`, they should be converted to `span` with `block` or `font-bold` classes to maintain valid HTML phrasing content and avoid screen reader confusion.

**Action:** Always use `<button type="button">` for interactive cards and ensure nested content is semantic phrasing content (e.g., `span`).
