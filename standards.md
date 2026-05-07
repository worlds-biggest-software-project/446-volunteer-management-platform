# Standards & API Reference

> Project: Volunteer Management Platform · Generated: 2026-05-07

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- The globally recognised standard for establishing, implementing, and maintaining an information security management system (ISMS). Relevant because volunteer platforms store personally identifiable information (PII) on individuals including minors, background check outcomes, and demographic data. Certification signals trustworthiness to nonprofit clients and enterprise organisations that conduct supplier security reviews.

**ISO/IEC 27701:2025 — Privacy Information Management Systems (PIMS)**
- URL: https://www.iso.org/standard/27701
- A "certifiable extension" to ISO 27001 that adds privacy-specific controls aligned with GDPR and similar regulations. Volunteer management platforms that operate across jurisdictions (EU volunteers interacting with US nonprofits, or vice versa) should align their data governance frameworks with this standard to reduce regulatory risk.

---

### W3C & IETF Standards

**RFC 5545 — iCalendar (Internet Calendaring and Scheduling Core Object Specification)**
- URL: https://datatracker.ietf.org/doc/html/rfc5545
- The base data format for representing calendar events, to-dos, and scheduling information. Volunteer shift data (VEVENT components) should be exportable in iCalendar format so volunteers can add shifts to Google Calendar, Apple Calendar, or Outlook. The companion iTIP standard (RFC 2446) covers scheduling workflows such as REQUEST, REPLY, and CANCEL — directly applicable to shift-invitation and confirmation flows.

**RFC 4791 — CalDAV: Calendaring Extensions to WebDAV**
- URL: https://datatracker.ietf.org/doc/html/rfc4791
- Defines a standard protocol for calendar data access and synchronisation over HTTP. A volunteer management platform that exposes shift schedules via a CalDAV endpoint allows volunteers to subscribe to their personal schedule from any CalDAV-compatible calendar client, eliminating the need for manual calendar exports. CalDAV scheduling (RFC 6638) extends this to support server-side meeting negotiation.

**RFC 6238 — TOTP: Time-Based One-Time Password Algorithm**
- URL: https://datatracker.ietf.org/doc/html/rfc6238
- Specifies the standard underlying most authenticator apps (Google Authenticator, Authy, etc.). Volunteer coordinators with access to sensitive data (background check results, minor consent forms) should be protected by TOTP-based multi-factor authentication, which requires RFC 6238 compliance.

**W3C WCAG 2.2 — Web Content Accessibility Guidelines**
- URL: https://www.w3.org/TR/WCAG22/
- The internationally recognised benchmark for accessible digital content. Volunteer portals and kiosk check-in interfaces must achieve at minimum Level AA conformance (Level A is mandatory from May 2026 under HHS Section 504 for US organisations with 15+ employees). WCAG 2.2 introduces additional success criteria around mobile and touch interaction particularly relevant to QR-code check-in and mobile volunteer portals.

**W3C JSON-LD 1.1 and Schema.org Structured Data**
- URL: https://json-ld.org/ and https://schema.org/
- JSON-LD with schema.org vocabulary is Google's preferred format for machine-readable structured data embedded in web pages. Volunteer opportunity listing pages should use the schema.org `VolunteerWork`, `Event`, and `JobPosting` types to maximise discoverability via search engines and AI-powered recruitment aggregators. The full schema hierarchy is documented at https://schema.org/docs/full.html.

---

### Data Model & API Specifications

**OpenAPI Specification (OAS) 3.1**
- URL: https://swagger.io/specification/ and https://www.openapis.org/
- The de facto standard for describing RESTful HTTP APIs in a machine-readable, vendor-neutral format. OAS 3.1 (2021) added first-class support for webhooks alongside paths, making it the correct specification for documenting both the outbound REST API and the inbound webhook event catalogue of a volunteer management platform. API consumers can use the OpenAPI file to auto-generate client SDKs and interactive documentation.

**Webhooks / Callback Pattern (OpenAPI 3.1 §4.8.25)**
- URL: https://learn.openapis.org/specification/webhooks.html
- OAS 3.1 defines the `webhooks` map as a standard mechanism for documenting outbound event subscriptions. A volunteer management platform should emit webhook events for key state transitions (volunteer registered, shift confirmed, hours logged, waiver signed, background check completed) and document those events in an OAS 3.1 spec so integrating systems (CRMs, payroll, compliance tools) can subscribe without bespoke coding.

**RFC 7617 — The 'Basic' HTTP Authentication Scheme**
- URL: https://datatracker.ietf.org/doc/html/rfc7617
- Defines Basic authentication over HTTPS, which several volunteer management APIs (VolunteerHub, Better Impact) use as their authentication mechanism. While bearer tokens (RFC 6750) are generally preferred for new APIs, platform designers should be aware of this standard to maintain backward compatibility when supporting integrations with legacy nonprofit systems.

---

### Security & Authentication Standards

