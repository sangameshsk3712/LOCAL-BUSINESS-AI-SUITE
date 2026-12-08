# Local Business AI Suite

**Enterprise AI platform for local businesses, franchises, and multi-location brands.**

Local Business AI Suite combines local SEO, CRM workflows, WhatsApp automation, audio transcription, AI-assisted marketing, Firebase history, and Android Trusted Web Activity packaging in one React-based application.

## What it does

- Audits local search visibility with 3×3 and 5×5 Geo-Grid analysis
- Generates WhatsApp campaigns, sales responses, and CRM follow-ups
- Transcribes calls and extracts customer intent and follow-up actions
- Organizes merchant work history and favorites with Firebase
- Provides multi-store franchise dashboards and role-based access
- Generates Google Play TWA assets, listings, and compliance information
- Includes Gemini-powered business strategy, marketing, and growth tools

## Technology

- **Frontend:** React 19, TypeScript, Tailwind CSS
- **Backend:** Express, Node.js, TypeScript
- **AI:** Google Gemini API
- **Mobile:** PWA, Workbox, Android Trusted Web Activity
- **Persistence:** Firebase and Firestore
- **Build:** Vite, esbuild

## Quick start

```bash
npm install
cp .env.example .env
npm run dev
```

Set `GEMINI_API_KEY` in `.env`, then open `http://localhost:3000`.

For a production build:

```bash
npm run build
npm start
```

## Key source areas

- `src/App.tsx` — primary application interface and feature navigation
- `server.ts` — Express APIs, AI integrations, webhooks, billing, CRM, and analytics
- `src/services/` — frontend service integrations
- `src/components/` — reusable interface components
- `android/` — Android TWA project configuration
- `public/` — PWA, manifest, icons, and digital asset links

## Repository notes

This repository includes proprietary product and AI architecture documentation under `TECHNICAL_ARCHITECTURE_WHITEPAPER.md`, `EVIDENCE_OF_ORIGINAL_CODING.md`, and `APK_FEATURE_AND_UI_SPECIFICATION.md`.

## License

This project is proprietary. Copyright © 2026 Sangamesh Khatge. All rights reserved.
