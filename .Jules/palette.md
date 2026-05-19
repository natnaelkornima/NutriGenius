## 2025-05-19 - [Accessible Split-Text Animations]
**Learning:** Animated text that is split into individual characters/spans is read character-by-character by screen readers. To fix this, use an "SR-only + aria-hidden" pattern. However, if the animated container uses CSS perspective/3D transforms, wrapping it in a standard div can break the perspective chain.
**Action:** Use 'display: contents' on the 'aria-hidden' wrapper to maintain the perspective chain while hiding the fragments from assistive technology.
