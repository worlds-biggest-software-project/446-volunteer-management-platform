# Data Model Suggestion 4: Graph Database + Relational Polyglot Architecture

> Project: 446 – Volunteer Management Platform
> Pattern: Neo4j graph database for relationship-rich domains (matching, recommendations, network analysis) + PostgreSQL for transactional and tabular data
> Databases: Neo4j 5+ (primary relationship engine) + PostgreSQL 16+ (transactional store) + Redis (caching/leaderboards)

---

## Overview

This model uses a polyglot persistence architecture with a graph database (Neo4j) at its centre. The core insight is that volunteer management is fundamentally a graph problem: volunteers have skills, opportunities require skills, volunteers prefer certain sites, sites belong to programmes, programmes are funded by grants, volunteers know other volunteers (referrals), and the AI matching engine needs to traverse these relationships to find optimal assignments.

Relational databases can answer "which volunteers have CPR certification?" quickly, but struggle with "find me 5 volunteers who are available Saturday, have CPR and Spanish skills, live within 10km of Site A, have completed the food safety training, have a reliability score above 0.85, and ideally have worked with at least one of the currently enrolled volunteers before." That multi-dimensional, relationship-traversal query is where graph databases excel.

### Why Graph for Volunteer Management?

1. **Skills-to-shift matching is a graph traversal problem.** A shift requires skills, a volunteer has skills, and the match quality depends on proficiency level, recency of use, and verification status. In a graph, this is a single-hop traversal with property filtering.

2. **Volunteer recommendation (collaborative filtering) is native to graphs.** "Volunteers similar to Alice also worked at these opportunities" is a 2-hop traversal: Alice -> her shifts -> other volunteers at those shifts -> their other shifts.

3. **Referral and social network analysis drives retention.** Volunteers who were referred by friends and work shifts with people they know have dramatically lower churn rates. Graph databases make this social network visible and queryable.

4. **Donor conversion pathways are relationship chains.** Identifying which volunteers are most likely to become donors requires analysing their relationship to the organisation across multiple touchpoints (events attended, hours contributed, feedback given, communications opened, social connections to existing donors).

5. **Impact visualisation for stakeholders.** Boards, funders, and supporters want to see the ripple effect of their investment: "This grant funded Programme X, which engaged Y volunteers across Z sites, who served W clients." This is a multi-hop graph traversal with aggregation at each level.

---

## Neo4j Graph Schema

### Node Types (Labels)

```cypher
// Core entity nodes

(:Organisation {
  id: UUID,
  name: String,
  slug: String,
  timezone: String,
  settings: Map  // Neo4j supports nested maps natively
})

(:Site {
  id: UUID,
  name: String,
  latitude: Float,
  longitude: Float,
  timezone: String,
  capacity: Integer,
  address: Map
})

(:Volunteer {
  id: UUID,
  firstName: String,
  lastName: String,
  email: String,
  phone: String,
  dateOfBirth: Date,
  isMinor: Boolean,
  status: String,  // applicant, active, inactive, suspended
  latitude: Float,
  longitude: Float,
  totalHours: Float,
  totalShifts: Integer,
  reliabilityScore: Float,
  churnRiskScore: Float,
  donorConversionScore: Float,
  pointsBalance: Integer,
  onboardedAt: DateTime,
  firstShiftAt: DateTime,
  lastShiftAt: DateTime,
  createdAt: DateTime
})

(:User {
  id: UUID,
  email: String,
  displayName: String,
  mfaEnabled: Boolean,
  lastLoginAt: DateTime
})

(:Programme {
  id: UUID,
  name: String,
  description: String,
  status: String,
  grantCode: String,
  startDate: Date,
  endDate: Date
})

(:Opportunity {
  id: UUID,
  title: String,
  description: String,
  status: String,
  isPublic: Boolean,
  applicationRequired: Boolean,
  backgroundCheckRequired: Boolean,
  minAge: Integer,
  maxVolunteers: Integer
})

(:Shift {
  id: UUID,
  title: String,
  startAt: DateTime,
  endAt: DateTime,
  minVolunteers: Integer,
  maxVolunteers: Integer,
  enrolledCount: Integer,
  status: String
})

(:Skill {
  id: UUID,
  name: String,
  category: String
})

(:Certification {
  id: UUID,
  name: String,
  validityDays: Integer,
  isRequired: Boolean
})

(:Badge {
  id: UUID,
  name: String,
  tier: String,
  criteriaType: String,
  criteriaValue: Integer,
  iconUrl: String
})

(:Reward {
  id: UUID,
  name: String,
  pointsCost: Integer,
  rewardType: String,
  stockQuantity: Integer
})

(:Waiver {
  id: UUID,
  name: String,
  version: Integer,
  isActive: Boolean
})

(:Survey {
  id: UUID,
  name: String,
  isActive: Boolean
})

(:Application {
  id: UUID,
  applicantName: String,
  applicantEmail: String,
  status: String,
  formData: Map,
  createdAt: DateTime
})

(:Tag {
  name: String
})

(:CRMConnection {
  id: UUID,
  crmType: String,
  isActive: Boolean
})
```

