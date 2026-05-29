## 2026-05-29 - Semantic Refactoring of Interactive Containers
**Learning:** When converting clickable div components (like SelectionCard) to semantic button elements, nested block-level elements (h4, p) must be replaced with span elements using display utility classes (e.g., block) to remain HTML-compliant while preserving visual hierarchy.
**Action:** Use span with block or inline-block for text components inside interactive button wrappers.
