# Frontend Anti-Patterns (Kill Generic AI Slop)

Explicitly **avoid** these common mistakes that make AI-generated websites look cheap or cookie-cutter.

---

## Color & Visual Anti-Patterns
- **NO** default purple-to-blue gradients on every hero, button, and icon box unless explicitly requested by the brand.
- **NO** glowing neon borders/shadows stacked on every card in dark mode.
- **NO** raw saturated brand colors covering 80% of the page (always follow `60-30-10`).
- **NO** hardcoded `#000000` pure black on `#FFFFFF` pure white when softer calibrated tokens (`--text` on `--background`) exist.
- **NO** hardcoded white/black button text when `var(--background)` gives cleaner palette harmony (while maintaining >= 4.5:1 contrast).
- **NO** low-contrast gray text on light gray or muted dark backgrounds.

## Spacing & Layout Anti-Patterns
- **NO** random spacing values (`5px`, `7px`, `11px`, `13px`, `19px`, `27px`). Stick to the `8/16/24` scale.
- **NO** uneven padding inside cards (`padding: 17px 14px 19px`).
- **NO** buttons shorter than `48px` on primary/mobile actions, or crammed together with `< 8px` gap.
- **NO** text walls inside cards — keep card descriptions concise (1–3 short lines).
- **NO** broken alignment where headlines, icons, and body blocks start from slightly different horizontal edges.
- **NO** horizontal scrolling on mobile (`375px`).

## Component & UX Anti-Patterns
- **NO** cluttered hero sections with 5 competing buttons, floating fake stats everywhere, and paragraphs of fluff.
- **NO** endless flat settings lists without group headings, inline current values, or navigation chevrons.
- **NO** destructive actions (`Delete account`, `Log Out`) mixed right next to normal preferences without visual separation.
- **NO** nested "card inside a card inside a card" borders that create visual prison bars.
- **NO** mixing multiple icon styles (e.g., filled cartoon icons next to thin outline icons). Pick one icon library and one stroke weight.
- **NO** using emojis as primary UI icons in serious categories (Medical, Finance, SaaS, Corporate).
- **NO** placeholder-only form fields without visible `<label>` elements.
- **NO** generic fake copy (`"Lorem ipsum"`, `"Revolutionize your workflow with cutting-edge synergy"`). Write clear, concrete, domain-realistic text.

## RTL / Arabic Anti-Patterns
- **NO** leaving `dir="ltr"` or `left`/`right` hardcoded CSS on Arabic layouts.
- **NO** forgetting to mirror directional arrows (`->`, chevrons) in RTL.
- **NO** mixing random Arabic fonts with broken fallback glyphs or overly tight `line-height` that clips Arabic diacritics/descenders.
- **NO** applying `text-transform: uppercase` or heavy `letter-spacing` to Arabic text (breaks Arabic letter connections!).
