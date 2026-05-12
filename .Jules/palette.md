## 2026-05-12 - [Accessibility and Keyboard Navigation]
**Learning:** Animated text components that split strings into spans can break screen reader experience. Always use `sr-only` for the full text and `aria-hidden="true"` for the animated characters. Additionally, interactive cards implemented as `div`s with `onClick` are not keyboard-accessible; they should be `button` elements.
**Action:** Use the `sr-only` pattern for split-text animations and ensure all interactive elements use semantic HTML or proper ARIA roles and tab management.
