# Data Model Suggestion 1: Normalized Relational Database (PostgreSQL)

> Project: 446 – Volunteer Management Platform
> Pattern: Fully normalized relational schema (3NF)
> Database: PostgreSQL 16+

---

## Overview

This model uses a traditional, fully normalized relational schema in PostgreSQL. Every entity has its own table, relationships are expressed through foreign keys, and data integrity is enforced via constraints, triggers, and indexes. This is the most conservative and widely understood approach, and it maps naturally to the volunteer management domain where entities (volunteers, organisations, shifts, hours, skills) have clear, stable structures.

The schema is organized into logical modules matching the platform's functional areas: identity and access, volunteer profiles, opportunity and scheduling, hours tracking, communication, recognition, CRM integration, compliance, and AI/analytics.

---

## Schema Design Principles

1. **Third Normal Form (3NF)** — No transitive dependencies. Every non-key column depends on the whole primary key and nothing but the primary key.
2. **UUID primary keys** — All tables use `gen_random_uuid()` for globally unique, non-sequential identifiers suitable for distributed deployment and API exposure.
3. **Soft deletes** — Critical entities use `deleted_at TIMESTAMPTZ` rather than physical deletion, preserving audit trails and referential integrity.
4. **Temporal tracking** — All tables include `created_at` and `updated_at` with trigger-maintained timestamps.
5. **Multi-tenancy** — An `organisation_id` foreign key on most tables supports multi-organisation deployments from day one.
6. **Enum tables over PostgreSQL ENUMs** — Status and type values use lookup tables rather than `CREATE TYPE ... AS ENUM` to allow runtime modification without schema migrations.

---

## Complete Schema

### Module 1: Organisation and Multi-Tenancy

```sql
-- Organisations (tenants)
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    logo_url        TEXT,
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    locale          VARCHAR(10) NOT NULL DEFAULT 'en-US',
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    settings        JSONB NOT NULL DEFAULT '{}',
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'free',
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_organisations_slug ON organisations(slug);

-- Organisation sites / locations
CREATE TABLE sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    address_line_1  VARCHAR(255),
    address_line_2  VARCHAR(255),
    city            VARCHAR(100),
    state_province  VARCHAR(100),
    postal_code     VARCHAR(20),
    country_code    CHAR(2),
    latitude        DECIMAL(10, 7),
    longitude       DECIMAL(10, 7),
    timezone        VARCHAR(50),
    capacity        INTEGER,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ,
    UNIQUE(organisation_id, name)
);

CREATE INDEX idx_sites_org ON sites(organisation_id);
CREATE INDEX idx_sites_geo ON sites USING gist (
    ll_to_earth(latitude, longitude)
) WHERE latitude IS NOT NULL AND longitude IS NOT NULL;
```

### Module 2: Identity and Access Management

```sql
-- User accounts (coordinators, admins — not volunteers who may not have accounts)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    password_hash   VARCHAR(255),
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    phone           VARCHAR(30),
    is_email_verified BOOLEAN NOT NULL DEFAULT FALSE,
    mfa_enabled     BOOLEAN NOT NULL DEFAULT FALSE,
    mfa_secret      VARCHAR(255),
    last_login_at   TIMESTAMPTZ,
    login_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_users_email ON users(email);

-- Roles (admin, coordinator, site_manager, volunteer, etc.)
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE,
    description     TEXT,
    is_system       BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Permissions
CREATE TABLE permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL UNIQUE,
    resource        VARCHAR(100) NOT NULL,
    action          VARCHAR(50) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(resource, action)
);

-- Role-permission assignments
CREATE TABLE role_permissions (
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

-- User-organisation memberships with roles
CREATE TABLE user_organisation_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id),
    granted_by      UUID REFERENCES users(id),
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    revoked_at      TIMESTAMPTZ,
    UNIQUE(user_id, organisation_id, role_id)
);

CREATE INDEX idx_uor_user ON user_organisation_roles(user_id);
CREATE INDEX idx_uor_org ON user_organisation_roles(organisation_id);

-- OAuth/SSO connections
CREATE TABLE user_oauth_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,  -- 'google', 'microsoft', 'apple', 'oidc'
    provider_user_id VARCHAR(255) NOT NULL,
    access_token    TEXT,
    refresh_token   TEXT,
    token_expires_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(provider, provider_user_id)
);
```

### Module 3: Volunteer Profiles

