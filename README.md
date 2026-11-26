# Customer Operations Platform

> **A composable, vendor-independent customer operations platform for Formlabs.**

## 1. Project vision

We are designing and building a customer operations platform to replace Formlabs' reliance on Salesforce-centric workflows.

The goal is not simply to migrate Salesforce data into another CRM. We want to create a flexible platform that connects customer identity, customer accounts, support, commerce, CRM, internal operations, and automation into one coherent system.

The platform should use existing products where they provide strong capabilities and custom-built services where integration, security, orchestration, or business requirements demand more control.

We want to avoid recreating Salesforce as a large monolithic application. Instead, we will build a composable architecture in which each system has a clearly defined responsibility and can evolve or be replaced independently.

The initial implementation will be tailored to Formlabs, but the architecture should use reusable patterns and avoid unnecessary dependencies on Formlabs-specific assumptions.

### What we are building

A platform consisting of:

- A customer-facing web portal.
- A centralized identity and authorization layer.
- A backend API and integration layer.
- A CRM system.
- A customer support system.
- Commerce integrations.
- An automation and workflow engine.
- A reusable data migration framework.
- A canonical customer identity and data model.
- Operational infrastructure, observability, and analytics.

These components will work together while maintaining clear boundaries and ownership.

---

## 2. Guiding principles

### 2.1 Composable, not monolithic

Each system should have a defined responsibility.

We should use existing platforms when they solve a problem well rather than rebuilding everything ourselves.

Custom services should provide the missing functionality, integration, security, and orchestration between those platforms.

### 2.2 Vendor independence

The platform must not become tightly coupled to one CRM, support platform, commerce system, or automation engine.

Integrations should be implemented through reusable adapters and well-defined interfaces.

Replacing Twenty with another CRM, for example, should not require rebuilding the customer portal or identity architecture.

### 2.3 Centralized identity and authorization

Customer identity must be independent of the CRM and support systems.

The platform should establish a stable identity for each customer and manage authentication, application sessions, authorization, and access to connected systems.

Third-party systems may have their own identity requirements and authentication mechanisms. These should be handled through controlled, vendor-specific integrations.

### 2.4 Clear data ownership

Every business domain must have a defined authoritative system.

For example:

| Domain | Proposed system of record |
|---|---|
| Customer authentication | Microsoft Entra External ID or another selected identity provider |
| Customer support | Zendesk |
| Commerce and orders | Shopify |
| CRM relationships | Twenty |
| Platform identity mapping | Platform database |
| Operational integration state | Platform database |
| Analytics | BigQuery |

The exact ownership boundaries will be documented and validated before implementation.

### 2.5 Security by design

The frontend must never have unrestricted access to privileged third-party APIs.

Sensitive operations should pass through backend services that enforce authentication, authorization, customer-level access restrictions, validation, and audit logging.

### 2.6 Automation without architectural dependency

n8n will be our preferred workflow automation platform.

However, the architecture must not depend on n8n for core business logic, identity, integration security, or data migration.

If we replace n8n in the future, the platform's fundamental capabilities should remain intact.

### 2.7 Practical infrastructure

Start with a relatively simple deployment that can be operated and maintained by a small team.

Design for future scale, but do not introduce distributed infrastructure, Kubernetes, Kafka, or unnecessary microservices before there is a demonstrated need.

---

## 3. Initial technology direction

The following table distinguishes explicitly selected technologies from proposals that still require validation.

| Area | Technology | Status |
|---|---|---|
| Frontend | Next.js | Agreed |
| Backend | TypeScript / NestJS | Agreed |
| Initial infrastructure | DigitalOcean Droplet | Agreed |
| Deployment management | Coolify | Preferred |
| Containers | Docker | Preferred |
| Object storage | DigitalOcean Spaces / S3-compatible | Agreed |
| Operational database | PostgreSQL | Proposed |
| Cache / lightweight queue | Redis | Proposed |
| Customer identity | Microsoft Entra External ID | Candidate |
| CRM | Twenty | Preferred |
| Customer support | Zendesk | Preferred |
| Commerce | Shopify | Existing system / integration |
| Automation | n8n | Preferred |
| Analytics | BigQuery | Proposed |
| Diagrams | diagrams.net / Draw.io | Preferred |
| Source control | GitHub | Agreed |

