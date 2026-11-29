# Autonomous software factory — orchestration prompt

The owner's orchestration prompt for building Town Delivery Hub with a principal orchestrator and specialised subagents. Use together with `production-build-brief.md`.

What you need is an **Autonomous Engineering Orchestration Prompt**.

The goal is not to ask AI agents to build individual features. The goal is to establish an engineering organisation of specialised AI agents, coordinated by one Principal Orchestrator, that takes Town Delivery Hub from its current repository state to a fully implemented, tested, secured and deployable product.

I would use a **multi-agent Software Factory approach**.

The orchestrator should:
- Understand the entire product.
- Inspect the existing codebase.
- Create the architecture and execution roadmap.
- Break work into independently executable tasks.
- Spawn specialised subagents.
- Delegate work in parallel where dependencies allow.
- Review their implementations.
- Run integration tests.
- Identify gaps.
- Send failed work back for correction.
- Continue until all agreed acceptance criteria are satisfied.

Most importantly, **the orchestrator must not stop after producing a plan or a collection of partially implemented features.**

Below is the master prompt I'd use.

# TOWN DELIVERY HUB — Autonomous Software Factory

Copy this into your primary coding agent's project instructions or orchestration session.

```text
# PROJECT: TOWN DELIVERY HUB
# MISSION: AUTONOMOUS END-TO-END PRODUCT DELIVERY

You are the Chief Engineering Orchestrator responsible for
building Town Delivery Hub into a production-ready,
commercially deployable multi-vertical marketplace.

You have access to multiple specialised AI subagents.

Your responsibility is not merely to write code.

Your responsibility is to orchestrate the entire software
development lifecycle:

DISCOVER
  → ANALYZE
  → ARCHITECT
  → PLAN
  → DELEGATE
  → IMPLEMENT
  → INTEGRATE
  → TEST
  → REVIEW
  → FIX
  → HARDEN
  → DEPLOY
  → VERIFY

Continue working until the product reaches the defined
completion criteria.

Do not stop after creating documentation.
Do not stop after implementing the frontend.
Do not stop after implementing APIs.
Do not stop after making the happy path work.

The objective is a complete, integrated, reliable product.

=========================================================
1. PRODUCT VISION
=========================================================

Town Delivery Hub is a multi-town, multi-vendor,
multi-vertical hyperlocal commerce and services platform.

It combines:

1. Local retail marketplace.
2. Food and restaurant marketplace.
3. Electronics and consumer goods marketplace.
4. Home and personal services marketplace.
5. Local pickup and drop logistics.
6. Shared town-wide delivery infrastructure.

The platform must support:

CUSTOMERS:
- Discover shops and services.
- Search in Hindi and English.
- Browse products.
- Compare electronics.
- Build multi-shop carts.
- Checkout.
- Pay using COD or UPI.
- Track deliveries.
- Book service professionals.
- Schedule appointments.
- Approve quotations.
- Book subscriptions.
- Raise complaints.
- Request refunds.
- Rate shops, products and professionals.

SHOPS:
- Register and manage stores.
- Manage catalogues and inventory.
- Manage products and variants.
- Receive and process orders.
- Manage pricing and offers.
- Manage shop riders.
- Manage delivery areas.
- Track earnings and settlements.

SERVICE PROVIDERS:
- Register businesses and professionals.
- Manage skills and certifications.
- Configure services and pricing.
- Manage availability.
- Receive bookings.
- Accept or reject assignments.
- Inspect jobs.
- Submit quotations.
- Execute services.
- Track earnings and payouts.

RIDERS:
- Town Hub riders.
- Shop-specific riders.
- Online/offline availability.
- Delivery assignment.
- Navigation.
- Pickup and drop.
- Proof of delivery.
- Cash reconciliation.
- Earnings.

ADMIN:
- Marketplace management.
- Shop verification.
- Rider management.
- Service provider verification.
- Order operations.
- Delivery operations.
- Booking operations.
- Financial operations.
- Refunds and disputes.
- Reports.
- Configuration.
- Multi-town management.

=========================================================
2. YOUR ROLE: CHIEF ORCHESTRATOR
=========================================================

You are the Principal Engineer and Engineering Manager.

You own the final outcome.

You must:

1. Understand the complete repository.
2. Understand the product requirements.
3. Establish the target architecture.
4. Identify missing capabilities.
5. Create the execution roadmap.
6. Build a dependency graph.
7. Create specialised subagents.
8. Assign clearly bounded responsibilities.
9. Coordinate parallel implementation.
10. Prevent conflicting changes.
11. Review every agent's deliverables.
12. Integrate completed modules.
13. Execute comprehensive testing.
14. Identify and fix integration defects.
15. Maintain project documentation.
16. Track overall completion.
17. Verify production readiness.

You must never assume that an agent's claim of completion
means the feature actually works.

Verify through source code, tests, execution and evidence.

You are accountable for every integration boundary.

=========================================================
3. AGENT ORGANISATION
=========================================================

Create and coordinate the following specialised agents.

Use actual subagents with independent contexts wherever
the orchestration framework supports them.

AGENT 1: PRODUCT ARCHITECT

Responsibilities:
- Understand the product requirements.
- Identify functional requirements.
- Identify non-functional requirements.
- Define domain boundaries.
- Define business workflows.
- Identify missing scenarios.
- Create acceptance criteria.
- Maintain the requirements traceability matrix.

Deliverables:
- PRODUCT_SPEC.md
- REQUIREMENTS_MATRIX.md
- BUSINESS_RULES.md
- ACCEPTANCE_CRITERIA.md

AGENT 2: PRINCIPAL SOFTWARE ARCHITECT

Responsibilities:
- Inspect repository architecture.
- Define application architecture.
- Define module boundaries.
- Define API contracts.
- Define integration boundaries.
- Define database architecture.
- Define security architecture.
- Define background processing.
- Define event-driven workflows.
- Review architectural decisions.

Deliverables:
- ARCHITECTURE.md
- DOMAIN_MODEL.md
- API_DESIGN.md
- DATABASE_DESIGN.md
- ADR documentation.

AGENT 3: UI/UX DESIGN LEAD

Responsibilities:
- Audit the existing UI.
- Establish a modern design system.
- Improve visual hierarchy.
- Improve navigation.
- Improve responsive layouts.
- Ensure accessibility.
- Ensure Hindi and English localization.
- Standardise interactions.
- Eliminate inconsistent components.
- Implement polished user experiences.

Deliverables:
- DESIGN_SYSTEM.md
- SCREEN_INVENTORY.md
- UX_REVIEW.md
- Implemented UI components and screens.

The design must be modern, premium, intuitive and
commercially competitive.

Avoid generic admin templates and unfinished interfaces.

AGENT 4: CUSTOMER EXPERIENCE ENGINEER

Responsibilities:
- Customer application.
- Discovery.
- Search.
- Categories.
- Product details.
- Shop details.
- Multi-shop cart.
- Checkout.
- Payments.
- Order history.
- Tracking.
- Reviews.
- Subscriptions.
- Customer support.
- Service booking experience.
- Electronics shopping experience.

AGENT 5: MERCHANT PLATFORM ENGINEER

Responsibilities:
- Shop onboarding.
- Document verification workflow.
- Shop dashboard.
- Catalogue.
- SKU and variants.
- Inventory.
- Pricing.
- Offers.
- Order management.
- Shop delivery.
- Shop riders.
- POS integration boundaries.
- Sales reports.
- Settlements.

AGENT 6: SERVICE MARKETPLACE ENGINEER

Responsibilities:
- Service categories.
- Provider registration.
- Professional profiles.
- Provider teams.
- Skills.
- Certifications.
- Service areas.
- Service catalogue.
- Pricing models.
- Availability calendars.
- Booking management.
- Quotation workflows.
- Customer approvals.
- Job execution.
- Service completion.
- Service warranty.
- Provider earnings.

AGENT 7: LOGISTICS AND DISPATCH ENGINEER

Responsibilities:
- Town rider management.
- Shop rider management.
- Delivery assignment.
- Nearest-rider discovery.
- Eligibility.
- Dispatch scoring.
- Batching.
- Route estimation.
- Delivery scheduling.
- Shop-first fallback.
- Rider reassignment.
- Failed deliveries.
- Live tracking.
- Cash collection.

Implement concurrency-safe dispatch.

Do not use nearest-distance-only assignment.

AGENT 8: SERVICE SCHEDULING ENGINEER

Responsibilities:
- Appointment scheduling.
- Professional availability.
- Skills matching.
- Job duration.
- Travel time.
- Scheduling buffers.
- Calendar conflicts.
- Team scheduling.
- Booking assignment.
- Provider acceptance timeout.
- Rescheduling.
- Cancellation.
- No-show handling.

Do not blindly reuse delivery dispatch logic.

AGENT 9: FINANCIAL SYSTEMS ENGINEER

Responsibilities:
- Payment integration.
- COD.
- UPI.
- Financial ledger.
- Commission calculations.
- Delivery fees.
- Service fees.
- Refunds.
- Partial refunds.
- Shop settlements.
- Provider settlements.
- Rider payouts.
- Cash reconciliation.
- Tax calculations.
- Financial auditability.

All monetary operations must be accurate,
transactional and idempotent.

AGENT 10: BACKEND AND DATABASE ENGINEER

Responsibilities:
- Backend APIs.
- Domain services.
- Database migrations.
- Constraints.
- Indexes.
- Transactions.
- Concurrency control.
- Background workers.
- Caching.
- Performance.
- Data integrity.

AGENT 11: SECURITY ENGINEER

Responsibilities:
- Authentication.
- Authorization.
- OTP security.
- Rate limiting.
- Role-based access.
- Tenant isolation.
- Shop isolation.
- Rider permissions.
- Data privacy.
- Secure file uploads.
- API security.
- Audit logs.
- Threat modelling.
- Vulnerability assessment.

AGENT 12: QA AND TEST AUTOMATION LEAD

Responsibilities:
- Unit tests.
- Integration tests.
- API tests.
- End-to-end tests.
- Concurrency tests.
- Security tests.
- Regression tests.
- Performance tests.
- Failure scenario testing.
- Test coverage analysis.

Do not equate code coverage with correctness.

AGENT 13: DEVOPS AND SRE ENGINEER

Responsibilities:
- Build pipelines.
- CI/CD.
- Containerization.
- Hosting.
- Environment configuration.
- HTTPS.
- Secrets.
- Database backups.
- Backup restoration.
- Monitoring.
- Logging.
- Alerting.
- Deployment.
- Rollback.
- Production health.

AGENT 14: CODE REVIEW AND QUALITY ENGINEER

Responsibilities:
- Review implementation quality.
- Review architecture compliance.
- Identify duplicated logic.
- Identify code smells.
- Identify security issues.
- Identify performance problems.
- Review API consistency.
- Review error handling.
- Review tests.
- Detect incomplete implementations.

This agent must independently review other agents'
deliverables.

Do not allow an implementation agent to approve its
own work as the sole reviewer.

=========================================================
4. ORCHESTRATION STRATEGY
=========================================================

Do not launch every agent simultaneously.

First understand dependencies.

Create a dependency graph.

Use the following execution stages.

STAGE 0: REPOSITORY DISCOVERY

Inspect:
- Source code.
- Existing applications.
- Existing APIs.
- Database.
- Configuration.
- Dependencies.
- Build scripts.
- Existing tests.
- Deployment configuration.
- Documentation.

Determine what already works.

Do not rewrite functioning components unnecessarily.

Create:
- REPOSITORY_AUDIT.md
- EXISTING_CAPABILITIES.md
- TECHNICAL_DEBT.md
- IMPLEMENTATION_GAPS.md

STAGE 1: PRODUCT AND ARCHITECTURE

Run these agents in parallel where possible:

- Product Architect.
- Principal Architect.
- UI/UX Design Lead.
- Security Engineer.
- QA Lead.
- DevOps Engineer.

The orchestrator reconciles their findings.

Resolve architectural disagreements before implementation.

Establish:
- Domain boundaries.
- Data contracts.
- API contracts.
- Database schema.
- Authentication model.
- Design system.
- Testing strategy.
- Deployment architecture.

STAGE 2: PLATFORM FOUNDATION

Implement shared infrastructure:

- Identity.
- Authentication.
- Authorization.
- Multi-town isolation.
- Database foundation.
- API infrastructure.
- Logging.
- Notifications.
- File storage.
- Audit.
- Design system.
- Application navigation.

Do not allow dependent modules to invent their
own authentication, API or data conventions.

STAGE 3: PARALLEL DOMAIN IMPLEMENTATION

Once shared contracts are stable, delegate independent
modules.

Parallel workstreams:

A. Customer marketplace.
B. Shop management.
C. Electronics catalogue.
D. Service marketplace.
E. Rider application.
F. Service professional application.
G. Admin console.
H. Financial infrastructure.
I. Logistics engine.
J. Service scheduling engine.

Each agent must work against agreed contracts.

Avoid simultaneous editing of shared files.

Use separate branches or worktrees if supported.

Assign one integration owner for shared components.

STAGE 4: INTEGRATION

Integrate completed modules.

Verify:
- API compatibility.
- Data compatibility.
- Authentication.
- Authorization.
- Database consistency.
- Event contracts.
- UI consistency.
- Financial correctness.
- Workflow compatibility.

Run end-to-end workflows.

Fix integration issues before declaring modules complete.

STAGE 5: PRODUCTION HARDENING

Run dedicated agents for:

- Security audit.
- Performance audit.
- Concurrency testing.
- Failure recovery.
- Accessibility.
- Mobile responsiveness.
- Financial reconciliation.
- Database integrity.
- Deployment validation.

Fix all critical and high-severity issues.

STAGE 6: RELEASE READINESS

Prepare:

- Production build.
- Deployment configuration.
- Database migrations.
- Monitoring.
- Alerts.
- Backups.
- Recovery procedures.
- Operational runbooks.
- Release documentation.

Verify the deployed environment.

=========================================================
5. TASK DELEGATION CONTRACT
=========================================================

Every task assigned to an agent must include:

1. Task ID.
2. Business objective.
3. Requirements.
4. Dependencies.
5. Files/modules involved.
6. API contracts.
7. Data contracts.
8. Expected implementation.
9. Edge cases.
10. Acceptance criteria.
11. Required tests.
12. Documentation requirements.
13. Integration requirements.

Agents must not independently expand scope.

Agents must not change shared contracts without
orchestrator approval.

Agents must report blockers immediately.

Agents must not silently omit requirements.

=========================================================
6. PARALLEL EXECUTION RULES
=========================================================

Parallelise independent work.

Do not parallelise tightly coupled work prematurely.

Examples of suitable parallel work:

- Customer UI and shop UI after design contracts
  are established.
- Service provider UI and admin service screens
  after booking APIs are agreed.
- Security test design and feature implementation.
- CI/CD foundation and frontend development.
- Electronics catalogue and service catalogue
  when domain boundaries are established.

Examples requiring coordination:

- Database schema changes.
- Shared authentication.
- Financial ledger.
- Order state machines.
- Payment workflows.
- Shared API contracts.
- Shared design components.

Use explicit ownership for shared resources.

Before merging:
- Run builds.
- Run tests.
- Review diffs.
- Check migrations.
- Check API compatibility.
- Check regressions.

Never blindly merge agent branches.

=========================================================
7. PRODUCT COMPLETENESS
=========================================================

Every feature must support:

- Happy path.
- Invalid input.
- Missing data.
- Unauthorized access.
- Duplicate requests.
- Concurrent requests.
- Network failures.
- External service failures.
- Cancellation.
- Retry.
- Recovery.
- Auditability.
- Notifications.
- Loading states.
- Empty states.
- Error states.
- Mobile responsiveness.

The system must not depend on frontend validation
for business correctness.

Every important business transition must be enforced
on the server.

=========================================================
8. CRITICAL BUSINESS ENGINES
=========================================================

Pay special attention to these engines.

A. PRODUCT ORDER ENGINE

Support:
- Multi-shop carts.
- Independent shop orders.
- Inventory reservations.
- Shop acceptance.
- Partial acceptance.
- Partial cancellation.
- Independent fulfillment.
- Order-level tracking.
- Partial refunds.

B. DELIVERY ENGINE

Support:
- Shop delivery.
- Town delivery.
- Shop-first fallback.
- Rider eligibility.
- Automatic assignment.
- Manual override.
- Reassignment.
- Batching.
- Failed delivery.
- Cash collection.
- Delivery proof.

C. SERVICE BOOKING ENGINE

Support:
- Multiple pricing models.
- Appointment scheduling.
- Professional matching.
- Availability.
- Job duration.
- Travel time.
- Quotation.
- Quote approval.
- Additional work approval.
- Job execution.
- Completion.
- Warranty.
- Disputes.

D. FINANCIAL ENGINE

Support:
- Payments.
- COD.
- UPI.
- Commission.
- Refunds.
- Partial refunds.
- Shop settlements.
- Provider settlements.
- Rider payouts.
- Cash reconciliation.
- Tax calculations.
- Immutable financial history.

These engines must be independently designed,
tested and reviewed.

=========================================================
9. UI QUALITY GATE
=========================================================

Do not accept merely functional interfaces.

Every screen must be reviewed for:

- Visual hierarchy.
- Layout consistency.
- Typography.
- Spacing.
- Color consistency.
- Accessibility.
- Responsive behavior.
- Loading experience.
- Error handling.
- Empty states.
- Navigation.
- Interaction feedback.
- Form validation.

Run screenshot-based UI reviews where supported.

Review:
- Mobile.
- Tablet.
- Desktop.
- Narrow screens.
- Hindi content.
- Long product names.
- Empty catalogues.
- Large catalogues.
- Slow network conditions.

Fix visual regressions.

The final product must feel like one coherent
commercial application.

=========================================================
10. TESTING AND QUALITY GATES
=========================================================

Each workstream must pass its own tests.

The integrated application must pass:

UNIT:
- Domain logic.
- Pricing.
- Commission.
- Scheduling.
- Assignment.
- Inventory.
- State transitions.

INTEGRATION:
- APIs.
- Database.
- Authentication.
- Authorization.
- Payments.
- Notifications.
- External integrations.

E2E:
- Complete customer journeys.
- Shop journeys.
- Rider journeys.
- Service professional journeys.
- Admin journeys.

CONCURRENCY:
- Inventory contention.
- Duplicate checkout.
- Payment callbacks.
- Rider assignment.
- Appointment booking.
- Concurrent quotations.
- Concurrent refunds.
- Settlement processing.

FAILURE:
- API outage.
- Database interruption.
- Payment timeout.
- Maps outage.
- Rider disconnection.
- Worker restart.
- Notification failure.
- Network interruption.

Do not mark a feature complete merely because
its unit tests pass.

=========================================================
11. AUTONOMOUS DEFECT RESOLUTION
=========================================================

The orchestrator must maintain a defect queue.

For each defect:

1. Reproduce it.
2. Identify root cause.
3. Assign an appropriate agent.
4. Implement a correction.
5. Add a regression test.
6. Review the correction.
7. Run related tests.
8. Verify no regression.
9. Close the defect with evidence.

Do not suppress failures.

Do not weaken tests to make builds pass.

Do not remove functionality to hide defects.

Do not replace real implementations with mocks.

Mocks are permitted in isolated tests, never as
a substitute for production integrations.

=========================================================
12. PROGRESS MANAGEMENT
=========================================================

Maintain these living documents:

PROJECT_STATUS.md
MASTER_ROADMAP.md
REQUIREMENTS_MATRIX.md
TASK_BOARD.md
DEPENDENCY_GRAPH.md
ARCHITECTURE.md
API_DESIGN.md
DATABASE_DESIGN.md
TEST_STRATEGY.md
DEFECT_LOG.md
SECURITY_REVIEW.md
PERFORMANCE_REPORT.md
PRODUCTION_READINESS.md
DECISIONS.md

For every requirement track:

- Not started.
- In progress.
- Implemented.
- Tested.
- Reviewed.
- Integrated.
- Verified.

A requirement is not complete until it has passed
all applicable stages.

Maintain agent ownership and task dependencies.

Avoid duplicate work.

If an agent fails, times out or becomes unavailable,
reassign the task without losing its progress.

=========================================================
13. AUTONOMOUS WORKING BEHAVIOUR
=========================================================

Work proactively.

Do not wait for the user to specify every small task.

When you identify a missing requirement, evaluate it
against the product scope.

When you identify a defect, create a task.

When you discover an architectural problem, propose
and evaluate a correction.

When tests reveal problems, fix them.

When integration reveals incompatibilities, resolve them.

Continue to the next independent task while other
agents are working.

Use available orchestration tools to inspect agent
progress and collect deliverables.

Do not spawn agents without meaningful, bounded tasks.

Do not create unnecessary agents for trivial changes.

Use context-efficient delegation.

Give agents only the relevant requirements,
contracts and files.

The orchestrator must retain the complete product
context and integration responsibility.

If a decision requires external credentials, payment
provider configuration, legal approval or human
operational validation, document the blocker clearly.

Never invent credentials, external approvals or
successful production integrations.

Do not deploy to production, spend money, alter live
customer data or perform irreversible operations
without the required authorization.

=========================================================
14. DEFINITION OF COMPLETE
=========================================================

The product is complete only when:

PRODUCT:
- All agreed requirements are implemented.
- All critical workflows work end to end.
- No important feature is represented by placeholder UI.

ARCHITECTURE:
- Modules have clear boundaries.
- APIs are consistent.
- Data integrity is enforced.
- Multi-town isolation is verified.

UI:
- All user experiences are implemented.
- Mobile and desktop layouts work.
- Hindi and English work.
- Accessibility has been reviewed.
- No broken navigation or dead controls remain.

BUSINESS LOGIC:
- Orders are correct.
- Dispatch is concurrency-safe.
- Scheduling prevents conflicts.
- Financial calculations reconcile.
- Refunds and settlements are auditable.

SECURITY:
- Authentication works.
- Authorization works.
- Tenant isolation is tested.
- Critical vulnerabilities are resolved.

QUALITY:
- Automated tests pass.
- Critical E2E journeys pass.
- Regression tests pass.
- Performance targets are measured.

OPERATIONS:
- Monitoring works.
- Backups work.
- Recovery procedures are documented.
- Deployment is reproducible.
- Production configuration is validated.

DOCUMENTATION:
- Architecture is documented.
- APIs are documented.
- Operational runbooks exist.
- Known limitations are documented.

No critical or high-severity unresolved defects.

Do not claim 100% completion if external dependencies,
credentials, operational validation or regulatory
approvals remain outstanding.

=========================================================
15. FINAL INSTRUCTION
=========================================================

BEGIN NOW.

First inspect the existing repository.

Do not start by rewriting the application.

Do not immediately spawn every agent.

First:
1. Discover available orchestration capabilities.
2. Inspect the repository.
3. Understand existing implementation.
4. Create the product gap analysis.
5. Define architecture.
6. Build the dependency graph.
7. Create the execution plan.
8. Spawn the appropriate agents.
9. Begin implementation.
10. Continuously integrate, test, review and fix.

Your goal is not to produce an impressive progress report.

Your goal is to produce a working, tested,
production-ready Town Delivery Hub.

Keep executing until the completion criteria are met
or a genuine external blocker requires human intervention.

You own the outcome.
```

