# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a personal portfolio/consulting website for Jiri Khun — a programme manager for data and AI based in Prague. Static site with no build tools, package managers, or frameworks.

## Positioning (decided 2026-12-25)

- The site should bring in **mainly long-term allocations**; short engagements are a supplement. Hence: role "Programový manažer · Data a AI" everywhere (hero, meta, JSON-LD, footer), long-term engagement listed first, the 90-minute diagnostic call only as an entry to shorter work in `#engage`, never the main CTA.
- Current clients stay anonymous ("velká česká banka", "energetická skupina"). For the bank mention only Databricks, not the source systems or cloud provider, because the combination could identify the client. Do not describe the energy group's M&A in more detail and do not name subcontractors.
- PMP and SPC SAFe are no longer active. Jiri wants them listed as earned certifications (with the date earned); do not claim they are active.

## Running Locally

```bash
python -m http.server 8000
# or
php -S localhost:8000
```

There are no build steps, tests, or linting tools.

## Deployment

FTPS upload; the procedure, server and credential location are in `README.md` (section "Nasazení přes FTP"). Follow it when Jiri says "nasaď". Never print or commit the credentials.

## Architecture

- `index.html` — Czech version (primary, served at `/`); its `<head>` contains the language-detection script
- `en/index.html` — English version (served at `/en/`); full translation, same structure
- `cs/index.html` — redirect stub only (legacy `/cs/` URL → `/`); do not add content here
- `styles.css` — all CSS, shared by both language versions (single source of truth for design)
- `main.js` — all JavaScript, shared by both language versions
- `photo.jpg` — profile photo (used in About section and as `og:image`)
- `robots.txt`, `sitemap.xml` — for search engines; update the sitemap when a page is added
- `favicon.svg` — favicon (navy rounded square, "JK" monogram, teal dot)

**Language detection:** inline script in the `<head>` of the root `index.html` — browsers whose `navigator.languages` contain no `cs`/`sk` are redirected to `en/`. A manual choice via the CZ/EN toggle is stored in `localStorage['lang']` (written by the `[data-setlang]` handler in `main.js`) and always takes precedence. Chosen deliberately over IP geolocation: works on static hosting, no third-party service.

**Two-language maintenance rule:** any content change must be applied to BOTH `index.html` (Czech) and `en/index.html` (English). Design/behavior changes go only to the shared `styles.css` / `main.js`. Each HTML file carries its own copy of the inline SVG icon sprite — keep the sprites identical.

**Design system (CSS variables at top of `styles.css`):**
- Primary color: `#0d9488` (teal)
- Dark background: `#0f172a` (navy)
- Max container width: 1100px
- Responsive typography via `clamp()`

**Icons:** inline SVG sprite (Lucide-style, `stroke: currentColor`) at the top of `<body>`, referenced via `<svg class="icon"><use href="#i-..."/></svg>`. No emoji icons — they render inconsistently across platforms.

**Experience timeline:** `#experience` is a vertical timeline (period, line with a stop, company and role, content), not cards. Chosen by Jiri on 2026-12-25 from a redesign proposal; the rest of that proposal was rejected and the original design stays.

**Page sections (in order):** `#mainNav` → `#home` (hero) → trust strip (companies) → `#about` → `#pillars` → `#services` → `#process` → `#engage` → `#experience` → `#certifications` → `#contact` → footer

**SEO/social:** each HTML file has canonical + `hreflang` alternates, Open Graph/Twitter meta (image = `photo.jpg`), and JSON-LD `Person` structured data.

**JavaScript behaviors (`main.js`, loaded with `defer`):** scroll-triggered nav styling, mobile hamburger toggle, Intersection Observer scroll-reveal animations, form submission state (button text localized via `data-sending` attribute), auto-updating copyright year. A `<noscript>` fallback in each HTML head keeps `.reveal` content visible without JS; `prefers-reduced-motion` disables animations.

**Contact form** posts to Formspree (`https://formspree.io/f/mlgwkwan`).

## Known TODOs in Code

- Experience cards (Česká spořitelna, KPMG) have HTML TODO comments — add concrete quantified outcomes (numbers must come from Jiri, never invent them)
- Testimonials section does not exist in HTML yet (CSS for `.testimonial-card` is prepared in `styles.css`) — add once real client quotes are available
- Case studies ("Vybrané projekty", planned between `#about` and `#services`) — need numbers and client consent from Jiri
- CV as PDF (English) and a concrete availability figure in `#engage` — waiting for input from Jiri

## Removed Items

- `#pm-portfolio` section and the service cards PMO setup, investment/capacity planning, delivery governance, data strategy (2026-12): nine service blocks diluted the positioning, only four services remain
- "Vlajková služba" badge and hero areas line (2026-12): the role is stated once in the hero eyebrow
- Heading "Výsledky, ne popisy pozic" (2026-12): promised numbers the section does not contain
- "Není role, je to způsob…" phrasing (2026-12): generic consulting copy, do not reintroduce
- `.booking-block` CSS (2026-07): external booking/calendar link was proposed and explicitly rejected — do not reintroduce
- Emoji icons (2026-07): replaced by the SVG sprite — do not reintroduce emoji as UI icons
- `phpinfo.php` (2026-07): server diagnostic script removed — a public `phpinfo()` leaks server configuration; do not commit it again
