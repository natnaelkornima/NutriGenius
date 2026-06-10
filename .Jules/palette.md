## 2025-05-15 - Enhancing Component Accessibility in App.jsx
**Learning:** Found several common accessibility gaps in the main App.jsx: inputs without programmatically associated labels, interactive cards implemented as divs (breaking keyboard navigation), and icon-only buttons missing ARIA labels.
**Action:** When creating form components, always use `useId` for label/input pairing. Ensure all clickable containers are semantic `<button>` elements with `focus-visible` styles and that icon-only buttons have descriptive `aria-label` attributes.
