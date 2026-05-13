## 2025-05-15 - [Accessibility & Keyboard Navigation]
**Learning:** Interactive containers (like selection cards) implemented as `div` elements are invisible to keyboard users and screen readers. Refactoring them to `button type="button"` and replacing nested block-level elements (`h4`, `p`) with `span` ensures valid HTML and full accessibility without breaking layout.
**Action:** Always use `<button type="button">` for interactive cards and apply `focus-visible` styles for clear keyboard focus indicators.
