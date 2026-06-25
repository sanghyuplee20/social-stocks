# Social Stocks - Software Requirements Document

## Project Overview

A real-time social stock intelligence platform that aggregates news and social media content by ticker symbol, tracked account, and topic. It surfaces trending trade ideas and delivers AI-curated summaries to help traders act fast on relevant information.

---

## Core Features

### 1. Symbol Feed
- User maintains a watchlist of ticker symbols (e.g., AAPL, TSLA, NVDA)
- For each tracked symbol, the platform aggregates:
  - Reddit posts and comments mentioning the symbol
  - StockTwits posts for that ticker
  - News articles referencing the symbol
- Displayed in a chronological or ranked feed filterable by symbol

### 2. Trending Stock News
- A global trending feed not tied to the user's watchlist
- Surfaces stocks with sudden spikes in social mention volume
- Allows discovery of new trade ideas and momentum plays
- Ranked by velocity (rate of mention growth), sentiment, and recency

### 3. Account Tracking
- Users can follow specific social accounts (e.g., a StockTwits user like "serenity", Reddit users)
- Any post from a tracked account is surfaced immediately in the user's feed
- Account activity timeline available per tracked account

### 4. Topic / Keyword Tracking
- Users create topic alerts using freeform keywords or phrases (e.g., "hantavirus", "FDA approval", "short squeeze")
- Matches posts and articles containing tracked keywords
- Useful for tracking biotech catalysts, macro events, sector plays

### 5. Notifications
- In-app real-time notifications for:
  - New posts from tracked accounts
  - Trending symbol crossing a mention threshold
  - Keyword/topic match
- SMS/text notifications via Twilio for high-priority alerts
- Per-alert configuration: in-app only, or in-app + SMS
- Quiet hours / notification throttle settings (max 1 SMS per symbol per user per 15 minutes)

### 6. AI-Powered Homepage Summary
- On page load / dashboard open, OpenAI generates a personalized briefing based on:
  - User's watchlist activity in the last N hours
  - Tracked account posts
  - Trending topics relevant to user's interests
- Summary includes: key movers, notable social sentiment shifts, breaking catalyst mentions
- Cached for 30 minutes; regeneratable on demand; timestamped

---

## Data Sources

| Source | Method | Notes |
|---|---|---|
| Reddit | Apify Reddit Scraper | r/wallstreetbets, r/stocks, r/investing, r/pennystocks, r/options + custom subreddits |
| StockTwits | Apify or direct API | Per-symbol feed + user account feed |
| Financial News | Apify news scrapers | Benzinga, Seeking Alpha, MarketWatch, etc. |
| Twitter/X (optional, Phase 3) | Apify Twitter Scraper | Account tracking, keyword search |

---

## Tech Stack

### Frontend
- **Framework**: Next.js 14+ (App Router)
- **UI**: Tailwind CSS + shadcn/ui
- **State / Data**: TanStack Query (React Query)
- **Real-time**: Supabase Realtime subscriptions

### Backend / API
- **API Layer**: Next.js API routes
- **Database**: Supabase (PostgreSQL)
- **Auth**: Supabase Auth (email/password + OAuth)
- **Background Jobs**: Vercel Cron Jobs or Supabase pg_cron for scheduled Apify runs

### Data Collection
- **Apify**: Primary scraping and data collection platform
  - Actors run on schedule (every 5-15 min for trending; hourly for deep scrapes)
  - Apify webhooks push results to Supabase via `/api/ingest` endpoint
  - Key actors: Reddit Scraper, StockTwits Scraper, News Article Scraper

### AI
- **OpenAI**: GPT-4o (or GPT-4o-mini for cost optimization)
  - Homepage personalized briefing
  - Per-symbol sentiment summary
  - Topic/post relevance scoring

### Notifications
- **SMS**: Twilio SMS API
- **In-app**: Supabase Realtime + browser Web Push API
- **Email** (optional Phase 3): Resend

### Infrastructure
- **Hosting**: Vercel (frontend + API routes)
- **Secrets**: Vercel environment variables

---

## Database Schema (High-Level)

| Table | Key Columns |
|---|---|
| `users` | Managed by Supabase Auth |
| `watchlists` | user_id, symbol |
| `tracked_accounts` | user_id, platform, account_handle |
| `tracked_topics` | user_id, keyword |
| `posts` | id, platform, symbols[], author, content, url, posted_at, sentiment_score |
| `trending_symbols` | symbol, mention_count, velocity_score, calculated_at |
| `notifications` | user_id, type, payload, read, created_at |
| `notification_settings` | user_id, channel (sms/push/email), enabled, quiet_hours_start, quiet_hours_end |
| `ai_summaries` | user_id, content, generated_at |

---

## Data Flow

```
Apify Actor runs on schedule
        |
        v
Webhook POST --> /api/ingest  (validated via INGEST_WEBHOOK_SECRET header)
        |
        v
Parse + normalize post data
        |
        v
Insert into Supabase `posts` table
        |
        v
Supabase trigger / Edge Function:
  - Match against user watchlists  -->  notify relevant users
  - Match against tracked_accounts -->  notify relevant users
  - Match against tracked_topics   -->  notify relevant users
  - Update trending_symbols scores
        |
        v
Supabase Realtime pushes to connected clients
        |
        v
Twilio SMS sent for high-priority matches (rate-limited)
```

