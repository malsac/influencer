# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Influencer marketing dashboard — a client-side-only React SPA (Create React App). No backend, database, or external services. All data is hardcoded mock data. Turkish-language UI.

Two apps exist in the repo:
- **Root app** (`/workspace`) — primary app, deployed to GitHub Pages. Uses `react-scripts 5.0.1`.
- **`influencer-test/`** — variant with Tailwind CSS. Has `react-scripts: "^0.0.0"` (non-functional); this app cannot build or start.

### Running the root app

```
cd /workspace
BROWSER=none npm start
# Serves at http://localhost:3000/influencer/ (homepage set in package.json)
```

### Known issues

- Root `package.json` was missing `recharts` and `lucide-react` (required by `src/App.js`). These must be installed via `npm install recharts lucide-react` if not already present.
- `src/App.test.js` is a stale CRA template test that looks for "learn react" text. It will fail since `App.js` renders a dashboard. This is a pre-existing issue.
- `influencer-test/` has `react-scripts: "^0.0.0"` and cannot start or build.

### Lint / Test / Build

- **Lint:** `npx eslint src/` — passes with warnings only (no errors).
- **Test:** `CI=true npm test` — the single test fails (stale template test, see above).
- **Build:** `npm run build` — succeeds.
