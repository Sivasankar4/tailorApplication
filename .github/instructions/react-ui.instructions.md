---
applyTo: "**/*.{ts,tsx,css}"
---
- Use semantic HTML (`<button>`, `<a>`, `<label>`, form controls) with keyboard support and visible focus states.
- Reuse existing design tokens/variables and shared API/state hooks; avoid `any`, nested wrapper `div`/card bloat, and `transition-all`.
- Keep state local unless shared across sibling/parent views; handle loading, empty, and error states cleanly without extra spinner/skeleton bloat.