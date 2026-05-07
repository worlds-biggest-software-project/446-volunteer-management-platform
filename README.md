# Volunteer Management Platform

> Part of the [worlds-biggest-software-project](https://github.com/worlds-biggest-software-project) initiative.
>
> An AI-native, open-source platform for recruiting, scheduling, tracking, and retaining volunteers at scale -- replacing fragmented spreadsheets and expensive SaaS tools with intelligent automation.

Nonprofits, healthcare systems, government agencies, and corporate volunteer programmes depend on large, transient pools of contributors but manage them with email, spreadsheets, and generic scheduling tools. The result is chronic no-shows, inaccurate hours logs, and volunteer churn that consumes scarce resources. This project delivers a purpose-built platform that handles the full volunteer lifecycle -- from recruitment and shift assignment through hours tracking, recognition, and donor conversion -- with AI capabilities that no current solution offers.

---

## Why Volunteer Management Platform?

- **Incumbent pricing excludes the organisations that need it most.** Commercial platforms like Better Impact, VolunteerHub, Golden, and Rosterfy are proprietary SaaS products with per-seat or per-organisation pricing that strains nonprofit budgets. There is no credible, modern open-source alternative.
- **Existing open-source options are abandoned or skeletal.** VMOSS is a legacy LAMP application that has not been meaningfully updated. OpenVolunteerPlatform and Coalesce are early-stage projects with sparse documentation and limited adoption. CiviCRM covers volunteer management only as a secondary function within a CRM-first architecture.
- **No platform predicts volunteer churn.** Every incumbent uses static milestone logic for recognition. None applies predictive models to flag at-risk volunteers before they disengage, even though the behavioural signals (declining attendance, reduced hours, negative feedback) are readily available.
- **Skill-to-shift matching is primitive.** Most platforms offer keyword tagging at best. Only Rosterfy attempts algorithmic rostering, and even that is rule-based. There is a clear opportunity for ML-driven matching that considers skills, location, reliability history, and volunteer preferences.
- **Volunteer-to-donor conversion is largely ignored.** Only Golden explicitly positions volunteers as future fundraising prospects. Most platforms treat volunteer management and donor management as separate silos, missing the integrated supporter journey that modern nonprofits need.

---

## Key Features

### Recruitment and Onboarding

- Public-facing opportunity listings with role descriptions, time commitments, and skills requirements
- Online application forms with automated screening workflows
- Background check integration and digital waiver management
- Training and certification tracking with document verification

### Scheduling and Shift Management

- Configurable shift templates with recurring schedules and capacity limits
- Self-service sign-up portals with waitlists and shift-swap requests
- AI-powered skills-based volunteer-to-shift matching and recommendation engine
- Real-time shift inventory tracking across multiple sites

### Hours Tracking and Compliance

- Clock-in/clock-out via mobile QR code, kiosk, or manual entry with supervisor approval
- Offline-capable mobile experience with background sync for sites with unreliable connectivity
- Cumulative hours dashboards per volunteer and per programme
- Automated compliance reporting with tamper-proof audit trails for grant funders

### Communication and Engagement

- Bulk email and SMS to segmented volunteer lists with automated shift reminders
- Two-way messaging between volunteers and coordinators
- Post-shift feedback surveys for continuous programme improvement
- AI-generated personalised thank-you messages and role descriptions

### Recognition and Retention

- Points-based reward system with milestone badges, certificates, and merchandise redemption
- Volunteer churn prediction using attendance, feedback, and engagement signals
- Adaptive incentive engine that adjusts thresholds and rewards based on cohort behaviour
- Milestone celebration automation for service anniversaries and hours thresholds

### CRM Integration and Donor Conversion

- Bidirectional sync with Salesforce NPSP, Blackbaud, Bloomerang, and Neon CRM
- Flexible webhook/API layer for connecting to additional platforms via Zapier or direct integration
- AI-powered volunteer-to-donor conversion identification and journey triggers
- Unified supporter profiles spanning volunteering and giving history

---

## AI-Native Advantage

Current volunteer management tools rely on manual assignment, static recognition rules, and siloed data. This platform applies AI across the volunteer lifecycle: ML models match volunteers to shifts based on skills, location, and historical reliability; time-series models on attendance and feedback patterns predict churn weeks in advance; NLP extracts impact metrics from feedback surveys and incident reports; and LLMs generate personalised communications tailored to each volunteer's role and history. These are not theoretical additions -- they address gaps that every incumbent survey confirms are unserved.

---

## Tech Stack and Deployment

The platform targets self-hosted, cloud, and hybrid deployment modes. Volunteer-facing interfaces prioritise zero-friction access: SMS-based and QR-code workflows that require no app installation or account creation. Kiosk mode for physical sites supports offline operation with background sync. The integration layer uses a generic webhook/API architecture rather than purpose-built CRM connectors, ensuring maintainability as the nonprofit CRM landscape evolves. Open standards compliance (OpenAPI for the REST layer, OAuth 2.0 for auth, iCalendar for scheduling interop) keeps the platform interoperable.

---

## Market Context

Volunteer labour contributes over USD 200 billion annually in economic value in the United States alone, yet most organisations managing volunteer programmes operate with tools designed for paid employees or with no dedicated software at all. The commercial market is dominated by proprietary SaaS vendors (Better Impact, VolunteerHub, Golden, Rosterfy) whose pricing models are designed for mid-to-large nonprofits. Organisations with more than 500 active volunteers and complex multi-site operations are particularly underserved -- too large for lightweight tools, not yet ready for enterprise-scale custom implementations. Primary buyers are volunteer programme coordinators, nonprofit operations directors, and corporate social responsibility teams.

---

## Project Status

> This project is in the **research and specification phase**.  
> Contributions, feedback, and domain expertise are welcome.

---

## Contributing

We welcome contributions from developers, domain experts, and potential users.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Important:** All contributions must be your own original work or clearly attributed
open-source material with a compatible licence. Copyright infringement and licence
violations will not be tolerated and will result in immediate removal of the offending
contribution. If you are unsure whether a piece of code, text, or other material is
safe to contribute, open an issue and ask before submitting.

---

## Licence

Licence to be determined. See [discussion](#) for context.
