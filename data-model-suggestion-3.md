# Data Model Suggestion 3: Hybrid Relational + Document (PostgreSQL with JSONB)

> Project: 446 – Volunteer Management Platform
> Pattern: Hybrid relational schema with JSONB columns for flexible/variable data
> Database: PostgreSQL 16+ with JSONB, GIN indexes, and generated columns

---

## Overview

This model takes the pragmatic middle ground: stable, frequently-queried data lives in normalized relational columns with full constraint enforcement, while variable, organisation-specific, or semi-structured data lives in JSONB columns on the same tables. This avoids both the rigidity of a fully normalized schema and the chaos of a schemaless document database.

The volunteer management domain is an ideal candidate for this pattern because:

- **Custom fields are a core requirement.** Every organisation wants to track different volunteer attributes: some need dietary restrictions, some need T-shirt sizes, some need professional licence numbers. A fully normalized model requires ALTER TABLE migrations or a clumsy entity-attribute-value (EAV) pattern. JSONB handles this elegantly.
- **Form responses vary by template.** Application forms, feedback surveys, and onboarding checklists are configured per organisation. Their response data has unpredictable shape.
- **Integration payloads are heterogeneous.** CRM sync payloads, webhook event bodies, and background check results from different providers have different structures. JSONB stores them without translation.
- **Reporting needs both structure and flexibility.** Grant reports require exact SQL aggregations on hours and shift dates (relational columns), but ad-hoc queries about custom volunteer attributes benefit from JSONB operators.

---

## Design Principles

1. **Relational for the core, JSONB for the edges.** Fields that are queried in WHERE clauses, JOINed between tables, aggregated in reports, or subject to constraints belong in typed columns. Fields that vary by organisation, change shape over time, or are read/written as blobs belong in JSONB.

2. **GIN indexes on JSONB columns.** Every JSONB column that participates in filtering gets a `jsonb_path_ops` GIN index for containment queries (`@>`).

3. **Generated columns for hot paths.** When a JSONB attribute is queried very frequently, extract it into a generated (virtual or stored) column with a B-tree index. This gives relational query performance without data duplication.

4. **JSON Schema validation.** Critical JSONB columns are validated via CHECK constraints using `jsonb_typeof` or application-level JSON Schema validation to prevent garbage data.

5. **Multi-tenant by convention.** All major tables carry `organisation_id` as a regular foreign key column, not buried in JSONB.

---

## Complete Schema

### Module 1: Organisations and Sites

```sql
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    locale          VARCHAR(10) NOT NULL DEFAULT 'en-US',
    
    -- JSONB: variable organisation settings
    -- Stores branding, notification preferences, feature flags,
    -- custom field definitions, point economy configuration, etc.
    settings        JSONB NOT NULL DEFAULT '{
        "branding": {},
        "features": {},
        "notifications": {"shift_reminder_hours": 24, "digest_frequency": "weekly"},
        "custom_fields": {"volunteer": [], "opportunity": [], "shift": []},
        "points_config": {"enabled": true, "currency_name": "Points"}
    }',
    
    -- JSONB: subscription/billing metadata
    billing         JSONB NOT NULL DEFAULT '{}',
    
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE TABLE sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    
    -- Relational: stable, indexed location fields
    latitude        DECIMAL(10, 7),
    longitude       DECIMAL(10, 7),
    timezone        VARCHAR(50),
    capacity        INTEGER,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    
    -- JSONB: variable address format (international addresses vary wildly)
    address         JSONB NOT NULL DEFAULT '{}',
    -- Example: {"line1": "123 Main St", "line2": "Suite 4", "city": "Portland",
    --           "state": "OR", "postal_code": "97201", "country": "US"}
    
    -- JSONB: site-specific settings (kiosk config, facility details)
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- Example: {"parking": true, "wheelchair_accessible": true,
    --           "kiosk_mode": {"enabled": true, "pin": "1234"}}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(organisation_id, name)
);

CREATE INDEX idx_sites_org ON sites(organisation_id);
```

### Module 2: Users and Access Control

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    password_hash   VARCHAR(255),
    display_name    VARCHAR(255) NOT NULL,
    phone           VARCHAR(30),
    is_email_verified BOOLEAN NOT NULL DEFAULT FALSE,
    mfa_enabled     BOOLEAN NOT NULL DEFAULT FALSE,
    
    -- JSONB: user preferences, UI settings, notification prefs
    preferences     JSONB NOT NULL DEFAULT '{
        "theme": "light",
        "notifications": {"email": true, "sms": false, "push": true},
        "dashboard_layout": "default"
    }',
    
    -- JSONB: OAuth connections (provider -> tokens)
    oauth_connections JSONB NOT NULL DEFAULT '{}',
    -- Example: {"google": {"sub": "123", "access_token": "...", "expires_at": "..."},
    --           "microsoft": {"oid": "456", ...}}
    
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE TABLE user_organisation_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'coordinator',
        -- admin, coordinator, site_manager, viewer
    
    -- JSONB: role-specific permissions and scope limits
    permissions     JSONB NOT NULL DEFAULT '{}',
    -- Example: {"sites": ["site-uuid-1", "site-uuid-2"],
    --           "programmes": ["all"],
    --           "can_approve_hours": true, "can_manage_volunteers": true}
    
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(user_id, organisation_id, role)
);

