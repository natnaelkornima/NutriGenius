## 2026-05-18 - [Accessible Interactive Cards & Buttons]
**Learning:** Clickable 'SelectionCard' containers implemented as divs are invisible to screen readers and keyboard users. Converting them to semantic buttons requires replacing nested block elements (h4, p) with spans using 'block' classes to maintain HTML5 phrasing content validity.
**Action:** Always implement interactive containers as <button type="button"> and use 'span block' for internal text structure. Apply 'focus-visible' ring styles to all interactive elements for keyboard navigation feedback.
