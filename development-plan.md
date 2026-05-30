# Volunteer Management Platform — Phased Development Plan

> Project: 446-volunteer-management-platform · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four `data-model-suggestion-*.md` files. The relational schema is taken from **data-model-suggestion-1** (normalized PostgreSQL, 3NF) as the system of record, with **data-model-suggestion-3's** targeted JSONB columns adopted for organisation-variable data (form fields, survey questions, onboarding steps, point-rule conditions). Event-sourcing (suggestion 2) is *not* adopted wholesale; instead an immutable `audit_log` plus a domain-event outbox table give us the audit and webhook guarantees without the operational cost of full CQRS. The graph approach (suggestion 4) is rejected as primary store; skills/matching graph traversal is served by PostgreSQL + `pgvector` embeddings in the Python ML service, avoiding a second operational database.

---

## Core Requirements Summary

- **What it does:** An AI-native, open-source platform managing the full volunteer lifecycle — recruitment, scheduling, hours tracking, communication, recognition, and donor conversion — for nonprofits, healthcare, government, and corporate CSR programmes.
- **Primary users:** Volunteer programme coordinators and ops directors (web dashboard, authenticated); volunteers (zero-friction SMS/QR/PWA, often no account); site managers (kiosk + offline mobile).
- **Key differentiators (AI-native):** ML skills-to-shift matching, churn prediction, NLP sentiment/impact extraction from feedback, LLM-generated personalised communications, volunteer-to-donor conversion scoring. None of these exist together in any incumbent.
- **Deployment model:** Self-hosted, cloud, and hybrid. Multi-tenant from day one (`organisation_id` on most tables).
- **Integration surface:** Twilio (SMS), SMTP/email provider, OAuth2/OIDC IdPs (Google/Microsoft/Apple/Okta), CRM (Salesforce NPSP, Blackbaud SKY) via OAuth2, generic outbound webhooks, background-check provider, optional MCP server.
- **Standards to implement:** OpenAPI 3.1 (REST + webhook catalogue), OAuth 2.0 / OIDC, RFC 5545 iCalendar export + RFC 4791 CalDAV feed, RFC 6238 TOTP MFA, WCAG 2.2 AA, schema.org `VolunteerWork`/`Event` JSON-LD on public listings, GDPR/CCPA/COPPA data-subject workflows.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language (app) | TypeScript (Node 22 LTS) | API + PWA + kiosk all share types; the bulk of the platform is CRUD/scheduling/integration, where TS dominates and OpenAPI generation is first-class. |
| ML/AI language | Python 3.12 | Churn time-series models, embeddings, NLP, and LLM orchestration are far better served by the Python ML ecosystem. Isolated as a separate service so the core ships without it. |
| Monorepo tooling | pnpm workspaces + Turborepo | Shared types/contracts across `api`, `web`, `worker`, and generated SDK; cached incremental builds. |
| API framework | Fastify + `@fastify/swagger` (TS) | High throughput for webhook/SMS callbacks; native JSON-schema validation that emits an OpenAPI 3.1 document automatically (satisfies standards.md). |
| Validation/contracts | Zod + `zod-to-openapi` | One source of truth for request/response schemas, runtime validation, and the OpenAPI spec. |
| ORM / DB access | Drizzle ORM | Recommended in data-model-suggestion-1; type-safe SQL, lightweight migrations, no heavy runtime. |
| Database | PostgreSQL 16 (+ `pgcrypto`, `pg_trgm`, `earthdistance`/`cube`, `pgvector`) | Suggestion-1 schema; `pgvector` serves embedding-based matching without a second DB; `pg_trgm` for opportunity search; `earthdistance` for geo proximity. |
| Migrations | Drizzle Kit (SQL migrations checked into `packages/db/migrations`) | Deterministic, CI-friendly, reviewable SQL. |
| Cache / queue / rate-limit | Redis 7 + BullMQ | Async webhook delivery, SMS/email dispatch, scheduled reminders, CRM sync jobs, rate limiting, shift-availability counters. |
| Frontend (coordinator) | Next.js 16 (App Router) + React + Tailwind + shadcn/ui | Server components for dashboards; mature accessible component set helps reach WCAG 2.2 AA. |
| Volunteer/kiosk frontend | PWA (Next.js + Service Worker + IndexedDB + Background Sync) | Offline-first kiosk/mobile check-in per research.md; no app install. |
| Auth | Lucia-style session auth + `otplib` (TOTP) + `openid-client` (OIDC) | Session cookies for web, API keys for integrations, OAuth2/OIDC consumer for CRM + SSO, TOTP MFA (RFC 6238) for privileged roles. |
| SMS | Twilio Programmable Messaging | Industry standard (standards.md); delivery-status webhooks. |
| Email | Nodemailer over SMTP, provider-agnostic | Self-hostable; works with SES/SendGrid/Postmark. |
| ML serving | FastAPI (Python) + scikit-learn / lightgbm + sentence-transformers + Anthropic SDK | Churn (gradient-boosted trees), embeddings (matching), NLP sentiment, LLM copy generation. |
| Containerisation | Docker + docker-compose (dev) ; Helm chart (prod, later) | Self-hosted target; one `docker-compose up` brings up the whole stack. |
| Testing (TS) | Vitest (unit/integration) + Playwright (e2e, also drives accessibility checks) | Fast, ESM-native; Playwright covers PWA/kiosk flows and axe-core a11y audits. |
| Testing (Python) | pytest | Standard. |
| Lint / format / types | ESLint + Prettier + `tsc --noEmit` (TS); ruff + mypy (Python) | Enforced in CI and Definition of Done. |
| Object storage | S3-compatible (MinIO in dev) | Waiver PDFs, certificates, avatars, report exports, DB backups. |
| Observability | pino structured logs + OpenTelemetry traces | Tie audit + tracing for compliance debugging. |