These choices are not all final architectural decisions. We will validate licensing, capabilities, operational complexity, and integration constraints before locking them down.

---

## 4. High-level architecture

The platform will be organized into logical layers.

```text
                         CUSTOMERS
                             |
                             v
                    CUSTOMER PORTAL
                         Next.js
                             |
                             v
                  PLATFORM API / BACKEND
                         NestJS
                             |
             +-------------+-------------+
             |             |             |
             v             v             v
         IDENTITY      INTEGRATION    AUTHORIZATION
          LAYER          LAYER          / AUDIT
             |             |
             |       +-----+-----+----------+
             |       |           |          |
             v       v           v          v
          ENTRA    ZENDESK     SHOPIFY     TWENTY
             |
             |
       PLATFORM DATABASE
             |
       +-----+-------------------+
       |                         |
       v                         v
    AUTOMATION              MIGRATION
      n8n                    ENGINE
       |                         |
       +-------------+-----------+
                     |
                     v
              DATA / ANALYTICS
                  BigQuery
```

This is a conceptual view, not a final deployment diagram.

The architecture will be decomposed into independently documented components, responsibilities, interfaces, and trust boundaries.

### 4.1 Customer portal

The customer portal will be implemented using Next.js.

It will provide a unified entry point for customer-facing functionality, such as:

- Customer authentication.
- Account information.
- Customer profile.
- Order history.
- Support tickets.
- Support conversations.
- Relevant customer resources.
- Future self-service capabilities.

The portal should not directly own business data from Shopify, Zendesk, or Twenty.

It will retrieve and update information through the platform backend.

The frontend should be modular, with separate functional areas such as:

- `/account`
- `/support`
- `/orders`
- `/profile`

These are illustrative routes; final information architecture will be designed separately.

### 4.2 Platform backend

The backend will use TypeScript and NestJS.

It will be the main application boundary between the frontend, identity provider, internal services, and third-party platforms.

Responsibilities include:

- Application APIs.
- Session validation.
- Authorization.
- Customer identity resolution.
- Business rules.
- Integration adapters.
- API request validation.
- Vendor-specific token exchange.
- Audit logging.
- Webhook handling.
- Background job coordination.
- Operational reconciliation.

The backend should be structured as a modular application initially, rather than immediately split into microservices.

Potential modules:

- Identity
- Customers
- Organizations
- Accounts
- Support
- Commerce
- CRM
- Integrations
- Authorization
- Audit
- Webhooks
- Jobs
- Migration

Modules should have explicit interfaces and ownership boundaries.

### 4.3 Identity and authentication

Identity is one of the most important architectural decisions.

We do not want Zendesk or the CRM to become the authoritative customer identity provider.

Microsoft Entra External ID is the current candidate for customer authentication. We will evaluate its capabilities, licensing, customer identity lifecycle, and integration requirements before committing.

The identity architecture should distinguish:

1. Authentication: establishing who the customer is.
2. Application session: maintaining an authenticated session with our platform.
3. Authorization: determining what the customer can access.
4. External identity mapping: connecting the platform identity to identities in other systems.
5. Vendor-specific authentication: obtaining or exchanging credentials required by external platforms.

The backend should manage the controlled exchange of vendor-specific credentials and assertions.

Examples include:

- Zendesk Messaging JWT-based authentication, where supported by the selected Zendesk configuration.
- Shopify Customer Account API authentication using its supported OAuth 2.0 flows, including PKCE where required.
- Internal service-to-service authentication.

We must not assume that a Microsoft identity token can simply be reused as a Shopify or Zendesk credential.

All external authentication flows will be designed according to the relevant vendor's supported protocols.

### 4.4 Customer identity registry

A customer may exist in several systems with different identifiers.

For example:

- Microsoft Entra user ID.
- Shopify customer ID.
- Zendesk user ID.
- Twenty person ID.
- Legacy Salesforce contact ID.

The platform should maintain its own stable internal customer identifier and map external identities to it.

Email address alone must not be treated as a reliable universal identity key.

The identity registry should support:

- Multiple external identifiers per customer.
- Multiple email addresses.
- Customer and company relationships.
- Identity linking.
- Duplicate detection.
- Merge operations.
- Split or correction operations.
- Identity provenance.
- Auditable changes.

