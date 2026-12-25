# Modifier Category: Arabic & RTL Support

Apply this guide **on top of** any industry category whenever the interface contains Arabic or any RTL language.

---

## 1. Document Direction & Logical CSS
- Always set `<html lang="ar" dir="rtl">`.
- Use **CSS logical properties** instead of hardcoded physical directions:
  - `margin-inline-start` / `margin-inline-end` (Tailwind: `ms-*` / `me-*`) instead of `margin-left` / `margin-right`.
  - `padding-inline-start` / `padding-inline-end` (Tailwind: `ps-*` / `pe-*`) instead of `padding-left` / `padding-right`.
  - `text-start` / `text-end` instead of `text-left` / `text-right`.
  - `inset-inline-start` / `inset-inline-end` (`start-*` / `end-*`) for positioned badges/icons.
- **Mirror directional icons only:** arrows (`->` becomes `<-`), navigation chevrons (`>` becomes `<`), slide-to-confirm handles, and progress direction. Do **not** mirror symmetrical icons, clocks, checkmarks, media play buttons, or brand logos.

## 2. Arabic Typography Rules
- Always load a dedicated, clean Arabic webfont (Google Fonts):
  - **Clean UI / SaaS / Medical / Finance:** `IBM Plex Sans Arabic`
  - **Modern / Education / General:** `Cairo` or `Alexandria`
  - **Soft / Editorial / Friendly:** `Tajawal`
- Use generous `line-height` (`1.6–1.75` for body, `1.25–1.35` for headings) so Arabic descenders and dots never clip.
- **Never** apply `text-transform: uppercase` or positive `letter-spacing` to Arabic text (breaks connected letterforms!).
- Ensure mixed Arabic + English strings (code snippets, URLs, prices, phone numbers, email addresses) keep `dir="ltr"` / `unicode-bidi: isolate` so punctuation and numbers never flip.

## 3. Numbers & Local Details
- Keep numbers readable and consistent across the UI (choose either Western `0–9` or Eastern Arabic-Indic `٠–٩` consistently per project — default to Western `0–9` for technical/SaaS dashboards, match brand preference for local Egypt/Gulf consumer apps).
- Format currency cleanly with space separation (e.g., `850 ج.م`, `12,400 ج.م`).
- Keep Arabic UI micro-copy natural, short, and human (e.g., `احجز ميعاد`, `ابدأ الدرس`, `اسحب للدفع`, `تم الدفع`, `اعرف أكتر`) rather than stiff literal machine translations.