### Project Structure

```
volunteer-management-platform/
├── package.json                 # pnpm workspace root
├── pnpm-workspace.yaml
├── turbo.json
├── docker-compose.yml           # postgres, redis, minio, api, worker, web, ml
├── .env.example
├── packages/
│   ├── db/                       # Drizzle schema + migrations + seed
│   │   ├── src/schema/           # one file per module (orgs, volunteers, shifts, ...)
│   │   ├── src/index.ts          # db client factory
│   │   ├── migrations/
│   │   └── seed/
│   ├── contracts/                # Zod schemas + shared TS types + OpenAPI builder
│   │   └── src/{volunteers,shifts,hours,...}.ts
│   ├── core/                     # framework-agnostic domain logic (no HTTP, no DB driver)
│   │   └── src/{scheduling,hours,points,matching-client,events}/
│   └── sdk/                      # generated TypeScript client (from OpenAPI)
├── apps/
│   ├── api/                      # Fastify REST API
│   │   ├── src/routes/           # mirrors modules
│   │   ├── src/plugins/          # auth, rbac, tenancy, rate-limit, openapi
│   │   ├── src/services/         # use-cases orchestrating core + db
│   │   └── src/server.ts
│   ├── worker/                   # BullMQ consumers: webhooks, sms, email, reminders, crm-sync, ml-jobs
│   │   └── src/queues/
│   ├── web/                      # Next.js coordinator dashboard
│   └── portal/                   # Next.js PWA: public listings, volunteer self-service, kiosk
├── services/
│   └── ml/                       # Python FastAPI ML service
│       ├── app/{matching,churn,nlp,copy}/
│       ├── models/               # trained model artefacts
│       └── tests/
├── tests/
│   └── e2e/                      # Playwright cross-app journeys
└── infra/
    ├── helm/
    └── openapi/                  # published openapi.json artefact
```

The structure is additive: each phase fills in folders that already exist. Code is grouped by concern (module/domain), not by phase.

---

## Phase 1: Foundation, Tenancy, and Schema

### Purpose
Establish the monorepo, the database schema, the multi-tenant request context, and a running Fastify server with auto-generated OpenAPI. After this phase a developer can run `docker-compose up`, hit `/health` and `/openapi.json`, and every subsequent phase has typed DB access and a tenant-scoped request pipeline to build on.

### Tasks

#### 1.1 — Monorepo & container scaffolding

**What:** Bootstrap the pnpm/Turborepo workspace and a `docker-compose.yml` that starts Postgres, Redis, MinIO, and the API.

**Design:**
- `pnpm-workspace.yaml` includes `packages/*` and `apps/*`. `services/ml` is built by its own Dockerfile (not a pnpm workspace).
- `docker-compose.yml` services: `postgres:16` (with init script enabling `pgcrypto`, `pg_trgm`, `cube`, `earthdistance`, `vector`), `redis:7`, `minio`, `api`, `worker`, `web`, `portal`, `ml`.
- `.env.example` keys: `DATABASE_URL`, `REDIS_URL`, `S3_ENDPOINT/ACCESS_KEY/SECRET`, `SESSION_SECRET`, `TWILIO_*`, `SMTP_*`, `ML_SERVICE_URL`, `ANTHROPIC_API_KEY`, `PUBLIC_BASE_URL`.
- Turborepo pipeline: `build`, `lint`, `test`, `typecheck` with dependency ordering (`db` → `contracts` → `core` → apps).

**Testing:**
- `Integration: docker-compose up` → all containers reach healthy; `GET /health` returns `{status:"ok", db:"ok", redis:"ok"}`.
- `Unit: env loader` → missing required env var throws at boot with the var name in the message.
- `CI smoke: pnpm install && pnpm build` succeeds from clean checkout.

#### 1.2 — Database schema & migrations (Modules 1–12)

**What:** Implement the full suggestion-1 schema as Drizzle table definitions plus generated SQL migrations.

**Design:**
- One file per module under `packages/db/src/schema/`: `organisations.ts`, `iam.ts`, `volunteers.ts`, `scheduling.ts`, `hours.ts`, `compliance.ts`, `communication.ts`, `recognition.ts`, `crm.ts`, `audit.ts`, `webhooks.ts`, `applications.ts`.
- Use suggestion-1 DDL verbatim for table/column/constraint definitions (UUID PKs via `gen_random_uuid()`, `created_at`/`updated_at`/`deleted_at`, `organisation_id` FK, the documented indexes).
- Adopt suggestion-3 hybrid JSONB columns for variable data already present in the schema (`applications.form_data`, `surveys.questions`, `onboarding_templates.steps`, `point_rules.conditions`, `organisations.settings`), plus add `volunteers.custom_fields JSONB NOT NULL DEFAULT '{}'` and `opportunities.custom_fields JSONB NOT NULL DEFAULT '{}'` with GIN indexes.
- Add a `domain_events` outbox table (not in suggestion-1) for reliable webhook/integration dispatch:

```sql
CREATE TABLE domain_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    event_type      VARCHAR(100) NOT NULL,   -- 'volunteer.created', 'shift.confirmed', ...
    aggregate_type  VARCHAR(50) NOT NULL,
    aggregate_id    UUID NOT NULL,
    payload         JSONB NOT NULL,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at    TIMESTAMPTZ              -- NULL until worker dispatches
);
CREATE INDEX idx_domain_events_unpublished ON domain_events(occurred_at) WHERE published_at IS NULL;
```