This registry will provide the foundation for a consistent customer view across systems.

---

## 5. External platform integrations

### 5.1 Zendesk — customer support

Zendesk will remain the dedicated support platform.

It will own support-specific functionality, including:

- Tickets.
- Conversations.
- Support agents.
- Ticket workflows.
- Support status.
- Support-related metadata.
- Support interactions.

The platform will integrate with Zendesk through backend adapters.

The customer portal should provide access to relevant support functionality without exposing unrestricted Zendesk credentials or APIs to the browser.

An agent workspace may also be integrated into the architecture, potentially through Zendesk apps or other controlled internal interfaces.

Zendesk is a support system, not the master customer identity system.

### 5.2 Shopify — commerce

Shopify will remain responsible for commerce functionality.

It will own commerce-specific data and operations, including:

- Customer commerce accounts.
- Orders.
- Order status.
- Products.
- Transactions and relevant commerce records.

The platform backend will expose customer-scoped commerce information to the portal.

The backend must respect Shopify's supported customer authentication and API authorization model.

We should not duplicate Shopify's order management or commerce functionality unnecessarily.

### 5.3 Twenty — CRM

Twenty is the preferred CRM candidate.

It will provide CRM capabilities such as:

- People.
- Companies.
- Relationships.
- Opportunities, where supported and appropriate.
- CRM notes and activities.
- Internal customer relationship information.

The platform identity registry and CRM records must remain conceptually separate.

Twenty will be an operational CRM, not the universal source of truth for every customer-related domain.

We will validate Twenty's API capabilities, data model, customization options, and integration requirements before finalizing the CRM design.

### 5.4 Microsoft Entra

Microsoft Entra is the preferred identity ecosystem.

We will evaluate the appropriate separation between:

- Workforce identity for internal Formlabs users.
- External customer identity for portal users.
- Application registrations.
- Service principals.
- API permissions.
- Role and group-based authorization.
- Vendor-specific authentication integrations.

Internal and customer identity flows must not be conflated.

---

## 6. Integration architecture

The platform must support integrations with existing and future systems.

We should avoid implementing every integration as a collection of unrelated API calls scattered throughout the codebase.

Instead, create a common integration architecture.

### 6.1 Integration adapters

Each external system should have an adapter responsible for communicating with that system.

Examples:

- Shopify adapter.
- Zendesk adapter.
- Twenty adapter.
- Microsoft identity adapter.
- Future ERP adapter.
- Future data warehouse adapter.

Adapters should provide consistent infrastructure for:

- Authentication.
- Configuration.
- API communication.
- Schema handling.
- Error normalization.
- Retry behavior.
- Logging.
- Observability.
- Rate limiting.
- Webhook processing.

However, we should not force all integrations into a simplistic CRUD abstraction. Each vendor has different semantics and capabilities.

The adapter interface should preserve those differences where necessary.

### 6.2 Integration registry

The platform should maintain an integration registry describing:

- Registered integrations.
- Integration identifiers.
- Configuration references.
- Authentication method.
- Capabilities.
- Supported operations.
- Schema versions.
- Health status.
- Synchronization settings.

Credentials must be stored in a secure secrets-management mechanism, never in source control.

### 6.3 Synchronous and asynchronous operations

Not every operation should be performed synchronously.

Synchronous operations are appropriate for interactive application requests where a response is required immediately.

Asynchronous operations are appropriate for:

- Bulk synchronization.
- Webhook processing.
- Reconciliation.
- Long-running operations.
- External system retries.
- Migration workloads.
- Scheduled processing.

We will define explicit boundaries between these operation types.

### 6.4 Reliability

Integration reliability must be designed from the beginning.

Important mechanisms include:

- Idempotency.
- Retry with exponential backoff.
- Dead-letter handling.
- Request correlation IDs.
- Structured logs.
- Error classification.
- Rate-limit handling.
- Webhook signature validation.
- Event deduplication.
- Reconciliation jobs.

A transactional outbox or equivalent reliable event publication mechanism should be evaluated.

PostgreSQL-backed jobs or a lightweight queue may be sufficient initially. Redis can be introduced where it provides a clear operational benefit.

n8n should not be the only mechanism responsible for receiving and reliably processing critical platform events.

