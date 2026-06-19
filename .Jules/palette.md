## 2025-05-15 - Refactoring Interactive Containers for Accessibility
**Learning:** When refactoring interactive containers (e.g., clickable divs) into buttons, it's essential to replace nested block-level elements (h1-h6, p) with span elements (using 'block' or 'inline-block' classes). This maintains valid HTML phrasing content within the button while preserving the visual layout.
**Action:** Always audit nested tags when changing a container to a <button> and use ARIA attributes like 'aria-pressed' for selection states.
