<div align="center">

# AI Task Supervisor

**Turn messy to-do lists into a prioritized, actionable daily plan — powered by LLMs.**

An MVP that parses natural-language tasks, places them on the **Eisenhower Matrix**,
and produces an ordered execution plan for the day.

</div>

---

## ✨ What it does

Type something messy like _"email Sarah about the Q3 report tomorrow"_. The app:

1. **Parses** the sentence with GPT-4o-mini into a clean task: title, description, deadline, urgency (1–10) and importance (1–10).
2. **Classifies** it onto an Eisenhower Matrix quadrant (Do Now / Schedule / Delegate / Eliminate).
3. **Sorts** tasks by a priority score (urgency × importance + deadline proximity bonus).
4. Optionally generates **actionable next steps** (feature-flagged).
5. Tracks **AI token usage** per user against daily quotas — so cost stays under control.

> The full product spec, user stories, non-functional requirements and database schema live in [`requirements.md`](./requirements.md).

## 🧱 Tech stack

| Layer | Technology |
|------|------------|
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind CSS, Shadcn UI, Framer Motion, Recharts |
| Backend | Next.js API Routes (Node.js) |
| Database & Auth | Supabase (PostgreSQL + GoTrue, SSR sessions) |
| AI | Vercel AI SDK + OpenAI (gpt-4o-mini), Zod structured output |
| Analytics | PostHog |
| Testing | Vitest + Testing Library |
| Deployment | Vercel (with Cron Jobs) |

## 🏗️ Architecture

```
app/
  api/
    tasks/          # CRUD + NLP parsing of tasks
    ai/             # prioritize + suggest endpoints
    admin/          # feature flags, stats, data export
    cron/           # sustainability monitor (daily cron)
    feedback/csat/  # micro-survey responses
  dashboard/        # Eisenhower matrix + daily plan UI
  admin/            # admin dashboard
  login/ signup/
components/
  dashboard/        # MatrixGrid, NLPInput, DailyPlan, SuggestionPanel, ...
lib/
  ai/               # parse-task.ts, prioritize.ts, suggest.ts, daily-optimizer.ts
  supabase/         # server + browser clients
  sustainability-monitor.ts
  types.ts
supabase/migrations/  # SQL schema (001_initial_schema.sql)
tests/               # unit + integration (Vitest)
```

### Key design choices

- **Eisenhower quadrant** computed with a deterministic threshold (`urgency >= 6 && importance >= 6 → Q1`) — see [`lib/ai/prioritize.ts`](./lib/ai/prioritize.ts).
- **Priority score** = `urgency × 0.4 + importance × 0.6` + a deadline-proximity bonus (max +3 for same-day, decays to 0 at 14 days).
- **Feature flags** gate all AI calls, so expensive features can be toggled off from the admin dashboard during traffic spikes.
- **Token tracking**: every AI call records `prompt_tokens` / `completion_tokens` in `ai_insights` and rolls up into a daily `usage_logs` table, enforced against a per-user `quota_tasks_per_day`.
- **Sustainability kill-switch**: a daily Vercel cron checks a 90-day profitability condition; if unmet it flips a `project_sunset` flag and surfaces an alert.

## 🚀 Getting started

**Prerequisites:** Node.js 18+, a [Supabase](https://supabase.com) project, an [OpenAI](https://platform.openai.com) API key.

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env.local
#   fill in NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY,
#   SUPABASE_SERVICE_ROLE_KEY, OPENAI_API_KEY, ADMIN_SECRET, PostHog keys, etc.

# 3. Apply the database schema
#    Run supabase/migrations/001_initial_schema.sql in the Supabase SQL editor

# 4. Run the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The admin dashboard is at `/admin?secret=<ADMIN_SECRET>`.

### Environment variables

See [`.env.example`](./.env.example) for the full list, including Supabase keys, OpenAI key, the admin secret, PostHog keys, and the sustainability/cron secrets.

## 🧪 Testing

```bash
npm test          # run unit + integration tests once
npm run test:watch
```

Tests cover the deterministic core (`computeQuadrant`, `computePriorityScore`) and the NLP parse path (with the AI SDK mocked).

## ☁️ Deployment

Deploy to Vercel — the included [`vercel.json`](./vercel.json) configures the framework, region, security headers, and the daily sustainability cron. Set the same environment variables in your Vercel project settings.

## 📄 License

This project is currently unlicensed (all rights reserved). Add a license if you intend to share or reuse it.

<div align="center">
<sub>Built as an MVP — see <a href="./requirements.md">requirements.md</a> for the full spec.</sub>
</div>
