# prod

Portfolio variant served at **https://www.joemarmaribujoc.com/prod/**.

A copy of the `ui` repository (`github.com/joemarmaribujoc/ui`) with two
additions: the Growtopia Shop UI Revamp research page at
`work/shop-revamp-research/` (not linked from the home page; reach it by
direct URL), and the three `/ux` product-design projects (Where's my money?,
Signal, QARIB) as their own pages under `work/`, linked from a card grid at
the top of the home page.

The site files live at the repo root. `worker.js` strips the `/prod` prefix and
serves the files through Cloudflare Workers Static Assets, so the apex site
(`design` Worker) and the `/ui` site (`ui-site` Worker) are untouched.

## What changed from `ui`

| File | Change |
| --- | --- |
| `index.html` | New first section, "Product Concepts" (01): a three-card grid linking to the three concept pages (`work/money-in-limbo/`, `work/signal-ai/`, `work/qarib/`), using the same `.pcard` pattern as the case studies (16:9 image, kicker, title, sub, tags, "Read the concept →"). The existing sections are renumbered 02–06 and the nav and skip link are updated; "Case Studies — Selected Work" is "Case Studies — Growtopia". |
| `work/money-in-limbo/index.html`, `work/signal-ai/index.html`, `work/qarib/index.html` | New pages: the three `/ux` concept write-ups, each with the `/prod` header, a breadcrumb row (`← All work` and a "self-initiated · 2026" kicker), the full article and the contact footer. Where's my money? keeps the interactive prototype script (keys 1–6 now only fire while the prototype section is in view); QARIB carries a visually hidden `h1`. Each page links back to `index.html#concepts` and the other sections. |
| `ux-port.css` | Stylesheet for the three concept pages (not loaded by the home page any more). Generated from the `/ux` sources (`Portfolio-v2/work/*.html` inline styles, `work/style.css`, `theme-dark.css`), every selector scoped to `#limbo`, `#signal`, `#qarib` or `:is(#limbo,#signal,#qarib)`. Small fixes on top of the sources: readable colour on Signal's boundary panel, the prototype phone no longer widens the page on phones under 560px, and `#qarib .sr-only` for the hidden heading. |
| `assets/ux/` | `limbo-green.jpg` (hero background for Where's my money?, copied from `/ux/work/assets/`) and the three card thumbnails `concept-limbo.jpg`, `concept-signal.jpg`, `concept-qarib.jpg` (1280×720 crops of the prototypes on the concept pages). |
| `styles.css` | Added `.ux-crumb` (breadcrumb row on the concept pages), `.pcards.three` (three-column card grid, single column under 820px) and `.ux-section`, `.ux-kicker`, `.ux-foot`, `.ux-more` helpers. |
| `work/shop-revamp-research/index.html`, `styles.css` | New page: Growtopia Shop UI Revamp research methods (direct URL only; no home-page card). |
| `case-study/case01.html` | New "The rebuild" section: wireframes to shipped Store/Shop, then the currency HUD, seven tabs and curated section headers. Purchase-modal anatomy replaced with the shop button layer breakdown. Fig 01 sits directly below the opening problem paragraph; Fig 05 sits directly below the paragraph that opens "The system". |
| `case-study/assets/` | Added the wireframe, currency HUD, tab navigation, section header and shop button breakdown images; refreshed the shipped storefront capture at higher resolution. |
| `worker.js` | Prefix is `/prod` instead of `/ui`. |
| `wrangler.toml` | Worker name `prod-site`, routes for `/prod*`. |
| `README.md` | This file. |

Every HTML page in `prod` now gives Joemar Maribujoc's job position as
"Senior Product Designer, UX & UI": the home page title, meta description,
Open Graph title, hero eyebrow and contact block; the footer on the concept
pages, case study and Customer Journey page; the byline and top bar on the
Growtopia Shop UI Revamp research page. Every page also carries it in a
`<meta name="author">` tag.

## Deploy

```sh
npx wrangler deploy
```

`wrangler.toml` targets the `prod-site` Worker with routes for
`joemarmaribujoc.com/prod*` and `www.joemarmaribujoc.com/prod*`.

Deployed on 27 December 2026 with Wrangler 4.177.0 (version
`7fee62da-8a0e-49ab-be66-0ebbda475060`). Live at:

- https://www.joemarmaribujoc.com/prod/
- https://www.joemarmaribujoc.com/prod/work/money-in-limbo/
- https://www.joemarmaribujoc.com/prod/work/signal-ai/
- https://www.joemarmaribujoc.com/prod/work/qarib/
- https://www.joemarmaribujoc.com/prod/work/shop-revamp-research/
- https://www.joemarmaribujoc.com/prod/case-study/case01

Redeploy after any change with `npx wrangler deploy` from this folder.