**OAuth 2.0 — RFC 6749 and RFC 6750**
- URLs: https://datatracker.ietf.org/doc/html/rfc6749 and https://datatracker.ietf.org/doc/html/rfc6750
- The industry-standard authorisation framework used by every major cloud and SaaS provider (Google, Microsoft, Salesforce, Blackbaud). A volunteer management platform must support OAuth 2.0 as both a consumer (for CRM integrations such as Salesforce and Blackbaud SKY) and a provider (so third-party applications can request scoped access to volunteer data without shared credentials).

**OpenID Connect 1.0 (OIDC)**
- URL: https://openid.net/developers/how-connect-works/
- Extends OAuth 2.0 with identity assertions and single sign-on (SSO). Nonprofits with existing Microsoft Entra ID, Google Workspace, or Okta identity providers should be able to log volunteer coordinators in via OIDC. OIDC also enables volunteer-facing social login (Google, Apple) to reduce onboarding friction.

**GDPR — Regulation (EU) 2016/679**
- URL: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Applies to any organisation that processes personal data of EU/EEA residents. Volunteer management platforms processing data for EU-based organisations — or those with EU volunteers — must identify a lawful basis under Art. 6 GDPR (typically consent or contract performance), implement data subject rights (access, erasure, portability), and maintain records of processing activities.

**CPRA/CCPA — California Consumer Privacy Act (as amended 2025)**
- URL: https://secureprivacy.ai/blog/ccpa-requirements-2026-complete-compliance-guide
- The primary US state-level privacy law, amended by the California Privacy Rights Act (CPRA). September 2025 regulatory amendments from the California Privacy Protection Agency (CPPA) created phased compliance requirements through 2030. Volunteer management platforms collecting data on California residents must provide rights to access, delete, and opt out of data sharing, with differentiated obligations based on organisation size and data volume.

**COPPA — Children's Online Privacy Protection Act (US)**
- Relevant to volunteer platforms that allow minor volunteers (under 13) to register or interact directly with the platform online. Platforms supporting youth volunteering programmes must implement verifiable parental consent workflows and restrict data collection from minors.

---

### MCP Server Specifications

The Model Context Protocol (MCP) is relevant if the volunteer management platform exposes AI assistant capabilities:

**Anthropic MCP (Model Context Protocol)**
- URL: https://modelcontextprotocol.io/
- An open protocol for connecting AI language models to external data sources and tools. An MCP server wrapping the volunteer management platform's API would allow AI assistants to query volunteer availability, draft shift reminder messages, analyse hours data, or recommend volunteer-to-role assignments — all within an AI chat interface used by volunteer coordinators. This is a differentiated capability not present in any current commercial platform.

---

## Similar Products — Developer Documentation & APIs

### Better Impact (Volunteer Impact)

- **Description:** Volunteer management SaaS serving over 85,000 organisations with a JSON-based REST API for profile data extraction. Used primarily for CRM-style data exports.
- **API Documentation:** https://support.betterimpact.com/en/articles/9824270-api
- **SDKs/Libraries:** Sample C# client available at https://github.com/BetterImpact/ApiClient
- **Developer Guide:** https://support.betterimpact.com/volunteerimpacthelp/en/help-articles/api/
- **Standards:** REST/JSON over HTTPS; HTTP Basic Authentication
- **Authentication:** HTTP Basic Auth (username/password scoped to module per API key)

---

### VolunteerHub

- **Description:** End-to-end volunteer lifecycle management platform with an Open API providing REST access to volunteer, shift, and hours data for third-party integration.
- **API Documentation:** https://support.volunteerhub.com/support/solutions/articles/60000610783-introduction-to-the-volunteerhub-api
- **Endpoints Reference:** https://support.volunteerhub.com/support/solutions/articles/60000610784-endpoints
- **Developer Guide:** Accessible in-product at `YOURORG.volunteerhub.com/openapi`; includes OpenAPI description file for connector generation (e.g., Microsoft Power Automate)
- **Standards:** REST/JSON; OpenAPI description file available; SSL required for all requests
- **Authentication:** HTTP Basic Auth over SSL (Base64-encoded username:password); Superuser access required to enable API

---

### Rosterfy

- **Description:** Large-scale volunteer and workforce scheduling platform with an API (v2) documented on Apiary, supporting CRM integrations, webhooks, and shift data synchronisation.
- **API Documentation:** https://rosterfyapiv2.docs.apiary.io/
- **Integrations Overview:** https://www.rosterfy.com/integrations/
- **Standards:** REST/JSON; webhook support for constituent create/update/delete events
- **Authentication:** Not publicly specified; API key or Bearer token likely based on Apiary structure

---

### VOMO (Virtuous Volunteer)

- **Description:** Volunteer management platform acquired by Virtuous CRM; provides a REST API with Bearer token authentication and webhook subscriptions for real-time event-driven integration with CRM and payment systems.
- **API Documentation & FAQs:** https://support.vomo.org/hc/en-us/articles/5456914714637-Virtuous-Volunteer-Client-API-FAQs
- **Webhook Setup Guide:** https://support.vomo.org/hc/en-us/articles/5461932751885-How-to-get-started-using-Virtuous-Volunteer-Webhooks
- **Standards:** REST/JSON; webhook POST events to subscriber URL
- **Authentication:** Bearer token (created in admin portal after API access is enabled)

