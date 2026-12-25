---
name: frontend-craft
description: >-
  Opinionated frontend UI/UX design rules, curated industry color palettes,
  spacing discipline, micro-interactions, anti-patterns, RTL Arabic support,
  and web performance checks. Use whenever building, redesigning, or polishing
  web pages, landing pages, dashboards, or frontend components.
---

# Frontend Craft Skill

Build clean, cohesive, non-generic frontends — even without a dedicated designer.
This skill uses **progressive disclosure**: read only the reference files needed for the current task.

## Workflow (Follow in Order)

1. **Identify the project category** from the user's request (or infer the closest match).
   Open the matching guide in `references/categories/`:
   - Clinic / Doctor / Healthcare -> `references/categories/medical-health.md`
   - School / Courses / Students -> `references/categories/education-students.md`
   - Restaurant / Cafe / Food -> `references/categories/restaurant-cafe.md`
   - SaaS / AI / Dev Tools -> `references/categories/saas-tech.md`
   - Finance / Bank / Corporate -> `references/categories/finance-corporate.md`
   - Fitness / Gym / Sports -> `references/categories/fitness-gym.md`
   - Beauty / Spa / Wellness -> `references/categories/beauty-spa.md`
   - E-commerce / Store -> `references/categories/ecommerce.md`
   - Portfolio / Freelance / Agency -> `references/categories/portfolio-agency.md`
   - General / Dashboard / Admin -> use Palette `#9` (General Blue) or `#10` (General Warm) in `references/color-palettes.md`.
   - **If the UI contains Arabic or RTL content:** always also read `references/categories/arabic-rtl.md`.

2. **Apply the color system** (`references/color-palettes.md`):
   - Use the **60-30-10 rule** (60% background/neutral, 30% surface/secondary, 10% accent/CTA).
   - Pick the matching curated palette (with exact CSS custom properties `--background`, `--surface`, `--primary`, `--accent`, `--text`).
   - If the user provides 1–2 custom brand colors, follow the derivation rule in `color-palettes.md` instead of pasting raw saturated colors everywhere.
   - **Button text rule:** set primary button text color to `var(--background)` (with contrast check) rather than blindly hardcoding `#ffffff` or `#000000`.

3. **Choose one design preset** (`references/style-presets.md`):
   - Pick the preset recommended by the category (or requested by the user): Clean Minimal SaaS, Bento Grid, Dark Tech, Editorial Warm, or Playful Friendly.
   - Do **not** mix conflicting presets on the same page.

4. **Enforce core rules** (`references/core-rules.md`):
   - Single spacing scale (`8px / 16px / 24px` — no random values).
   - Grouping (`8px` inside groups, `24px` between groups), one shared alignment margin, equal container padding, and minimum `48px` touch targets.
   - Clear typography hierarchy, readable `line-height`, and `60-75ch` prose width.

5. **Add polish & avoid AI slop**:
   - Read `references/ui-polish-micro.md` for cards, forms, interactive controls, and the 4-step settings/list layout rules.
   - Read `references/anti-patterns.md` to eliminate generic AI templates (purple/blue gradients everywhere, excessive glows, cramped layouts, uneven padding, mystery icons).

6. **Optimize performance** (`references/performance-rules.md`):
   - Properly sized/compressed images (`WebP`/`AVIF`), `fetchpriority="high"` on the hero/LCP image, `defer` non-critical scripts, clean bundles, and zero layout shift (`CLS ≈ 0`).

---

## Pre-Delivery QA Checklist

Before presenting the finished frontend code, verify every item:

- [ ] **Colors:** CSS variables (`--background`, `--surface`, `--primary`, `--accent`, `--text`) are defined and follow `60-30-10`.
- [ ] **Contrast:** Body text and button labels are clearly readable (`>= 4.5:1` for normal text, `>= 3:1` for large text/UI). Primary button text uses `var(--background)` where contrast passes.
- [ ] **Spacing:** Only consistent scale values (`4/8/16/24/32/48/64px`) are used — no arbitrary `5px`, `13px`, `19px`, etc.
- [ ] **Alignment:** Elements align to a shared margin/grid; card padding is equal on all sides.
- [ ] **Touch Targets:** Buttons and interactive rows are at least `48px` tall with `>= 8px` gap between adjacent targets.
- [ ] **Responsive:** Works cleanly at mobile (`375px`), tablet (`768px`), and desktop (`1280px+`) with zero horizontal overflow.
- [ ] **States:** Interactive elements include clear `hover`, `focus-visible`, `active`, and `disabled` states. Data views cover empty/loading/error states.
- [ ] **RTL (if Arabic):** `<html lang="ar" dir="rtl">`, logical CSS properties (`margin-inline`, `padding-inline`, `text-start`), proper Arabic font, and mirrored directional icons.
- [ ] **Performance:** Hero image prioritized (`fetchpriority="high"`), below-the-fold images lazy-loaded, no unnecessary heavy libraries.
