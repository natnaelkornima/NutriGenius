## 2025-05-15 - [Split-Text Accessibility Pattern]
**Learning:** High-fidelity text animations that split strings into individual characters/spans for animation purposes are often read character-by-character by screen readers, creating a poor user experience.
**Action:** Wrap the animated container in `aria-hidden="true"` and provide a sibling span with the `sr-only` class containing the full text. If using 3D transforms with a perspective container, use `display: contents` on the `aria-hidden` wrapper to maintain the CSS perspective chain.
