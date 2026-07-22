# Prim Ventures Sdn Bhd — Company Website

## What this is
A corporate website for Prim Ventures Sdn Bhd (Co. No. 611510-W), a Malaysian
CIDB G7 cabling and building contractor based in Batu Caves, Selangor.
Clients: TNB, Ekovest, DBKL, Perbadanan Putrajaya, private developers.

## Current state
- Single-file site: `index.html` (all CSS + JS inline)
- SPA-style navigation: five "pages" (Home / About / Services / Projects / Contact)
  are `<div class="page">` blocks toggled by `goTo(page)` in the inline script.
  There is NO routing — no URL changes, no history API yet.
- Projects page: the full contract record (2019–2025) lives in the `projects`
  JS array at the bottom of index.html and is rendered into a table with
  year-filter chips. Featured projects are hardcoded cards.
- Contact form: no backend — builds a `mailto:` link to primventures28@gmail.com.
- Fonts: Google Fonts — Space Grotesk (headings), Inter (body), IBM Plex Mono (data/labels).

## Design system (keep consistent)
- Colors are CSS variables in `:root`: --blue #1b4da0, --red #c22a3e,
  --green #187a4d, --ink #14181d, --paper #f6f6f3, --line #e2e2dd.
  The red/blue/green trio references 3-phase cable insulation colors — it is
  the brand motif (see `.strand` divider and the hero SVG). Preserve it.
- Sharp corners (--radius: 2px), thin 1px borders, mono eyebrow labels,
  generous whitespace. Swiss/technical feel, NOT rounded/glassy/gradient-heavy.
- Responsive breakpoints at 920px and 680px (burger menu below 680px).

## Conventions
- Keep all company facts (registration numbers, contract amounts, client names,
  directors, address, phone) exactly as written — this is real business data.
  Never invent projects, amounts, or certifications.
- Malaysian context: amounts in RM, Bahasa Malaysia terms (Sijil, Perakuan,
  Rumah Selangorku) are intentional — don't translate them.
- Prefer editing in place over rewrites; the client reviews diffs.

## Likely next steps (ask before assuming)
- Split into multi-page static site (real URLs for SEO) or keep SPA with hash routing
- Extract projects data to a JSON file
- Add real contact form backend (e.g. Formspree/Netlify Forms) instead of mailto
- Add meta/OG tags, sitemap, favicon, and structured data (LocalBusiness schema)
- Deploy (static hosting: Netlify / Vercel / Cloudflare Pages)

## Testing
Open `index.html` directly in a browser, or run:
    python3 -m http.server 8000
and visit http://localhost:8000