CREATE INDEX idx_uor_user ON user_organisation_roles(user_id);
CREATE INDEX idx_uor_org ON user_organisation_roles(organisation_id);
```

### Module 3: Volunteer Profiles with Custom Fields

```sql
CREATE TABLE volunteers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID REFERENCES users(id),
    
    -- Relational: core identity fields (always present, always queried)
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    email           VARCHAR(255),
    phone           VARCHAR(30),
    date_of_birth   DATE,
    is_minor        BOOLEAN NOT NULL DEFAULT FALSE,
    status          VARCHAR(30) NOT NULL DEFAULT 'applicant',
    
    -- Relational: geolocation for distance-based matching
    latitude        DECIMAL(10, 7),
    longitude       DECIMAL(10, 7),
    
    -- Relational: aggregated metrics (maintained by triggers or application logic)
    total_hours     DECIMAL(10,2) NOT NULL DEFAULT 0,
    total_shifts    INTEGER NOT NULL DEFAULT 0,
    reliability_score DECIMAL(5,4),
    churn_risk_score DECIMAL(5,4),
    donor_conversion_score DECIMAL(5,4),
    points_balance  INTEGER NOT NULL DEFAULT 0,
    
    -- Relational: key dates for reporting and lifecycle tracking
    onboarded_at    TIMESTAMPTZ,
    first_shift_at  TIMESTAMPTZ,
    last_shift_at   TIMESTAMPTZ,
    
    -- JSONB: guardian/emergency contact (structure varies, not JOINed)
    guardian_info   JSONB DEFAULT NULL,
    -- Example: {"name": "Jane Parent", "email": "jane@example.com",
    --           "phone": "+15551234567", "relationship": "parent"}
    
    -- JSONB: address (international format varies)
    address         JSONB DEFAULT NULL,
    -- Example: {"line1": "456 Oak Ave", "city": "Seattle", "state": "WA",
    --           "postal_code": "98101", "country": "US"}
    
    -- JSONB: skills with proficiency (denormalized for fast reads)
    skills          JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id": "uuid", "name": "CPR", "proficiency": "advanced", "verified": true},
    --           {"id": "uuid", "name": "Spanish", "proficiency": "intermediate", "verified": false}]
    
    -- JSONB: availability schedule
    availability    JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"day": 1, "start": "09:00", "end": "17:00"},
    --           {"day": 3, "start": "09:00", "end": "17:00"},
    --           {"day": 6, "start": "08:00", "end": "14:00"}]
    
    -- JSONB: certifications (denormalized for fast reads)
    certifications  JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id": "uuid", "name": "Background Check", "status": "passed",
    --            "earned_at": "2025-01-15", "expires_at": "2026-01-15"}]
    
    -- JSONB: organisation-specific custom fields
    custom_fields   JSONB NOT NULL DEFAULT '{}',
    -- Example: {"t_shirt_size": "L", "dietary_restrictions": "vegetarian",
    --           "employer": "Acme Corp", "languages": ["English", "Spanish"]}
    
    -- JSONB: badges earned (denormalized)
    badges          JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id": "uuid", "name": "100 Hours", "tier": "gold", "earned_at": "..."}]
    
    -- JSONB: preferences
    preferences     JSONB NOT NULL DEFAULT '{}',
    -- Example: {"preferred_sites": ["uuid-1"], "preferred_roles": ["mentor"],
    --           "communication_channel": "sms", "max_weekly_hours": 20}
    
    -- JSONB: tags for segmentation
    tags            TEXT[] NOT NULL DEFAULT '{}',
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

-- Relational indexes
CREATE INDEX idx_vol_org ON volunteers(organisation_id);
CREATE INDEX idx_vol_user ON volunteers(user_id);
CREATE INDEX idx_vol_status ON volunteers(organisation_id, status);
CREATE INDEX idx_vol_email ON volunteers(email);
CREATE INDEX idx_vol_name ON volunteers(organisation_id, last_name, first_name);
CREATE INDEX idx_vol_tags ON volunteers USING gin(tags);

-- JSONB indexes for skill-based matching
CREATE INDEX idx_vol_skills ON volunteers USING gin(skills jsonb_path_ops);
CREATE INDEX idx_vol_custom ON volunteers USING gin(custom_fields jsonb_path_ops);

-- Generated column: extract email domain for analytics
ALTER TABLE volunteers ADD COLUMN email_domain VARCHAR(255)
    GENERATED ALWAYS AS (SPLIT_PART(email, '@', 2)) STORED;

-- Example skill-matching query:
-- Find volunteers with CPR skill at advanced+ level
-- SELECT * FROM volunteers
-- WHERE skills @> '[{"name": "CPR", "proficiency": "advanced"}]'
-- AND organisation_id = $1 AND status = 'active';
```

### Module 4: Programmes and Opportunities

```sql
CREATE TABLE programmes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    coordinator_id  UUID REFERENCES users(id),
    start_date      DATE,
    end_date        DATE,
    grant_code      VARCHAR(100),
    
    -- JSONB: programme-specific settings and metadata
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- Example: {"funder": "United Way", "grant_amount": 50000,
    --           "reporting_frequency": "quarterly",
    --           "required_certifications": ["background_check"],
    --           "impact_metrics": ["meals_served", "hours_tutored"]}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_prog_org ON programmes(organisation_id);

