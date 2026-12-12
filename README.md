<div align="center">

<img src="./public/images/header.svg" alt="مدينتي | Madinaty" width="100%" />

<br />

### A Unified Civic Platform for Reporting, Triaging, and Resolving Municipal Infrastructure Issues

An Arabic-first, RTL, mobile-first municipal operations platform for Alexandria Governorate that connects citizens with specialized authorities through AI image verification, sector-scoped dispatch, interactive field maps, and photo-verified resolution tracking.

<br />

<a href="https://madinaty-ten.vercel.app/">
  <img src="https://img.shields.io/badge/LIVE%20DEMO-madinaty--ten.vercel.app-0891B2?style=for-the-badge&labelColor=164E63" alt="Live Demo" />
</a>

<br />
<br />

[مدينتي | المنصة الموحدة للبلاغات والخدمات البلدية بالإسكندرية](https://madinaty-ten.vercel.app/)

<br />

![Next.js](https://img.shields.io/badge/Next.js-16-0891B2?style=flat-square&labelColor=164E63)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-0891B2?style=flat-square&labelColor=164E63)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-0891B2?style=flat-square&labelColor=164E63)
![Prisma](https://img.shields.io/badge/Prisma-7-0891B2?style=flat-square&labelColor=164E63)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-v4_RTL-0891B2?style=flat-square&labelColor=164E63)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-Vision_Triage-0891B2?style=flat-square&labelColor=164E63)
![Status](https://img.shields.io/badge/Status-Production_Ready-047857?style=flat-square&labelColor=064E3B)

</div>

<br />

## Project Info-graphic

<div align="center">
  <img width="100%" alt="Madinaty DEPI Infographic" src="https://github.com/user-attachments/assets/c3513490-4aed-438b-a317-970ab0860c1d" />
</div>

---

## Table of Contents

1. [Project Overview & Architecture](#1-project-overview--architecture)
2. [Key Implemented Features](#2-key-implemented-features)
3. [Technology Stack](#3-technology-stack)
4. [Alexandria Governance & Civic Taxonomy](#4-alexandria-governance--civic-taxonomy)
5. [Getting Started](#5-getting-started)
6. [Default Seed Accounts (Development Only)](#6-default-seed-accounts-development-only)
7. [Available Scripts](#7-available-scripts)
8. [Testing, Security & Deployment](#8-testing-security--deployment)

---

## 1. Project Overview & Architecture

**Madinaty (مدينتي)** is a complete, end-to-end municipal reporting and resolution platform built for **Alexandria Governorate**. It closes the operational loop between citizens, central oversight administrators, and sector field teams—from AI-verified photo submission to proof-of-repair closure and citizen satisfaction ratings.

### Core Workflow

1. **Smart Capture & AI Pre-Check:** Citizens upload photos of an issue. Google Gemini Vision validates that the image shows a real municipal defect, prevents mixing unrelated authorities in a single report, and automatically suggests the matching category and responsible authority.
2. **Automated Geographic Routing:** Coordinates on the interactive map resolve automatically to one of Alexandria's **10 administrative districts** and **4 macro sectors**, routing the ticket to the right authority queue.
3. **Field Operations & Proof of Repair:** Sector teams triage, add private internal coordination notes, update live statuses (`NEW` -> `ASSIGNED` -> `IN_PROGRESS` -> `RESOLVED`), and are required to attach after-repair evidence photos before resolving.
4. **Citizen Feedback & 7-Day Appeal Window:** Citizens receive real-time notifications, inspect after-repair photos, submit a 5-star service rating, or file an appeal within **7 days** (automatically processed via scheduled cron job).

### Project Documentation

All project deliverables (`01`–`11`) are archived inside [`project-documentation/`](./project-documentation/README.md):

| # | Document | Description |
|---|---|---|
| 01 | [`01_Project_Planning_and_Management.docx`](./project-documentation/01_Project_Planning_and_Management.docx) | Project proposal, phased Gantt chart, milestones, team roles, resource allocation, risk matrix & KPIs. |
| 02 | [`02_Lecturer_Review_and_Evaluation.docx`](./project-documentation/02_Lecturer_Review_and_Evaluation.docx) | Milestone instructor feedback, executed codebase improvements & final R5 grading alignment. |
| 03 | [`03_Requirements_Gathering.docx`](./project-documentation/03_Requirements_Gathering.docx) | Stakeholder analysis, user stories & acceptance criteria, functional (`FR-01`–`FR-12`) & non-functional (`NFR-01`–`NFR-05`) requirements. |
| 04 | [`04_System_Analysis_and_Design.docx`](./project-documentation/04_System_Analysis_and_Design.docx) | Problem & objectives, Use Case, Architecture, ERD (22 tables / 12 enums), DFD, Sequence, Lifecycle, Class, Activity & Component diagrams, UI/UX inventory & deployment topology. |
| 05 | [`05_Implementation_and_Execution.docx`](./project-documentation/05_Implementation_and_Execution.docx) | Directory structure, security & coding standards, CI/CD flow, local setup, `.env.example` reference & live deployment runbook. |
| 06 | [`06_Testing_and_QA.docx`](./project-documentation/06_Testing_and_QA.docx) | QA strategy, Vitest unit & integration suites, Playwright E2E specs, static analysis (`eslint`, `tsc`, `build`) & bug resolution log. |
| 07 | [`07_User_Manual.docx`](./project-documentation/07_User_Manual.docx) | End-user manual for Citizens, Authority Staff (6 Alexandria agencies), System Admin & Public `/track` visitors. |
| 08 | [`08_Technical_and_API_Documentation.docx`](./project-documentation/08_Technical_and_API_Documentation.docx) | Complete 23 REST API endpoints reference, 22-model & 12-enum database dictionary & embedded infographic. |
| 09 | [`09_Literature_Review.docx`](./project-documentation/09_Literature_Review.docx) | Comparative civic issue-tracking systems, workflow state machines & privacy architecture review. |
| 10 | [`10_Project_Presentation.pptx`](./project-documentation/10_Project_Presentation.pptx) | 12-slide 16:9 widescreen project presentation deck. |


---

## 2. Key Implemented Features

### Citizen Portal (`/`, `/reports/new`, `/dashboard`, `/track`, `/notifications`, `/settings`)
- **Bilingual-Ready Arabic-First Landing Page:** 3-step workflow overview, 6 covered civic domains, instant reference tracking (`#MD-XXXX-XXXX`), and an interactive Before/After repair showcase slider.
- **3-Step Guided Report Wizard:**
  - Step 1: Multi-image upload with **Gemini AI vision pre-check** (`/api/ai/pre-check`) & automatic category matching (`/api/ai/suggest-category`).
  - Step 2: Category confirmation, report title, and detailed description.
  - Step 3: Interactive **Leaflet** pin placement with automatic district/sector detection and submission readiness checklist.
- **Privacy-Preserving Public Tracking (`/track`):** Displays approximate ~100m radius zones on public maps to protect reporter privacy.
- **Full Resolution Loop:** Live status timeline, public comment threads, real-time notifications bell & `/notifications` center, 5-star satisfaction rating, and 7-day appeal submission.

### System Administrator Console (`ADMIN` on `/dashboard` & `/admin`)
- **Executive KPIs:** Governorate-wide resolution rate, **>48h SLA overdue counter**, and clickable status breakdown cards.
- **Dual Interactive Filtering:** Filter the operational map and queue instantaneously by **Authority (6)**, **Macro Sector (4)**, district, category, status, or reference search.
- **Interactive Operational Field Map (`FieldMap`):** Color-coded status pins, pulsing red alerts for >48h overdue reports, **Street / Satellite** layer switching, marker clustering toggle, fullscreen search-and-jump bar, and table-hover synchronization.
- **Quick Preview Drawer & Full Detail View:** Slide-over summary drawer (`ReportPreviewDrawer`) with direct navigation links, plus full detail page (`/reports/[id]`) with AI verification details and timeline.
- **Staff & Hierarchy Management:** Create, filter, freeze, and reactivate Sector Admins, Triage Coordinators, and Field Operators across authorities and sectors.
- **Governance & Audit Hub (`/admin`):** Immutable audit log viewer with JSON metadata inspection, system metrics, and a full Authorities & Staff directory.

### Sector & Authority Operations Console (`STAFF` on `/dashboard` & `/reports/[id]`)
- **Automatic Scope Isolation:** Automatically scopes KPIs, district breakdowns, field maps, and task tables to the staff member's assigned authority, Alexandria sector, and district.
- **SLA Aging & Triage Tools:** Live SLA timers, private internal notes visible only to supervisors/field teams, and inline status transitions enforced by `ALLOWED_TRANSITIONS`.
- **Mandatory Proof-of-Repair Closure:** Transitioning a report to `RESOLVED` enforces an operations summary and an after-repair evidence photograph.

---

## 3. Technology Stack

| Layer               | Technology                                                                 |
| ------------------- | -------------------------------------------------------------------------- |
| **Framework**       | Next.js 16 (App Router, Turbopack, React 19) + Strict TypeScript           |
| **Styling**         | Tailwind CSS v4 + Native `dir="rtl"` Oceanic Cyan (`#0891B2`) design system|
| **Typography**      | `IBM Plex Sans Arabic` (`next/font/google`)                                |
| **Database & ORM**  | PostgreSQL 15+ + Prisma 7 (`@prisma/adapter-pg` driver adapter)            |
| **Authentication**  | Better Auth (Email & Password, secure sessions, email verification & reset)|
| **AI Verification** | Google Gemini Vision API (`/api/ai/pre-check`, `/api/ai/suggest-category`) |
| **Maps & Geo**      | Leaflet (Street & Satellite layers, clustering, sector/district matching)  |
| **Media Pipeline**  | Cloudinary + Sharp image processing + authenticated media serving          |
| **Validation**      | Zod (strict server/client environment and API payload validation)          |
| **Rate Limiting**   | Upstash Redis REST API (optional production rate limiting)                 |
| **Scheduled Jobs**  | Vercel Cron (`/api/cron/process-appeals`)                                  |
| **Testing**         | Vitest 5 (`tests/unit/`) + Playwright Chromium (`tests/e2e/`)              |
| **CI/CD**           | GitHub Actions (`.github/workflows/ci.yml`) + Vercel                       |

---

## 4. Alexandria Governance & Civic Taxonomy

| Civic Authority (`prisma/seed.ts`)                                  | Domain Coverage                          |
| ------------------------------------------------------------------- | ---------------------------------------- |
| **شركة الصرف الصحي بالإسكندرية (`asdco-drainage`)**                  | Sewage leaks, storm drains & flooding    |
| **شركة مياه الشرب بالإسكندرية (`awco-water`)**                       | Water pipe breaks & underground leaks    |
| **شركة نهضة مصر للخدمات البيئية (`nahdet-misr-waste`)**              | Waste accumulation & container overflow  |
| **شركة الإسكندرية لتوزيع الكهرباء (`aedc-electricity`)**             | Street lighting outages & loose cables   |
| **مديرية الطرق والنقل بالإسكندرية (`alex-roads`)**                   | Road potholes, asphalt collapse & curbs  |
| **الإدارة المركزية للسياحة والمصايف (`alex-tourism-beaches`)**       | Corniche, public beaches & encroachments |

The seed also provisions **4 Alexandria Macro Sectors** (`ALX_EAST`, `ALX_CENTRAL`, `ALX_WEST`, `ALX_SOUTH`) spanning **10 administrative districts** and **24 sector authority admin accounts**.

---

## 5. Getting Started

### Prerequisites

- **Node.js:** v24.0+ (tested on v24.20.0)
- **Package Manager:** `npm` (v11+) or `pnpm`
- **PostgreSQL:** Accessible PostgreSQL 15+ instance (local or managed e.g. Neon)

### Step 1. Clone & Install

```bash
git clone https://github.com/demianeid/madinaty.git
cd madinaty
npm install
```

### Step 2. Configure Environment Variables

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

Configure core variables and optional service integrations:

```dotenv
# Core Database & Auth
DATABASE_URL="postgresql://<user>:<password>@localhost:5432/madinaty?schema=public"
BETTER_AUTH_SECRET="<generate-a-32-char-or-longer-random-secret>"
BETTER_AUTH_URL="http://localhost:3000"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
NODE_ENV="development"

# AI Vision, Media, Map Tiles, Caching & Cron (Production / Integrations)
GEMINI_API_KEY=""
CLOUDINARY_CLOUD_NAME=""
CLOUDINARY_API_KEY=""
CLOUDINARY_API_SECRET=""
NEXT_PUBLIC_MAP_TILE_URL="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
UPSTASH_REDIS_REST_URL=""
UPSTASH_REDIS_REST_TOKEN=""
CRON_SECRET=""
SENTRY_DSN=""
```

> [!WARNING]
> Never commit `.env.local` or expose secret credentials in your repository. Secret variables must never carry the `NEXT_PUBLIC_` prefix (enforced in `lib/env.ts`).

### Step 3. Initialize & Seed the Database

```bash
# Validate Prisma schema
npx prisma validate

# Generate Prisma Client
npm run db:generate

# Apply schema to the database
npx prisma db push

# Seed 6 authorities, 4 sectors, 10 districts, categories, and dev accounts
npm run db:seed
```

### Step 4. Start the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 6. Default Seed Accounts (Development Only)

Running `npm run db:seed` provisions local development accounts across every role tier (see `prisma/seed.ts` for local seeding configuration):

| Role Tier                  | Email                             | Scope                                               |
| -------------------------- | --------------------------------- | --------------------------------------------------- |
| **System Administrator**   | `admin@madinaty.local`            | Full system oversight, staff management & audit log |
| **Sector Staff (Roads)**   | `staff.works@madinaty.local`      | Roads & Transport (`alex-roads`) — East Sector      |
| **Sector Authority Admin** | `admin.east.asdco@alex.gov.eg`    | Sector Admin sample (24 seeded across 6×4 matrix)   |
| **Triage Coordinator**     | `triage.east.asdco@alex.gov.eg`   | Sanitary Drainage (`asdco-drainage`) — East Sector  |
| **Field Operator**         | `tech.mon1.asdco@alex.gov.eg`     | Montaza 1 District — Sanitary Drainage              |
| **Citizen**                | `citizen@madinaty.local`          | Citizen reporting, tracking, rating & appeals       |

> [!IMPORTANT]
> These accounts are intended strictly for local development and testing environments. Remove or disable development seed accounts before deploying to production.

---

## 7. Available Scripts

| Command               | Description                                           |
| --------------------- | ----------------------------------------------------- |
| `npm run dev`         | Starts the Next.js development server with Turbopack. |
| `npm run build`       | Builds the optimized production bundle.               |
| `npm run start`       | Starts the production server.                         |
| `npm run lint`        | Runs ESLint checks (`eslint`).                        |
| `npm run typecheck`   | Runs strict TypeScript checks (`tsc --noEmit`).       |
| `npm test`            | Executes Vitest unit & integration test suites.       |
| `npm run test:watch`  | Runs Vitest in interactive watch mode.                |
| `npm run test:e2e`    | Runs Playwright end-to-end browser test suites.       |
| `npm run db:generate` | Generates Prisma Client types.                        |
| `npm run db:migrate`  | Runs Prisma database migrations (`prisma migrate dev`).|
| `npm run db:seed`     | Seeds authorities, sectors, districts & dev accounts. |

---

## 8. Testing, Security & Deployment

- **Security & Access Control (`lib/auth/guards.ts`):** Server-side `requireUser`, `requireRole`, `requireAuthorityScope`, and `requireReportAccess` (IDOR prevention) alongside immediate session enforcement for suspended/frozen accounts and immutable audit logging (`lib/audit/logger.ts`).
- **Automated Test Suites (`tests/`):**
  - **Unit & Integration (`tests/unit/`):** 10 test suites covering lifecycle state transitions, role & scope guards, IDOR & security hardening, Gemini AI validation, media handling, geographic bounds, notifications, environment validation, and public/admin endpoints (`bounds.test.ts`, `env.test.ts`, `gemini.test.ts`, `guards.test.ts`, `lifecycle.test.ts`, `media.test.ts`, `notifications.test.ts`, `phase5-admin-public.test.ts`, `reports.test.ts`, `security-hardening.test.ts`).
  - **End-to-End (`tests/e2e/`):** Playwright browser suites covering authentication (`auth-flow.spec.ts`) and complete report workflows (`report-flow.spec.ts`).
- **Automated Deployment & Cron (`vercel.json` & `.github/workflows/ci.yml`):** Configured for Vercel serverless deployment with scheduled daily appeal processing (`/api/cron/process-appeals`) and GitHub Actions CI verification.

---

<div align="center">

**Madinaty | Building Better Communities Through Digital Governance**

An initiative focused on transparency, accountability, and smarter municipal services in Alexandria.

<a href="https://madinaty-ten.vercel.app/">
  <img src="https://img.shields.io/badge/VISIT%20THE%20PLATFORM-0891B2?style=for-the-badge&labelColor=164E63" alt="Visit the platform" />
</a>

</div>
