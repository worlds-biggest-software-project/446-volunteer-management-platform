# Data Model Suggestion 2: Event-Sourced / CQRS Model

> Project: 446 – Volunteer Management Platform
> Pattern: Event Sourcing with Command-Query Responsibility Segregation (CQRS)
> Database: PostgreSQL (event store) + PostgreSQL or Redis (read models)

---

## Overview

This model stores every state change in the volunteer management platform as an immutable, append-only event. Instead of updating a "volunteer" row when their status changes, the system appends a `VolunteerStatusChanged` event. The current state is derived by replaying events. Separate read-model projections are maintained for efficient querying.

This architecture is particularly well suited to volunteer management because:

- **Audit trails are a first-class concern.** Grant funders and compliance teams need tamper-proof logs of hours approvals, background check outcomes, and waiver signatures. Event sourcing provides this by design rather than as an afterthought.
- **The volunteer lifecycle is inherently event-driven.** A volunteer applies, gets screened, onboards, signs up for shifts, checks in, logs hours, earns badges, and eventually churns or converts to a donor. Each transition is a discrete event.
- **AI/ML models need historical data.** Churn prediction and volunteer-to-shift matching models train on historical behavioural sequences, which event sourcing naturally preserves.
- **Undo and correction are common.** Hours get amended, shift assignments get swapped, background checks get re-run. Event sourcing handles corrections as compensating events rather than destructive updates.

---

## Event Store Schema

### Core Event Store Tables

```sql
-- The central event store: append-only, immutable
CREATE TABLE events (
    global_position   BIGSERIAL PRIMARY KEY,
    stream_id         VARCHAR(255) NOT NULL,
    stream_position   INTEGER NOT NULL,
    event_type        VARCHAR(255) NOT NULL,
    data              JSONB NOT NULL,
    metadata          JSONB NOT NULL DEFAULT '{}',
    organisation_id   UUID NOT NULL,
    correlation_id    UUID,
    causation_id      UUID,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(stream_id, stream_position)
);

-- Prevent any UPDATE or DELETE on the events table
CREATE RULE no_update_events AS ON UPDATE TO events DO INSTEAD NOTHING;
CREATE RULE no_delete_events AS ON DELETE TO events DO INSTEAD NOTHING;

-- Primary query patterns
CREATE INDEX idx_events_stream ON events(stream_id, stream_position);
CREATE INDEX idx_events_type ON events(event_type, global_position);
CREATE INDEX idx_events_org ON events(organisation_id, global_position);
CREATE INDEX idx_events_correlation ON events(correlation_id) WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_events_created ON events(created_at);

-- Event store snapshots (for aggregates with long event histories)
CREATE TABLE snapshots (
    stream_id         VARCHAR(255) NOT NULL,
    stream_position   INTEGER NOT NULL,
    snapshot_data     JSONB NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY(stream_id, stream_position)
);

-- Subscription checkpoints (for projections and event handlers)
CREATE TABLE subscription_checkpoints (
    subscription_id   VARCHAR(255) PRIMARY KEY,
    last_position     BIGINT NOT NULL DEFAULT 0,
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Dead letter queue for failed event processing
CREATE TABLE dead_letter_events (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscription_id   VARCHAR(255) NOT NULL,
    global_position   BIGINT NOT NULL,
    event_type        VARCHAR(255) NOT NULL,
    event_data        JSONB NOT NULL,
    error_message     TEXT NOT NULL,
    error_stack       TEXT,
    retry_count       INTEGER NOT NULL DEFAULT 0,
    max_retries       INTEGER NOT NULL DEFAULT 5,
    next_retry_at     TIMESTAMPTZ,
    status            VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Stream Naming Conventions

```
Stream ID Format: {aggregate_type}-{aggregate_id}

Examples:
  volunteer-550e8400-e29b-41d4-a716-446655440000
  shift-7c9e6679-7425-40de-944b-e07fc1f90ae7
  organisation-f47ac10b-58cc-4372-a567-0e02b2c3d479
  programme-6ba7b810-9dad-11d1-80b4-00c04fd430c8
  hours_entry-6ba7b814-9dad-11d1-80b4-00c04fd430c8
  application-6ba7b815-9dad-11d1-80b4-00c04fd430c8
```

---

## Event Type Catalogue

### Volunteer Lifecycle Events

```typescript
// Registration and Profile
VolunteerRegistered {
  volunteer_id: UUID
  organisation_id: UUID
  first_name: string
  last_name: string
  email: string
  phone?: string
  date_of_birth?: date
  source: 'self_registration' | 'coordinator_added' | 'application' | 'import'
}

