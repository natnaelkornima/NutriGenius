## 2025-05-15 - Interactive Accessibility Foundation
**Learning:** Found that many interactive elements (SelectionCards) were implemented as divs, which breaks keyboard navigation. Also, icon-only buttons lacked ARIA labels, making them inaccessible to screen readers.
**Action:** Always use semantic <button> for interactive containers and ensure all icon-only buttons have descriptive aria-labels.