### Relationship Types

```cypher
// Organisational structure
(:Site)-[:BELONGS_TO]->(:Organisation)
(:Programme)-[:BELONGS_TO]->(:Organisation)
(:Opportunity)-[:BELONGS_TO]->(:Organisation)
(:Opportunity)-[:PART_OF]->(:Programme)
(:Opportunity)-[:LOCATED_AT]->(:Site)
(:Shift)-[:INSTANCE_OF]->(:Opportunity)
(:Shift)-[:LOCATED_AT]->(:Site)
(:User)-[:MEMBER_OF {role: String, grantedAt: DateTime}]->(:Organisation)
(:User)-[:COORDINATES]->(:Programme)

// Volunteer relationships
(:Volunteer)-[:REGISTERED_WITH]->(:Organisation)
(:Volunteer)-[:HAS_ACCOUNT]->(:User)
(:Volunteer)-[:HAS_SKILL {
  proficiency: String,  // beginner, intermediate, advanced, expert
  verified: Boolean,
  verifiedAt: DateTime,
  addedAt: DateTime
}]->(:Skill)
(:Volunteer)-[:HOLDS_CERTIFICATION {
  earnedAt: Date,
  expiresAt: Date,
  status: String,
  verified: Boolean,
  documentUrl: String
}]->(:Certification)
(:Volunteer)-[:AVAILABLE_ON {
  dayOfWeek: Integer,
  startTime: String,
  endTime: String,
  effectiveFrom: Date,
  effectiveUntil: Date
}]->(:DaySlot)  // or stored as properties on the Volunteer node
(:Volunteer)-[:TAGGED_WITH]->(:Tag)
(:Volunteer)-[:PREFERS_SITE {weight: Float}]->(:Site)
(:Volunteer)-[:PREFERS_ROLE {weight: Float}]->(:Opportunity)

// Scheduling relationships
(:Volunteer)-[:ENROLLED_IN {
  status: String,
  enrolledAt: DateTime,
  confirmedAt: DateTime,
  checkedInAt: DateTime,
  checkedOutAt: DateTime,
  enrollmentMethod: String,
  noShow: Boolean
}]->(:Shift)

(:Volunteer)-[:WAITLISTED_FOR {
  position: Integer,
  joinedAt: DateTime
}]->(:Shift)

// Social / referral graph
(:Volunteer)-[:REFERRED_BY {referredAt: DateTime}]->(:Volunteer)
(:Volunteer)-[:WORKED_WITH {
  shiftCount: Integer,
  lastShiftAt: DateTime
}]->(:Volunteer)
// Note: WORKED_WITH is a derived relationship computed from co-attendance

// Compliance
(:Volunteer)-[:SIGNED {
  signedAt: DateTime,
  signerName: String,
  signerRelationship: String,
  expiresAt: DateTime
}]->(:Waiver)
(:Volunteer)-[:BACKGROUND_CHECK {
  provider: String,
  checkType: String,
  status: String,
  requestedAt: DateTime,
  completedAt: DateTime,
  expiresAt: DateTime,
  result: String
}]->(:Organisation)

// Recognition
(:Volunteer)-[:EARNED_BADGE {earnedAt: DateTime}]->(:Badge)
(:Volunteer)-[:REDEEMED_REWARD {
  pointsSpent: Integer,
  redeemedAt: DateTime,
  status: String
}]->(:Reward)

// Feedback
(:Volunteer)-[:RESPONDED_TO {
  answers: Map,
  sentimentScore: Float,
  submittedAt: DateTime,
  shiftId: UUID
}]->(:Survey)

// Application flow
(:Application)-[:FOR_OPPORTUNITY]->(:Opportunity)
(:Application)-[:SUBMITTED_BY]->(:Volunteer)

// Opportunity skill requirements
(:Opportunity)-[:REQUIRES_SKILL {
  minProficiency: String,
  mandatory: Boolean
}]->(:Skill)

// CRM Integration
(:Volunteer)-[:SYNCED_TO {
  externalId: String,
  lastSyncedAt: DateTime
}]->(:CRMConnection)
```

### Indexes and Constraints

