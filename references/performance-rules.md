# Web Performance Rules

Clean frontend design is not just how it looks — it's how **fast** it loads and responds.

---

## 1. Images & Media
- Always use modern compressed formats (`WebP` / `AVIF`) for photos; use inline `SVG` for logos and simple icons.
- Serve images sized appropriately for their container (never load a `4000×3000` `4MB` file into a `400px` card).
- Always set explicit `width`/`height` or CSS `aspect-ratio` on images and embeds to **prevent Cumulative Layout Shift (`CLS ≈ 0`)**.
- Lazy-load **below-the-fold** images (`loading="lazy" decoding="async"`).

## 2. Prioritize Above-the-Fold (LCP)
- On the main hero image (Largest Contentful Paint), do **not** lazy-load it. Add `fetchpriority="high"`.
- Keep the hero heading and primary CTA in immediate HTML/CSS (avoid hiding initial above-the-fold content behind JS fade-in loaders that delay perceived speed).
- Prefer static generation (SSG) or server rendering (SSR) for content that changes rarely.

## 3. Keep JavaScript & CSS Lean
- Avoid importing massive libraries for trivial tasks (e.g., avoid heavy date/utility packages when native JS or tiny helpers suffice).
- Load non-critical third-party scripts (chat widgets, analytics, embeds) with `defer` or after interaction.
- Remove unused CSS, dead components, and unused icon packs.

## 4. Fonts & Static Assets
- Load only the **exact font weights** used (e.g., `400`, `500`, `600`, `700`).
- Use `font-display: swap` so text renders immediately while custom fonts load.
- Serve static assets (CSS, JS, images, fonts) with strong browser caching headers / CDN delivery in production.

## 5. Smooth Motion & Perceived Speed
- Animate only GPU-friendly properties: `transform` and `opacity` (avoid animating `width`, `height`, `top`, `left`, or heavy `filter: blur()`).
- Keep UI micro-transitions fast (`150ms–220ms ease`).
- Target Core Web Vitals feel: **instant interaction** (`TBT ≈ 0ms`), **fast first paint** (`< 1s` target), and **rock-solid layout** (`CLS < 0.1`).
