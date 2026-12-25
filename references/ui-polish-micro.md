# UI Polish & Micro-Interactions

Small details separate a "working page" from a **premium product**.

---

## 1. Premium Cards (Hotels, Products, Courses, Doctors)

Structure every card with clear visual hierarchy instead of dumping flat text:
- **Media frame:** consistent `aspect-ratio` (`16/10` or `4/3`) with `object-cover` and rounded top corners matching the card radius (or inner padding).
- **Single Badge (optional):** crisp pill positioned cleanly over a quiet corner (e.g., `Best Deal`, `New`, `Available Today`). Never stack 3+ badges on one image.
- **Core line:** clear title + compact rating/meta row (e.g., `★ 4.8 · Location`).
- **Price / Action footer:** align price/status on one side and a clear CTA button (optionally with a small directional arrow `->` or `<-` in RTL) on the opposite side.
- **Hover:** subtle border color shift or tiny lift (`transform: translateY(-2px)` over `180ms ease`), never wild zooming or bouncing.

---

## 2. Forms & Auth Screens (Login / Signup / Booking)

- Give the form card clear separation from `--background` using `--surface`, subtle border, and comfortable padding (`24px–32px`).
- Put crisp, consistent-weight icons inside inputs only when they clarify the field (email, lock, search, phone) — never purely decorative clutter.
- Always pair inputs with visible `<label>` elements (placeholders are hints, not labels).
- Input height: `48px` minimum with clear `:focus-visible` ring tinted with `--primary`.
- Inline validation messages placed `8px` below the failing input with clear actionable wording.

---

## 3. Interactive Buttons & Sliders (e.g., Swipe-to-Confirm)

When building interactive controls like swipe/slide buttons or stateful actions:
- **Matching geometry:** the outer track's `border-radius` and the inner draggable thumb's radius must match concentrically (`outerRadius = innerRadius + innerPadding`).
- **Clear directional affordance:** include a crisp arrow pointing in the direction of action (mirrored automatically for RTL!).
- **Centered label:** center the instructional label in the remaining available space beside the handle (not behind it).
- **Smooth state transitions:** fade the label gently while dragging/processing, then swap smoothly to a clear confirmation state (e.g., checkmark + `"Confirmed"` / `"تم الدفع"`).
- **All states required:** default, hover, active/pressed, loading (spinner + disabled to prevent double-submit), and completed/error.

---

## 4. The 4-Step Settings & List Screen Makeover

Whenever building settings, account panels, profile menus, or mobile lists, apply these 4 steps:

1. **Group logically:** split items into clear titled sections (e.g., `Account`, `Preferences`, `Support`) with `24px` space between groups instead of one long flat list.
2. **Show current values inline:** display the active value directly on the row (e.g., `Visa ••42`, `English`, `Light`, `On`) so users don't have to click in just to check what's selected.
3. **Add chevrons (`>` / `<` in RTL) for navigation:** put a subtle directional chevron on any row that navigates to another screen so clickability is obvious.
4. **Isolate destructive actions:** visually separate `Log Out` or `Delete Account` from normal rows (separate group at the bottom, subtle danger styling) so users never tap them by accident.

---

## 5. Essential App States (Don't Forget!)

For any dynamic list, dashboard, or data view, always design:
- **Loading:** lightweight skeleton placeholders matching the final layout (prevents jarring shifts).
- **Empty:** short friendly explanation + 1 clear CTA to create/add the first item.
- **Error:** human-readable message + retry button.