```cypher
// Uniqueness constraints (also create indexes)
CREATE CONSTRAINT volunteer_id IF NOT EXISTS
  FOR (v:Volunteer) REQUIRE v.id IS UNIQUE;

CREATE CONSTRAINT organisation_id IF NOT EXISTS
  FOR (o:Organisation) REQUIRE o.id IS UNIQUE;

CREATE CONSTRAINT organisation_slug IF NOT EXISTS
  FOR (o:Organisation) REQUIRE o.slug IS UNIQUE;

CREATE CONSTRAINT site_id IF NOT EXISTS
  FOR (s:Site) REQUIRE s.id IS UNIQUE;

CREATE CONSTRAINT programme_id IF NOT EXISTS
  FOR (p:Programme) REQUIRE p.id IS UNIQUE;

CREATE CONSTRAINT opportunity_id IF NOT EXISTS
  FOR (o:Opportunity) REQUIRE o.id IS UNIQUE;

CREATE CONSTRAINT shift_id IF NOT EXISTS
  FOR (s:Shift) REQUIRE s.id IS UNIQUE;

CREATE CONSTRAINT skill_id IF NOT EXISTS
  FOR (s:Skill) REQUIRE s.id IS UNIQUE;

CREATE CONSTRAINT badge_id IF NOT EXISTS
  FOR (b:Badge) REQUIRE b.id IS UNIQUE;

CREATE CONSTRAINT user_id IF NOT EXISTS
  FOR (u:User) REQUIRE u.id IS UNIQUE;

CREATE CONSTRAINT user_email IF NOT EXISTS
  FOR (u:User) REQUIRE u.email IS UNIQUE;

// Additional indexes for query performance
CREATE INDEX volunteer_org IF NOT EXISTS
  FOR (v:Volunteer) ON (v.status);

CREATE INDEX volunteer_email IF NOT EXISTS
  FOR (v:Volunteer) ON (v.email);

CREATE INDEX shift_start IF NOT EXISTS
  FOR (s:Shift) ON (s.startAt);

CREATE INDEX shift_status IF NOT EXISTS
  FOR (s:Shift) ON (s.status);

CREATE POINT INDEX volunteer_location IF NOT EXISTS
  FOR (v:Volunteer) ON (v.latitude, v.longitude);

CREATE POINT INDEX site_location IF NOT EXISTS
  FOR (s:Site) ON (s.latitude, s.longitude);

// Full-text indexes
CREATE FULLTEXT INDEX volunteer_search IF NOT EXISTS
  FOR (v:Volunteer) ON EACH [v.firstName, v.lastName, v.email];

CREATE FULLTEXT INDEX opportunity_search IF NOT EXISTS
  FOR (o:Opportunity) ON EACH [o.title, o.description];
```

---

## Core Graph Queries

### 1. AI-Powered Volunteer-to-Shift Matching

```cypher
// Find the best volunteer matches for an unfilled shift
// Considers: required skills, availability, proximity, reliability, social connections
MATCH (shift:Shift {id: $shiftId})-[:INSTANCE_OF]->(opp:Opportunity)
MATCH (opp)-[:REQUIRES_SKILL]->(requiredSkill:Skill)
MATCH (opp)-[:LOCATED_AT]->(site:Site)
MATCH (opp)-[:BELONGS_TO]->(org:Organisation)

// Find active volunteers with at least one matching skill
MATCH (v:Volunteer)-[:REGISTERED_WITH]->(org)
WHERE v.status = 'active'
  AND NOT (v)-[:ENROLLED_IN]->(shift)  // not already enrolled

// Check skill match
MATCH (v)-[hs:HAS_SKILL]->(requiredSkill)
WHERE CASE requiredSkill.minProficiency
  WHEN 'expert' THEN hs.proficiency IN ['expert']
  WHEN 'advanced' THEN hs.proficiency IN ['expert', 'advanced']
  WHEN 'intermediate' THEN hs.proficiency IN ['expert', 'advanced', 'intermediate']
  ELSE TRUE
END

WITH v, shift, site, opp, org,
     // Count matched skills
     count(DISTINCT requiredSkill) AS matchedSkills,
     // Calculate distance (Haversine approximation)
     point.distance(
       point({latitude: v.latitude, longitude: v.longitude}),
       point({latitude: site.latitude, longitude: site.longitude})
     ) / 1000.0 AS distanceKm

// Check distance threshold
WHERE distanceKm <= coalesce(v.maxTravelDistanceKm, 50)

// Calculate social connection score: how many currently enrolled volunteers
// has this candidate worked with before?
OPTIONAL MATCH (v)-[ww:WORKED_WITH]->(enrolledVol:Volunteer)-[:ENROLLED_IN]->(shift)
WITH v, shift, matchedSkills, distanceKm,
     count(DISTINCT enrolledVol) AS socialConnections,
     sum(coalesce(ww.shiftCount, 0)) AS socialStrength

// Calculate composite match score
WITH v, shift, matchedSkills, distanceKm, socialConnections,
     // Weighted scoring formula
     (matchedSkills * 30.0 +                    // Skill match weight
      coalesce(v.reliabilityScore, 0.5) * 25.0 + // Reliability weight
      (1.0 - CASE WHEN distanceKm > 50 THEN 1.0
                   ELSE distanceKm / 50.0 END) * 20.0 + // Proximity weight
      socialConnections * 15.0 +                 // Social connection weight
      (1.0 - coalesce(v.churnRiskScore, 0.5)) * 10.0  // Retention risk weight
     ) AS matchScore

RETURN v.id, v.firstName, v.lastName, v.email, v.phone,
       v.reliabilityScore, v.totalHours,
       matchedSkills, distanceKm, socialConnections, matchScore
ORDER BY matchScore DESC
LIMIT 20;
```

