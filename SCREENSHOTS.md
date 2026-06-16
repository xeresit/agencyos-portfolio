# AgencyOS — UI Screenshots

> Screenshots from the live production system at [crm.int-shc.org](https://crm.int-shc.org). Candidate names, employer details, and financial figures are redacted or replaced with synthetic data.

---

## 1. Dashboard Overview

The main dashboard provides a real-time snapshot of agency operations across all modules.

**What it shows:**
- Total candidates in pipeline, broken down by stage
- Active deals and their settlement status
- Monthly placement volume chart
- Upcoming visa appointments and flight departures
- Recent activity feed

```
[ Screenshot: dashboard-overview.png ]
```

---

## 2. Candidate Pipeline

The kanban-style pipeline view allows recruiters to manage candidates through each stage of the placement process.

**What it shows:**
- Stage columns: Sourced → Screened → Selected → Visa Applied → Visa Stamped → Flight Booked → Deployed
- Candidate cards with name, trade, destination country
- Drag-to-advance stage transitions
- Filter by recruiter, country, trade

```
[ Screenshot: candidate-pipeline.png ]
```

---

## 3. Candidate Profile

The full candidate profile page consolidates all information related to a single candidate.

**What it shows:**
- Personal information panel (passport, contact, DOB)
- Current pipeline status with stage history
- Document vault with upload/download controls
- Linked visa application
- Linked flight record
- Associated deal and commission status
- Full audit log

```
[ Screenshot: candidate-profile.png ]
```

---

## 4. Document Vault

Per-candidate document management with category tagging and version tracking.

**What it shows:**
- Document list with category (Passport, Medical, PCC, Trade Cert, BMET, Visa Copy)
- Upload date and uploaded-by attribution
- Download and delete controls (role-gated)
- Missing document indicators (checklist mode)

```
[ Screenshot: document-vault.png ]
```

---

## 5. Visa Application Tracker

The visa module gives Visa Officers a dedicated workspace for managing immigration applications.

**What it shows:**
- Application list filterable by country, employer, status
- Per-application detail: embassy, appointment date, stamping date
- Country-specific compliance checklist
- Batch status update toolbar for group processing

```
[ Screenshot: visa-tracker.png ]
```

---

## 6. Flight Manifest

The flight coordination module manages departure logistics after visa stamping.

**What it shows:**
- Flight records with airline, PNR, departure date, destination
- Passenger manifest: list of candidates on each flight
- Seat cost attribution per candidate (linked to deal financials)
- Departure confirmation workflow

```
[ Screenshot: flight-manifest.png ]
```

---

## 7. Deal Pipeline

The deals module tracks commercial agreements with overseas employers and agents.

**What it shows:**
- Deal cards with employer, country, trade category, batch size
- Pipeline status: Prospect → Negotiation → Confirmed → Active → Settled
- Per-deal financial summary (total value, received, pending)
- Linked candidates count

```
[ Screenshot: deal-pipeline.png ]
```

---

## 8. Commission Ledger

The finance module provides a structured view of commission obligations and payment status.

**What it shows:**
- Commission entries per deal with party, rate, calculated amount
- Payment status: Pending / Partially Paid / Settled
- Settlement records with payment date, reference, and amount
- Monthly commission summary by party

```
[ Screenshot: commission-ledger.png ]
```

---

## 9. User Management & Roles

The admin panel for managing system users and their role assignments.

**What it shows:**
- User list with name, email, role, and last active timestamp
- Role assignment dropdown (Super Admin only)
- Account activation / deactivation controls
- Login session history per user

```
[ Screenshot: user-management.png ]
```

---

## 10. Reports & Analytics

Exportable reports across all operational modules.

**What it shows:**
- Monthly placement volume (bar chart, filterable by country and trade)
- Pipeline conversion funnel (stage-by-stage drop-off)
- Commission earned vs. pending (stacked bar)
- Days-in-stage average per recruiter
- Export to CSV / Excel

```
[ Screenshot: reports-analytics.png ]
```

---

## 11. Mobile Responsive View

The system is responsive and accessible on tablets used by field recruiters.

```
[ Screenshot: mobile-responsive.png ]
```

---

*To request a live demo of the system, contact [XERES IT](https://xeres.tech).*
