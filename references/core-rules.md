# Core Frontend Design Rules

These rules are **non-negotiable** across every website, palette, and category.
Fixing spacing, typography, and alignment alone transforms an amateur screen into a polished product.

---

## 1. The 5 Golden Spacing Rules

1. **One Scale Only:**
   Use a strict base-8 spacing scale (with `4px` only for tight micro-gaps like badge padding or icon-to-label):
   `4px · 8px · 16px · 24px · 32px · 48px · 64px · 96px`
   **Never** use arbitrary values like `5px`, `7px`, `13px`, `17px`, `19px`, or `27px`.

2. **Proximity & Grouping (`8px` vs `24px`):**
   - Space **inside** a group (related elements, e.g., label + input, title + subtitle): `8px` (or `4px` for tightly coupled meta).
   - Space **between** different groups/sections inside a card or form: `24px` (or `32px–64px` between page sections).

3. **One Shared Margin / Alignment Line:**
   Every element in a container or vertical stack must start from the same alignment edge (`padding-inline`). Do not nudge individual items off-grid.

4. **Equal Container Padding:**
   Keep card and modal padding equal on all sides (e.g., `padding: 16px` or `padding: 24px` uniformly — never `17px 15px 16px`).

5. **Thumb-Friendly Touch Targets (`>= 48px`):**
   - Primary buttons, inputs, clickable list rows, and mobile nav items must have a **minimum height of `48px`** (on dense desktop tables, `40px` is acceptable for secondary controls).
   - Leave **at least `8px` gap** between adjacent interactive targets so users never mis-tap.

---

## 2. Typography Hierarchy

Choose **at most 2 font families** (1 display/heading + 1 clean body, or 1 versatile family with clear weight contrast).

| Role | Recommended Size | Weight | Line Height | Notes |
|---|---|---|---|---|
| Hero `H1` | `clamp(2.25rem, 4.5vw, 3.75rem)` | `700–800` | `1.1–1.15` | Tight tracking (`-0.02em`) on Latin headings |
| Section `H2` | `clamp(1.75rem, 3vw, 2.5rem)` | `700` | `1.2` | Clear jump above body text |
| Card / Sub `H3` | `1.125rem–1.375rem` | `600–700` | `1.3` | Short, scannable (1–2 lines max) |
| Body | `1rem` (`16px`) | `400` | `1.55–1.65` | Comfortable reading baseline |
| Small / Meta | `0.875rem` (`14px`) | `400–500` | `1.45` | Never go below `12px` for real copy |
| Badge / Label | `0.75rem` (`12px`) | `600` | `1.2` | Uppercase only on Latin, never Arabic |

### Recommended Font Pairings
- **English (Modern / SaaS):** `Inter`, `Plus Jakarta Sans`, `Geist`, `Space Grotesk` (headings)
- **English (Editorial / Warm):** `Instrument Serif` or `Fraunces` (headings) + `Inter` or `DM Sans` (body)
- **Arabic / RTL:** `IBM Plex Sans Arabic`, `Cairo`, `Tajawal`, `Alexandria` (avoid default system Times/Arial fallbacks)

### Readability Rules
- Keep long-form paragraph width to **`60–75ch`** (`max-width: 65ch`).
- Never center-align paragraphs longer than 3 lines — left-align in LTR, right-align (`text-start`) in RTL.
- Keep hero copy crisp: **1 clear headline + 1 short value sentence + 1 primary CTA** (+ optional subtle secondary link).

---

## 3. Contrast & Accessibility

- Normal text contrast ratio: **>= 4.5:1** against its background.
- Large text (`>= 24px` or `>= 18.6px` bold) and UI controls: **>= 3:1**.
- Always provide visible `:focus-visible` outlines for keyboard navigation.
- Use semantic HTML (`<header>`, `<nav>`, `<main>`, `<section>`, `<button>`, `<label>`, `<footer>`) and meaningful `alt` text on images.
- Support `prefers-reduced-motion: reduce` for animations.

---

## 4. Responsive Layout Rules

- Design **mobile-first** (`375px` -> `768px` -> `1024px` -> `1280px+`).
- Max page container width: `1200px–1280px` centered with responsive side padding (`16px` mobile, `24px` tablet, `32px` desktop).
- Grids must collapse cleanly (`grid-template-columns: repeat(auto-fit, minmax(260px, 1fr))` or explicit breakpoint steps).
- Zero horizontal overflow at any viewport width.
- Never hide critical primary actions behind hover-only states (touch devices have no hover).
