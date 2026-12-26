# Campus Study Pods · Lab 10

Campus Study Pods is a single-page directory built with Vite, React, TypeScript, and Bootstrap. The directory uses a fixed practice dataset with six pods. The interface supports category filtering, a pod detail dialog, and a guide. Availability describes the sample data and the application does not take bookings.

## Run locally

Use Node.js 22.12 or newer.

```powershell
npm ci
npm run dev
```

Open the localhost URL printed by Vite. The default dev port is 5173.

## Build and test

```powershell
npm run build
npm test
npm run preview -- --host 127.0.0.1 --port 4173 --strictPort
```

Jest and React Testing Library check the rendered cards, the category controls, the details shown in the dialog, and filter persistence when switching views.

Keep the preview running while executing the browser tests in a second terminal.

```powershell
npx playwright install chromium
npm run test:browser
```

Playwright drives Chromium and records the navigation and network events through the Chrome DevTools Protocol. Set `PODS_BASE_URL` to override the preview URL, `PODS_CHROME_PATH` to use an installed Chrome binary, or `PODS_EVIDENCE_DIR` to send new screenshots and measurements to a separate folder. The default evidence directory is `docs/evidence/`.

## Code and evidence

| Location | Purpose |
| --- | --- |
| `src/types/pod.ts` | Study pod model and allowed category and status values |
| `src/data/pods.ts` | Typed local dataset |
| `src/components/` | Navigation, presentational cards, and detail dialog |
| `src/App.tsx` | View, filter, and selected-pod state |
| `tests/` | Jest component tests and Playwright browser verification |
| `docs/evidence/` | Original browser screenshots and recorded experiment results |
| `docs/Lab-10-Study-Pods-Report.pdf` | Lab report with source listings and results |
"# lab10" 