---

### POINT Volunteer App

- **Description:** Consumer-focused volunteer opportunity aggregator with a REST/JSON API that allows third-party websites and mobile apps to embed vetted volunteer opportunities, handle instant signup, and track registration status.
- **API Documentation:** https://pointapp.org/api/
- **Standards:** REST/JSON; API key authentication
- **Authentication:** API key per integration partner

---

### Volunteer Scheduler Pro

- **Description:** Scheduling-focused volunteer management tool (originally built for faith communities) with an API enabling custom integrations, multi-org report generation, and mobile app data feeds.
- **API Documentation:** https://volunteerschedulerpro.com/api
- **Standards:** REST-based; details on request from vendor
- **Authentication:** Not publicly specified; contact vendor

---

### Blackbaud SKY API (Volunteer Management)

- **Description:** Blackbaud's unified cloud API platform (SKY API) provides REST endpoints for volunteer management operations within Blackbaud Raiser's Edge NXT and Church Management; covers volunteers, opportunities, positions, teams, assignments, and requirements.
- **API Documentation:** https://developer.sky.blackbaud.com/docs/services/volunteer/operations/ListAssignmentOccurrencesByVolunteerId
- **Developer Portal:** https://developer.blackbaud.com/skyapi
- **Full API Reference:** https://developer.blackbaud.com/skyapi/products
- **Volunteer Data Model (Nonprofit Cloud):** https://developer.salesforce.com/docs/atlas.en-us.nonprofit_cloud.meta/nonprofit_cloud/volunteer_mgmt_volunteer_management_data_model.htm
- **Standards:** REST/JSON; OpenAPI-compatible; full SDK support
- **Authentication:** OAuth 2.0 (Blackbaud SKY Identity)

---

### Salesforce Nonprofit Cloud / NPSP (Volunteers for Salesforce)

- **Description:** Salesforce's Nonprofit Cloud and the free Volunteers for Salesforce (V4S) package provide a fully documented data model for volunteer programmes — opportunities, jobs, shifts, hours, and volunteer profiles — accessible via the Salesforce REST, SOAP, Bulk, and Streaming APIs.
- **API Documentation:** https://developer.salesforce.com/docs/atlas.en-us.nonprofit_cloud.meta/nonprofit_cloud/volunteer_mgmt_standard_objects.htm
- **Data Model Reference:** https://developer.salesforce.com/docs/atlas.en-us.nonprofit_cloud.meta/nonprofit_cloud/volunteer_mgmt_volunteer_management_data_model.htm
- **AppExchange Listing (V4S):** https://appexchange.salesforce.com/appxListingDetail?listingId=a0N30000003JBggEAG
- **Standards:** REST/JSON, SOAP/XML, Bulk API 2.0, Platform Events (streaming)
- **Authentication:** OAuth 2.0 (Salesforce Identity)

---

### Twilio Programmable Messaging API

- **Description:** Industry-standard cloud communications API for sending and receiving SMS, MMS, and WhatsApp messages. Used by multiple volunteer platforms for shift reminders, confirmations, and two-way coordinator messaging.
- **API Documentation:** https://www.twilio.com/docs/messaging/api
- **Quickstart Guide:** https://www.twilio.com/docs/messaging/quickstart
- **Notify Service (bulk notifications):** https://www.twilio.com/docs/notify/quickstart/sms
- **SDKs/Libraries:** Official SDKs for Node.js, Python, Java, C#, Ruby, PHP, Go
- **Standards:** REST/JSON; webhook callbacks for delivery status
- **Authentication:** Account SID + Auth Token (Basic Auth); API Key pairs recommended for production

---

## Notes

**Emerging / Evolving Areas**

- **Offline-first PWA standards**: Service Worker API (W3C) and Background Sync API are relevant for implementing offline kiosk check-in; these are not yet universally standardised across browsers but are stable in Chromium-based environments typically used for kiosk deployments.
- **Verifiable credentials for volunteer certifications**: W3C Verifiable Credentials (VC) Data Model 2.0 (https://www.w3.org/TR/vc-data-model-2.0/) provides a standard for issuing tamper-proof digital certificates, which could replace PDF certificates of service and training completion records. Adoption is early but growing in the nonprofit sector.
- **Age verification for youth programmes**: No universal standard exists for online minor age verification beyond COPPA self-declaration. UK Age Appropriate Design Code (Children's Code) and emerging US state legislation (e.g., KOSA) may impose additional obligations on platforms with youth users.
- **AI/ML governance**: For platforms implementing volunteer-churn prediction, AI-powered shift assignment, or donor-conversion scoring, the EU AI Act (2024) classifies tools that make decisions affecting individuals' access to services as potentially "high-risk" systems requiring transparency and human oversight documentation. Platforms serving EU organisations should monitor this space.
