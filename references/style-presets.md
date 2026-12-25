# Design Style Presets

Pick **one** preset per project (defaulting to the category's recommendation, or the user's explicit request). Never mix conflicting presets on the same page.

---

## 1. Clean Minimal SaaS
**Best for:** Medical/Clinics, Finance, Dashboards, B2B SaaS, Productivity Apps.
- **Feel:** Airy, structured, trustworthy, low visual noise.
- **Borders & Shadows:** Crisp `1px` subtle borders (`8–12%` opacity of `--text`) paired with whisper-soft shadows (`0 1px 3px rgba(0,0,0,0.04)`).
- **Radius:** `12px` for cards, `10px` for buttons/inputs, `9999px` for small pill badges.
- **Layout:** Clean top navbar, centered or split hero with crisp product preview, generous vertical whitespace (`64–96px` between sections).

---

## 2. Bento Grid
**Best for:** SaaS/AI feature showcases, Developer Portfolios, Startup Landing Pages.
- **Feel:** Modern, modular, organized at a glance.
- **Borders & Shadows:** Subtle borders on `--surface` tiles sitting over a slightly tinted `--background`. Minimal drop shadow.
- **Radius:** `16px–20px` for bento tiles, `10px–12px` for internal elements.
- **Layout:** Asymmetric responsive CSS Grid (e.g., 3–4 columns on desktop with intentional `col-span-2` hero tiles and equal `16px` or `24px` gaps). Every tile shows **one clear idea**.

---

## 3. Dark Tech / Developer
**Best for:** AI products, Dev Tools, APIs, Fitness/Gym (with Palette `#6`), High-contrast Portfolios.
- **Feel:** Focused, sleek, high-tech without looking neon-noisy.
- **Borders & Shadows:** Avoid heavy black shadows on dark backgrounds. Separate depth using **surface elevation** (`--background` -> `--surface` -> slightly lighter hover surface) and crisp `1px` low-opacity white borders (`rgba(255,255,255,0.08)`).
- **Radius:** `10px–14px` sharp-modern geometry.
- **Accent discipline:** Use subtle radial tint (<= 10% opacity) only once behind a hero focal point — never flood the screen with neon glow.

---

## 4. Editorial / Warm
**Best for:** Restaurants/Cafes, Beauty/Spa, Luxury E-commerce, Creative Portfolios, Blogs/Notes.
- **Feel:** Calm, crafted, magazine-like warmth.
- **Borders & Shadows:** Flat or ultra-soft warmth; rely on whitespace, subtle hairline dividers, and rich photography.
- **Radius:** `8px–16px` (or sharp `2px–4px` for luxury fashion/editorial brands).
- **Typography:** Strong contrast between an expressive heading font (or heavier weight) and a calm body font. Let photography breathe.

---

## 5. Playful / Friendly
**Best for:** Education/Students, Consumer Mobile-first Apps, Onboarding Flows, Community Tools.
- **Feel:** Approachable, motivating, clear progress cues.
- **Borders & Shadows:** Soft elevated cards with subtle bottom border or gentle shadow, generous internal padding (`20–24px`).
- **Radius:** `16px–24px` for cards, `12px–9999px` for buttons and chips.
- **Layout:** Clear visual hierarchy with progress bars, friendly badges, concise micro-copy, and approachable icon styling (consistent stroke weight across the whole app).