---

## 7. Automation and workflows

n8n will be our preferred automation and workflow engine.

It will handle workflows that coordinate actions across systems.

Examples include:

- Customer data synchronization.
- CRM updates.
- Support-related automation.
- Notifications.
- Scheduled reconciliation.
- Operational workflows.
- Data enrichment.
- Cross-system business processes.

The distinction between the platform backend and n8n is important.

**NestJS owns application behavior and core business rules.**

**n8n coordinates workflows and automations.**

The backend should expose secure, versioned interfaces that n8n can call.

n8n should not become a substitute for the integration architecture or a repository of critical business logic that cannot be independently tested or maintained.

We should keep n8n's database separate from the platform database.

---

## 8. Salesforce migration framework

A major part of this project is moving away from Salesforce without losing important business data, relationships, or operational history.

We also want to develop a reusable migration framework that can be used for other migration projects in the future.

This is not simply a collection of scripts for importing CSV files.

It should be an independent migration engine with reusable capabilities.

### 8.1 Migration objectives

The initial migration will move relevant Salesforce data into the appropriate destination systems.

Likely destinations include:

- Twenty for CRM data.
- Zendesk for support data.
- Shopify for commerce-related data only where appropriate.
- Platform database for identity mappings and platform-owned data.
- Object storage for files and attachments where appropriate.
- BigQuery for historical or analytical data where appropriate.

We must not assume that every Salesforce object should be copied into one destination.

Each entity must be evaluated according to its business meaning and destination ownership.

### 8.2 Migration engine capabilities

The migration framework should support:

**Discovery and profiling**
- Salesforce schema discovery.
- Object and field inventory.
- Record counts.
- Relationship discovery.
- Data quality profiling.
- Required-field analysis.
- Custom field identification.
- Dependency discovery.

**Mapping and transformation**
- Source-to-destination mapping.
- Mapping suggestions.
- Manual mapping overrides.
- Field transformations.
- Value normalization.
- Relationship resolution.
- Conditional migration rules.
- Unsupported field handling.

**Execution**
- Dry runs.
- Batch processing.
- Dependency-aware loading.
- Rate-limit awareness.
- Checkpoints.
- Resumable execution.
- Retry behavior.
- Error reporting.
- Progress tracking.

**Identity and relationships**
- Source-to-destination ID mapping.
- External ID preservation.
- Relationship reconstruction.
- Duplicate handling.
- Person and company resolution.

**Files and attachments**
- Attachment discovery.
- ContentDocument and related file handling.
- Binary transfer.
- Metadata preservation.
- Destination-specific attachment handling.
- Verification.

**Validation and reconciliation**
- Source and destination record counts.
- Field-level validation.
- Relationship validation.
- Attachment validation.
- Transformation verification.
- Error summaries.
- Reconciliation reports.

### 8.3 Initial Salesforce mapping candidates

The following are preliminary mapping hypotheses, not approved migration mappings.

| Salesforce entity | Potential destination |
|---|---|
| Account | Twenty Company |
| Contact | Twenty Person |
| Lead | Twenty Person or another destination, depending on business rules |
| Opportunity | Twenty Opportunity, subject to capability validation |
| Task | Appropriate CRM activity or timeline representation |
| Event | Appropriate CRM activity or timeline representation |
| Case | Zendesk Ticket |
| EmailMessage | Zendesk comment or conversation, subject to semantics and feasibility |
| ContentDocument / ContentVersion | Object storage and/or destination attachments |
| Notes | Twenty notes or timeline representation |
| Custom objects | Requires individual semantic analysis |

Migration decisions must preserve business meaning, not just field names.

For example, a Salesforce Case and a Zendesk Ticket may look similar, but their lifecycle, relationships, permissions, and historical data may differ.

### 8.4 Migration architecture independence

The migration engine must not be coupled to Salesforce, Twenty, Zendesk, or n8n.

It should use the same integration adapter principles as the main platform where appropriate.

However, migration-specific functionality such as bulk loading, dependency management, checkpoints, and reconciliation must remain in the migration subsystem.

n8n may orchestrate migration-related workflows, but it will not be the migration engine.

### 8.5 Reusability

The migration engine should eventually support:

