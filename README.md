<h1 align="center">Matera da Vivere</h1>

<p align="center">
  <img src="https://img.shields.io/badge/status-in_production-2E7D32?style=flat-square" alt="Status: in production">
  <img src="https://img.shields.io/badge/source-private-555555?style=flat-square&logo=github&logoColor=white" alt="Source: private">
  <img src="https://img.shields.io/badge/React-18-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/Mapbox_GL-000000?style=flat-square&logo=mapbox&logoColor=white" alt="Mapbox GL">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
  <img src="https://img.shields.io/badge/tests-224_passing-2E7D32?style=flat-square" alt="224 tests passing">
</p>

<p align="center">
  <b>Trip planner for Matera</b> · Six questions in, a realistic day-by-day itinerary out, built on the city's real walking network
</p>

<p align="center">
  <a href="https://materadavivere.vercel.app"><img src="https://img.shields.io/badge/%E2%96%B6%20Live%20site-materadavivere.vercel.app-C9A227?style=for-the-badge" alt="Open the live site"></a>
  <a href="#architecture"><img src="https://img.shields.io/badge/%E2%9A%99%20Architecture-How%20it's%20built-2B2D42?style=for-the-badge" alt="Architecture"></a>
</p>

<p align="center">
  <a href="https://materadavivere.vercel.app"><img src="docs/images/hero.webp" alt="Matera da Vivere home page" width="900"></a>
</p>

**Matera da Vivere** helps visitors plan a trip to Matera, the city of the Sassi in southern Italy, and is themed around the Festa della Bruna, the city's festival on 2 July. A character called the Knight of the Bruna asks six questions: who is travelling, the dates, whether they have a car, the pace, the budget and the kind of trip. A planning engine then builds a full itinerary, with times, walking minutes, meals and prices, shown as a timeline and on a satellite map. The same planner also works inside WhatsApp.

> **About this repository.** The source code is in a private repository: I built the product on my own between March and November 2026 (62 commits, about 40,000 lines of code). This page explains what it does and how it is built. I'm happy to walk through the code in an interview.

## Screens

<p align="center">
  <img src="docs/images/screens.webp" alt="Quiz with date picker, itinerary map, day timeline and the 3D alley of experiences" width="900">
</p>

| Screen | What it shows |
|---|---|
| **The Knight's quiz** | Six steps answered with a tap. Dates use a custom range picker, and trips can last up to seven days. |
| **Itinerary and map** | One tab per day. The walking route and numbered stops are drawn on a Mapbox satellite map, with links that open the route in Google Maps or Apple Maps. |
| **Day timeline** | Every stop has a start time, length, price and a short note. Walks between stops are shown in real minutes. The plan can be saved as a PDF or shared as a short link. |
| **3D alley** | The experiences catalogue as a night walk through a lane of the Sassi, built with Three.js. Scrolling moves the camera from house to house. |

## The itinerary engine

The core of the product is a deterministic planner (`engine.js`, about 2,400 lines). The same answers and the same catalogue always produce the same itinerary. It works in three passes:

1. **Skeleton.** It takes the fixed stops of the chosen route, by priority. Short trips keep only the most important ones.
2. **Days.** It splits those stops across the days using real walking times.
3. **Day plan.** For each day:
   - excursions become one half-day block;
   - events with a fixed time act as anchors;
   - stops are ordered to minimise walking while respecting opening hours (exhaustive search with pruning);
   - restaurants are picked within budget, with the smallest detour between the stop before and the stop after;
   - gaps are filled with the nearest optional stops, wherever they lengthen the route the least.

**Realism rules.** On top of this, a set of rules keeps the plan believable, each covered by tests:

- outdoor stops end before sunset, calculated for the actual date with daylight saving time;
- in summer, walks on the Murgia plateau happen at dawn or late afternoon;
- the plateau beyond the Tibetan Bridge is reachable only by car, never on two days in a row;
- meals are spaced out, and the same restaurant never appears twice in a trip;
- the chosen pace sets how many stops and hours there are each day, with breaks after long stretches;
- no afternoon is left empty.

**Walking times.** These are not straight-line estimates. A build script downloads Matera's pedestrian network from OpenStreetMap (18,511 nodes, including alleys, stairways and the paths of the Gravina canyon) and weights each segment by type: stairs count 1.8 times longer than flat streets. It then runs Dijkstra from every stop and writes a matrix of minutes that the engine reads at runtime.

