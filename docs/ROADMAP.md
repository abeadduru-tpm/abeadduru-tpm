# Product Roadmap: Program Portfolio AI System

> **Version:** 1.0
> **Last Updated:** March 12, 2026
> **Owner:** Abe Adduru, TPM
> **Horizon:** March 2026 – December 2026

---

## Roadmap Philosophy

This roadmap is organized around **value delivery to the two primary personas** — the Executive Sponsor and the Senior Leader — with each phase building on the previous. We ship in 4–6 week sprints, prioritizing features that:

1. **Reduce manual work** for the people who will champion adoption (Senior Leaders)
2. **Build executive confidence** in the system as a trusted source of truth
3. **De-risk the integration story** — pulling live data before asking customers to replace existing tools
4. **Expand the moat** through AI capabilities competitors cannot easily replicate

---

## Phase Overview

```
 MAR 2026       APR 2026       MAY 2026       JUN 2026       JUL-AUG 2026   SEP-OCT 2026   NOV-DEC 2026
 ─────────────  ─────────────  ─────────────  ─────────────  ─────────────  ─────────────  ─────────────
 Phase 1        Phase 2        Phase 3        Phase 4        Phase 5        Phase 6        Phase 7
 Production     Senior Leaders Notifications  Reporting &    Integrations   Enterprise     AI
 Foundation     Dashboard      & Alerting     Trends         (Jira, etc.)   & Compliance   Intelligence
 ─────────────  ─────────────  ─────────────  ─────────────  ─────────────  ─────────────  ─────────────
 ✅ Auth        🎯 Domain View  🔔 In-App     📊 PDF Export   🔗 Jira        🔐 SSO         🤖 Anomaly
 ✅ Multi-tenant🎯 Escalations  🔔 Email       📈 KPI Trends   🔗 Smartsheet  📋 SOC 2       🤖 Forecasting
 ✅ Exec Dash   🎯 Dep Map     🔔 Slack Alerts📋 Audit Trail  🗂 CSV Upload  👥 SCIM        🤖 Coaching
 🔄 Exec Polish 🎯 Team Load   🔔 Prefs                      🤖 AI Mapping  📜 GDPR        🤖 Benchmarks
```

---

## Phase 0: Prototype ✅ Complete
**Completed:** February 2026

### What Was Delivered
- Working end-to-end prototype with 30 synthetic programs
- Executive Dashboard: KPI cards, 4 charts, program table, program detail
- AI chat agent with RAG (pgvector), grounded responses, real-time streaming
- Slack bot: bidirectional Q&A, Monday morning summary
- Multi-LLM support: Claude + OpenAI via `LLM_PROVIDER` env var
- Interactive KPI modals, chart-to-table filtering, mobile carousels
- Full CRUD for programs, risks, milestones
- Linear integration (Layer 1 + 3)
- Supabase Auth, pgvector RAG, multi-tenant schema

### Prototype Exit Criteria ✅
- [x] AI agent answers 6+ sample questions accurately with no hallucinations
- [x] Both LLM providers (Claude, OpenAI) operational via env switch
- [x] Dashboard loads with KPIs and charts from live Supabase data
- [x] Slack bot delivers Monday summary and responds to DMs
- [x] App deployed to Vercel at `tpm-ai.vercel.app`

---

## Phase 1: Production Foundation
**Target:** March 2026 (4 weeks)
**Status:** In Progress

### Objective
Harden the existing Executive Dashboard for production use. Fix known gaps from v2.x, complete the executive experience, and establish the technical foundation for Phase 2.

### Features

#### 1.1 Executive Dashboard Polish
- [ ] **Portfolio Confidence Score** — AI-computed aggregate score (0–100) with color-coded badge on dashboard header. Score components: status distribution (40%), milestone completion rate (30%), risk density (30%).
- [ ] **AI Insight Banner** — Auto-generated 1–3 proactive observations at dashboard load. Cached 1 hour. Links to AI chat with pre-populated follow-up question.
- [ ] **Remove program table from Executive Dashboard** — Exec view is chart + KPI only. Program table moves to Senior Leaders Dashboard.
- [ ] **KPI Trend Sparklines** — 8-week trend sparkline per KPI card (requires Portfolio Snapshot foundation below).
- [ ] **Portfolio Confidence Score Drill-Down Modal** — breakdown of score components + AI recommendations.

