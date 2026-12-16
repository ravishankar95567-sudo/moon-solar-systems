# Moon Solar System — Website, Solar Calculator & Enquiry Platform

Production-ready web platform for **Moon Solar System**, a solar energy solutions and installation business in Tirunelveli, Tamil Nadu. Live at **https://moonsolarsystems.in**.

![Home page](docs/screenshots/home.png)

| 3D installation tour | Solar calculator | Enquiry email |
|---|---|---|
| ![3D tour](docs/screenshots/3d-installation-tour.png) | ![Calculator](docs/screenshots/calculator.png) | ![Email](docs/screenshots/enquiry-email.png) |

## Three ways to run it

| Build | Command | Use it for |
|---|---|---|
| **Plain hosting** (Hostinger public_html) | `npm run build:static -w client` → upload `client/dist-static` | Live site on any shared hosting. Forms are emailed by `api/enquiry.php` (PHP). No admin panel. See `docs/UPLOAD-PUBLIC-HTML.md` |
| **Full platform** (Node.js + PostgreSQL) | `npm run build` / `npm run package:hostinger` | Everything, including the admin dashboard and database. See `docs/HOSTINGER.md` or `docs/DEPLOYMENT.md` |
| **Shareable preview** | `npm run build:preview -w client` | Demo link with sample data stored in the visitor's browser |

> **Never commit passwords.** Keep `api/config.php`'s `smtp_pass` empty in Git and set it only on the server. `.env` files are ignored.

| Area | What's included |
|---|---|
| Public website | Home, About, Services, Products, Solar Calculator, Projects, Contact, 404 — responsive, animated, accessible. Interactive 3D installation tour (three.js), bill slider with live estimate, page transitions |
| Solar calculator | Capacity (kW), panel count, roof area, daily/monthly generation, indicative cost range, savings, payback; all assumptions and the method shown; quotation request |
| Enquiries | Contact form + calculator quotes emailed to moonsolarsystems@gmail.com (docs/EMAIL-SETUP.md) and stored in PostgreSQL with date/time, customer de-duplication by mobile number, and status tracking |
| Admin dashboard | Secure login, statistics, enquiry list with search/filters/pagination, detail view, status & notes, CSV export, customers, product/project/testimonial management, calculator & subsidy settings |
| Security | Server-side Zod validation, parameterised SQL, bcrypt + httpOnly JWT cookie, login lockout, rate limiting, honeypot, Helmet/CSP, CSRF origin checks, no secrets in the frontend |
| SEO | Per-page titles/descriptions, canonical URLs, Open Graph, `sitemap.xml`, `robots.txt`, LocalBusiness JSON-LD built only from verified fields |

## Tech stack

React 18 + TypeScript + Vite · Tailwind CSS · shadcn/ui-style components (Radix) · Lucide · Framer Motion · React Hook Form + Zod
Node.js + Express + TypeScript · PostgreSQL (works with Supabase, Neon, Render, RDS) · Vitest + Supertest · Playwright E2E

## Project structure

```
moon-solar-system/
├── shared/            Calculator engine + Zod schemas (used by BOTH browser and server)
│   └── src/calculator.ts, schemas.ts, calculator.test.ts
├── server/            Express API
│   ├── src/app.ts             middleware, security headers, error handling
│   ├── src/routes/            public.ts · auth.ts · admin.ts
│   ├── src/db/migrations/     SQL schema (tables, constraints, triggers)
│   ├── src/scripts/           migrate · seed (demo data) · create-admin
│   └── tests/api.test.ts      23 integration tests against real PostgreSQL
├── client/            React website + admin dashboard
│   ├── src/config/business.ts   ← ALL business details (phone, address, map…)
│   ├── src/config/services.ts   ← services list with confirmation flags
│   ├── src/pages/               public pages + admin/
│   └── scripts/generate-sitemap.mjs
├── e2e/e2e.py         Browser test of every page, form, calculation and admin action
├── docs/              DEPLOYMENT.md · LAUNCH-CHECKLIST.md
├── Dockerfile, docker-compose.yml, render.yaml, client/vercel.json
```

## Run locally

Requirements: Node.js 20+ and PostgreSQL 13+ (or Docker).

```bash
npm install
docker compose up -d db                       # or use your own PostgreSQL
cp server/.env.example server/.env            # then edit DATABASE_URL and JWT_SECRET
npm run db:migrate                            # create tables
npm run db:seed                               # optional: demo products/projects (flagged as samples)
npm run admin:create -- --email you@example.com --name "Your Name"   # prompts for a password
npm run dev                                   # web: http://localhost:5173  ·  API: http://localhost:4000
```

