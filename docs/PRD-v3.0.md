# Product Requirements Document: Program Portfolio AI System

> **Version:** 3.0
> **Last Updated:** March 12, 2026
> **Owner:** Abe Adduru, TPM
> **Status:** Active — Enhanced for Executive Dashboard & Senior Leaders Dashboard
> **Scope:** Production SaaS — Dual Dashboard Experience

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Product Vision & Strategy](#3-product-vision--strategy)
4. [Target Users & Personas](#4-target-users--personas)
5. [Success Metrics](#5-success-metrics)
6. [Tech Stack](#6-tech-stack)
7. [Architecture Overview](#7-architecture-overview)
8. [User Stories & Epics](#8-user-stories--epics)
   - [Epic 1: Executive Dashboard](#epic-1-executive-dashboard)
   - [Epic 2: Senior Leaders Dashboard](#epic-2-senior-leaders-dashboard--new)
   - [Epic 3: AI Agent — Dashboard Chat](#epic-3-ai-agent--dashboard-chat)
   - [Epic 4: Notifications & Alerting](#epic-4-notifications--alerting)
   - [Epic 5: Reporting & Export](#epic-5-reporting--export)
   - [Epic 6: AI Agent — Slack Bot](#epic-6-ai-agent--slack-bot)
   - [Epic 7: Multi-LLM Support (BYOK)](#epic-7-multi-llm-support-byok)
   - [Epic 8: SaaS Configuration & Customization](#epic-8-saas-configuration--customization)
   - [Epic 9: Enterprise & Compliance](#epic-9-enterprise--compliance)
9. [Data Models](#9-data-models)
10. [API Endpoints](#10-api-endpoints)
11. [Non-Functional Requirements](#11-non-functional-requirements)
12. [Boundaries & Constraints](#12-boundaries--constraints)
13. [Open Questions](#13-open-questions)
14. [Roadmap Summary](#14-roadmap-summary)
15. [Changelog](#15-changelog)

---

## 1. Executive Summary

The **Program Portfolio AI System** is a production SaaS platform that gives organizations a real-time, AI-powered view of their program portfolio health. It eliminates the manual effort of compiling status updates, surfaces risks before they escalate, and provides executives and senior leaders with the right level of insight for their decision-making context.

The system delivers two distinct, purpose-built dashboard experiences:

- **Executive Dashboard** — Strategic portfolio health at a glance for C-suite and VP-level leadership. Designed for 30-second consumption. Answers: "Are we on track to hit our strategic goals? Where is the organization at risk?"

- **Senior Leaders Dashboard** — Operational depth for Directors, Program Leads, and Product Line Owners who manage specific domains. Answers: "What is the health of my portfolio segment? What needs my attention today? What are my teams' delivery risks?"

Both dashboards are powered by the same AI agent, grounded in real program data, and accessible via web and Slack.

---

## 2. Problem Statement

### For Executives
- No single source of truth for portfolio health across product lines
- Status updates arrive filtered through layers of managers — risks are often softened or buried
- Strategic alignment is opaque: no way to see which objectives have healthy program coverage vs. gaps
- Decisions are made on last week's data, not today's

### For Senior Leaders
- Managing 10–30+ programs across multiple teams requires constant context-switching
- Escalation signals get lost — a program moving from "At Risk" to "Off Track" has no automatic alert
- No cross-program dependency view — a delay in a platform program creates cascading risk that isn't visible
- Resource concentration is invisible: are 3 programs competing for the same team?

### For Program Managers
- Status reporting is a manual tax — weekly slide decks and email updates that consume hours
- The AI agent should answer stakeholder questions instantly, reducing ad-hoc reporting burden

---

## 3. Product Vision & Strategy

### Vision
Become the AI-native operating layer for program portfolio management — the tool that senior leaders open every morning before their first meeting, and that program managers trust to surface the right information to the right people automatically.

### Strategic Bets
1. **AI-first, not AI-bolted-on** — the AI agent is the primary interface, not a feature addon
2. **Dual dashboard UX** — executive-grade simplicity for the C-suite; operational depth for directors
3. **Zero-friction data** — pull from existing tools (Jira, Linear, Smartsheet) rather than asking teams to migrate
4. **BYOK / no vendor lock-in** — customers bring their own LLM keys; platform runs on any infrastructure

### Pricing Model
| Tier | Price | Users | Programs | Integrations |
|------|-------|-------|----------|--------------|
| Free | $0/mo | 1 | 5 | None |
| Starter | $99/mo | 5 | 50 | 1 |
| Pro | $299/mo | Unlimited | Unlimited | 3 |
| Enterprise | Custom | Unlimited | Unlimited | Unlimited + SSO + SLA |

---

## 4. Target Users & Personas

### Persona 1: The Executive Sponsor (C-Suite)
**Role:** CEO, CTO, CPO, COO
**Context:** Reviews portfolio health weekly or before board meetings. Has 30–60 seconds per view.
**Goals:**
- See overall portfolio health in one view
- Know immediately if a strategic objective is uncovered or at risk
- Understand launch concentration and delivery confidence
- Ask one-off questions in natural language without opening another tool

**Frustrations:**
- Receives status reports that are manually curated and potentially softened
- Cannot see portfolio trends — only point-in-time snapshots
- Has to schedule a meeting to get answers the AI could provide instantly

**Dashboard Needed:** Executive Dashboard — macro signals, strategic alignment, high-level KPIs

---

### Persona 2: The Senior Leader / Director
**Role:** VP of Engineering, Director of Product, Program Lead, Product Line Owner
**Context:** Manages a domain (product line, department, or portfolio segment). Reviews daily.
**Goals:**
- Monitor all programs within their purview in one view
- Catch escalation signals early (status degradation, milestone slippage)
- Understand team/resource allocation across programs
- Track cross-program dependencies
- Generate stakeholder-ready summaries quickly

**Frustrations:**
- Has to open Jira, Smartsheet, and email to get a full picture
- Misses escalations until it's too late
- Spends 2+ hours per week on manual status reporting
- Cross-program dependency risks are invisible until they hit

**Dashboard Needed:** Senior Leaders Dashboard — filtered to their domain, with escalation feeds, dependency view, and team load

---

### Persona 3: The Program Manager
**Role:** PM, TPM, Program Lead
**Context:** Owns 1–5 programs. Updates status weekly.
**Goals:**
- Keep program data current without manual slide-deck work
- Get answers to stakeholder questions without compiling reports
- Know which milestones are at risk before the weekly review

**Frustrations:**
- Status reporting takes hours that should go to program delivery
- Risks captured in one tool never make it to leadership view

**Dashboard Needed:** Program Detail pages + Slack bot for quick lookups

---

### Persona 4: The Team Member
**Role:** Engineer, Designer, Analyst
**Context:** Needs quick program status without context-switching
**Dashboard Needed:** Slack bot only — no dashboard access required

---

## 5. Success Metrics

### Product Health KPIs
| Metric | Target (6mo) | Target (12mo) |
|--------|-------------|---------------|
| Weekly Active Users (WAU) | 200 | 1,000 |
| Dashboard sessions per user per week | ≥ 3 | ≥ 5 |
| AI chat queries per active user per week | ≥ 5 | ≥ 10 |
| Time-to-insight (open app → first answer) | < 30 seconds | < 15 seconds |
| Slack bot weekly active users | 50 | 300 |

### Business KPIs
| Metric | Target (6mo) | Target (12mo) |
|--------|-------------|---------------|
| Paying customers | 10 | 50 |
| Net Revenue Retention | — | ≥ 110% |
| Avg contract value | $200/mo | $500/mo |
| Customer churn | < 5%/mo | < 2%/mo |

### Quality & AI KPIs
| Metric | Target |
|--------|--------|
| AI response accuracy (grounded, no hallucination) | ≥ 99% |
| AI response latency (first token) | < 2 seconds |
| Dashboard load time (P95) | < 1.5 seconds |
| API error rate | < 0.1% |
| Uptime | ≥ 99.9% |

---

## 6. Tech Stack

### Frontend
- **Next.js 14** (App Router) with TypeScript
- **Tailwind CSS** for styling
- **Recharts** for data visualizations
- **Vercel AI SDK** for chat streaming (host-agnostic)
- **Supabase Auth** (`@supabase/supabase-js`) for authentication
- **React Query / SWR** for client-side data fetching and caching

### Backend (Hybrid Architecture)
- **Data CRUD API:** Python 3.11+ with FastAPI — standalone `uvicorn` or Vercel Function
- **AI Chat API:** Next.js API route (`/app/api/chat/route.ts`) using Vercel AI SDK
- **Database:** Supabase PostgreSQL with Row-Level Security
- **Vector Store:** Supabase pgvector for RAG embeddings

### Slack Integration
- Slack HTTP/Events API (serverless) or Slack Bolt Socket Mode (self-hosted)
- Cron scheduler: APScheduler (self-hosted) or Vercel Cron (Vercel deployment)

### LLM Providers
- **Default:** Direct API keys via `llm_provider.py` (Claude, OpenAI, Gemini)
- **Optional:** Vercel AI Gateway when deployed on Vercel
- **Abstraction:** `LLMProvider` interface — zero code changes to swap providers

### Infrastructure
- **Compute:** Platform-agnostic (internal servers, Vercel, Railway, Render)
- **Supabase:** PostgreSQL, Auth, pgvector, RLS, Vault (secrets)
- **Version Control:** Git + GitHub

---

## 7. Architecture Overview

```
┌──────────────────────── COMPUTE (any host) ─────────────────────────┐
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │  FRONTEND (Next.js)                                          │     │
│  │  ├── Executive Dashboard (strategic KPIs, AI chat)          │     │
│  │  ├── Senior Leaders Dashboard (domain view, escalations)    │     │
│  │  ├── Program Detail Modal (full CRUD)                       │     │
│  │  ├── Notifications Center                                   │     │
│  │  ├── Auth Pages → Supabase Auth                            │     │
│  │  └── Admin Settings (AI, Integrations, Objectives, Users)  │     │
│  └──────────────────────┬──────────────────────────────────────┘     │
│                          │                                            │
│  ┌──────────────────────▼──────────────────────────────────────┐     │
│  │  NEXT.JS API ROUTES                                          │     │
│  │  ├── /api/chat → LLM (direct keys or optional AI Gateway)  │     │
│  │  ├── /api/notifications → Alerting engine                  │     │
│  │  ├── /api/slack/events → Slack HTTP Events                 │     │
│  │  └── /api/cron/monday-summary → Scheduler trigger          │     │
│  └──────────────────────┬──────────────────────────────────────┘     │
│                          │                                            │
│  ┌──────────────────────▼──────────────────────────────────────┐     │
│  │  FASTAPI (standalone or Vercel Function)                     │     │
│  │  ├── /api/programs (CRUD)                                   │     │
│  │  ├── /api/strategic-objectives (CRUD)                      │     │
│  │  ├── /api/integrations (sync, mappings)                    │     │
│  │  ├── /api/notifications (alerts, subscriptions)            │     │
│  │  ├── /api/reports (export, PDF generation)                 │     │
│  │  └── /api/dependencies (cross-program graph)               │     │
│  └──────────────────────┬──────────────────────────────────────┘     │
│                          │                                            │
│  ┌──────────────────────▼──────────────────────────────────────┐     │
│  │  LLM: llm_provider.py (direct) or optional AI Gateway      │     │
│  └──────────────────────────────────────────────────────────────┘     │
└─────────────────────────┬─────────────────────────────────────────────┘
                           │
┌─────────────────────────▼─────────────────────────────────────────────┐
│                          SUPABASE                                       │
│  ├── PostgreSQL (programs, risks, milestones, dependencies, orgs)     │
│  ├── pgvector (RAG embeddings, tenant-scoped)                         │
│  ├── Auth (email, magic link, SSO/SAML)                               │
│  ├── Row-Level Security (multi-tenant + role isolation)               │
│  ├── Vault (encrypted customer API keys)                              │
│  ├── raw_records + field_mappings (integration pipeline)              │
│  └── notification_subscriptions + alert_log                           │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 8. User Stories & Epics

---

### Epic 1: Executive Dashboard

> **Persona:** Executive Sponsor (C-Suite)
> **Design Principle:** 30-second insight. Everything visible without scrolling on a standard 13" laptop. No tables — only KPIs, charts, and AI.

#### User Story 1.1 — Portfolio Overview
**As an** executive sponsor
**I want** to see the overall health of all programs at a glance
**So that** I can identify where the organization needs attention before my next leadership meeting

**Acceptance Criteria — KPI Cards (Row 1):**
- [x] **Strategic Coverage Score** — % of defined strategic objectives with ≥1 active program (e.g., "7 of 9 objectives covered"). Subtitle lists uncovered objectives.
- [x] **Product Lines Under Pressure** — count of product lines with ≥2 programs At Risk or Off Track. Subtitle names the flagged product lines.
- [x] **Milestone Completion Rate** — % of milestones due this month that are Completed (e.g., "72% on track"). Subtitle shows raw counts (8 of 11).
- [x] **Upcoming Launches** — count of programs launching in next 30 days. Subtitle shows the nearest launch date.
- [ ] **Portfolio Confidence Score** *(new)* — AI-computed aggregate score (0–100) summarizing overall portfolio health based on status distribution, milestone slippage, and risk density. Color-coded: green ≥ 80, amber 60–79, red < 60.

**Acceptance Criteria — Charts (Row 2):**
- [x] **Program Velocity** — horizontal funnel chart: Discovery → Planning → In Progress → Launching → Completed
- [x] **Strategic Alignment** — grouped bar chart (strategic objectives on x-axis, program count by status on y-axis)
- [x] **Launch Cadence** — monthly bar chart: next 6 months, current month highlighted
- [x] **Portfolio Status Overview** — horizontal stacked bar: status distribution across portfolio
- [ ] **Trend Line** *(new)* — a small sparkline per KPI card showing the 8-week historical trend for each metric. Answers "is this getting better or worse?"

**Acceptance Criteria — AI Insight Banner (Row 3 — new):**
- [ ] Immediately below charts, an AI-generated insight banner displays 1–3 proactive observations about the portfolio (e.g., "Smart Home has 3 programs at risk — the highest concentration in 4 months"). Generated at page load, cached for 1 hour.
- [ ] Banner includes a direct link to ask the AI a follow-up question (opens chat widget pre-populated with the relevant question).

**Acceptance Criteria — No Program Table on Executive Dashboard:**
- [ ] The Executive Dashboard does NOT show the program table. Program-level detail belongs on the Senior Leaders Dashboard. The executive view is purposefully high-level.
- [ ] Clicking a KPI card or chart segment opens a focused drill-down modal (existing behavior — keep).

**Technical Notes:**
- All four charts use Recharts
- Single `GET /api/programs` call computes all KPIs and chart data client-side
- Portfolio Confidence Score computed server-side and cached
- AI Insight Banner calls `POST /api/agent/insights` — separate from interactive chat

---

#### User Story 1.2 — KPI Drill-Down Modals
- [x] All 4 KPI cards open drill-down modals on click with backdrop blur
- [x] Lines Under Pressure: shows product lines with 2+ flagged programs
- [x] Milestone Completion: lists milestones due this month by status
- [x] Upcoming Launches: shows programs launching in 30 days with countdown
- [ ] Portfolio Confidence Score modal: breakdown of score components (status distribution 40%, milestone rate 30%, risk density 30%) with recommendations

---

#### User Story 1.3 — Chart-to-Table Filtering (Executive Context)
- [x] Clicking any chart segment filters the program table view (on Senior Leaders Dashboard)
- [x] Portfolio Status (donut) filters by status; Velocity (bars) by stage; Alignment (bars) by status + product line; Launch Cadence by month
- [ ] Executive clicking a chart segment navigates to the Senior Leaders Dashboard with that filter pre-applied and highlighted

---

### Epic 2: Senior Leaders Dashboard *(New)*

> **Persona:** Director, VP, Program Lead, Product Line Owner
> **Design Principle:** Domain-filtered operational view. My programs. My team. My risks. Today's escalations. This week's priorities.

#### User Story 2.1 — Domain-Scoped Portfolio View
**As a** senior leader
**I want** to see a dashboard filtered to my domain (product line, team, or department)
**So that** I can manage my portfolio segment without noise from other teams

**Acceptance Criteria:**
- [ ] On first login, users are assigned a domain scope (product line, team, or "all") by an admin
- [ ] The Senior Leaders Dashboard defaults to showing only programs within the user's domain
- [ ] A domain selector in the header allows switching between domains (for leaders with cross-portfolio visibility)
- [ ] All KPIs, charts, and the program table reflect the active domain filter
- [ ] Domain filter persists across sessions

---

#### User Story 2.2 — Domain KPI Cards
**As a** senior leader
**I want** to see KPIs specific to my domain
**So that** I understand the health of my portfolio segment at a glance

**Acceptance Criteria — Domain KPI Cards:**
- [ ] **Programs in My Domain** — total count of active programs. Segmented: On Track / At Risk / Off Track / Completed.
- [ ] **Escalation Count** — programs that changed status negatively in the last 7 days (e.g., moved from On Track → At Risk). Clicking opens the Escalation Feed (Story 2.4).
- [ ] **Milestone Slippage Rate** — % of milestones in my domain that are Overdue or At Risk. Color-coded red if > 20%.
- [ ] **Team Load Concentration** — count of teams with ≥ 3 active programs. Highlights resource overload risk.

---

#### User Story 2.3 — Domain Program Table
**As a** senior leader
**I want** to see all programs in my domain in a sortable, filterable table
**So that** I can triage and prioritize without opening individual records

**Acceptance Criteria:**
- [ ] Table columns: Name, Status, Pipeline Stage, Owner, Team, Launch Date, Progress, Risk Count, Last Updated
- [ ] Filterable by: Status, Pipeline Stage, Team, Owner
- [ ] Sortable by: Status, Launch Date, Progress, Risk Count
- [ ] **Status Change Indicator** — programs whose status changed in the last 7 days show an arrow badge (↑ improved, ↓ degraded)
- [ ] **Overdue Milestone Badge** — programs with ≥1 Overdue milestone show a red badge with the count
- [ ] **High Severity Risk Badge** — programs with ≥1 open High severity risk show an amber badge
- [ ] Row click opens Program Detail Modal (existing behavior)
- [ ] Sticky header with the domain name and record count
- [ ] Table supports inline status update (edit status directly in table without opening modal)

---

#### User Story 2.4 — Escalation Feed
**As a** senior leader
**I want** to see a real-time feed of programs that need my attention
**So that** I can act on risks before they become blockers

**Acceptance Criteria:**
- [ ] An "Escalations" panel (collapsible sidebar or tab) lists all programs in my domain that meet escalation criteria
- [ ] **Escalation triggers:** status degraded (On Track → At Risk, At Risk → Off Track), new High severity risk added, milestone moved to Overdue, launch date slipped > 14 days
- [ ] Each escalation entry shows: program name, trigger reason, time since trigger, current status
- [ ] Escalation entries link directly to the program detail modal
- [ ] Escalations can be "acknowledged" — they move to an Acknowledged section but remain visible
- [ ] Escalation count shown in KPI card (Story 2.2) and in tab/nav badge

---

#### User Story 2.5 — Cross-Program Dependency View
**As a** senior leader
**I want** to see dependencies between programs in my domain
**So that** I can understand cascading risk when one program is delayed

**Acceptance Criteria:**
- [ ] Program Detail Modal includes a "Dependencies" tab listing upstream and downstream program dependencies
- [ ] A "Dependency Map" view (accessible from the Senior Leaders Dashboard header) shows a visual graph of program dependencies within the domain
- [ ] Programs on the dependency graph are color-coded by status
- [ ] If a depended-upon program is At Risk or Off Track, dependent programs are highlighted with a warning indicator
- [ ] Admin can create/edit/delete dependencies via the Program Detail Modal or a dedicated admin view

**Technical Notes:**
- New `program_dependencies` table: `(id, source_program_id, target_program_id, dependency_type, organization_id)`
- `dependency_type`: "blocks" | "depends_on" | "related_to"
- Graph rendered using a lightweight library (e.g., `react-flow` or `d3-force`)

---

#### User Story 2.6 — Team & Resource Load View
**As a** senior leader
**I want** to see how my teams are loaded across programs
**So that** I can identify overloaded teams and make resourcing decisions

**Acceptance Criteria:**
- [ ] A "Team Load" chart on the Senior Leaders Dashboard shows each team in my domain on the x-axis, with program count stacked by status (On Track / At Risk / Off Track)
- [ ] Teams with ≥ 3 active programs are highlighted in amber; ≥ 5 in red
- [ ] Clicking a team bar filters the program table to that team's programs
- [ ] Each program in the table shows the team name — programs shared between teams are noted

---

#### User Story 2.7 — Weekly Status Summary Generation
**As a** senior leader
**I want** to generate a stakeholder-ready status summary for my domain with one click
**So that** I can share portfolio health with my leadership chain without manual slide work

**Acceptance Criteria:**
- [ ] A "Generate Summary" button in the Senior Leaders Dashboard header triggers an AI-generated narrative report
- [ ] The summary covers: domain health overview, programs at risk, upcoming launches this week, key milestones due, any escalations since last summary
- [ ] Summary is generated in ≤ 10 seconds
- [ ] Summary can be copied as plain text, exported as PDF, or shared as a link (read-only view)
- [ ] Summary format can be configured: "Executive brief" (short), "Detailed report" (long)

---

#### User Story 2.8 — Mobile Responsive Design
- [x] On mobile (max-width: 768px), KPI cards and charts display in horizontal carousels
- [x] Users swipe horizontally to view the next KPI or chart
- [ ] On mobile, the program table collapses to a card stack (one card per program, swipeable)
- [ ] Escalation Feed accessible as a bottom sheet on mobile
- [ ] The AI chat widget available as a full-screen overlay on mobile

---

### Epic 3: AI Agent — Dashboard Chat

#### User Story 3.1 — Ask Questions About the Portfolio
- [x] Chat widget visible in bottom-right corner of every dashboard page
- [x] Expands into conversational interface when clicked
- [x] Responses stream in real-time (character by character)
- [x] AI responses grounded in program dataset — no hallucinated program names, statuses, or details
- [x] Conversation history maintained for session duration
- [x] Welcome message with prompt suggestions on load (no LLM call on load)

**Enhanced Acceptance Criteria:**
- [ ] **Role-Aware Responses** — when an Executive asks "what programs are at risk?" the AI provides a strategic summary (top risks by product line). When a Director asks the same question, the AI scopes the answer to their domain.
- [ ] **Proactive Escalation Queries** — if the user has unacknowledged escalations, the AI surfaces them in the welcome message: "You have 2 new escalations since yesterday. Want me to summarize them?"
- [ ] **Source Citing** — every AI response includes collapsible source references (which programs, risks, or milestones the answer was derived from)
- [ ] **Feedback Loop** — thumbs up/down per response. Low-rated responses flagged for review in admin panel.

**Sample Questions That Must Work:**
- [x] "What programs are launching this quarter?"
- [x] "Show me all at-risk programs"
- [x] "What is the status of Project Phoenix?"
- [x] "Which programs in the Smart Home product line are at risk?"
- [x] "What are the main risks across all programs?"
- [ ] "What changed in my domain this week?"
- [ ] "Which programs are most likely to slip their launch date based on current milestone trend?"
- [ ] "Compare this quarter's launch cadence to last quarter"
- [ ] "Generate a status update for the Smart Home product line"
- [ ] "What should I be worried about going into next week?"

---

#### User Story 3.2 — Context-Aware Chat
- [ ] When on a program detail page, AI knows the current program context
- [ ] AI correctly interprets ambiguous questions relative to the current program
- [ ] When on the Senior Leaders Dashboard, AI defaults to answering within the user's domain scope

---

#### User Story 3.3 — AI Proactive Insights (Scheduled)
**As a** dashboard user
**I want** the AI to proactively surface insights without me having to ask
**So that** I catch issues I didn't know to look for

**Acceptance Criteria:**
- [ ] At dashboard load, AI generates a "Today's Insights" banner with 1–3 observations
- [ ] Insights are personalized to the user's role: executive gets portfolio-level patterns; director gets domain-specific signals
- [ ] Insight types include: anomaly detection (metric moved outside normal range), trend alerts (3-week decline in milestone completion), launch clustering warnings
- [ ] Insights are cached for 1 hour and regenerated on data change
- [ ] Users can dismiss individual insights or ask the AI to explain further

---

### Epic 4: Notifications & Alerting

> **New Epic** — critical for the Senior Leaders Dashboard use case.

#### User Story 4.1 — In-App Notification Center
**As a** senior leader
**I want** to receive in-app notifications when programs in my domain change status
**So that** I am never surprised by a late-breaking escalation

**Acceptance Criteria:**
- [ ] A bell icon in the navigation shows an unread notification count badge
- [ ] Notification Center opens as a slide-over panel showing all unread and recent notifications
- [ ] Notification types:
  - Status degradation (On Track → At Risk, At Risk → Off Track)
  - New High severity risk added
  - Milestone moved to Overdue
  - Launch date slipped ≥ 14 days
  - Weekly AI summary ready
  - Integration sync failure
- [ ] Each notification links directly to the relevant program or section
- [ ] Notifications can be marked read individually or "mark all read"
- [ ] Notification preferences configurable per user (which events trigger in-app vs. email vs. Slack)

---

#### User Story 4.2 — Email Notifications
**As a** program stakeholder
**I want** to receive email alerts for critical program changes
**So that** I am notified even when I am not actively using the dashboard

**Acceptance Criteria:**
- [ ] Configurable email digest: immediate (real-time), daily summary, or weekly summary
- [ ] Immediate emails for: Off Track status, High severity risk open, launch date slipped ≥ 14 days
- [ ] Daily summary email: list of all status changes in user's domain in the past 24 hours
- [ ] Unsubscribe link in every email (CAN-SPAM compliant)
- [ ] Email templates match product brand; mobile-responsive

---

#### User Story 4.3 — Slack Notifications
- [ ] Status degradation events post to a configured Slack channel within 5 minutes
- [ ] Users can subscribe to specific programs or product lines for Slack DM alerts
- [ ] Monday morning summary (existing) enhanced with domain-scoped summaries per channel

---

### Epic 5: Reporting & Export

> **New Epic** — required for senior leaders to share portfolio status upward.

#### User Story 5.1 — Portfolio Status Report
**As a** senior leader
**I want** to export a formatted status report for my domain
**So that** I can share it with my leadership chain without copy-pasting from the dashboard

**Acceptance Criteria:**
- [ ] "Export Report" button on Senior Leaders Dashboard generates a report
- [ ] Report formats: PDF (print-ready), Markdown (for docs/wikis), JSON (for programmatic consumption)
- [ ] PDF report includes: domain KPIs, program table, escalations summary, AI-generated narrative
- [ ] Reports are shareable via a read-only link that does not require login
- [ ] Report link expires after 7 days (configurable by admin)
- [ ] Report generation ≤ 15 seconds

---

#### User Story 5.2 — Historical Trend Data
**As an** executive
**I want** to see how portfolio health metrics have trended over the past quarter
**So that** I can evaluate whether the organization is improving or declining

**Acceptance Criteria:**
- [ ] Each KPI card shows an 8-week sparkline trend
- [ ] "Trends" view shows all KPIs over a configurable time window (4 weeks, 8 weeks, 12 weeks, 6 months)
- [ ] Trend data stored in a `portfolio_snapshots` table: daily snapshot of all KPI values per organization
- [ ] Snapshot is written by a nightly cron job
- [ ] AI can answer questions about trends: "Is our milestone completion rate improving?"

**Technical Notes:**
- New table: `portfolio_snapshots (id, organization_id, snapshot_date, kpi_data JSONB)`
- Cron job runs nightly at midnight UTC

---

#### User Story 5.3 — Program History & Audit Trail
**As a** program manager
**I want** to see the full history of changes to a program
**So that** I can understand how and why the program reached its current state

**Acceptance Criteria:**
- [ ] Program Detail Modal includes a "History" tab
- [ ] Every status change, milestone update, and risk edit is logged with: timestamp, changed by, old value, new value
- [ ] AI can be asked "What happened to Project Phoenix over the last month?" and will synthesize the audit trail into a narrative
- [ ] History is immutable — no records can be deleted from audit trail

**Technical Notes:**
- New table: `program_audit_log (id, program_id, organization_id, changed_by, field_name, old_value, new_value, changed_at)`

---

### Epic 6: AI Agent — Slack Bot

#### User Story 6.1 — Ask Questions in Slack
- [ ] DM the bot with a program-related question → receive a relevant answer
- [ ] @mention the bot in a channel → bot replies in-thread
- [ ] Bot responses grounded in program dataset (no hallucinations)
- [ ] Bot handles unanswerable questions gracefully

**Enhanced Acceptance Criteria:**
- [ ] Bot response includes a "View in Dashboard" deep link to the relevant program or dashboard view
- [ ] Bot supports follow-up questions within the same Slack thread (conversation memory)

---

#### User Story 6.2 — Proactive Monday Morning Summary
- [ ] Every Monday at 9:00 AM, bot posts a domain-scoped summary to configured Slack channels
- [ ] Summary covers: portfolio health, programs launching this week, At Risk / Off Track programs, key milestones due
- [ ] Summary written in natural language (not a data dump)
- [ ] Per-channel domain scoping: `#smart-home-programs` gets Smart Home summary; `#portfolio-leadership` gets full portfolio summary

---

#### User Story 6.3 — Escalation Alerts in Slack
- [ ] When a program status degrades, the bot automatically posts an alert to the configured escalation channel within 5 minutes
- [ ] Alert format: program name, old status → new status, owner, launch date, AI-suggested next action
- [ ] Alert includes a button to "View in Dashboard" (deep link)

---

### Epic 7: Multi-LLM Support (BYOK)

#### User Story 7.1 — Swap LLM Providers Without Code Changes
- [x] `LLM_PROVIDER=claude` + Anthropic API key → agent uses Claude
- [x] `LLM_PROVIDER=openai` + OpenAI API key → agent uses GPT-4
- [x] Both providers return coherent, grounded answers
- [x] No code changes required — only `.env` values
- [ ] Add support for **Google Gemini** via `LLM_PROVIDER=gemini` + `GEMINI_API_KEY`
- [ ] Add support for **Azure OpenAI** via `LLM_PROVIDER=azure-openai` + Azure credentials

---

#### User Story 7.2 — Optional Managed Gateway
- [ ] Default: direct API keys via `llm_provider.py` (works on any host)
- [ ] Optional: Vercel AI Gateway when deployed on Vercel
- [ ] Customer API keys encrypted at rest in Supabase Vault
- [ ] Admin can select model via admin settings UI

---

### Epic 8: SaaS Configuration & Customization

#### User Story 8.1 — Configure Organization-Specific Terminology
- [ ] Admin uploads terminology dictionary (acronym → full term)
- [ ] AI uses org-specific terminology in responses
- [ ] Complete data isolation between tenants

---

#### User Story 8.2 — Configure Strategic Objectives
- [x] Admin creates, edits, deletes strategic objectives via UI
- [ ] Objectives can be weighted by importance (1–5 priority score)
- [ ] AI incorporates objective weights when analyzing strategic coverage

---

#### User Story 8.3 — Configure Integration Data Sources (AI-Driven Normalization)
- [ ] Connect to Jira, Linear, Smartsheet (OAuth or API key)
- [ ] AI proposes field mappings with confidence scores on first sync
- [ ] Admin reviews AI-proposed mappings; corrections cached per org + tool
- [ ] Webhook-first updates, daily full sync as reconciliation
- [ ] Integration failures trigger alerts

**Three-Layer Integration Pipeline:**
```
Layer 1: RAW INGESTION
  → Thin adapters per tool (auth + raw JSON fetch, no mapping logic)
  → Raw records stored in raw_records (JSONB) as-is

Layer 2: AI NORMALIZATION
  → LLM reads raw record + target schema → maps fields + confidence + reasoning
  → Human reviews low-confidence mappings (once per field type, not per record)
  → Corrections cached in field_mappings table

Layer 3: NORMALIZED STORE
  → Clean data written to programs, risks, milestones
  → Ready for dashboard, RAG, AI chat
```

**Connector Priority:**
1. Linear *(partially done — v2.5)*
2. Jira Cloud
3. Smartsheet
4. CSV / manual upload (fallback)

---

#### User Story 8.4 — Configure AI Behavior & Tone
- [ ] Admin configures AI tone: formal, casual, technical, executive
- [ ] Admin sets analysis priorities: risk focus, timeline focus, resource focus
- [ ] Changes apply immediately without restart

---

#### User Story 8.5 — Multi-Tenant User Management
- [ ] Admin invites team members with role-based permissions
- [ ] Roles: Executive Viewer (read-only, executive dashboard), Senior Leader (read-only, scoped domain), Program Manager (full CRUD for own programs), Admin (full access)
- [ ] Users limited to specific product lines or teams by admin
- [ ] Audit log for all user actions
- [ ] SSO integration (SAML 2.0 / OIDC)

---

### Epic 9: Enterprise & Compliance *(New)*

#### User Story 9.1 — Single Sign-On (SSO)
**As an** enterprise customer
**I want** to authenticate users via our corporate identity provider
**So that** we do not maintain separate credentials for this product

**Acceptance Criteria:**
- [ ] SAML 2.0 support (Okta, Azure AD, Google Workspace)
- [ ] OIDC support
- [ ] SSO enforced per organization (admin can disable email/password login)
- [ ] User provisioning and deprovisioning synced with IdP (SCIM)

---

#### User Story 9.2 — Audit Logging
**As an** enterprise compliance officer
**I want** a complete audit trail of all user actions and data access
**So that** we can satisfy compliance review requirements

**Acceptance Criteria:**
- [ ] Every API call that reads or modifies data is logged: user, action, resource, timestamp, IP
- [ ] Audit log is immutable and tamper-evident
- [ ] Audit log exportable as CSV or JSON for compliance review
- [ ] Audit log retained for minimum 1 year

---

#### User Story 9.3 — Data Residency & Compliance
**As an** enterprise customer
**I want** to ensure data stays within approved geographic regions
**So that** we comply with GDPR, CCPA, and our internal data governance policies

**Acceptance Criteria:**
- [ ] Data residency options: US, EU, customer-specified Supabase region
- [ ] GDPR: right to erasure implemented (user data deletion within 30 days of request)
- [ ] GDPR: data processing agreement available upon request
- [ ] SOC 2 Type II certification roadmap documented and actioned

---

## 9. Data Models

### Program
```typescript
interface Program {
  id: string;
  name: string;
  description: string;
  status: "On Track" | "At Risk" | "Off Track" | "Completed";
  owner: string;
  team: string;
  productLine: string;
  pipelineStage: "Discovery" | "Planning" | "In Progress" | "Launching" | "Completed";
  strategicObjectives: string[];
  launchDate: string;
  progress: number;           // 0–100
  risks: Risk[];
  milestones: Milestone[];
  dependencies: ProgramDependency[];   // new
  lastUpdate: string;
  statusChangedAt?: string;           // new — for escalation detection
  syncSource?: "manual" | "linear" | "jira" | "smartsheet"; // new
  organizationId: string;
}
```

### Risk
```typescript
interface Risk {
  id: string;
  programId: string;
  title: string;
  severity: "High" | "Medium" | "Low";
  description: string;
  mitigation: string;
  status: "Open" | "Mitigated" | "Closed";
  createdAt: string;
  updatedAt: string;
}
```

### Milestone
```typescript
interface Milestone {
  id: string;
  programId: string;
  name: string;
  dueDate: string;
  completedDate: string | null;
  status: "Pending" | "In Progress" | "Completed" | "Overdue" | "At Risk";
  originalDueDate?: string;   // new — detect slippage
}
```

### ProgramDependency *(new)*
```typescript
interface ProgramDependency {
  id: string;
  sourceProgramId: string;
  targetProgramId: string;
  dependencyType: "blocks" | "depends_on" | "related_to";
  organizationId: string;
}
```

### Notification *(new)*
```typescript
interface Notification {
  id: string;
  userId: string;
  organizationId: string;
  type: "status_degraded" | "risk_added" | "milestone_overdue" | "launch_slipped" | "sync_failed" | "summary_ready";
  title: string;
  body: string;
  resourceType: "program" | "risk" | "milestone";
  resourceId: string;
  read: boolean;
  createdAt: string;
}
```

### Portfolio Snapshot *(new)*
```typescript
interface PortfolioSnapshot {
  id: string;
  organizationId: string;
  snapshotDate: string;   // ISO date (daily)
  kpiData: {
    strategicCoverageScore: number;
    linesUnderPressure: number;
    milestoneCompletionRate: number;
    upcomingLaunches: number;
    portfolioConfidenceScore: number;
    statusDistribution: Record<string, number>;
  };
}
```

### AI Chat Request / Response
```typescript
interface ChatRequest {
  message: string;
  history: ChatMessage[];
  context?: {
    programId?: string;
    domainFilter?: string;     // new — user's domain scope
    userRole?: string;         // new — executive | senior_leader | program_manager
  };
}

interface ChatResponse {
  answer: string;
  sources: Source[];
  confidence: "high" | "medium" | "low";
  suggestedFollowUps?: string[];   // new
}
```

---

## 10. API Endpoints

### Programs
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/programs` | List all programs. Supports `?status=`, `?productLine=`, `?team=`, `?domain=` filters |
| GET | `/api/programs/:id` | Get a single program (includes risks, milestones, dependencies) |
| POST | `/api/programs` | Create a new program |
| PATCH | `/api/programs/:id` | Update a program |
| DELETE | `/api/programs/:id` | Delete a program (cascades risks, milestones) |

### Risks
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/programs/:id/risks` | Add a risk |
| PATCH | `/api/programs/:id/risks/:riskId` | Update a risk |
| DELETE | `/api/programs/:id/risks/:riskId` | Delete a risk |

### Milestones
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/programs/:id/milestones` | Add a milestone |
| PATCH | `/api/programs/:id/milestones/:milestoneId` | Update a milestone |
| DELETE | `/api/programs/:id/milestones/:milestoneId` | Delete a milestone |

### Dependencies *(new)*
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/programs/:id/dependencies` | List dependencies for a program |
| POST | `/api/dependencies` | Create a dependency between two programs |
| DELETE | `/api/dependencies/:id` | Delete a dependency |
| GET | `/api/dependencies/graph` | Return full dependency graph for org (for visualization) |

### Notifications *(new)*
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/notifications` | List notifications for current user |
| PATCH | `/api/notifications/:id/read` | Mark notification as read |
| PATCH | `/api/notifications/read-all` | Mark all notifications read |
| GET | `/api/notifications/preferences` | Get notification preferences |
| PATCH | `/api/notifications/preferences` | Update notification preferences |

### Reports *(new)*
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/reports/generate` | Generate a portfolio status report |
| GET | `/api/reports/:id` | Retrieve a generated report |
| GET | `/api/reports/share/:token` | Public read-only report view (no auth required) |

### Snapshots *(new)*
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/snapshots` | List portfolio snapshots for trend view |
| GET | `/api/snapshots/latest` | Get the most recent snapshot |

### Organization
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/org/data-source` | Get org data source mode |
| PATCH | `/api/org/settings` | Update org settings (AI tone, domain config) |

### AI Agent
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/agent/chat` | Submit chat message → SSE stream |
| POST | `/api/agent/summary` | Generate portfolio summary (internal, Slack scheduler) |
| POST | `/api/agent/insights` | Generate proactive AI insights for dashboard banner |
| POST | `/api/agent/report` | Generate narrative report for export |

### Strategic Objectives
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/strategic-objectives` | List objectives |
| POST | `/api/strategic-objectives` | Create objective |
| PATCH | `/api/strategic-objectives/:id` | Update objective |
| DELETE | `/api/strategic-objectives/:id` | Delete objective |

---

## 11. Non-Functional Requirements

### Performance
| Requirement | Target |
|------------|--------|
| Dashboard initial load (P95) | < 1.5 seconds |
| AI first-token latency | < 2 seconds |
| AI full response (P95) | < 10 seconds |
| Report generation | < 15 seconds |
| API response time (P95, non-AI) | < 300ms |
| Data sync (Jira/Linear, incremental) | < 60 seconds |

### Reliability
| Requirement | Target |
|------------|--------|
| Uptime SLA | ≥ 99.9% |
| Scheduled job success rate (Slack summary) | ≥ 99% |
| Data sync reliability | ≥ 99% (retry on failure) |

### Security
- All API calls authenticated (JWT via Supabase Auth)
- Row-Level Security on all database tables (no cross-tenant access possible at DB layer)
- Customer API keys stored in Supabase Vault (never plaintext in DB)
- HTTPS enforced everywhere; no plaintext API calls
- Rate limiting on AI endpoints: 60 requests/user/hour
- OWASP Top 10 mitigations in place

### Accessibility
- WCAG 2.1 AA compliance for all dashboard components
- All charts have accessible text alternatives (aria-labels, data tables)
- Keyboard navigable throughout
- Color blind-safe color palette for status indicators (not red/green only — uses icons + labels)

### Scalability
- Multi-tenant architecture supports 1,000+ organizations without schema changes
- pgvector index supports 1M+ embeddings per tenant
- Dashboard handles portfolios of 500+ programs without performance degradation

---

## 12. Boundaries & Constraints

### Always Do
- Ground all AI responses in retrieved data — never answer from general knowledge about programs
- Include source references in AI responses
- Handle LLM API errors gracefully
- Keep API keys out of code — `.env` files exclusively
- Scope all database queries by `organization_id`

### Ask First
- Adding new LLM providers beyond the supported list
- Changing the core data schema (affects all connectors and embeddings)
- Adding new Slack interaction patterns
- Modifying Row-Level Security policies
- Adding new pricing tiers

### Never Do
- Commit API keys, tokens, or secrets to the repository
- Allow AI to make claims about programs not in the dataset
- Hard-code LLM provider — use abstraction layer
- Return raw database errors to the frontend
- Store customer API keys in plaintext
- Allow cross-tenant data leakage

---

## 13. Open Questions

| Question | Status | Owner | Due |
|----------|--------|-------|-----|
| Which Slack workspace for testing? | Open | Abe | Q1 2026 |
| SOC 2 Type II — when do we start formal audit readiness? | Open | Leadership | Q2 2026 |
| For Senior Leaders Dashboard: does "domain" map to product line, team, or a custom hierarchy? | Open | Design | Q1 2026 |
| Dependency graph: do we infer dependencies from Jira/Linear epic relationships, or require manual entry? | Open | Engineering | Q2 2026 |
| Portfolio Confidence Score formula: which weights for status / milestone rate / risk density? | Open | TPM | Q1 2026 |
| Report sharing: should shared reports require any form of email gate for analytics? | Open | Product | Q2 2026 |
| Notification delivery: build email delivery in-house (Resend/SendGrid) or use Supabase's notification service? | Open | Engineering | Q1 2026 |
| GDPR erasure: 30-day window — is this sufficient for enterprise customers? | Open | Legal | Q2 2026 |

---

## 14. Roadmap Summary

> See `ROADMAP.md` for full phased delivery plan with milestones, dependencies, and acceptance gates.

| Phase | Name | Target | Status |
|-------|------|--------|--------|
| Phase 0 | Prototype | Feb 2026 | ✅ Complete |
| Phase 1 | Production Foundation | Mar 2026 | 🔄 In Progress |
| Phase 2 | Senior Leaders Dashboard | Apr 2026 | 📋 Planned |
| Phase 3 | Notifications & Alerting | May 2026 | 📋 Planned |
| Phase 4 | Reporting & Trends | Jun 2026 | 📋 Planned |
| Phase 5 | Integrations (Jira, Smartsheet) | Jul–Aug 2026 | 📋 Planned |
| Phase 6 | Enterprise (SSO, Audit, Compliance) | Sep–Oct 2026 | 📋 Planned |
| Phase 7 | AI Intelligence Layer | Nov–Dec 2026 | 📋 Planned |

---

## 15. Changelog

### v3.0 — March 12, 2026
- **Senior Leaders Dashboard (Epic 2)**: Full new epic with 8 user stories covering domain-scoped views, escalation feed, cross-program dependency map, team load chart, and weekly summary generation. This is the primary new feature set differentiating from the Executive Dashboard.
- **Executive Dashboard Enhancements**: Added Portfolio Confidence Score KPI, AI Insight Banner, trend sparklines per KPI card, and explicit removal of the program table from the executive view (moved to Senior Leaders Dashboard).
- **Notifications & Alerting (Epic 4)**: New epic covering in-app notification center, email digest, and enhanced Slack alerting. Escalation Feed is a key feature for Senior Leaders.
- **Reporting & Export (Epic 5)**: New epic covering PDF/Markdown/JSON report generation, read-only shareable links, portfolio snapshot trend data, and program audit trail.
- **Persona Definitions**: Clarified and formalized 4 personas (Executive Sponsor, Senior Leader/Director, Program Manager, Team Member) with distinct dashboard needs mapped per persona.
- **Success Metrics**: Added product health, business, and AI quality KPIs with 6-month and 12-month targets.
- **New Data Models**: `ProgramDependency`, `Notification`, `PortfolioSnapshot`, enhanced `ChatRequest/Response` with role awareness.
- **New API Endpoints**: Dependencies, Notifications, Reports, Snapshots, `POST /api/agent/insights`, `POST /api/agent/report`.
- **Non-Functional Requirements**: Added performance targets, reliability SLAs, security requirements, accessibility (WCAG 2.1 AA), and scalability targets.
- **Enterprise & Compliance (Epic 9)**: New epic covering SSO (SAML/OIDC/SCIM), immutable audit logging, and GDPR/SOC 2 compliance roadmap.
- **AI Enhancements**: Role-aware responses (executive vs. director scoping), source citations, feedback loop (thumbs up/down), proactive insights with anomaly detection.
- **Roadmap Summary**: Added summary table pointing to full ROADMAP.md.
- **Open Questions**: Refreshed with current blockers and owners.

### v2.6 — February 17, 2026
*(see original PRD history)*

### v2.5 — February 12, 2026
*(see original PRD history)*

### v2.4 — February 10, 2026
*(see original PRD history)*

### v2.3 — February 10, 2026
*(see original PRD history)*

### v2.2 — February 9, 2026
*(see original PRD history)*

### v2.1 — February 9, 2026
*(see original PRD history)*

### v2.0 — February 9, 2026
*(see original PRD history)*

### v1.x — February 1–6, 2026
*(see original PRD history)*
