# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Contains **Ababil** — a full-stack footwear business management app.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite + Tailwind CSS (at `/`)
- **Backend**: Express 5 (at `/api`)
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Charts**: Recharts
- **Animations**: Framer Motion
- **Auth**: Token-based (custom), stored in localStorage

## Artifacts

- `ababil` — Frontend React+Vite app at `/`
- `api-server` — Backend Express API at `/api`

## Features

- **Inventory management** — Products (shoes & chappals) with CRUD, search, category filter
- **Sales/Billing** — Create sales with invoice, customer info, discount, payment method
- **Dashboard** — Summary stats, sales charts (last 30 days), category breakdown, top products, low stock alerts
- **Reports** — Daily, monthly, and profit & loss reports with charts
- **User Auth** — Admin/staff login (admin/admin123, staff1/staff123)
- **CSV Export** — Export products as CSV

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)

## Database Schema

- `users` — Admin/staff accounts
- `products` — Shoes & chappals inventory
- `sales` — Sales transactions with invoices
- `sale_items` — Line items per sale

## Default Credentials

- Admin: `admin` / `admin123`
- Staff: `staff1` / `staff123`

## Notes

- `lib/api-zod/src/index.ts` only exports from `./generated/api` (not `./generated/types`) to avoid duplicate exports
- API routes are in `artifacts/api-server/src/routes/`
