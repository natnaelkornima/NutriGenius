## 2025-05-15 - Enhancing Component Accessibility

**Learning:** When refactoring interactive containers (e.g., clickable divs) into buttons, it's crucial to replace nested block-level elements (h1-h6, p) with span elements (using 'block' or 'inline-block' classes) to maintain valid HTML phrasing content without breaking the layout. Additionally, using 'React.useId()' for linking labels and inputs ensures robust accessibility even when multiple instances of a component are rendered.

**Action:** Always check for nested block elements when converting to semantic buttons and use 'React.useId()' for form control associations.
