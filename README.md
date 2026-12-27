# prod

Portfolio variant served at **https://www.joemarmaribujoc.com/prod/**.

A copy of the `ui` repository (`github.com/joemarmaribujoc/ui`) with one
addition: the Growtopia Shop UI Revamp research page at
`work/shop-revamp-research/`, linked from the home page.

The site files live at the repo root. `worker.js` strips the `/prod` prefix and
serves the files through Cloudflare Workers Static Assets, so the apex site
(`design` Worker) and the `/ui` site (`ui-site` Worker) are untouched.

## What changed from `ui`

| File | Change |
| --- | --- |
| `work/shop-revamp-research/index.html`, `styles.css` | New page: Growtopia Shop UI Revamp research methods. |
| `index.html` | Third case-study card linking to the research page. |
| `styles.css` | Case-study card grid fits three cards on desktop. |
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
`a9771928-4886-4cd3-9642-f6732ef0a850`). Live at:

- https://www.joemarmaribujoc.com/prod/
- https://www.joemarmaribujoc.com/prod/work/shop-revamp-research/

Redeploy after any change with `npx wrangler deploy` from this folder.
