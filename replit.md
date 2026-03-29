# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── med-manager/        # IMMS React + Vite frontend
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts (single workspace package)
│   └── src/                # Individual .ts scripts, run via `pnpm --filter @workspace/scripts run <script>`
│       └── seed.ts         # Demo data seed for IMMS
├── pnpm-workspace.yaml     # pnpm workspace (artifacts/*, lib/*, lib/integrations/*, scripts)
├── tsconfig.base.json      # Shared TS options (composite, bundler resolution, es2022)
├── tsconfig.json           # Root TS project references
└── package.json            # Root package with hoisted devDeps
```

## Application: IMMS - Intelligent Multi-Family Medication Management System

A full-stack hackathon-grade medication management ecosystem.

### Features
- **Family Profiles**: Multiple members with personalized alert styles, quiet hours, caregiver escalation
- **Medication Management**: Per-member meds with dosage, form, stock tracking, high-risk flagging
- **Smart Schedules**: Per-medication timings, days-of-week, with-food flags
- **Dose Logging**: Mark doses taken/missed/skipped with source tracking (manual/voice/arduino/caregiver)
- **Context-Aware Alerts**: Missed dose → caregiver escalation, double-dose detection, low stock, unusual time
- **Smart Pillbox (Arduino)**: 28-compartment grid, send serial commands (BOX:N:OPEN/CLOSE/LED_RED/LED_GREEN/BUZZ_ON etc.)
- **Family Dashboard**: Compliance rings, today's schedule, unresolved alerts panel
- **Safety Engine**: Double-dose detection, high-risk conflict flagging, unusual time detection
- **Refill Tracking**: Daily usage rate, depletion prediction, refill request workflow
- **Voice Assistant**: Natural language command processing (query status, log dose, pause reminders)
- **Dose Trends**: 30-day compliance chart per member

### Pages
- `/` — Dashboard
- `/members` — Family member management
- `/medications` — Medication list per member
- `/schedules` — Weekly schedule grid
- `/doses` — Dose log with filters
- `/pillbox` — Arduino smart pillbox control (7x4 grid, LED/open/buzzer commands)
- `/alerts` — Alert center with severity badges + resolve
- `/safety` — Safety check runner
- `/refills` — Refill status + request flow
- `/voice` — Voice assistant interface

### Arduino Serial Protocol
Commands sent to Arduino take the form: `BOX:{n}:{ACTION}` or `BOX:{n}:{ACTION}:{duration}s`
- `BOX:3:OPEN` — open compartment 3
- `BOX:3:CLOSE` — close compartment 3
- `BOX:3:LED_GREEN` — turn LED green (dose ready)
- `BOX:3:LED_RED` — turn LED red (wrong compartment)
- `BOX:3:BUZZ_ON` — start buzzer
- `BOX:3:RESET` — reset all states

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references. This means:

- **Always typecheck from the root** — run `pnpm run typecheck` (which runs `tsc --build --emitDeclarationOnly`). This builds the full dependency graph so that cross-package imports resolve correctly. Running `tsc` inside a single package will fail if its dependencies haven't been built yet.
- **`emitDeclarationOnly`** — we only emit `.d.ts` files during typecheck; actual JS bundling is handled by esbuild/tsx/vite...etc, not `tsc`.
- **Project references** — when package A depends on package B, A's `tsconfig.json` must list B in its `references` array. `tsc --build` uses this to determine build order and skip up-to-date packages.

## Root Scripts

- `pnpm run build` — runs `typecheck` first, then recursively runs `build` in all packages that define it
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly` using project references

## Packages

### `artifacts/api-server` (`@workspace/api-server`)

Express 5 API server with full IMMS route coverage.

- Entry: `src/index.ts` — reads `PORT`, starts Express
- Routes: `family-members`, `medications`, `schedules`, `doses`, `alerts`, `pillbox`, `dashboard`, `safety`, `refills`, `voice`

### `artifacts/med-manager` (`@workspace/med-manager`)

React + Vite frontend with full IMMS UI.

### `lib/db` (`@workspace/db`)

Database schema tables:
- `family_members` — member profiles
- `medications` — per-member medications
- `schedules` — medication schedules
- `doses` — dose log
- `alerts` — system alerts
- `pillbox_boxes` — box assignments
- `pillbox_command_log` — Arduino command history
- `refill_requests` — refill requests

Production migrations are handled by Replit when publishing. In development, we just use `pnpm --filter @workspace/db run push`.

### `scripts` (`@workspace/scripts`)

- `seed` — seeds demo family (Alice, Grandma Rose, Dad) with medications and 7-day dose history