#### 1.2 Portfolio Snapshot Infrastructure *(technical foundation for trends)*
- [ ] `portfolio_snapshots` table in Supabase: daily snapshot of all KPI values per org
- [ ] Nightly cron job (midnight UTC) to write snapshot
- [ ] `GET /api/snapshots` endpoint
- [ ] Snapshots used for KPI sparklines (8 weeks of data = 8 snapshot rows)

#### 1.3 Context-Aware AI Chat
- [ ] AI chat scoped to user's role (executive vs. director) — role passed in `ChatRequest.context.userRole`
- [ ] Executive AI: portfolio-level summaries; Director AI: domain-scoped answers
- [ ] Chat widget passes `context.domainFilter` when on Senior Leaders Dashboard

#### 1.4 Production Hardening
- [ ] Rate limiting on AI endpoints (60 req/user/hour)
- [ ] WCAG 2.1 AA compliance audit on all existing components — fix any failures
- [ ] Color blind-safe status colors (not red/green-only; add icons + text labels)
- [ ] Error boundary improvements — all API failures show user-friendly states, not spinners
- [ ] `POST /api/agent/insights` endpoint for AI banner (separate from interactive chat)

### Phase 1 Exit Criteria
- [ ] Portfolio Confidence Score live on Executive Dashboard with drill-down modal
- [ ] AI Insight Banner generates correctly on page load with ≤ 2 second delay
- [ ] Portfolio Snapshot table populated with ≥ 1 row (seed historic data backfilled)
- [ ] No WCAG 2.1 AA failures on Executive Dashboard
- [ ] AI rate limiting operational and tested

### Dependencies
- Supabase schema migration for `portfolio_snapshots`
- Cron job setup (Vercel Cron or APScheduler)

---

## Phase 2: Senior Leaders Dashboard
**Target:** April 2026 (4–5 weeks)
**Status:** Planned

### Objective
Build the Senior Leaders Dashboard — the primary driver of daily active use. This is the high-retention feature: leaders who see their escalations and domain health here every morning will not cancel.

### Features

#### 2.1 Domain Scoping System
- [ ] Domain assignment per user (product line, team, or custom) — set by admin in user management
- [ ] Domain selector in dashboard header (for leaders with cross-portfolio visibility)
- [ ] All KPIs, charts, and tables filtered to active domain
- [ ] Domain filter persists across sessions (localStorage + DB)

#### 2.2 Senior Leaders KPI Cards
- [ ] **Programs in My Domain** — count by status (On Track / At Risk / Off Track / Completed)
- [ ] **Escalation Count** — programs with status degraded in last 7 days. Red badge. Clicking opens Escalation Feed.
- [ ] **Milestone Slippage Rate** — % of milestones Overdue or At Risk in domain. Red if > 20%.
- [ ] **Team Load Concentration** — teams with ≥ 3 active programs flagged amber.

#### 2.3 Domain Program Table
- [ ] Columns: Name, Status, Stage, Owner, Team, Launch Date, Progress, Risk Count, Last Updated
- [ ] Filter by: Status, Stage, Team, Owner
- [ ] Sort by: Status, Launch Date, Progress, Risk Count
- [ ] Status Change Badge (↑/↓ for programs that changed status in last 7 days)
- [ ] Overdue Milestone Badge (red, with count)
- [ ] High Severity Risk Badge (amber)
- [ ] Inline status update (edit status directly in table row)
- [ ] Sticky header with domain name + record count

#### 2.4 Escalation Feed
- [ ] Collapsible "Escalations" panel on Senior Leaders Dashboard
- [ ] Escalation triggers: status degraded, new High risk, milestone Overdue, launch slipped ≥ 14 days
- [ ] Each entry: program name, trigger reason, time since trigger, current status, link to detail modal
- [ ] "Acknowledge" action per entry
- [ ] Badge in navigation showing unread escalation count

#### 2.5 Cross-Program Dependency View
- [ ] `program_dependencies` table in Supabase
- [ ] Dependencies tab in Program Detail Modal (upstream + downstream)
- [ ] Dependency Map view (visual graph, color-coded by status)
- [ ] Warning indicator on dependent programs when a dependency is At Risk / Off Track
- [ ] Admin CRUD for dependencies in Program Detail Modal