```sql
-- Volunteer profiles (may or may not have a linked user account)
CREATE TABLE volunteers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID REFERENCES users(id),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    email           VARCHAR(255),
    phone           VARCHAR(30),
    date_of_birth   DATE,
    is_minor        BOOLEAN NOT NULL DEFAULT FALSE,
    guardian_name   VARCHAR(255),
    guardian_email  VARCHAR(255),
    guardian_phone  VARCHAR(30),
    address_line_1  VARCHAR(255),
    address_line_2  VARCHAR(255),
    city            VARCHAR(100),
    state_province  VARCHAR(100),
    postal_code     VARCHAR(20),
    country_code    CHAR(2),
    latitude        DECIMAL(10, 7),
    longitude       DECIMAL(10, 7),
    preferred_locale VARCHAR(10) DEFAULT 'en-US',
    bio             TEXT,
    avatar_url      TEXT,
    max_weekly_hours DECIMAL(5,2),
    max_travel_distance_km DECIMAL(7,2),
    status          VARCHAR(30) NOT NULL DEFAULT 'applicant',
        -- applicant, pending_screening, active, inactive, suspended, archived
    onboarded_at    TIMESTAMPTZ,
    first_shift_at  TIMESTAMPTZ,
    last_shift_at   TIMESTAMPTZ,
    total_hours     DECIMAL(10,2) NOT NULL DEFAULT 0,
    total_shifts    INTEGER NOT NULL DEFAULT 0,
    reliability_score DECIMAL(5,4),  -- 0.0000 to 1.0000
    churn_risk_score DECIMAL(5,4),   -- AI-computed
    donor_conversion_score DECIMAL(5,4),  -- AI-computed
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_volunteers_org ON volunteers(organisation_id);
CREATE INDEX idx_volunteers_user ON volunteers(user_id);
CREATE INDEX idx_volunteers_status ON volunteers(organisation_id, status);
CREATE INDEX idx_volunteers_email ON volunteers(email);
CREATE INDEX idx_volunteers_name ON volunteers(organisation_id, last_name, first_name);
CREATE INDEX idx_volunteers_geo ON volunteers USING gist (
    ll_to_earth(latitude, longitude)
) WHERE latitude IS NOT NULL AND longitude IS NOT NULL;

-- Skills taxonomy
CREATE TABLE skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID REFERENCES organisations(id),  -- NULL = global/system skill
    name            VARCHAR(255) NOT NULL,
    category        VARCHAR(100),
    description     TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_skills_name_org ON skills(organisation_id, LOWER(name));

-- Volunteer skills (junction table)
CREATE TABLE volunteer_skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id) ON DELETE CASCADE,
    skill_id        UUID NOT NULL REFERENCES skills(id) ON DELETE CASCADE,
    proficiency     VARCHAR(30) DEFAULT 'intermediate',
        -- beginner, intermediate, advanced, expert
    verified        BOOLEAN NOT NULL DEFAULT FALSE,
    verified_by     UUID REFERENCES users(id),
    verified_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(volunteer_id, skill_id)
);

CREATE INDEX idx_vol_skills_vol ON volunteer_skills(volunteer_id);
CREATE INDEX idx_vol_skills_skill ON volunteer_skills(skill_id);

-- Volunteer availability windows
CREATE TABLE volunteer_availability (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id) ON DELETE CASCADE,
    day_of_week     SMALLINT NOT NULL CHECK (day_of_week BETWEEN 0 AND 6),
        -- 0 = Sunday, 6 = Saturday
    start_time      TIME NOT NULL,
    end_time        TIME NOT NULL,
    effective_from  DATE NOT NULL DEFAULT CURRENT_DATE,
    effective_until DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (start_time < end_time)
);

CREATE INDEX idx_vol_avail_vol ON volunteer_availability(volunteer_id);

-- Volunteer preferences (e.g., preferred sites, roles, communication channels)
CREATE TABLE volunteer_preferences (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id) ON DELETE CASCADE,
    preference_key  VARCHAR(100) NOT NULL,
    preference_value TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(volunteer_id, preference_key)
);
```

### Module 4: Programmes, Opportunities, and Scheduling

