# Syllabus Center

Syllabus Center is a Next.js app for college students who start each term with a stack of syllabi and no single calendar. You upload a syllabus (PDF, Word, or plain text). The app extracts courses, meetings, assignments, exams, grading weights, and policies, then builds a week-by-week workload plan and optional study blocks. You can review and edit what it found, sync a dedicated Google Calendar, subscribe from Apple Calendar or Outlook through a private ICS feed, or push a class page into Notion.

The public repo is [jason4835/Syllabus-AI](https://github.com/jason4835/Syllabus-AI). The product name is Syllabus Center.

## Screenshots

### Landing page

![Syllabus Center landing page, with a headline, two buttons, and a static preview of a workload chart](docs/images/landing-hero.png)

**How to read this.** The left column is the call to action. The right column is a static illustration of a workload chart and a few upcoming items, not a live semester. The headline you see is one of two A/B variants the server assigns before the page is sent; the other leads with "Upload your syllabus." Clicking Demo or the green button opens the dashboard on a sample semester, with no Google account required.

### Demo dashboard: workload heatmap

![Demo dashboard heatmap for Fall 2026, weeks 1-17, with weeks 15-17 marked crunch and week 15 selected](docs/images/dashboard-heatmap.png)

**How to read this.** Each column is one week of the term, numbered 1-17, from August 24 through December 18, 2026. Bar height is estimated out-of-class hours, not a count of deadlines. Fill and pattern show the intensity band: Calm, Steady, Busy, or Crunch (hatched). A small triangle marks a week that also has a written warning.

This shot is the zero-config demo, captured on December 2, 2026 (America/New_York), so "This week" is week 15 (November 30 through December 6). That week is flagged because the planner estimates about 15.75 hours against a 15-hour weekly budget: 14 hours of scheduled study and 1.5 hours of due work (a history paper revision, a chemistry homework set, and a calculus problem set). Week 16 is the heaviest week in this sample, at 19 hours. The three bundled courses in this demo are HIST 310, CHEM 104, and MATH 221, with 37 extracted items and 20 scheduled study blocks.

A mid-October midterm week (week 7, about 5 hours) is also hatched. That band is raised by *relative* load (more than twice the median non-zero week), not because it exceeds the 15-hour budget. Hours, relative load, and clustered deadlines can all raise the band. See [The workload model](#the-workload-model).

## What it does

1. **Sign in with Google**, or try the demo with no account. One Google consent screen covers identity and calendar write access. The demo is a per-visitor sandbox seeded from three bundled syllabi in `fixtures/`.
2. **Upload a syllabus** as PDF, `.docx`, `.doc`, or `.txt`, up to 15 MB. The server extracts text in memory and does not keep the file.
3. **Review what it found.** Items with extractor confidence at or below 0.6 are flagged until you confirm or edit them. In the demo I ran, 7 of 37 items needed review. You can edit course details and term dates, add or delete items, and re-upload a syllabus with a choice to replace the old one.
4. **Get a semester plan.** Weeks are scored in estimated hours. Exams get spaced study blocks on a D-10, D-6, D-3, D-1 ladder, moved off class meeting times and capped at 4 hours per day by default. If a date later changes, the plan is rebuilt.
5. **Sync to Google Calendar.** Events go on a dedicated "Syllabus Center" calendar, not the primary calendar. Class meetings are recurring and skip holidays and breaks the syllabus names, and they stop after the last day of classes. Exams and quizzes are placed at their stated time for their stated length. You choose what is included (class meetings, recitations and labs, office hours, deadlines, study sessions). Office hours are off by default. A re-sync updates or removes events that no longer apply.
6. **Or subscribe from any calendar.** A private feed URL (https or `webcal:`) works with Apple Calendar, Outlook, or anything that takes a subscription. The token is the credential; you can reset it from the dashboard and the old link stops working immediately.
7. **Or get a Notion page per class.** A connected Notion workspace gets a hub, a finished class page, and Assignments and Study Sessions databases. Sync is one-way. See [docs/NOTION.md](docs/NOTION.md).
8. **Ask questions in plain language**, such as when to start studying for a midterm. With an OpenAI key, answers are grounded in the extracted plan. Without one, a deterministic matcher answers a few common questions from the same plan data.

Premium access past the first free course in a term is sold as a one-time Academic Term Pass (displayed as $5.99 when Stripe is not configured; the live amount is read back from the Stripe price). The term may be at most 183 days. Product rules are in [docs/TERM-PASS.md](docs/TERM-PASS.md). The demo term is created with four free slots (`number of fixtures + 1`) so the sample semester can load and you can still upload one more course.

## How a syllabus becomes a plan

**How to read this.** Follow the arrows from the file the student uploads to the three places the plan can appear. Everything from "parse" through "planner" happens on the server. The planner itself has no database and no network, except the optional chat call.

```mermaid
flowchart LR
  file["Syllabus file<br/>PDF, Word, or text"] --> text["Extract text"]
  text --> ai{"OPENAI_API_KEY<br/>set?"}
  ai -->|yes| model["OpenAI structured output<br/>default gpt-4o-2024-08-06"]
  ai -->|no, or the call fails| heur["Heuristic line parser"]
  model --> clean["Sanitize and post-process<br/>dates, meetings, breaks, weights"]
  heur --> clean
  clean --> store["Store: Course and Assessment rows<br/>Supabase or local JSON"]
  store --> plan["Pure planner<br/>week loads and study blocks"]
  plan --> dash["Dashboard"]
  plan --> cal["Google Calendar or ICS feed"]
  plan --> notion["Notion class page"]
  plan --> chat["Chat: plan data plus the question"]
```

A failing model call is not fatal. The app falls back to the heuristic parser and says so in the warning list, except when the reader is busy (rate-limited): that case asks the student to retry rather than silently downgrade. Scanned or image-only PDFs are rejected with a clear message; there is no OCR pass.

## Architecture

**How to read this.** Boxes are layers, not deploy units. Route handlers never open a database. They talk to `store`, which picks the Supabase driver or the local JSON driver from the environment. `src/lib/types.ts` is the shared contract: parsing, storage, planning, calendar sync, Notion sync, and the UI all speak those types.

```mermaid
flowchart TB
  subgraph client ["Browser"]
    ui["Landing, dashboard panels, legal pages"]
    analytics["PostHog client<br/>autocapture and replay off"]
  end

  subgraph server ["Next.js App Router"]
    mw["middleware.ts<br/>anonymous visitor id"]
    routes["Route handlers in src/app/api"]
    session["Signed HMAC session cookie"]
    parse["src/lib/parse"]
    planlib["src/lib/plan"]
    gcal["src/lib/google"]
    ntn["src/lib/notion"]
    store["src/lib/store facade"]
  end

  subgraph data ["Persistence"]
    local[".data/db.json<br/>or DATA_DIR volume"]
    sb["Supabase Postgres"]
  end

  subgraph external ["External APIs, all server-side"]
    openai["OpenAI"]
    google["Google OAuth and Calendar"]
    notionapi["Notion"]
    stripe["Stripe Checkout and webhooks"]
    resend["Resend, for operator alerts"]
  end

  ui --> routes
  analytics -. optional .-> routes
  mw --> ui
  routes --> session
  routes --> store
  routes --> parse
  routes --> planlib
  routes --> gcal
  routes --> ntn
  parse --> openai
  planlib --> openai
  gcal --> google
  ntn --> notionapi
  routes --> stripe
  store --> local
  store --> sb
  routes --> resend
```

Two design choices that show up everywhere:

- **Dates stay strings.** A syllabus says "2026-10-14" with no timezone. The app keeps dates as `YYYY-MM-DD` and times as `HH:MM` down to the database columns, so a deadline is not shifted by a UTC conversion.
- **The planner is pure.** `src/lib/plan` takes data in and returns a plan. The clock and timezone are injectable, which is what makes the workload tests possible.

Deeper maps of the same code: [docs/ONBOARDING.md](docs/ONBOARDING.md) (how a request flows), [docs/API.md](docs/API.md) (every route), [docs/DEPLOY.md](docs/DEPLOY.md) (production).

## How the AI parts work

There are two model calls, with different defaults, because they have opposite economics. Parsing is rare and long. Chat is frequent and short. Each has its own env var, with a shared `OPENAI_MODEL` fallback if you still have one set.

### Syllabus extraction

- **When:** `POST /api/upload`, when `OPENAI_API_KEY` is set and the caller did not ask for the offline path. The demo seeds always use the offline path, so opening the demo does not call the model.
- **Default model:** `gpt-4o-2024-08-06`, overridable with `OPENAI_PARSE_MODEL`.
- **What is sent:** the extracted text of the syllabus, plus a long system prompt that tells the model to copy dates and weights from the document, not invent them. The student's Google profile, email, and tokens are not sent.
- **How the result is constrained:** the model must return structured output that matches a Zod schema mirroring `ParsedSyllabus`. Dates, times, confidence scores, and meeting days are checked again in code after the response arrives. Meeting weekdays are parsed from the syllabus's own day text, because the model has been observed to index Monday as 0.
- **Limits:** text is chunked around 90,000 characters with overlap, up to 4 chunks. Uploads are paced to `OPENAI_TPM` (default 30,000 tokens per minute) and will wait up to a minute for budget. A 429 after that is reported as "busy," not as a heuristic parse. The output is only as good as the document: a missing date stays null rather than being guessed.

### Chat

- **When:** `POST /api/chat`, when `OPENAI_API_KEY` is set.
- **Default model:** `gpt-4o-mini`, overridable with `OPENAI_CHAT_MODEL`.
- **What is sent:** the student's question, up to six earlier turns, a system prompt, and a compact serialization of the already-extracted plan (course names, titles, dates, weights, scheduled study sessions). The original syllabus text is not resent. Email and Google tokens are not sent.
- **Limits:** the model is told to use only dates that appear in that plan data. This is an instruction, not a guarantee. If the key is missing or the call fails, a local matcher answers a handful of common questions from the same plan. I tried the local path with "When should I start studying for the Calc midterm?" On December 2, 2026 it answered about MATH 221 Midterm Exam 2 (November 18), which was already two weeks past, rather than a still-upcoming exam. The fallback is useful and clearly labeled in the UI as basic; it is not a full study coach.

## The workload model

Hours for one item:

```
hours = baseHours(kind) * clamp((weight / referenceWeight) ^ 0.7, 0.5, 2.5)
```

If the syllabus states no weight, the scale is 1.0 (missing information, not a free item). A 0.5-hour floor applies. Base hours are a published prior for a typical 3-4 credit undergraduate course, then adjusted by grade weight:

| Kind | Base hours | Reference weight |
|---|---:|---:|
| Exam | 8 | 15% |
| Project | 12 | 20% |
| Presentation | 5 | 10% |
| Assignment | 3 | 5% |
| Lab | 2.5 | 5% |
| Quiz | 1.5 | 3% |
| Reading | 1 | 2% |
| Other | 2 | 5% |

The week intensity band is a fraction of a 15-hour weekly budget (roughly 2 hours per credit on a 12-15 credit load): Calm up to 35%, Steady up to 70%, Busy up to 100%, Crunch above 100%. A second pass can raise the band when a week is more than 1.25x (Busy) or 2x (Crunch) the median non-zero week, which is why a 5-hour midterm week can still show as Crunch in a mostly quiet term. The dashboard explains the number next to the bar.

Study blocks are back-scheduled from the due date, defaulting to 9:00-21:00 local time, 0.5-2.5 hours per block, and 4 hours per day. A block is not placed on top of a class, in the past, or past the daily cap; if the preferred day is full, it moves and the rationale says so. The student's IANA timezone is captured on first dashboard load and used so "today" is their calendar day, not the server's.

## Run it locally

These commands were run on this checkout.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and click **Demo**. With no `.env.local` at all, the app boots in demo mode: heuristic parsing, local JSON storage, and a dry-run calendar sync that reports what it would create. I confirmed `GET /api/health` returns `status: "ok"` with all external capabilities off, and `GET /api/config` returns `demoMode: true`, `openaiReady: false`, `googleReady: false`, and `billing.ready: false`.

To reset the demo, delete `.data/` (or your `DATA_DIR`) and reload.

```bash
npm run typecheck   # tsc --noEmit; this passed
npm test            # vitest run; see Testing for the one failure mode
npm run build       # next build; this passed
```

There is no API key you need on day one. Copy `.env.example` to `.env.local` and fill in only what you are working on. Each capability degrades on its own: an OpenAI key with no Google credentials gives real extraction and a dry-run calendar sync.

If you are new to the code, start with [docs/ONBOARDING.md](docs/ONBOARDING.md).

## Environment variables

Names only. Meanings and setup are in `.env.example` and [docs/DEPLOY.md](docs/DEPLOY.md). In production, `SESSION_SECRET` (at least 32 characters) is required, plus durable storage: either `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`, or a volume mounted at `DATA_DIR`. `GET /api/health` reports `degraded` when those are missing in production. Without `APP_URL` in production, absolute URLs (including the calendar feed, which carries the feed token) are built from request headers, which a client can forge on a host that does not overwrite them.

| Variable | Unlocks |
|---|---|
| `OPENAI_API_KEY` | Model extraction and model-backed chat. Without it, both use local fallbacks. |
| `OPENAI_PARSE_MODEL` | Parse model. Default `gpt-4o-2024-08-06`. |
| `OPENAI_CHAT_MODEL` | Chat model. Default `gpt-4o-mini`. |
| `OPENAI_MODEL` | Shared fallback for both of the above, for older deployments. |
| `OPENAI_TPM` | Tokens-per-minute budget used to pace uploads. Default 30000. |
| `OPENAI_GLOBAL_BURST_CAP` / `OPENAI_GLOBAL_DAILY_CAP` | Process-wide caps on model calls. Defaults 120/minute and 5000/day. In-memory, so on serverless they are per instance. |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI` | Google sign-in and real calendar writes. Redirect default: `http://localhost:3000/api/auth/callback`. |
| `NOTION_CLIENT_ID` / `NOTION_CLIENT_SECRET` / `NOTION_REDIRECT_URI` | Notion OAuth and page sync. Redirect default: `http://localhost:3000/api/notion/callback`. |
| `STRIPE_SECRET_KEY` / `STRIPE_WEBHOOK_SECRET` / `STRIPE_TERM_PASS_PRICE_ID` | Academic Term Pass checkout. All three must be set or the paywall shows "not configured" and the rest of the app keeps working. |
| `STRIPE_PUBLISHABLE_KEY` | Unused by the server today; reserved for a possible client-side Stripe element. |
| `STRIPE_TERM_PASS_PRICE_ID_HIGHER` | Second arm of the price A/B test. Unset means the test is off. |
| `SESSION_SECRET` | Signs the session cookie. Required in production; the dev fallback is a published constant. Generate with `openssl rand -hex 32`. |
| `APP_URL` | Public origin with no trailing slash, used to build absolute URLs. Set this in production. |
| `DATA_DIR` | Directory for the JSON store (`$DATA_DIR/db.json`). Single instance only. |
| `SUPABASE_URL` / `SUPABASE_SERVICE_ROLE_KEY` | Postgres instead of local JSON. Run `supabase/schema.sql` first. The service-role key is server-only and must not get a `NEXT_PUBLIC_` prefix. |
| `ADMIN_EMAILS` | Comma-separated Google addresses that may open `/admin`. Unset means the page 404s for everyone. |
| `NEXT_PUBLIC_POSTHOG_KEY` / `NEXT_PUBLIC_POSTHOG_HOST` | Funnel charts. A/B assignment still runs without them. Use the project key, never a personal API key. |
| `RESEND_API_KEY` / `ALERT_EMAIL_TO` / `ALERT_EMAIL_FROM` | Operator email alerts for failures worth acting on, throttled to one per event per hour. |
| `NODE_ENV` | Set by Next.js. Production refuses to boot sessions without a real `SESSION_SECRET`. |

## Project structure

```
src/
  app/
    page.tsx             Landing (hero copy is A/B tested)
    dashboard/           Upload, upcoming, heatmap, roadmap, sync, chat
    admin/               Operator metrics, gated by ADMIN_EMAILS
    privacy/ terms/      Privacy policy and terms
    api/                 Route handlers; see docs/API.md
  middleware.ts          One anonymous visitor id, for landing-page bucketing
  instrumentation.ts     Server errors thrown outside a route's own try
  components/            Dashboard panels, landing, UI primitives
  lib/
    types.ts             Domain contract shared by every layer
    session.ts           Signed HMAC cookie sessions
    demo.ts              Per-visitor sandbox and fixture seeding
    ratelimit.ts         Per-user, per-IP, and global caps
    store/               Supabase driver + local JSON driver
    parse/               Text extraction, model call, heuristic fallback
    plan/                Workload model, study scheduler, chat
    calendar/            Event shapes and the ICS feed
    google/              OAuth and idempotent Calendar sync
    notion/              OAuth, hub, and idempotent page sync
    terms.ts             Academic Term Pass rules
    stripe.ts            Checkout Sessions and webhook verification
    analytics.ts         Server events
    analytics-client.ts  Browser events; autocapture and replay off
    experiments.ts       A/B assignment by a server-side hash
    health.ts            What GET /api/health reports
    alerts.ts            Operator emails
supabase/schema.sql      Postgres DDL with RLS
fixtures/                Three sample syllabi used by demo mode
docs/                    ONBOARDING, API, DEPLOY, TERM-PASS, NOTION
```

## Testing

`npm test` runs Vitest on `src/**/*.test.ts`. There are 184 tests in 14 files: unit tests for the planner, term-pass rules, pricing, experiments, alerts, metrics, schools, and API-level tests for terms, checkout, and the Stripe webhook.

On this Linux checkout the result was **130 passed, 40 failed, 14 skipped**. Every failure was the same error: `EACCES: permission denied, mkdir '/private'`. Five test files hardcode a macOS scratch path under `/private/tmp/claude-501/...` as `DATA_DIR`. I did not change those files. The 130 tests that do not write there passed, including the 60 tests in `src/lib/terms.test.ts`. `npm run typecheck` and `npm run build` both completed successfully.

I also ran the dev server with no secrets, opened the demo, and called `/api/health`, `/api/config`, `/api/courses`, `/api/plan`, and `/api/terms` against the seeded sandbox. The figures in the heatmap caption come from those responses.

## Privacy and data handling

The in-app policy is at `/privacy`. These points are ones I could check in the code:

- **The uploaded file is not stored.** `POST /api/upload` reads the bytes into memory, parses them, and saves structured `Course` and `Assessment` rows. I did not find a path that writes the original PDF or Word file to disk or to the store. If a paywall or duplicate-course check needs a retry, the *parsed* result can be stashed as a pending upload, not the file.
- **OpenAI sees syllabus text and plan data, not the Google account.** Extraction sends document text. Chat sends the question and the extracted plan. The privacy page and the call sites agree that email, profile, and tokens are not included.
- **Google Calendar access is used to create and update a secondary calendar named "Syllabus Center."** The app is not written to edit the primary calendar. A refresh token is stored server-side when the student grants calendar access.
- **Analytics is optional and narrow.** `src/lib/analytics-client.ts` turns off autocapture and session replay, identifies only by account id, and honors Do Not Track and Global Privacy Control. With no `NEXT_PUBLIC_POSTHOG_KEY`, the client is a no-op.
- **The calendar feed URL is a secret.** Anyone who has it can read the feed. It is resettable; the previous token stops working immediately. The feed is rate-limited per token.
- **Account deletion is built in.** `DELETE /api/me` erases the account, courses, assessments, and connection records, and clears the session. It never deletes Notion pages. It removes the Google "Syllabus Center" calendar only if the student ticks that box.

## Known limitations

- Scanned or image-only PDFs are rejected. There is no OCR pass.
- The heuristic parser (demo mode, or when OpenAI is unreachable) reads at most one dated item per line. A schedule row that lists two deliverables will lose one. The model path handles those. Keep this in mind if you edit the bundled fixtures.
- Notion sync is one-way and updates row properties on re-sync, never a class page's body. Notion's API cannot create Calendar views; adding one is a click in the Assignments database. Deleting a course here never deletes anything in Notion. See [docs/NOTION.md](docs/NOTION.md).
- Sessions are a signed cookie, not a full auth provider. The app fails closed on a tampered cookie and refuses to run in production without a real `SESSION_SECRET`. It does not provide org accounts, MFA, or account recovery.
- The volume-backed JSON store is single-instance: one file guarded by an in-process lock. Two replicas sharing a volume would overwrite each other. Use Supabase before scaling out.
- Rate limits are held in memory, so on serverless they are per instance and reset on a cold start. They make casual abuse annoying rather than free. The real spend ceiling is the hard limit on the OpenAI account. Demo visitors are also capped by IP (3 uploads per 10 minutes, 8 per day) so minting a new sandbox cannot bypass the per-user caps.
- When a syllabus states no term dates, week numbering is inferred from its term label (for example, "Fall 2026" as a late August start) and the heatmap says so. With neither dates nor a label, weeks are anchored to the first deadline. In the demo I ran, term bounds came from the syllabi themselves (`term.source` was `"syllabus"`).
- A syllabus that lists several sections is treated as listing all of them. The app asks which section you are in before adding any class meeting, and does not guess.
- "No class" days come only from what the syllabus states. A syllabus that never mentions breaks gets a class event every week of the term.
- Calendar events use each user's browser-reported timezone, captured on first dashboard load. A user who signs in and never opens the dashboard before syncing would get the server's zone.
- Chat with no API key is a small deterministic matcher, not the model. It can pick a past exam when several items match the question.
- Five Vitest files currently hardcode a machine-local `/private/tmp/...` path, so `npm test` is not portable to Linux as written.

## License

Copyright 2026 Jason Paz. Licensed under the [GNU Affero General Public License v3.0](LICENSE).

In plain terms:

- You may read it, fork it, modify it, run it yourself, and contribute back.
- You must release your source under the same license if you distribute a modified version or run one as a network service. That network clause is the difference between AGPL and GPL: this is a hosted app, so "I only run it, I don't ship it" would otherwise be a way around the license.
- The idea is not covered. Copyright protects this code, not the concept of turning a syllabus into a calendar. Build your own; do not take this one closed-source.

If you deploy a modified copy, AGPL section 13 requires that your users can get your source. The footer's "Source" link is how this deployment satisfies that. If you fork it, point that link at your repository.

Want to use it under different terms? The copyright is held by Jason Paz, who can dual license it. Open an issue.
