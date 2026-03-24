# AGENTS.md

Guidance for coding agents working in this repository.

## Project overview

- Stack: React 18 + react-scripts (Create React App), SCSS, React Router.
- Purpose: personal portfolio/about-me website.
- Entry point: `src/index.js`.
- App shell: `src/App.js` (AOS init + `ToastContainer` + route mounting).

## Quick start

1. Install dependencies:
   - `npm install`
2. Run local dev server:
   - `npm start`
3. Run tests (non-watch mode):
   - `npm test -- --watchAll=false`
4. Build production bundle:
   - `npm run build`

## Repo map

- `src/router/AllRoutes.js`: route definitions (`/` + catch-all `*`).
- `src/components/HomePanel.jsx`: main tabbed layout + dark mode toggle.
- `src/components/about/*`: about/resume/skills sections.
- `src/components/Portfolio.jsx`: portfolio tabs, project modals, media.
- `src/components/Contact.jsx`: contact form + EmailJS + map section.
- `src/components/Map.jsx`: react-map-gl map setup.
- `src/assets/scss/style.scss`: SCSS aggregation entry point.
- `public/assets/*`: static images/icons used in components.

## Implementation conventions

- Prefer functional components and hooks; match existing component patterns.
- Preserve local style in touched files (quote style, spacing, and naming).
- Keep UI text/content edits scoped to requested changes; avoid broad rewrites.
- Avoid mass-formatting unrelated code.
- When adding assets, place them under `public/assets/...` and use consistent paths.

## Behavior-sensitive areas

- `HomePanel.jsx`: `Tab` and `TabPanel` order must stay aligned.
- `Portfolio.jsx`: modal state handlers and tooltip IDs are easy to break; keep IDs unique when adding items.
- `Contact.jsx` / `Map.jsx`: contain third-party tokens/IDs; do not rotate or hardcode new secrets during routine UI changes.

## Change checklist for agents

Before finishing a change:

1. Run `npm run build` to catch compile/runtime import errors.
2. Run `npm test -- --watchAll=false` when tests are added or modified.
3. Verify route behavior if navigation or layout was changed.
4. Verify dark-mode toggle still works if `HomePanel` was touched.
5. Verify contact/portfolio interactions if related files were changed.

## PR guidance

- Keep PRs focused and small when possible.
- In the PR summary, include:
  - what changed,
  - why it changed,
  - how it was validated (build/tests/manual checks),
  - any follow-up work or known limitations.