```sql
-- Programmes (groupings of volunteer opportunities for a cause/campaign)
CREATE TABLE programmes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    start_date      DATE,
    end_date        DATE,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
        -- draft, active, paused, completed, archived
    coordinator_id  UUID REFERENCES users(id),
    grant_code      VARCHAR(100),  -- for funder reporting
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_programmes_org ON programmes(organisation_id);

-- Volunteer opportunities (roles within a programme)
CREATE TABLE opportunities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    programme_id    UUID REFERENCES programmes(id),
    site_id         UUID REFERENCES sites(id),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    detailed_description TEXT,
    requirements    TEXT,
    min_age         SMALLINT,
    max_volunteers  INTEGER,
    is_public       BOOLEAN NOT NULL DEFAULT TRUE,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
        -- draft, published, filled, closed, cancelled
    application_required BOOLEAN NOT NULL DEFAULT FALSE,
    background_check_required BOOLEAN NOT NULL DEFAULT FALSE,
    published_at    TIMESTAMPTZ,
    closes_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_opps_org ON opportunities(organisation_id);
CREATE INDEX idx_opps_programme ON opportunities(programme_id);
CREATE INDEX idx_opps_status ON opportunities(organisation_id, status);
CREATE INDEX idx_opps_public ON opportunities(is_public, status) WHERE is_public = TRUE;

-- Skills required by an opportunity
CREATE TABLE opportunity_required_skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    opportunity_id  UUID NOT NULL REFERENCES opportunities(id) ON DELETE CASCADE,
    skill_id        UUID NOT NULL REFERENCES skills(id) ON DELETE CASCADE,
    min_proficiency VARCHAR(30) DEFAULT 'beginner',
    is_mandatory    BOOLEAN NOT NULL DEFAULT TRUE,
    UNIQUE(opportunity_id, skill_id)
);

-- Shift templates (recurring schedule patterns)
CREATE TABLE shift_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    opportunity_id  UUID NOT NULL REFERENCES opportunities(id) ON DELETE CASCADE,
    name            VARCHAR(255),
    day_of_week     SMALLINT CHECK (day_of_week BETWEEN 0 AND 6),
    start_time      TIME NOT NULL,
    end_time        TIME NOT NULL,
    min_volunteers  INTEGER NOT NULL DEFAULT 1,
    max_volunteers  INTEGER NOT NULL DEFAULT 10,
    recurrence_rule TEXT,  -- iCalendar RRULE format
    effective_from  DATE,
    effective_until DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Individual shift instances
CREATE TABLE shifts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    opportunity_id  UUID NOT NULL REFERENCES opportunities(id),
    site_id         UUID REFERENCES sites(id),
    shift_template_id UUID REFERENCES shift_templates(id),
    title           VARCHAR(255),
    start_at        TIMESTAMPTZ NOT NULL,
    end_at          TIMESTAMPTZ NOT NULL,
    min_volunteers  INTEGER NOT NULL DEFAULT 1,
    max_volunteers  INTEGER NOT NULL DEFAULT 10,
    enrolled_count  INTEGER NOT NULL DEFAULT 0,
    waitlist_count  INTEGER NOT NULL DEFAULT 0,
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
        -- open, full, in_progress, completed, cancelled
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (start_at < end_at)
);

CREATE INDEX idx_shifts_org ON shifts(organisation_id);
CREATE INDEX idx_shifts_opp ON shifts(opportunity_id);
CREATE INDEX idx_shifts_date ON shifts(organisation_id, start_at);
CREATE INDEX idx_shifts_status ON shifts(organisation_id, status, start_at);

-- Shift enrolments (volunteer sign-ups for specific shifts)
CREATE TABLE shift_enrolments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    shift_id        UUID NOT NULL REFERENCES shifts(id) ON DELETE CASCADE,
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'enrolled',
        -- enrolled, waitlisted, confirmed, checked_in, completed, no_show, cancelled
    enrolled_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    confirmed_at    TIMESTAMPTZ,
    checked_in_at   TIMESTAMPTZ,
    checked_out_at  TIMESTAMPTZ,
    cancelled_at    TIMESTAMPTZ,
    cancellation_reason TEXT,
    enrolled_by     UUID REFERENCES users(id),  -- NULL = self-enrolled
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(shift_id, volunteer_id)
);

CREATE INDEX idx_enrol_shift ON shift_enrolments(shift_id);
CREATE INDEX idx_enrol_volunteer ON shift_enrolments(volunteer_id);
CREATE INDEX idx_enrol_status ON shift_enrolments(status);

-- Shift swap requests
CREATE TABLE shift_swap_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    original_enrolment_id UUID NOT NULL REFERENCES shift_enrolments(id),
    requested_by    UUID NOT NULL REFERENCES volunteers(id),
    swap_with_volunteer_id UUID REFERENCES volunteers(id),  -- NULL = open swap
    swap_with_shift_id UUID REFERENCES shifts(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
        -- pending, approved, rejected, expired
    reason          TEXT,
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Waitlist entries
CREATE TABLE waitlist_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    shift_id        UUID NOT NULL REFERENCES shifts(id) ON DELETE CASCADE,
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    position        INTEGER NOT NULL,
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    notified_at     TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    status          VARCHAR(20) NOT NULL DEFAULT 'waiting',
        -- waiting, offered, accepted, expired, cancelled
    UNIQUE(shift_id, volunteer_id)
);
```

