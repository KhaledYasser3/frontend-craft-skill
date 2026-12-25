# Frontend Craft Skill

> **Turn generic AI-generated UIs into clean, cohesive, domain-aware frontends.**  
> A lightweight, cross-agent **Frontend Design & Polish Skill** built for Backend developers, AI engineers, and solo builders who want great-looking websites without being designers.

---

## Why This Exists

Ask an AI agent to build a website without design guardrails and you usually get the same generic output: random spacing, harsh hardcoded colors, flat cards, and "AI slop" gradients.

**Frontend Craft** gives any AI coding agent:
- **Industry Routing** — automatically picks the right visual direction for Clinics, SaaS/AI, Education, Restaurants, Finance, Fitness, Beauty, E-commerce, Portfolios, and **Arabic/RTL** apps.
- **10 Curated CSS Color Palettes** — ready-to-use 5-token palettes (`--background`, `--surface`, `--primary`, `--accent`, `--text`) built around the **60-30-10 rule** + the **button-text consistency rule** (`color: var(--background)`).
- **5 Golden Spacing Rules** — single scale (`8/16/24px`), grouping, shared margins, equal padding, and `48px` thumb-friendly touch targets.
- **UI Polish & Anti-Patterns** — card hierarchy, 4-step settings/list makeover, interactive button polish, and explicit rules banning generic AI UI mistakes.
- **Web Performance Rules** — LCP priority, image optimization, deferred scripts, and zero CLS.

---

## Folder Structure

```text
frontend-craft-skill/
├── README.md
├── SKILL.md                          # Main entry point & workflow
└── references/
    ├── core-rules.md                 # Spacing, typography, contrast, touch targets
    ├── color-palettes.md             # 60-30-10 + 10 curated palettes + custom color rules
    ├── style-presets.md              # Minimal SaaS, Bento, Dark Tech, Editorial, Playful
    ├── ui-polish-micro.md            # Cards, forms, sliders, 4-step settings lists
    ├── performance-rules.md          # Speed, LCP, images, JS/CSS, caching/CDN
    ├── anti-patterns.md              # Explicit "do not do this" rules
    └── categories/
        ├── medical-health.md
        ├── education-students.md
        ├── restaurant-cafe.md
        ├── saas-tech.md
        ├── finance-corporate.md
        ├── fitness-gym.md
        ├── beauty-spa.md
        ├── ecommerce.md
        ├── portfolio-agency.md
        └── arabic-rtl.md
```

---

## Installation (Works With Every Major AI Agent)

Clone or download this repository, then copy the `frontend-craft-skill` folder (renamed to `frontend-craft`) into your agent's skills directory:

| AI Agent | Project-Level Path | Global Path |
|---|---|---|
| **Antigravity** | `.agents/skills/frontend-craft/` | `~/.gemini/config/skills/frontend-craft/` |
| **Claude Code** | `.claude/skills/frontend-craft/` | `~/.claude/skills/frontend-craft/` |
| **Cursor** | `.cursor/skills/frontend-craft/` *(or reference `SKILL.md` in rules)* | `~/.cursor/skills/frontend-craft/` |
| **Codex / Gemini CLI** | `.agents/skills/frontend-craft/` | `~/.agents/skills/frontend-craft/` |

### Example Quick Start

```bash
git clone https://github.com/KhaledYasser3/frontend-craft-skill.git
mkdir -p .agents/skills/frontend-craft
cp -r frontend-craft-skill/SKILL.md frontend-craft-skill/references .agents/skills/frontend-craft/
```

Then simply prompt your agent as usual:
- *"Build a landing page for a dental clinic in Cairo (Arabic RTL) with appointment booking."*
- *"Design a SaaS pricing & dashboard UI in dark mode."*
- *"Use my brand colors `#1D4ED8` and `#F59E0B` to build a clean student course platform."*

---

## ملخص سريع بالعربي

**Frontend Craft** هي Skill مفتوحة المصدر بتتحط في أي AI Coding Agent (زي Antigravity، Claude Code، Cursor، Codex، Gemini CLI) عشان تخلي الإيجنت يطلع واجهات ويب **نظيفة ومتناسقة ومختلفة عن قوالب الـ AI التقليدية**.

### بتعمل إيه بالظبط؟
1. **بتفهم مجال مشروعك أوتوماتيك:** عيادة طبيب، منصة طلبة، مطعم/كافيه، SaaS/AI، بنك/مالية، جيم، بيوتي/سبا، متجر إلكتروني، أو بورتفوليو — وكل مجال ليه روحه وعناصره الأساسية.
2. **10 باليتات ألوان جاهزة + دعم ألوانك الخاصة:** كل باليت مبنية بـ 5 متغيرات CSS وقاعدة **60-30-10** مع قاعدة ذكية إن نص الزرار ياخد لون `--background` نفسه.
3. **قواعد المسافات الـ 5:** مقياس واحد (`8px / 16px / 24px`)، تجميع منطقي، هامش واحد، Padding متساوي، وارتفاع `48px` للأزرار.
4. **لمسات UI احترافية + قائمة ممنوعات:** تظبط الكروت والفورمز وشاشات الإعدادات وتمنع الأشكال العشوائية والمبتذلة.
5. **دعم كامل للعربي (`RTL`)** و**قواعد سرعة الأداء (Web Performance)**.

---

## License

MIT — Free to use, customize, and share. Star the repo if it helped your frontend!
