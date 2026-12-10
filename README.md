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
  <img src="https://img.shields.io/badge/tests-243_passing-2E7D32?style=flat-square" alt="243 tests passing">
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

**Matera da Vivere** plans a visit to Matera, the city of the Sassi in southern Italy. A character called the Knight of the Bruna asks six questions: who is travelling, the dates, the budget, whether there is a car, the pace and the kind of trip. A planning engine then builds the whole stay, with start times, walking minutes, meals and prices, and shows it as a timeline and on a satellite map. The same planner answers on WhatsApp.

> **About this repository.** The source code is private. I have designed and built the product on my own since March 2026, from the planning algorithm to the database policies. This page explains how it works and why it is built this way. I'm happy to walk through the code in an interview.

## At a glance

| In numbers | What they mean |
|---|---|
| **1 developer** | product, design, front end, back end and data |
| **45,000 lines** | JavaScript, CSS and SQL, in 60+ commits |
| **243 tests** | all passing, on Node's built-in test runner |
| **1 engine, 2 channels** | the website and the WhatsApp bot run the same planning code |
| **18,511 graph nodes** | Matera's pedestrian network from OpenStreetMap, solved with Dijkstra |
| **30 realism rules** | sunset, summer heat, meal times, fatigue, stairs |
| **0 LLM calls at runtime** | planning and chat are deterministic and free to run |
| **€0 a month** | the whole stack runs on free tiers, with hard caps instead of bills |

## Contents