- Add `embedding vector(384)` columns to `volunteers` and `opportunities` (nullable; populated by ML service in Phase 7), guarded so the column exists but is unused until then.
- `update_updated_at()` trigger applied to every table with `updated_at` (enumerated list from suggestion-1).
- Drizzle Kit generates SQL into `migrations/`; migrations run on container start via an entrypoint that calls `drizzle-kit migrate`.

**Testing:**
- `Integration: run all migrations on empty DB` → succeeds; `\dt` lists all expected tables.
- `Integration: down/up idempotency` → re-running migrate is a no-op.
- `Unit (constraints): insert shift with start_at > end_at` → CHECK violation.
- `Unit (constraints): duplicate (shift_id, volunteer_id) in shift_enrolments` → unique violation.
- `Unit (trigger): UPDATE organisations` → `updated_at` advances.
- `Integration: insert volunteer with custom_fields JSONB and query by GIN` → row returned.

#### 1.3 — Tenant context, request pipeline & OpenAPI

**What:** Fastify server with plugins for tenancy resolution, structured logging, error handling, and auto-emitted OpenAPI 3.1.

**Design:**
- `tenancyPlugin`: resolves `organisation_id` from the authenticated principal (Phase 2) or, for public routes, from the org slug in the path/host; attaches `req.tenant`. All DB queries in services must filter by `req.tenant.organisationId`.
- Postgres Row-Level Security policies enabled per suggestion-1; the DB connection sets `SET app.current_org = $orgId` per request as defence-in-depth.
- `errorPlugin`: maps domain errors to RFC 9457 problem+json (`type`, `title`, `status`, `detail`, `instance`).
- `@fastify/swagger` + `zod-to-openapi`: every route registers a Zod schema; `GET /openapi.json` returns OAS 3.1 including a `webhooks` map (populated in Phase 9).

```ts
interface TenantContext { organisationId: string; locale: string; timezone: string; }
interface Principal { userId?: string; volunteerId?: string; apiKeyId?: string; roles: string[]; scopes: string[]; }
```

**Testing:**
- `Unit: tenancy resolves org from slug` → `req.tenant.organisationId` set.
- `Integration: cross-tenant read` → query scoped to org A cannot return org B rows (RLS + service filter).
- `Unit: domain error → problem+json` shape with correct status.
- `Integration: GET /openapi.json` → valid OAS 3.1 (validated with `@apidevtools/swagger-parser`).

---

## Phase 2: Identity, Access Control & Authentication

### Purpose
Coordinators and admins need accounts, roles, and secure login before any management feature can be guarded. This phase delivers user accounts, RBAC, sessions, API keys, TOTP MFA, and OIDC SSO — the gate in front of every coordinator-facing endpoint.

### Tasks

#### 2.1 — User accounts, sessions & password auth

**What:** Registration/invite, login, logout, session management for `users` (coordinators/admins).

**Design:**
- Password hashing with `argon2id`. Sessions stored in Redis keyed by opaque token; httpOnly, Secure, SameSite=Lax cookie.
- Endpoints: `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`, `POST /orgs/{orgId}/invitations`, `POST /auth/accept-invite`.

```ts
// POST /auth/login  request
{ email: string; password: string; orgSlug: string; mfaCode?: string }
// 200 response
{ user: { id, email, displayName }, organisations: [{ id, slug, roles: string[] }] }
// 401 if bad creds; 428 (Precondition Required) if mfaCode missing and MFA enabled
```

**Testing:**
- `Unit: argon2 verify` correct/incorrect password.
- `Integration: valid login` → 200 + session cookie set.
- `Integration: wrong password` → 401, no session.
- `Integration: login to org user is not a member of` → 403.

#### 2.2 — RBAC (roles, permissions, org membership)

**What:** Seed system roles, enforce permission checks per route.

**Design:**
- System roles seeded: `admin`, `coordinator`, `site_manager`, `viewer`. Permissions as `resource:action` (e.g., `volunteers:read`, `hours:approve`, `shifts:write`).
- `rbacPlugin` exposes `req.can(permission)`; route configs declare `requiredPermission`.
- Resolves union of permissions across the principal's `user_organisation_roles` for the active org.

**Testing:**
- `Unit: coordinator can hours:approve, cannot org:delete`.
- `Integration: viewer POST /shifts` → 403.
- `Integration: admin POST /shifts` → 201.

#### 2.3 — API keys, TOTP MFA, OIDC SSO

**What:** Programmatic access via API keys; RFC 6238 TOTP MFA for privileged users; OIDC login for SSO and social.

**Design:**
- API keys: generated `vmp_<prefix>_<secret>`, only hash stored (`api_keys.key_hash`), `key_prefix` shown in UI; scopes checked against route `requiredScope`; per-key rate limit via Redis token bucket.
- TOTP: `otplib`; `mfa_secret` encrypted with `pgcrypto`; enrolment returns `otpauth://` URI for QR; verification on login when `mfa_enabled`. Required (enforced) for `admin` and any user with access to `background_checks` or minor `waiver_signatures`.
- OIDC: `openid-client`; providers configured per org in `organisations.settings.oidc`; on callback, match/link `user_oauth_connections`, create session.

**Testing:**
- `Unit: API key hash never stored in plaintext; lookup by prefix+hash`.
- `Integration: request with revoked API key` → 401.
- `Unit: TOTP code window` accept current ±1 step, reject stale.
- `Integration (mocked IdP): OIDC callback with valid code` → session created, connection linked.
- `Integration: privileged user without MFA accessing background_checks` → 403 with `mfa_required` detail.

