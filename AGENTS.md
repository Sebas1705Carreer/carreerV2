# AGENTS.md

## What it is
The active portfolio site: React 19, TypeScript, Vite, Tailwind CSS v4, i18next, with an in-browser PDF CV generator. Static site on GitHub Pages that reads the career API at runtime. Live at https://sebas1705carreer.github.io/carreerV2/.

## Layout
- `src/`: `components/` (layout, sections, ui, cv), `context/PortfolioDataContext.tsx`, `lib/` (adapters, assets, localize), `hooks/`, `i18n/` (`locales/en`, `locales/es`)
- `public/data/` offline fallback JSON; `scripts/` (CV PDFs, static snapshot, fallback refresh); `e2e/` (Playwright)
- `.github/workflows/deploy.yml`
- Default branch: `main`; the local checkout may be behind it or on an old feature branch, check first.

## Commands (from `package.json` and CI; not run when writing this file)
CI uses Node 20.
- Install: `npm ci`
- Dev server: `npm run dev`
- Lint: `npm run lint`
- Unit tests: `npm test`
- Build (type check, CV PDFs, Vite): `npm run build`
- E2E: `npx playwright install chromium` once, then `npm run build` and `npm run test:e2e`

The build calls the live API (falls back to `public/data/`) and checks project assets online; `PORTFOLIO_ASSETS_CHECK=0` skips that check.

## Conventions
- English in code, comments, docs, commits and PRs. UI text exists in both `en` and `es`.
- Regenerate `public/data/*.json` with `npm run refresh-fallback`; do not hand-edit it.
- If the shape of the cached data changes, bump `CACHE_KEY` in `PortfolioDataContext.tsx`.
- `public/cv/` is generated and git-ignored.
- Accessibility: keep keyboard access and reduced-motion support; CI fails on serious axe violations.
- Markdown from project repositories is untrusted: keep it sanitized with DOMPurify.

## Do not
- Do not push or merge to `main`, or dispatch the Pages workflow: both can deploy the live site.
- Never put a secret in `.env` or in a `VITE_` variable: the repository and the bundle are public.
- Do not commit `.claude/settings.local.json`.
- No private information (content is public) and no local machine paths.

## Owner only
Merges to `main`, Pages and repository settings, secrets (Doppler), and changes to live portfolio data (career-api-worker). Commit or push only when asked, with the configured git identity and no `Co-Authored-By` or other trailers.