### 2. Volunteer Churn Risk Analysis

```cypher
// Identify volunteers at risk of churning based on engagement patterns
MATCH (v:Volunteer)-[:REGISTERED_WITH]->(org:Organisation {id: $orgId})
WHERE v.status = 'active'

// Recent shift activity (last 90 days)
OPTIONAL MATCH (v)-[e:ENROLLED_IN]->(recentShift:Shift)
WHERE recentShift.startAt > datetime() - duration({days: 90})
WITH v, org,
     count(CASE WHEN e.status = 'completed' THEN 1 END) AS completedShifts90d,
     count(CASE WHEN e.noShow = true THEN 1 END) AS noShows90d,
     count(CASE WHEN e.status = 'cancelled' THEN 1 END) AS cancellations90d

// Previous period comparison (90-180 days ago)
OPTIONAL MATCH (v)-[e2:ENROLLED_IN]->(prevShift:Shift)
WHERE prevShift.startAt > datetime() - duration({days: 180})
  AND prevShift.startAt <= datetime() - duration({days: 90})
WITH v, completedShifts90d, noShows90d, cancellations90d,
     count(CASE WHEN e2.status = 'completed' THEN 1 END) AS completedShiftsPrev

// Social connections still active
OPTIONAL MATCH (v)-[:WORKED_WITH]->(friend:Volunteer)
WHERE friend.status = 'active' AND friend.lastShiftAt > datetime() - duration({days: 30})
WITH v, completedShifts90d, noShows90d, cancellations90d, completedShiftsPrev,
     count(DISTINCT friend) AS activeFriends

// Recent feedback sentiment
OPTIONAL MATCH (v)-[r:RESPONDED_TO]->(survey:Survey)
WHERE r.submittedAt > datetime() - duration({days: 90})
WITH v, completedShifts90d, noShows90d, cancellations90d, completedShiftsPrev,
     activeFriends,
     avg(r.sentimentScore) AS avgSentiment90d

// Compute churn risk signals
WITH v,
     completedShifts90d,
     completedShiftsPrev,
     noShows90d,
     cancellations90d,
     activeFriends,
     avgSentiment90d,
     // Activity decline
     CASE WHEN completedShiftsPrev > 0
          THEN toFloat(completedShifts90d - completedShiftsPrev) / completedShiftsPrev
          ELSE 0.0
     END AS activityTrend,
     // Days since last shift
     duration.between(v.lastShiftAt, datetime()).days AS daysSinceLastShift

WHERE daysSinceLastShift > 14
   OR noShows90d > 0
   OR activityTrend < -0.3

RETURN v.id, v.firstName, v.lastName, v.email,
       completedShifts90d, completedShiftsPrev, activityTrend,
       noShows90d, cancellations90d,
       activeFriends, avgSentiment90d,
       daysSinceLastShift,
       v.churnRiskScore
ORDER BY v.churnRiskScore DESC
LIMIT 50;
```

### 3. Volunteer-to-Donor Conversion Candidates

```cypher
// Identify volunteers most likely to convert to donors
// Based on engagement depth, tenure, social influence, and giving signals
MATCH (v:Volunteer)-[:REGISTERED_WITH]->(org:Organisation {id: $orgId})
WHERE v.status = 'active'
  AND v.totalHours > 50  // minimum threshold

// Count unique programmes and opportunities
MATCH (v)-[:ENROLLED_IN]->(:Shift)-[:INSTANCE_OF]->(opp:Opportunity)
OPTIONAL MATCH (opp)-[:PART_OF]->(prog:Programme)
WITH v, org,
     count(DISTINCT opp) AS uniqueOpportunities,
     count(DISTINCT prog) AS uniqueProgrammes

// Social influence: how many volunteers did they refer?
OPTIONAL MATCH (referred:Volunteer)-[:REFERRED_BY]->(v)
WITH v, uniqueOpportunities, uniqueProgrammes,
     count(referred) AS referralCount

// Badge engagement
OPTIONAL MATCH (v)-[:EARNED_BADGE]->(b:Badge)
WITH v, uniqueOpportunities, uniqueProgrammes, referralCount,
     count(b) AS badgesEarned

// Feedback engagement
OPTIONAL MATCH (v)-[r:RESPONDED_TO]->(:Survey)
WITH v, uniqueOpportunities, uniqueProgrammes, referralCount, badgesEarned,
     count(r) AS feedbackGiven,
     avg(r.sentimentScore) AS avgSentiment

// Composite conversion score
WITH v,
     uniqueOpportunities, uniqueProgrammes,
     referralCount, badgesEarned, feedbackGiven, avgSentiment,
     (
       v.totalHours / 500.0 * 20 +                    // Hours depth
       uniqueProgrammes * 10 +                          // Programme breadth
       referralCount * 15 +                             // Social influence
       badgesEarned * 5 +                               // Gamification engagement
       feedbackGiven * 5 +                              // Active participation
       coalesce(avgSentiment, 0.5) * 20 +              // Positive sentiment
       CASE WHEN duration.between(v.onboardedAt, datetime()).months > 12
            THEN 25 ELSE duration.between(v.onboardedAt, datetime()).months * 2
       END                                              // Tenure
     ) AS conversionScore

RETURN v.id, v.firstName, v.lastName, v.email,
       v.totalHours, uniqueOpportunities, uniqueProgrammes,
       referralCount, badgesEarned, feedbackGiven, avgSentiment,
       conversionScore
ORDER BY conversionScore DESC
LIMIT 25;
```