#### 2.6 Team & Resource Load Chart
- [ ] Stacked bar chart: teams on x-axis, program count by status on y-axis
- [ ] Color thresholds: amber at ≥ 3 programs, red at ≥ 5 programs per team
- [ ] Click team bar → filter domain program table to that team
- [ ] Added to Senior Leaders Dashboard as Row 2, Chart 4

#### 2.7 Weekly Status Summary Generator
- [ ] "Generate Summary" button in Senior Leaders Dashboard header
- [ ] AI generates narrative: health overview, at-risk programs, upcoming launches, key milestones, escalations
- [ ] Generation ≤ 10 seconds
- [ ] Copy as plain text
- [ ] Export as PDF (basic styling, one-page)
- [ ] Format toggle: "Executive Brief" (short) vs "Detailed Report" (long)

#### 2.8 Mobile Program Card Stack
- [ ] On mobile, program table collapses to swipeable card stack
- [ ] Each card: name, status badge, launch date, risk count, owner
- [ ] Tap card opens Program Detail Modal (full screen on mobile)
- [ ] Escalation Feed as bottom sheet on mobile

### Phase 2 Exit Criteria
- [ ] Senior Leaders Dashboard accessible at `/senior-dashboard` with domain filter active
- [ ] Escalation Feed surfaces at least 1 escalation from test data
- [ ] Dependency Map renders for a test set of 5+ programs with 3+ dependencies
- [ ] Weekly Summary Generator produces a complete, accurate narrative in ≤ 10 seconds
- [ ] Mobile card stack functional on iOS Safari and Chrome Android

### Dependencies
- Phase 1 domain scoping model (user domain assignment)
- `program_dependencies` schema migration
- `react-flow` or equivalent dependency graph library evaluated and selected

---

## Phase 3: Notifications & Alerting
**Target:** May 2026 (3–4 weeks)
**Status:** Planned

### Objective
Ensure senior leaders and program managers are alerted to critical changes even when they are not actively watching the dashboard. Notifications are the "always-on" signal layer.

### Features

#### 3.1 In-App Notification Center
- [ ] Bell icon in nav with unread badge count (real-time via Supabase Realtime or polling)
- [ ] Notification slide-over panel: all unread + recent (last 30 days)
- [ ] Notification types: status degraded, new High risk, milestone Overdue, launch slipped, sync failed, summary ready
- [ ] Mark read individually or "mark all read"
- [ ] Each notification links to relevant program/section
- [ ] `notifications` table in Supabase

#### 3.2 Notification Generation Engine
- [ ] Backend service evaluates escalation triggers on every data write
- [ ] Triggers: status degraded, High severity risk created, milestone → Overdue, `launchDate` moved ≥ 14 days
- [ ] Notifications written to `notifications` table and scoped by user domain
- [ ] Deduplication: same trigger for same program within 24 hours → single notification

#### 3.3 Email Notifications
- [ ] Email delivery via Resend (or SendGrid) — select vendor in Phase 3 planning
- [ ] Immediate email for: Off Track status, High risk opened, launch slipped ≥ 14 days
- [ ] Daily digest: all changes in user's domain in past 24 hours
- [ ] Weekly digest: aligned with Monday morning Slack summary
- [ ] Unsubscribe link in every email
- [ ] Mobile-responsive email templates

#### 3.4 Notification Preferences
- [ ] Per-user settings: which event types → in-app, email (immediate/daily/weekly), Slack DM
- [ ] Preferences page at `/settings/notifications`
- [ ] Admin can set organization-level defaults for notification preferences

#### 3.5 Enhanced Slack Escalation Alerts
- [ ] Status degradation events auto-post to configured escalation channel within 5 minutes
- [ ] Alert includes: program name, old status → new status, owner, launch date, AI-suggested next action
- [ ] "View in Dashboard" deep link button on Slack alert
- [ ] Domain-scoped Slack channels (e.g., `#smart-home-escalations` only gets Smart Home alerts)

### Phase 3 Exit Criteria
- [ ] In-app notification center showing at least 3 notification types live in test environment
- [ ] Email delivery functional (test mode) with correct content for each notification type
- [ ] Slack escalation alert fires within 5 minutes of a status degradation in test data
- [ ] Notification preferences page functional

### Dependencies
- Phase 2 escalation triggers defined (status change detection logic)
- Email vendor selected and API key provisioned
- Supabase Realtime evaluated for notification badge updates

