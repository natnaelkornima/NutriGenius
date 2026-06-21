## 2026-06-21 - [Accessible Selection Controls]
**Learning:** In this design system, interactive selection cards and toggles were implemented using clickable `div` elements with nested block-level elements (h4, p). This breaks keyboard accessibility and screen reader support.
**Action:** Always refactor clickable `div` containers to semantic `<button type="button">` elements. When doing so, ensure nested block elements are converted to `span` elements with `block` classes to maintain valid HTML phrasing content while preserving layout.