### 4. Social Network and Team Cohesion Analysis

```cypher
// Find volunteers who frequently work together (strong teams)
// and suggest pairing isolated volunteers with connected ones
MATCH (v1:Volunteer)-[ww:WORKED_WITH]->(v2:Volunteer)
WHERE v1.id < v2.id  // avoid duplicates
  AND ww.shiftCount >= 3  // worked together at least 3 times

MATCH (v1)-[:REGISTERED_WITH]->(org:Organisation {id: $orgId})
MATCH (v2)-[:REGISTERED_WITH]->(org)
WHERE v1.status = 'active' AND v2.status = 'active'

RETURN v1.firstName + ' ' + v1.lastName AS volunteer1,
       v2.firstName + ' ' + v2.lastName AS volunteer2,
       ww.shiftCount AS shiftsTogether,
       ww.lastShiftAt AS lastWorkedTogether
ORDER BY ww.shiftCount DESC
LIMIT 50;
```

### 5. Opportunity Recommendation for Volunteers

```cypher
// Recommend opportunities based on skills, location, and collaborative filtering
MATCH (v:Volunteer {id: $volunteerId})-[:REGISTERED_WITH]->(org:Organisation)
WHERE v.status = 'active'

// Content-based: match skills
MATCH (v)-[:HAS_SKILL]->(skill:Skill)<-[:REQUIRES_SKILL]-(opp:Opportunity)
WHERE opp.status = 'published'
  AND (opp)-[:BELONGS_TO]->(org)

WITH v, opp, count(skill) AS skillOverlap

// Collaborative filtering: what did similar volunteers sign up for?
OPTIONAL MATCH (v)-[:WORKED_WITH]->(similar:Volunteer)-[:ENROLLED_IN]->
              (:Shift)-[:INSTANCE_OF]->(opp)
WITH v, opp, skillOverlap,
     count(DISTINCT similar) AS collaborativeScore

// Location factor
OPTIONAL MATCH (opp)-[:LOCATED_AT]->(site:Site)
WITH v, opp, skillOverlap, collaborativeScore,
     CASE WHEN site IS NOT NULL AND v.latitude IS NOT NULL
          THEN point.distance(
            point({latitude: v.latitude, longitude: v.longitude}),
            point({latitude: site.latitude, longitude: site.longitude})
          ) / 1000.0
          ELSE 999
     END AS distanceKm

// Composite recommendation score
WITH opp,
     (skillOverlap * 40 +
      collaborativeScore * 30 +
      CASE WHEN distanceKm < 10 THEN 30
           WHEN distanceKm < 25 THEN 20
           WHEN distanceKm < 50 THEN 10
           ELSE 0 END
     ) AS recommendationScore,
     skillOverlap, collaborativeScore, distanceKm

RETURN opp.id, opp.title, opp.description, opp.status,
       skillOverlap, collaborativeScore, distanceKm,
       recommendationScore
ORDER BY recommendationScore DESC
LIMIT 10;
```

### 6. Impact Visualisation (Grant Reporting Graph)

```cypher
// Trace the full impact chain: Grant -> Programme -> Opportunities -> Shifts -> Volunteers -> Hours
MATCH (prog:Programme {grantCode: $grantCode})-[:BELONGS_TO]->(org:Organisation {id: $orgId})
MATCH (opp:Opportunity)-[:PART_OF]->(prog)
MATCH (shift:Shift)-[:INSTANCE_OF]->(opp)
MATCH (v:Volunteer)-[e:ENROLLED_IN]->(shift)
WHERE e.status = 'completed'
  AND shift.startAt >= date($startDate)
  AND shift.startAt <= date($endDate)

OPTIONAL MATCH (shift)-[:LOCATED_AT]->(site:Site)

WITH prog, opp, site,
     count(DISTINCT shift) AS totalShifts,
     count(DISTINCT v) AS uniqueVolunteers,
     sum(duration.between(e.checkedInAt, e.checkedOutAt).hours) AS totalHours

RETURN prog.name AS programme,
       prog.grantCode AS grantCode,
       collect({
         opportunity: opp.title,
         site: site.name,
         shifts: totalShifts,
         volunteers: uniqueVolunteers,
         hours: totalHours
       }) AS breakdown,
       sum(totalShifts) AS totalShifts,
       sum(uniqueVolunteers) AS totalVolunteers,
       sum(totalHours) AS totalHours;
```

