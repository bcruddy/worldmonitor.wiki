# world monitor — standalone deployment discovery

## tl;dr

everything is optional. you can deploy with zero api keys and get a functional dashboard that degrades gracefully per-feature. the core is a vanilla TS SPA on vercel with 17 sebuf RPC services, 100+ RSS feeds, 50+ data sources, and 35+ map layers. ballpark cost for a full-featured standalone: **$0–50/mo** depending on how much you care about live flight/vessel data.

---

## 1. getting it running

### minimum viable deploy (web)

```bash
git clone <repo>
cd worldmonitor
make install          # buf, sebuf plugins, npm deps, playwright browsers
make generate         # regen proto stubs
cp .env.example .env.local
npm run dev           # full variant on :3000
```

that's it. no keys needed for dev. most panels will populate from free public APIs (USGS earthquakes, GDELT, arXiv, hacker news, coingecko, yahoo finance, open-meteo, UNHCR, etc).

### production deploy (vercel)

1. create vercel project, link repo
2. set `VITE_VARIANT=full` (or `tech`/`finance`)
3. add api keys as env vars (all optional — see vendor catalog below)
4. for three variants, create three vercel projects pointing at the same repo with different `VITE_VARIANT` values
5. push to main → auto-builds

### optional: upstash redis (recommended for prod)

set `UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN`. deduplicates AI calls, caches risk scores, stores baseline snapshots. without it each request hits upstream APIs independently (higher latency, higher cost on metered APIs).

### optional: railway relay (for live AIS/OpenSky)

opensky and aisstream block cloud IPs (vercel, aws, etc). you need a relay server on a residential-ish IP provider like railway:

- deploy `scripts/ais-relay.cjs` to railway
- set `WS_RELAY_URL` (server-side) and `VITE_WS_RELAY_URL` (client-side)
- set `AISSTREAM_API_KEY`, `OPENSKY_CLIENT_ID`, `OPENSKY_CLIENT_SECRET` on the relay

without this: no live vessel tracking, reduced military flight data. everything else works.

### desktop (tauri v2)

same SPA wrapped in tauri webview. node.js sidecar runs all 17 handlers locally — zero cloud dependency. bundled node.js runtime (v22.14.0) per platform.

```bash
npm run desktop:dev          # dev with hot reload
npm run desktop:build:full   # package (dmg/msi/appimage)
```

desktop stores api keys in OS keychain (macOS Keychain, Windows Credential Manager) — never plaintext on disk.

---

## 2. ballpark costs

| tier | what you get | monthly cost |
|------|-------------|-------------|
| **free** | all public APIs, 100+ RSS feeds, earthquakes, climate, displacement, prediction markets, research, news aggregation, crypto, basic stocks (yahoo), fire detection (public VIIRS) | **$0** (vercel hobby) |
| **basic** | above + AI summaries (groq), macro indicators (FRED), energy data (EIA), stock quotes (finnhub) | **$0** (all free tiers) |
| **full-featured** | above + conflict/protest data (ACLED), cyber threat intel, military flights, vessel tracking, internet outages | **$0–20** (relay hosting on railway ~$5-10, most APIs free tier) |
| **production** | above + upstash redis, sentry, posthog, higher rate limits | **$20–50** |

the heavy hitters cost-wise are:
- **vercel**: hobby tier is free, pro is $20/mo (needed for teams/custom domains beyond one)
- **railway relay**: ~$5-10/mo for a small instance
- **upstash redis**: free tier (10k commands/day), pay-as-you-go after (~$0.20/100k commands)
- **groq**: 14.4k req/day free, then $0.05–0.10/1M tokens
- everything else has generous free tiers

**compute is negligible** — it's all edge functions and static assets. no databases besides optional redis cache and optional convex for email registration.

---

## 3. data source catalog

### 3.1 seismology
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| USGS earthquake feed | `earthquake.usgs.gov/earthquakes/feed/v1.0/summary/4.5_day.geojson` | none | free | M4.5+ events, last 24h, GeoJSON. cached 5min in redis |

### 3.2 climate
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| Open-Meteo archive | `archive-api.open-meteo.com/v1/archive` | none | free | 15 monitored zones, 30-day rolling baseline comparison. copernicus ERA5 data |

