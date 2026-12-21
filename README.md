# Cue

Cue is a configurable Telegram reminder and automation engine with a visual conditions builder, built on Cloudflare Workers, Hono, and Cloudflare D1. Product behavior is assembled from reusable entities rather than scenario-specific presets.

## Tech Stack

- **Runtime & Web Framework:** TypeScript, [Hono](https://hono.dev/), Cloudflare Workers
- **Database:** Cloudflare D1 (SQLite) with SQL migrations (`schema.sql`, `drizzle/`)
- **Validation:** Zod
- **Testing & Tooling:** Vitest, Wrangler, GitHub Actions CI (Node.js 22)
- **Messaging:** Telegram Bot API (webhooks + inline/reply keyboard controls)

## Core Concepts

- **Reminder Definition** — a one-time or recurring schedule with Work Schedule, template, targeting, conditions and typed pause rules.
- **Reminder Run** — one recurrence-period execution with attempts, checklist state, pause/stop state and delivery history.
- **Work Schedule** — reusable built-in weekly schedule with multiple intervals per day, timezone and date exceptions.
- **Clients** — Telegram recipients.
- **Templates & aliases** — reusable messages using `{{client.name}}`, `{{deadline}}`, `{{remaining_count}}`, `{{reminder.name}}` and custom aliases.
- **Conditions Builder** — visual nested AND/OR groups with field/operator/value rules and workflow actions.
- **Completion tracking** — independent from the schedule type. When enabled, Cue creates a checklist and reminds only pending recipients until everything is done, the allowed time ends or the run is stopped.

## Architecture

```text
├── src/
│   ├── index.ts              # Hono HTTP router, REST API, Telegram webhook & cron tick
│   ├── domain.ts             # Condition tree evaluator, template renderer, rule actions
│   ├── schedule.ts           # Recurrence period keys, trigger windows, pause rules
│   ├── work-schedule.ts      # Weekly availability intervals & date exception resolver
│   ├── telegram-controls.ts  # Telegram inline & reply keyboard markup renderer
│   ├── db.ts                 # Cloudflare D1 bindings, query helpers, ID generator
│   └── ui.ts / ui-css.ts / ui-script.ts  # Embedded bilingual (EN/RU) web admin UI
├── tests/                    # Vitest unit tests (domain, schedule, work-schedule, controls)
├── schema.sql                # Base SQLite/D1 schema
├── drizzle/                  # Incremental SQL migrations
└── wrangler.jsonc            # Cloudflare Workers & D1 binding configuration
```

## Work Schedule

Cue does not require Google Calendar or another external calendar provider. The administration UI contains a calendar-style weekly editor. Drag across half-hour cells to define availability, for example:

- Monday–Friday `09:00–13:00` and `14:00–18:00`;
- Saturday/Sunday off;
- a specific holiday as a date exception;
- a special date with custom working intervals.

A Work Schedule is reusable and can be assigned to multiple reminders. Reminder trigger windows and Work Schedules are intentionally separate:

- trigger window answers **when Cue should evaluate a reminder**;
- Work Schedule answers **whether the current moment is allowed working time**;
- Conditions answer **whether actions should execute**.

Conditions expose:

- `schedule.isWorkingDay`
- `schedule.isWorkingTime`
- `schedule.currentTime`
- `schedule.weekday`
- `schedule.currentInterval`

## Quick Start

### Prerequisites

- Node.js 22+
- npm

### Local Development

1. Install dependencies:

   ```bash
   npm install
   ```

2. Configure local secrets by copying `.env.example` to `.dev.vars` (used by Wrangler locally; never commit real secrets):

   ```env
   TELEGRAM_BOT_TOKEN=
   TELEGRAM_WEBHOOK_SECRET=
   CRON_SECRET=
   APP_TIMEZONE=Asia/Qyzylorda
   ```

3. Initialize the local D1 database and start the dev server:

   ```bash
   npm run db:local
   npm run dev
   ```

4. For deployment, set your D1 `database_id` in `wrangler.jsonc`, configure Worker secrets (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `CRON_SECRET`), and run:

   ```bash
   npm run deploy
   ```

## Testing & Verification

```bash
npm run build   # TypeScript type-check (tsc --noEmit)
npm test        # Run Vitest unit test suite
```

## API & Runtime

### Key Endpoints

- `GET /` — web administration interface.
- `GET /health` — service health check.
- `GET /api/runtime/status` — runtime secret readiness and timezone status.
- `POST /api/telegram/webhook` — Telegram webhook (authenticated via `x-telegram-bot-api-secret-token`).
- `POST /api/cron/tick` — authenticated scheduler tick.
- `GET/POST/PUT /api/work-schedules` — Work Schedule configuration.
- `GET /api/runs` and run/checklist actions — operational control.

### Scheduler

Cue uses an authenticated tick endpoint instead of an infinite background loop:

```http
POST /api/cron/tick
Authorization: Bearer <CRON_SECRET>
```

A one-minute cadence is a practical default. Each Reminder Definition decides whether it is actually due.

## Current Scope & Deployment Notes

The engine, adaptive reminder editor, visual Work Schedule editor, editable reminders/clients/messages, nested conditions builder, executable THEN/ELSE actions, Telegram-control renderer, delivery history, bot settings and manual run/checklist controls are implemented. The administration interface supports Russian and English, light and dark themes, searchable/filterable/paginated collections, guarded destructive actions and request loading states.

The hosted runtime requires `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, and `CRON_SECRET` before Telegram delivery can run, along with an external scheduler calling `/api/cron/tick` on a regular cadence.

If the administration interface is hosted behind owner-only access controls (such as ChatGPT Sites or Cloudflare Access), keep the webhook and scheduler endpoints exposed through a separate public integration worker (protected by `TELEGRAM_WEBHOOK_SECRET` and `CRON_SECRET`) or an explicit route-level authentication design rather than making the administration interface public.

Planned product-level extensions include application roles for shared deployments and event-triggered reminders fed by external integrations.