---

## Phase 3: Volunteer Profiles, Opportunities & Public Listings

### Purpose
This is the data backbone of the product and the first volunteer-facing surface. It delivers volunteer CRUD, the skills taxonomy, programmes/opportunities, and the public opportunity listing pages with schema.org structured data — the recruitment funnel.

### Tasks

#### 3.1 — Volunteer profile management

**What:** CRUD for `volunteers`, including minor/guardian fields, skills, availability, preferences.

**Design:**
- Endpoints: `GET/POST /volunteers`, `GET/PATCH/DELETE /volunteers/{id}` (DELETE = soft delete), `POST /volunteers/{id}/skills`, `PUT /volunteers/{id}/availability`.
- `is_minor` auto-derived from `date_of_birth` vs org-configured age threshold; when true, guardian fields required (validation).
- List supports filter (`status`, `skillId`, `siteProximityKm` via `earthdistance`), `pg_trgm` name search, cursor pagination.
- Emits `volunteer.created` / `volunteer.updated` to `domain_events`.

```ts
const VolunteerCreate = z.object({
  firstName: z.string().min(1), lastName: z.string().min(1),
  email: z.string().email().optional(), phone: z.string().optional(),
  dateOfBirth: z.string().date().optional(),
  guardian: z.object({ name: z.string(), email: z.string().email(), phone: z.string() }).optional(),
  skills: z.array(z.object({ skillId: z.string().uuid(), proficiency: ProficiencyEnum })).default([]),
  customFields: z.record(z.unknown()).default({}),
});
```

**Testing:**
- `Unit: DOB below threshold → is_minor true, guardian required`.
- `Integration: create volunteer` → 201 + `volunteer.created` row in domain_events.
- `Integration: name search "jo"` → trigram matches "Joanne", "Jo".
- `Integration: soft delete` → row excluded from list, retained in DB.

#### 3.2 — Skills taxonomy & programmes/opportunities

**What:** Manage `skills`, `programmes`, `opportunities`, and `opportunity_required_skills`.

**Design:**
- Skills: org-scoped or global (`organisation_id NULL`); case-insensitive unique per org.
- Opportunities: lifecycle `draft → published → filled → closed → cancelled` (enforced transition function in `core`); publishing requires title, description, and at least the required-skills set resolved.
- Endpoints mirror entities; `POST /opportunities/{id}/publish` validates and sets `published_at`, emits `opportunity.published`.

**Testing:**
- `Unit: opportunity transition draft→published valid; closed→published invalid`.
- `Integration: publish without description` → 422 problem+json.
- `Unit: duplicate skill name (case-insensitive) per org` → conflict.

#### 3.3 — Public listings with schema.org JSON-LD

**What:** Unauthenticated, SEO/discoverability-optimised opportunity pages in the `portal` PWA.

**Design:**
- Route `/{orgSlug}/opportunities` and `/{orgSlug}/opportunities/{id}`; data from `GET /public/{orgSlug}/opportunities` (only `is_public AND status='published'`).
- Each detail page embeds JSON-LD `VolunteerWork` + `Event` per standards.md (schema.org), with `name`, `description`, `startDate`, `location`, `skills`.
- Pages must meet WCAG 2.2 AA (semantic landmarks, focus order, contrast).

**Testing:**
- `Integration: GET /public/{org}/opportunities` returns only published+public.
- `E2E (Playwright): opportunity detail page` → JSON-LD parses and validates against schema.org types; axe-core reports zero AA violations.

---

## Phase 4: Scheduling, Shifts & Enrolment

### Purpose
The operational heart of the platform. Coordinators create shifts (one-off and recurring via iCalendar RRULE); volunteers sign up, waitlist, and swap. Concurrency-safe capacity handling prevents over-enrolment. After this phase the core "match volunteer to shift" loop works manually, ready for AI assistance in Phase 7.

### Tasks

#### 4.1 — Shift templates & recurring generation

**What:** Create `shift_templates` with RRULE and materialise `shifts` instances.

**Design:**
- `recurrence_rule` stored as RFC 5545 RRULE; expansion via `rrule` library bounded by `effective_from/until` and a rolling horizon (default 90 days, configurable).
- A scheduled worker job (`generate-shifts`, Phase 6) nightly materialises upcoming instances; manual `POST /opportunities/{id}/shift-templates/{tid}/generate?until=` for immediate generation.
- Endpoints: `POST /opportunities/{id}/shift-templates`, `POST/GET /shifts`, `GET /shifts/{id}`, `PATCH /shifts/{id}` (capacity, time, status), `POST /shifts/{id}/cancel`.

**Testing:**
- `Unit: weekly RRULE over 4 weeks` → 4 instances at correct local times (DST boundary covered).
- `Unit: bounded by effective_until` → no instances past the date.
- `Integration: cancel shift` → status cancelled, enrolments notified-event emitted.

#### 4.2 — Enrolment, capacity & waitlist (concurrency-safe)

**What:** Self sign-up, coordinator assignment, capacity enforcement, waitlist promotion.

**Design:**
- `POST /shifts/{id}/enrol` (volunteer self) and `POST /shifts/{id}/enrolments` (coordinator).
- Capacity check uses a Redis counter per shift + a serialisable DB transaction: enrol only if `enrolled_count < max_volunteers`, else create `waitlist_entries` row at next `position`.
- Enrolment state machine: `enrolled → confirmed → checked_in → completed` with branches `no_show`, `cancelled`. On cancel of a confirmed enrolment, promote head of waitlist (`offered`, with `expires_at`), emit `shift.spot_offered`.
- Swap requests: `POST /enrolments/{id}/swap` (targeted or open); coordinator approves; on approval, atomically reassign.
- Emits `shift.enrolled`, `shift.confirmed`, `shift.cancelled`, `shift.waitlist_promoted`.