VolunteerProfileUpdated {
  volunteer_id: UUID
  changes: Record<string, { old: any, new: any }>
}

VolunteerStatusChanged {
  volunteer_id: UUID
  old_status: string
  new_status: string  // applicant, pending_screening, active, inactive, suspended, archived
  reason?: string
  changed_by?: UUID
}

VolunteerSkillAdded {
  volunteer_id: UUID
  skill_id: UUID
  skill_name: string
  proficiency: 'beginner' | 'intermediate' | 'advanced' | 'expert'
}

VolunteerSkillRemoved {
  volunteer_id: UUID
  skill_id: UUID
  skill_name: string
}

VolunteerSkillVerified {
  volunteer_id: UUID
  skill_id: UUID
  verified_by: UUID
}

VolunteerAvailabilitySet {
  volunteer_id: UUID
  availability: Array<{
    day_of_week: number
    start_time: string
    end_time: string
  }>
}

VolunteerDeactivated {
  volunteer_id: UUID
  reason: string
  deactivated_by?: UUID
}

VolunteerReactivated {
  volunteer_id: UUID
  reactivated_by?: UUID
}
```

### Application and Onboarding Events

```typescript
ApplicationSubmitted {
  application_id: UUID
  volunteer_id?: UUID
  organisation_id: UUID
  opportunity_id?: UUID
  applicant_name: string
  applicant_email: string
  form_data: Record<string, any>
}

ApplicationReviewed {
  application_id: UUID
  decision: 'approved' | 'rejected'
  reviewed_by: UUID
  reason?: string
}

OnboardingStarted {
  volunteer_id: UUID
  template_id: UUID
  steps: Array<{ order: number, type: string, required: boolean }>
}

OnboardingStepCompleted {
  volunteer_id: UUID
  template_id: UUID
  step_index: number
  step_type: string
}

OnboardingCompleted {
  volunteer_id: UUID
  template_id: UUID
  completed_at: timestamp
}
```

### Scheduling Events

```typescript
ShiftCreated {
  shift_id: UUID
  organisation_id: UUID
  opportunity_id: UUID
  site_id?: UUID
  title: string
  start_at: timestamp
  end_at: timestamp
  min_volunteers: number
  max_volunteers: number
}

ShiftUpdated {
  shift_id: UUID
  changes: Record<string, { old: any, new: any }>
}

ShiftCancelled {
  shift_id: UUID
  reason: string
  cancelled_by: UUID
}

VolunteerEnrolledInShift {
  shift_id: UUID
  volunteer_id: UUID
  enrolled_by?: UUID  // null = self-enrolled
  enrolment_method: 'self_service' | 'coordinator_assigned' | 'ai_recommended'
}

VolunteerRemovedFromShift {
  shift_id: UUID
  volunteer_id: UUID
  reason: string
  removed_by?: UUID
}

VolunteerWaitlisted {
  shift_id: UUID
  volunteer_id: UUID
  position: number
}

VolunteerPromotedFromWaitlist {
  shift_id: UUID
  volunteer_id: UUID
  previous_position: number
}

ShiftSwapRequested {
  swap_id: UUID
  original_shift_id: UUID
  requesting_volunteer_id: UUID
  target_volunteer_id?: UUID
  target_shift_id?: UUID
}

ShiftSwapApproved {
  swap_id: UUID
  approved_by: UUID
}

ShiftSwapRejected {
  swap_id: UUID
  rejected_by: UUID
  reason: string
}

VolunteerCheckedIn {
  shift_id: UUID
  volunteer_id: UUID
  check_in_method: 'qr_code' | 'kiosk' | 'mobile_gps' | 'manual'
  checked_in_at: timestamp
  location?: { latitude: number, longitude: number }
}

VolunteerCheckedOut {
  shift_id: UUID
  volunteer_id: UUID
  checked_out_at: timestamp
}
```

### Hours Tracking Events

```typescript
HoursEntryCreated {
  entry_id: UUID
  volunteer_id: UUID
  organisation_id: UUID
  shift_id?: UUID
  programme_id?: UUID
  clock_in: timestamp
  clock_out?: timestamp
  hours_worked?: number
  entry_method: 'qr_code' | 'kiosk' | 'mobile_gps' | 'manual' | 'supervisor'
}

HoursEntrySubmittedForApproval {
  entry_id: UUID
  volunteer_id: UUID
  hours_worked: number
}

HoursEntryApproved {
  entry_id: UUID
  approved_by: UUID
  final_hours: number
}

HoursEntryRejected {
  entry_id: UUID
  rejected_by: UUID
  reason: string
}

