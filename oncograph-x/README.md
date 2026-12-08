# OncoGraph-X

**AI research platform for oncology mutation tracking and treatment-resistance analysis.**

OncoGraph-X explores how genomic mutations, volumetric imaging, molecular networks, and treatment history can be combined to study cancer progression and clonal resistance.

## What it does

- Presents multi-modal oncology data through an interactive React dashboard
- Visualizes molecular architecture, clonal evolution, MRI workflows, and benchmarks
- Provides clinical-case analysis endpoints backed by Gemini or a fallback clinical heuristic engine
- Includes a tumor-board chat interface
- Demonstrates federated-learning and multi-agent research concepts

## Technology

- React 19 and TypeScript
- Vite
- Express
- Google Gemini API
- Tailwind CSS
- Bun or Node.js

## Quick start

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

For a production build:

```bash
npm run build
npm start
```

An optional `GEMINI_API_KEY` enables live AI-generated analysis. Without it, the server uses its local fallback analysis engine.

## Key source areas

- `src/App.tsx` — dashboard entry point
- `src/components/` — oncology visualizations and workstations
- `src/data/clinicalDatasets.ts` — demo clinical dataset structures
- `src/types/oncology.ts` — oncology domain types
- `server.ts` — case analysis, tumor-board chat, and research endpoints

## Important limitation

This repository is a research and demonstration project. It is not a diagnostic medical device and must not be used as a substitute for professional clinical judgment.

## License

MIT License.