```ts
type EnrolmentStatus = 'enrolled'|'waitlisted'|'confirmed'|'checked_in'|'completed'|'no_show'|'cancelled';
```

**Testing:**
- `Integration (concurrency): N+5 simultaneous enrols on shift capacity N` → exactly N enrolled, 5 waitlisted, no over-enrolment.
- `Integration: cancel confirmed enrolment` → head of waitlist offered, `shift.waitlist_promoted` emitted.
- `Unit: invalid transition completed→enrolled` → error.
- `Integration: targeted swap approved` → both enrolments reassigned atomically.

#### 4.3 — iCalendar export & CalDAV feed

**What:** Per-volunteer calendar export (RFC 5545) and a read-only CalDAV feed (RFC 4791).

**Design:**
- `GET /volunteers/{id}/calendar.ics` (signed token URL) → VCALENDAR with one VEVENT per confirmed shift (DTSTART/DTEND in shift TZ, SUMMARY, LOCATION, UID stable per enrolment).
- CalDAV: minimal read-only endpoint at `/caldav/{token}/` supporting `PROPFIND`/`REPORT` for calendar clients to subscribe.

**Testing:**
- `Unit: ICS generation` → valid VCALENDAR (parsed by `node-ical`), one VEVENT per confirmed shift, correct TZ.
- `Integration: CalDAV PROPFIND` → 207 multistatus with calendar resource.

---

## Phase 5: Hours Tracking, Check-in & Compliance

### Purpose
Hours are the platform's reporting currency and the basis for grant compliance, so accuracy and an immutable audit trail are paramount. This phase adds QR/kiosk/manual check-in, supervisor approval, the amendment audit trail, plus background-check workflow, waivers, and certifications.

### Tasks

#### 5.1 — Check-in/out & hours logging

**What:** Record `hours_log` via QR code, kiosk, mobile, or manual entry, with approval workflow.

**Design:**
- QR check-in: each shift exposes a signed, rotating QR payload (`shiftId`, `nonce`, exp); `POST /checkin` validates, creates `hours_log` with `clock_in`, sets enrolment `checked_in`. `POST /checkout` sets `clock_out`, computes `hours_worked = (clock_out - clock_in)/3600 - break`.
- Manual/supervisor entry: `POST /hours` with `status='pending'`; coordinator `POST /hours/{id}/approve|reject`.
- `entry_method` ∈ {qr_code, kiosk, mobile_gps, manual, supervisor, system}.
- On approve, transactionally: set approved, increment `volunteers.total_hours/total_shifts`, write `audit_log`, emit `hours.approved`.

**Testing:**
- `Unit: hours_worked computation with break`.
- `Integration: QR check-in with expired nonce` → 401, no log.
- `Integration: approve hours` → totals incremented, audit row written, `hours.approved` emitted, all in one transaction (rollback on failure leaves totals unchanged).
- `Integration: double check-in same shift` → idempotent (no duplicate log).

#### 5.2 — Amendment audit trail

**What:** Tamper-evident record of any change to approved hours (`hours_amendments`).

**Design:**
- Any edit to an approved `hours_log` requires a `reason` and writes a `hours_amendments` row (field, old, new, amended_by). Approved hours are otherwise immutable.
- Grant-funder requirement from research.md: amendments are append-only and surfaced in reports.

**Testing:**
- `Integration: amend approved hours without reason` → 422.
- `Integration: amend with reason` → amendment row created, old/new captured, original log updated.

#### 5.3 — Background checks, waivers & certifications

**What:** Workflow tables from suggestion-1 Module 6, with a pluggable background-check provider adapter.

**Design:**
- `BackgroundCheckProvider` interface (`request`, `getStatus`, `handleWebhook`); default mock adapter; status lifecycle `pending→in_progress→passed/failed/expired`. `result_details` encrypted at rest (`pgcrypto`).
- Waivers: versioned; `waiver_signatures` capture `signature_data`, `ip_address`, `user_agent`, `signed_at`; minor waivers require `signer_relationship='guardian'`.
- Certifications: expiry tracked; a daily job flags expiring certs.
- Gating: enrolment in an opportunity with `background_check_required` blocked unless a passing, unexpired check exists; same for required certs/waivers.

**Testing:**
- `Integration: enrol in bg-check-required opportunity without passing check` → 403 with reason.
- `Unit: minor waiver signed by self` → rejected (guardian required).
- `Integration (mocked provider): bg-check webhook 'passed'` → status updated, `background_check.completed` emitted.
- `Unit: cert expiry detection` → cert past `expires_at` flagged expired.

---

## Phase 6: Async Infrastructure, Communication & Notifications

### Purpose
Volunteers must receive timely reminders and coordinators must message segments — all reliably and asynchronously. This phase stands up the BullMQ worker, the email/SMS dispatchers, scheduled reminders, the domain-event consumer, and feedback surveys.

### Tasks

#### 6.1 — Worker, queues & domain-event dispatcher

**What:** The `apps/worker` process with BullMQ queues and an outbox poller.

**Design:**
- Queues: `email`, `sms`, `reminders`, `webhooks`, `crm-sync`, `ml-jobs`, `shift-generation`.
- Outbox poller: every 2s selects unpublished `domain_events`, fans out to webhook + internal handlers, sets `published_at` (at-least-once; handlers idempotent by event id).
- Repeatable jobs: `generate-shifts` (nightly), `send-shift-reminders` (every 15 min, T-24h/T-2h), `flag-expiring-certs` (daily), `recompute-ml` (nightly, Phase 7).
- Retry with exponential backoff; dead-letter queue after max attempts.

