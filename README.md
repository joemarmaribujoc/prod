# prod

Portfolio variant served at **https://www.joemarmaribujoc.com/prod/**.

A copy of the `ui` repository (`github.com/joemarmaribujoc/ui`) with one
addition: the Growtopia Shop UI Revamp research page at
`work/shop-revamp-research/`. It is not linked from the home page; reach it by
direct URL.

The site files live at the repo root. `worker.js` strips the `/prod` prefix and
serves the files through Cloudflare Workers Static Assets, so the apex site
(`design` Worker) and the `/ui` site (`ui-site` Worker) are untouched.

## What changed from `ui`

| File | Change |
| --- | --- |
| `work/shop-revamp-research/index.html`, `styles.css` | New page: Growtopia Shop UI Revamp research methods (direct URL only; no home-page card). |
| `case-study/case01.html` | New "The rebuild" section: wireframes to shipped Store/Shop, then the currency HUD, seven tabs and curated section headers. Purchase-modal anatomy replaced with the shop button layer breakdown. Fig 01 sits directly below the opening problem paragraph; Fig 05 sits directly below the paragraph that opens "The system". |
| `case-study/assets/` | Added the wireframe, currency HUD, tab navigation, section header and shop button breakdown images; refreshed the shipped storefront capture at higher resolution. |
| `worker.js` | Prefix is `/prod` instead of `/ui`. |
| `wrangler.toml` | Worker name `prod-site`, routes for `/prod*`. |
| `README.md` | This file. |

## Deploy

```sh
npx wrangler deploy
```

`wrangler.toml` targets the `prod-site` Worker with routes for
`joemarmaribujoc.com/prod*` and `www.joemarmaribujoc.com/prod*`.

Deployed on 27 December 2026 with Wrangler 4.177.0 (version
`691dc69e-9dca-4195-b3b7-3a71edc952da`). Live at:

- https://www.joemarmaribujoc.com/prod/
- https://www.joemarmaribujoc.com/prod/work/shop-revamp-research/
- https://www.joemarmaribujoc.com/prod/case-study/case01

Redeploy after any change with `npx wrangler deploy` from this folder.
