# Tri County Homes — Website Mockup

**Lead:** Tri County Homes · Custom Home Builder · Madison, MS
**Score:** HOT (9) — outdated site, no mobile, no SSL, zero social presence, zero reviews
**Contact:** Michael Flesher (owner) · (601) 966-5800 · no verified email on file
**Per-lead mockup of:** `sites/construction/midstate-construction/` (archetype reference template)

**Grounded facts used** (from `data/leads.json` + public listings for tch-ms.com, since the
lead's own site couldn't be reliably parsed by an automated fetch): owner Michael Flesher,
12+ years building and remodeling, serves Madison/Jackson metro/Canton with additional work at
Lake Caroline, real service lines = custom home construction, additions &amp; remodels,
historical restorations, commercial construction, home automation, lot sales, notable markets
= Grayhawk, Saint Ives, Lake Caroline/Camden Shores, Reunion, process built on face-to-face
consultations and detailed up-front budgeting, testimonials describe projects delivered "on
time and on budget." **No email address exists in `data/leads.json` for this lead** — rather
than invent one, the contact block only shows phone and service area (no "E —" line at all,
unlike the sibling mockups). No street address, exact founding year, reviews, or
certifications were fabricated.

## The concept — "The Working Drawing" (inherited from the construction archetype)

Same construction-document art direction as the reference template: numbered sheets (G-000
Cover, A-101 Specifications, A-201–205 Drawing Set, S-301 Sequence, A-401 Field Record, A-501
Transmittal, A-001 Title Block), drafting-paper palette, ink hairlines, mono annotations,
dimension lines, rubber-stamped RFP receipt, isometric line-drawn buildings. Structure, motion
and component system are unchanged — this is a re-skin, not a redesign.

**What changed for this lead:**
- **Accent** — deep pine/teal (`#2E6B57`), a cool tone distinct from Mid-State's orange, Laws
  Construction's amber and Scott Builders' brick red — fits the restoration/lake-home angle.
- **Stats band** — `12+ YEARS BUILDING & RESTORING` / `3 COUNTIES IN THE NAME` (a literal,
  true read of the business's own name) / `100% OWNER-LED, MISSISSIPPI-BASED` / `6 SERVICES,
  ONE BUILDER` (the real count of services listed on their site) — deliberately different in
  kind from the sibling mockups' stats, since this lead's real facts are different in kind.
- **Scope of Work** — rewritten around this lead's actual six service lines, split across five
  cards: Design & Site Planning (incl. lot sales), Custom Home Construction, Additions &
  Historical Restoration, Outdoor Living & Home Automation, Commercial Construction.
- **The Drawing Set** — Custom New Homes / Historical Restoration / Outdoor Living / Lake &
  Waterfront Homes / Commercial & Light Industrial — reflecting this lead's real niche (lake
  lots, restoration work) rather than reusing a generic commercial-sector list.
- **Critical Path** — a home-build sequence ending in "walk-through & warranty," WK 00–26,
  with a sidebar built from this lead's own stated process (face-to-face consultations,
  up-front budgeting, "on time, on budget") instead of unverified jobsite tech claims.
- **Field Record** — pull-quote ("Twelve-plus years. One promise: on time, on budget.") is
  built from the lead's own testimonial language. About-map figcaption lists the real named
  markets (Grayhawk, Saint Ives, Lake Caroline, Reunion) instead of a street address, since no
  address was verifiable. Dropped the AGC/ABC/Chamber badge row for three grounded claims.
- **Contact / footer** — real phone only; **no email link anywhere on the site**, because none
  is on record for this lead — the honest gap is left visible rather than papered over.

## Files

```
public/         deploy this folder (Cloudflare Workers-ready: _headers, 404.html, favicon)
src/            index.template.html — edit content here, not in public/index.html
tools/
  iso-art.mjs   isometric drawing generator (exact 30° projection, true drafting style)
  build.mjs     injects generated SVG into the template → public/index.html
```

Edit content → `npm run build -- tri-county-homes` from the repo root. All colors live in CSS
custom properties at the top of `public/css/main.css` (`:root` + `:root.blueprint`, the latter
unchanged — it's the universal cyanotype easter-egg palette, not a per-client token).

## Preview

```bash
npm run dev -- tri-county-homes
```

## Deploy (not done for this mockup)

```bash
npx wrangler login
npm run deploy -- tri-county-homes   # → https://tri-county-homes.<account>.workers.dev
```

Fonts are self-hosted (Archivo variable + JetBrains Mono variable). No frameworks, no
trackers, no build dependencies at runtime — one HTML, one CSS, one JS.