---

## Trending Score Formula

```
velocity_score = (mention_count_last_1h * 3) + (mention_count_last_6h * 1)
```
Tune multipliers as needed. Recalculate every 15 minutes via cron.

---

## Key User Stories

1. As a trader, I want to see all Reddit and StockTwits posts about NVDA in real time so I can track social sentiment around my position.
2. As a trader, I want to see what's trending socially before market open so I can find new trade ideas.
3. As a follower, I want to be notified the moment a specific trader (serenity) posts so I don't miss their calls.
4. As a biotech watcher, I want to track "hantavirus" as a keyword and get an SMS when it spikes in mentions.
5. As a busy user, I want an AI summary of everything important on my dashboard when I log in each morning.

---

## Build Roadmap (Execution Order)

> Note: **Apify is the delivery mechanism, not a feature.** Reddit, StockTwits, X, and news are all *sources scraped through Apify*. So the first "Apify feature" is really **Reddit end-to-end through the Apify pipeline**. Once that pipeline is proven and we're satisfied with it, adding each new source becomes "new actor + small normalizer" against the same `/api/ingest` contract.

### Milestone 0 - Foundation
- Next.js 14 (App Router) + TypeScript + Tailwind + shadcn/ui scaffold; init git
- Supabase client helpers: `createServerClient` (`@supabase/ssr`) for server, `createBrowserClient` for client
- Supabase Auth: email/password sign-up + login, middleware-protected dashboard
- DB migration for this slice: `posts`, `watchlists`, `trending_symbols` (with RLS)
- Env vars wired (Supabase + `APIFY_API_TOKEN` + `INGEST_WEBHOOK_SECRET` + `APIFY_REDDIT_ACTOR_ID`)

### Milestone 1 - Apify pipeline proven with ONE source (Reddit)  <-- the "are we satisfied?" gate
- Use Apify's **native platform webhook** on `ACTOR.RUN.SUCCEEDED` (payload carries `{{resource.defaultDatasetId}}`) so the contract is actor-agnostic
- `/api/ingest`: validate `INGEST_WEBHOOK_SECRET` -> read `datasetId` -> fetch items via `GET /v2/datasets/{id}/items` -> normalize -> extract tickers (cashtags + symbol set) -> idempotent upsert on `posts.external_id`
- `lib/apify.ts` helper (start run, fetch dataset) + Vercel cron route that runs the Reddit actor (r/wallstreetbets + r/stocks) every 15 min
- Local fixture: sample dataset JSON POSTed at `/api/ingest` to verify the pipeline without live Apify runs

### Milestone 2 - Make the data visible (validation surface)
- Dashboard feed of recent `posts` (TanStack Query `prefetchQuery`), filterable by symbol
- Watchlist add/remove
- Basic trending list using `velocity_score = mention_count_1h*3 + mention_count_6h*1`

### Milestone 3+ - Fan out sources through the proven pipeline
- StockTwits -> X/Twitter -> news (each = new actor + normalizer)
- Then layer on sentiment scoring, notifications (Realtime + Twilio), and the OpenAI homepage summary

**Satisfaction checklist before moving past Milestone 1:** fixture POST creates correct `posts` rows with `symbols[]`; a real scheduled run lands fresh Reddit posts; re-running the same dataset creates no duplicates; posts show in the feed filtered by symbol.

---

## MVP Scope (Phase 1)

- [ ] Auth (sign up / log in via Supabase Auth)
- [ ] Watchlist management (add/remove symbols)
- [ ] Reddit ingestion via Apify (r/wallstreetbets + r/stocks)
- [ ] Symbol feed view
- [ ] Trending feed view
- [ ] Basic in-app notifications (Supabase Realtime)
- [ ] AI homepage summary (OpenAI)
- [ ] Supabase DB + Realtime setup

## Phase 2

- [ ] StockTwits integration via Apify
- [ ] Account tracking (Reddit, StockTwits)
- [ ] Topic/keyword tracking
- [ ] SMS notifications via Twilio
- [ ] Sentiment scoring per post
- [ ] Per-symbol AI sentiment summary

## Phase 3

- [ ] Twitter/X integration (Apify)
- [ ] News source aggregation (Benzinga, Seeking Alpha)
- [ ] Advanced notification throttling and digest mode
- [ ] Mobile-responsive PWA

---

## Environment Variables

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Apify
APIFY_API_TOKEN=

# OpenAI
OPENAI_API_KEY=

# Twilio
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=

# App
NEXT_PUBLIC_APP_URL=
INGEST_WEBHOOK_SECRET=
```

---

## Development Conventions

- Use `@supabase/ssr` with `createServerClient` in server components and API routes
- Use `createBrowserClient` in client components
- All Apify webhook ingestion goes through `/api/ingest` — always validate the `INGEST_WEBHOOK_SECRET` header before processing
- AI summaries are generated server-side and cached in `ai_summaries` table; only regenerate if last summary is older than 30 minutes or user explicitly requests refresh
- All timestamps stored in UTC; display in user's local timezone on frontend via `Intl.DateTimeFormat`
- SMS rate limit: max 1 per symbol per user per 15-minute window — enforce at the notification dispatch layer
- Prefer server-side data fetching with TanStack Query `prefetchQuery` for initial page loads