HoursEntryAmended {
  entry_id: UUID
  field_changed: string
  old_value: any
  new_value: any
  reason: string
  amended_by: UUID
}
```

### Compliance Events

```typescript
BackgroundCheckRequested {
  check_id: UUID
  volunteer_id: UUID
  check_type: string
  provider: string
  requested_by: UUID
}

BackgroundCheckCompleted {
  check_id: UUID
  volunteer_id: UUID
  result: 'passed' | 'failed'
  expires_at?: timestamp
}

WaiverSigned {
  waiver_id: UUID
  volunteer_id: UUID
  signer_name: string
  signer_relationship: 'self' | 'parent' | 'guardian'
  ip_address: string
  signed_at: timestamp
}

CertificationEarned {
  volunteer_id: UUID
  certification_id: UUID
  certification_name: string
  earned_at: date
  expires_at?: date
}

CertificationExpired {
  volunteer_id: UUID
  certification_id: UUID
  expired_at: date
}

CertificationVerified {
  volunteer_id: UUID
  certification_id: UUID
  verified_by: UUID
}
```

### Recognition and Rewards Events

```typescript
PointsEarned {
  volunteer_id: UUID
  points: number
  rule_id: UUID
  trigger_event: string
  reference_type: string
  reference_id: UUID
  balance_after: number
}

PointsRedeemed {
  volunteer_id: UUID
  points: number
  reward_id: UUID
  reward_name: string
  balance_after: number
}

BadgeEarned {
  volunteer_id: UUID
  badge_id: UUID
  badge_name: string
  criteria_met: string
}

MilestoneReached {
  volunteer_id: UUID
  milestone_type: 'hours' | 'shifts' | 'tenure' | 'anniversary'
  milestone_value: number
  description: string
}
```

### Communication Events

```typescript
MessageSent {
  message_id: UUID
  organisation_id: UUID
  channel: 'email' | 'sms' | 'push' | 'in_app'
  recipient_volunteer_id: UUID
  subject?: string
  template_id?: UUID
  is_bulk: boolean
}

MessageDelivered {
  message_id: UUID
  delivered_at: timestamp
}

MessageOpened {
  message_id: UUID
  opened_at: timestamp
}

FeedbackSubmitted {
  survey_id: UUID
  volunteer_id: UUID
  shift_id?: UUID
  answers: Record<string, any>
  sentiment_score?: number
}
```

### CRM Integration Events

```typescript
CRMSyncInitiated {
  connection_id: UUID
  sync_direction: 'inbound' | 'outbound'
  entity_types: string[]
}

CRMEntityMapped {
  connection_id: UUID
  local_entity_type: string
  local_entity_id: UUID
  external_entity_type: string
  external_entity_id: string
}

CRMSyncCompleted {
  connection_id: UUID
  records_processed: number
  records_created: number
  records_updated: number
  records_failed: number
}

CRMSyncFailed {
  connection_id: UUID
  error_message: string
  failed_records: Array<{ entity_id: string, error: string }>
}

