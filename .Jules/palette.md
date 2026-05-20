## 2025-05-20 - [Accessibility and Semantic Refactor]
**Learning:** Animated text that splits strings into individual characters is unreadable by screen readers. Wrapping the animated container in `aria-hidden="true"` and providing an `.sr-only` sibling with the full text is essential. If using CSS perspective/3D transforms on the container, the `aria-hidden` wrapper must use `display: contents` to preserve the perspective chain.
**Action:** Always provide `.sr-only` alternatives for split-text animations and use `display: contents` for the `aria-hidden` wrapper if 3D transforms are involved.

**Learning:** Interactive "cards" implemented as `div`s with `onClick` handlers are not keyboard accessible. Refactoring them to semantic `button` elements requires replacing nested block-level elements (`h1-h6`, `p`) with `span` elements (using `block` or `inline-block`) to maintain valid HTML phrasing content.
**Action:** Use `<button type="button">` for interactive cards and ensure internal content is composed of `span` elements with appropriate layout styles.