- Salesforce to Twenty.
- Salesforce to Zendesk.
- Other CRM migrations.
- CRM-to-CRM migrations.
- Bulk data imports.
- Historical data transfers.
- Future platform migrations.

The design should make source and destination connectors replaceable.

---

## 9. Data architecture

The platform will use PostgreSQL as its initial operational database candidate.

We must distinguish platform-owned data from data owned by external applications.

### 9.1 Database ownership

Each major application should have its own database or clearly isolated database ownership.

For example:

- Platform database: identity mappings, platform configuration, audit records, integration state.
- Twenty database: CRM-owned data.
- n8n database: workflow configuration and execution data.

We should avoid having multiple applications directly modify each other's internal tables.

Communication should happen through supported APIs and defined integration interfaces.

### 9.2 Canonical data model

The platform should define a canonical model for important cross-system concepts.

Initial concepts include:

- Person.
- Company.
- Customer.
- External identity.
- Account relationship.
- Order reference.
- Support ticket reference.
- Integration.
- External record.
- Audit event.

The canonical model is not intended to replace every vendor's schema.

It provides a stable representation for identity resolution, integration, and cross-system operations.

### 9.3 Analytics

BigQuery is the proposed analytics destination.

Operational databases should not become the primary platform for large analytical workloads.

The eventual analytics architecture should support:

- Data extraction.
- Historical reporting.
- Cross-system customer analysis.
- Migration validation.
- Operational reporting.
- Data quality monitoring.

The analytics architecture will be designed separately.

---

## 10. Customer experience and internal operations

The architecture has two major user groups.

### 10.1 Customers

Customers will interact primarily through the Next.js portal.

The intended experience is a unified interface for account and support-related operations, with commerce information available where appropriate.

Customers should not need to understand which backend platform owns a particular piece of information.

### 10.2 Internal Formlabs users

Internal users will use the systems best suited to their responsibilities.

Examples:

- Support agents use Zendesk.
- CRM users use Twenty.
- Administrators use controlled internal platform interfaces.
- Workflow operators use n8n.
- Platform administrators use deployment and monitoring tools.

We should avoid building a custom agent workspace unless there is a clear business need.

Where useful, we can extend existing systems through supported applications and integrations.

Internal administrative interfaces should be protected using workforce identity, role-based authorization, and appropriate network restrictions.

---

## 11. Infrastructure and deployment

### 11.1 Initial environment

The initial deployment will use one DigitalOcean Droplet.

Coolify will be used as the preferred deployment control plane.

Services will run in Docker containers.

The deployment should be organized into logical groups:

- Core platform.
- Customer frontend.
- Backend API.
- Identity integration.
- CRM.
- Automation.
- Databases.
- Cache and jobs.
- Migration workers.
- Observability.
- Supporting infrastructure.

The logical grouping does not imply that every component needs a separate server or deployment immediately.

### 11.2 Design for scale-out

The initial single-Droplet deployment is a starting point, not a permanent architectural constraint.

We should design the system so that components can later be separated.

Potential future separation:

- PostgreSQL onto dedicated managed or self-hosted infrastructure.
- Background workers onto separate compute.
- Migration workers onto dedicated compute.
- Automation onto separate infrastructure.
- Object storage outside the application server.
- Monitoring and logging onto dedicated infrastructure.

Avoid relying on local container storage for important persistent data.

### 11.3 Object storage

DigitalOcean Spaces or another S3-compatible service will be used for object storage.

Potential uses:

- Migration files.
- Attachments.
- Export artifacts.
- Import artifacts.
- Documents.
- Application-generated files.

Application code should use an abstraction compatible with S3 APIs rather than depending on one provider's proprietary behavior.

### 11.4 Environments

We should maintain clear separation between:

- Development.
- Staging.
- Production.

Secrets, credentials, and environment-specific configuration must be externalized.

Production data must not be casually copied into development environments.

### 11.5 Backups and disaster recovery

The architecture must include:

- Encrypted backups.
- Backups outside the primary Droplet.
- PostgreSQL backup strategy.
- Object storage recovery considerations.
- Documented restore procedures.
- Regular restore tests.
- Recovery time objective (RTO).
- Recovery point objective (RPO).

A single Droplet is a single point of failure. We must acknowledge and document this limitation.

---

## 12. Security architecture

Security will be a cross-cutting architectural concern.

