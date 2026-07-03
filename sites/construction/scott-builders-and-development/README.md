# Scott Builders and Development — Website Mockup

**Lead:** Scott Builders and Development LLC · Residential Home Builder · Jackson, MS
**Score:** HOT (9) — outdated site, no mobile, no SSL, abandoned social accounts, zero reviews
**Contact:** Matthew Scott Jr. (owner) · mattscottjr@gmail.com · (601) 624-3029
**Per-lead mockup of:** `sites/construction/midstate-construction/` (archetype reference template)

**Grounded facts used** (from `data/leads.json` + public listings for scottbuilder.com — the
live site itself couldn't be crawled, it fails SSL/TLS negotiation, which matches the lead's
own "no SSL security" pain point): owner-operated by Matthew Scott Jr., 19+ years building in
Jackson, service area ~70-mile radius of Jackson, Mississippi Residential Builder License
R17011, licensed &amp; insured, office at 4795 Mcwillie Dr, Jackson, MS 39206, services = new
custom homes / additions &amp; remodels / subdivision development / spec &amp; model homes. No
exact founding year was available from a primary source, so the copy uses the "19+ years"
tenure claim rather than inventing a founding date — deliberately less precise than Mid-State's
or Laws Construction's dated stats, because that's what's actually verifiable here.

## The concept — "The Working Drawing" (inherited from the construction archetype)

Same construction-document art direction as the reference template: numbered sheets (G-000
Cover, A-101 Specifications, A-201–205 Drawing Set, S-301 Sequence, A-401 Field Record, A-501
Transmittal, A-001 Title Block), drafting-paper palette, ink hairlines, mono annotations,
dimension lines, rubber-stamped RFP receipt, isometric line-drawn buildings. Structure, motion
and component system are unchanged — this is a re-skin, not a redesign.

**What changed for this lead:**
- **Accent** — brick red (`#8C3A2B`), distinct from Mid-State's safety-orange and Laws
  Construction's amber, leaning residential/warm rather than industrial/commercial.
- **Positioning** — commercial GC language replaced throughout with residential home-building:
  the hero, nav and footer read "OWNER-OPERATED" / "19+ YEARS" instead of an "EST. ####"
  founding-year device, since no verified founding year exists for this lead.
- **Stats band** — `19+ YEARS BUILDING IN JACKSON` / `70 MILE SERVICE RADIUS` / `100% LOCALLY
  OWNED` / `R17011 — MS RESIDENTIAL BUILDER LICENSE` (the real license number, used as the
  fourth "stat" in place of Mid-State's service count).
- **Scope of Work** — rewritten for a residential builder's real arc: Design & Site
  Consultation, Custom Home Construction, Additions & Remodels, Subdivision Development,
  General Contracting. No CM-at-risk/GMP/institutional language.
- **The Drawing Set** — Custom New Homes / Additions & Remodels / Subdivision Development /
  Spec & Model Homes / Garages & Outbuildings, in place of Mid-State's commercial sectors.
- **Critical Path** — a home-build sequence (Design & Budget → Permitting & Site Prep →
  Foundation & Framing → Interior Finish → Walk-Through & Closing), WK 00–28, and a
  communication-standards sidebar that doesn't claim unverified jobsite tech.
- **Field Record** — pull-quote emphasizes the owner-operator angle ("Nineteen years. One
  owner on every job site.") instead of Mid-State's founding-year device. Dropped the
  AGC/ABC/Chamber badges (not verified for this lead) for three grounded claims, including the
  real MS builder license number.
- **Contact / footer** — real phone, email and office address; dropped Facebook/Instagram
  footer links (leads.json notes the lead's social accounts are "inactive/abandoned").

## Files

```
public/         deploy this folder (Cloudflare Workers-ready: _headers, 404.html, favicon)
src/            index.template.html — edit content here, not in public/index.html
tools/
  iso-art.mjs   isometric drawing generator (exact 30° projection, true drafting style)
  build.mjs     injects generated SVG into the template → public/index.html
```

Edit content → `npm run build -- scott-builders-and-development` from the repo root. All
colors live in CSS custom properties at the top of `public/css/main.css` (`:root` +
`:root.blueprint`, the latter unchanged — it's the universal cyanotype easter-egg palette,
not a per-client token).

## Preview

```bash
npm run dev -- scott-builders-and-development
```

## Deploy (not done for this mockup)

```bash
npx wrangler login
npm run deploy -- scott-builders-and-development   # → https://scott-builders-and-development.<account>.workers.dev
```

Fonts are self-hosted (Archivo variable + JetBrains Mono variable). No frameworks, no
trackers, no build dependencies at runtime — one HTML, one CSS, one JS.
