# AgencyOS — Recruitment CRM Platform

> **Portfolio showcase only.** Proprietary source code is not published. This repository documents the architecture, features, and technical decisions behind a production system built by [XERES IT](https://xeres.tech).

---

[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql)](https://www.postgresql.org/)
[![Production](https://img.shields.io/badge/Status-Live%20in%20Production-brightgreen)]()

---

## Overview

**AgencyOS** is a full-stack recruitment and HR operations platform built for **ISHC** (International Skills and Human Capital), an overseas employment and manpower placement agency operating out of Dhaka, Bangladesh. The system manages the complete lifecycle of international recruitment — from candidate sourcing and document processing through visa coordination, flight management, and deal commission tracking.

The platform replaced a fragmented spreadsheet-and-email workflow, consolidating operations across 7 distinct user roles into a single, access-controlled system. It went live at **[crm.int-shc.org](https://crm.int-shc.org)** and serves as the operational backbone of the agency.

---

## Key Metrics

| Metric | Value |
|---|---|
| Commits | 108 |
| Development Sprints | 4 |
| User Roles | 7 |
| Database Tables | 20+ |
| Production URL | crm.int-shc.org |
| Frontend Framework | React 18 + TypeScript |
| Backend Runtime | Node.js 20 + Express |
| Database | PostgreSQL 15 |
| Build Tool | Vite |
| Deployment | GCP VM + systemd |

---

## Feature Summary

### Candidate Management
- Full candidate lifecycle tracking: sourcing → screening → placement → deployment
- Document vault per candidate (passports, medical certificates, police clearances, trade certificates)
- Status pipeline with stage transitions and audit trail
- Bulk import and export tools

### Visa & Immigration Module
- Visa application tracking per destination country
- Stamping status, embassy appointment scheduling
- Country-specific compliance checklists
- Batch visa status updates

### Flight & Travel Coordination
- Flight booking records linked to candidate profiles
- Departure scheduling and airline/PNR tracking
- Group flight manifests for batch deployments
- Travel cost attribution per deal

### Deal & Commission Engine
- Deal pipeline: prospect → negotiation → closed → settled
- Multi-party commission splits across agents, sub-agents, and referral partners
- Commission ledger with payment status tracking
- Monthly revenue summaries and settlement reports

### Role-Based Access Control
Seven distinct roles with granular permission boundaries:

| Role | Primary Scope |
|---|---|
| Super Admin | Full system access, configuration |
| Agency Admin | All operational modules |
| Recruiter | Candidate management, applications |
| Visa Officer | Visa and immigration module |
| Travel Coordinator | Flight and departure management |
| Finance Officer | Deals, commissions, settlements |
| Viewer | Read-only dashboards |

### Reporting & Analytics
- Candidate conversion funnel metrics
- Monthly placement volume by country and employer
- Commission earned vs. commission pending breakdown
- Operational bottleneck indicators (days-in-stage averages)

---

## Tech Stack

### Frontend
| Layer | Technology |
|---|---|
| Framework | React 18 |
| Language | TypeScript 5 |
| Build | Vite |
| Routing | React Router v6 |
| State Management | Zustand + React Query |
| UI Components | Tailwind CSS + shadcn/ui |
| Forms | React Hook Form + Zod |
| Charts | Recharts |
| Tables | TanStack Table |

### Backend
| Layer | Technology |
|---|---|
| Runtime | Node.js 20 |
| Framework | Express.js |
| Language | TypeScript 5 |
| ORM | Prisma |
| Authentication | JWT + bcrypt |
| Validation | Zod |
| File Storage | Local + GCP Storage |
| Email | Nodemailer |

### Infrastructure
| Layer | Technology |
|---|---|
| Database | PostgreSQL 15 |
| Server | GCP Compute Engine VM |
| Process Manager | systemd |
| Reverse Proxy | Nginx |
| SSL | Let's Encrypt (Certbot) |
| Environment | .env via dotenv |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT BROWSER                           │
│                React 18 SPA · TypeScript · Vite                 │
└──────────────────────────────┬──────────────────────────────────┘
                               │ HTTPS
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                         NGINX                                   │
│              Reverse Proxy · SSL Termination                    │
│                    crm.int-shc.org                              │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                      EXPRESS API SERVER                         │
│                  Node.js 20 · TypeScript                        │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│   │  Auth    │  │Candidates│  │  Visas   │  │    Deals     │  │
│   │ Router   │  │ Router   │  │  Router  │  │   Router     │  │
│   └──────────┘  └──────────┘  └──────────┘  └──────────────┘  │
│   ┌──────────┐  ┌──────────┐  ┌──────────────────────────────┐ │
│   │ Flights  │  │  Users   │  │       Middleware Layer        │ │
│   │ Router   │  │  Router  │  │  JWT Auth · RBAC · Logging   │ │
│   └──────────┘  └──────────┘  └──────────────────────────────┘ │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                         PRISMA ORM                              │
│              Schema · Migrations · Query Builder                │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                       POSTGRESQL 15                             │
│              Managed on GCP VM · Daily Backups                  │
└─────────────────────────────────────────────────────────────────┘
```

See [ARCHITECTURE.md](./ARCHITECTURE.md) for a detailed module breakdown and database schema overview.

---

## Development Timeline

The system was built across **4 sprints**:

| Sprint | Focus | Key Deliverables |
|---|---|---|
| Sprint 1 | Foundation | Auth system, RBAC, candidate CRUD, base UI shell |
| Sprint 2 | Core Operations | Visa module, flight coordination, document vault |
| Sprint 3 | Financial Layer | Deal pipeline, commission engine, settlement ledger |
| Sprint 4 | Polish & Production | Analytics dashboard, reporting, GCP deployment, SSL |

---

## Screenshots

See [SCREENSHOTS.md](./SCREENSHOTS.md) for UI previews.

---

## About the Builder

**XERES IT** ([xeres.tech](https://xeres.tech)) is a software studio that designs and builds bespoke business systems, automation tools, and AI-powered applications for SMEs and agencies across South and Southeast Asia.

---

*This repository is a portfolio showcase. No proprietary source code, database schemas, credentials, or business logic is published here.*