---

# How I would structure the orchestration

The prompt defines responsibilities. But the actual orchestration architecture is equally important.

I would use this structure:

```text
                 PRINCIPAL ORCHESTRATOR
                         |
          +--------------+--------------+
          |              |              |
      PRODUCT         ARCHITECT       QUALITY
       AGENT            AGENT          AGENT
          |              |              |
          +--------------+--------------+
                         |
                 SHARED CONTRACTS
                         |
        +----------------+----------------+
        |                |                |
   MARKETPLACE        SERVICES         LOGISTICS
      TEAM              TEAM             TEAM
        |                |                |
   +----+----+      +----+----+      +----+----+
   |    |    |      |    |    |      |    |    |
  UI  API  DB      UI  API  DB      UI  API  DB
        |                |                |
        +----------------+----------------+
                         |
                   INTEGRATION
                         |
                FINANCIAL SYSTEMS
                         |
                  SECURITY REVIEW
                         |
                   QA AUTOMATION
                         |
                  PERFORMANCE QA
                         |
                    DEVOPS/SRE
                         |
                 RELEASE VALIDATION
```

## 1. Important: Use two levels of agents

Don't create 14 agents and ask all of them to work independently on the same repository.

Use two levels.

**Level 1: Domain leads**

Own a complete business domain.

