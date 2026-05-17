## 2025-05-15 - [Accessible Selection Components]
**Learning:** When refactoring interactive containers (e.g., clickable divs) into buttons for keyboard accessibility, replace nested block-level elements (h1-h6, p) with span elements (using 'block' or 'inline-block' classes) to maintain valid HTML phrasing content without breaking the layout.
**Action:** Always check the content model of interactive elements and use spans for complex internal structures inside buttons.
