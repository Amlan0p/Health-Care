<div align="center">

# HealthCare

**Full-Stack Health Information, AI Triage & Personal Health Tracking Platform**

[![Live Demo](https://img.shields.io/badge/Live_Demo-healthcare--app--7viu.onrender.com-0284C7?style=for-the-badge&logo=render&logoColor=white)](https://healthcare-app-7viu.onrender.com/)
[![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Node.js](https://img.shields.io/badge/Node.js_20+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express_4-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)](https://leafletjs.com)

[Live App (with One-Click Demo)](https://healthcare-app-7viu.onrender.com/) · [Screenshots](#-product-screenshots) · [Features](#-key-features) · [Architecture](#-architecture) · [API](#-api-overview) · [Local Setup](#-local-setup)

<br />

<img src="docs/screenshots/landing-hero.png" alt="HealthCare Landing Page" width="100%" />

</div>

---

## Overview

**HealthCare** is a full-stack personal health tracking and general health information platform. It brings together an AI health chat assistant with deterministic emergency detection, a multi-select symptom checker, a nearby hospital finder powered by Geoapify + Leaflet, and per-user tracking for vitals, medications, and doctor appointments — all behind a single hardened **Express + PostgreSQL** server that keeps API keys strictly server-side.

> [!IMPORTANT]
> **Medical Disclaimer:** HealthCare provides general, AI-generated health information for educational purposes only. It is **not** a medical device and does not diagnose, treat, or replace a qualified doctor. In an emergency in India, call **112** or **102**.

---

## Key Features

- **Public Portal & One-Click Demo** — Clean landing page with sample health news articles (`8` articles), health tips, trending topics, light/dark theme toggle, contact & newsletter forms (stored in PostgreSQL), live `/api/health` indicator, and instant **Demo Mode** sign-in (`demo@healthcare.app`).
- **AI Health Chat (`HealthAssist AI`)** — Proxied server-side to **Groq** (`openai/gpt-oss-120b` default with automatic model fallback chain). Supports optional toggle to include your self-entered vitals as context, persists up to `200` messages per user (`20` sent as rolling context), and runs **deterministic regex emergency detection** (`emergency.js`) returning Indian helplines (`112`, `102`, `14416`, `9152987821`).
- **Symptom Checker** — Multi-select across **15 symptoms** (with red-flag emergency screening), returning structured AI guidance (`mostLikely`, `alsoConsider`, `warning`) alongside curated seasonal/common health risk cards.
- **Nearby Hospital Finder** — Vendored **Leaflet** map with OpenStreetMap tiles and browser geolocation. Queries backend `/api/hospitals/nearby` (proxying **Geoapify Places API**), sorts results by Haversine distance, and links directly to Google Maps directions.
- **Personal Health Records** — Per-user CRUD for **Appointments** (15 sample doctors, 16 time slots), **Medications** (status cycling: `taken`, `pending`, `missed`), and **Vitals** (Heart Rate, Blood Pressure, Temperature, SpO₂).
- **Security & Auth Hardening** — `bcryptjs` password hashing (12 rounds), HS256 JWT with server-side logout revocation (`revoked_tokens`), `helmet` CSP headers, `zod` v4 request validation, per-IP/per-user `express-rate-limit` throttling, and timing-equalized login checks.

---

## Product Screenshots (Dark Mode)

### Dashboard Home
<img src="docs/screenshots/dashboard-home.png" alt="HealthCare Dark Mode Dashboard Home" width="100%" />
<p align="center"><em>Authenticated dashboard with quick access to AI Chat, Symptom Checker, Hospital Finder, SOS &amp; Health Records.</em></p>

<br />

### HealthAssist AI Chat
<img src="docs/screenshots/ai-chat.png" alt="HealthCare HealthAssist AI Chat" width="100%" />
<p align="center"><em>Server-proxied Groq AI health companion with saved conversation history and deterministic emergency screening.</em></p>

<br />

### Symptom Checker
<img src="docs/screenshots/symptom-checker.png" alt="HealthCare Symptom Checker" width="100%" />
<p align="center"><em>Multi-select triage across 15 symptoms returning live AI-generated guidance alongside common regional health risks.</em></p>

<br />

### Nearby Hospital Finder
<img src="docs/screenshots/hospital-finder.png" alt="HealthCare Nearby Hospital Finder" width="100%" />
<p align="center"><em>Interactive Leaflet + OpenStreetMap locator showing 50 real nearby hospitals in Kolkata via Geoapify Places API.</em></p>

<br />

### Health Records — Vitals & Medications
<img src="docs/screenshots/health-records.png" alt="HealthCare Personal Health Records" width="100%" />
<p align="center"><em>Personal tracking for Heart Rate, Blood Pressure, Temperature, SpO₂, and daily medication status.</em></p>

<br />

### Emergency SOS Panel
<img src="docs/screenshots/sos.png" alt="HealthCare Emergency SOS Panel" width="100%" />
<p align="center"><em>Direct Indian emergency hotlines (102, 100, 101, 112, iCall, Poison Control) and quick first-aid steps.</em></p>

---

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>Vanilla HTML/CSS/ES Modules + Leaflet"] -->|"Same-origin /api/*<br/>Bearer JWT"| Server["Express 4 Server<br/>Helmet · CORS · Zod v4 · Rate Limit"]
    Server --> DB[("PostgreSQL (Neon)<br/>8 tables + advisory-locked migrations")]
    Server -->|"Server-side proxy"| Groq["Groq Chat Completions API"]
    Server -->|"Server-side proxy"| Geo["Geoapify Places API"]
```

A single **Render** web service serves both the static `frontend/` assets (zero build step) and `/api/*`, eliminating CORS friction and protecting provider keys.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Vanilla HTML5, CSS3 (13 modular stylesheets), ES Modules, vendored Leaflet, Lucide SVG icon sprite |
| **Backend** | Node.js 20+, Express 4, `helmet` 8, `cors`, `express-rate-limit` 8, `zod` 4, `bcryptjs` 3, `jsonwebtoken` 9 |
| **Database** | PostgreSQL (Neon), `pg` 8, advisory-locked SQL migration runner (`001_init.sql`, 8 tables) |
| **AI & Maps** | Groq Cloud API (`openai/gpt-oss-120b` + fallback chain), Geoapify Places API, OpenStreetMap tiles |
| **Testing & Checks** | Node built-in test runner (`node --test`, 24 test blocks), syntax/path checks, Playwright E2E scripts |
| **Deployment** | Single Render Web Service (`render.yaml`, Singapore region) |

---

## API Overview

| Group | Endpoints |
| :--- | :--- |
| **Public** | `GET /api/health` · `GET /api/hospitals/nearby?lat=&lng=&radius=` · `GET /api/content/{doctors,symptoms,vitals}` · `POST /api/contact` · `POST /api/newsletter` |
| **Auth** | `POST /api/auth/{signup,signin,demo,logout}` · `GET /api/auth/me` |
| **Health Records** *(JWT)* | `GET/POST/PATCH/DELETE /api/appointments` · `GET/POST/PATCH/DELETE /api/medications` · `GET/PUT/DELETE /api/vitals` |
| **AI Features** *(JWT)* | `POST /api/chat` · `GET/DELETE /api/chat/history` · `POST /api/symptoms/analyze` |

---

## Local Setup

```bash
git clone https://github.com/Amlan0p/Health-Care.git
cd Health-Care/backend

cp .env.example .env
# Edit .env with DATABASE_URL, JWT_SECRET, GROQ_API_KEY, GEOAPIFY_API_KEY

npm install
npm run dev      # Serves both API and ../frontend (default PORT=3000 in code, 3001 in .env.example)
```

### Verification & Tests

```bash
npm run check    # Syntax & path verification
createdb healthcare_test
export TEST_DATABASE_URL="postgresql://user:pass@localhost:5432/healthcare_test"
npm test         # Unit + DB-backed integration tests
```

### Environment Variables

| Variable | Purpose |
| :--- | :--- |
| `DATABASE_URL` | PostgreSQL connection string (warns & falls back to in-memory mock DB if unreachable) |
| `JWT_SECRET` | Signing secret (required ≥ 32 chars in production) |
| `GROQ_API_KEY` | Groq API key for AI chat & symptom analysis (returns `503` if unset) |
| `GEOAPIFY_API_KEY` | Geoapify Places API key for `/api/hospitals/nearby` (returns `503` if unset) |
| `GROQ_MODEL` | Optional model override (default in code: `openai/gpt-oss-120b`) |
| `ENABLE_DEMO` | Enables one-click `POST /api/auth/demo` (default: `true`) |
| `APP_TIMEZONE` | Default: `Asia/Kolkata` |

> [!TIP]
> **Implementation note:** The UI demo banner describes Demo Mode as read-only, while the current route config mounts `allowDemoWrites: true` on demo-accessible endpoints so visitors can test every flow interactively. Contact and newsletter forms store submissions in PostgreSQL without sending emails.

---

## Project Structure

```text
Health-Care/
├── render.yaml                  # Single-service Render deployment
├── scripts/build-icon-sprite.js # Lucide SVG sprite generator
├── e2e/                         # Optional Python Playwright E2E scripts
├── backend/
│   ├── server.js, app.js        # Express bootstrap, middleware, static hosting
│   ├── config/index.js          # Env parsing & fail-fast prod validation
│   ├── content/                 # doctors.json (15), symptoms.json (15), vitals.json (4)
│   ├── controllers/             # Auth, AI, appointments, medications, vitals, public
│   ├── db/                      # pg pool, advisory-locked migrations, demo seed
│   ├── middleware/              # Auth/revocation, Helmet, rate limiting, error handler
│   ├── services/ai/             # Groq proxy, prompts, deterministic emergency detection
│   ├── validators/              # Zod v4 schemas
│   └── tests/                   # 6 test files (unit + integration)
└── frontend/
    ├── index.html, config.js    # SPA shell & same-origin config
    ├── assets/                  # 13 modular CSS files, Lucide sprite, vendored Leaflet
    └── js/                      # API client, auth session, features (chat, symptoms, map, records)
```

---

## Author

Built by **Amlan Kar** — B.Tech CSE Student, Narula Institute of Technology

[![Portfolio](https://img.shields.io/badge/Portfolio-amlan0p.github.io-6D28D9?style=flat-square&logo=googlechrome&logoColor=white)](https://amlan0p.github.io/Portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-Amlan0p-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Amlan0p)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Amlan_Kar-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amlan-kar-961b7b43b)
[![Email](https://img.shields.io/badge/Email-amlankar00%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:amlankar00@gmail.com)