### 3.3 conflict
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| ACLED | `acleddata.com/api/acled/read` | bearer token (`ACLED_ACCESS_TOKEN`) | free for researchers | battles, explosions, violence against civilians. 30-day lookback |
| UCDP GED | `ucdpapi.pcr.uu.se/api/gedevents/{version}` | none | free | paginated (12 pages backward), cached 6h full / 10m partial |
| HAPI/HDX | via conflict handler | none | free | humanitarian conflict counts |

### 3.4 cyber
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| Feodo Tracker | `feodotracker.abuse.ch/downloads/ipblocklist.json` | none | free | C2 server IPs, always available |
| URLhaus | `urlhaus-api.abuse.ch/v1/urls/recent/limit/{limit}/` | optional (`URLHAUS_AUTH_KEY`) | free/commercial | malicious URLs. commercial auth for full access |
| C2IntelFeeds | `raw.githubusercontent.com/drb-ra/C2IntelFeeds/master/feeds/IPC2s-30day.csv` | none | free | github-hosted CSV, 30-day C2 IP feed |
| AlienVault OTX | `otx.alienvault.com/api/v1/indicators/export` | optional (`OTX_API_KEY`) | free tier | IPv4 threat indicators, time-windowed |
| AbuseIPDB | `api.abuseipdb.com/api/v2/blacklist` | optional (`ABUSEIPDB_API_KEY`) | free tier | IP reputation blacklist |

**enrichment**: geoIP hydration with in-memory cache (24h TTL), bounded concurrency (16), max 250 unresolved IPs.

### 3.5 displacement
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| UNHCR population | `api.unhcr.org/population/v1/population/` | none | free | refugees, asylum seekers, IDPs, stateless. paginated (10k/page, 25-page guard). computes origin→asylum flow corridors |

### 3.6 economic
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| FRED | `api.stlouisfed.org/fred/series/observations` | `FRED_API_KEY` | free | fed funds rate, unemployment, inflation, yields. parallel fetch for series + metadata |
| EIA | `api.eia.gov/v2/petroleum/pri/spt/data/` | `EIA_API_KEY` | free | WTI/Brent crude, US production, inventory. 2 most recent periods |

### 3.7 market
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| Finnhub | `finnhub.io/api/v1/quote` | `FINNHUB_API_KEY` | free tier | stock quotes (price, % change). cached 2min |
| Yahoo Finance | `query1.finance.yahoo.com/v8/finance/chart/` | none | free (rate-limited) | indices (S&P, DJIA, NASDAQ, VIX), commodity futures (gold, oil, natgas, silver, copper). staggered requests to avoid 429s |
| CoinGecko | `api.coingecko.com/api/v3/coins/markets` | none | free | BTC, ETH, SOL, XRP prices + 7-day sparklines |

### 3.8 aviation
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| FAA aviation delays | `aviation.faa.gov/` | none | free | XML feed, airport delay/closure status |

### 3.9 military
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| OpenSky Network | `opensky-network.org/api/states/all` | optional OAuth2 (`OPENSKY_CLIENT_ID` + `SECRET`) | free (rate-limited) | ADS-B aircraft tracking. military callsign + ICAO hex filtering. falls back to relay if configured |
| Wingbits | via handler | `WINGBITS_API_KEY` | commercial | aircraft enrichment (operator, type, registration). without it: heuristic-only classification |

### 3.10 maritime
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| AISStream | `stream.aisstream.io` (WebSocket) | `AISSTREAM_API_KEY` | free tier (limited) | live vessel positions. requires relay for web deploy. terrestrial AIS = strong atlantic/european coverage, weak asia-pacific |
| NGA maritime warnings | `msi.nga.mil/api/publications/broadcast-warn` | none | free | NAVAREA warnings, navigational hazards. cached 3min |

### 3.11 infrastructure
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| NGA maritime warnings | same as above | none | free | submarine cable fault/repair detection via text analysis of warning messages. 16 cables with ~40 landing coordinates |
| Cloudflare Radar | via handler | `CLOUDFLARE_API_TOKEN` | free with account | internet outage detection |

### 3.12 intelligence
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| ACLED (risk scores) | same endpoint as conflict | `ACLED_ACCESS_TOKEN` | free for researchers | protests + riots (7-day), dynamic risk scoring. cached 10min, stale fallback 1h |
| GDELT | `api.gdeltproject.org/api/v2/doc/doc` | none | free | article search, 72h default timespan. max 20 results |