CREATE TABLE opportunities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    programme_id    UUID REFERENCES programmes(id),
    site_id         UUID REFERENCES sites(id),
    
    -- Relational: core fields always queried and displayed
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    is_public       BOOLEAN NOT NULL DEFAULT TRUE,
    application_required BOOLEAN NOT NULL DEFAULT FALSE,
    background_check_required BOOLEAN NOT NULL DEFAULT FALSE,
    min_age         SMALLINT,
    max_volunteers  INTEGER,
    
    -- JSONB: required skills with proficiency levels
    required_skills JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"skill_id": "uuid", "name": "First Aid", "min_proficiency": "intermediate",
    --            "mandatory": true},
    --           {"skill_id": "uuid", "name": "Spanish", "min_proficiency": "beginner",
    --            "mandatory": false}]
    
    -- JSONB: detailed information, FAQs, what to bring
    details         JSONB NOT NULL DEFAULT '{}',
    -- Example: {"what_to_bring": ["comfortable shoes", "water bottle"],
    --           "parking_info": "Free parking in Lot B",
    --           "dress_code": "Casual, closed-toe shoes required",
    --           "faqs": [{"q": "...", "a": "..."}]}
    
    -- JSONB: custom fields specific to this opportunity type
    custom_fields   JSONB NOT NULL DEFAULT '{}',
    
    -- JSONB: structured data for search engine visibility (Schema.org)
    structured_data JSONB DEFAULT NULL,
    
    published_at    TIMESTAMPTZ,
    closes_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_opp_org ON opportunities(organisation_id);
CREATE INDEX idx_opp_prog ON opportunities(programme_id);
CREATE INDEX idx_opp_status ON opportunities(organisation_id, status);
CREATE INDEX idx_opp_skills ON opportunities USING gin(required_skills jsonb_path_ops);
CREATE INDEX idx_opp_public ON opportunities(is_public, status)
    WHERE is_public = TRUE AND status = 'published';

-- Full-text search on title and description
ALTER TABLE opportunities ADD COLUMN search_vector tsvector
    GENERATED ALWAYS AS (
        setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
        setweight(to_tsvector('english', coalesce(description, '')), 'B')
    ) STORED;
CREATE INDEX idx_opp_search ON opportunities USING gin(search_vector);
```

### Module 5: Shifts and Enrolments

```sql
CREATE TABLE shifts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    opportunity_id  UUID NOT NULL REFERENCES opportunities(id),
    site_id         UUID REFERENCES sites(id),
    
    -- Relational: always filtered, sorted, and aggregated
    start_at        TIMESTAMPTZ NOT NULL,
    end_at          TIMESTAMPTZ NOT NULL,
    min_volunteers  INTEGER NOT NULL DEFAULT 1,
    max_volunteers  INTEGER NOT NULL DEFAULT 10,
    enrolled_count  INTEGER NOT NULL DEFAULT 0,
    waitlist_count  INTEGER NOT NULL DEFAULT 0,
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    
    -- Relational: template reference for recurring shifts
    template_id     UUID,
    recurrence_rule TEXT,  -- iCalendar RRULE
    
    -- JSONB: shift-specific notes, coordinator instructions, special requirements
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- Example: {"coordinator_notes": "Bring extra water coolers",
    --           "required_skills_override": [...],
    --           "check_in_method": "qr_code",
    --           "location_override": {"room": "Conference Room B"}}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (start_at < end_at)
);

CREATE INDEX idx_shifts_org ON shifts(organisation_id);
CREATE INDEX idx_shifts_opp ON shifts(opportunity_id);
CREATE INDEX idx_shifts_date ON shifts(organisation_id, start_at);
CREATE INDEX idx_shifts_status ON shifts(status, start_at);

CREATE TABLE shift_enrolments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    shift_id        UUID NOT NULL REFERENCES shifts(id) ON DELETE CASCADE,
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'enrolled',
        -- enrolled, waitlisted, confirmed, checked_in, completed, no_show, cancelled
    
    -- Relational: timestamps for the lifecycle
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    confirmed_at    TIMESTAMPTZ,
    checked_in_at   TIMESTAMPTZ,
    checked_out_at  TIMESTAMPTZ,
    cancelled_at    TIMESTAMPTZ,
    
    -- JSONB: check-in context (method, location, device)
    check_in_context JSONB DEFAULT NULL,
    -- Example: {"method": "qr_code", "device": "iPhone 15",
    --           "location": {"lat": 45.5231, "lng": -122.6765},
    --           "offline_sync": false}
    
    -- JSONB: cancellation details
    cancellation    JSONB DEFAULT NULL,
    -- Example: {"reason": "Family emergency", "cancelled_by": "volunteer",
    --           "notification_sent": true}
    
    enrolled_by     UUID REFERENCES users(id),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(shift_id, volunteer_id)
);