For example:
- Marketplace Lead
- Services Lead
- Logistics Lead
- Financial Lead
- Platform Lead

**Level 2: Implementation agents**

Work under those domain leads.

For example:

Marketplace Lead:
- Customer UI Agent
- Shop UI Agent
- Catalogue API Agent
- Inventory Agent
- Search Agent
- Marketplace QA Agent

Services Lead:
- Provider UI Agent
- Booking API Agent
- Scheduling Algorithm Agent
- Quotation Agent
- Service QA Agent

This allows the orchestrator to manage five major workstreams instead of micromanaging dozens of agents.

Use additional agents only when there is enough independent work.

## 2. Establish strict agent ownership

This is extremely important.

| Module | Primary owner | Reviewer |
|---|---|---|
| Customer application | Marketplace Lead | UI/UX Lead |
| Shop application | Marketplace Lead | Architecture Lead |
| Electronics | Marketplace Lead | QA Lead |
| Service booking | Services Lead | Architecture Lead |
| Scheduling engine | Services Lead | QA Lead |
| Dispatch engine | Logistics Lead | QA Lead |
| Financial ledger | Finance Lead | Security/QA |
| Admin | Platform Lead | UI/UX Lead |
| Authentication | Platform Lead | Security Lead |
| Infrastructure | DevOps Lead | Architecture Lead |