**Testing:**
- `Integration: enqueue email job` → consumer invoked, marked complete.
- `Integration: handler throws` → retried with backoff, lands in DLQ after max attempts.
- `Integration: outbox poller` → unpublished event dispatched once, `published_at` set; re-poll does not redispatch.

#### 6.2 — Email & SMS channels

**What:** Provider adapters and templated messaging with delivery tracking.

**Design:**
- `Channel` interface (`send(to, rendered): {providerId}`); `TwilioSmsChannel`, `SmtpEmailChannel`. Twilio status-callback webhook updates `message_recipients.delivery_status`.
- Templating: `message_templates` with `{{variable}}` substitution; render in `core` (pure function) so it's unit-testable.
- Bulk send: `POST /messages` with a recipient segment (filter spec) → fans out one `message_recipients` row per volunteer, enqueues per-recipient jobs, groups under `bulk_batch_id`. Respects volunteer channel preferences and opt-outs.

**Testing:**
- `Unit: template render` with vars and a missing-var fallback.
- `Integration (mocked Twilio): send SMS` → provider called, recipient status `delivered` on callback.
- `Integration: bulk send to segment of 3` → 3 recipient rows + 3 jobs under one batch.
- `Unit: volunteer opted out of SMS` → excluded from SMS fan-out.

#### 6.3 — Automated reminders & feedback surveys

**What:** Shift reminders and post-shift surveys (`surveys`, `survey_responses`).

**Design:**
- Reminder job queries confirmed enrolments entering the T-24h/T-2h window not already reminded; sends via preferred channel; records to avoid duplicates.
- Surveys: JSONB `questions` (suggestion-3 flexible field); `POST /surveys/{id}/responses`; on submit, enqueue `ml-jobs` sentiment scoring (Phase 7) to populate `sentiment_score`.

**Testing:**
- `Integration: enrolment 24h out` → exactly one reminder sent; re-run sends none.
- `Integration: submit survey response` → stored; `ml-jobs` sentiment job enqueued.

---

## Phase 7: AI/ML Service — Matching, Churn, NLP & Copy

### Purpose
The AI-native differentiators that no incumbent offers together. The Python ML service provides skills-based matching (embeddings + reliability), churn prediction, feedback sentiment/impact extraction, and LLM-generated personalised communications. It is consumed by the API/worker over HTTP and degrades gracefully if unavailable.

### Tasks

#### 7.1 — ML service scaffold & embeddings/matching

**What:** FastAPI service; volunteer/opportunity embeddings; ranked shift recommendations.

**Design:**
- `services/ml` FastAPI with endpoints:
  - `POST /embeddings/volunteer` `{volunteerId, skills[], bio, history}` → writes `volunteers.embedding` (sentence-transformers `all-MiniLM-L6-v2`, 384-d).
  - `POST /embeddings/opportunity` likewise.
  - `POST /match/shifts` `{volunteerId, candidateShiftIds[]}` → ranked `[{shiftId, score, reasons[]}]`. Score = weighted blend of cosine(skills embedding, opportunity embedding), `reliability_score`, geo proximity (`earthdistance`), and availability overlap.
- API exposes `GET /volunteers/{id}/recommended-shifts` and `GET /shifts/{id}/recommended-volunteers` proxying the ML service; falls back to deterministic rule-based ranking (skill overlap + distance) if ML is down.

```python
class MatchRequest(BaseModel):
    volunteer_id: str
    candidate_shift_ids: list[str]
class MatchResult(BaseModel):
    shift_id: str; score: float; reasons: list[str]
```

**Testing:**
- `Unit (pytest): scoring blend` deterministic for fixed inputs.
- `Integration: /match/shifts` returns descending scores with reasons.
- `Integration (TS, ML down): GET recommended-shifts` → rule-based fallback, 200.

#### 7.2 — Churn prediction

**What:** Per-volunteer churn-risk score from attendance/hours/feedback signals.

**Design:**
- Feature pipeline from `hours_log`, `shift_enrolments` (no-show rate, trend), `survey_responses.sentiment_score`, recency. Model: LightGBM classifier; nightly `recompute-ml` batch writes `volunteers.churn_risk_score`.
- `GET /volunteers/at-risk?threshold=` lists high-risk volunteers; emits `volunteer.churn_risk_high` when crossing threshold (triggers re-engagement workflow).
- EU AI Act note (standards.md): store model version + top feature contributions per prediction for transparency/human oversight.

**Testing:**
- `Unit: feature extraction` from fixture volunteer history.
- `Integration: declining-attendance fixture` → high score; `engaged` fixture → low.
- `Integration: nightly batch` → scores written, threshold-crossing event emitted.

#### 7.3 — NLP sentiment/impact & LLM copy generation

**What:** Sentiment + impact extraction from feedback; LLM-generated thank-you/reminder/role copy.

**Design:**
- `POST /nlp/feedback` → `{sentiment: -1..1, themes[], impact_statements[]}` (transformer sentiment + Anthropic SDK extraction with prompt caching).
- `POST /copy/generate` `{kind: 'thank_you'|'reminder'|'role_description', context}` → personalised text via Anthropic SDK. System prompt templates committed under `services/ml/app/copy/prompts/`. Coordinator reviews before send (human-in-the-loop).
- Worker `ml-jobs` consumer calls these; results stored on `survey_responses.sentiment_score` / surfaced as draft messages.

