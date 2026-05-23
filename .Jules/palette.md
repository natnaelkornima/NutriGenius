## 2025-05-15 - Component Prop Spreading & Accessible IDs

**Learning:** When adding `...props` to a component that uses a `className` prop, spreading `props` *after* the internal `className` calculation will overwrite the component's default styles. Additionally, generating IDs with `Math.random()` during render causes unstable IDs that break accessibility and SSR hydration.

**Action:** Always spread `...props` *before* the `className` attribute in the returned JSX, or manually merge classes using a utility. Use React's `useId` hook for stable, accessible element IDs instead of random strings.