---

## PostgreSQL Companion Schema

The graph database handles relationship-heavy queries, but transactional operations, audit logging, and tabular reporting are better served by PostgreSQL. The following tables store data that Neo4j is not optimised for.

```sql
-- Hours log: transactional, needs ACID guarantees, heavy aggregation
CREATE TABLE hours_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    volunteer_id    UUID NOT NULL,
    shift_id        UUID,
    programme_id    UUID,
    site_id         UUID,
    clock_in        TIMESTAMPTZ NOT NULL,
    clock_out       TIMESTAMPTZ,
    hours_worked    DECIMAL(6,2),
    break_minutes   INTEGER NOT NULL DEFAULT 0,
    entry_method    VARCHAR(30) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    approved_by     UUID,
    approved_at     TIMESTAMPTZ,
    amendments      JSONB NOT NULL DEFAULT '[]',
    impact_metrics  JSONB DEFAULT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_hours_org ON hours_log(organisation_id);
CREATE INDEX idx_hours_vol ON hours_log(volunteer_id);
CREATE INDEX idx_hours_date ON hours_log(organisation_id, clock_in);

-- Point transactions: financial ledger, needs strict ACID
CREATE TABLE point_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    volunteer_id    UUID NOT NULL,
    organisation_id UUID NOT NULL,
    transaction_type VARCHAR(20) NOT NULL,
    points          INTEGER NOT NULL,
    balance_after   INTEGER NOT NULL,
    context         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_pt_vol ON point_transactions(volunteer_id);

-- Audit log: append-only compliance requirement
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(50) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB,
    context         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org ON audit_log(organisation_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);

-- Messages: bulk operations, delivery tracking
CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    channel         VARCHAR(20) NOT NULL,
    sender_id       UUID,
    content         JSONB NOT NULL,
    recipients      JSONB NOT NULL DEFAULT '[]',
    status          VARCHAR(30) NOT NULL DEFAULT 'queued',
    sent_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_msg_org ON messages(organisation_id);

-- Webhook deliveries: high-volume, short retention
CREATE TABLE webhook_deliveries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscription_id UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    payload         JSONB NOT NULL,
    response_status INTEGER,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- CRM sync log: operational tracking
CREATE TABLE crm_sync_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    connection_id   UUID NOT NULL,
    sync_direction  VARCHAR(20) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    records_processed INTEGER NOT NULL DEFAULT 0,
    records_created INTEGER NOT NULL DEFAULT 0,
    records_updated INTEGER NOT NULL DEFAULT 0,
    records_failed  INTEGER NOT NULL DEFAULT 0,
    errors          JSONB,
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    status          VARCHAR(30) NOT NULL DEFAULT 'running'
);

-- Application form submissions (JSONB-heavy, doesn't benefit from graph)
CREATE TABLE applications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    opportunity_id  UUID,
    volunteer_id    UUID,
    applicant_name  VARCHAR(255) NOT NULL,
    applicant_email VARCHAR(255) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'submitted',
    form_responses  JSONB NOT NULL DEFAULT '{}',
    screening       JSONB NOT NULL DEFAULT '{}',
    reviewed_by     UUID,
    reviewed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_app_org ON applications(organisation_id, status);

-- Waiver content storage (large text, not relationship data)
CREATE TABLE waivers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    content         TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    requires_guardian BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Survey question definitions (structural, not relationship data)
CREATE TABLE surveys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    questions       JSONB NOT NULL DEFAULT '[]',
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Survey response raw data (aggregated in PG, sentiment synced to graph)
CREATE TABLE survey_responses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    survey_id       UUID NOT NULL REFERENCES surveys(id),
    volunteer_id    UUID NOT NULL,
    shift_id        UUID,
    answers         JSONB NOT NULL,
    sentiment_score DECIMAL(5,4),
    submitted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_survey_resp_vol ON survey_responses(volunteer_id);
```

---

## Data Synchronisation Between Neo4j and PostgreSQL

### Sync Architecture

