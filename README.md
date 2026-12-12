<div align="center">

<img src="./public/images/header.svg" alt="مدينتي | Madinaty" width="100%" />

<br />

### A Unified National Platform for Reporting and Tracking Infrastructure and Environmental Issues

An Arabic-first, RTL, mobile-first municipal platform that connects citizens with local authorities,
enabling transparent issue reporting, efficient resolution tracking, and improved public services.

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
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18+-0891B2?style=flat-square&labelColor=164E63)
![Prisma](https://img.shields.io/badge/Prisma-7-0891B2?style=flat-square&labelColor=164E63)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-RTL-0891B2?style=flat-square&labelColor=164E63)
![Phase](https://img.shields.io/badge/Phase_1-Complete-0891B2?style=flat-square&labelColor=164E63)

</div>

<br />

## Project Info-graphic

<div align="center">
  <img width="100%" alt="Madinaty DEPI Infographic" src="https://github.com/user-attachments/assets/c3513490-4aed-438b-a317-970ab0860c1d" />
</div>

---

## Table of Contents

1. [Project Overview and Governance](#1-project-overview--governance)
2. [Technology Stack](#2-technology-stack)
3. [Getting Started](#3-getting-started)
4. [Default Development Accounts](#4-default-seed-accounts-development-only)
5. [Available Scripts](#5-available-scripts)
6. [Verification and Acceptance Criteria](#6-verification-status--acceptance-criteria-phase-1)
7. [Phase 1 Scope and Dependencies](#7-phase-1-boundaries--outstanding-dependencies)

---

## 1. Project Overview & Governance

**Madinaty** is a centralized municipal reporting and resolution platform designed to bridge the gap between citizens and government authorities.

It enables citizens to report public infrastructure and environmental issues, including:

| Category                  | Examples                                      |
| ------------------------- | --------------------------------------------- |
| **Roads**                 | Road damage and infrastructure hazards        |
| **Lighting**              | Street lighting outages                       |
| **Waste**                 | Waste accumulation and illegal dumping        |
| **Water and Drainage**    | Sewage leaks and drainage problems            |
| **Public Spaces**         | Public parks and shared-space maintenance     |

The platform follows a structured, phased development approach with automated verification, strict access control, and mandatory architectural standards.

### Project Documentation

The following documents serve as the project's authoritative technical and governance references:

| Document                                                                                 | Description                                                                           |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [MADINATY_COMPLETE_PROJECT_BLUEPRINT_EN.md](./MADINATY_COMPLETE_PROJECT_BLUEPRINT_EN.md) | Complete project blueprint and architectural guidelines.                              |
| [PHASE_0_AUDIT.md](./docs/PHASE_0_AUDIT.md)                                              | Discovery audit and authoritative 9-status transition matrix.                         |
| [IMPLEMENTATION_BACKLOG.md](./docs/IMPLEMENTATION_BACKLOG.md)                            | Implementation roadmap, task sequencing, and acceptance criteria across all 6 phases. |
| [DECISIONS_REQUIRED.md](./docs/DECISIONS_REQUIRED.md)                                    | Governance register for pending operational and business decisions.                   |

---

## 2. Technology Stack

The following technologies are approved for Phase 1.

| Layer              | Technology                                                         |
| ------------------ | ------------------------------------------------------------------ |
| **Framework**      | Next.js 16 (App Router, Turbopack, React 19) + TypeScript          |
| **Styling**        | Tailwind CSS + Native RTL text direction                           |
| **Typography**     | Cairo (`next/font/google`) with Arabic and Latin subsets           |
| **Database & ORM** | PostgreSQL 18+ + Prisma 7 (`@prisma/adapter-pg`)                   |
| **Authentication** | Better Auth (Email & Password, secure sessions, password recovery) |
| **Validation**     | Zod (strict environment and input validation)                      |
| **Unit Testing**   | Vitest 5 + `@vitejs/plugin-react`                                  |
| **E2E Testing**    | Playwright (Chromium test suites)                                  |
| **CI/CD**          | GitHub Actions (`.github/workflows/ci.yml`)                        |

---

## 3. Getting Started

Follow these steps to set up the project locally.

### Prerequisites

Make sure the following tools are installed:

- **Node.js:** v24.0+ (tested on v24.20.0)
- **Package Manager:** npm (v11+) or pnpm
- **PostgreSQL:** accessible PostgreSQL 15+ database instance (local or Neon)

### Step 1. Clone the Repository

```bash
git clone https://github.com/demianeid/madinaty.git
cd madinaty
npm install
```

### Step 2. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env.local
```

Configure the required environment variables:

```dotenv
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/madinaty?schema=public"
BETTER_AUTH_SECRET="madinaty-development-super-secret-key-at-least-32-chars-long"
BETTER_AUTH_URL="http://localhost:3000"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
NODE_ENV="development"
```

> [!WARNING]
> Never commit `.env.local` or expose sensitive credentials in your repository.

### Step 3. Initialize the Database

Validate the Prisma schema, generate the client, synchronize the database, and seed the initial data:

```bash
# Validate Prisma schema
npx prisma validate

# Generate Prisma Client
npm run db:generate

# Apply schema to the development database
npx prisma db push

# Seed initial authorities, categories, and test users
npm run db:seed
```

### Step 4. Start the Development Server

```bash
npm run dev
```

Open your browser and navigate to [http://localhost:3000](http://localhost:3000).

---

## 4. Default Seed Accounts (Development Only)

The following accounts are automatically created for local development and testing.

**Default Password:** `Password1234!`

| Role                     | Email                        | Password        | Status   | Initial Scope                                 |
| ------------------------ | ---------------------------- | --------------- | -------- | --------------------------------------------- |
| **System Administrator** | `admin@madinaty.local`       | `Password1234!` | `ACTIVE` | Global system administration and audit logs   |
| **Authority Staff**      | `staff.works@madinaty.local` | `Password1234!` | `ACTIVE` | Municipal Works Authority (`municipal-works`) |
| **Citizen**              | `citizen@madinaty.local`     | `Password1234!` | `ACTIVE` | Citizen reporting and issue tracking          |

> [!IMPORTANT]
> These are development-only credentials. Never use them in production environments.

---

## 5. Available Scripts

| Command               | Description                                           |
| --------------------- | ----------------------------------------------------- |
| `npm run dev`         | Starts the Next.js development server with Turbopack. |
| `npm run build`       | Creates an optimized production build.                |
| `npm run start`       | Starts the production server.                         |
| `npm run lint`        | Runs ESLint analysis (zero warnings enforced).        |
| `npm run typecheck`   | Runs strict TypeScript checks (`tsc --noEmit`).       |
| `npm test`            | Runs Vitest unit and integration test suites.         |
| `npm run test:e2e`    | Runs Playwright end-to-end browser tests.             |
| `npm run db:generate` | Generates Prisma Client types.                        |
| `npm run db:seed`     | Seeds database reference data.                        |

---

## 6. Verification Status & Acceptance Criteria (Phase 1)

Phase 1 has been completed, with the following implementation milestones verified.

### Core Infrastructure

- [x] **Project Scaffolding:** Next.js App Router with TypeScript strict mode.
- [x] **Arabic RTL Design:** Native `dir="rtl"` support, Cairo typography, and a responsive mobile-first Tailwind design system.
- [x] **Environment Validation:** `lib/env.ts` with Zod validation and protection against exposing secret keys through the `NEXT_PUBLIC_` prefix.
- [x] **Database Architecture:** Complete Prisma schema modeling all 17 domain entities and 9 authoritative statuses, using Prisma 7 with the PostgreSQL driver adapter.

### Authentication & Security

- [x] **Authentication Core:** Better Auth integration, including API route handlers, React authentication client, and localized Arabic authentication flows:
  - Login and Registration
  - Forgot Password and Reset Password
  - Email Verification
- [x] **Server-Side Authorization:** `lib/auth/guards.ts` implementing:
  - `requireUser`
  - `requireRole`
  - `requireAuthorityScope`
  - `requireReportAccess` (IDOR prevention)
  - Immediate access revocation checks for suspended accounts
- [x] **Immutable Audit Logging:** `lib/audit/logger.ts` for recording sensitive system actions.
- [x] **Report Lifecycle Management:** `lib/reports/lifecycle.ts` enforcing the authoritative 9-status state machine and generating collision-resistant `MD-XXXX-XXXX` report references.

### Automated Testing & Quality Assurance

- [x] **Vitest:** 30 unit tests covering lifecycle transitions, role guards, IDOR prevention, and environment validation.
- [x] **Playwright:** E2E test suites covering:
  - Arabic RTL rendering
  - Emergency guidance banner
  - Unauthenticated dashboard protection
  - Registration mismatch validation
  - Generic password recovery feedback
- [x] **ESLint & TypeScript:** Zero errors and zero warnings.
- [x] **Production Build:** `npm run build` completes successfully.

### CI/CD Pipeline

- [x] **GitHub Actions:** `.github/workflows/ci.yml` configured to automate:
  - ESLint checks
  - TypeScript type checking
  - Prisma schema validation
  - Unit testing
  - Production build verification

---

## 7. Phase 1 Boundaries & Outstanding Dependencies

### Current Development Scope

**Phase 1 is complete.** The current release establishes the project's core architecture, authentication, authorization, database foundation, report lifecycle management, and automated quality checks.

The following capabilities are scheduled for subsequent development phases:

| Feature                     | Planned Phase |
| --------------------------- | ------------- |
| Core report creation        | Phase 2       |
| Interactive map pins        | Phase 2       |
| Cloudinary media uploads    | Phase 3       |
| Gemini AI image validation  | Phase 3       |
| Resend transactional emails | Phase 4       |

### External Service Dependencies

The following credentials will be required as their respective integrations are implemented:

| Environment Variable    | Purpose                                      |
| ----------------------- | -------------------------------------------- |
| `DATABASE_URL`          | Managed Neon or local PostgreSQL connection. |
| `GEMINI_API_KEY`        | Gemini AI image validation (Phase 3).        |
| `CLOUDINARY_API_KEY`    | Cloudinary media integration (Phase 3).      |
| `CLOUDINARY_API_SECRET` | Secure private media management (Phase 3).   |
| `RESEND_API_KEY`        | Transactional email delivery (Phase 4).      |

---

<div align="center">

**Madinaty | Building Better Communities Through Digital Governance**

An initiative focused on transparency, accountability, and smarter municipal services.

<a href="https://madinaty-ten.vercel.app/">
  <img src="https://img.shields.io/badge/VISIT%20THE%20PLATFORM-0891B2?style=for-the-badge&labelColor=164E63" alt="Visit the platform" />
</a>

</div>