### Module 5: Hours Tracking and Time Logging

```sql
-- Volunteer hours log
CREATE TABLE hours_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    shift_id        UUID REFERENCES shifts(id),
    enrolment_id    UUID REFERENCES shift_enrolments(id),
    programme_id    UUID REFERENCES programmes(id),
    opportunity_id  UUID REFERENCES opportunities(id),
    site_id         UUID REFERENCES sites(id),
    clock_in        TIMESTAMPTZ NOT NULL,
    clock_out       TIMESTAMPTZ,
    hours_worked    DECIMAL(6,2),  -- computed or manual
    break_minutes   INTEGER NOT NULL DEFAULT 0,
    entry_method    VARCHAR(30) NOT NULL DEFAULT 'manual',
        -- qr_code, kiosk, mobile_gps, manual, supervisor, system
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
        -- pending, approved, rejected, disputed, amended
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    rejection_reason TEXT,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_hours_org ON hours_log(organisation_id);
CREATE INDEX idx_hours_volunteer ON hours_log(volunteer_id);
CREATE INDEX idx_hours_shift ON hours_log(shift_id);
CREATE INDEX idx_hours_programme ON hours_log(programme_id);
CREATE INDEX idx_hours_date ON hours_log(organisation_id, clock_in);
CREATE INDEX idx_hours_status ON hours_log(organisation_id, status);

-- Hours amendments (for audit trail of corrections)
CREATE TABLE hours_amendments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    hours_log_id    UUID NOT NULL REFERENCES hours_log(id),
    field_changed   VARCHAR(50) NOT NULL,
    old_value       TEXT,
    new_value       TEXT,
    reason          TEXT NOT NULL,
    amended_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_amendments_hours ON hours_amendments(hours_log_id);
```

### Module 6: Compliance, Background Checks, and Waivers

```sql
-- Background check requests and results
CREATE TABLE background_checks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    provider        VARCHAR(100) NOT NULL,
    external_id     VARCHAR(255),
    check_type      VARCHAR(50) NOT NULL,
        -- criminal, sex_offender, driving, credit, identity
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
        -- pending, in_progress, passed, failed, expired, error
    requested_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    result_summary  TEXT,
    result_details  TEXT,  -- encrypted at rest
    requested_by    UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_bgcheck_volunteer ON background_checks(volunteer_id);
CREATE INDEX idx_bgcheck_status ON background_checks(organisation_id, status);

-- Waivers and consent forms
CREATE TABLE waivers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    content         TEXT NOT NULL,  -- waiver text / HTML
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    requires_guardian BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Signed waivers
CREATE TABLE waiver_signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    waiver_id       UUID NOT NULL REFERENCES waivers(id),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    signer_name     VARCHAR(255) NOT NULL,
    signer_email    VARCHAR(255),
    signer_relationship VARCHAR(50),  -- 'self', 'parent', 'guardian'
    signature_data  TEXT,  -- base64 signature image or hash
    ip_address      INET,
    user_agent      TEXT,
    signed_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_waiver_sig_volunteer ON waiver_signatures(volunteer_id);
CREATE INDEX idx_waiver_sig_waiver ON waiver_signatures(waiver_id);

-- Training and certifications
CREATE TABLE certifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    validity_period_days INTEGER,  -- NULL = never expires
    is_required     BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Volunteer certification records
CREATE TABLE volunteer_certifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id) ON DELETE CASCADE,
    certification_id UUID NOT NULL REFERENCES certifications(id),
    earned_at       DATE NOT NULL,
    expires_at      DATE,
    document_url    TEXT,
    verified        BOOLEAN NOT NULL DEFAULT FALSE,
    verified_by     UUID REFERENCES users(id),
    verified_at     TIMESTAMPTZ,
    status          VARCHAR(30) NOT NULL DEFAULT 'active',
        -- active, expired, revoked
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(volunteer_id, certification_id, earned_at)
);

CREATE INDEX idx_vol_cert_vol ON volunteer_certifications(volunteer_id);
CREATE INDEX idx_vol_cert_status ON volunteer_certifications(status, expires_at);
```

### Module 7: Communication

