# 🎨 Palette's Journal - NutriGenius

This journal tracks critical UX and accessibility learnings discovered during the development of NutriGenius.

## 2025-05-15 - [Accessible Component Foundation]
**Learning:** In a rapidly iterating project, interactive elements often lack basic accessibility (ARIA labels, focus states) and semantic HTML (clickable divs). Standardizing a `Button` component to spread props and an `Input` component to auto-generate IDs for labels ensures accessibility becomes the path of least resistance for developers.

**Action:** Always refactor core UI components to include prop spreading and auto-ID generation early in the project to prevent accessibility debt.
