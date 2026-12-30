# StockPulse Tracker (P223)

Personal stock portfolio tracking web application with near-real-time price feeds, automatic profit & loss (P&L) calculation, live portfolio allocation visualization, a 3-metric stock screener, Redis price caching, and automated daily email summaries.

- **Intern / Author:** Sushma Francina
- **Milestone:** Week 1 — Kick-off, Project Plan & Data Pack Audit
- **GitHub Repository:** https://github.com/Sushma-francina/cynaris-internship-Sushma
- **Week 1 Plan (PDF):** `./docs/week1-milestone.pdf` *(update path once uploaded)*
- **Week 1 Walkthrough Video:** `[Add Loom / YouTube Unlisted / Google Drive link here]`

---

## Project Brief (In My Own Words)

- **What it is:** StockPulse Tracker is a personal stock portfolio tracking application that helps individual investors manage holdings and monitor portfolio performance from one dashboard.
- **Who it is for:** Individual investors (`investor` role) who want automated portfolio tracking and daily email updates without manually checking stock prices every day.
- **Core features:** External free stock API integration for live prices, automatic P&L and allocation pie chart updates, a 3-filter stock screener, Redis caching for API price feeds, and scheduled daily email summaries via cron + Nodemailer.
- **Definition of success:** Users can manage holdings, view verified P&L and live allocation charts, filter stocks by 3 agreed metrics, receive scheduled daily email summaries, and access a deployed app backed by Redis caching.

---

## Acceptance Criteria to Week Mapping

| # | Acceptance Criterion | Target Week | Evidence of Completion | Data Pack Support |
|---|---|---|---|---|
| 1 | Real-time price updates via WebSocket or polling | **Week 5** | Screen recording + logs showing prices and timestamps updating across polling/WebSocket cycles | Not supported |
| 2 | P&L calculation matches manual verification | **Week 7** | Unit test report + spreadsheet comparing app P&L calculations against manual formulas | Partially supported |
| 3 | Allocation pie chart updates live | **Week 9** | Demo video/screenshots showing pie chart recalculating as holdings or prices change | Partially supported |
| 4 | Stock screener filters by 3 metrics | **Week 10** | API test results + UI screenshot filtering stocks across the 3 confirmed metrics | Supported (with mismatch) |
| 5 | Daily email via cron + Nodemailer | **Week 11** | Screenshot of received summary email + successful cron job execution logs | Partially supported |
| 6 | Deployed with Redis for price cache | **Week 12** *(wired Week 6)* | Live deployed URL + Redis cache hit/miss logs and TTL verification screenshot | Not supported |

---

## Week-by-Week Schedule (12 Weeks / 3 Months — Implementation Starts Week 3)

| Week | Phase / Focus | Planned Deliverables | Criteria Milestone | Learning / Prep |
|---|---|---|---|---|
| **Week 1** | Kick-off & Discovery | Brief breakdown, 1-page plan, data pack audit, gap analysis, client questions, GitHub repo, `README.md`, walkthrough video | Planning baseline | Git/GitHub workflow, reading API specs & SQL schemas |
| **Week 2** | Design & Client Sign-off | Clean API contract (auth, Purpose column, examples, security rules), finalized DB schema design, stack decision, client confirmations | Pre-build sign-off | ERD design, REST security, API contract docs |
| **Week 3** | Build Start: Setup & Auth | Initialize `backend/`, `frontend/`, `db/`; `/api/v1` skeleton, register/login + JWT bearer auth, RFC 7807 error format | Build kickoff | Project scaffolding, JWT auth, password hashing |
| **Week 4** | DB & Holdings CRUD | Hardened SQL migrations (FKs, `UNIQUE`, `CHECK`, indexes, `DECIMAL`), synced seed data, full Holdings CRUD endpoints + tests | Foundation | SQL migrations, constraints, input validation |
| **Week 5** | Live Price Feeds | External free stock API integration, WebSocket/polling price feed, rate-limit backoff & market-closed fallback | **Criterion 1** | WebSockets vs polling, API rate-limit handling |
| **Week 6** | Redis Price Caching | Wire local Redis cache for live quotes & fundamentals with TTLs, cache hit/miss logging & fallback on cache miss | Prep for Criterion 6 | Redis fundamentals, caching patterns & TTL |
| **Week 7** | P&L Engine & Verification | `GET /portfolio/summary`, exact P&L formula implementation, unit tests & manual spreadsheet reconciliation | **Criterion 2** | Unit testing (Jest/Vitest/Pytest), rounding accuracy |
| **Week 8** | Frontend Dashboard UI | Auth pages, portfolio overview, holdings add/edit/delete UI connected to backend APIs | UI foundation | React/frontend state, API integration |
| **Week 9** | Live Allocation Pie Chart | Interactive allocation pie chart bound to live price feed & summary API updates, responsive states | **Criterion 3** | Charting library (Chart.js/Recharts), reactive updates |
| **Week 10** | Stock Screener | `GET /screener` endpoint + UI filters for 3 confirmed metrics (pending confirmation on `EPS` vs `min_mcap`/`sector`) | **Criterion 4** | Query filtering, pagination, validation, UI filters |
| **Week 11** | Daily Email Automation | `node-cron` schedule + Nodemailer HTML summary template, protected `POST /jobs/daily-email`, execution logs | **Criterion 5** | `node-cron`, Nodemailer/SMTP, job security |
| **Week 12** | Prod Deploy, QA & Demo | Cloud deployment with managed Redis, env/secret config, end-to-end testing, final docs & showcase video | **Criterion 6** | Cloud deploy (Render/Railway/Vercel + Upstash), QA |

