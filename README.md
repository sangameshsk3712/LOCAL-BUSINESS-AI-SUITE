# Local Business AI Suite

**AI growth platform for local businesses, franchises, and multi-location brands.**

Local Business AI Suite brings local SEO analysis, CRM workflows, WhatsApp marketing, AI content creation, audio transcription, billing tools, and franchise operations into one React-based application.

## What it does

- Audits local search visibility with 5×5 Geo-Grid analysis
- Generates WhatsApp campaigns, review responses, sales follow-ups, and CRM workflows
- Transcribes and analyzes audio with Gemini
- Generates social posts, reels, ad copy, growth plans, and marketing calendars
- Manages leads, contacts, deals, and customer relationships
- Supports multi-location franchises and regional expansion planning
- Provides offline POS, cashier, and thermal billing workflows
- Includes PWA installation and Android Trusted Web Activity packaging
- Saves work and campaign history through Firebase

## Technology

- React 19 and TypeScript
- Vite and Tailwind CSS
- Express and Node.js
- Google Gemini API
- Firebase Authentication and Firestore
- PWA with Workbox
- Android Trusted Web Activity

## Quick start

```bash
npm install
cp .env.example .env
npm run dev
```

Open `http://localhost:3000`.

Set `GEMINI_API_KEY` in `.env` to enable live Gemini AI features. An optional `APP_URL` can be configured for public links and callbacks.

For a production build:

```bash
npm run build
NODE_ENV=production npm start
```

## Key source areas

- `src/App.tsx` — application interface and feature navigation
- `src/components/` — CRM, geo-grid, transcription, billing, franchise, and marketing tools
- `src/services/firebase.ts` — Firebase authentication and work-history integration
- `server.ts` — Express APIs, Gemini integrations, webhooks, billing, CRM, and analytics
- `public/` — PWA manifest, icons, and Android asset links
- `android/` — Trusted Web Activity project
- `docs/API.md` — API request and response examples

## Important limitations

This repository is a feature-rich demonstration and prototype platform. Some data is stored in memory, Firebase configuration may require setup, and additional authentication, authorization, persistent storage, validation, and security controls are needed before production use with sensitive customer or payment data.

## Documentation

- [API Reference](docs/API.md)
- [Architecture Notes](docs/ARCHITECTURE.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [Technical Architecture Whitepaper](TECHNICAL_ARCHITECTURE_WHITEPAPER.md)
- [APK Feature and UI Specification](APK_FEATURE_AND_UI_SPECIFICATION.md)
- [Contributing](CONTRIBUTING.md)

## License

This project is proprietary. Copyright © 2026 Sangamesh Khatge. All rights reserved.
