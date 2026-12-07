# Raport Integrasi 2026

This repository contains the Raport Integrasi 2026 application migration workspace.

## Frontend
React 19 + Vite 8 + TypeScript. The initial migration frontend is in `src/`.

## Database
The new Supabase PostgreSQL project is provisioned separately. Schema and data migrations are being added under `supabase/migrations/`.

## Data protection
Student workbook files and personally identifiable student data are excluded from this public repository. The roster should be uploaded only through a private authenticated import process.

## Current status
- UI starter scaffold committed.
- Database baseline is prepared in Supabase.
- Existing application source has not yet been fully adapted to the new Supabase API/auth layer.
- Production deployment is pending Vercel project creation permission.