---

## Data Pack Inventory & Findings

### Files Reviewed

| File | Contents | Key Quality Gaps & Findings |
|---|---|---|
| `P223_requirements.md` | Project brief, `investor` role, 5 functional requirements, 6 acceptance criteria | Missing exact P&L formula, price refresh interval, Redis cache TTL, email send time/timezone. Does not select a specific stock API or address API keys/rate limits. Conflicts with API/DB by requesting **PE/EPS** filters while no `eps` field exists in API/SQL. |
| `P223_api_spec.md` | `/api/v1` JSON spec, RFC 7807 errors, bearer auth, 4 workflow endpoints (`GET /holdings`, `GET /portfolio/summary`, `GET /screener?max_pe=&min_mcap=&sector=`, `POST /jobs/daily-email`), CRUD specs for `users`, `stocks`, `price_history`, `holdings` | Blank "Purpose" column for all 4 workflow endpoints. Missing request/response examples, status codes, validation rules, and error payloads. `GET /holdings` is duplicated. Bearer auth is required but no login/register endpoint exists. No endpoints for live price feeds or cache status. **Security gaps:** allows editing `user_id`/`role` and lacks cron/admin protection on `POST /jobs/daily-email`. Screener filters by `max_pe`, `min_mcap`, `sector` instead of PE/EPS. |
| `p223_schema_and_seed.sql` | SQLite / PostgreSQL / MySQL 8 schema & seed data: `users` (10 investors, `U0001–U0010`), `stocks` (40 stocks, `STK0001–STK0040`), `price_history` (3,600 daily rows, 90 days from `2026-09-01` to `2026-11-29`) *(verify `holdings` seed rows directly in file)* | Fake tickers (`STK0001`), company names (`Demo Company 1`), and emails (`user1@example.com`) incompatible with live stock APIs. `stocks.last_close_inr` mismatches latest `price_history` date (`2026-11-29`), e.g., `STK0001`: `2241.6` vs `2434.01`. `price_history` includes weekends when markets are closed. Missing columns: `eps`, password/auth hash, timestamps, email preferences/schedule. Weak schema rules: nullable columns, missing `UNIQUE` constraints (`email`, `user+stock`, `stock+date`), no `CHECK` constraints for non-negative prices/quantities, no indexes. `quantity` and `market_cap_cr` use `INTEGER` (no decimals). Inline `REFERENCES` FKs are ignored by MySQL 8 (and SQLite unless `PRAGMA foreign_keys = ON`). |

### Deliverable Support Summary