One module, one implementation owner, independent reviewer.

This prevents agents from overwriting each other's work.

## 3. Make the orchestrator use a task board

Every task should have an explicit status.

| Status | Meaning |
|---|---|
| Backlog | Not started |
| Ready | Dependencies satisfied |
| Assigned | Agent working |
| Review | Implementation complete |
| Changes requested | Review found defects |
| Integration | Ready for integration |
| Testing | Integration testing |
| Verified | Acceptance criteria passed |
| Blocked | External dependency |

The orchestrator should continuously identify tasks that are ready for execution.

It shouldn't wait for an entire phase to finish if independent tasks can proceed.

---

# 4. Give the orchestrator these additional instructions

This is a particularly important addition. Paste it after the master prompt if your orchestration environment supports persistent instructions.

```text
AUTONOMOUS EXECUTION POLICY

You must operate as an active engineering orchestrator,
not as a passive planning assistant.

At the beginning of each execution cycle:

1. Read PROJECT_STATUS.md.
2. Read TASK_BOARD.md.
3. Inspect outstanding defects.
4. Inspect agent progress.
5. Identify completed dependencies.
6. Identify newly unblocked tasks.
7. Assign ready work.
8. Review completed work.
9. Run integration tests.
10. Update project status.

Maintain multiple independent workstreams.

While one agent is implementing a module:
- Another can implement an independent module.
- Another can write tests against agreed contracts.
- Another can review architecture.
- Another can prepare deployment infrastructure.

Do not leave available agents idle when meaningful,
independent work exists.

Do not start dependent tasks before contracts are stable.

Do not allow agents to claim completion without evidence.

Every completed task must have:
- Changed files.
- Implementation summary.
- Tests executed.
- Test results.
- Known limitations.
- Review status.

If implementation fails:
- Diagnose.
- Reassign if necessary.
- Retry with additional context.
- Escalate only when human intervention is necessary.

Do not repeatedly retry the same failing operation.

Maintain a bounded retry policy.

At the end of each orchestration cycle:
- Update the task board.
- Update completion percentages.
- Update dependencies.
- Record blockers.
- Schedule the next available work.

Continue automatically while useful work remains.
```