```
┌──────────────┐        ┌───────────────────┐       ┌──────────────────┐
│  Application │        │   Change Data     │       │                  │
│  Layer       │───────>│   Capture (CDC)   │──────>│  Neo4j           │
│              │        │   / Event Bus     │       │  (Graph Store)   │
│  Writes to   │        │                   │       │                  │
│  PostgreSQL  │        │  (Debezium or     │       │  Volunteer nodes │
│  first       │        │   application-    │       │  Relationships   │
│              │        │   level events)   │       │  Matching queries│
└──────┬───────┘        └───────────────────┘       └──────────────────┘
       │
       v
┌──────────────┐
│  PostgreSQL  │
│              │
│  Hours log   │
│  Audit trail │
│  Points      │
│  Messages    │
└──────────────┘
```

### Sync Rules

| Data Type | Source of Truth | Sync Direction | Sync Method |
|-----------|----------------|----------------|-------------|
| Volunteer profile | PostgreSQL | PG -> Neo4j | CDC / Application event |
| Skills, certifications | PostgreSQL | PG -> Neo4j | CDC / Application event |
| Shift enrolment | Neo4j | Neo4j -> PG (for hours) | Application write-through |
| Hours log | PostgreSQL | PG -> Neo4j (summary only) | Periodic batch |
| Points balance | PostgreSQL | PG -> Neo4j (balance field) | Application event |
| WORKED_WITH relationships | Neo4j | Computed in Neo4j | Periodic graph computation |
| Churn/conversion scores | Neo4j | Neo4j -> PG | Periodic batch |
| Audit log | PostgreSQL | Not synced | N/A |
| Messages | PostgreSQL | Not synced | N/A |

### Derived Relationship Computation

```cypher
// Periodically compute WORKED_WITH relationships from shift co-attendance
// Run nightly or after batch shift completions
MATCH (v1:Volunteer)-[e1:ENROLLED_IN]->(s:Shift)<-[e2:ENROLLED_IN]-(v2:Volunteer)
WHERE e1.status = 'completed' AND e2.status = 'completed'
  AND v1.id < v2.id  // avoid duplicates
WITH v1, v2, count(DISTINCT s) AS shiftCount, max(s.startAt) AS lastShift
MERGE (v1)-[ww:WORKED_WITH]->(v2)
SET ww.shiftCount = shiftCount,
    ww.lastShiftAt = lastShift;
```

---

## Pros and Cons

### Pros

1. **Superior matching and recommendation** — The core differentiating features of the platform (AI-powered volunteer-to-shift matching, volunteer-to-donor conversion identification, churn prediction based on social network analysis) are graph-native operations. A query that would require 5-6 JOINs with subqueries in SQL is a single Cypher traversal.

2. **Social network visibility** — The referral graph and WORKED_WITH relationships enable retention strategies that no incumbent volunteer platform offers. Coordinators can see that "Alice is at risk of churning, but she works frequently with Bob and Carol — consider scheduling them together."

3. **Collaborative filtering without a separate ML pipeline** — Simple volunteer-to-opportunity recommendations can be computed directly in Cypher using graph traversal (similar volunteers -> their opportunities). This reduces the need for a separate recommendation engine for basic use cases.

4. **Natural domain modelling** — The volunteer management domain is inherently about relationships: volunteers have skills, skills are required by opportunities, opportunities have shifts, shifts are at sites, volunteers refer other volunteers. Graph modelling captures this directly without junction tables.

5. **Flexible schema evolution** — Adding a new relationship type (e.g., `MENTORED_BY` for senior-junior volunteer pairing) requires no schema migration. Just create the relationships. Adding new properties to existing nodes or relationships is equally seamless.

6. **Impact chain traversal** — Funders want to trace: "My grant funded Programme X, which created 15 opportunities across 3 sites, engaging 200 unique volunteers who contributed 5,000 hours serving 12,000 clients." This multi-hop aggregation is a natural graph query.

### Cons

1. **Operational complexity of two databases** — Running PostgreSQL AND Neo4j doubles the infrastructure burden: two backup strategies, two monitoring dashboards, two upgrade paths, two sets of driver libraries, and a synchronisation layer between them. For resource-constrained nonprofits self-hosting the platform, this is a significant barrier.

2. **Data consistency challenges** — With data split across two databases, maintaining consistency is hard. If a volunteer is deleted in PostgreSQL but the CDC event fails, Neo4j retains a ghost node. Distributed transactions across PG and Neo4j are not practical, so eventual consistency with reconciliation is required.

3. **Neo4j write performance** — Neo4j is optimised for reads (traversals), not high-throughput writes. Bulk loading 10,000 shift enrolments or processing 50,000 hours log entries is significantly slower in Neo4j than PostgreSQL. This is why the architecture keeps transactional writes in PostgreSQL.

4. **Limited aggregation capabilities** — Neo4j can count, sum, and average, but complex reporting queries (running totals, window functions, pivots, date-bucketed aggregations) are far more natural and performant in PostgreSQL. Grant compliance reports must run against PostgreSQL, not Neo4j.

5. **Smaller talent pool** — Most developers know SQL. Far fewer know Cypher. Hiring, onboarding, and code review are all harder with a graph database in the stack. For an open-source project seeking contributors, this narrows the contributor pool.

