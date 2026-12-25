# Category: E-commerce / Online Store

**Default Palette (#8 · E-commerce):**
```css
:root {
  --background: #F7F5F2;
  --surface: #FFFFFF;
  --primary: #2D2A26;
  --accent: #E4572E;
  --text: #1C1A18;
}
```
- **Recommended Preset:** Clean Minimal SaaS or Editorial Warm (keep the UI neutral so product photography pops).
- **Vibe:** Crisp, trustworthy, effortless shopping.
- **Typography:** Clear product titles + crisp tabular prices (`tabular-nums`).
- **Primary CTA:** `Add to Cart` / `أضف للسلة` (`--accent` reserved strictly for key action/discount moments).
- **Must-Have Sections:**
  1. Clean sticky navbar with search, categories, and cart icon with live count badge.
  2. Category filter chips / clean sidebar filters (desktop) or filter drawer (mobile).
  3. Product cards with uniform `aspect-ratio` image, max 1 badge (`New` / `Sale`), title, price, rating, and clear add-to-cart action.
  4. Trust strip (shipping, easy returns, secure payment) and streamlined checkout.
  5. Settings/checkout interactive buttons following `references/ui-polish-micro.md` (concentric slider/button radius, clear confirmation state).
- **Avoid:** Loud competing colors fighting product photos, inconsistent image aspect ratios, or hidden shipping fees.
