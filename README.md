# MidaMagic

![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=111111)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?style=for-the-badge&logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Material UI](https://img.shields.io/badge/Material_UI-6-007FFF?style=for-the-badge&logo=mui&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Storage-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-Deployment-000000?style=for-the-badge&logo=vercel)

MidaMagic is an internal operations platform built for Mida Energy, a renewable-energy company managing photovoltaic sales, installation, monitoring, documents, teams, and after-sales service.

The business problem was scattered operational work across sales files, plant records, field teams, PDF paperwork, lead channels, and manual follow-ups. The solution centralizes the full workflow into one authenticated PWA with role-based access, automated documents, real-time notifications, scheduled jobs, and energy monitoring integrations.

## Project Snapshot

| Field | Details |
| --- | --- |
| Project | MidaMagic |
| Client / sector | Mida Energy, renewable energy and photovoltaic installation operations |
| Stack | Next.js, React, TypeScript, Material UI, Prisma, PostgreSQL, Supabase, NextAuth, Vercel Cron |
| Problem solved | Mida Energy needed one operational source of truth for leads, customers, plants, quotes, documents, field teams, maintenance, attendance, monitoring, and management reporting. |
| Result | Private production-ready PWA with authenticated dashboards, automated PDF generation, digital signature flows, scheduled reminders, monitoring sync, and role-specific workflows for office and field teams. |
| Live link | Private Vercel deployment, configured through `NEXT_PUBLIC_APP_URL`; fallback routes reference `https://midamagic.vercel.app`. |
| Screenshots | Not public in the repository because the UI exposes sensitive customer, plant, payroll, and commercial data. |

## Preview

<p align="center">
  <img src="./public/logo-mida.png" alt="Mida Energy logo" width="220" />
</p>

Screenshots are not committed because the main dashboard is authenticated and contains customer, plant, payroll, and commercial data. A sanitized dashboard capture should be stored under `docs/screenshots/dashboard-overview.png` before publishing this case study publicly.

## Tech Stack

| Layer | Tools |
| --- | --- |
| Frontend | ![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs) ![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=111111) ![MUI](https://img.shields.io/badge/MUI-6-007FFF?logo=mui&logoColor=white) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-0055FF?logo=framer&logoColor=white) |
| Backend | ![Next.js API](https://img.shields.io/badge/Next.js_API-Routes-black?logo=nextdotjs) ![NextAuth](https://img.shields.io/badge/NextAuth-Credentials-111111) ![Zod](https://img.shields.io/badge/Zod-Validation-3068B7) |
| Data | ![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-Storage-3ECF8E?logo=supabase&logoColor=white) |
| Documents & automation | ![PDF](https://img.shields.io/badge/PDF_Generation-pdf--lib%20%2B%20Puppeteer-B30B00) ![Excel](https://img.shields.io/badge/Excel-ExcelJS%20%2B%20XLSX-217346?logo=microsoftexcel&logoColor=white) ![Cron](https://img.shields.io/badge/Vercel_Cron-Scheduled_Jobs-000000?logo=vercel) |
| Integrations | ![Meta](https://img.shields.io/badge/Meta_Lead_Ads-Graph_API-0467DF?logo=meta) ![WhatsApp](https://img.shields.io/badge/WhatsApp-Business_API-25D366?logo=whatsapp&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google_Maps-Solar%20%2B%20Maps_API-4285F4?logo=googlemaps&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-AI_Assistants-412991?logo=openai&logoColor=white) |
| Delivery | ![PWA](https://img.shields.io/badge/PWA-Offline_Queue-5A0FC8?logo=pwa&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-Serverless-000000?logo=vercel) |

## Core Features

- Role-based operational dashboard for admins, sales users, technicians, warehouse users, team leaders, field workers, and operators.
- Customer, plant, quote, proposal, compliance declaration, technical report, maintenance, vehicle, payroll, and document management from a single back office.
- PDF workflows for quotes, contracts, conformity declarations, technical reports, POS documents, monitoring reports, and digitally signed customer documents.
- Lead pipeline connected to Meta Lead Ads, website leads, Excel imports, WhatsApp conversations, assignment rules, reminders, and commercial reporting.
- Solar-specific tooling: Google Maps roof selection, Google Solar/PVGIS production data, panel layout helpers, GSE/e-distribuzione/FusionSolar/Solarman monitoring, and automated reporting.

## Architecture

MidaMagic uses the Next.js App Router as a full-stack application. Authenticated pages live under `src/app/(dashboard)`, while public or token-based customer flows are isolated under routes such as `firma`, `firma-contratto`, `documenti-cliente`, and `lp/fotovoltaico`.

The API surface is organized under `src/app/api/v1`, with dedicated route groups for clients, plants, files, quotes, lead handling, WhatsApp, Meta webhooks, monitoring, cron jobs, presence tracking, reports, and document generation. Shared domain logic lives in `src/lib`, reusable UI in `src/components`, typed payloads in `src/types`, and validation schemas in `src/validations`.

Prisma owns the PostgreSQL data model in `prisma/schema.prisma`, including users, roles, permissions, customers, plants, work sites, commercial documents, media, monitoring readings, payroll, vehicle maintenance, teams, and lead activities. Supabase is used for object storage, while Vercel cron jobs handle background PDF generation, reminders, lead sync, monitoring sync, reports, and log cleanup.

## Project Structure

```text
src/
  app/                  Next.js pages, layouts, API routes, cron endpoints
  components/           Dashboard UI, domain forms, tables, dialogs, PWA prompts
  hooks/                Client-side data and workflow hooks
  lib/                  Auth, Prisma, integrations, PDFs, monitoring, utilities
  types/                Shared TypeScript contracts
  validations/          Zod schemas for forms and API payloads
prisma/
  schema.prisma         PostgreSQL schema and domain model
  migrations/           Versioned database migrations
  seed.ts               Local seed data for roles and sample users
public/
  icons/                PWA icons
  schede-tecniche/      Technical sheets attached to quote workflows
worker/
  index.js              Custom service worker logic for the PWA
```

## Impact

- Replaced disconnected spreadsheets, manual lead follow-up, and document-by-document handling with one operational system for the energy installation workflow.
- Reduced repeated back-office work by generating commercial PDFs, technical reports, conformity declarations, monitoring reports, Excel exports, ZIP archives, and signature links directly from stored data.
- Improved field execution with mobile-first PWA behavior, offline-aware queues for plant and attendance operations, push notifications, team assignments, calendars, and worker-specific dashboards.
- Gave management better visibility through direction reports, commercial KPIs, operational dashboards, lead activity history, monitoring alerts, and scheduled email summaries.

## Live Deployment

The app is designed for a private Vercel deployment and reads its public base URL from `NEXT_PUBLIC_APP_URL`. Several production routes also fall back to `https://midamagic.vercel.app` when no explicit app URL is configured.

## Run Locally

```bash
npm install
npm run db:generate
npm run dev
```

Useful scripts:

```bash
npm run build
npm run db:migrate
npm run db:seed
npm run page-permissions:generate
npm run smoke:relazione-tecnica
```

Required environment areas include PostgreSQL (`DATABASE_URL`, `DIRECT_URL`), NextAuth, Supabase storage, Google Maps/Solar APIs, Meta/WhatsApp credentials, SMTP, VAPID push keys, and optional OpenAI features.

## Contact

Built for Mida Energy by **BBAXY Developer**.

- Repository: [github.com/Mida-Energy/midamagic](https://github.com/Mida-Energy/midamagic)
- Email: [codingplugin@gmail.com](mailto:codingplugin@gmail.com)
- Portfolio reference: this project is maintained as a private client case study; publish only sanitized screenshots and non-sensitive operational data.