### 3.13 unrest
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| ACLED (unrest) | same endpoint | `ACLED_ACCESS_TOKEN` | free for researchers | protests, configurable 30-day window. deduped + severity-classified |
| GDELT Geo | same endpoint, geojson mode | none | free | protest keyword search, 7-day window, 250 max records. count-based noise filtering (≥5 reports) |

### 3.14 wildfire
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| NASA FIRMS | `firms.modaps.eosdis.nasa.gov/api/area/csv/{apiKey}/{source}/{bbox}/1` | `NASA_FIRMS_API_KEY` | free (registration) | VIIRS_SNPP_NRT satellite fire detections. 9 monitored regions fetched in parallel. brightness + FRP + confidence |

### 3.15 prediction
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| Polymarket (Gamma API) | `gamma-api.polymarket.com/events` | none | free | prediction market events. cloudflare JA3 blocks server-side TLS — expected failure pattern, returns [] gracefully |

### 3.16 research
| source | endpoint | auth | cost | notes |
|--------|----------|------|------|-------|
| arXiv | `export.arxiv.org/api/query` | none | free | Atom XML. cs.AI, cs.LG, etc. paper metadata |
| GitHub Trending | `api.gitterapp.com/repositories` | none | free | trending repos by language (daily/weekly/monthly) |
| Hacker News | `hacker-news.firebaseio.com/v0/{feedType}stories.json` | none | free | top/new/best/ask/show/job. 2-step fetch (IDs then items), bounded concurrency (10) |

### 3.17 news
| source | transport | notes |
|--------|-----------|-------|
| 100+ RSS feeds | vercel proxy (`/api/rss-proxy?url=`) or railway relay | see category breakdown below |
| AI summarization | groq → openrouter → ollama → browser T5 | 4-tier fallback chain |

**RSS feed categories** (~100+ feeds):
- **geopolitics**: BBC, NPR, Guardian, Reuters, AP, France 24, EuroNews, Le Monde
- **middle east**: BBC ME, Al Jazeera, Guardian ME, BBC Persian, Iran International
- **tech**: Hacker News, Ars Technica, The Verge, MIT Tech Review
- **AI**: AI News, VentureBeat AI, The Verge AI, arXiv AI
- **finance**: CNBC, MarketWatch, Yahoo Finance, Financial Times, Reuters Business
- **government**: White House, State Dept, Pentagon, Treasury, DOJ, DHS, CDC, FEMA, Fed, SEC, UN News, CISA
- **think tanks**: Foreign Policy, Atlantic Council, Foreign Affairs, CSIS, RAND, Brookings, Carnegie, War on the Rocks, AEI, Responsible Statecraft, RUSI, FPRI, Jamestown
- **crisis**: CrisisWatch, IAEA, WHO, UNHCR
- **regional**: Xinhua, TASS, Kyiv Independent, Moscow Times
- **africa/latam/asia**: BBC Africa, Jeune Afrique, Africanews, BBC LatAm

---

## 4. vendor & api key catalog

### free, no auth required

these just work out of the box:

| vendor | provides | used by |
|--------|----------|---------|
| USGS | earthquake data | seismology |
| Open-Meteo | climate/weather archives | climate |
| UCDP | conflict event data | conflict |
| UNHCR | refugee/displacement stats | displacement |
| GDELT | news article geolocation | intelligence, unrest |
| CoinGecko | crypto prices | market |
| Yahoo Finance | indices, commodity futures | market |
| Polymarket (Gamma) | prediction markets | prediction |
| arXiv | academic papers | research |
| GitHub Trending | trending repos | research |
| Hacker News | tech news | research |
| FAA | aviation delays | aviation |
| NGA MSI | maritime warnings | maritime, infrastructure |
| Feodo Tracker | C2 server IPs | cyber |
| C2IntelFeeds | C2 IP feed (github CSV) | cyber |

### free tier, key required

