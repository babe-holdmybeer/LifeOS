# LifeOS (Meridian)

A private life-management dashboard: habits, nutrition, sleep, journal, goals, calendar and budget in one place, with an AI coach that answers from your own data.

The repository is called LifeOS. The app itself carries the name **Meridian**.

**Stack:** Next.js 16 · React 19 · TypeScript · Supabase (Postgres, Auth, Storage) · Tailwind CSS · Gemini API · Recharts · Web Push

![Today page with the daily score, health tiles and habit check-ins](docs/screenshots/today.png)

| Analytics | Goals |
|---|---|
| ![Analytics page with score trend, averages and correlations](docs/screenshots/analytics.png) | ![Goals page with milestones and progress bars](docs/screenshots/goals.png) |

*Screenshots show made-up sample data.*

## What it does

| Area | Features |
|---|---|
| **Daily tracking** | Habits with streaks and custom schedules, sleep, water, fasting, meditation, workouts |
| **Nutrition** | Calorie and macro targets, food log, product search through Open Food Facts |
| **Planning** | Goals with milestones, to-dos, calendar with ICS import, monthly budget |
| **Reflection** | Morning and evening journal, mood, progress photos, daily recap |
| **Analytics** | Trends, heatmaps, habit comparison, correlations between metrics, data export |
| **Health data** | Fitbit sync through the Google Health API, optional cycle tracking |
| **Footprint** | Carbon estimates for travel, energy, food and purchases |
| **Friends** | Share selected habits and compare on a leaderboard |

It also has push reminders, a PIN lock, a dark theme, and an English, German and Hindi interface.

## The AI coach

The coach uses Gemini function calling. The main design decisions:

- **It reads, you decide.** The model can query your data, but it can only *propose* a new habit, goal, calorie target or meal. Nothing is saved until you confirm it.
- **Numbers come from the database.** The coach is instructed to state only figures returned by a tool, and to say so when data is missing.
- **Tool calls run in the app, not in the SDK.** Each one uses the signed-in user's session and is capped per request.
- **Rate limits live in Postgres.** Per-minute and per-day limits need no extra infrastructure.

## Privacy and security

- Row Level Security is enabled on all 33 database tables.
- Friends can only see habits that were explicitly shared.
- The service worker never caches personal data. Without a connection, the app shows an offline page.

## Run it locally

You need Node.js 22, a [Supabase](https://supabase.com) project and, for the coach, a Gemini API key.

```bash
git clone https://github.com/babe-holdmybeer/LifeOS.git
cd LifeOS
npm install
cp .env.example .env.local

npx supabase link
npx supabase db push

npm run dev
```

Then open http://localhost:3000.

| Variables | Needed for |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY` | The app itself |
| `GEMINI_API_KEY` | AI coach |
| `VAPID_*`, `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `CRON_SECRET` | Push reminders and scheduled jobs |
| `GOOGLE_HEALTH_*` | Fitbit sync |
| `CLIMATIQ_API_KEY` | Carbon estimates |
| `NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_*` | Error monitoring |

## Tests

```bash
npm test          # unit tests (Vitest)
npm run test:e2e  # end-to-end tests (Playwright)
npm run lint
```

The unit tests cover the calculation logic, for example habit completion, correlations, budgets and carbon summaries.

## Project structure

```text
src/app/(app)       pages for each area, with their server actions
src/app/api         calendar, export, Fitbit and scheduled-job endpoints
src/lib/ai          coach: system prompt, tools, Gemini loop, rate limits
src/lib/services    data access per area
supabase/migrations database schema and access policies
e2e                 Playwright tests
```

## Limits

LifeOS is a personal project and not a medical app. Calorie targets, cycle predictions and carbon figures are estimates.