---

## Phase 4: Reporting & Trends
**Target:** June 2026 (4 weeks)
**Status:** Planned

### Objective
Give senior leaders the tools to close the loop: generate a shareable status report in one click, and view historical trend data to demonstrate portfolio improvement (or flag decline) to their leadership chain.

### Features

#### 4.1 Portfolio Status Report (PDF Export)
- [ ] "Export Report" button on Senior Leaders Dashboard header
- [ ] Formats: PDF, Markdown, JSON
- [ ] PDF content: domain name, generated date, KPI summary, program table (top 20 by risk), escalations since last report, AI narrative (from Summary Generator)
- [ ] PDF styled with product branding (logo placeholder, color scheme)
- [ ] Generation ≤ 15 seconds
- [ ] Shareable read-only link (no login required, expires 7 days)
- [ ] `reports` table: stores generated report metadata + link token

#### 4.2 Historical KPI Trends View
- [ ] `/trends` page (or tab on Senior Leaders Dashboard) showing all KPIs over configurable window: 4w, 8w, 12w, 6mo
- [ ] Line charts per KPI using Recharts `LineChart`
- [ ] Data sourced from `portfolio_snapshots` table (built in Phase 1)
- [ ] AI can answer trend questions: "Is our milestone completion rate improving this quarter?"

#### 4.3 Program Audit Trail
- [ ] `program_audit_log` table: every field change logged with timestamp, user, old/new value
- [ ] "History" tab in Program Detail Modal showing chronological change log
- [ ] AI can synthesize audit trail into narrative: "What happened to Project Phoenix over the last month?"
- [ ] Audit log immutable (no DELETE operations allowed on this table)
- [ ] Logs retained ≥ 1 year

#### 4.4 AI Trend Analysis
- [ ] AI Insight Banner enhanced to include trend observations: "Milestone completion rate has declined 3 weeks in a row"
- [ ] AI can compare time periods: "Compare this quarter's launch cadence to last quarter"
- [ ] Trend context injected into RAG retrieval (snapshot data embedded and indexed)

### Phase 4 Exit Criteria
- [ ] PDF report generated and downloadable in ≤ 15 seconds from Senior Leaders Dashboard
- [ ] Shareable link opens report without login and shows correct data
- [ ] Trends page shows 8+ weeks of KPI history (seeded historic data from Phase 1)
- [ ] Audit trail captures all CRUD operations from Phase 4 forward
- [ ] AI correctly answers 3 trend questions in QA testing

### Dependencies
- Phase 1 Portfolio Snapshot data (needs ≥ 8 weeks of seeded backfill data)
- Phase 2 Weekly Summary Generator (reused for report narrative)
- PDF rendering library selected and evaluated (e.g., `@react-pdf/renderer` or server-side `puppeteer`)

---

## Phase 5: Integrations (Jira, Smartsheet)
**Target:** July – August 2026 (6–8 weeks)
**Status:** Planned

### Objective
Pull live data from customers' existing tools. This is the unlock for enterprise customers who cannot manually enter 200+ programs. Also validates the AI normalization pipeline (Layer 2) end-to-end.

### Features

#### 5.1 Jira Cloud Integration
- [ ] OAuth 2.0 authentication with Jira Cloud
- [ ] Layer 1: Fetch raw issues, epics, sprints via Jira REST API into `raw_records`
- [ ] Layer 2: AI normalization — map Jira epics → programs, status → pipeline stage, priority → risk severity with confidence scores
- [ ] Admin UI: review AI-proposed field mappings at `/admin/integrations/jira/mappings`
- [ ] Layer 3: Write normalized data to `programs`, `milestones`
- [ ] Webhook support: Jira issue events → near-real-time sync
- [ ] Daily full reconciliation sync

#### 5.2 Smartsheet Integration
- [ ] OAuth 2.0 authentication with Smartsheet
- [ ] Layer 1: Fetch sheets/rows via Smartsheet REST API into `raw_records`
- [ ] Layer 2: AI normalization — map Smartsheet columns → program fields
- [ ] Admin UI for mapping review at `/admin/integrations/smartsheet/mappings`
- [ ] Layer 3: Write normalized data to `programs`, `milestones`
- [ ] Webhook support for real-time row updates