- **Real-time price updates (WebSocket or polling)** — **Not supported:** Mentioned only in requirements; no live feed endpoint, API choice, key setup, or real tickers.
- **P&L calculation matches manual verification** — **Partially supported:** Schema has holdings/prices and API has `GET /portfolio/summary`, but exact formula is missing and `last_close_inr` does not match `price_history`.
- **Allocation pie chart updates live** — **Partially supported:** Summary endpoint and SQL tables can supply static data; no frontend chart or real-time binding exists.
- **Daily email via cron + Nodemailer** — **Partially supported:** `users` has emails and API lists `POST /jobs/daily-email`, but no cron schedule, Nodemailer config, email template, or endpoint protection exists.
- **Stock screener filters by 3 metrics** — **Supported (with mismatch):** API and SQL support `max_pe`, `min_mcap`, and `sector`, but **EPS** requested in the brief is missing.
- **Deployed with Redis for price cache** — **Not supported:** Mentioned only in requirements; no Redis config, TTL rules, or deployment files.

---

## Open Client Questions

| # | Priority | Question | Proposed Default (if unconfirmed) |
|---|---|---|---|
| 1 | High | Which 3 metrics should the stock screener use — `max_pe`, `min_mcap`, `sector` (API/SQL), or should `eps` replace one of them (brief)? | Keep `max_pe`, `min_mcap`, `sector` for MVP; add `eps` once data source is confirmed |
| 2 | High | Which free stock market API should we use (e.g., Finnhub, Alpha Vantage, Twelve Data), and who provides the API key? | Use a free-tier API with server-side key & rate-limit backoff |
| 3 | High | Should live prices use WebSocket or HTTP polling, what refresh interval is expected, and what should display when markets are closed? | HTTP polling every 60s during market hours; cached last close off-hours |
| 4 | High | What is the exact P&L formula (realized + unrealized vs unrealized only, FIFO vs weighted average cost, fees/taxes, currency)? | Weighted average cost, unrealized P&L = `(current_price - avg_buy_price) × quantity`, INR |
| 5 | High | What auth flow should we implement (JWT login/register, password reset, roles), and confirm `user_id`/`role` must be read-only to users? | Standard JWT login/register with hashed passwords; `user_id`/`role` server-managed |
| 6 | Medium | What Redis cache TTL is required for live prices vs fundamental ratios (P/E, EPS, market cap)? | 60s TTL for live quotes; 24h TTL for fundamental data |
| 7 | Medium | What time, timezone, SMTP provider, and email content format should daily summaries use? Should `POST /jobs/daily-email` be cron/admin-only? | 6:00 PM IST daily summary (value, day P&L, top movers); cron-secret/admin protected |
| 8 | Medium | Should we keep fake seed tickers (`STK0001`–`STK0040`) for local dev and replace/map them to real tickers for live API demos? | Sync `last_close_inr` for dev seed; use a small real-ticker watchlist for live demos |
| 9 | Medium | Which database engine is preferred in production, and should `quantity` and `market_cap_cr` allow decimals? | PostgreSQL with `NUMERIC`/`DECIMAL` types, explicit FKs, `UNIQUE`, `CHECK`, and indexes |
| 10 | Low | What hosting platform and budget constraints apply for the deployed app and Redis instance? | Free-tier cloud hosting (e.g., Render/Railway/Vercel) + managed Redis (e.g., Upstash) |

---

## Planned Repository Structure

```text
cynaris-internship-Sushma/
├── README.md
├── docs/
│   ├── week1-milestone.pdf
│   └── api-notes.md
├── backend/         # Week 3+: API, auth, Redis cache, P&L, screener, cron + Nodemailer
├── frontend/        # Week 8+: Portfolio dashboard, live allocation chart, screener UI
└── db/              # Week 3–4+: Hardened SQL schema, migrations, cleaned seed data
```

## Immediate Next Steps (Week 2 — Pre-Build)

1. Confirm client answers to High-priority questions (#1–#5) or proceed with documented defaults.
2. Clean up `P223_api_spec.md` (auth endpoints, workflow purposes, examples, security rules).
3. Finalize the hardened SQL schema design (constraints, indexes, `DECIMAL` types, explicit foreign keys, missing columns) and reconciliation plan for `last_close_inr` vs `price_history`.
4. Lock the tech stack so implementation can start cleanly in **Week 3**.