<div align="center">

<img src="./assets/zahavania.png" alt="Zahavan'ia logo" width="200" />

<br />

# Zahavan'ia

### From a rumour you received to a story you can stand behind.

**A journalistic investigation assistant for Madagascar — in Malagasy, French and English.**

<br />

[![Next.js](https://img.shields.io/badge/Next.js-16-15130f?style=flat-square&logo=nextdotjs&logoColor=white&labelColor=15130f)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-996e52?style=flat-square&logo=react&logoColor=white&labelColor=15130f)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-996e52?style=flat-square&logo=typescript&logoColor=white&labelColor=15130f)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-996e52?style=flat-square&logo=tailwindcss&logoColor=white&labelColor=15130f)](https://tailwindcss.com)
[![Supabase](https://img.shields.io/badge/Supabase-RLS-996e52?style=flat-square&logo=supabase&logoColor=white&labelColor=15130f)](https://supabase.com)
[![Node](https://img.shields.io/badge/Node-24_LTS-996e52?style=flat-square&logo=nodedotjs&logoColor=white&labelColor=15130f)](https://nodejs.org)
<br />
[![Languages](https://img.shields.io/badge/i18n-mg_·_fr_·_en-e2c3a8?style=flat-square&labelColor=15130f)](#three-languages)
[![Verdicts](https://img.shields.io/badge/true%2Ffalse_verdicts-never-e2c3a8?style=flat-square&labelColor=15130f)](#the-rules-we-never-break)
[![Invented sources](https://img.shields.io/badge/invented_sources-0-e2c3a8?style=flat-square&labelColor=15130f)](#the-rules-we-never-break)
[![PWA](https://img.shields.io/badge/PWA-installable-e2c3a8?style=flat-square&labelColor=15130f)](#architecture)
[![CI](https://img.shields.io/badge/CI-lint_·_types_·_tests_·_build-e2c3a8?style=flat-square&logo=githubactions&logoColor=white&labelColor=15130f)](.github/workflows/ci.yml)

<br />

```bash
git clone https://github.com/orbyte-1024/checkeko.git zahavania && cd zahavania
npm ci && cp .env.example .env.local && npm run dev
```

</div>

---

<div align="center">

## *"You look — the AI looks with you."*

</div>

*Zahavan'ia* is how the southern dialect of Madagascar says **"you look"**: paying attention to
something, looking at it together. That is exactly the deal here. The journalist stays in charge;
the AI helps them see further and faster, and it **always shows its evidence**.

A message lands on WhatsApp. A screenshot goes viral on Facebook. A number gets quoted on the radio.
Zahavan'ia takes that raw input and walks it through a real newsroom process:

<div align="center">

```
  Monitor  ──►  Verify  ──►  Contextualise  ──►  Contact an expert  ──►  Find an angle
  RSS feeds     text, link,   dated World Bank    consenting people,     based only on
  & signals     image, video  indicators          by field & region      confirmed claims
```

**This is not a chatbot.** It is a pipeline that ends with a decision made by a person.

</div>

---

<div align="center">

## The rules we never break

</div>

<table align="center">
  <tr>
    <td align="center" width="33%">
      <b>No "true / false"</b><br />
      <sub>Only <code>confirmed</code>, <code>contradicted</code>, <code>insufficient</code> and <code>needs_verification</code>.</sub>
    </td>
    <td align="center" width="33%">
      <b>A score computed by code</b><br />
      <sub>The 0–100 confidence index comes from <code>lib/score.ts</code>, never from the model. Every point is explained. It is indicative, not a probability.</sub>
    </td>
    <td align="center" width="33%">
      <b>Sources or nothing</b><br />
      <sub>Each conclusion links to clickable sources (title, domain, date, URL). No usable source means <code>insufficient</code>.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>The AI invents nothing</b><br />
      <sub>No made-up source, URL, quote, figure or name. Any URL that the web search did not return is removed by the code.</sub>
    </td>
    <td align="center">
      <b>Images are clues, not proof</b><br />
      <sub>"No anomaly found" does not mean "authentic". The default conclusion is <i>inconclusive</i>.</sub>
    </td>
    <td align="center">
      <b>The journalist decides</b><br />
      <sub>Every report ends with <b>Validate / Enrich / Reject</b>. Limits, contradictions and next checks are always shown.</sub>
    </td>
  </tr>
</table>

---

<div align="center">

## What's inside

</div>

<table align="center">
  <tr>
    <td align="center" width="25%">
      <b>Verify</b><br />
      <sub>Splits a text or link into separate claims, checks each one against a web search and returns a status, an explained score and sources.</sub>
    </td>
    <td align="center" width="25%">
      <b>Image &amp; video</b><br />
      <sub>EXIF metadata, visual clues, an AI-generation indicator and reverse-search links. For video, 6 key frames are extracted <i>in the browser</i>.</sub>
    </td>
    <td align="center" width="25%">
      <b>National monitoring</b><br />
      <sub>Follows public RSS feeds, groups articles into topics by region, district and theme, and raises editorial signals.</sub>
    </td>
    <td align="center" width="25%">
      <b>Translate</b><br />
      <sub>Malagasy ⇄ French ⇄ English with automatic checks: output language, unchanged output, sentence splitting.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>Experts</b><br />
      <sub>A directory of <i>consenting</i> people, filtered by field, region and language. Demo entries are marked as fictional.</sub>
    </td>
    <td align="center">
      <b>Stats</b><br />
      <sub>World Bank indicators for Madagascar, each one with its source, reference period and update date.</sub>
    </td>
    <td align="center">
      <b>Angles</b><br />
      <sub>Story angles built <i>only</i> from confirmed claims. It suggests <i>profiles</i> to interview, never names.</sub>
    </td>
    <td align="center">
      <b>My dossiers</b><br />
      <sub>Reports are saved in <code>localStorage</code>. Nothing leaves the device.</sub>
    </td>
  </tr>
</table>

---

<div align="center">

## Why it exists

</div>

<table align="center">
  <tr>
    <th align="center">Without Zahavan'ia</th>
    <th align="center">With Zahavan'ia</th>
  </tr>
  <tr><td>A forwarded message is shared or dropped on gut feeling</td><td>Each claim gets a status, an explained score and dated sources</td></tr>
  <tr><td>"The AI says it's true"</td><td>The AI never says it: the code scores what the sources show</td></tr>
  <tr><td>A doctored photo looks "fine"</td><td>Metadata, clues and reverse search, with <i>inconclusive</i> as the default</td></tr>
  <tr><td>Hours spent looking for someone who knows the subject</td><td>A filtered directory of people who agreed to be contacted</td></tr>
  <tr><td>Figures quoted without a year or a source</td><td>Indicators with their source, reference period and update date</td></tr>
  <tr><td>Tools that only speak English</td><td>An interface in Malagasy first, then French and English</td></tr>
</table>

---

## How a verification works

```
 text / link ──► safe-fetch (SSRF-guarded) ──► claims extracted
                                                    │
                       web search (OpenRouter plugin, or Ollama search API)
                                                    │
                    model reads ONLY the search results ──► JSON validated by zod
                                                    │
                  sources the search never returned ──► removed by the code
                                                    │
         lib/score.ts: source type · stance · distinct domains · date · contradictions
                                                    │
             report: status + 0–100 index + breakdown + limits ──► Validate / Enrich / Reject
```

The score is not a count of sources. It looks at **what kind** of sources agree
(official > independent > other), counts each domain once, adds bonuses for 2 or 3 distinct domains
and recent dates, and removes points for opposing sources, old data and contradictions.
A claim without sources is capped at **25**. A claim that `needs_verification` is capped at **70**.

---

## Resilient AI, on a hackathon budget

All model calls go through **one** file, `lib/ai/client.ts`. `LLM_API_KEY` accepts several keys
separated by commas, and the provider is recognised from the key:

<table align="center">
  <tr>
    <td align="center" width="20%"><img src="https://cdn.simpleicons.org/openrouter/996e52" width="26" height="26" alt="OpenRouter" /><br /><b>OpenRouter</b><br /><sub>web plugin + reasoning</sub></td>
    <td align="center" width="20%"><b>Groq</b><br /><sub>fast text models</sub></td>
    <td align="center" width="20%"><img src="https://cdn.simpleicons.org/ollama/996e52" width="26" height="26" alt="Ollama" /><br /><b>Ollama Cloud</b><br /><sub>text, vision, web search</sub></td>
    <td align="center" width="20%"><b>OpenCode Zen</b><br /><sub>text + vision</sub></td>
    <td align="center" width="20%"><img src="https://cdn.simpleicons.org/cloudflare/996e52" width="26" height="26" alt="Cloudflare" /><br /><b>Cloudflare</b><br /><sub>Workers AI</sub></td>
  </tr>
</table>

| Layer | What it handles |
| --- | --- |
| **Per-task models** | `AI_MODEL_VERIFY`, `_TRANSLATE`, `_VISION`, `_EXPERTS`, `_ANGLES`, `_MONITOR`, each falling back to `AI_MODEL` |
| **Retry + fallbacks** | One retry on invalid JSON, then `AI_FALLBACK_MODELS`, then `AI_FALLBACK_MODEL`, in order |
| **Rotation** | A model that fails (429, 5xx, timeout, bad output) is set aside for a few minutes |
| **Prompt isolation** | User content is wrapped in tags, the tags are neutralised, and orders inside it are ignored |
| **Honest failure** | When every model fails, the user gets a clear error, never a fake answer |
| **Quotas** | Per-user cache, IP + user + daily limits, shared through Supabase with `RATE_LIMIT_STORE=supabase` |

Full details are in [`README_AI.md`](README_AI.md).

---

## Getting started

### Prerequisites

- **Node.js 24** (see `.nvmrc`) and npm, **or** Docker with Compose v2
- At least one key in `LLM_API_KEY` (not needed in local mock mode)
- Optional: a Supabase project (anonymous auth + experts directory) and Sightengine keys (AI image detection)

### Option 1: Node

```bash
git clone https://github.com/orbyte-1024/checkeko.git zahavania
cd zahavania
npm ci
cp .env.example .env.local     # then fill in your keys
npm run dev                    # → http://localhost:3000
```

> [!TIP]
> Set `USE_MOCK=true` in `.env.local` to run **without any API key** while developing.
> Mock outputs carry `mock: true` and a **"Demonstration"** badge. Mock mode is **ignored in production**:
> `npm run build && npm start` always calls the real models.

### Option 2: Docker

```bash
cp .env.example .env.local     # secrets are read at runtime, never baked into the image
docker compose up --build      # app + PostgreSQL 17 → http://localhost:3000
```

The multi-stage `Dockerfile` builds a small Node 24 Alpine image (standalone output, non-root user,
port 3000). The `db` service is reachable at `db:5432` inside the Compose network and is not exposed on
the host unless you uncomment its `ports` block.

```bash
docker compose logs -f app     # follow the app logs
docker compose down -v         # stop and wipe the database volume
```

---

## Configuration

Secrets live in `.env.local`, which git ignores. `.env.example` lists every variable with no real values.

| Variable | Purpose |
| --- | --- |
| `LLM_API_KEY` | Comma-separated provider keys. **Server-only.** |
| `LLM_BASE_URL` | OpenRouter endpoint (`https://openrouter.ai/api/v1`) |
| `AI_MODEL`, `AI_MODEL_<TASK>` | Default model and per-task overrides |
| `AI_FALLBACK_MODELS`, `AI_FALLBACK_MODEL` | Fallback models, tried in order |
| `GROQ_MODEL`, `OLLAMA_MODEL`, `OLLAMA_MODEL_VISION`, `CLOUDFLARE_ACCOUNT_ID` | Provider-specific settings |
| `USE_MOCK` | `true` = demo outputs (development only) |
| `AI_DAILY_LIMIT_PER_USER`, `AI_CACHE_TTL_SECONDS` | Daily quota and per-user cache |
| `MONITOR_DAILY_LIMIT_PER_USER`, `MONITOR_FEED_CACHE_SECONDS` | Monitoring quota and feed cache |
| `URL_FETCH_TIMEOUT_MS` | Time limit for fetching a submitted URL |
| `SIGHTENGINE_API_USER`, `SIGHTENGINE_API_SECRET` | AI-generated image detection. **Server-only.** |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase project (the anon key is public by design) |
| `SUPABASE_SERVICE_ROLE_KEY` | **Server-only**, never prefixed `NEXT_PUBLIC_` |
| `RATE_LIMIT_STORE` | `supabase` (shared) or empty (in memory) |
| `DEMO_FALLBACK`, `DEMO_RECORD` | Replay recorded results if the network fails during a live demo |

---

## Security

- **No key on the client.** Every secret stays on the server.
- **Every AI route** checks a Supabase session (anonymous is accepted), IP + user + daily limits, body size,
  and validates input and output with strict `zod` schemas.
- **Submitted URLs** go only through `lib/security/safe-fetch.ts`: http/https, public IPs, standard ports,
  3 re-checked redirects, 2 MB maximum, timeout.
- **Uploaded images** are re-encoded with `sharp` and stripped of metadata before any external call.
- **No content logging.** Logs never contain what a journalist submitted. Client errors are generic.

---

## Three languages

The interface defaults to **Malagasy** (`mg`), with French (`fr`) and English (`en`). The language is stored
in the `NEXT_LOCALE` cookie and served by `next-intl`. Every string lives in `messages/{mg,fr,en}.json`.
Dates and numbers follow the current locale.

> [!NOTE]
> Models handle Malagasy less well than French or English. We only claim what we have tested:
> see [`docs/malagasy-tests.md`](docs/malagasy-tests.md).

---

## Tests &amp; quality

```bash
npm run lint           # ESLint
npm test               # Vitest (tests/api) then node --test (tests/*.test.mjs)
npm run check:real     # end-to-end check against real providers (reads .env.local)
npm run stats:update   # refresh data/stats.json from the World Bank API
```

GitHub Actions runs **route typegen, typecheck, lint, tests and build** on every push and pull request.
The tests also check WCAG AA contrast for both themes (`tests/theme.test.mjs`) and that `LICENSES.md`
lists every dependency.

---

## Architecture

```
app/
  page.tsx                          immersive landing (3D + scrubbed scenes)
  app/{verify,image,monitor,translate,experts,stats,angles,files}/
  api/verify/{text,image,video}/    AI routes: the backend lives here
  api/monitor/, api/translate/, api/sources/suggest/, api/editorial/angles/
components/
  landing/                          scenes, DispatchCloud (three.js)
  workspace/                        application screens
lib/
  ai/                               client.ts (the only model entry point), prompts/, schemas, providers, rotation
  monitor/                          feeds, clustering, districts, alerts, trends
  security/                         auth, rate limits, safe-fetch, request guards
  score.ts                          confidence index computed by code
  sightengine.ts, ai-detection.ts   AI image indicator
data/                               stats.json, monitor sources, image credits
messages/{mg,fr,en}.json            translations
supabase/                           migrations + seed
tests/                              vitest + node --test
```

---

<div align="center">

## Built with

<img src="https://cdn.simpleicons.org/nextdotjs/996e52" width="28" height="28" alt="Next.js" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/react/996e52" width="28" height="28" alt="React" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/typescript/996e52" width="28" height="28" alt="TypeScript" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/tailwindcss/996e52" width="28" height="28" alt="Tailwind CSS" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/supabase/996e52" width="28" height="28" alt="Supabase" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/threedotjs/996e52" width="28" height="28" alt="three.js" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/greensock/996e52" width="28" height="28" alt="GSAP" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/zod/996e52" width="28" height="28" alt="Zod" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/vitest/996e52" width="28" height="28" alt="Vitest" />&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/docker/996e52" width="28" height="28" alt="Docker" />

<sub>next-intl · openai SDK · sharp · exifr · lenis · motion · Sightengine · World Bank API</sub>

</div>

---

## Documentation

| Document | Content |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Product and technical rules of the project |
| [`README_AI.md`](README_AI.md) | AI configuration: providers, models, rotation, web search |
| [`docs/api.md`](docs/api.md) | API route reference |
| [`docs/demo.md`](docs/demo.md) | Demo scenario |
| [`docs/deploy-vercel.md`](docs/deploy-vercel.md) | Deploying to Vercel |
| [`docs/experts-import.md`](docs/experts-import.md) | Importing the experts directory |
| [`docs/reverse-search.md`](docs/reverse-search.md) | Reverse image search |
| [`docs/malagasy-tests.md`](docs/malagasy-tests.md) | Malagasy language tests |
| [`LICENSES.md`](LICENSES.md) | Licenses of every dependency |

Landing photos are real photographs of Madagascar from Wikimedia Commons, credited in
[`data/image-credits.json`](data/image-credits.json) and on the `/credits` page. No image on the site is AI-generated.

---

<div align="center">

<img src="./assets/zahavania.png" alt="" width="64" />

**Zahavan'ia**

<sub>Built in 48 hours in Madagascar, for the journalists who check before they share.</sub>

<sub>*You look — the AI looks with you.*</sub>

</div>