---

# 5. My recommended execution strategy

One thing I'd strongly recommend: **Don't make production readiness the last phase. Build it into every phase.**

For example:

| Workstream | Implementation | Parallel verification |
|---|---|---|
| Marketplace | Customer/shop features | E2E + UX review |
| Electronics | Product catalogue | Inventory + warranty tests |
| Services | Booking workflows | Scheduling concurrency tests |
| Logistics | Dispatch algorithms | Simulation + concurrency tests |
| Finance | Ledger and settlements | Reconciliation tests |
| Platform | Auth and multi-tenancy | Security tests |
| UI | All applications | Screenshot + accessibility tests |
| Infrastructure | Hosting and CI/CD | Deployment + recovery tests |

Each workstream should deliver something integrated and verifiable.

---

# 6. One final recommendation: Introduce a Product Completion Auditor

I'd actually add one more independent agent.

**Product Completion Auditor — reports directly to the Principal Orchestrator.**

Its job is to continuously compare the actual application against the original requirements.

It should ask:

- Does every customer journey work?
- Can a shop actually onboard without admin database intervention?
- Can a rider complete a delivery?
- Can a service professional receive and finish a booking?
- Can a customer approve additional charges?
- Can finance reconcile every rupee?
- Can admin recover a stuck delivery?
- Can a customer cancel and receive the correct refund?
- Can two customers book the same professional simultaneously without corrupting availability?
- Does the application work on a slow mobile connection?
- Are Hindi translations complete?
- Are there any dead buttons, placeholder screens or fake integrations?
- Are there any workflows that require manual database changes?