```sql
-- Message templates
CREATE TABLE message_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    channel         VARCHAR(20) NOT NULL,  -- email, sms, push
    subject         TEXT,
    body_template   TEXT NOT NULL,
    variables       TEXT[],  -- list of template variables
    is_system       BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Sent messages log
CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    template_id     UUID REFERENCES message_templates(id),
    channel         VARCHAR(20) NOT NULL,  -- email, sms, push, in_app
    sender_id       UUID REFERENCES users(id),
    subject         TEXT,
    body            TEXT NOT NULL,
    is_bulk         BOOLEAN NOT NULL DEFAULT FALSE,
    bulk_batch_id   UUID,
    status          VARCHAR(30) NOT NULL DEFAULT 'queued',
        -- queued, sent, delivered, failed, bounced
    scheduled_for   TIMESTAMPTZ,
    sent_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_messages_org ON messages(organisation_id);
CREATE INDEX idx_messages_batch ON messages(bulk_batch_id) WHERE bulk_batch_id IS NOT NULL;

-- Message recipients (junction)
CREATE TABLE message_recipients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_id      UUID NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
    volunteer_id    UUID REFERENCES volunteers(id),
    recipient_email VARCHAR(255),
    recipient_phone VARCHAR(30),
    delivery_status VARCHAR(30) NOT NULL DEFAULT 'pending',
        -- pending, delivered, opened, clicked, bounced, failed
    delivered_at    TIMESTAMPTZ,
    opened_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_msg_recip_msg ON message_recipients(message_id);
CREATE INDEX idx_msg_recip_vol ON message_recipients(volunteer_id);

-- Feedback surveys
CREATE TABLE surveys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    questions       JSONB NOT NULL DEFAULT '[]',
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Survey responses
CREATE TABLE survey_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id       UUID NOT NULL REFERENCES surveys(id),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    shift_id        UUID REFERENCES shifts(id),
    answers         JSONB NOT NULL,
    sentiment_score DECIMAL(5,4),  -- AI-computed
    submitted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_survey_resp_survey ON survey_responses(survey_id);
CREATE INDEX idx_survey_resp_vol ON survey_responses(volunteer_id);
```

### Module 8: Recognition and Rewards

```sql
-- Reward point rules
CREATE TABLE point_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    trigger_event   VARCHAR(50) NOT NULL,
        -- shift_completed, hours_milestone, training_completed, feedback_given,
        -- referral, anniversary, custom
    points_awarded  INTEGER NOT NULL,
    conditions      JSONB DEFAULT '{}',  -- e.g., {"min_hours": 4}
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Volunteer point balances
CREATE TABLE volunteer_points (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id) ON DELETE CASCADE,
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    total_earned    INTEGER NOT NULL DEFAULT 0,
    total_redeemed  INTEGER NOT NULL DEFAULT 0,
    current_balance INTEGER NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(volunteer_id, organisation_id)
);

-- Point transactions ledger
CREATE TABLE point_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    point_rule_id   UUID REFERENCES point_rules(id),
    transaction_type VARCHAR(20) NOT NULL,  -- earned, redeemed, adjusted, expired
    points          INTEGER NOT NULL,  -- positive for earned, negative for redeemed
    balance_after   INTEGER NOT NULL,
    reference_type  VARCHAR(50),  -- 'shift', 'milestone', 'reward_redemption'
    reference_id    UUID,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_pt_volunteer ON point_transactions(volunteer_id);
CREATE INDEX idx_pt_org ON point_transactions(organisation_id);

-- Badges and milestones
CREATE TABLE badges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    icon_url        TEXT,
    criteria_type   VARCHAR(50) NOT NULL,
        -- hours_threshold, shifts_threshold, consecutive_shifts,
        -- skills_count, tenure_days, custom
    criteria_value  INTEGER NOT NULL,
    tier            VARCHAR(30),  -- bronze, silver, gold, platinum
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Badges earned by volunteers
CREATE TABLE volunteer_badges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id) ON DELETE CASCADE,
    badge_id        UUID NOT NULL REFERENCES badges(id),
    earned_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    notified        BOOLEAN NOT NULL DEFAULT FALSE,
    UNIQUE(volunteer_id, badge_id)
);

CREATE INDEX idx_vol_badges_vol ON volunteer_badges(volunteer_id);

-- Reward catalogue
CREATE TABLE rewards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    image_url       TEXT,
    points_cost     INTEGER NOT NULL,
    reward_type     VARCHAR(50) NOT NULL,
        -- merchandise, gift_card, certificate, experience, donation_match
    stock_quantity  INTEGER,  -- NULL = unlimited
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Reward redemptions
CREATE TABLE reward_redemptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    reward_id       UUID NOT NULL REFERENCES rewards(id),
    points_spent    INTEGER NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
        -- pending, approved, fulfilled, cancelled
    fulfilled_at    TIMESTAMPTZ,
    shipping_address TEXT,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_redemptions_vol ON reward_redemptions(volunteer_id);
```

