## 2026-05-14 - Accessible Selection Cards
**Learning:** Interactive cards implemented as clickable divs are inaccessible to keyboard users and screen readers. Converting them to buttons requires replacing nested block-level elements (h4, p) with inline-level elements (span) to maintain valid HTML phrasing content.
**Action:** Always implement interactive containers as <button type="button"> elements and include focus-visible styles.
