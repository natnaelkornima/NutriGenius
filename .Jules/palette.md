## 2025-05-15 - Semantic Buttons for Selection Cards

**Learning:** Interactive containers like selection cards should be implemented as `<button type="button">` instead of `<div>` to provide native keyboard accessibility (focus, Enter/Space activation) and correct ARIA roles. However, buttons can only contain phrasing content. Replacing nested block-level elements (like `h4` or `p`) with `span` elements using `block` or `inline-block` utility classes maintains the visual layout while ensuring HTML compliance.

**Action:** Always refactor interactive `div` elements to `button` elements and audit their children to ensure they only contain valid phrasing content (swapping headings/paragraphs for styled spans).
