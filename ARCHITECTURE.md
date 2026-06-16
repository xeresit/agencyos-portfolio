# AgencyOS — System Architecture

> **Portfolio documentation.** This document describes the high-level architecture and design decisions of the AgencyOS CRM. No production schemas, credentials, or proprietary logic is disclosed.

---

## Table of Contents

1. [System Design Principles](#1-system-design-principles)
2. [Application Layers](#2-application-layers)
3. [Module Breakdown](#3-module-breakdown)
4. [Database Schema Overview](#4-database-schema-overview)
5. [Authentication & Authorization](#5-authentication--authorization)
6. [Data Flow: Candidate Lifecycle](#6-data-flow-candidate-lifecycle)
7. [Infrastructure Layout](#7-infrastructure-layout)
8. [Key Architectural Decisions](#8-key-architectural-decisions)

---

## 1. System Design Principles

AgencyOS was designed around three constraints specific to the client's operational environment:

- **Single-server simplicity** — No Kubernetes, no container orchestration. The client runs on a GCP VM managed by a small team. The architecture optimizes for zero-ops maintenance: systemd keeps the process alive, Nginx handles traffic, Certbot renews SSL automatically.
- **Role integrity over feature richness** — Every route, every query, every UI component is gated by the user's role. The RBAC layer was designed before any feature modules. A Finance Officer cannot accidentally read a Visa Officer's queue.
- **Audit-first data model** — Recruitment agencies in Bangladesh operate under government oversight (BMET, Wage Earners Welfare Board). The system maintains a full audit trail on all candidate and deal state changes with actor, timestamp, and previous value.

---

## 2. Application Layers

```
┌──────────────────────────────────────────────────────────┐
│  PRESENTATION LAYER                                      │
│  React 18 SPA · TypeScript · shadcn/ui · Tailwind CSS   │
│  Zustand (global state) · React Query (server state)     │
│  React Router v6 (client routing)                        │
└────────────────────────┬─────────────────────────────────┘
                         │ REST API (JSON over HTTPS)
┌────────────────────────▼─────────────────────────────────┐
│  API LAYER                                               │
│  Express.js · TypeScript · Zod validation                │
│  JWT middleware · RBAC middleware · Request logging       │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│  SERVICE LAYER                                           │
│  Business logic, domain rules, state machine transitions │
│  Commission calculation engine                           │
│  Document processing utilities                           │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│  DATA LAYER                                              │
│  Prisma ORM · PostgreSQL 15                              │
│  Migrations versioned in repo                            │
│  Relation integrity enforced at DB level                 │
└──────────────────────────────────────────────────────────┘
```

---

## 3. Module Breakdown

### 3.1 Auth Module
Handles registration, login, token issuance, and session management.

- JWT access tokens (short-lived) + refresh token rotation
- bcrypt password hashing
- Role assignment at account creation by Admin
- Token blacklist for forced logout / role change events

### 3.2 Candidate Module
The central module. All other modules reference candidates.

```
Candidate Entity
├── Personal Information
│   └── name, DOB, NID, passport number, contact
├── Application Status
│   └── pipeline stage (Sourced → Screened → Placed → Deployed → Closed)
├── Document Vault
│   └── passport, medical, PCC, trade cert, BMET card, visa copy
├── Employment History
│   └── previous overseas deployments, employer records
└── Audit Log
    └── all stage transitions with actor + timestamp
```

**Candidate Pipeline State Machine:**

```
  [Sourced] ──► [Screened] ──► [Selected] ──► [Visa Applied]
                                                      │
                                                      ▼
  [Deployed] ◄── [Flight Booked] ◄── [Visa Stamped]
       │
       ▼
  [Closed / Returned]
```

### 3.3 Visa Module
Tracks visa applications per candidate per destination.

- One candidate can have multiple visa applications (re-deployment, country change)
- Tracks: application date, embassy appointment, stamping date, expiry
- Country-specific checklist templates (Saudi Arabia, UAE, Qatar, Malaysia differ significantly)
- Batch status update for group visa processing

### 3.4 Flight Module
Manages departure logistics after visa stamping.

- Links to candidate + deal
- Stores: airline, flight number, PNR, departure date, arrival country, seat class
- Group flight manifests: multiple candidates on a single flight record
- Cost per seat attributed to the originating deal for financial reconciliation

### 3.5 Deal Module
Represents the commercial agreement with an employer/agent for a placement batch.

```
Deal Entity
├── Employer / Receiving Party
├── Country of Deployment
├── Trade / Job Category
├── Batch Size (number of workers)
├── Service Charge (per worker)
├── Commission Structure
│   ├── Agent Commission (%)
│   ├── Sub-agent Commission (%)
│   └── Referral Fee (fixed or %)
├── Payment Status
│   ├── Amount Received
│   ├── Amount Pending
│   └── Settlement Records
└── Linked Candidates (many-to-many)
```

### 3.6 Commission Engine
Calculates and tracks commission splits across multiple parties.

- Configurable split rules per deal
- Supports: percentage splits, flat fees, milestone-based payouts
- Ledger entries created on deal status transitions
- Settlement records mark individual payments as paid with date and reference

### 3.7 Reporting Module
Aggregation queries surfaced as dashboard widgets and exportable reports.

- Monthly placement volume (by country, trade, employer)
- Pipeline conversion rates (per stage, per recruiter)
- Commission earned vs. pending vs. overdue
- Days-in-stage averages (bottleneck identification)
- Excel/CSV export for all tabular reports

### 3.8 User & RBAC Module
Manages system users and enforces access boundaries.

| Role | Candidates | Visas | Flights | Deals | Commissions | Users | Reports |
|---|---|---|---|---|---|---|---|
| Super Admin | Full | Full | Full | Full | Full | Full | Full |
| Agency Admin | Full | Full | Full | Full | Full | Manage | Full |
| Recruiter | Own + Team | View | View | View | View | None | Own |
| Visa Officer | View | Full | View | View | None | None | Visa |
| Travel Coordinator | View | View | Full | View | None | None | Flight |
| Finance Officer | View | View | View | Full | Full | None | Finance |
| Viewer | Read | Read | Read | Read | Read | None | Read |

---

## 4. Database Schema Overview

The schema is organized around **five core entity clusters**. Actual column definitions, indexes, and constraints are proprietary.

```
┌─────────────────────────────────────────────────────────────┐
│                    IDENTITY CLUSTER                         │
│                                                             │
│   users ──────────────────── roles                         │
│     └── user_sessions            └── permissions           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                   CANDIDATE CLUSTER                         │
│                                                             │
│   candidates                                                │
│     ├── candidate_documents                                 │
│     ├── candidate_audit_log                                 │
│     └── candidate_employment_history                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                 IMMIGRATION CLUSTER                         │
│                                                             │
│   visa_applications                                         │
│     ├── visa_checklist_items                                │
│     └── country_requirements                                │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    TRAVEL CLUSTER                           │
│                                                             │
│   flights                                                   │
│     ├── flight_manifest (candidate ↔ flight junction)       │
│     └── travel_costs                                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                  COMMERCIAL CLUSTER                         │
│                                                             │
│   deals                                                     │
│     ├── deal_candidates (deal ↔ candidate junction)         │
│     ├── commission_rules                                     │
│     ├── commission_ledger                                   │
│     └── settlement_records                                  │
└─────────────────────────────────────────────────────────────┘
```

**Table count: 20+ tables across 5 clusters.**

Key relational constraints:
- Candidates are the central entity; visa applications, flight manifests, and deal assignments all foreign-key to `candidates`
- Commission ledger entries reference both the deal and the specific commission rule that triggered them, preserving the audit trail even if rules change later
- Audit log entries are append-only (no UPDATE or DELETE permitted at the application level)

---

## 5. Authentication & Authorization

### Token Strategy
```
Login Request
     │
     ▼
[Verify credentials] ──► [bcrypt compare]
     │
     ▼
[Issue access token]  ← JWT, 15 min TTL, signed HS256
[Issue refresh token] ← JWT, 7 day TTL, stored in httpOnly cookie
     │
     ▼
[API Request] ──► [JWT Middleware] ──► [Decode & verify]
                                              │
                                             ▼
                                    [RBAC Middleware]
                                    Check role against
                                    route permission map
                                              │
                               ┌─────────────┴─────────────┐
                               ▼                           ▼
                          [Authorized]              [403 Forbidden]
                          proceed to handler
```

### RBAC Implementation
- Permission map is a static TypeScript object (not database-driven) — roles don't change at runtime
- Every Express route is decorated with `requireRole(Role[])` middleware
- Frontend conditionally renders navigation items and action buttons based on role stored in Zustand after login
- Backend treats frontend role claims as untrusted — every request re-validates against the token

---

## 6. Data Flow: Candidate Lifecycle

```
1. SOURCING
   Recruiter creates candidate record
   └── Status: SOURCED

2. SCREENING
   Recruiter updates status, attaches documents
   └── Status: SCREENED
   └── Documents: passport, trade cert, medical

3. SELECTION
   Agency Admin links candidate to a Deal
   └── Status: SELECTED
   └── deal_candidates junction row created

4. VISA APPLICATION
   Visa Officer initiates application
   └── visa_applications record created
   └── Status: VISA_APPLIED
   └── Country checklist attached

5. VISA STAMPING
   Visa Officer records stamp date
   └── Status: VISA_STAMPED

6. FLIGHT BOOKING
   Travel Coordinator creates flight record
   └── flight_manifest row links candidate to flight
   └── Status: FLIGHT_BOOKED
   └── travel_cost attributed to deal

7. DEPLOYMENT
   Travel Coordinator confirms departure
   └── Status: DEPLOYED
   └── Commission ledger entries triggered

8. CLOSURE
   Finance Officer marks commission as settled
   └── settlement_records rows created
   └── Deal status updated to SETTLED
```

---

## 7. Infrastructure Layout

```
GCP Compute Engine VM (Debian Linux)
│
├── /etc/nginx/                    Nginx config + SSL certs
│   └── sites-available/crm        reverse proxy to :5000
│
├── /etc/letsencrypt/              Certbot-managed SSL
│
├── /etc/systemd/system/
│   ├── agencyos-api.service       Node.js API (port 5000)
│   └── postgresql.service         PostgreSQL 15
│
├── /var/www/agencyos/
│   ├── api/                       Compiled Node.js server
│   │   ├── dist/                  Compiled JS output
│   │   └── .env                   Environment config
│   └── client/                    Vite build output (static)
│
└── /var/backups/agencyos/         Daily pg_dump exports
```

**Deployment process:**
1. Pull latest build artifacts to VM
2. Run Prisma migrations: `npx prisma migrate deploy`
3. Restart API service: `sudo systemctl restart agencyos-api`
4. Nginx serves the new static frontend immediately (no restart needed)

---

## 8. Key Architectural Decisions

### Why REST and not GraphQL?
The client's operations team is not technical. REST endpoints map cleanly to business operations (POST `/candidates`, PATCH `/visas/:id/stamp`) and are trivial to document and debug. GraphQL's flexibility would have been wasted here and introduced schema complexity without benefit.

### Why PostgreSQL and not MongoDB?
The data is deeply relational — candidates link to visas, visas link to deals, deals link to commissions, commissions link to users. A document store would have required application-level joins. PostgreSQL's foreign keys and transactions give us referential integrity and the audit trail for free.

### Why Zustand over Redux?
The application has modest global state needs: the current user session, the active modal, and a handful of filter presets. Redux's boilerplate would have added hundreds of lines with no architectural benefit. Zustand provides the same guarantees in ~20 lines.

### Why server-rendered nothing?
The CRM is an internal tool accessed on office desktops. SSR's SEO and initial-load benefits are irrelevant. A Vite-built SPA with React Query cache gives the team an app-like experience on fast office internet. The simplicity of serving static files from Nginx was worth more than the marginal improvement from Next.js.

### Why systemd over Docker?
The client's GCP VM is managed by a non-DevOps engineer. systemd is preinstalled, universally documented, and requires zero container knowledge to restart, inspect logs (`journalctl`), or troubleshoot. Docker would have added an operational layer with no benefit for a single-app server.

---

*XERES IT · [xeres.tech](https://xeres.tech)*
