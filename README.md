# Raport Integrasi 2026

Source application for the integrated student report system.

## Stack
- React 19 + Vite 8 + TypeScript
- Existing server/API and Drizzle schema in `server/`, `api/`, and `db/`
- Build: `npm ci && npm run build`
- Type check: `npm run typecheck`
- Tests: `npm test`

## Important migration note
The application source is being staged for migration to Vercel + Supabase. The existing API bridge and environment-specific backend configuration must be reviewed and replaced before production deployment. No production database dump or secret credentials are included in this repository.

Student report workbooks and student personal data are deliberately excluded from this public repository. Import source data through a private, authenticated import workflow.

## Environment
Start from `.env.example` and configure secrets only in deployment environment settings. Never commit actual `.env` files or credentials.
