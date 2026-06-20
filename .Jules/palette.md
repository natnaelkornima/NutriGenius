## 2026-06-20 - Accessible Interactive Cards
**Learning:** Replacing clickable `div` elements with semantic `<button type="button">` elements is crucial for keyboard accessibility. To maintain valid HTML, internal block-level elements like `h4` or `p` must be converted to `span` elements (e.g., using Tailwind's `block` class).
**Action:** Always check if interactive card-like components are implemented as buttons and ensure they have proper focus indicators and phrasing content.