Initial requirements include:

- Centralized authentication.
- Explicit authorization.
- Customer-level data isolation.
- Role-based access control.
- Secure service-to-service authentication.
- Secure vendor credential storage.
- Webhook signature validation.
- API input validation.
- Audit logging.
- Least-privilege access.
- Restricted administrative interfaces.
- TLS for external communication.
- Secret rotation procedures.
- Secure backup handling.

The backend must validate access to customer-owned resources on every relevant operation.

We must not rely exclusively on frontend visibility rules or vendor record IDs to establish authorization.

Sensitive actions should produce auditable events.

---

## 13. Events, background processing, and reconciliation

The platform will need to handle changes that originate from external systems.

Examples include:

- Shopify order updates.
- Zendesk ticket updates.
- CRM record changes.
- Identity changes.
- Customer profile updates.

The event architecture should support:

- Webhook ingestion.
- Event validation.
- Event normalization.
- Idempotent processing.
- Retry policies.
- Dead-letter handling.
- Correlation IDs.
- Processing status.
- Reconciliation.

A reliable event-processing design should be established before implementing critical cross-system workflows.

We will evaluate a transactional outbox pattern and PostgreSQL-backed processing as initial options.

---

## 14. Observability and operations

The platform must be maintainable and diagnosable.

Potential tools include:

- Uptime Kuma for service availability monitoring.
- Prometheus for metrics.
- Grafana for dashboards.
- Loki for logs.
- OpenTelemetry for instrumentation and traces.
- Sentry for application error reporting.

These are candidates, not a commitment to deploy every tool.

The initial observability setup should prioritize:

- Application errors.
- API latency.
- Integration failures.
- Background job failures.
- Webhook processing.
- Database health.
- Service availability.
- Resource utilization.
- Migration progress and errors.

Logs should include correlation identifiers so that a customer request can be traced across backend services and integrations.

---

## 15. Future capabilities

The architecture should leave room for additional capabilities without requiring them in the initial release.

Potential future developments include:

### Unified customer search

A unified search layer could make customer information from multiple systems discoverable through one interface.

Potential technologies include Meilisearch or Typesense.

Search results must enforce document-level authorization and must not expose information simply because it is indexed.

### Customer 360 view

A unified customer context could combine:

- Identity.
- Company relationships.
- Orders.
- Support history.
- CRM activities.
- Relevant customer interactions.

The platform should retrieve authoritative information from its owning systems rather than creating uncontrolled duplicate records.

### Internal operational dashboards

Potential future capabilities include:

- Integration health.
- Synchronization status.
- Data quality.
- Migration monitoring.
- Workflow execution.
- Customer identity resolution.
- Administrative operations.

### Additional integrations

The adapter architecture should allow future integrations with ERP, finance, logistics, marketing, product, and other business systems.

---

## 16. Architecture decisions and open questions

We will maintain explicit architecture decisions rather than allowing important choices to become implicit.

Each decision should be categorized as:

- **Agreed:** explicitly selected.
- **Proposed:** recommended but not yet approved.
- **Open:** requires research or discussion.

Important topics requiring further work include:

1. Final customer identity provider and licensing model.
2. Customer identity lifecycle and account recovery.
3. Authorization model and customer/company relationships.
4. Zendesk authentication and messaging integration details.
5. Shopify Customer Account API integration.
6. Twenty API capabilities and CRM data model.
7. Canonical customer data model.
8. Integration adapter contract.
9. Webhook and event-processing architecture.
10. Background job and queue implementation.
11. Migration engine design and connector contract.
12. Salesforce object inventory and migration mapping.
13. File and attachment migration strategy.
14. Analytics data pipeline.
15. Backup and disaster recovery strategy.
16. Observability stack.
17. Production network and security architecture.

These decisions should be documented in Architecture Decision Records (ADRs).

---

## 17. Development and repository structure

GitHub will be the source of truth for architecture documentation, diagrams, specifications, decisions, and implementation.

The initial repository should prioritize documentation rather than premature application scaffolding.

Proposed structure:

