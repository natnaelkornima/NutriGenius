## 2025-05-15 - Accessibility Core Standards
**Learning:** Icon-only buttons (theme toggle, settings, navigation, modal close) and character-split animations are common accessibility pitfalls in this design system. Semantic buttons for complex cards improve keyboard navigation significantly.
**Action:** Always add `aria-label` to icon-only buttons. Wrap character-split text in `aria-hidden="true"` and provide a `.sr-only` sibling. Use `<button type="button">` for interactive cards with `focus-visible` styles.