#### 5.3 CSV / Manual Upload
- [ ] Upload CSV to populate programs in bulk (fallback for any unsupported tool)
- [ ] AI normalizes CSV column headers → program fields
- [ ] Preview before import (show mapped fields, highlight unmapped)
- [ ] Error report on import (invalid rows, missing required fields)

#### 5.4 AI Normalization Layer 2 (Production)
- [ ] Full AI-driven field mapping for Jira + Smartsheet (extending Linear's deterministic mapping)
- [ ] LLM analyzes sample records → proposes `source_field → target_field` with confidence
- [ ] Admin reviews low-confidence mappings (< 0.8 confidence) — one-time per field type
- [ ] Corrections stored in `field_mappings` table, reused on subsequent syncs
- [ ] Delta re-analysis when external tool schema changes

#### 5.5 Integration Health Dashboard
- [ ] Admin page `/admin/integrations` shows status of all configured integrations
- [ ] Last sync time, record count, error count, sync status (healthy / warning / error)
- [ ] Manual sync trigger per integration
- [ ] Integration failure → in-app notification + email alert to admin

### Phase 5 Exit Criteria
- [ ] Jira Cloud integration successfully imports 20+ test projects into programs table
- [ ] AI normalization proposes correct field mappings for ≥ 80% of Jira fields at confidence > 0.8
- [ ] Smartsheet integration imports test sheet with ≥ 10 rows correctly
- [ ] CSV upload correctly maps and imports a 50-row test file
- [ ] Integration health dashboard shows live status for all 3 connectors
- [ ] Data sync does not overwrite manual edits made in the app (sync source conflict resolution)

### Dependencies
- Jira Cloud developer account + test workspace
- Smartsheet developer account + test workspace
- AI normalization design finalized (prompt engineering for field mapping)
- Conflict resolution strategy: manual edits vs. sync updates (design decision required before Phase 5)

---

## Phase 6: Enterprise & Compliance
**Target:** September – October 2026 (6–8 weeks)
**Status:** Planned

### Objective
Unlock enterprise deals by meeting the table-stakes requirements: SSO, audit logs, data residency, and SOC 2 readiness. This phase enables the "Enterprise" pricing tier.

### Features

#### 6.1 Single Sign-On (SSO)
- [ ] SAML 2.0 support (Okta, Azure AD, Google Workspace, PingFederate)
- [ ] OIDC support
- [ ] Admin can enforce SSO (disables email/password login for org)
- [ ] SCIM 2.0: automated user provisioning and deprovisioning synced with IdP
- [ ] SSO configuration UI at `/admin/security/sso`

#### 6.2 Immutable Audit Logging
- [ ] Every API call that reads or modifies data is logged: user, action, resource, timestamp, IP address, tenant
- [ ] Audit log stored in append-only table (no DELETE or UPDATE on audit rows)
- [ ] Audit log exportable: CSV, JSON, for a configurable date range
- [ ] Log retention: minimum 1 year (configurable up to 7 years for enterprise)
- [ ] Audit log accessible via admin UI at `/admin/audit-log`

#### 6.3 Role-Based Access Control (Enhanced)
- [ ] Roles: Executive Viewer, Senior Leader, Program Manager, Admin, Super Admin
- [ ] Granular permissions: view-only, create, edit, delete per resource type
- [ ] Domain-restricted roles: assign a Senior Leader to specific product lines only
- [ ] Permission changes are themselves audit-logged

#### 6.4 Data Residency
- [ ] Admin can select data region on org creation (US, EU)
- [ ] Supabase project region selection wired to org provisioning
- [ ] Data residency region displayed in admin settings

#### 6.5 GDPR / CCPA Compliance
- [ ] Right to erasure: user data deletion within 30 days of request via `/settings/account/delete`
- [ ] Data export: user can export all their data (programs, notes, chat history) as JSON
- [ ] Data Processing Agreement (DPA) template available for enterprise customers
- [ ] Cookie consent banner for marketing pages (not required for authenticated app)

#### 6.6 SOC 2 Type II Readiness
- [ ] Internal security controls documentation
- [ ] Penetration test scheduled (external vendor)
- [ ] Incident response runbook created
- [ ] Access review process documented and scheduled (quarterly)
- [ ] Logging + monitoring in place (errors, auth events, anomalous access patterns)

### Phase 6 Exit Criteria
- [ ] SSO login working end-to-end with Okta test tenant
- [ ] SCIM provisioning creates/deactivates users correctly
- [ ] Audit log captures all CRUD + auth events with zero gaps in 48-hour test window
- [ ] Data erasure request removes all user-identifiable data within 30 days (verified)
- [ ] SOC 2 readiness checklist ≥ 80% complete; formal audit engagement initiated

### Dependencies
- Legal review of DPA template
- External pen test vendor selected and scheduled
- Enterprise customer design partners identified (to validate SSO requirements)

---

## Phase 7: AI Intelligence Layer
**Target:** November – December 2026 (8 weeks)
**Status:** Planned

### Objective
Evolve the AI from reactive (answering questions) to proactive (predicting issues, recommending actions, coaching PMs). This is the long-term product differentiation layer.

### Features

#### 7.1 Predictive Risk Scoring
- [ ] Each program receives an AI-computed "Delivery Risk Score" (0–100) updated daily
- [ ] Score inputs: milestone slippage trend, days since last update, risk severity distribution, historical delivery rate for this team
- [ ] Score displayed as a badge on program cards and in the program table
- [ ] AI can explain the score: "Why is Project Phoenix scored 72? What would bring it below 50?"

#### 7.2 Anomaly Detection
- [ ] System alerts when a metric moves outside its normal range (based on 8-week rolling baseline)
- [ ] Anomaly examples: milestone completion rate drops > 15% week-over-week; a product line's At Risk count doubles in 2 weeks
- [ ] Anomalies surface in AI Insight Banner and Escalation Feed
- [ ] Configurable sensitivity threshold per organization

#### 7.3 Launch Date Confidence Forecasting
- [ ] For each program in "Launching" or "In Progress" stage, AI generates a launch confidence percentage
- [ ] Inputs: milestone completion rate, number of overdue milestones, open High risks, days to launch
- [ ] Confidence shown on program cards and in the domain program table
- [ ] AI explains confidence: "Mobile Payments has 74% launch confidence — 2 open milestones due in the next 7 days are the primary risk"

#### 7.4 PM Coaching Recommendations
- [ ] On Program Detail pages, the AI surfaces specific action recommendations for the program manager
- [ ] Examples: "Consider escalating the vendor delay risk to executive sponsor — it has been open 14 days without mitigation plan"; "3 of your 4 upcoming milestones are unassigned — assign owners to improve tracking"
- [ ] Recommendations are contextual and specific (not generic)
- [ ] PMs can dismiss a recommendation ("Not applicable") and provide optional feedback

#### 7.5 Cross-Portfolio Benchmarking
- [ ] Anonymous, aggregated benchmarks across all organizations using the platform (opt-in)
- [ ] Executive Dashboard shows: "Your milestone completion rate of 72% is in the top 40% of organizations your size"
- [ ] Benchmarks updated monthly
- [ ] Organizations can opt out of contributing to benchmark data

#### 7.6 Multi-LLM Expansion
- [ ] Add Google Gemini support (`LLM_PROVIDER=gemini`)
- [ ] Add Azure OpenAI support (`LLM_PROVIDER=azure-openai`)
- [ ] Model selection UI in admin settings (list available models from configured provider)

### Phase 7 Exit Criteria
- [ ] Delivery Risk Score computed and displayed for all programs in test environment
- [ ] Anomaly detection fires correctly for 3 seeded anomaly scenarios
- [ ] Launch confidence forecasting produces meaningful scores for 5+ test programs
- [ ] PM Coaching shows ≥ 2 actionable recommendations on a test program with known issues
- [ ] Gemini provider working end-to-end via env switch

### Dependencies
- Phase 4 historical trend data (8+ weeks of snapshots required for anomaly baseline)
- Phase 5 integration data (real data makes forecasting more accurate than synthetic)
- ML/AI design partner identified to validate scoring formula

---

## Milestone Summary Table

| Phase | Milestone | Target Date | Dependencies |
|-------|-----------|-------------|--------------|
| 1 | Portfolio Confidence Score live | Mar 21, 2026 | Snapshot table |
| 1 | AI Insight Banner on Exec Dashboard | Mar 28, 2026 | `/api/agent/insights` |
| 1 | Portfolio Snapshot cron live | Mar 14, 2026 | None |
| 2 | Senior Leaders Dashboard v1 | Apr 18, 2026 | Domain user model |
| 2 | Escalation Feed live | Apr 25, 2026 | Status change detection |
| 2 | Dependency Map v1 | Apr 30, 2026 | `program_dependencies` table |
| 3 | In-App Notification Center | May 9, 2026 | Notifications table |
| 3 | Email notifications live | May 16, 2026 | Email vendor |
| 3 | Slack escalation alerts | May 23, 2026 | Phase 2 triggers |
| 4 | PDF report export | Jun 13, 2026 | Summary generator |
| 4 | KPI Trends page | Jun 20, 2026 | 8+ weeks of snapshots |
| 4 | Audit trail live | Jun 27, 2026 | None |
| 5 | Jira integration v1 | Jul 25, 2026 | Jira dev account |
| 5 | Smartsheet integration v1 | Aug 8, 2026 | Smartsheet dev account |
| 5 | AI normalization Layer 2 | Aug 22, 2026 | Jira/Smartsheet raw data |
| 6 | SSO (Okta) live | Sep 19, 2026 | Legal/IdP setup |
| 6 | Immutable audit log | Sep 26, 2026 | None |
| 6 | GDPR erasure endpoint | Oct 10, 2026 | Legal review |
| 6 | SOC 2 readiness ≥ 80% | Oct 31, 2026 | Pen test scheduled |
| 7 | Delivery Risk Score | Nov 14, 2026 | 8w snapshot history |
| 7 | Anomaly detection | Nov 21, 2026 | Baseline data |
| 7 | PM Coaching recommendations | Dec 5, 2026 | None |
| 7 | Gemini LLM provider | Dec 12, 2026 | None |

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Integration API rate limits block Jira/Smartsheet sync | Medium | High | Implement exponential backoff; cache responses; use webhook-first strategy |
| AI normalization Layer 2 accuracy < 80% | Medium | High | Expand human review flow; add more few-shot examples to prompt; fallback to deterministic mapping |
| Senior Leaders Dashboard adoption low (leaders skip to Exec view) | Medium | High | Co-design with 2-3 design partner directors; validate escalation feed value in Week 1 |
| SOC 2 audit timeline extends into Q1 2027 | Medium | Medium | Start readiness work in Phase 6 even if formal audit begins later |
| LLM API costs exceed budget at scale | Low | High | Implement caching layer for frequent queries; use cheaper models for low-stakes operations (e.g., Haiku for trend summaries) |
| Supabase Row-Level Security misconfiguration leaks cross-tenant data | Low | Critical | Automated RLS test suite; tenant isolation tests in CI; quarterly security review |
| PDF export library performance degrades at scale | Low | Medium | Evaluate server-side rendering approach; set generation timeout + fallback message |

---

## Design Partner Plan

| Phase | Need | Target Profile |
|-------|------|---------------|
| Phase 2 | Co-design Senior Leaders Dashboard | 2-3 Directors/VPs at mid-size tech companies managing 10-30 programs |
| Phase 3 | Validate escalation thresholds | Program Leads who manage cross-team portfolios |
| Phase 5 | Validate Jira/Smartsheet integration | Organizations actively using Jira or Smartsheet as source of truth |
| Phase 6 | Enterprise requirements | Companies with existing SSO infrastructure (Okta/Azure AD) |
| Phase 7 | AI forecasting accuracy | Organizations with 6+ months of historical program data |

---

## Out of Scope (Current Roadmap)

The following items are **intentionally deferred** beyond December 2026:

- **Budget / financial tracking** — out of scope for program-level tracking; may revisit if customers have strong demand
- **Microsoft Teams bot** — Slack first; Teams bot in H1 2027 if customer demand warrants
- **Native mobile app (iOS/Android)** — mobile-responsive web first; evaluate native app in H1 2027
- **Public API for third-party integrations** — internal API only until Phase 5 stabilizes schema
- **White-label / OEM offering** — evaluate post-SOC 2 certification
- **GitHub/GitLab integration** — lower priority than Jira/Smartsheet for PM persona
- **Resource management / headcount planning** — deeper HR integration out of scope for this roadmap

---

## Changelog

### v1.0 — March 12, 2026
- Initial roadmap created covering Phases 1–7 (March–December 2026)
- Phase 0 documented as complete
- Milestone table, risk register, and design partner plan included
- Out-of-scope items explicitly documented to manage stakeholder expectations