```text
customer-operations-platform/
│
├── README.md
│
├── docs/
│   │
│   ├── architecture/
│   │   ├── 00-overview.md
│   │   ├── 01-system-context.md
│   │   ├── 02-container-architecture.md
│   │   ├── 03-deployment-architecture.md
│   │   ├── 04-network-architecture.md
│   │   ├── 05-identity-and-security.md
│   │   ├── 06-integration-architecture.md
│   │   ├── 07-data-architecture.md
│   │   ├── 08-event-architecture.md
│   │   └── 09-observability.md
│   │
│   ├── diagrams/
│   │   ├── context/
│   │   ├── containers/
│   │   ├── deployment/
│   │   ├── identity/
│   │   ├── integrations/
│   │   ├── data/
│   │   ├── migration/
│   │   └── drawio/
│   │
│   ├── specifications/
│   │   ├── customer-portal/
│   │   ├── identity/
│   │   ├── backend/
│   │   ├── integrations/
│   │   ├── automation/
│   │   ├── migration/
│   │   └── infrastructure/
│   │
│   ├── migration/
│   │   ├── salesforce-inventory.md
│   │   ├── mapping-strategy.md
│   │   ├── transformation-rules.md
│   │   └── validation-strategy.md
│   │
│   ├── adr/
│   │   └── README.md
│   │
│   └── operations/
│       ├── deployment.md
│       ├── backup-and-restore.md
│       ├── monitoring.md
│       └── disaster-recovery.md
│
└── .gitignore
```

The structure can evolve as the project develops.

### Diagramming conventions

Editable diagrams.net (`.drawio`) files will be the primary format for architecture diagrams.

Mermaid will be used where it is particularly effective, such as:

- Sequence diagrams.
- Entity relationship diagrams.
- Workflow diagrams.
- State transitions.
- Lightweight technical documentation.

Diagrams and written specifications must remain consistent.

---

## 18. Proposed implementation phases

We will approach the project incrementally.

### Phase 1 — Architecture and design

Objectives:

- Establish the system context.
- Define boundaries and responsibilities.
- Create the initial architecture diagrams.
- Identify trust boundaries.
- Define identity principles.
- Define integration principles.
- Establish data ownership.
- Create initial ADRs.
- Identify technical risks and open decisions.

Deliverables:

- System context diagram.
- Container architecture diagram.
- Initial deployment diagram.
- Identity architecture.
- Integration architecture.
- Initial canonical data model.
- Architecture decision records.

### Phase 2 — Infrastructure foundation

Objectives:

- Prepare the DigitalOcean environment.
- Install and configure Coolify.
- Establish Docker deployment conventions.
- Configure networking and TLS.
- Establish PostgreSQL and object storage.
- Implement secrets and environment configuration.
- Establish backups.
- Configure staging and production boundaries.

### Phase 3 — Platform foundation

Objectives:

- Initialize the Next.js application.
- Initialize the NestJS backend.
- Establish backend module boundaries.
- Implement application configuration.
- Establish database migrations.
- Implement structured logging.
- Implement API validation.
- Establish error handling.
- Implement initial authorization foundations.

### Phase 4 — Identity and customer registry

Objectives:

- Integrate the selected identity provider.
- Implement customer application sessions.
- Define customer and company identity.
- Build external identity mappings.
- Implement identity resolution.
- Establish authorization policies.
- Implement audit events.

### Phase 5 — Integration foundation

Objectives:

- Establish the adapter architecture.
- Implement initial Zendesk integration.
- Implement initial Shopify integration.
- Implement initial Twenty integration.
- Establish webhook handling.
- Implement background processing.
- Establish retries and reconciliation.

### Phase 6 — Customer portal

Objectives:

- Implement authentication.
- Build the customer account experience.
- Integrate customer profile information.
- Integrate Shopify order history.
- Integrate Zendesk support functionality.
- Implement customer-scoped backend operations.
- Validate authorization and data isolation.

### Phase 7 — Automation

Objectives:

- Deploy n8n.
- Establish secure backend integration.
- Implement selected cross-system workflows.
- Add operational monitoring.
- Document workflow ownership and failure handling.

### Phase 8 — Migration framework

Objectives:

- Build the independent migration engine.
- Implement source and destination connectors.
- Add schema discovery.
- Add mapping and transformation capabilities.
- Implement dry runs.
- Implement resumable execution.
- Implement validation and reconciliation.
- Test against representative Salesforce data.

