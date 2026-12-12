# Local Business AI Suite

**An enterprise-ready workspace for local SEO, customer growth, CRM, WhatsApp operations, AI content, and multi-location franchise management.**

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=111827)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](./LICENSE)

Local Business AI Suite is a full-stack React and Express application that brings AI-assisted marketing and operational tools into one interface. It combines local search analysis, customer pipeline management, campaign creation, multilingual transcription, payment workflows, multi-location operations, PWA support, and an Android Trusted Web Activity package.

---

## Highlights

### Local growth and SEO
- 5×5 Geo-Grid local search rank radar
- Free SEO audit lead-magnet flow
- Competitor intelligence and Google Business profile optimization
- Hyper-local ad campaign planning
- Review response and reputation-management tools

### Customer operations
- Smart CRM and lead pipeline
- WhatsApp onboarding and campaign tools
- AI follow-up drafts and customer support flows
- Voice receptionist and audio transcription
- Offline-friendly retail POS, cashier, and thermal billing interface

### AI workspace
- Gemini-powered business strategy assistant
- Multi-engine SuperBrain orchestration
- Content Studio for social posts, reels, shorts, ads, and product copy
- Growth plans with budget, calendar, and weekly action recommendations
- Storefront and campaign music generation

### Enterprise and distribution
- Multi-location franchise command center
- Regional expansion planning for 5–20 store operations
- Multi-tenant and role-based access management interface
- Billing and subscription engine integrations
- Developer webhooks and API gateway tools
- PWA installation and Android TWA packaging
- Saved work and campaign history through Firebase

---

## Application Overview

```mermaid
flowchart LR
    U["Browser / PWA / Android TWA"] --> F["React 19 UI"]
    F --> E["Express API"]
    E --> G["Google Gemini"]
    E --> C["CRM & Campaign Workflows"]
    E --> B["Billing & Webhook Flows"]
    F --> A["Firebase Auth"]
    F --> D["Firestore History"]
    E --> S["Static PWA / dist Build"]
```

The frontend is implemented in `src/App.tsx` and modular React components under `src/components/`. The Express server in `server.ts` hosts both API routes and the Vite development application, while `dist/server.cjs` is used for the bundled production server.

---

## Tech Stack

| Area | Technology |
|---|---|
| Frontend | React 19, TypeScript, Tailwind CSS 4 |
| Build | Vite 6, esbuild |
| Backend | Express 4, Node.js |
| AI | Google Gemini API via `@google/genai` |
| Authentication and storage | Firebase Authentication and Firestore |
| Mobile/PWA | Web App Manifest, Workbox, Android Trusted Web Activity |
| Icons and motion | Lucide React, Motion |

---

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- A Google Gemini API key
- Optional: a Firebase project for authentication and cloud history

### Installation

```bash
git clone https://github.com/sangameshsk3712/LOCAL-BUSINESS-AI-SUITE.git
cd LOCAL-BUSINESS-AI-SUITE
npm install
cp .env.example .env
```

Configure the environment:

```env
GEMINI_API_KEY="your_gemini_api_key"
APP_URL="http://localhost:3000"
PORT="3000"
NODE_ENV="development"
```

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Production Build

```bash
npm run build
NODE_ENV=production npm start
```

The build creates the Vite frontend in `dist/` and bundles the Express server as `dist/server.cjs`.

---

## Environment Variables

| Variable | Required | Description |
|---|---:|---|
| `GEMINI_API_KEY` | Yes for AI features | Authenticates Gemini API requests |
| `APP_URL` | Recommended | Public app URL used for callbacks and self-referential links |
| `PORT` | No | HTTP port; defaults to `3000` |
| `NODE_ENV` | No | Set to `production` to serve the built frontend |

Never commit a real API key or Firebase credential to source control.

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Express and Vite development server |
| `npm run build` | Build the React application and bundle the server |
| `npm start` | Start the application |
| `npm run lint` | Run TypeScript type checking |
| `npm run clean` | Remove the `dist/` directory |

---

## Repository Structure

```text
.
├── src/
│   ├── App.tsx                  # Main application shell and navigation
│   ├── components/              # Feature and UI modules
│   ├── hooks/                   # Reusable React hooks
│   ├── services/firebase.ts     # Firebase and local session integration
│   ├── types.ts                 # Shared application types
│   └── assets/                  # Frontend assets
├── public/
│   ├── .well-known/             # Android digital asset links
│   ├── icons/                   # PWA icons
│   └── manifest.webmanifest     # PWA manifest
├── android/                     # Trusted Web Activity project
├── docs/
│   ├── API.md                   # API examples
│   ├── ARCHITECTURE.md          # Architecture notes
│   └── DEPLOYMENT.md            # Deployment guide
├── server.ts                    # Express application and API routes
├── vite.config.ts               # Vite and PWA configuration
└── package.json                 # Dependencies and scripts
```

---

## API

The Express server exposes business, AI, CRM, analytics, growth, and product routes under `/api`. See [docs/API.md](docs/API.md) for request and response examples.

For example:

```bash
curl -X POST http://localhost:3000/api/business/generate \
  -H "Content-Type: application/json" \
  -d '{
    "type": "review_responder",
    "payload": {
      "businessName": "Royal Spice Cafe",
      "customerName": "Priya",
      "rating": 5,
      "reviewText": "Amazing food and service!"
    }
  }'
```

> **Prototype notice:** most API routes are currently publicly accessible and some server data is maintained in memory. Add authentication, authorization, persistent storage, validation, and secret management before production use.

---

## Deployment

The application can be deployed to Cloud Run, Heroku, AWS, a VPS, or another Node.js host. It listens on `PORT` and on `0.0.0.0`, and serves the Vite build from `dist/` in production.

For deployment examples and a Cloud Run health check, see [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

Example local production start:

```bash
npm run build
PORT=3000 NODE_ENV=production npm start
```

---

## Android and PWA

- The web app includes installable PWA metadata and service-worker support.
- The `android/` directory contains a Trusted Web Activity project.
- Android asset-link files are served from `public/.well-known/`.
- Review the signing configuration, package name, and Digital Asset Links before publishing on Google Play.

Android setup and publishing details are documented in [APK_FEATURE_AND_UI_SPECIFICATION.md](APK_FEATURE_AND_UI_SPECIFICATION.md) and [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

---

## Documentation

- [API Reference](docs/API.md)
- [Architecture Notes](docs/ARCHITECTURE.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [Technical Architecture Whitepaper](TECHNICAL_ARCHITECTURE_WHITEPAPER.md)
- [APK Feature and UI Specification](APK_FEATURE_AND_UI_SPECIFICATION.md)
- [Evidence of Original Coding](EVIDENCE_OF_ORIGINAL_CODING.md)
- [Contributing](CONTRIBUTING.md)

---

## Project Status

This repository is a feature-rich application prototype and demonstration platform. Its monolithic `server.ts` entrypoint, in-memory business records, and public demo routes make it suitable for evaluation and rapid iteration, but they should be hardened and modularized before handling sensitive customer or payment data at production scale.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for current architectural limitations and the recommended next refactor.

---

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

```bash
git checkout -b feature/your-feature
npm run lint
npm run build
git commit -m "feat: describe your change"
git push origin feature/your-feature
```

---

## License

This project is proprietary. Copyright © 2026 Sangamesh Khatge. All rights reserved.

See [LICENSE](LICENSE) for the full terms.