- [Screens](#screens)
- [Architecture](#architecture)
- [The itinerary engine](#the-itinerary-engine)
- [The WhatsApp bot](#the-whatsapp-bot)
- [Data, security and privacy](#data-security-and-privacy)
- [Design decisions](#design-decisions)
- [Testing](#testing)
- [Tech stack](#tech-stack)
- [What's next](#whats-next)

## Screens

<p align="center">
  <img src="docs/images/screens.webp" alt="Quiz with date picker, itinerary map, day timeline and the 3D alley of experiences" width="900">
</p>

| Screen | What it shows |
|---|---|
| **The Knight's quiz** | Six steps answered with a tap. Dates use a custom range picker, and trips can last up to seven days. |
| **Itinerary and map** | One tab per day. The walking route and numbered stops are drawn on a Mapbox satellite map, with links that open the route in Google Maps or Apple Maps. |
| **Day timeline** | Every stop has a start time, length, price and a short note. Walks between stops are shown in real minutes. The plan can be saved as a PDF or shared as a link. |
| **3D alley** | The experiences catalogue as a night walk through a lane of the Sassi, built with Three.js. Scrolling moves the camera from house to house. |

## Architecture

<p align="center">
  <img src="docs/images/architecture.webp" alt="System architecture: web app, shared core, WhatsApp, admin panel and partners on top; Vercel serverless functions in the middle; Supabase Postgres below; build-time and scheduled pipelines at the bottom" width="900">
</p>

The system is small on purpose: a static single-page app, five serverless functions, one Postgres database and two offline pipelines. Four ideas hold it together.

**1. A shared core with no I/O.** The itinerary engine, the catalogue schema, the walking-time matrix and the PDF document are plain ES modules. They never touch the network or the DOM. That lets the same files run in three places: in the visitor's browser, in a Vercel function for WhatsApp, and in the test runner. A plan made in chat is identical to the one on the site because it comes from the same code.

**2. The itinerary is a pure function of the answers.** No visitor's plan is stored on a server. A share link carries only the quiz answers, and whoever opens it rebuilds the same itinerary. On WhatsApp, the answers travel inside a code about 30 characters long, and that one code also drives the short link and the PDF endpoint. This removes a whole class of problems: there is no itinerary table, no account and no personal data to protect, and PDFs can be cached at the edge.

**3. The browser does the planning.** The engine runs client-side, so building an itinerary costs no server time and feels instant. The catalogue comes from Supabase through read-only public policies. Each row is validated on arrival, and if the database cannot be reached the site falls back to a copy bundled at build time.

**4. Servers only where a secret is needed.** The functions exist for the jobs a browser cannot be trusted with: writing analytics rows, verifying Meta's webhook signature, sending email. The admin panel has no back end of its own. It talks to Postgres directly, and Row Level Security decides what the logged-in owner may do.

| Part | What it does |
|---|---|
| **Web app** | React 18 single-page app built with Vite. The admin panel is a separate chunk, downloaded only when opened. |
| **`/api/track`** | Receives anonymous analytics events in batches and writes clean rows. |
| **`/api/whatsapp`** | Webhook for the Meta Cloud API. Runs the conversation and the engine, then replies. |
| **`/api/itinerario`** and **`-pdf`** | Turn a state code into a redirect to the site, or into the same PDF the site downloads, rendered on the server with React-PDF. |
| **`/api/partner-report`** | Monthly cron. Emails every partner business how often it was suggested, opened, called or saved. Each partner gets one report per month, so a rerun never sends duplicates. |
| **Walking-time build** | Node script that turns OpenStreetMap data into a matrix of walking minutes. |
| **Event discovery** | Daily job that reads Matera's local news and proposes upcoming events for the catalogue. |

## The itinerary engine

<p align="center">
  <img src="docs/images/engine.webp" alt="Engine pipeline: quiz answers, profile, skeleton, days, day plan, itinerary; inside the day plan: excursions, anchors, order search, restaurants, gap filling; inputs: catalogue, walking-time matrix, realism rules" width="900">
</p>

The core of the product is a deterministic planner of about 2,800 lines. The same answers and the same catalogue always produce the same itinerary, which makes every behaviour testable and every bug reproducible. It works in three passes:

1. **Skeleton.** It takes the fixed stops of the chosen route, by priority. Short trips keep only the most important ones.
2. **Days.** It splits those stops across the days using real walking times, so each day stays in one part of the city.
3. **Day plan.** For each day:
   - excursions become one half-day block;
   - events with a fixed time act as anchors;
   - the remaining stops are ordered by trying every permutation and cutting any branch that already costs more than the best plan found. Days with more than eight units fall back to a greedy order;
   - restaurants are picked within budget, with the smallest detour between the stop before and the stop after;
   - gaps are filled with the nearest optional stops, wherever they lengthen the route the least.

**The cost function is where the product lives.** A plan is scored on minutes walked, minutes waited in front of closed doors, idle gaps and missed meals. Thirty named rules, driven by more than 120 tunable constants, shape that score so the result reads like a day a local would plan:

- outdoor stops end before sunset, calculated for the actual date with daylight saving time;
- from June to September, walks on the Murgia plateau happen at dawn or in the late afternoon;
- the plateau beyond the Tibetan Bridge is reachable only by car, and never on two days in a row;
- lunch takes two hours at the table, dinner starts between 20:30 and 21:00, and the same restaurant never appears twice in a trip;
- the upper town and the Sassi sit at different heights, so each day climbs back up only once;
- groups of five or more, and families with children, walk more slowly;
- there is one strenuous activity a day at most, and no empty afternoons.

**Walking times come from the real street network.** Straight-line distance is useless in a city of stairways and a canyon. A build script downloads Matera's pedestrian network from OpenStreetMap (18,511 nodes, including alleys, stairs and the paths of the Gravina) and weights each segment by type: stairs take 1.8 times longer than flat streets, trails 1.5 times. It then runs Dijkstra with a binary heap from every stop and writes a 118 × 118 matrix of minutes that the engine reads in constant time.

**Accessibility is a second graph.** The same script builds a step-free matrix with stairs and trails removed. Visitors with a stroller or a wheelchair are routed on that network at a slower pace, and places they cannot reach or enter are left out.

## The WhatsApp bot

<p align="center">
  <img src="docs/images/whatsapp-flow.webp" alt="One WhatsApp message end to end: webhook, verify, recall, understand, converse, plan, reply, count; the conversation state encoded as a button id" width="900">
</p>

The bot asks the same questions as the website, with buttons or free text. It sends back the itinerary day by day, a PDF and a link to the site.

- **State lives in the button ids.** Every button carries the answers given so far, for example `mdv1.a20270712.n3.gc.bc.t0.pe.rc`. When the visitor taps, WhatsApp sends the id back and the server knows where the conversation stands. The next question is the first answer still missing. The prefix is a format version, so the encoding can change without old buttons being misread.
- **Free text without an LLM.** Visitors can write "siamo in 4 con due bambini, dal 12 al 14 luglio, senza macchina". A rule-based parser handles word lists, numbers written in letters and typos (edit distance with early exit). It pulls several answers out of one message, along with commands and edit requests such as "too expensive" or "one more day". It costs nothing per message and never invents an answer.
- **Memory without identity.** To follow typed answers, the bot remembers each conversation for 48 hours under a key derived from the sender with HMAC. It stores no phone numbers and no message text.
- **It degrades gracefully.** If the memory table is unreachable, the bot keeps working with buttons and dates. If the catalogue fails to load, it apologises instead of crashing.
- **Built to stay free.** A daily cap per number and a monthly cap on sent messages stop the bot before it leaves Meta's free allowance.

## Data, security and privacy

- **Row Level Security on every table.** The public key shipped to the browser can only read active catalogue rows. Writes require a user listed as an owner, checked by a single `security definer` function.
- **Report views respect the caller.** Analytics are exposed through views declared with `security_invoker`, so they obey the same policies as the tables underneath.
- **Secrets stay on the server.** The Supabase service key exists only in serverless functions. WhatsApp webhooks are checked with an HMAC-SHA256 signature compared in constant time, and the cron endpoint requires a secret.
- **A hardened analytics endpoint.** `/api/track` accepts only POST requests from the site's own origin. It caps body size and batch length, accepts only known event names, cleans every field and rate-limits each IP. Rejected requests get the same empty response as accepted ones, so an attacker learns nothing from them.
- **The LLM never writes to production.** The event-discovery agent reads news articles and outputs proposals. A script validates them against the catalogue schema and submits them through a key-gated database function that can only insert hidden drafts. The owner approves each one.
- **Privacy by default.** Analytics are first-party and anonymous. A persistent visitor id is kept only after explicit consent. Partner reports come from an aggregated view and never include data about individual visitors.
- **Security headers.** CSP `frame-ancestors`, `X-Frame-Options` and a tight `Permissions-Policy` are set on every page, and the admin area is excluded from search engines.
- **Backups on a free tier.** The free database plan has no backups, so the admin panel exports every table to a single file in one click.

## Design decisions

| Decision | Why | What it costs |
|---|---|---|
| A deterministic engine, not an LLM | A plan must respect opening hours, sunset and walking distance every time. Rules can be tested, and a wrong plan can be reproduced and fixed. It is also free to run. | Every piece of local knowledge has to be written as a rule. |
| Walking times computed at build time | Lookups take constant time, work offline and need no routing API. | The matrix must be rebuilt when stops are added. Until then, new stops use an estimate from distance. |
| Planning in the browser | No server cost, no latency and no stored itineraries. | The catalogue is public, which is fine for a tourist guide. |
| Conversation state in button ids | The bot needs no session to follow button taps, and the same code works as a link. | The format must stay small and versioned. |
| Exhaustive search for the day's order | With at most eight units a day, the best order is affordable, and pruning keeps it fast. | A greedy fallback is needed for unusually full days. |
| No back end for the admin panel | Row Level Security already expresses who may do what. | Policies need the same care as application code. |
| Free tiers only | The project has to run with no budget. | Caps and fallbacks have to be designed in from the start. |

## Testing

243 tests run on Node's built-in test runner (`node:test`), with no extra framework, in about 20 seconds. Because the core has no I/O, most of them are plain function calls.

- **Engine and realism rules.** Trips across seasons, group types, budgets and paces check that each rule holds.
- **Opening hours, budget and accessibility.** Closed days, seasonal hours, spending caps and step-free routes.
- **WhatsApp.** The parser, the conversation, the webhook signature and the shape of every outgoing message.
- **Edges of the system.** Share links, event validation, the PDF, partner reports and the admin panel's helpers.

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

## What's next

- **Booking requests.** Visitors ask for a table or an experience from the itinerary, and the business confirms a time from a private link. The engine then replans the day around the confirmed slot. In development.
- **A custom domain** in place of the Vercel address.

---

<p align="center">
  Designed and built by <b>Camillo Nicoletti</b> · <a href="https://www.linkedin.com/in/camillonicoletti">LinkedIn</a>
</p>