**Testing:**
- `Integration (mocked LLM): /copy/generate thank_you` → non-empty text containing volunteer name + role.
- `Unit: prompt template assembly` includes required context fields.
- `Integration: /nlp/feedback positive text` → sentiment > 0, themes non-empty.

---

## Phase 8: Recognition, Rewards & Coordinator Dashboard

### Purpose
Retention features volunteers see, plus the coordinator web UI that ties earlier phases together. Delivers the points/badges/rewards engine and the Next.js dashboard for managing volunteers, shifts, hours approval, and communications.

### Tasks

#### 8.1 — Points, badges & rewards engine

**What:** Implement suggestion-1 Module 8 (`point_rules`, `volunteer_points`, `point_transactions`, `badges`, `volunteer_badges`, `rewards`, `reward_redemptions`).

**Design:**
- Rule engine in `core`: on `hours.approved` / `shift.completed` / milestone events, evaluate active `point_rules` (`conditions` JSONB, e.g. `{"min_hours":4}`), award points via a ledger transaction that updates `volunteer_points` atomically and writes `point_transactions` (with `balance_after`).
- Badge evaluation on the same events (e.g. `hours_threshold`); award `volunteer_badges`, emit `badge.earned`.
- Redemption: `POST /rewards/{id}/redeem` checks balance and `stock_quantity`, decrements both atomically, creates `reward_redemptions` (`pending`).

**Testing:**
- `Unit: rule with min_hours condition` awards only when met.
- `Integration: ledger` → `current_balance` always equals sum of transactions; `balance_after` consistent.
- `Integration: redeem with insufficient points` → 422, no decrement.
- `Integration (concurrency): two redemptions, stock=1` → exactly one succeeds.

#### 8.2 — Coordinator dashboard (web app)

**What:** Next.js + shadcn/ui dashboard for the authenticated coordinator workflows.

**Design:**
- Screens: volunteers list/detail, opportunity & shift calendar, enrolment management, hours approval queue, message composer (with AI draft button → Phase 7 copy), at-risk volunteers panel (churn), reports (Phase 9).
- Consumes the generated `packages/sdk`. Auth via session cookie; route guards by permission.
- WCAG 2.2 AA throughout (shadcn + axe checks in e2e).

**Testing:**
- `E2E (Playwright): coordinator logs in, approves a pending hours entry` → volunteer total updates in UI.
- `E2E: compose message, click AI draft` → draft populated (mocked ML), send enqueues.
- `E2E: axe audit` on each major screen → zero AA violations.

---

## Phase 9: Reporting, Integrations & API Surface

### Purpose
Larger organisations buy on reporting and CRM integration (research.md). This phase delivers grant-format reports, the outbound webhook system, CRM sync (Salesforce NPSP, Blackbaud SKY), and finalises the public OpenAPI spec + generated SDK.

### Tasks

#### 9.1 — Reporting & exports

**What:** Hours-by-programme/site/grant reports, volunteer transcripts, and custom report builder with funder-format export.

**Design:**
- `POST /reports/run` with a report spec (type, filters, grouping, date range, format `csv|xlsx|pdf`); long reports run as worker jobs, output to S3, downloadable via signed URL.
- Built-in reports: `hours_by_programme`, `hours_by_grant_code`, `volunteer_roster`, `volunteer_transcript`, `retention_cohort`. Reports include amendment history (Phase 5.2) for audit defensibility.

**Testing:**
- `Unit: hours_by_grant aggregation` over fixtures → correct totals per grant_code.
- `Integration: run CSV report` → job completes, S3 object created, signed URL downloads valid CSV.
- `Unit: transcript includes amendments`.

#### 9.2 — Outbound webhooks (OpenAPI 3.1 webhook catalogue)

**What:** `webhook_subscriptions` + `webhook_deliveries` with signed delivery and retries; documented as OAS 3.1 `webhooks`.

**Design:**
- Subscriptions select event types (`volunteer.created`, `shift.confirmed`, `hours.approved`, `waiver.signed`, `background_check.completed`, etc.). Worker `webhooks` queue POSTs payload with `X-VMP-Signature` (HMAC-SHA256 of body using subscription `secret`).
- Retry with backoff; after threshold, mark `exhausted`, increment `failure_count`, auto-disable subscription after sustained failure.
- All emitted events documented under the `webhooks` map in `/openapi.json` (standards.md OAS 3.1 §4.8.25).

**Testing:**
- `Integration: event → subscribed endpoint receives signed POST`; signature verifies.
- `Integration: receiver returns 500` → retried, then exhausted; subscription disabled after sustained failure.
- `Integration: GET /openapi.json` → contains `webhooks` entries for all event types.

#### 9.3 — CRM sync & generated SDK

**What:** Bidirectional sync adapters for Salesforce NPSP and Blackbaud SKY; publish the TypeScript SDK.

**Design:**
- `CrmAdapter` interface (`upsertContact`, `upsertVolunteerActivity`, `pull`); OAuth2 token storage in `crm_connections.credentials` (encrypted). Mapping via `crm_entity_mappings`; runs logged in `crm_sync_log`.
- `crm-sync` worker job: on `volunteer.*`/`hours.approved`, push to CRM (outbound); scheduled pull reconciles inbound changes; conflict resolution last-write-wins with sync-error capture.
- Generate `packages/sdk` from `/openapi.json` via `openapi-typescript`/`openapi-fetch`; publish artefact to `infra/openapi/`.

**Testing:**
- `Integration (mocked Salesforce): volunteer.created` → `upsertContact` called, mapping row written.
- `Integration: CRM upsert failure` → `crm_sync_log` records failure, mapping `sync_status='error'`, retried.
- `Integration: SDK generation` → compiles and a sample call type-checks against the spec.