DonorConversionIdentified {
  volunteer_id: UUID
  conversion_score: number
  signals: string[]
  recommended_action: string
}
```

---

## Read Model Projections

### Projection 1: Volunteer Profile (Materialised View)

```sql
-- Rebuilt by replaying all events for a given volunteer stream
CREATE TABLE rm_volunteers (
    id                  UUID PRIMARY KEY,
    organisation_id     UUID NOT NULL,
    first_name          VARCHAR(100) NOT NULL,
    last_name           VARCHAR(100) NOT NULL,
    email               VARCHAR(255),
    phone               VARCHAR(30),
    date_of_birth       DATE,
    is_minor            BOOLEAN NOT NULL DEFAULT FALSE,
    status              VARCHAR(30) NOT NULL,
    address_city        VARCHAR(100),
    address_state       VARCHAR(100),
    address_postal_code VARCHAR(20),
    latitude            DECIMAL(10,7),
    longitude           DECIMAL(10,7),
    skills              JSONB NOT NULL DEFAULT '[]',
    certifications      JSONB NOT NULL DEFAULT '[]',
    availability        JSONB NOT NULL DEFAULT '[]',
    total_hours         DECIMAL(10,2) NOT NULL DEFAULT 0,
    total_shifts        INTEGER NOT NULL DEFAULT 0,
    approved_hours      DECIMAL(10,2) NOT NULL DEFAULT 0,
    reliability_score   DECIMAL(5,4),
    churn_risk_score    DECIMAL(5,4),
    donor_conversion_score DECIMAL(5,4),
    points_balance      INTEGER NOT NULL DEFAULT 0,
    badges_earned       JSONB NOT NULL DEFAULT '[]',
    onboarding_status   VARCHAR(30),
    background_check_status VARCHAR(30),
    first_shift_at      TIMESTAMPTZ,
    last_shift_at       TIMESTAMPTZ,
    last_event_position BIGINT NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_vol_org ON rm_volunteers(organisation_id);
CREATE INDEX idx_rm_vol_status ON rm_volunteers(organisation_id, status);
CREATE INDEX idx_rm_vol_name ON rm_volunteers(organisation_id, last_name, first_name);
CREATE INDEX idx_rm_vol_email ON rm_volunteers(email);
```

### Projection 2: Shift Schedule Board

```sql
CREATE TABLE rm_shifts (
    id                UUID PRIMARY KEY,
    organisation_id   UUID NOT NULL,
    opportunity_id    UUID NOT NULL,
    opportunity_title VARCHAR(255),
    site_id           UUID,
    site_name         VARCHAR(255),
    programme_id      UUID,
    programme_name    VARCHAR(255),
    title             VARCHAR(255),
    start_at          TIMESTAMPTZ NOT NULL,
    end_at            TIMESTAMPTZ NOT NULL,
    min_volunteers    INTEGER NOT NULL,
    max_volunteers    INTEGER NOT NULL,
    enrolled_count    INTEGER NOT NULL DEFAULT 0,
    checked_in_count  INTEGER NOT NULL DEFAULT 0,
    waitlist_count    INTEGER NOT NULL DEFAULT 0,
    status            VARCHAR(30) NOT NULL,
    enrolled_volunteers JSONB NOT NULL DEFAULT '[]',
    waitlisted_volunteers JSONB NOT NULL DEFAULT '[]',
    last_event_position BIGINT NOT NULL,
    updated_at        TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_shifts_org ON rm_shifts(organisation_id);
CREATE INDEX idx_rm_shifts_date ON rm_shifts(organisation_id, start_at);
CREATE INDEX idx_rm_shifts_status ON rm_shifts(organisation_id, status);
CREATE INDEX idx_rm_shifts_opp ON rm_shifts(opportunity_id);
```

### Projection 3: Hours Report View

```sql
CREATE TABLE rm_hours_report (
    id                UUID PRIMARY KEY,
    organisation_id   UUID NOT NULL,
    volunteer_id      UUID NOT NULL,
    volunteer_name    VARCHAR(255) NOT NULL,
    programme_id      UUID,
    programme_name    VARCHAR(255),
    opportunity_id    UUID,
    opportunity_title VARCHAR(255),
    site_id           UUID,
    site_name         VARCHAR(255),
    shift_id          UUID,
    clock_in          TIMESTAMPTZ NOT NULL,
    clock_out         TIMESTAMPTZ,
    hours_worked      DECIMAL(6,2),
    entry_method      VARCHAR(30) NOT NULL,
    status            VARCHAR(30) NOT NULL,
    approved_by_name  VARCHAR(255),
    approved_at       TIMESTAMPTZ,
    grant_code        VARCHAR(100),
    last_event_position BIGINT NOT NULL,
    updated_at        TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_hours_org ON rm_hours_report(organisation_id);
CREATE INDEX idx_rm_hours_vol ON rm_hours_report(volunteer_id);
CREATE INDEX idx_rm_hours_prog ON rm_hours_report(programme_id);
CREATE INDEX idx_rm_hours_date ON rm_hours_report(organisation_id, clock_in);
CREATE INDEX idx_rm_hours_grant ON rm_hours_report(grant_code) WHERE grant_code IS NOT NULL;
```

### Projection 4: Compliance Dashboard

```sql
CREATE TABLE rm_compliance_status (
    volunteer_id              UUID PRIMARY KEY,
    organisation_id           UUID NOT NULL,
    volunteer_name            VARCHAR(255) NOT NULL,
    volunteer_status          VARCHAR(30) NOT NULL,
    background_check_status   VARCHAR(30),
    background_check_expires  TIMESTAMPTZ,
    waiver_signed             BOOLEAN NOT NULL DEFAULT FALSE,
    waiver_signed_at          TIMESTAMPTZ,
    waiver_expires_at         TIMESTAMPTZ,
    certifications_current    INTEGER NOT NULL DEFAULT 0,
    certifications_expired    INTEGER NOT NULL DEFAULT 0,
    certifications_detail     JSONB NOT NULL DEFAULT '[]',
    onboarding_completed      BOOLEAN NOT NULL DEFAULT FALSE,
    onboarding_step           INTEGER,
    onboarding_total_steps    INTEGER,
    is_fully_compliant        BOOLEAN NOT NULL DEFAULT FALSE,
    last_event_position       BIGINT NOT NULL,
    updated_at                TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_compliance_org ON rm_compliance_status(organisation_id);
CREATE INDEX idx_rm_compliance_noncompliant ON rm_compliance_status(organisation_id, is_fully_compliant)
    WHERE is_fully_compliant = FALSE;
```

### Projection 5: Recognition Leaderboard

```sql
CREATE TABLE rm_leaderboard (
    volunteer_id      UUID NOT NULL,
    organisation_id   UUID NOT NULL,
    volunteer_name    VARCHAR(255) NOT NULL,
    total_hours       DECIMAL(10,2) NOT NULL DEFAULT 0,
    total_shifts      INTEGER NOT NULL DEFAULT 0,
    points_balance    INTEGER NOT NULL DEFAULT 0,
    points_lifetime   INTEGER NOT NULL DEFAULT 0,
    badges_count      INTEGER NOT NULL DEFAULT 0,
    badges            JSONB NOT NULL DEFAULT '[]',
    streak_current    INTEGER NOT NULL DEFAULT 0,  -- consecutive weeks active
    streak_longest    INTEGER NOT NULL DEFAULT 0,
    rank_by_hours     INTEGER,
    rank_by_points    INTEGER,
    last_event_position BIGINT NOT NULL,
    updated_at        TIMESTAMPTZ NOT NULL,
    PRIMARY KEY(volunteer_id, organisation_id)
);

CREATE INDEX idx_rm_leader_org ON rm_leaderboard(organisation_id);
CREATE INDEX idx_rm_leader_hours ON rm_leaderboard(organisation_id, total_hours DESC);
CREATE INDEX idx_rm_leader_points ON rm_leaderboard(organisation_id, points_lifetime DESC);
```

### Projection 6: AI/ML Feature Store

```sql
-- Flattened, denormalized view optimised for ML model training
CREATE TABLE rm_ml_volunteer_features (
    volunteer_id          UUID PRIMARY KEY,
    organisation_id       UUID NOT NULL,
    days_since_registration INTEGER,
    days_since_last_shift  INTEGER,
    total_hours_30d       DECIMAL(8,2),
    total_hours_90d       DECIMAL(8,2),
    total_hours_lifetime  DECIMAL(10,2),
    shifts_30d            INTEGER,
    shifts_90d            INTEGER,
    shifts_lifetime       INTEGER,
    no_show_count_30d     INTEGER,
    no_show_count_lifetime INTEGER,
    no_show_rate          DECIMAL(5,4),
    cancellation_count_30d INTEGER,
    cancellation_rate     DECIMAL(5,4),
    avg_hours_per_shift   DECIMAL(6,2),
    skills_count          INTEGER,
    certifications_count  INTEGER,
    badges_count          INTEGER,
    points_balance        INTEGER,
    points_earned_30d     INTEGER,
    feedback_count        INTEGER,
    avg_feedback_sentiment DECIMAL(5,4),
    messages_received_30d INTEGER,
    messages_opened_30d   INTEGER,
    message_open_rate     DECIMAL(5,4),
    unique_sites_visited  INTEGER,
    unique_programmes     INTEGER,
    referrals_made        INTEGER,
    churn_risk_score      DECIMAL(5,4),
    donor_conversion_score DECIMAL(5,4),
    last_computed_at      TIMESTAMPTZ NOT NULL,
    last_event_position   BIGINT NOT NULL
);

CREATE INDEX idx_rm_ml_org ON rm_ml_volunteer_features(organisation_id);
CREATE INDEX idx_rm_ml_churn ON rm_ml_volunteer_features(churn_risk_score DESC);
```

---

## Command Handlers (Write Side)

### Example: Enrol Volunteer in Shift

```typescript
// Command
interface EnrolVolunteerInShift {
  shiftId: string;
  volunteerId: string;
  enrolledBy?: string;
  enrolmentMethod: 'self_service' | 'coordinator_assigned' | 'ai_recommended';
}

// Command Handler
async function handleEnrolVolunteerInShift(
  command: EnrolVolunteerInShift,
  eventStore: EventStore
): Promise<void> {
  // 1. Load shift aggregate from events
  const shiftEvents = await eventStore.loadStream(`shift-${command.shiftId}`);
  const shiftState = rebuildShiftState(shiftEvents);

  // 2. Load volunteer aggregate to check eligibility
  const volunteerEvents = await eventStore.loadStream(`volunteer-${command.volunteerId}`);
  const volunteerState = rebuildVolunteerState(volunteerEvents);

  // 3. Business rule validation
  if (shiftState.status === 'cancelled') {
    throw new Error('Cannot enrol in a cancelled shift');
  }
  if (volunteerState.status !== 'active') {
    throw new Error('Volunteer must be in active status');
  }
  if (shiftState.enrolledVolunteers.includes(command.volunteerId)) {
    throw new Error('Volunteer already enrolled in this shift');
  }

  // 4. Check capacity
  if (shiftState.enrolledCount >= shiftState.maxVolunteers) {
    // Emit waitlist event instead
    await eventStore.appendToStream(`shift-${command.shiftId}`, shiftState.version, {
      type: 'VolunteerWaitlisted',
      data: {
        shift_id: command.shiftId,
        volunteer_id: command.volunteerId,
        position: shiftState.waitlistCount + 1,
      },
    });
    return;
  }

  // 5. Check required skills
  const missingSkills = shiftState.requiredSkills.filter(
    (s) => !volunteerState.skills.some((vs) => vs.skill_id === s.skill_id)
  );
  if (missingSkills.some((s) => s.is_mandatory)) {
    throw new Error('Volunteer lacks mandatory skills for this shift');
  }

  // 6. Append event (with optimistic concurrency via stream version)
  await eventStore.appendToStream(`shift-${command.shiftId}`, shiftState.version, {
    type: 'VolunteerEnrolledInShift',
    data: {
      shift_id: command.shiftId,
      volunteer_id: command.volunteerId,
      enrolled_by: command.enrolledBy,
      enrolment_method: command.enrolmentMethod,
    },
  });
}
```

### Example: Approve Hours Entry

```typescript
interface ApproveHoursEntry {
  entryId: string;
  approvedBy: string;
  finalHours?: number;
}

async function handleApproveHoursEntry(
  command: ApproveHoursEntry,
  eventStore: EventStore
): Promise<void> {
  const events = await eventStore.loadStream(`hours_entry-${command.entryId}`);
  const state = rebuildHoursEntryState(events);

  if (state.status !== 'pending') {
    throw new Error(`Hours entry is in ${state.status} status, cannot approve`);
  }

  const finalHours = command.finalHours ?? state.hoursWorked;

  // Append approval event
  await eventStore.appendToStream(`hours_entry-${command.entryId}`, state.version, {
    type: 'HoursEntryApproved',
    data: {
      entry_id: command.entryId,
      approved_by: command.approvedBy,
      final_hours: finalHours,
    },
  });

  // Also emit points event on the volunteer stream
  // (handled by a process manager / saga that subscribes to HoursEntryApproved)
}
```

---

## Event Processing Pipeline

### Projection Updater Architecture

```
┌─────────────┐    ┌──────────────────┐    ┌─────────────────────┐
│  Command     │───>│   Event Store    │───>│  Event Bus          │
│  Handler     │    │  (PostgreSQL)    │    │  (pg_notify or      │
└─────────────┘    └──────────────────┘    │   message broker)   │
                                           └─────────┬───────────┘
                                                     │
                    ┌────────────────────────────────┬┴──────────────────┐
                    │                                │                   │
              ┌─────▼──────┐               ┌────────▼──────┐   ┌───────▼────────┐
              │ Volunteer  │               │  Shift Board  │   │  ML Feature    │
              │ Profile    │               │  Projection   │   │  Store         │
              │ Projection │               │               │   │  Projection    │
              └─────┬──────┘               └────────┬──────┘   └───────┬────────┘
                    │                                │                  │
              ┌─────▼──────┐               ┌────────▼──────┐   ┌──────▼─────────┐
              │rm_volunteers│              │  rm_shifts    │   │rm_ml_volunteer │
              │  (PG table)│               │  (PG table)   │   │_features (PG)  │
              └────────────┘               └───────────────┘   └────────────────┘
```

### Notification Mechanism

```sql
-- Use PostgreSQL LISTEN/NOTIFY for lightweight event notification
CREATE OR REPLACE FUNCTION notify_new_event()
RETURNS TRIGGER AS $$
BEGIN
    PERFORM pg_notify(
        'new_event',
        json_build_object(
            'global_position', NEW.global_position,
            'stream_id', NEW.stream_id,
            'event_type', NEW.event_type,
            'organisation_id', NEW.organisation_id
        )::text
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_notify_new_event
    AFTER INSERT ON events
    FOR EACH ROW EXECUTE FUNCTION notify_new_event();
```

### Process Managers (Sagas)

```typescript
// Example: When hours are approved, automatically award points
class HoursApprovalPointsSaga {
  async handle(event: HoursEntryApproved, eventStore: EventStore) {
    // Look up applicable point rules for this organisation
    const rules = await this.pointRuleRepository.findByTrigger(
      event.organisation_id,
      'shift_completed'
    );

    for (const rule of rules) {
      if (this.evaluateConditions(rule.conditions, event)) {
        const volunteerStream = `volunteer-${event.data.volunteer_id}`;
        // We don't need optimistic locking here since points are additive
        await eventStore.appendToStream(volunteerStream, null, {
          type: 'PointsEarned',
          data: {
            volunteer_id: event.data.volunteer_id,
            points: rule.points_awarded,
            rule_id: rule.id,
            trigger_event: 'shift_completed',
            reference_type: 'hours_entry',
            reference_id: event.data.entry_id,
          },
          metadata: {
            causation_id: event.global_position,
          },
        });
      }
    }
  }
}

// Example: When a volunteer checks in, check for milestone badges
class MilestoneBadgeSaga {
  async handle(event: VolunteerCheckedIn, eventStore: EventStore) {
    // Rebuild volunteer state to check milestones
    const volunteerEvents = await eventStore.loadStream(
      `volunteer-${event.data.volunteer_id}`
    );
    const state = rebuildVolunteerState(volunteerEvents);

    const totalShifts = state.totalShifts + 1; // including this one

    // Check shift count milestones: 10, 25, 50, 100, 250, 500
    const milestones = [10, 25, 50, 100, 250, 500];
    for (const milestone of milestones) {
      if (totalShifts === milestone && !state.milestonesReached.includes(`shifts_${milestone}`)) {
        await eventStore.appendToStream(`volunteer-${event.data.volunteer_id}`, null, {
          type: 'MilestoneReached',
          data: {
            volunteer_id: event.data.volunteer_id,
            milestone_type: 'shifts',
            milestone_value: milestone,
            description: `Completed ${milestone} volunteer shifts`,
          },
        });
      }
    }
  }
}
```

---

## Reference Data (Non-Event-Sourced)

Some entities are pure reference data and do not benefit from event sourcing. These use standard CRUD tables:

```sql
-- These are configuration/reference tables, not event-sourced
CREATE TABLE ref_organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_skills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID REFERENCES ref_organisations(id),
    name            VARCHAR(255) NOT NULL,
    category        VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_certifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES ref_organisations(id),
    name            VARCHAR(255) NOT NULL,
    validity_days   INTEGER,
    is_required     BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_badges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES ref_organisations(id),
    name            VARCHAR(255) NOT NULL,
    criteria_type   VARCHAR(50) NOT NULL,
    criteria_value  INTEGER NOT NULL,
    tier            VARCHAR(30),
    icon_url        TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_point_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES ref_organisations(id),
    name            VARCHAR(255) NOT NULL,
    trigger_event   VARCHAR(50) NOT NULL,
    points_awarded  INTEGER NOT NULL,
    conditions      JSONB DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES ref_organisations(id),
    name            VARCHAR(255) NOT NULL,
    latitude        DECIMAL(10,7),
    longitude       DECIMAL(10,7),
    timezone        VARCHAR(50),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_message_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES ref_organisations(id),
    name            VARCHAR(255) NOT NULL,
    channel         VARCHAR(20) NOT NULL,
    subject         TEXT,
    body_template   TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_waivers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES ref_organisations(id),
    name            VARCHAR(255) NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    content         TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## Pros and Cons

### Pros

1. **Built-in audit trail** — The event store IS the audit trail. Every state change to a volunteer, shift, or hours entry is permanently recorded with timestamp, causation chain, and full context. Grant funders get tamper-proof records without any additional audit table maintenance. This is the single most compelling advantage for a compliance-heavy domain.

2. **Complete behavioural history for AI/ML** — Churn prediction models need sequences of events (attendance declining, feedback sentiment dropping, message open rates falling). Event sourcing preserves exactly these time-series behavioural signals. The ML feature store projection can be rebuilt with new features at any time by replaying events.

3. **Temporal queries natively** — "What was this volunteer's status on March 15th?" or "How many volunteers were enrolled in this shift before the change?" are trivial to answer by replaying events up to a point in time. In a CRUD model, these questions require separate history tables.

4. **Compensation over deletion** — When hours are amended or a waiver is re-signed, the system records a new event rather than overwriting the old record. The full correction history is preserved, which is essential for compliance and dispute resolution.

5. **Independent read model scaling** — Read-heavy workloads (dashboards, reports, leaderboards, mobile schedule views) are served from denormalized projections that can live on separate database instances, use different storage engines (Redis for leaderboards), or be cached aggressively. Write throughput is not affected.

6. **Replay and rebuild** — If a reporting requirement changes or a bug corrupts a read model, projections can be rebuilt from scratch by replaying the event store. No data is ever lost.

### Cons

1. **Significant complexity increase** — Event sourcing requires developers to think in terms of events, commands, aggregates, projections, and sagas rather than simple CRUD operations. The learning curve is steep, and the volunteer management domain may not justify this complexity for smaller organisations.

2. **Eventual consistency in read models** — After a volunteer checks in, the shift board projection may take milliseconds to seconds to update. This can cause confusion in the UI (e.g., shift showing 9/10 volunteers when it should show 10/10). Requires careful UX design with optimistic updates.

3. **Event schema evolution is hard** — When the schema of `VolunteerRegistered` changes (e.g., adding a `preferred_language` field), all existing events still have the old schema. This requires versioned event handlers ("upcasters") that transform old events to the new format during replay.

4. **Storage growth** — A busy organisation generating 1,000 events per day accumulates 365,000 events per year. At an average of 500 bytes per event, that is approximately 175 MB per year per organisation — manageable, but the event store grows indefinitely. Snapshots mitigate aggregate rebuild times but add complexity.

5. **Debugging difficulty** — Understanding the current state of a volunteer requires mentally replaying their event stream. When things go wrong, tracing through correlated events across multiple streams is harder than inspecting a single database row.

6. **Overhead for simple CRUD operations** — Updating a volunteer's phone number requires creating a `VolunteerProfileUpdated` event, appending it to the store, processing it through projections, and updating the read model. In a CRUD model, it is a single UPDATE statement.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Event store | PostgreSQL 16+ (single source of truth) |
| Event bus | PostgreSQL LISTEN/NOTIFY for low-volume; NATS or RabbitMQ for high-volume |
| Read model store | PostgreSQL for primary projections; Redis for leaderboards and caches |
| Snapshot store | PostgreSQL (same instance as event store) |
| Framework | Marten (C#), EventStoreDB client (TypeScript), or custom with pg driver |
| Serialisation | JSON (JSONB in PostgreSQL) with schema registry for event versioning |
| Monitoring | Event lag monitoring (projection position vs. event store head) |
| Search | Elasticsearch or Meilisearch for volunteer/opportunity full-text search projections |

---

## Migration and Scaling Considerations

### Migration from CRUD to Event Sourcing

If starting with a CRUD model (Suggestion 1) and migrating later:

1. **Shadow write phase**: Write events alongside CRUD operations. The event store is populated but not yet the source of truth.
2. **Dual read phase**: Build projections from events and compare against CRUD tables to verify correctness.
3. **Cutover**: Switch reads to projections and writes to commands. Keep CRUD tables as backup until confidence is established.
4. **Cleanup**: Remove CRUD tables; event store becomes the sole source of truth.

### Scaling Strategy

- **Event store partitioning**: Partition the `events` table by `organisation_id` (hash partitioning) or by `created_at` (range partitioning by month) once the table exceeds 100 million rows.
- **Projection parallelism**: Run multiple projection workers, each handling a subset of organisations. Use the `subscription_checkpoints` table for coordination.
- **Event archival**: Move events older than a configurable retention period (e.g., 5 years) to cold storage (S3 + Parquet). Maintain snapshots so aggregates can still be loaded without full replay.
- **Read model caching**: Front projections with Redis or application-level caches with short TTLs for frequently accessed views (shift board, leaderboard).
- **Separate databases**: At scale, run the event store on a dedicated PostgreSQL instance optimised for append-only writes (high WAL throughput, minimal indexes). Run read model projections on separate instances optimised for complex queries.

### Estimated Storage Requirements

| Scenario | Events/Year | Storage/Year | 5-Year Total |
|----------|-------------|-------------|--------------|
| Small org (500 volunteers) | ~200,000 | ~100 MB | ~500 MB |
| Medium org (5,000 volunteers) | ~2,000,000 | ~1 GB | ~5 GB |
| Large org (50,000 volunteers) | ~20,000,000 | ~10 GB | ~50 GB |
| Platform (1,000 orgs avg) | ~2,000,000,000 | ~1 TB | ~5 TB |

---

## Summary

Event sourcing with CQRS is the most architecturally ambitious option for the volunteer management platform. Its killer advantage is that audit trails, behavioural history for ML, and temporal queries are inherent to the architecture rather than bolted-on features. For a platform that promises tamper-proof compliance records and AI-driven churn prediction, this alignment is meaningful. However, the complexity cost is real: the team needs event sourcing experience, the eventual consistency model requires careful UX design, and event schema evolution adds ongoing maintenance burden. This model is best suited for a well-funded team building the platform as a multi-tenant SaaS product where the long-term benefits of event sourcing justify the upfront investment. For a single-organisation deployment or an MVP, it is overkill.
