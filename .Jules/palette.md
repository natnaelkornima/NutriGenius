## 2025-05-14 - [Initial Accessibility Audit]
**Learning:** Many icon-only buttons in the application lack `aria-label` and consistent focus indicators, which hinders accessibility for screen reader and keyboard users.
**Action:** Always ensure the core `Button` component spreads props to allow for `aria-label` and includes default `focus-visible` styles. Apply `aria-label` to all icon-only buttons.