## Architecture

```mermaid
flowchart LR
  subgraph Browser["Browser · React 18 + Vite"]
    Quiz["Knight's quiz"] --> Engine["Itinerary engine"]
    Engine --> Views["Timeline · Mapbox map · PDF"]
    World["3D alley · Three.js"]
    Admin["Owner's admin panel"]
  end

  subgraph Vercel["Vercel serverless functions"]
    Bot["/api/whatsapp"] --> PDF["/api/itinerario-pdf"]
    Track["/api/track"]
    Report["/api/partner-report<br/>monthly cron"]
  end

  WA["Visitor on WhatsApp"] -->|Meta Cloud API webhook| Bot
  Engine -. same code .- Bot
  Views -->|anonymous events| Track
  Track --> DB[("Supabase Postgres<br/>RLS on every table")]
  Admin -->|email login + RLS| DB
  DB -->|public catalogue| Engine
  DB --> Report
  Report -->|Resend| Mail["Monthly email to partners"]
  OSM["OpenStreetMap"] -->|build script · Dijkstra| Matrix["Walking-time matrix"] --> Engine
```

- **One engine, two channels.** The website and the WhatsApp bot import the same planning code, so a plan made in chat matches the one on the site. The bot can send it as a PDF made from the same React-PDF document the site downloads.
- **Catalogue in the database, with a fallback.** Stops, experiences, restaurants and routes live in Supabase, where the owner edits them. Public policies expose only active rows, read-only. If the database is unreachable, the site falls back to a bundled copy.
- **WhatsApp without an LLM.** Visitors can type freely, for example "siamo in 4 con due bambini, dal 12 al 14 luglio, senza macchina". A rule-based parser handles word lists, numbers written in letters and small typos. It pulls several answers out of one message, along with commands and edit requests such as "too expensive" or "one more day".
- **Admin panel.** A private area for the owner manages the catalogue, road closures and parking, site statistics, WhatsApp bot statistics and clients. Because the free database tier has no backups, it also offers a one-click backup of every table.
- **Partner reports.** On the first day of each month, a Vercel cron job emails every partner business their numbers: how often they were suggested, opened, called or saved. The numbers come from an aggregated database view and never include data about individual visitors.

## Engineering notes

- **Tests.** 224 tests run on Node's built-in test runner (`node:test`). They cover the engine, the realism rules, opening hours, budget, accessibility, share links, the WhatsApp parser and webhook, event validation, the PDF and the admin panel's helpers.
- **Security.**
  - Row Level Security is on for all 16 tables, and writes require a user listed as an owner.
  - The Supabase service key exists only in serverless functions.
  - WhatsApp webhooks are checked with an HMAC signature.
  - The cron endpoint requires a secret.
  - Strict security headers are set (CSP `frame-ancestors`, `X-Frame-Options`, a tight `Permissions-Policy`), and the admin area is excluded from search engines.
- **Analytics endpoint.** `/api/track` accepts only POST requests from the site's own origin. It caps body size and batch length, accepts only known event names, cleans every field and rate-limits each IP.
- **Privacy.**
  - Analytics are first-party and anonymous by default. A persistent visitor id is kept only after explicit consent.
  - Share links and PDF links encode only the quiz answers (dates, group size, preferences), never personal data.
- **Event discovery.** A daily scheduled job collects new articles from Matera's local news sites. An LLM agent extracts upcoming events from them, and a script validates its proposals and adds them to the catalogue hidden, until the owner approves them.

## Tech stack

| Layer | Technology |
|---|---|
| Front end | React 18, React Router 7, Vite, plain CSS |
| 3D and maps | Three.js with React Three Fiber and Drei, Mapbox GL JS (satellite, terrain, walking directions) |
| Documents | React-PDF, used both in the browser and on the server |
| Back end | Vercel serverless functions and cron jobs |
| Data | Supabase (Postgres, Row Level Security, auth for the admin panel) |
| Messaging | WhatsApp Cloud API (Meta), Resend for email |
| Data pipeline | OpenStreetMap / Overpass, Node scripts to build the walking matrix and import the catalogue |
| Quality | `node:test`, ESLint |

---

<p align="center">
  Designed and built by <b>Camillo Nicoletti</b> · <a href="https://www.linkedin.com/in/camillonicoletti">LinkedIn</a>
</p>