### Phase 9 — Salesforce migration and transition

Objectives:

- Inventory Salesforce data.
- Finalize mapping rules.
- Identify unsupported or custom entities.
- Execute migration rehearsals.
- Validate data and relationships.
- Migrate attachments and historical records.
- Perform business acceptance testing.
- Plan cutover.
- Run systems in parallel where required.
- Retire Salesforce only after the migration and operational transition are validated.

### Phase 10 — Hardening and expansion

Objectives:

- Improve operational resilience.
- Validate disaster recovery.
- Optimize deployment topology.
- Expand observability.
- Evaluate unified search.
- Expand integrations.
- Review performance and security.
- Document operational procedures.

These phases are a proposed sequence. We may adjust the order based on dependencies and business priorities.

---

## 19. What we are deliberately not doing initially

To keep the project manageable, we will avoid:

- Rebuilding all Salesforce functionality.
- Building a custom CRM when Twenty is sufficient.
- Rebuilding Zendesk support functionality.
- Rebuilding Shopify commerce functionality.
- Making the frontend directly responsible for vendor integrations.
- Treating n8n as the core backend.
- Building the migration engine inside n8n.
- Introducing microservices without a clear reason.
- Deploying Kubernetes prematurely.
- Introducing Kafka without a demonstrated event-streaming requirement.
- Duplicating all vendor data into a central operational database.
- Building a custom agent workspace before understanding actual requirements.
- Treating email addresses as universal customer identifiers.
- Making one Droplet a permanent infrastructure assumption.

We will prioritize maintainability, clear ownership, and operational simplicity.

---

## 20. Definition of success

The project will be successful when:

1. Customers can authenticate through a centralized identity architecture.
2. Customers can access relevant account and support information through one portal.
3. Shopify, Zendesk, and Twenty operate as distinct systems with clear responsibilities.
4. The platform securely connects those systems.
5. Customer identity can be resolved across multiple external systems.
6. Integrations are reusable, observable, and replaceable.
7. Business workflows can be automated without embedding core application logic in n8n.
8. Salesforce data can be migrated through a repeatable and verifiable process.
9. Migration execution can be paused, resumed, validated, and reconciled.
10. The infrastructure can evolve beyond a single Droplet.
11. The system can be operated, monitored, backed up, and recovered.
12. The architecture can accommodate future business systems without requiring a fundamental redesign.

---

## 21. How we will work

This repository will be the shared engineering workspace for the project.

We will work collaboratively and iteratively.

The approach:

1. Discuss the problem and business requirements.
2. Explore architectural options.
3. Evaluate trade-offs.
4. Document the recommended design.
5. Create or update diagrams.
6. Record important decisions in ADRs.
7. Review the design for consistency, security, and operational impact.
8. Only then move into implementation.

We will not treat an initial proposal as an unquestionable requirement. Technology choices and architectural assumptions should be challenged when there is a better option.

Documentation should be specific enough to guide implementation, but should not pretend that unresolved decisions have already been made.

### Documentation standards

- Keep diagrams editable.
- Keep architecture decisions traceable.
- Identify assumptions explicitly.
- Document system ownership.
- Document external API dependencies.
- Record security implications.
- Include operational considerations.
- Update documentation when architecture changes.
- Prefer clear interfaces and contracts over vague component descriptions.

---

## 22. Immediate next steps

The first architectural deliverable will be:

**Architecture Blueprint 01 — System Context and Boundaries**

It will define:

- External actors.
- Customer-facing applications.
- Internal applications.
- Core platform components.
- External vendor systems.
- System responsibilities.
- Data ownership boundaries.
- Trust boundaries.
- Authentication relationships.
- Integration relationships.

After that, we will move into the container architecture and deployment architecture.

The objective is to establish a coherent architecture before writing substantial application code.

---

## Final statement

We are building a composable customer operations platform, not just replacing Salesforce.

The platform will connect identity, CRM, support, commerce, automation, and data through a secure, reusable integration architecture.

We will use established products where they provide value, build custom services where control and flexibility are needed, and maintain clear ownership between components.

The architecture should be practical to deploy today, maintainable by a small engineering team, and flexible enough to support Formlabs' future operational needs.

**Design carefully. Keep boundaries clear. Build incrementally. Avoid unnecessary complexity.**