6. **Licensing considerations** — Neo4j Community Edition is open source (GPL), but clustering, role-based access control, and online backup require Neo4j Enterprise (commercial licence). Alternatives like Memgraph (open-source, Cypher-compatible) or Apache AGE (PostgreSQL extension) could mitigate this but have smaller ecosystems.

7. **Graph query unpredictability** — Cypher queries that accidentally traverse the entire graph (e.g., unbounded path queries) can consume enormous memory and time. Query guardrails (transaction timeouts, memory limits) are essential but add operational burden.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Graph database | Neo4j 5+ Community Edition (or Memgraph for open-source alternative) |
| Relational database | PostgreSQL 16+ for transactional data |
| CDC / Sync | Debezium for PG->Neo4j CDC, or application-level dual writes |
| Graph client | Neo4j JavaScript Driver or neo4j-graphql library |
| Caching | Redis for leaderboards, session data, and query result caching |
| Search | Neo4j full-text indexes for volunteer/opportunity search |
| Visualisation | Neo4j Bloom or D3.js for graph visualisations in the UI |
| Monitoring | Neo4j Ops Manager + pganalyze for PostgreSQL |
| Alternative | Apache AGE (PostgreSQL extension) to avoid separate Neo4j instance |

### Apache AGE as a Single-Database Alternative

If the operational complexity of two databases is unacceptable, Apache AGE adds graph query capabilities (using a Cypher-like language called openCypher) as a PostgreSQL extension. This keeps everything in a single PostgreSQL instance while still enabling graph traversals for matching and recommendation queries. The trade-off is that AGE is less mature than Neo4j and has a smaller ecosystem.

```sql
-- Example using Apache AGE in PostgreSQL
SELECT * FROM cypher('volunteer_graph', $$
  MATCH (v:Volunteer)-[:HAS_SKILL]->(s:Skill)<-[:REQUIRES_SKILL]-(o:Opportunity)
  WHERE v.status = 'active' AND o.status = 'published'
  RETURN v.firstName, v.lastName, o.title, count(s) AS skillMatch
  ORDER BY skillMatch DESC
  LIMIT 10
$$) AS (firstName agtype, lastName agtype, title agtype, skillMatch agtype);
```

---

## Migration and Scaling Considerations

### Migration Path

1. **Phase 1 (MVP)**: Start with PostgreSQL only (Suggestion 1 or 3). Build the core platform with relational data.

2. **Phase 2 (Matching Engine)**: Introduce Neo4j for the volunteer-to-shift matching engine. Sync volunteer profiles, skills, opportunities, and shift data from PostgreSQL to Neo4j. The matching API queries Neo4j; everything else still uses PostgreSQL.

3. **Phase 3 (Full Graph)**: Expand Neo4j to include social relationships (WORKED_WITH, REFERRED_BY), recommendation engine, and churn analysis. Build graph-based dashboards for coordinators.

4. **Phase 4 (Optimisation)**: Move to Apache AGE if operational complexity is too high, or upgrade to Neo4j Enterprise for clustering if scale demands it.

### Scaling Strategy

- **Neo4j**: Vertical scaling for Community Edition (single instance up to ~10 billion nodes/relationships on appropriate hardware). Neo4j Enterprise adds causal clustering for read replicas and high availability.
- **PostgreSQL**: Standard scaling (read replicas, partitioning, connection pooling) as described in Suggestion 1.
- **Sync layer**: If using Debezium, Kafka/Redpanda as the message broker provides durable, replayable CDC streams. If using application-level events, a simple Redis Streams or PostgreSQL LISTEN/NOTIFY pipeline suffices for moderate scale.

### Estimated Resource Requirements

| Component | Small (500 volunteers) | Medium (5,000) | Large (50,000) |
|-----------|----------------------|----------------|-----------------|
| Neo4j RAM | 2 GB | 8 GB | 32 GB |
| Neo4j Disk | 500 MB | 5 GB | 50 GB |
| PostgreSQL RAM | 4 GB | 8 GB | 32 GB |
| PostgreSQL Disk | 2 GB | 20 GB | 200 GB |
| Redis RAM | 256 MB | 1 GB | 4 GB |

---

## Summary

The graph database approach is the most architecturally sophisticated option and the best fit for the platform's AI-native differentiators. Skills-based matching, collaborative filtering recommendations, social network analysis for retention, and donor conversion pathway analysis are all graph-native operations that would be complex and slow in a purely relational model. The fundamental trade-off is operational complexity: running two databases with a synchronisation layer requires more infrastructure expertise and introduces consistency challenges. For a well-funded team building a differentiated SaaS product, the graph approach unlocks features that competitors cannot replicate with relational databases alone. For a lean open-source project prioritising simplicity, consider Apache AGE as a single-database compromise, or start with PostgreSQL and add Neo4j later when the matching engine becomes the competitive differentiator.
