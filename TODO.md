# Find-your-Stay — 5-Day Improvement Backlog

Tailored hygiene and feature roadmap based on the current Next.js (`app/`, `components/`) and Express + MySQL (`backend/`) codebase.

## Day 1 — Documentation & Local Setup
- [ ] Replace the boilerplate v0/Next.js `README.md` with project-specific setup instructions covering both the Next.js frontend (`:3000`) and the Express backend (`backend/server.js`, `:5000`).
- [ ] Document the MySQL schema (`findyourstay` database, `stays`, `stay_prices`, favorites, reviews, and call-log tables) and local seed/startup commands.
- [ ] Document required environment variables (`SERP_API_KEY`, `RAPIDAPI_KEY`, `AMADEUS_API_KEY`, `AMADEUS_SECRET`, `DB_*`, `NEXT_PUBLIC_API_URL`, and `MESH_*`).

## Day 2 — Environment & Secret Hygiene
- [ ] Move hardcoded MySQL credentials in `backend/db.js` to environment variables (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`).
- [ ] Untrack `backend/.env` from git (`git rm --cached backend/.env`), rotate any exposed credentials, and provide a `backend/.env.example`.
- [ ] Replace hardcoded `http://localhost:5000` API URLs in `app/page.tsx`, `app/favorites/page.tsx`, and `app/stays/[id]/page.tsx` with `process.env.NEXT_PUBLIC_API_URL`.

## Day 3 — TypeScript & Auth Integration
- [ ] Remove `typescript.ignoreBuildErrors: true` from `next.config.mjs` and resolve any surfaced type errors with `npx tsc --noEmit`.
- [ ] Replace `any` types in `app/stays/[id]/page.tsx` (`stay`, `prices` items) with shared TypeScript interfaces matching backend responses.
- [ ] Wire `userId` in `app/page.tsx` search requests to `AuthContext` instead of the temporary `userId=1` fallback.

## Day 4 — Natural-Language AI Search (Mesh API)
- [ ] Add a Mesh API service in `backend/services/` using `MESH_API_KEY` and `MESH_BASE_URL` from `.env.example` (kept server-side only).
- [ ] Extend `backend/controllers/searchController.js` (`GET /api/search`) to parse natural-language queries (city, budget, rating, amenities) into structured filters with graceful fallback to SQL `LIKE` search.
- [ ] Update `components/search-bar.tsx` to support conversational stay queries and display parsed filter chips.

## Day 5 — Backend Cleanup & Automated Tests
- [ ] Deduplicate `dotenv.config()` and the duplicate `/api/favorites` route mount in `backend/server.js`, and reconcile `backend/routes/stays.js` vs `backend/routes/stayRoutes.js`.
- [ ] Remove unused frontend packages (`leaflet`, `react-leaflet`, `clsx`, `tailwind-merge`) from `backend/package.json` and standardize on one root lockfile (`package-lock.json` or `pnpm-lock.yaml`).
- [ ] Add unit/integration tests for backend utilities (`backend/utils/normalizeHotel.js`, `deduplicateHotels.js`, `callLimit.js`) and smoke tests for frontend pages.