Admin dashboard: <http://localhost:5173/admin>

## Shareable preview build

`npm run build:preview -w client` builds a static copy into `client/dist-preview` that runs without the API (an in-browser stand-in stores data in the visitor's browser only). Use it only to show the design to people. It never collects real enquiries.

## Tests

```bash
npm run typecheck        # shared + server + client
npm test                 # calculator unit tests + API integration tests (needs moon_solar_test DB)
# Browser E2E (site running on :4000 with SERVE_CLIENT=true):
pip install playwright && playwright install chromium
E2E_ADMIN_EMAIL=you@example.com E2E_ADMIN_PASSWORD=... python e2e/e2e.py
```

The API tests use `TEST_DATABASE_URL` (default `postgres://moon:moon@localhost:5432/moon_solar_test`) and **truncate it**. Never point it at production.

## How the calculator works

The engine lives in `shared/src/calculator.ts` and runs in the browser for instant results. When a customer requests a quotation, **the server recomputes the estimate** with the current settings and stores the inputs, results and a snapshot of the assumptions used, so stored figures can't be tampered with.

All assumptions (sun hours, performance ratio, panel wattage, roof area per kW, default tariff, export credit, cost per kW by system type, maintenance, degradation, cost range) are editable in **Admin → Calculator settings**. They are listed on the public calculator page along with the step-by-step method.

**Subsidies are off by default.** To enable one, the admin must enter the slabs, the official source URL and the date verified. The API rejects an enabled subsidy that's missing any of these. Default cost-per-kW values are **indicative placeholders**: customers see an "indicative pricing" notice until the owner ticks *Pricing confirmed*.

## Content integrity rules built in

- **Business details** come only from `client/src/config/business.ts`. Empty fields are hidden, never invented. Call and WhatsApp buttons appear once numbers are filled in.
- **Services** carry `confirmed: false` until the owner confirms them. They show a "Pending confirmation" badge in preview mode and are hidden once `previewMode` is `false`.
- **Projects** can be published only if `is_verified` (enforced by a database CHECK constraint). Seeded demo projects carry a "Sample project" badge.
- **Testimonials** require recorded customer consent (database constraint). None are seeded, and the section is hidden until real ones are published.
- **Products** are fully editable. Seeded items show typical ranges only and carry a "Sample" badge.

**Going live on Hostinger (moonsolarsystems.in): see docs/UPLOAD-PUBLIC-HTML.md (simple) or docs/HOSTINGER.md (full).** SEO and Google setup: **docs/SEO.md**.

See **docs/LAUNCH-CHECKLIST.md** for the information needed from the business, and **docs/DEPLOYMENT.md** for going live.

## API reference

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/api/health` | – | Liveness + DB check |
| POST | `/api/enquiries` | rate-limited | Contact form enquiry |
| GET | `/api/calculator/settings` | – | Public assumptions |
| POST | `/api/calculator/estimate` | rate-limited | Server-side estimate (not stored) |
| POST | `/api/calculator/quote` | rate-limited | Store estimate + quotation enquiry |
| GET | `/api/products` · `/api/projects` · `/api/testimonials` | – | Published content |
| POST | `/api/auth/login` · `/api/auth/logout` · GET `/api/auth/me` | – / cookie | Admin session |
| GET | `/api/admin/stats` | admin/staff | Dashboard statistics |
| GET | `/api/admin/enquiries?search=&status=&source=&from=&to=&page=` | admin/staff | List & filter |
| GET | `/api/admin/enquiries/export.csv` | admin/staff | CSV export (same filters) |
| GET/PATCH/DELETE | `/api/admin/enquiries/:id` | staff / admin for delete | Detail, status & notes |
| GET | `/api/admin/customers?search=` | admin/staff | Customers |
| CRUD | `/api/admin/products` · `/projects` · `/testimonials` | staff / admin for delete | Content management |
| GET/PUT | `/api/admin/settings/calculator` | admin for PUT | Calculator assumptions & subsidy |

## Database

Tables: `customers`, `enquiries`, `solar_estimates`, `products`, `projects`, `testimonials`, `admin_users`, `settings`, and `schema_migrations`. The schema uses foreign keys, CHECK constraints (phone format, enums, non-negative values, publish-only-if-verified, testimonial consent), unique constraints, indexes and `updated_at` triggers. See `server/src/db/migrations/001_initial_schema.sql`.
