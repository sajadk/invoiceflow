# InvoiceFlow

[![CI](https://github.com/sajadk/invoiceflow/actions/workflows/ci.yml/badge.svg)](https://github.com/sajadk/invoiceflow/actions/workflows/ci.yml)

VAT invoicing and receivables for UAE small businesses: customers with TRNs, AED invoices with 5% VAT, payments, an overdue aging dashboard, supplier bills for the VAT return, and AI capture of supplier invoices from a PDF or photo.

**Live demo:** https://dg9yvzj444fyz.cloudfront.net (log in with `demo@invoiceflow.test` / `password`)

**Stack:** React 19 · TypeScript · Vite · Tailwind CSS v4 · TanStack Query · React Router · React Hook Form + Zod · Recharts · Laravel · Sanctum · queues · MySQL 8 · Docker · Vitest · GitHub Actions · Groq vision model (any OpenAI-compatible API)

> 🚧 Work in progress. See the roadmap below.

## Screenshots

| Dashboard | Invoice editor | Invoice |
|---|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Invoice editor with live VAT totals](docs/screenshots/invoice-editor.png) | ![Sent invoice with payments](docs/screenshots/invoice.png) |

## Architecture

```
Browser ──► web (Vite :5173) ──/api proxy──► api (Laravel :8000) ──► mysql (:3306)
                                                    worker (queue) ──┘ └──► AI API (Groq)
```

- `/web` — React SPA. All API calls go to `/api`, so the browser only ever talks to one origin. Sanctum's session and XSRF cookies stay first-party, with no CORS juggling.
- `/api` — Laravel JSON API (API Resources, Form Requests, Policies).
- In production the same idea applies: CloudFront serves the SPA from S3 and routes `/api/*` to the Laravel origin.

## Getting started

Requirements: Docker Desktop and `make`.

```bash
make setup   # first run only: builds images, generates Laravel, installs Sanctum, migrates
make up      # starts mysql, api, worker and web
```

| Service | URL |
|---|---|
| Web app | http://localhost:5173 |
| API health | http://localhost:8000/api/health |
| MySQL | `localhost:3307` (or `MYSQL_HOST_PORT` from a root `.env`) · user `invoiceflow` / `secret` |

**Demo account:** `demo@invoiceflow.test` / `password`, with 32 sample customers, 28 invoices in every status (including part-paid ones) and 18 supplier bills, all with clearly fictional company names (created by `make seed`).

Other commands: `make seed`, `make shell`, `make tinker`, `make fresh`, `make down`, `make eval-ai`.

**AI capture (optional):** add a free [Groq](https://console.groq.com/keys) key to `api/.env` as `AI_API_KEY=…` (no card needed). Without it, the app works as before and the upload page says capture isn't set up.

## Testing

| Command | What it runs |
|---|---|
| `make test` | Laravel feature + unit tests on in-memory SQLite (fast) |
| `make test-mysql` | the same tests on MySQL, like production (run `make test-db` once first) |
| `make test-web` | TypeScript typecheck, ESLint and Vitest |
| `make test-all` | everything CI runs |

- **Backend:** PHPUnit feature tests for every endpoint (auth, ownership 404s, validation, state transitions, payments, dashboard figures with a frozen clock), plus unit tests for the VAT calculator and for how AI output is checked. The AI provider is faked with `Http::fake()`, so tests never call it.
- **Frontend:** Vitest + Testing Library + MSW. Components are tested the way a user uses them (labels, typing, clicking), against mocked API responses. `money.test.ts` runs **the same VAT and rounding cases** as `InvoiceCalculatorTest.php`, so browser and server maths can't drift apart.
- **CI** (GitHub Actions, every PR): API tests on SQLite **and** MySQL, then typecheck, lint, Vitest and a production build.

## Authentication

Sanctum **SPA cookie authentication**: no tokens in the browser.

1. `GET /sanctum/csrf-cookie` sets the `XSRF-TOKEN` cookie.
2. `POST /api/login` checks the credentials, regenerates the session and sets an `HttpOnly` session cookie.
3. Every later request is authenticated by that cookie. `auth:sanctum` protects the API routes.

On the frontend, an `AuthProvider` (React Context backed by TanStack Query) exposes `useAuth()`. `ProtectedRoute` and `GuestRoute` layout routes handle redirects. Login attempts are rate-limited per email and IP.

| Method | Endpoint | Auth |
|---|---|---|
| GET | `/api/health` | — |
| POST | `/api/register` | — |
| POST | `/api/login` | — |
| GET | `/api/user` | session |
| POST | `/api/logout` | session |
| GET | `/api/customers?search=&emirate=&sort=-created_at&page=` | session |
| POST | `/api/customers` | session |
| GET / PUT / DELETE | `/api/customers/{id}` | session (owner only) |
| GET | `/api/invoices?status=overdue&search=&sort=-issue_date&page=` | session |
| POST | `/api/invoices` | session |
| GET / PUT / DELETE | `/api/invoices/{id}` | session (PUT/DELETE drafts only) |
| POST | `/api/invoices/{id}/send` · `/void` | session |
| POST | `/api/invoices/{id}/payments` | session (sent invoices only) |
| GET | `/api/payments?search=&method=&from=&to=&page=` | session |
| DELETE | `/api/payments/{id}` | session |
| GET | `/api/bills?status=overdue&search=&sort=-issue_date&page=` | session |
| POST | `/api/bills` | session |
| GET / PUT / DELETE | `/api/bills/{id}` | session (PUT/DELETE unpaid only) |
| POST | `/api/bills/{id}/mark-paid` · `/mark-unpaid` | session |
| GET | `/api/bill-extractions/usage` | session |
| POST | `/api/bill-extractions` (multipart `file`) → 202 | session, 5/min, daily caps |
| GET | `/api/bill-extractions/{ulid}` (polled) | session (owner only) |
| GET | `/api/dashboard` | session |
| GET | `/api/invoices/{id}/pdf` | session |

## Project structure

```
web/src/
  components/     shared UI and layout
  features/       one folder per domain: API calls, hooks, components
  lib/            axios instance, query client
  pages/          route-level components
  router.tsx
api/
  app/Http/Controllers/Api/
  app/Extraction/  AI invoice capture: provider client, prompt, output checks, limits
  app/Jobs/        queued jobs
  tests/Fixtures/extraction/  AI evaluation set
  routes/api.php
docker/api/       dev image + setup script
```

## Customers

Server-side search (name, email, TRN), emirate filter, sorting and pagination. Every filter lives in the URL, so views can be bookmarked and shared. Create and edit happen in a slide-over form (React Hook Form + Zod, with server 422 errors mapped back onto fields), and deletes are optimistic with rollback. Customers are scoped to their owner; other users' records return 404.

## Invoices & VAT

- **Line-item editor** (React Hook Form `useFieldArray`) with live subtotal, VAT and total as you type.
- **UAE VAT treatments** per line: standard 5%, zero-rated, exempt, with a per-rate breakdown.
- **Money as integer fils** end to end. `InvoiceCalculator.php` and `money.ts` implement identical half-up integer rounding, so browser and server totals always agree. The server recalculates and ignores client totals.
- **Lifecycle:** draft → sent → (partially) paid / void. Sending assigns a gap-free number (`INV-2026-0001`) under a row lock and freezes the customer's details. Sent invoices are immutable. *Overdue* is derived, not stored. Wrong-state actions return **409**.
- **PDF** tax invoice (dompdf) with DRAFT / PAID / VOID watermarks.

## Payments & dashboard

- **Full or partial payments** per invoice (amount, date, method, reference). Paid status follows the balance: paying the rest marks the invoice *paid*, deleting a payment reopens it. *Partially paid*, like *overdue*, is derived.
- `amount_paid` is a running total kept in step inside a transaction with the invoice row locked, so two simultaneous payments can't overpay an invoice.
- **Dashboard** computed in SQL: outstanding and overdue balances, collected this month vs last, output VAT this quarter, 12-month invoiced vs collected chart (Recharts), receivables aging (current / 1–30 / 31–60 / 61–90 / 90+), top debtors and recent payments.

## Bills & VAT return

- **Bills** record the invoices suppliers send you: supplier name and TRN, their invoice number, dates, and line items with the same VAT treatments and the same integer-fils calculator as sales invoices.
- Recording the same supplier invoice number twice is refused, because it would claim the same input VAT twice.
- The dashboard's **VAT card** shows the quarter's position as on a UAE VAT return: **output VAT** on invoices issued − **input VAT** on bills received = **VAT payable** (or reclaimable).

## AI invoice capture

Upload a supplier invoice (PDF or photo) and the bill form fills itself in: supplier, TRN, invoice number, dates, line items and VAT. Nothing is saved until the user has checked it.

```
upload ─► 202 + id ─► queue worker: PDF → images (poppler) → vision model → normalise + cross-check
   browser polls GET /api/bill-extractions/{id} ◄──────────────────────────────┘
   └─► review: document beside a pre-filled bill form, doubts highlighted ─► POST /api/bills
```

- **The model's answer is untrusted input.** `BillExtractionNormalizer` type-checks every field, converts AED to integer fils and TRNs to digits, and recalculates the bill with the same `InvoiceCalculator` that saves real bills. When the lines don't add up to the printed totals, prices look VAT-inclusive, the TRN isn't a valid UAE TRN, VAT is charged without a TRN, a date is in the future, or the invoice was already recorded, that field gets a **warning**. The review screen lists the warnings and highlights the fields, and a live check compares the form's total with the one on the document as the user corrects it.
- **Background job, not a long request:** the AI call takes 5–30 seconds, so the upload returns **202** at once and a queue worker (`ExtractBill`, database queue, separate container) does the work while the browser polls with TanStack Query's `refetchInterval`. The upload is deleted as soon as it has been read.
- **Provider-agnostic:** any OpenAI-compatible chat completions API, called with Laravel's HTTP client (no SDK). It defaults to **Groq's free plan** with the Qwen vision model; switching to Gemini, OpenAI, OpenRouter or a local Ollama is a `.env` change (Gemini's free tier turned out not to be available for every project, which is exactly why this is configurable). PDFs are rendered to PNG first, because every vision API accepts images.
- **Limits for a public demo:** 5 MB, PDF/JPG/PNG/WebP (checked from the file contents), the first 3 PDF pages, 5 uploads a minute, and daily caps per user and for the whole demo (429 with `Retry-After`). Provider errors are retried once, logged, and shown to users as plain messages.
- **Measured, not eyeballed:** `make eval-ai` runs the real pipeline on an [evaluation set](api/tests/Fixtures/extraction) of fictional invoices in different layouts (mixed VAT rates, VAT-inclusive columns, two pages, no TRN, a tilted phone photo) and reports accuracy per field, so a prompt or model change is judged by numbers.

> The demo runs on a free AI tier. The upload page says so; don't upload real invoices with personal or confidential details.

## Deployment (AWS, Mumbai)

```
Browser ─HTTPS─▶ CloudFront ─┬─ /*                 → S3 (React build)
                             └─ /api/*, /sanctum/* → EC2 :8080 (Laravel in Docker) ─▶ RDS MySQL 8.4
```

- **CloudFront** serves the SPA from a private **S3** bucket and forwards API calls to the server, so the browser sees one HTTPS origin and Sanctum's cookies stay first-party.
- **EC2** runs the API container (`serversideup/php` fpm-nginx, built in CI and pulled from **ghcr.io**) and a queue worker from the same image, both memory-capped beside another app on the same instance.
- **RDS MySQL** with a dedicated, least-privileged database user.
- The origin accepts only CloudFront's IP ranges **and** a secret origin header.
- **GitHub Actions** deploys on every green merge to `main`: build image → **AWS Systems Manager** runs the update on EC2 (no SSH) → upload React build → invalidate CloudFront → smoke test. AWS access uses **OIDC** short-lived credentials, with no stored keys.

Full setup, operations and teardown: [`docs/deployment.md`](docs/deployment.md).

## Roadmap

- [x] Scaffold: Docker, Laravel API, React + TS + Tailwind, end-to-end health check
- [x] Authentication with Sanctum SPA cookies, protected routes
- [x] Customers (TRN validation, server-side pagination and search)
- [x] Invoices with line items, live VAT totals, statuses, PDF
- [x] Payments and dashboard (revenue chart, aging)
- [x] Tests (Vitest, Testing Library, PHPUnit) and GitHub Actions CI
- [x] AWS deploy (S3 + CloudFront, EC2 + RDS)
- [x] Bills (supplier invoices) and quarterly VAT payable
- [x] AI invoice capture: upload a supplier invoice, review the extracted bill
- [ ] Hardening: Elastic IP, TLS from CloudFront to the origin, custom domain