---

## Phase 10: Offline Kiosk PWA, Compliance & Hardening

### Purpose
The last mile for field reality and trust: an offline-capable kiosk/mobile check-in PWA, GDPR/CCPA/COPPA data-subject workflows, and production hardening. After this phase the platform is deployable to real organisations.

### Tasks

#### 10.1 — Offline-first kiosk/mobile PWA

**What:** Service Worker + IndexedDB + Background Sync check-in that works without connectivity.

**Design:**
- Kiosk mode in `portal`: caches the active shift roster and QR validation keys; check-ins recorded to IndexedDB when offline, replayed to `POST /checkin` via Background Sync on reconnect (idempotent by client-generated `clientCheckinId`).
- Conflict handling: server dedupes by `clientCheckinId`; late check-ins reconciled against shift window.

**Testing:**
- `E2E (Playwright offline): toggle offline, check in two volunteers, go online` → both check-ins synced exactly once.
- `Unit: idempotent replay` of same `clientCheckinId` → single hours_log.

#### 10.2 — Privacy & data-subject workflows (GDPR/CCPA/COPPA)

**What:** Data export, erasure, consent records, and minor-data restrictions.

**Design:**
- `POST /volunteers/{id}/data-export` → machine-readable bundle (portability). `POST /volunteers/{id}/erasure` → anonymise PII while preserving aggregate hours for grant integrity (per suggestion-1 retention policy), logged in `audit_log`.
- Consent records (lawful basis per GDPR Art. 6) stored; COPPA: under-13 registration blocked unless verifiable parental consent recorded; minor data fields access requires elevated permission + MFA (Phase 2.3).
- Retention jobs purge message/webhook delivery logs per suggestion-1 schedule (90/30 days).

**Testing:**
- `Integration: erasure` → PII fields nulled/anonymised, aggregate hours retained, audit entry written.
- `Integration: data-export` → bundle contains all volunteer-linked records.
- `Integration: under-13 registration without parental consent` → blocked.

#### 10.3 — Hardening, observability & optional MCP server

**What:** Rate limiting, security headers, audit completeness, tracing, and an optional MCP server.

**Design:**
- Global rate limiting (Redis token bucket) per IP/API key; security headers (CSP, HSTS); audit-log coverage check ensures every mutating route writes `audit_log`.
- OpenTelemetry traces across api→worker→ml; pino logs correlated by request id.
- Optional MCP server (standards.md) exposing read tools (`list_volunteers`, `get_shift_coverage`, `draft_reminder`) over the SDK for AI-assistant use by coordinators.

**Testing:**
- `Integration: exceed rate limit` → 429 with `Retry-After`.
- `Integration: audit coverage test` → every mutating endpoint produces an audit row (table-driven).
- `Integration (mocked): MCP list_volunteers tool` → returns tenant-scoped volunteers.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation, Tenancy, Schema      ─── required by everything
    │
Phase 2: Identity & Access (AuthN/AuthZ)  ─── requires 1
    │
Phase 3: Volunteers, Opportunities, Listings ─ requires 2
    │
Phase 4: Scheduling, Shifts, Enrolment    ─── requires 3
    │
Phase 5: Hours, Check-in, Compliance      ─── requires 4
    │
Phase 6: Async Infra & Communication      ─── requires 4 (uses domain_events from 1)
    ├── Phase 7: AI/ML Service             ─── requires 5 + 6 (data + ml-jobs queue)
    │                                          (7.1 matching can start after 4; 7.2/7.3 need 5/6)
    └── Phase 8: Recognition & Dashboard   ─── requires 6 (8.1 events) + 3/4/5 (8.2 UI); can parallel 7
         │
Phase 9: Reporting, Webhooks, CRM, SDK    ─── requires 5,6 (9.1/9.2) and 6 (9.3 CRM); can parallel 8
    │
Phase 10: Offline PWA, Privacy, Hardening ─── requires 5 (10.1), 3 (10.2), all (10.3)
```

Parallelism opportunities:
- **Phases 7, 8, and 9** can be developed concurrently once Phase 6 (async infra) is complete — they touch different surfaces (ML service, recognition/UI, reporting/integrations).
- Within Phase 7, **7.1 (matching)** can begin right after Phase 4; **7.2/7.3** require Phases 5 and 6.
- The Python **ML service (Phase 7)** can be scaffolded by a separate developer in parallel with Phases 3–6, since it communicates only over HTTP and the API consumes it behind graceful-degradation fallbacks.
- **10.2 (privacy workflows)** depends only on Phase 3 and can be built early if compliance is prioritised.

---

## Definition of Done (per phase)

Every phase is complete only when all of the following hold:

1. All tasks in the phase implemented and merged.
2. All unit and integration tests for the phase pass (`pnpm test`, `pytest` for ML).
3. Linting and formatting pass: `eslint`, `prettier --check` (TS); `ruff` (Python).
4. Type checking passes: `tsc --noEmit` (TS); `mypy` (Python).
5. `docker-compose up` builds and all services reach healthy.
6. The phase's headline feature works end-to-end (demonstrated by at least one Playwright e2e or documented integration run).
7. New configuration options added to `.env.example` and documented.
8. New REST endpoints appear in the auto-generated `/openapi.json`; new events appear in the `webhooks` map.
9. New/changed Drizzle migrations generated, committed, and verified to run cleanly on an empty database.
10. Every new mutating endpoint writes an `audit_log` entry (verified by the Phase 10.3 coverage test once available; manually before then).
11. Accessibility: any new user-facing screen passes axe-core at WCAG 2.2 AA with zero violations.