| vendor | env var | registration | provides |
|--------|---------|-------------|----------|
| **Groq** | `GROQ_API_KEY` | [console.groq.com](https://console.groq.com/) | AI summarization (14.4k req/day free) |
| **OpenRouter** | `OPENROUTER_API_KEY` | [openrouter.ai](https://openrouter.ai/) | LLM fallback (50 req/day free) |
| **FRED** | `FRED_API_KEY` | [fred.stlouisfed.org](https://fred.stlouisfed.org/docs/api/api_key.html) | macro indicators (public API, free) |
| **EIA** | `EIA_API_KEY` | [eia.gov/opendata](https://www.eia.gov/opendata/) | oil/energy data (public API, free) |
| **Finnhub** | `FINNHUB_API_KEY` | [finnhub.io](https://finnhub.io/) | stock quotes (free tier) |
| **ACLED** | `ACLED_ACCESS_TOKEN` | [acleddata.com](https://acleddata.com/) | conflict/protest events (free for researchers) |
| **NASA FIRMS** | `NASA_FIRMS_API_KEY` | [firms.modaps.eosdis.nasa.gov](https://firms.modaps.eosdis.nasa.gov/) | satellite fire detection (free) |
| **AlienVault OTX** | `OTX_API_KEY` | [otx.alienvault.com](https://otx.alienvault.com/) | threat intel indicators (free tier) |
| **AbuseIPDB** | `ABUSEIPDB_API_KEY` | [abuseipdb.com](https://www.abuseipdb.com/) | IP reputation (free tier) |
| **OpenSky** | `OPENSKY_CLIENT_ID` + `_SECRET` | [opensky-network.org](https://opensky-network.org/) | aircraft tracking (free, rate-limited) |
| **AISStream** | `AISSTREAM_API_KEY` | [aisstream.io](https://aisstream.io/) | vessel tracking (free tier, limited) |
| **Cloudflare** | `CLOUDFLARE_API_TOKEN` | [dash.cloudflare.com](https://dash.cloudflare.com/) | internet outage detection (free with account + Radar access) |
| **Sentry** | `VITE_SENTRY_DSN` | [sentry.io](https://sentry.io/) | error tracking (free tier) |
| **PostHog** | `VITE_POSTHOG_KEY` | [posthog.com](https://posthog.com/) | product analytics (free tier) |

### paid / commercial

| vendor | env var | what it does | when you need it |
|--------|---------|-------------|-----------------|
| **Wingbits** | `WINGBITS_API_KEY` | aircraft metadata enrichment (operator, type) | only if you want rich military flight labels vs heuristic-only |
| **URLhaus** | `URLHAUS_AUTH_KEY` | malicious URL feed (full access) | only for expanded cyber threat layer |
| **Upstash Redis** | `UPSTASH_REDIS_REST_URL` + `_TOKEN` | cross-user cache | recommended for prod (free tier: 10k cmds/day) |
| **Convex** | `CONVEX_URL` | email registration DB | only for desktop cloud fallback registration |

### self-hosted (no cost)

| vendor | env var | notes |
|--------|---------|-------|
| **Ollama** | `OLLAMA_API_URL` + `OLLAMA_MODEL` | local LLM inference. desktop-first. default model: llama3.1:8b |

---

## 5. ingestion patterns

the codebase uses a few consistent patterns across all 17 domain handlers:

| pattern | how it works | examples |
|---------|-------------|----------|
| **on-demand fetch** | user request → HTTP GET → parse → return | FRED, GDELT, arXiv, USGS, HN |
| **redis + in-memory cache** | redis primary, in-memory fallback. TTLs vary (3min–6h) | conflict (6h/10m), earthquakes (5min), cable health (3min), risk scores (10min) |
| **parallel bounded fetch** | Promise.allSettled with concurrency limits | FIRMS (9 regions), cyber geoIP (16 concurrency), climate (15 zones) |
| **websocket relay** | live streaming via internal relay (railway/sidecar) | AIS vessels, OpenSky flights |
| **paginated crawl** | multi-page iteration with safety guards | UNHCR (25-page guard), UCDP (12 pages backward) |
| **graceful degradation** | API unavailable → return empty array/object, no throw | universal across all handlers |
| **stale-while-revalidate** | serve cached data while fetching fresh in background | yahoo finance (429 protection), risk scores |
| **dedup + enrichment** | merge multiple sources, remove duplicates, add coordinates | cyber threats (5 sources → unified), unrest (ACLED + GDELT) |

all upstream calls have abort signals (6–20s timeout range). coordinate validation on all geo data (lat -90..90, lon -180..180).

---

## 6. feature degradation matrix

what happens when keys are missing:

| feature | without key | impact |
|---------|------------|--------|
| AI summaries | browser-side T5 via transformers.js | slower, lower quality, but functional |
| stock quotes | yahoo finance RSS fallback | reduced real-time updates |
| macro indicators | economic panel shows "not configured" | cosmetic |
| oil/energy data | energy cards disabled | cosmetic |
| conflict/protest data | overlays hidden on map | map continues with other layers |
| military flights | heuristic classification only | flights visible but no metadata |
| vessel tracking | AIS layer disabled entirely | maritime shows only static port data + NGA warnings |
| cyber threats | shows only feodo + C2IntelFeeds (public) | reduced IOC coverage |
| internet outages | infrastructure layer continues without outage data | other infra signals still work |
| fire detection | public VIIRS fallback (reduced frequency) | still functional |
| prediction markets | often blocked by cloudflare anyway | returns [] gracefully |

**nothing is a hard dependency.** the dashboard runs — just with progressively fewer features as you remove keys.

---

## 7. architecture notes

- **no UI framework**: all DOM is manual (`appendChild`, `innerHTML`). ~50 Panel subclasses
- **sebuf proto-first**: 17 typed RPC services. proto → `make generate` → TS stubs. same handlers run on vercel edge AND tauri sidecar
- **variant system**: `VITE_VARIANT` controls panels, feeds, map layers at build time. three SPAs from one codebase
- **AI fallback chain**: ollama (local) → groq → openrouter → browser T5 (transformers.js)
- **web workers**: `analysis.worker.ts` (anomaly detection, convergence scoring), `ml.worker.ts` (news clustering, entity extraction)
- **PWA**: service worker with offline map tile caching (workbox + vite-plugin-pwa)
- **i18n**: 14 language bundles, lazy-loaded (i18next)
- **state**: no redux/zustand. state lives on App class instance + localStorage. map state encoded in URL query params

---

## 8. complete env var reference

```bash
# === AI / LLM ===
GROQ_API_KEY=                        # primary LLM (14.4k req/day free)
OPENROUTER_API_KEY=                  # secondary LLM fallback (50 req/day free)
OLLAMA_API_URL=                      # local LLM endpoint (desktop)
OLLAMA_MODEL=                        # ollama model name (default: llama3.1:8b)

# === market data ===
FINNHUB_API_KEY=                     # stock quotes
FRED_API_KEY=                        # federal reserve economic data
EIA_API_KEY=                         # US energy information

# === threat intel ===
URLHAUS_AUTH_KEY=                     # abuse.ch URLhaus (commercial)
OTX_API_KEY=                         # alienvault OTX
ABUSEIPDB_API_KEY=                   # IP reputation
CLOUDFLARE_API_TOKEN=                # radar internet outages

# === geopolitical ===
ACLED_ACCESS_TOKEN=                  # conflict & protest data

# === aviation / maritime ===
WINGBITS_API_KEY=                    # aircraft enrichment (commercial)
OPENSKY_CLIENT_ID=                   # opensky OAuth2
OPENSKY_CLIENT_SECRET=               # opensky OAuth2
AISSTREAM_API_KEY=                   # vessel tracking

# === fire detection ===
NASA_FIRMS_API_KEY=                  # NASA FIRMS satellite data

# === caching ===
UPSTASH_REDIS_REST_URL=              # redis cache (recommended for prod)
UPSTASH_REDIS_REST_TOKEN=            # redis auth

# === relay ===
WS_RELAY_URL=                        # server-side relay (railway)
VITE_WS_RELAY_URL=                   # client-side websocket relay

# === infra / analytics ===
VITE_SENTRY_DSN=                     # error tracking
VITE_POSTHOG_KEY=                    # product analytics
VITE_POSTHOG_HOST=                   # posthog instance (default: us.i.posthog.com)

# === desktop ===
CONVEX_URL=                          # email registration DB
WORLDMONITOR_VALID_KEYS=             # desktop cloud fallback API keys (comma-separated)

# === build ===
VITE_VARIANT=full                    # full | tech | finance
VITE_MAP_INTERACTION_MODE=3d         # 3d | flat
VITE_ENABLE_AIS=true                 # toggle AIS layer
VITE_ENABLE_CYBER_LAYER=true         # toggle cyber layer
VITE_DESKTOP_RUNTIME=                # set to 1 for tauri builds
```
