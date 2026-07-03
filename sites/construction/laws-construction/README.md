# Laws Construction — Website Mockup

**Lead:** Laws Construction · General Contractor · Madison, MS
**Score:** HOT (8) — outdated site, no mobile, no SSL, zero social presence, zero reviews
**Contact:** John Laws (owner) · info@lawsconstruction.com · (601) 933-1990
**Per-lead mockup of:** `sites/construction/midstate-construction/` (archetype reference template)

**Grounded facts used** (from `data/leads.json` + the lead's real site, lawsconstruction.com):
founded 1967 ("Quality since 1967"), commercial buildings general contractor, office at 795
Woodlands Pkwy Ste 214, Ridgeland, MS 39157 (mailing: PO Box 2758, Madison, MS 39130), serves
the Jackson metro (Madison/Ridgeland/Jackson). No founding-year stat, certifications, review
count, or social presence were fabricated — where a fact wasn't verifiable (specific delivery
methods, association memberships, project sectors), the copy was written to what's generically
true of a small regional GC rather than borrowing Mid-State's institutional-scale claims.

## The concept — "The Working Drawing" (inherited from the construction archetype)

Same construction-document art direction as the reference template: every section is a
numbered sheet (G-000 Cover, A-101 Specifications, A-201–205 Drawing Set, S-301 Sequence,
A-401 Field Record, A-501 Transmittal, A-001 Title Block), drafting-paper palette, ink
hairlines, mono annotations, dimension lines, rubber-stamped RFP receipt, isometric line-drawn
buildings. Structure, motion and component system are unchanged from the reference template —
this is a re-skin, not a redesign.

**What changed for this lead:**
- **Accent** — warm amber/ochre (`#C2660D`) in place of Mid-State's safety-orange (`#E8490F`),
  so this reads distinct from its sibling mockups, not a recolor.
- **Stats band** — `FOUNDED IN MISSISSIPPI` (1967) / `59 YEARS ON THE JOB` / `100% LOCALLY
  OWNED` / `GC — LICENSED GENERAL CONTRACTOR`. Dropped Mid-State's "5 services" stat — Laws is
  a single-focus commercial GC, not a 5-line diversified firm.
- **Scope of Work** — rewritten to a regional GC's real service arc: Preconstruction &
  Budgeting, Design Coordination, New Commercial Construction, Renovations & Tenant
  Build-Outs, General Contracting. Dropped Mid-State-specific claims (GMP contracts, CM-at-risk,
  weekly aerial documentation) that aren't verified for this business.
- **The Drawing Set** — Office & Professional / Retail & Storefront / Industrial & Warehouse /
  Restaurant & Hospitality / Renovation & Tenant Build-Out, in place of Mid-State's
  Healthcare/Education/Civic/Worship sectors (institutional-scale work not evidenced here).
- **Critical Path** — same 5-phase structure, timeline compressed to a small-commercial job
  (WK 00–24 vs. Mid-State's WK 00–52) and the field-reporting sidebar swapped for a
  communication-standards list that doesn't claim unverified jobsite tech.
- **Field Record** — real founding story (1967, owner John Laws), pull-quote references LBJ
  (US president in 1967, mirroring the reference template's Eisenhower/1958 device). Dropped
  the AGC/ABC/Chamber badge row (not verified for this lead) for three grounded claims instead.
- **Contact / footer** — real phone, email and office address; dropped Facebook/Instagram
  footer links (no verified social presence for this lead, per `data/leads.json` pain points).

## Files

```
public/         deploy this folder (Cloudflare Workers-ready: _headers, 404.html, favicon)
src/            index.template.html — edit content here, not in public/index.html
tools/
  iso-art.mjs   isometric drawing generator (exact 30° projection, true drafting style)
  build.mjs     injects generated SVG into the template → public/index.html
```

Edit content → `npm run build -- laws-construction` from the repo root. All colors live in CSS
custom properties at the top of `public/css/main.css` (`:root` + `:root.blueprint`, the latter
unchanged — it's the universal cyanotype easter-egg palette, not a per-client token).

## Preview

```bash
npm run dev -- laws-construction
```

## Deploy (not done for this mockup)

```bash
npx wrangler login
npm run deploy -- laws-construction   # → https://laws-construction.<account>.workers.dev
```

Fonts are self-hosted (Archivo variable + JetBrains Mono variable). No frameworks, no
trackers, no build dependencies at runtime — one HTML, one CSS, one JS.
