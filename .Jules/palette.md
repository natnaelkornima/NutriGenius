## 2025-05-14 - Improve Input accessibility with proper label association
**Learning:** The `Input` component was missing a proper association between the `label` and `input` elements, which is a common accessibility issue. Using `React.useId()` ensures that every input has a unique ID, even when multiple instances are rendered on the same page.
**Action:** Always use `React.useId()` to generate unique IDs for form elements and associate them with their labels using `htmlFor` and `id` attributes.