### Module 9: CRM Integration

```sql
-- External CRM connections
CREATE TABLE crm_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    crm_type        VARCHAR(50) NOT NULL,
        -- salesforce_npsp, blackbaud, bloomerang, neon_crm, hubspot, custom
    display_name    VARCHAR(255),
    api_endpoint    TEXT,
    auth_type       VARCHAR(30) NOT NULL,  -- oauth2, api_key, basic
    credentials     JSONB NOT NULL DEFAULT '{}',  -- encrypted at rest
    sync_direction  VARCHAR(20) NOT NULL DEFAULT 'bidirectional',
        -- inbound, outbound, bidirectional
    sync_frequency_minutes INTEGER NOT NULL DEFAULT 60,
    last_sync_at    TIMESTAMPTZ,
    last_sync_status VARCHAR(30),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- CRM entity mappings (mapping local records to external CRM records)
CREATE TABLE crm_entity_mappings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    crm_connection_id UUID NOT NULL REFERENCES crm_connections(id) ON DELETE CASCADE,
    local_entity_type VARCHAR(50) NOT NULL,  -- 'volunteer', 'programme', 'hours_log'
    local_entity_id UUID NOT NULL,
    external_entity_type VARCHAR(100) NOT NULL,  -- 'Contact', 'Opportunity', etc.
    external_entity_id VARCHAR(255) NOT NULL,
    last_synced_at  TIMESTAMPTZ,
    sync_status     VARCHAR(30) NOT NULL DEFAULT 'synced',
    sync_error      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(crm_connection_id, local_entity_type, local_entity_id),
    UNIQUE(crm_connection_id, external_entity_type, external_entity_id)
);

CREATE INDEX idx_crm_map_local ON crm_entity_mappings(local_entity_type, local_entity_id);

-- CRM sync log
CREATE TABLE crm_sync_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    crm_connection_id UUID NOT NULL REFERENCES crm_connections(id),
    sync_direction  VARCHAR(20) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    records_processed INTEGER NOT NULL DEFAULT 0,
    records_created INTEGER NOT NULL DEFAULT 0,
    records_updated INTEGER NOT NULL DEFAULT 0,
    records_failed  INTEGER NOT NULL DEFAULT 0,
    errors          JSONB,
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    status          VARCHAR(30) NOT NULL DEFAULT 'running',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Module 10: Audit Trail

```sql
-- Comprehensive audit log
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID REFERENCES users(id),
    actor_type      VARCHAR(30) NOT NULL DEFAULT 'user',
        -- user, system, api, webhook
    action          VARCHAR(50) NOT NULL,
        -- create, update, delete, approve, reject, login, export, etc.
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB,  -- {"field": {"old": ..., "new": ...}}
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partitioned by month for performance
-- CREATE TABLE audit_log ... PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org ON audit_log(organisation_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_user ON audit_log(user_id, created_at DESC);
```

### Module 11: Webhook and API Infrastructure

```sql
-- Webhook subscriptions (outbound)
CREATE TABLE webhook_subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    url             TEXT NOT NULL,
    secret          VARCHAR(255) NOT NULL,
    events          TEXT[] NOT NULL,  -- ['volunteer.created', 'shift.completed', ...]
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    failure_count   INTEGER NOT NULL DEFAULT 0,
    last_triggered_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Webhook delivery log
CREATE TABLE webhook_deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscription_id UUID NOT NULL REFERENCES webhook_subscriptions(id),
    event_type      VARCHAR(100) NOT NULL,
    payload         JSONB NOT NULL,
    response_status INTEGER,
    response_body   TEXT,
    attempt_count   INTEGER NOT NULL DEFAULT 1,
    delivered_at    TIMESTAMPTZ,
    next_retry_at   TIMESTAMPTZ,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- pending, delivered, failed, exhausted
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_webhook_del_sub ON webhook_deliveries(subscription_id);
CREATE INDEX idx_webhook_del_retry ON webhook_deliveries(next_retry_at)
    WHERE status = 'failed';

-- API keys for external access
CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(255) NOT NULL,
    key_hash        VARCHAR(255) NOT NULL UNIQUE,
    key_prefix      VARCHAR(10) NOT NULL,  -- first 8 chars for identification
    scopes          TEXT[] NOT NULL DEFAULT '{}',
    rate_limit_per_minute INTEGER NOT NULL DEFAULT 60,
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Module 12: Application and Onboarding Workflow

```sql
-- Volunteer applications
CREATE TABLE applications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    opportunity_id  UUID REFERENCES opportunities(id),
    volunteer_id    UUID REFERENCES volunteers(id),
    applicant_name  VARCHAR(255) NOT NULL,
    applicant_email VARCHAR(255) NOT NULL,
    applicant_phone VARCHAR(30),
    form_data       JSONB NOT NULL DEFAULT '{}',
    status          VARCHAR(30) NOT NULL DEFAULT 'submitted',
        -- submitted, under_review, approved, rejected, withdrawn
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    rejection_reason TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_applications_org ON applications(organisation_id);
CREATE INDEX idx_applications_opp ON applications(opportunity_id);
CREATE INDEX idx_applications_status ON applications(organisation_id, status);

-- Onboarding checklists
CREATE TABLE onboarding_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    steps           JSONB NOT NULL DEFAULT '[]',
        -- [{"order": 1, "type": "waiver", "waiver_id": "...", "required": true}, ...]
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Volunteer onboarding progress
CREATE TABLE volunteer_onboarding (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL REFERENCES volunteers(id),
    template_id     UUID NOT NULL REFERENCES onboarding_templates(id),
    step_index      INTEGER NOT NULL DEFAULT 0,
    step_statuses   JSONB NOT NULL DEFAULT '{}',
    completed       BOOLEAN NOT NULL DEFAULT FALSE,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_vol_onboard_vol ON volunteer_onboarding(volunteer_id);
```

### Helper Function: Auto-update timestamps

```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all tables with updated_at (example for organisations)
CREATE TRIGGER trg_organisations_updated_at
    BEFORE UPDATE ON organisations
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Repeat for: sites, users, volunteers, programmes, opportunities,
-- shifts, shift_enrolments, hours_log, background_checks, waivers,
-- certifications, volunteer_certifications, messages, rewards,
-- reward_redemptions, crm_connections, crm_entity_mappings,
-- webhook_subscriptions, applications, onboarding_templates,
-- volunteer_onboarding, shift_templates, shift_swap_requests
```

---

## Entity Relationship Summary

```
organisations 1──* sites
organisations 1──* programmes
organisations 1──* opportunities
organisations 1──* volunteers
organisations 1──* shifts
organisations 1──* crm_connections

programmes 1──* opportunities
opportunities 1──* shift_templates
opportunities 1──* shifts
opportunities *──* skills (via opportunity_required_skills)

shifts 1──* shift_enrolments
shifts 1──* waitlist_entries
shift_enrolments 1──* shift_swap_requests
shift_enrolments 1──1 hours_log (optional)

volunteers 1──* shift_enrolments
volunteers 1──* hours_log
volunteers *──* skills (via volunteer_skills)
volunteers 1──* volunteer_availability
volunteers 1──* volunteer_certifications
volunteers 1──* background_checks
volunteers 1──* waiver_signatures
volunteers 1──* applications
volunteers 1──* volunteer_badges
volunteers 1──1 volunteer_points
volunteers 1──* point_transactions
volunteers 1──* reward_redemptions
volunteers 1──* survey_responses
volunteers 1──* message_recipients

users 1──* user_organisation_roles
```

---

## Pros and Cons

### Pros

1. **Maximum data integrity** — Foreign keys, constraints, and check constraints enforce referential integrity at the database level. A volunteer cannot be enrolled in a non-existent shift; hours cannot be logged without a valid volunteer reference. This is critical for grant-reporting compliance where data accuracy is non-negotiable.

2. **Mature tooling ecosystem** — PostgreSQL has the broadest ecosystem of ORMs (Prisma, Drizzle, SQLAlchemy, TypeORM), migration tools (Flyway, Liquibase, Alembic), monitoring (pganalyze, Datadog), and backup solutions. Every developer knows relational schemas.

3. **Complex query flexibility** — SQL window functions, CTEs, and aggregations make it straightforward to build the custom reports that funders demand (hours by programme by grant period, volunteer retention cohort analysis, site utilisation). No need for a separate analytics database at moderate scale.

4. **ACID compliance** — Multi-table transactions (e.g., approving hours + updating point balance + creating audit entry) are atomic. This prevents the partial-state bugs that plague eventually-consistent architectures.

5. **Proven at scale** — PostgreSQL comfortably handles millions of rows per table with proper indexing. Organisations with 50,000+ volunteers and years of shift history will not outgrow this model.

6. **Row-Level Security (RLS)** — PostgreSQL's native RLS policies can enforce multi-tenant data isolation at the database level, providing defence-in-depth beyond application logic.

### Cons

1. **Schema rigidity** — Every new field requires an ALTER TABLE migration. When different organisations want different custom fields on volunteers or opportunities, the schema either grows wide with nullable columns or requires an EAV (entity-attribute-value) pattern that adds complexity.

2. **N+1 query risk** — Deep entity graphs (volunteer -> enrolments -> shifts -> opportunities -> programmes) can produce expensive joins or ORM-generated N+1 queries. Requires careful query design and eager-loading strategies.

3. **Limited flexibility for variable data** — Survey questions, application form fields, onboarding checklist steps, and point rule conditions all vary by organisation. This schema uses JSONB for those cases, partially compromising the normalised model.

4. **Horizontal scaling complexity** — PostgreSQL scales vertically well but horizontal sharding (e.g., by organisation_id) requires significant application-level changes or tools like Citus. For very large multi-tenant deployments (10,000+ organisations), this becomes a concern.

5. **Skills matching limitations** — Complex graph-traversal queries for AI-powered volunteer-to-shift matching (considering skills, location proximity, historical reliability, and availability overlap) are possible in SQL but verbose and slower than purpose-built graph or vector stores.

6. **Event history gaps** — Without explicit event tracking, reconstructing the full history of a volunteer's lifecycle (applied, screened, trained, assigned, no-showed, re-engaged) requires joining across multiple tables and interpreting timestamp columns.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ with `pgcrypto`, `earthdistance`, `pg_trgm` extensions |
| Connection pooling | PgBouncer or Supabase Supavisor |
| Migrations | Flyway or golang-migrate for CI/CD pipeline compatibility |
| ORM | Drizzle ORM (TypeScript) or SQLAlchemy (Python) |
| Full-text search | PostgreSQL `tsvector` + `GIN` indexes for opportunity search |
| Geospatial | PostGIS extension for distance-based volunteer-to-shift matching |
| Caching | Redis for session data, shift availability counts, and API rate limiting |
| Backup | pg_basebackup with WAL archiving to S3; point-in-time recovery |
| Monitoring | pganalyze or pg_stat_statements for query performance |

---

## Migration and Scaling Considerations

### Migration Path

1. **Phase 1 (MVP)**: Deploy the core modules (organisations, volunteers, opportunities, shifts, shift_enrolments, hours_log, audit_log). Target: 10 organisations, 5,000 volunteers.

2. **Phase 2 (v1.1)**: Add compliance modules (background_checks, waivers, certifications), communication (messages, surveys), and recognition (points, badges, rewards). Add CRM integration tables.

3. **Phase 3 (Scale)**: Partition `audit_log`, `hours_log`, `messages`, and `webhook_deliveries` by date range. Add read replicas for reporting queries.

### Scaling Strategy

- **Vertical first**: PostgreSQL on a 16-core, 64GB instance handles millions of volunteers with proper indexing. This covers 99% of deployments.
- **Read replicas**: Route reporting queries (dashboards, grant reports, analytics) to read replicas to protect write performance.
- **Table partitioning**: Partition `audit_log` and `hours_log` by month using PostgreSQL native partitioning. Archive partitions older than the retention period to cold storage.
- **Connection pooling**: PgBouncer in transaction mode with 20-50 server connections serves thousands of concurrent API requests.
- **Citus extension**: For true multi-tenant horizontal scaling (sharding by `organisation_id`), the Citus extension provides transparent distributed queries without application changes.

### Data Retention

- Active volunteer data: retained indefinitely (or per GDPR/CCPA data subject requests).
- Audit log: 7 years minimum for grant compliance; partition and archive to S3 after 2 years.
- Hours log: retained indefinitely for volunteer transcripts; archived to cold storage after 5 years.
- Message delivery logs: 90-day retention, then purge.
- Webhook delivery logs: 30-day retention, then purge.

---

## Summary

The normalized relational model is the safest, most predictable choice for a volunteer management platform. It aligns with the domain's core requirement for data accuracy (grant reporting, compliance auditing), provides the query flexibility needed for custom reports, and leverages PostgreSQL's mature ecosystem. The main trade-off is schema rigidity for variable data (custom fields, flexible forms), which this design mitigates with targeted JSONB columns. For organisations managing up to 100,000 volunteers with standard reporting needs, this model requires no exotic infrastructure and can be operated by a small engineering team.