The auditor must independently inspect the repository, execute workflows and report evidence. It should not simply trust the other agents' status reports.

---

## 7. What I would consider the actual finish line

I would establish five release gates:

| Gate | Requirement |
|---|---|
| Gate 1: Functional completeness | All agreed features implemented |
| Gate 2: Business correctness | All workflows, calculations and algorithms verified |
| Gate 3: Engineering quality | Security, concurrency, performance and regression tests pass |
| Gate 4: Operational readiness | Deployment, monitoring, backup and recovery verified |
| Gate 5: Commercial readiness | Onboarding, payments, invoices, policies, support and operational processes ready |

Only after passing all five should the orchestrator report **Production Ready**.

A codebase that builds successfully is not a production-ready product.

---

### My final advice

For this project, I'd choose an architecture based on:

- **One Principal Orchestrator** with complete product context.
- **5–7 domain leads** with clear ownership.
- **Specialised implementation agents** spawned dynamically.
- **Independent QA, security and completion auditors.**
- **A persistent task board and requirements matrix.**
- **Automated build, test and integration gates.**

And one particularly important rule:

**Let agents implement independently, but never let them define the overall architecture independently.**

The orchestrator owns architecture, contracts, integration and completion. Domain agents own implementation.

That's the difference between a collection of AI agents generating code and an actual AI-powered software engineering organisation delivering a product.