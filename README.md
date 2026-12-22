# MarketMesh AI

MarketMesh AI is a demo market dashboard that runs fixed, readable signal rules on price candles and shows the evidence behind each result.

[![CI](https://github.com/Bamaboy101/marketmesh-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/Bamaboy101/marketmesh-ai/actions/workflows/ci.yml)
[![Browser Acceptance (live)](https://github.com/Bamaboy101/marketmesh-ai/actions/workflows/e2e.yml/badge.svg)](https://github.com/Bamaboy101/marketmesh-ai/actions/workflows/e2e.yml)

> **This is a demonstration, not financial advice. Signals can be wrong and results are not guaranteed.** The hosted demo may be showing synthetic prices (see [Limitations](#limitations-and-honest-scope)).

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg"><img src="docs/diagrams/architecture-light.svg" alt="Architecture diagram: GitHub Pages serves the browser app, which calls a Cloudflare Worker. An edge guard admits requests to the Hono API, which fetches Binance candles or builds synthetic ones, runs the signal rules and stores records in Cloudflare D1."></picture>

Market watchers need to see *why* a signal fired, not just a green arrow. MarketMesh pairs a watchlist of several asset types with transparent, versioned rules and a record of the evidence.

**Live application:** https://bamaboy101.github.io/marketmesh-ai/ (open it in any browser, with no login, installation or local server)

| Service | Address |
|---|---|
| Frontend | https://bamaboy101.github.io/marketmesh-ai/ |
| Backend API (base address, no page at its root) | `https://marketmesh-api.marketmesh-api.workers.dev` |
| API health | https://marketmesh-api.marketmesh-api.workers.dev/api/health |

## Contents

1. [What it does](#what-it-does)
2. [Quick start](#quick-start)
3. [How it works](#how-it-works)
4. [Project layout, status and next steps](#project-layout-status-and-next-steps)
5. [Security and data isolation](#security-and-data-isolation)
6. [Limitations and honest scope](#limitations-and-honest-scope)
7. [Test evidence](#test-evidence)
8. [License](#license)

## What it does

| Capability | Detail | Where |
|---|---|---|
| Watchlist | BTCUSDT, ETHUSDT, SOLUSDT, XAUUSD and AAPL, served by the API | Page and API |
| Candles | One minute candles from the public Binance API, with a labelled `demo-fixture` fallback when no rows come back | Page and API |
| RSI 14 rule | `rsi14` fires below 30 (oversold) or above 70 (overbought) | Page and API |
| Moving average rule | `ma-cross` fires when the 5 candle average crosses the 10 candle average. It leaves the newest candle out of both averages | API only |
| Evidence | Rule id, version, trigger values and a readable sentence with every result | Page and API |
| History | Each evaluation is written to D1 under an anonymous session and restored after a reload | Page and API |
| Replay | Runs a rule without storing the result | API only |
| Alert preview | Records a preview. Nothing is delivered to anyone | API only |

## Quick start

These commands were run in a fresh clone on macOS with Node 24.21.0 (CI uses Node 22):

```bash
git clone https://github.com/Bamaboy101/marketmesh-ai.git
cd marketmesh-ai/apps/api
npm ci
npm test            # 6 unit tests
npm run build       # typecheck
cd ../..
python3 -m http.server 5173 --bind 127.0.0.1 --directory apps/web
```

Then open http://127.0.0.1:5173/. The page has the hosted Worker address written into it (`API_BASE` in `apps/web/index.html`), so this local page talks to the **hosted** API unless you change that line. Keep port 5173, which is on the Worker's allowed origin list.

**Not verified:** running the API locally. The Cloudflare `workerd` runtime would not start on the older macOS used for this check.

```bash
cd apps/api
npx wrangler d1 execute marketmesh-db --local --file=./schema.sql
npx wrangler dev    # API on http://localhost:8787
```

### Browser acceptance tests

**Not verified** in this local check. By default they run against the deployed public URL, write records to the hosted database and save screenshots to `e2e/screenshots/`.

```bash
cd e2e
npm ci
npx playwright install chromium
APP_NAME=marketmesh-ai WORKER_BASE=https://marketmesh-api.marketmesh-api.workers.dev npx playwright test
```

## How it works

The diagram follows one signal evaluation, including the points where a request is refused.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/sequence-dark.svg"><img src="docs/diagrams/sequence-light.svg" alt="Sequence diagram of a signal evaluation: the edge guard can refuse with 413 or 429, the route refuses an unknown rule with 400, otherwise it requests Binance candles, falls back to synthetic candles, runs the rule, inserts the signal into D1 and returns the result."></picture>

<details>
<summary><b>Browser app</b></summary>

`apps/web/index.html` is a single self contained page that loads React, Tailwind and icons from public CDNs. There is **no build step**, so the committed file is exactly what is served and source cannot drift from deployment. It lists assets, loads 30 candles on Refresh, evaluates the `rsi14` rule, shows the data source of the candles and restores your signal history.

</details>

<details>
<summary><b>Edge guard</b></summary>

`apps/api/src/guard.ts` runs before every route. It resolves the anonymous session, sets CORS and safety headers, answers `OPTIONS`, adds missing database columns, rejects oversized bodies with `413` and throttles with `429`.

</details>

<details>
<summary><b>API routes and candles</b></summary>

`apps/api/src/index.ts` is a Hono app with these routes:

| Route | Purpose |
|---|---|
| `GET /api/health` | Liveness |
| `GET /api/assets` | Watchlist |
| `GET /api/candles` | Candles for one asset |
| `POST /api/signals/evaluate` | Run a rule and store the result |
| `GET /api/signals` | Last 50 results for your session |
| `POST /api/alerts/preview` | Store an alert preview |
| `GET /api/alerts` | Last 50 previews for your session |
| `POST /api/replay-run` | Run a rule without storing |
| `GET /api/provider-status` | Fixed status object |
| `GET /api/provider-health` | Live Binance probe, `503` when it fails |

If the Binance request fails or returns no rows, the route builds a synthetic price series marked `demo-fixture`.

</details>

<details>
<summary><b>Signal rules</b></summary>

Both rules are deterministic arithmetic and need no model. `rsi14` needs at least 15 candles and `ma-cross` at least 11. The Worker uses the copies written inside `index.ts`. `apps/api/src/rules.ts` holds a second copy, and that is the one the unit tests exercise.

The `inputs_hash` field is **not a real hash yet**. It is the first 12 hex characters of the candle timestamp list, so runs on different assets and rules return the same value. Do not use it to prove which inputs produced a result.

</details>

<details>
<summary><b>Storage</b></summary>

Cloudflare D1 holds `signals` and `alerts`, defined in `apps/api/schema.sql` (which also declares a `candles` table that the routes never use). A failed write is logged and the request still succeeds. A unique key stops a second stored preview for the same signal and channel, although the request still answers `201`.

</details>

<details>
<summary><b>GitHub Actions workflows</b></summary>

| Workflow | Purpose |
|---|---|
| `pages.yml` | Publishes `apps/web/index.html` to GitHub Pages and checks that the *published* HTML references the Worker |
| `ci.yml` | API typecheck (`tsc --noEmit`) and unit tests (`vitest`) with committed lockfiles |
| `e2e.yml` | Headless Chromium against the **live public URL**, after a frontend deploy and on a daily schedule. Uploads desktop and mobile screenshots, the Playwright report and diagnostics |

Frontend deployment is deliberately separate from the backend tests, so a failing test cannot take the public site down. No workflow deploys the Worker.

</details>

## Project layout, status and next steps

| Path | Contents |
|---|---|
| `apps/api/` | Cloudflare Worker (Hono), D1 schema, unit tests |
| `apps/web/` | Standalone frontend page |
| `e2e/` | Playwright acceptance tests |
| `docs/` | [Data rights note](docs/data-rights.md) and diagrams |
| `fixtures/` | Sample asset list (the Worker has its own list in code) |
| `wrangler.toml` | Root Worker configuration, named `marketmesh-api` with the D1 id |
| `apps/api/wrangler.toml` | Local configuration with an empty D1 id |

Technologies: React (CDN) and Tailwind frontend, Cloudflare Worker (Hono), Cloudflare D1, Binance public REST API.

**Status:** a working demo with unfinished parts.

* `docker-compose.yml`, the Dockerfile and `.env.example` do not match the current code. The Compose web service has no Dockerfile to build from.
* `n8n/market-data-alert.json` is not wired up: its connection names a node that the file does not contain.
* The images in `screenshots/` show an earlier interface.
* A fresh result in the page has no asset name until you reload.

**Sensible next steps:** compute a real input digest, have the Worker import `rules.ts`, validate request fields, store the data provider with each signal, and repair or remove the Docker and n8n files.

## Security and data isolation

* **Anonymous sessions.** The Worker issues an opaque UUID session id, the browser stores it in `localStorage` and sends it as `x-demo-session`. Stored signals and previews are stamped with that id and history reads are filtered by it, so separate browsers do not see each other's records. There is no login: anyone who has your id can read your records.
* **Rate limiting.** 120 requests per minute per session, then `429` with `Retry-After`. The counter lives in each Worker instance and a request without a session id gets a new one, so treat this as a light brake only.
* **Request size ceiling.** A declared body length above 512 KiB is rejected with `413`.
* **CORS allowlist.** Only the published GitHub Pages origin and a few local development origins receive `Access-Control-Allow-Origin`.
* **Input validation is minimal.** An unknown rule returns `400`. Asset ids, signal ids and the evaluation `limit` are not properly validated.
* **No secrets in the frontend.** The published HTML contains no API keys, tokens or credentials.

## Limitations and honest scope

* No live trading, brokerage, order placement or wallet access. Market data is only ever read.
* Fallback candles are synthetic, not real market prices. The candle and evaluate responses label them `demo-fixture` and the page shows a banner. Replay results carry no provider label, and stored history does not keep it.
* When checked on 23 December 2026, Binance answered the hosted Worker with `403`, so the hosted demo was serving synthetic candles.
* XAUUSD and AAPL are demonstration assets. The Binance feed is meant for the crypto symbols.
* No LLM inference is used or claimed. The rules are deterministic.
* See the [data rights note](docs/data-rights.md).

## Test evidence

| Check | Result |
|---|---|
| API typecheck and unit tests (`ci.yml`) | Passing, 6 unit tests (on `rules.ts`, see Signal rules above) |
| GitHub Pages deployment (`pages.yml`) | Passing, publishes the page and checks that the *published* HTML references the Worker |
| Browser acceptance (`e2e.yml`) | Headless Chromium, desktop (1440×900) and mobile (Pixel 7), against the live public URL |
| Screenshots | 10 PNGs (desktop and mobile) uploaded as Actions artifacts, kept for 30 days |
| Session isolation | The test opens a second browser context and expects an empty history |
| Persistence after reload | The test reads the stored history from the deployed Worker |

Recorded browser acceptance run: https://github.com/Bamaboy101/marketmesh-ai/actions/runs/43515482299

All runs, with Playwright reports, screenshots and network and console diagnostics while artifacts are retained:
https://github.com/Bamaboy101/marketmesh-ai/actions

## License

[MIT](LICENSE)