CREATE INDEX idx_enrol_shift ON shift_enrolments(shift_id);
CREATE INDEX idx_enrol_vol ON shift_enrolments(volunteer_id);
CREATE INDEX idx_enrol_status ON shift_enrolments(status);

-- Shift swap requests
CREATE TABLE shift_swaps (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    original_enrolment_id UUID NOT NULL REFERENCES shift_enrolments(id),
    requesting_volunteer_id UUID NOT NULL REFERENCES volunteers(id),
    target_volunteer_id UUID REFERENCES volunteers(id),
    target_shift_id     UUID REFERENCES shifts(id),
    status              VARCHAR(30) NOT NULL DEFAULT 'pending',
    reason              TEXT,
    
    -- JSONB: review details
    review              JSONB DEFAULT NULL,
    -- Example: {"reviewed_by": "uuid", "reviewed_at": "...",
    --           "decision": "approved", "notes": "..."}
    
    expires_at          TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Module 6: Hours Tracking

```sql
CREATE TABLE hours_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    shift_id        UUID REFERENCES shifts(id),
    programme_id    UUID REFERENCES programmes(id),
    site_id         UUID REFERENCES sites(id),
    
    -- Relational: core time data (always aggregated in reports)
    clock_in        TIMESTAMPTZ NOT NULL,
    clock_out       TIMESTAMPTZ,
    hours_worked    DECIMAL(6,2),
    break_minutes   INTEGER NOT NULL DEFAULT 0,
    entry_method    VARCHAR(30) NOT NULL DEFAULT 'manual',
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    
    -- Relational: approval chain
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    
    -- JSONB: entry context and amendment history
    entry_context   JSONB NOT NULL DEFAULT '{}',
    -- Example: {"device": "Kiosk-Site-A", "ip": "192.168.1.100",
    --           "offline_created": true, "synced_at": "2025-06-15T14:30:00Z",
    --           "gps": {"lat": 45.5231, "lng": -122.6765, "accuracy_m": 15}}
    
    -- JSONB: amendment history (append-only array)
    amendments      JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"at": "...", "by": "uuid", "field": "hours_worked",
    --            "old": 4.0, "new": 4.5, "reason": "Forgot to clock out for break"}]
    
    -- JSONB: custom impact metrics per entry
    impact_metrics  JSONB DEFAULT NULL,
    -- Example: {"meals_served": 45, "clients_assisted": 12,
    --           "items_sorted": 300}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_hours_org ON hours_log(organisation_id);
CREATE INDEX idx_hours_vol ON hours_log(volunteer_id);
CREATE INDEX idx_hours_shift ON hours_log(shift_id);
CREATE INDEX idx_hours_prog ON hours_log(programme_id);
CREATE INDEX idx_hours_date ON hours_log(organisation_id, clock_in);
CREATE INDEX idx_hours_status ON hours_log(organisation_id, status);

-- Grant reporting: hours by programme and grant code
-- This query uses relational JOINs for aggregation, JSONB for custom metrics
-- SELECT p.grant_code, p.name,
--     SUM(h.hours_worked) AS total_hours,
--     COUNT(DISTINCT h.volunteer_id) AS unique_volunteers,
--     jsonb_object_agg(
--         key, SUM((h.impact_metrics->>key)::numeric)
--     ) AS aggregated_impact
-- FROM hours_log h
-- JOIN programmes p ON p.id = h.programme_id
-- WHERE h.organisation_id = $1
--   AND h.status = 'approved'
--   AND h.clock_in BETWEEN $2 AND $3
-- GROUP BY p.grant_code, p.name;
```

### Module 7: Compliance

```sql
CREATE TABLE background_checks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    
    -- Relational: status tracking (queried, filtered)
    provider        VARCHAR(100) NOT NULL,
    check_type      VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    requested_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    
    -- JSONB: provider-specific result payload (varies by provider)
    result          JSONB DEFAULT NULL,
    -- Sterling: {"report_id": "...", "status": "clear", "adjudication": "eligible", ...}
    -- Checkr:   {"id": "...", "status": "consider", "records": [...], ...}
    -- Manual:   {"reviewer": "John Doe", "notes": "Verified via county records"}
    
    -- JSONB: request metadata
    request_metadata JSONB NOT NULL DEFAULT '{}',
    
    requested_by    UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_bgcheck_vol ON background_checks(volunteer_id);
CREATE INDEX idx_bgcheck_status ON background_checks(organisation_id, status);
CREATE INDEX idx_bgcheck_expiry ON background_checks(expires_at)
    WHERE status = 'passed';

CREATE TABLE waivers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    content         TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    requires_guardian BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE waiver_signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    waiver_id       UUID NOT NULL REFERENCES waivers(id),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    signer_name     VARCHAR(255) NOT NULL,
    signer_relationship VARCHAR(50) NOT NULL DEFAULT 'self',
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ,
    
    -- JSONB: signature capture context
    signature_context JSONB NOT NULL DEFAULT '{}',
    -- Example: {"ip": "203.0.113.42", "user_agent": "Mozilla/5.0...",
    --           "signature_type": "drawn", "signature_data": "base64...",
    --           "consent_checkboxes": {"liability": true, "photo_release": true}}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_waiver_sig_vol ON waiver_signatures(volunteer_id);
```

### Module 8: Communication

```sql
CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    
    -- Relational: routing and status
    channel         VARCHAR(20) NOT NULL,
    sender_id       UUID REFERENCES users(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'queued',
    is_bulk         BOOLEAN NOT NULL DEFAULT FALSE,
    scheduled_for   TIMESTAMPTZ,
    sent_at         TIMESTAMPTZ,
    
    -- JSONB: message content (varies by channel and template)
    content         JSONB NOT NULL,
    -- Email: {"subject": "...", "html_body": "...", "text_body": "...",
    --         "template_id": "uuid", "template_vars": {"name": "Alice"}}
    -- SMS:   {"body": "Reminder: Your shift starts tomorrow at 9am"}
    -- Push:  {"title": "...", "body": "...", "data": {"shift_id": "uuid"}}
    
    -- JSONB: recipient list with delivery status per recipient
    recipients      JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"volunteer_id": "uuid", "email": "alice@example.com",
    --            "status": "delivered", "delivered_at": "...", "opened_at": "..."},
    --           {"volunteer_id": "uuid", "email": "bob@example.com",
    --            "status": "bounced", "error": "Mailbox full"}]
    
    -- JSONB: segmentation criteria used (for audit/replay)
    targeting       JSONB DEFAULT NULL,
    -- Example: {"filter": {"status": "active", "skills": ["CPR"],
    --           "last_shift_within_days": 90}, "count": 42}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_msg_org ON messages(organisation_id);
CREATE INDEX idx_msg_status ON messages(status, scheduled_for);
CREATE INDEX idx_msg_sent ON messages(organisation_id, sent_at);

-- Surveys and feedback
CREATE TABLE surveys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    
    -- JSONB: survey questions (fully flexible schema)
    questions       JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id": "q1", "type": "rating", "text": "How was your experience?",
    --            "scale": 5, "required": true},
    --           {"id": "q2", "type": "text", "text": "Any suggestions?",
    --            "required": false},
    --           {"id": "q3", "type": "multiple_choice",
    --            "text": "Would you volunteer again?",
    --            "options": ["Definitely", "Maybe", "Unlikely"]}]
    
    trigger_event   VARCHAR(50) DEFAULT 'shift_completed',
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE survey_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id       UUID NOT NULL REFERENCES surveys(id),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    shift_id        UUID REFERENCES shifts(id),
    
    -- JSONB: answers matching the question schema
    answers         JSONB NOT NULL,
    -- Example: {"q1": 4, "q2": "More water stations please", "q3": "Definitely"}
    
    sentiment_score DECIMAL(5,4),  -- AI-computed from text answers
    submitted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_survey_resp_survey ON survey_responses(survey_id);
CREATE INDEX idx_survey_resp_vol ON survey_responses(volunteer_id);
```

### Module 9: Recognition and Rewards

```sql
CREATE TABLE point_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    
    -- Relational: core transaction data
    transaction_type VARCHAR(20) NOT NULL,
    points          INTEGER NOT NULL,
    balance_after   INTEGER NOT NULL,
    
    -- JSONB: transaction context (flexible reference)
    context         JSONB NOT NULL DEFAULT '{}',
    -- Example: {"trigger": "shift_completed", "rule_id": "uuid",
    --           "shift_id": "uuid", "description": "Completed 4-hour shift"}
    -- Or:      {"trigger": "reward_redeemed", "reward_id": "uuid",
    --           "reward_name": "Coffee Gift Card"}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_pt_vol ON point_transactions(volunteer_id);
CREATE INDEX idx_pt_org ON point_transactions(organisation_id, created_at);

-- Rewards catalogue (stored as relational with JSONB details)
CREATE TABLE rewards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    points_cost     INTEGER NOT NULL,
    reward_type     VARCHAR(50) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    stock_quantity  INTEGER,
    
    -- JSONB: reward details (vary by type)
    details         JSONB NOT NULL DEFAULT '{}',
    -- Merchandise: {"image_url": "...", "sizes": ["S","M","L","XL"],
    --              "shipping_required": true}
    -- Gift card:   {"provider": "Amazon", "denominations": [10, 25, 50]}
    -- Certificate: {"template_url": "...", "signed_by": "Executive Director"}
    -- Experience:  {"description": "Lunch with the CEO", "date": "2025-12-15"}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE reward_redemptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    reward_id       UUID NOT NULL REFERENCES rewards(id),
    points_spent    INTEGER NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    
    -- JSONB: fulfilment details (vary by reward type)
    fulfilment      JSONB NOT NULL DEFAULT '{}',
    -- Example: {"shipping_address": {...}, "size": "L", "tracking_number": "..."}
    -- Or:      {"gift_card_code": "XXXX-YYYY-ZZZZ", "delivered_via": "email"}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_redemptions_vol ON reward_redemptions(volunteer_id);

-- Badge definitions and awards (lightweight, stored in volunteer JSONB too)
CREATE TABLE badges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    icon_url        TEXT,
    tier            VARCHAR(30),
    
    -- JSONB: criteria definition (flexible rule engine)
    criteria        JSONB NOT NULL,
    -- Example: {"type": "hours_threshold", "value": 100}
    -- Or:      {"type": "consecutive_weeks", "value": 12}
    -- Or:      {"type": "compound", "all": [
    --            {"type": "hours_threshold", "value": 50},
    --            {"type": "feedback_given", "value": 5}
    --          ]}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE volunteer_badges (
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id) ON DELETE CASCADE,
    badge_id        UUID NOT NULL REFERENCES badges(id),
    earned_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY(volunteer_id, badge_id)
);
```

### Module 10: CRM Integration

```sql
CREATE TABLE crm_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    crm_type        VARCHAR(50) NOT NULL,
    display_name    VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    
    -- JSONB: connection config (varies per CRM type)
    config          JSONB NOT NULL,
    -- Salesforce: {"instance_url": "https://myorg.my.salesforce.com",
    --             "api_version": "v59.0",
    --             "auth": {"type": "oauth2", "client_id": "...",
    --                      "refresh_token": "..."}}
    -- Blackbaud:  {"environment_id": "...",
    --             "auth": {"type": "oauth2", "subscription_key": "..."}}
    -- Webhook:    {"url": "https://example.com/webhook",
    --             "secret": "hmac-secret", "events": ["volunteer.created"]}
    
    -- JSONB: field mapping configuration
    field_mappings  JSONB NOT NULL DEFAULT '{}',
    -- Example: {"volunteer.first_name": "Contact.FirstName",
    --           "volunteer.email": "Contact.Email",
    --           "volunteer.custom_fields.employer": "Contact.Company",
    --           "hours_log.hours_worked": "Volunteer_Hours__c.Hours__c"}
    
    -- JSONB: sync state
    sync_state      JSONB NOT NULL DEFAULT '{}',
    -- Example: {"last_sync_at": "...", "last_sync_status": "success",
    --           "records_synced": 142, "next_sync_at": "...",
    --           "cursor": "2025-06-15T00:00:00Z"}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE crm_entity_mappings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    crm_connection_id   UUID NOT NULL REFERENCES crm_connections(id) ON DELETE CASCADE,
    local_entity_type   VARCHAR(50) NOT NULL,
    local_entity_id     UUID NOT NULL,
    external_entity_id  VARCHAR(255) NOT NULL,
    
    -- JSONB: sync metadata
    sync_metadata       JSONB NOT NULL DEFAULT '{}',
    -- Example: {"last_synced_at": "...", "sync_direction": "outbound",
    --           "last_hash": "sha256...", "conflicts": []}
    
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(crm_connection_id, local_entity_type, local_entity_id)
);

CREATE INDEX idx_crm_map_local ON crm_entity_mappings(local_entity_type, local_entity_id);
```

### Module 11: Audit Trail and Webhooks

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(50) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    
    -- JSONB: change details (full diff)
    changes         JSONB,
    -- Example: {"first_name": {"old": "Alice", "new": "Alicia"},
    --           "status": {"old": "applicant", "new": "active"}}
    
    -- JSONB: request context
    context         JSONB NOT NULL DEFAULT '{}',
    -- Example: {"ip": "203.0.113.42", "user_agent": "...",
    --           "source": "api", "api_key_prefix": "vmp_abc"}
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

-- Create monthly partitions
CREATE TABLE audit_log_2025_01 PARTITION OF audit_log
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
CREATE TABLE audit_log_2025_02 PARTITION OF audit_log
    FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');
-- ... (automated via pg_partman or cron job)

CREATE INDEX idx_audit_org ON audit_log(organisation_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);

-- Webhook subscriptions
CREATE TABLE webhook_subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    url             TEXT NOT NULL,
    secret          VARCHAR(255) NOT NULL,
    events          TEXT[] NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    
    -- JSONB: delivery stats and health
    health          JSONB NOT NULL DEFAULT '{"consecutive_failures": 0, "last_success_at": null}',
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE webhook_deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscription_id UUID NOT NULL REFERENCES webhook_subscriptions(id),
    event_type      VARCHAR(100) NOT NULL,
    
    -- JSONB: full request and response
    request         JSONB NOT NULL,
    -- Example: {"headers": {...}, "body": {...}}
    response        JSONB DEFAULT NULL,
    -- Example: {"status": 200, "headers": {...}, "body": "OK"}
    
    attempt_count   INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Module 12: Applications and Onboarding

```sql
CREATE TABLE applications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    opportunity_id  UUID REFERENCES opportunities(id),
    volunteer_id    UUID REFERENCES volunteers(id),
    
    -- Relational: status tracking
    applicant_name  VARCHAR(255) NOT NULL,
    applicant_email VARCHAR(255) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'submitted',
    
    -- JSONB: form responses (schema defined by organisation)
    form_responses  JSONB NOT NULL DEFAULT '{}',
    -- Example: {"motivation": "I want to give back to my community",
    --           "experience_years": 3,
    --           "references": [{"name": "...", "phone": "...", "relationship": "..."}],
    --           "availability": "weekends only",
    --           "how_did_you_hear": "friend_referral"}
    
    -- JSONB: screening workflow state
    screening       JSONB NOT NULL DEFAULT '{}',
    -- Example: {"steps": [
    --   {"type": "auto_screen", "status": "passed", "at": "..."},
    --   {"type": "manual_review", "status": "approved", "by": "uuid", "at": "...",
    --    "notes": "Strong candidate, matched to tutoring programme"}
    -- ]}
    
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_app_org ON applications(organisation_id);
CREATE INDEX idx_app_status ON applications(organisation_id, status);

-- Onboarding templates and progress
CREATE TABLE onboarding_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    
    -- JSONB: onboarding steps (fully flexible)
    steps           JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   {"order": 1, "type": "waiver", "waiver_id": "uuid", "required": true,
    --    "label": "Sign Liability Waiver"},
    --   {"order": 2, "type": "background_check", "check_type": "criminal",
    --    "required": true, "label": "Complete Background Check"},
    --   {"order": 3, "type": "training", "certification_id": "uuid",
    --    "required": true, "label": "Complete Safety Training"},
    --   {"order": 4, "type": "document_upload", "required": false,
    --    "label": "Upload Professional Licence (if applicable)",
    --    "accepted_formats": ["pdf", "jpg", "png"]},
    --   {"order": 5, "type": "acknowledgement", "required": true,
    --    "label": "Read and acknowledge Code of Conduct",
    --    "content": "..."}
    -- ]
    
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE volunteer_onboarding (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    template_id     UUID NOT NULL REFERENCES onboarding_templates(id),
    
    -- JSONB: per-step completion status
    step_progress   JSONB NOT NULL DEFAULT '{}',
    -- Example: {"1": {"status": "completed", "at": "2025-06-01T10:00:00Z"},
    --           "2": {"status": "in_progress", "external_id": "checkr-123"},
    --           "3": {"status": "pending"},
    --           "4": {"status": "skipped"},
    --           "5": {"status": "pending"}}
    
    completed       BOOLEAN NOT NULL DEFAULT FALSE,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_vol_onboard_vol ON volunteer_onboarding(volunteer_id);
```

---

## Key Query Patterns

### Skill-Based Volunteer Matching

```sql
-- Find active volunteers who match opportunity skill requirements
-- and are available on the shift day, within 25km of the site
SELECT v.id, v.first_name, v.last_name, v.email,
       v.reliability_score, v.total_hours,
       v.skills, v.availability
FROM volunteers v
WHERE v.organisation_id = $1
  AND v.status = 'active'
  -- Skill match: volunteer has required skills
  AND v.skills @> $2::jsonb  -- e.g., '[{"name": "First Aid"}]'
  -- Availability: volunteer is available on the shift day
  AND v.availability @> $3::jsonb  -- e.g., '[{"day": 3}]'
  -- Geospatial: within 25km of site
  AND earth_distance(
      ll_to_earth(v.latitude, v.longitude),
      ll_to_earth($4, $5)  -- site lat/lng
  ) < 25000
ORDER BY v.reliability_score DESC NULLS LAST
LIMIT 20;
```

### Custom Field Filtering

```sql
-- Find volunteers who speak Spanish and have a specific employer
SELECT v.id, v.first_name, v.last_name,
       v.custom_fields->>'employer' AS employer,
       v.custom_fields->'languages' AS languages
FROM volunteers v
WHERE v.organisation_id = $1
  AND v.status = 'active'
  AND v.custom_fields @> '{"employer": "Acme Corp"}'
  AND v.custom_fields->'languages' ? 'Spanish';
```

### Grant Compliance Report with Impact Metrics

```sql
-- Hours and impact metrics by programme for a grant reporting period
SELECT
    p.grant_code,
    p.name AS programme_name,
    COUNT(DISTINCT h.volunteer_id) AS unique_volunteers,
    SUM(h.hours_worked) AS total_hours,
    SUM(CASE WHEN h.status = 'approved' THEN h.hours_worked ELSE 0 END) AS approved_hours,
    SUM((h.impact_metrics->>'meals_served')::int) AS total_meals_served,
    SUM((h.impact_metrics->>'clients_assisted')::int) AS total_clients_assisted
FROM hours_log h
JOIN programmes p ON p.id = h.programme_id
WHERE h.organisation_id = $1
  AND h.clock_in BETWEEN $2 AND $3
  AND h.status = 'approved'
GROUP BY p.grant_code, p.name
ORDER BY p.grant_code;
```

---

## Pros and Cons

### Pros

1. **Best of both worlds** — Critical business logic (shift scheduling, hours aggregation, reporting) benefits from relational integrity and SQL performance. Variable data (custom fields, provider-specific payloads, form responses) gets the flexibility of document storage without a separate database.

2. **Custom fields without schema migrations** — Organisations can add volunteer custom fields, modify application forms, and reconfigure onboarding steps without any ALTER TABLE operations. The JSONB columns absorb this variability naturally.

3. **Single database technology** — No need to operate a separate MongoDB, Elasticsearch, or Redis alongside PostgreSQL. PostgreSQL's JSONB with GIN indexes handles document queries efficiently. This dramatically reduces operational complexity for self-hosted deployments at resource-constrained nonprofits.

4. **Incremental adoption** — Start with JSONB for genuinely variable data. If a JSONB field turns out to be queried constantly, promote it to a generated column with a B-tree index. No architectural overhaul required.

5. **Provider-agnostic integration** — Background check results from Sterling, Checkr, or manual processes all have different schemas. CRM payloads from Salesforce, Blackbaud, and custom webhooks are structurally different. JSONB stores them all without per-provider tables.

6. **Efficient reads** — Denormalizing skills, badges, and certifications into the volunteer row's JSONB columns means a single SELECT returns the complete volunteer profile. No multi-table JOINs for the most common read path.

### Cons

1. **Validation gaps** — JSONB columns bypass PostgreSQL's type system. A bug could write `"hours_worked": "four"` into an impact_metrics field. Mitigation requires application-level JSON Schema validation, CHECK constraints with `jsonb_typeof()`, or PostgreSQL 17+ JSON schema support.

2. **Data duplication** — Skills exist both in the `ref_skills` table (if used) and as JSONB arrays in the volunteer row. Keeping these in sync requires application logic or triggers. A skill rename needs to update both the reference table and every volunteer's JSONB skills array.

3. **Complex migrations for JSONB structure changes** — If the format of the `availability` JSONB changes (e.g., adding a `timezone` field to each slot), you need a data migration that parses and rewrites JSONB across all volunteer rows. This is slower and more error-prone than ALTER TABLE ADD COLUMN.

4. **Harder to enforce relational constraints** — The `required_skills` JSONB on opportunities contains skill IDs, but PostgreSQL cannot enforce that those IDs exist in any skills table. Foreign key integrity for JSONB references must be enforced in application code.

5. **Query complexity** — JSONB queries use operators (`@>`, `?`, `->>`) that are less readable than standard SQL. Developers need to understand GIN index behaviour, `jsonb_path_ops` vs. default operator classes, and when JSONB queries will and will not use indexes.

6. **Reporting limitations** — While JSONB aggregate functions exist, complex cross-tabulation of custom field values is harder than querying typed columns. Building a "hours by custom_field X" report requires runtime JSONB extraction, which is slower than scanning a regular column.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ with `pgcrypto`, `earthdistance`, `pg_trgm` extensions |
| JSONB validation | Application-level JSON Schema (ajv for TypeScript, jsonschema for Python) |
| Custom field UI | Dynamic form builder driven by organisation `settings->'custom_fields'` |
| ORM | Drizzle ORM (strong JSONB operator support in TypeScript) or Prisma (with raw queries for JSONB) |
| Full-text search | PostgreSQL tsvector (built-in, no extra infra) |
| Geospatial | PostGIS or `earthdistance` extension for volunteer-to-shift distance queries |
| Caching | Redis for session data and shift availability counts |
| Partitioning | `pg_partman` for automated monthly partitioning of audit_log |

---

## Migration and Scaling Considerations

### Migration Path

1. **Phase 1 (MVP)**: Core relational tables (organisations, volunteers, opportunities, shifts, enrolments, hours_log) with JSONB for custom_fields, metadata, and form responses. Target: 10 organisations.

2. **Phase 2**: Add compliance tables (background_checks, waivers with JSONB results), communication (messages with JSONB content/recipients), recognition (point_transactions with JSONB context). Add CRM integration with JSONB field mappings.

3. **Phase 3**: Promote frequently-queried JSONB paths to generated columns. Add materialized views for reporting. Partition audit_log.

### JSONB Performance Tuning

- **GIN indexes**: Always use `jsonb_path_ops` operator class for containment queries (`@>`). It is 2-3x smaller and faster than the default operator class.
- **Expression indexes**: For top-level scalar values queried in WHERE clauses, create expression indexes: `CREATE INDEX ON volunteers ((custom_fields->>'employer'))`.
- **Generated columns**: For the most critical JSONB extractions, use `GENERATED ALWAYS AS ... STORED` columns with regular B-tree indexes.
- **Avoid deep nesting**: Keep JSONB structures shallow (2-3 levels). Deep nesting makes queries harder to write and index.
- **TOAST compression**: Large JSONB values (>2KB) are automatically TOASTed. Monitor TOAST table sizes for tables with large JSONB columns.

### Scaling Strategy

- **Vertical first**: PostgreSQL on a 16-core, 64GB instance handles the hybrid model well. JSONB processing is CPU-intensive, so CPU cores matter more than with pure relational queries.
- **Read replicas**: Route reporting and analytics queries to replicas. JSONB aggregation queries can be CPU-heavy.
- **Partial indexes**: Use partial indexes aggressively to keep index sizes small: `WHERE status = 'active'`, `WHERE is_public = TRUE`.
- **Table partitioning**: Partition audit_log and hours_log by date range. Consider partitioning volunteers by organisation_id for very large multi-tenant deployments.

---

## Summary

The hybrid relational + JSONB model is the most practical choice for a volunteer management platform that needs to serve diverse organisations with different custom field requirements, integration providers, and workflow configurations. It provides relational integrity for the core domain (volunteers, shifts, hours) while using JSONB for the genuinely variable edges of the data model. The single-database simplicity is especially valuable for nonprofit deployments where operational complexity must be minimized. The main risks are validation gaps in JSONB data and potential data duplication between normalized references and denormalized JSONB arrays, both of which are manageable with disciplined application code and clear conventions about what goes where.
