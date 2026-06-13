## 2026-06-13 - [Refactoring Interactive Cards to Buttons]
**Learning:** HTML 'button' elements cannot validly contain block-level children like 'h4' or 'p'. Using 'span' with Tailwind's 'block' class maintains the design while ensuring semantic validity and accessibility.
**Action:** Always replace nested h1-h6/p/div with spans when converting interactive containers to buttons.
