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
| `work/first-deposit/index.html`, `phone.html`, `shots/` | New page: "First deposit", a React Native first-deposit concept built with an AI assistant. Default palette T1 Pine & Lime (built from Tabadulat's live brand), Geist type; default Expo Snack `280YjfoV9bxt0JVEb_ih4`. Interactive web preview in `phone.html` (mirror of the React Native screen; `?palette=` keys: `q` QARIB archive, `a`/`t4` ADGM Blue, `b`, `w` Blue Warm, `c` Blue Calm, `t1`–`t5` Tabadulat directions), 2x captures in `shots/01-amount.png`, `02-sending.png`, `03-deposited.png`, `shots/palettes/palette-<key>-<state>.png`, captures from the running Snack in `shots/snack-rn-*.png`, the 200-word "What the AI did, what I changed" note, first-pass table, code snippet and limits. Added as the fourth card in the home Product Concepts grid. |
| `work/first-deposit/palettes.html`, `palettes/` | Palette lab (review page, `noindex`, not linked from the home page): Blue Warm and Blue Calm live, Tabadulat's live-brand evidence (`brand-tabadulat-home.png`, `brand-tabadulat-og.png`, captured 30 Dec 2026), the recommendation, five Tabadulat palette directions T1–T5 live, and full-size comparison images `blue-options.png` and `tabadulat-5.png`. |
| `assets/ux/concept-deposit.jpg` | Home-card thumbnail for First deposit (1280×720, three phone states on near-black). |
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

Deployed on 29 December 2026 with Wrangler 4.177.0 (version
`149602bd-0772-4b31-8543-8f416d29eea3`). Live at:

- https://www.joemarmaribujoc.com/prod/
- https://www.joemarmaribujoc.com/prod/work/money-in-limbo/
- https://www.joemarmaribujoc.com/prod/work/signal-ai/
- https://www.joemarmaribujoc.com/prod/work/qarib/
- https://www.joemarmaribujoc.com/prod/work/shop-revamp-research/
- https://www.joemarmaribujoc.com/prod/case-study/case01

Deployed again on 30 December 2026 (First deposit, home card, palette lab; commit `6756583`, Worker version `aaf3de50-7412-4a9b-81c7-9162824fcb37`). Added to the live list:

- https://www.joemarmaribujoc.com/prod/work/first-deposit/
- https://www.joemarmaribujoc.com/prod/work/first-deposit/palettes.html (lab, `noindex`, not linked from the home page)

Redeploy after any change with `npx wrangler deploy` from this folder.

### First deposit and campaigns (30 December 2026, deployed)

- `work/campaigns/`, `assets/ux/concept-campaigns.jpg`: Campaigns case study ported from `/pd/work/campaigns.html` (Winterfest 2025 and Assassin's Creed), with its images, `style.css` and `campaigns.js`. Home page: Case Studies lede now says three writes; that grid is `.pcards.three` with a third `Campaigns` card linking to `work/campaigns/`. Footer and closing copy read "Senior Product Designer, UX & UI". These files were still untracked in git when the First deposit commit landed; commit them separately.
- `index.html`: Product Concepts lede now says four projects; the grid is `.pcards` (2 × 2) instead of `.pcards.three`, with the First deposit card fourth.
- `work/first-deposit/` and `assets/ux/concept-deposit.jpg`: new files listed above. Default palette T1 Pine & Lime; Geist type; default Expo Snack `280YjfoV9bxt0JVEb_ih4`.
- Edit the text in `work/first-deposit/index.html` section 03 if Joemar changes the build during his phone review. The Snack link in the page can be refreshed with `snack/publish-snack.js` in the Tabadulat pack.
- Palette lab for First deposit (30 December 2026, review only, not linked from the home page): `work/first-deposit/palettes.html` (Blue Warm `?palette=w`, Blue Calm `?palette=c`, Palette A `?palette=a`, Palette B `?palette=b`, Tabadulat directions `?palette=t1`–`t5`; all live iframes), images in `work/first-deposit/palettes/` (`blue-options.png`, `tabadulat-5.png`, `type-geist-before-after.png`, `compare-*.png`, `brand-tabadulat-*.png`) and single captures in `work/first-deposit/shots/palettes/palette-<key>-<state>.png`. `phone.html` reads palette variables: defaults in `:root` are the current QARIB palette; `html[data-palette="..."]` blocks hold each option. Expo Snacks: default T1 `280YjfoV9bxt0JVEb_ih4`, QARIB archive `uPq7RkaXQSG5d3fMlc2F9`, Blue Warm `fCHfZUUhb2omCFZmBPWXd`, Blue Calm `J1wj-bYjBtyJAcKC4pqJD`, A/T4 `6drueSf5HoH-C7BovwglF`, B `6FcQ2OKEX2UBcLJ50gZLZ`, T1 variant `UJT6TNaB4IP46fibrNGIP`, T2 `k70_p3Rk2V7UAYAOHr_Ga`, T3 `C7T0JLEswkERQFFgKiRdQ`, T5 `CQCZHW2smZW7M4b3Cwbsx`. **T1 Pine & Lime was chosen on 30 December 2026** and is the default in `App.js`, `phone.html` (`:root`), the case page gallery shots and the home-card thumbnail; the QARIB original is kept as `App-QARIB.js` and `?palette=q`.
- Type, 30 December 2026: every First deposit preview, comparison image, gallery shot, home-card thumbnail and Expo Snack build now uses **Geist** (Vercel, SIL OFL 1.1). `work/first-deposit/fonts/` holds the self-hosted variable woff2 files (latin and latin-ext, 29 KB and 16.5 KB) and `OFL.txt`; `phone.html` declares `@font-face` and leads its `--stack` with `"Geist"`. First deposit pages other than the phone preview and lab keep the `/prod` house style. The lab page header and the case page sections 02, 04 and the Stack fact were updated for the new type and packages. Keep `fonts/` in the folder when deploying.
