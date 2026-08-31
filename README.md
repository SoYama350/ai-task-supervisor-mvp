<div align="center">

# AI Task Supervisor

**Turn a messy to-do list into a prioritized, actionable daily plan — powered by LLMs.**

An MVP that parses natural-language tasks, places them on the **Eisenhower Matrix**,
and produces an ordered execution plan for the day.

<p>
  <img src="https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=nextdotjs" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/AI%20SDK-Vercel-000?style=flat-square" />
  <img src="https://github.com/SoYama350/ai-task-supervisor-mvp/actions/workflows/ci.yml/badge.svg" alt="CI" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" />
</p>

**Live demo:** ⏳ *placeholder — add your Vercel URL here when deployed.*

</div>

---

## ✨ What it does


Type something messy like _"email Sarah about the Q3 report tomorrow"_. The app:

1. **Parses** the sentence with GPT-4o-mini into a clean task: title, description, deadline, urgency (1–10) and importance (1–10).
2. **Classifies** it onto an Eisenhower Matrix quadrant (Do Now / Schedule / Delegate / Eliminate).
3. **Sorts** tasks by a priority score (urgency × importance + deadline proximity bonus).
4. Optionally generates **actionable next steps** (feature-flagged).
5. Tracks **AI token usage** per user against daily quotas — so cost stays under control.

> The full product spec, user stories, non-functional requirements and database schema live in [`requirements.md`](./requirements.md.

---

---

## 🎯 Why I built it

I kept a daily to-do list in a chaotic Notes file: half the entries were vague ("Sarah Q3"), deadlines went unenforced, and important-but-not-urgent tasks (exercise, planning) never got done. I wanted a tool that understood a fuzzy sentence the way a person would — not a rigid "title + date" form — and then made the *judgment calls* for me: what's actually important today. This MVP is built for anyone whose problem is **input friction + triage**, not a lack of apps.



## ⚖️ Key decisions & tradeoffs

**1. Vercel AI SDK `generateObject` + Zod schema vs. raw OpenAI chat + regex parsing**
- **Chose**: `generateObject` with a Zod schema (`ParsedTaskSchema`) so the model emits typed JSON (`title`, `description`, `deadline`, `urgency` 1–10, `importance` 1–10) plus *usage token counts* right out of the SDK..
- **Why**: regex-parsing free-text LLM output was the obvious failure point — a model writes "deadline: tomorrow" then regex needs a dozen cases. With structured output,the model either conforms to the schema or the call fails loudly — no silent garbage lands in the DB..
- **What it cost**: bound to the Vercel AI SDK's model support; fine for this MVP,but it's a coupling I'd revisit if I needed raw streaming flexibility..



**2. Natural-language parsing vs. structured form input**
- **Chose**: an NLP input box over five separate fields..
- **Why**: the 30-second demo is "type the thing the way you'd actually say it" — the parsing *is* the product.A form would be easier to build but kills the happy path..
- **Cost**: the parser is the riskiest component,so it got unit tests earliest(see [Testing](#-testing)...



**3. Supabase(managed Postgres + GoTrue) vs. rolling my own auth**
- **Chose**: Supabase for storage,auth,RLS,in one..
- **Why**: MVP time-to-ship;writing password hashing,session rotation,and RLS from scratch is weeks,not days.It also gives me a migration path to Postgres-native tooling..
- **Cost**:less control over auth UX(magic links vs. custom flows);I stayed with standard SSR sessions to sidestep that pain..



**4. Deterministic quadrant logic vs. letting the LLM judge urgency/importance**
- **Chose**: LLM *extracts* the numbers;a deterministic `computeQuadrant` threshold (`urgency >=6 && importance >=6 → Q1-Do Now` decides the box..
- **Why**: AI is great at parsing ambiguity but lousy at consistent scoring — same task re-prompted gives different quadrants.The deterministic core is unit-tested,reproducible,and cheap (no token cost per sort..
- **Cost**:simple thresholds can misclassify edge cases(e.g.,urgency 5,importance 10);acceptable for an MVP,and I'd A/B a learned scorer later..



**5. Token usage tracking + daily quotas + kill-switch vs. unlimited AI**
- **Chose**:every AI call logs `prompt_tokens`/`completion_tokens`,rolled up into daily `usage_logs`,enforced against per-user `quota_tasks_per_day`,witha daily Vercel cron checking a 90-day profitability condition(`project_sunset` flag..
- **Why**:an AI app with no cost guardrails is a toy;this one can actually run unattended without surprise bills.("The dog ate my API bill" is not a growth strategy.)
- **Cost**:extra schema + cron surface;worth it — it doubles as a product insight(who actually uses AI daily?



## 💥 What failed / what I'd do differently

- **Token costs crept up during testing** as I hammered the parse endpoint.The fix was daily per-user quotas +the sustainability kill-switch cron — but I'd ship that *from day one* next time,instead of bolting it on after the fact..
- **The near-duplicate repo problem**:an earlier bare `ai-task-supervisor` repo predatesthis MVP.The MVP is the continued,cleaned-up version;(keep referring to the MVP repo;I recommend archiving the old one.)
- **No e2e tests**:unit + integration coverthe deterministic coreand parse path(AI SDK mocked>,but I'd add Playwright e2e for the matrix drag-drop + app-shell flows next iteration.(Vercel Cron was difficult to test locally too.)

## 🤖 How I used AI here

- **AI generated**:the parse/prompt scaffolding,form components(Shadcn boilerplate>,and initial dashboard layout — high-velocity grunt work..
- **I verified/overrode**:the Zod schema shapes(I constrained urgency/importance to 1–10 ints+ nullability rules*,the token-usage wiring(SDK returns usage only on certain paths — I read the docs+ asserted it in tests*,and every quadrant threshold after manual triage of ~40 sample tasks..
- **Why this split**:AI accelerated everything predictable;human judgment owned everything that determines correctness(schema,thresholds,cost,.Each is faster where the other is weak..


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

MIT — see [LICENSE](./LICENSE) for the full text.

<div align="center">
<sub>Built as an MVP — see <a href="./requirements.md">requirements.md</a> for the full spec.</sub>
</div>
