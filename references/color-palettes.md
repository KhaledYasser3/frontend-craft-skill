# Color System & Curated Palettes

## 1. The 60-30-10 Rule

Every screen balances color visually using three proportions:
- **60% Background / Primary Canvas (`--background`):** calm, neutral base that gives the eye breathing room.
- **30% Surface / Secondary (`--surface` + `--text` / `--primary`):** cards, panels, navigation, and structured typography.
- **10% Accent / Attention (`--accent`):** reserved strictly for eye-catching moments — primary call-to-action highlights, active indicators, key badges. Do **not** paint entire sections with the accent color.

---

## 2. The Golden Button-Text Rule

> **Primary button label color = `var(--background)`** (not hardcoded `#FFFFFF` or `#000000`).

Using the page's own background color as the text color inside `--primary` buttons keeps the entire palette cohesive and eliminates harsh contrast clashes in both light and dark modes.
*(Always double-check WCAG contrast: if a custom `--primary` is too close in lightness to `--background`, darken/lighten `--primary` slightly until contrast >= 4.5:1.)*

```css
.btn-primary {
  background-color: var(--primary);
  color: var(--background);
  min-height: 48px;
  padding-inline: 24px;
  border-radius: 12px;
  font-weight: 600;
}
```

---

## 3. Ten Ready-Made Industry Palettes (5 CSS Tokens Each)

Every palette defines 5 clear roles: `--background`, `--surface`, `--primary`, `--accent`, `--text`.

### 1 · Clinic / Doctor
Calm, clean, trustworthy healthcare vibe.
```css
:root {
  --background: #F2F8F7;
  --surface: #FFFFFF;
  --primary: #17636E;
  --accent: #6FC2B0;
  --text: #16292C;
}
```

### 2 · School / Teacher / Students
Serious blue paired with warm yellow for learning platforms and courses.
```css
:root {
  --background: #FBF6EC;
  --surface: #FFFFFF;
  --primary: #2A5AA6;
  --accent: #F0B429;
  --text: #1F2A3A;
}
```

### 3 · Restaurant / Cafe
Terracotta and caramel tones — warm and appetizing.
```css
:root {
  --background: #FDF4EC;
  --surface: #FFFFFF;
  --primary: #9E3B22;
  --accent: #E0A458;
  --text: #2B1B14;
}
```

### 4 · Tech / AI (Dark Mode)
Modern dark canvas with mint and soft violet for developer/AI tools.
```css
:root {
  --background: #0B1020;
  --surface: #151B2E;
  --primary: #5EEAD4;
  --accent: #8B7BFF;
  --text: #E7EBF3;
}
```

### 5 · Finance / Bank / Corporate
Deep navy and gold conveying security and authority.
```css
:root {
  --background: #F4F7FA;
  --surface: #FFFFFF;
  --primary: #123A5C;
  --accent: #C9A227;
  --text: #14202B;
}
```

### 6 · Fitness / Gym (Dark Mode)
Charcoal with high-energy orange and amber.
```css
:root {
  --background: #111318;
  --surface: #1B1E25;
  --primary: #FF5A1F;
  --accent: #FFC145;
  --text: #F1F2F4;
}
```

### 7 · Beauty / Spa
Soft rosewood and warm sand — calm, refined, welcoming.
```css
:root {
  --background: #FBF5F3;
  --surface: #FFFFFF;
  --primary: #8A4B5E;
  --accent: #C8A17A;
  --text: #2E2126;
}
```

### 8 · E-commerce
Clean warm neutral monochrome with coral/red reserved for actions.
```css
:root {
  --background: #F7F5F2;
  --surface: #FFFFFF;
  --primary: #2D2A26;
  --accent: #E4572E;
  --text: #1C1A18;
}
```

### 9 · General / Blue (Dashboards & Apps)
Classic blue and amber — reliable for almost any web app.
```css
:root {
  --background: #F6F8FB;
  --surface: #FFFFFF;
  --primary: #2563EB;
  --accent: #F59E0B;
  --text: #0F172A;
}
```

### 10 · General / Warm (Portfolios & Notes)
Off-white, charcoal, and copper — quiet and refined.
```css
:root {
  --background: #FAF9F6;
  --surface: #FFFFFF;
  --primary: #262622;
  --accent: #C4703C;
  --text: #1A1A18;
}
```

---

## 4. Three Bonus Editorial / Product Palettes (60-30-10)

| Vibe | 60% Base | 30% Supporting | 10% Eye-Catching Accent |
|---|---|---|---|
| **Warm Trust** | Soft Beige | Navy `#172438` | Amber `#FFD524` |
| **Dark Sport** | Deep Charcoal | Slate Gray `#898689` | Mint `#55F2AF` |
| **Calm Coastal** | Cream / Off-white | Ocean Blue / Teal | Coral `#F14948` |

---

## 5. Custom Brand Colors (When the User Gives 1–2 Colors)

If the user supplies their own brand color(s) (e.g., *"use `#0F766E` and `#F59E0B`"*):
1. Map their stronger/darker brand color to `--primary` and their brighter highlight color to `--accent`.
2. **Never** fill large page backgrounds with the raw brand color.
3. Derive a **very subtly tinted neutral** for `--background` (e.g., 96–98% lightness light mode, or 6–10% lightness dark mode with a tiny hue hint of `--primary`).
4. Set `--surface` to `#FFFFFF` (light mode) or a step lighter than `--background` (dark mode, e.g., +4–6% lightness).
5. Derive `--text` as a deep near-black tinted slightly toward `--primary` (light mode) or soft off-white (dark mode).
6. Keep borders soft (`color-mix(in srgb, var(--text) 10%, transparent)` or `rgba(..., 0.08–0.12)`).
