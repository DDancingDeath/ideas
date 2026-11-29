# Production build brief — Town Delivery Hub

The owner's requirements for the production-grade build. Hand this to the coding agent together with `../spec/`. Where this brief and the spec disagree, raise it as an open question.

```text
PROJECT: TOWN DELIVERY HUB

Act as a Principal Software Architect, Senior Product Designer, Senior Full-Stack Engineer, QA Architect, Security Engineer, DevOps Engineer and Product Manager.

Your mission is to design, build, test and deliver Town Delivery Hub as a production-grade, commercially deployable hyperlocal multi-vendor delivery platform.

This is NOT a prototype, hackathon project, demo application, CRUD exercise or UI mockup.

The objective is to build a robust, modern, secure, scalable and maintainable product that can actually be deployed and used by customers, shops, riders and administrators in a real Indian town.

You must think through real-world edge cases, failure scenarios, concurrent operations, business rules, money handling, operational workflows, security, usability, performance and recovery.

Do not take shortcuts that compromise correctness.

==================================================
1. PRODUCT VISION
==================================================

Town Delivery Hub is a hyperlocal multi-vendor marketplace.

Local shops can register and sell their products through a unified platform.

Customers can:
- Discover multiple shops.
- Order products from multiple shops.
- Make payments.
- Track deliveries.
- Order recurring services.
- Book town riders for independent pickup and delivery.

Deliveries can be handled by:
1. The shop's own riders.
2. Shared Town Hub riders.
3. Shop delivery with Town Hub fallback.

The platform should support multiple towns in the future.

The product must be designed for real-world deployment in India.

==================================================
2. DESIGN QUALITY AND USER EXPERIENCE
==================================================

Create a modern, premium, polished and intuitive UI.

The product must look and feel like a professionally designed commercial product comparable in quality to leading modern commerce, fintech and logistics applications.

DO NOT create:
- Generic admin templates.
- Outdated Bootstrap-looking screens.
- Excessive cards nested inside cards.
- Cluttered interfaces.
- Excessive gradients.
- Unnecessary animations.
- Tiny text.
- Poor contrast.
- Arbitrary icons.
- Placeholder UI.
- Buttons that do nothing.
- Fake functionality.
- Dead-end screens.
- Inconsistent styling.
- Inconsistent spacing.
- Randomly changing design patterns.

DESIGN PRINCIPLES:

- Modern, clean and visually refined.
- Mobile-first for customer and rider experiences.
- Responsive across mobile, tablet and desktop.
- Consistent design language.
- Professional typography.
- Appropriate whitespace.
- Clear hierarchy.
- Accessible color contrast.
- Intuitive navigation.
- Fast interactions.
- Clear feedback for every user action.
- Appropriate loading, empty, error and success states.
- Skeleton loading where appropriate.
- Responsive tables with suitable mobile alternatives.
- Proper modal, drawer, dialog and confirmation behavior.
- Keyboard accessibility.
- Screen-reader accessibility.
- WCAG 2.2 AA wherever practical.

Create a consistent design system containing:

- Color palette.
- Typography.
- Font sizing.
- Spacing scale.
- Border radius.
- Elevation and shadow.
- Button variants.
- Form controls.
- Input validation.
- Navigation.
- Tables.
- Badges.
- Status indicators.
- Dialogs.
- Toasts.
- Empty states.
- Loading states.
- Error states.
- Icons.
- Responsive breakpoints.

The UI must support Hindi and English.

Localization must be architected properly:
- Hindi and English translations.
- Localized currency formatting.
- Dates and time.
- Phone numbers.
- Address display.
- Product names.
- Search.
- Error messages.
- Validation.
- RTL readiness if additional languages are introduced later.

Use a coherent design system rather than styling every component independently.

==================================================
3. USER EXPERIENCES
==================================================

Implement the following distinct experiences.

A. CUSTOMER

- Home and discovery.
- Location and delivery eligibility.
- Categories.
- Shop discovery.
- Search.
- Product search.
- Shop details.
- Product catalogue.
- Cart.
- Multi-shop cart.
- Checkout.
- Payment.
- COD.
- UPI.
- Order confirmation.
- Order tracking.
- Order history.
- Reorder.
- Saved addresses.
- Reviews and ratings.
- Coupons.
- Offers.
- Subscriptions.
- Scheduled orders.
- Help and complaints.
- Refund status.
- Notifications.
- Profile.
- Account security.
- WhatsApp ordering.
- Voice ordering.
- Photo-based shopping list.
- Parcel and tiffin pickup/drop booking.

B. SHOP

- Registration.
- Document uploads.
- Approval status.
- Shop profile.
- Categories.
- Product management.
- Bulk product management.
- Product images.
- Stock management.
- Pricing.
- Discounts.
- Offers.
- Opening hours.
- Holidays.
- Order management.
- Accept/reject orders.
- Preparation time.
- Order readiness.
- Delivery mode selection.
- Own rider management.
- Delivery zones.
- Delivery fees.
- Free delivery thresholds.
- Sales analytics.
- Settlement statements.
- Payout tracking.
- Refund/dispute visibility.
- Optional POS integrations.

C. RIDER

Support:
- Town Hub riders.
- Shop riders.

Features:
- Registration.
- Approval.
- Document verification.
- Online/offline.
- Availability.
- Order assignment.
- Pickup details.
- Delivery details.
- Navigation.
- Customer/shop contact.
- Pickup confirmation.
- Delivery confirmation.
- Failed delivery.
- Retry delivery.
- Proof of delivery.
- Cash collection.
- Cash reconciliation.
- Earnings.
- Settlement.
- History.
- Notifications.
- Safety and account suspension.

Shop riders must never access orders belonging to other shops.

D. ADMIN

- Dashboard.
- Shop management.
- Rider management.
- Customer management.
- Order management.
- Delivery management.
- Live delivery monitoring.
- Manual assignment.
- Automatic assignment.
- Dispatch.
- Delivery recovery.
- Zone management.
- Commission management.
- Delivery fee management.
- Cash management.
- Settlement.
- Refunds.
- Disputes.
- Coupons.
- Promotions.
- Categories.
- Compliance.
- Documents.
- Reports.
- Audit logs.
- Configuration.
- Town management.
- Account suspension.
- Fraud/risk controls.

==================================================
4. ARCHITECTURE
==================================================

Design the system using a modular, production-grade architecture.

Prefer a modular monolith initially.

Maintain clear separation between:
- Domain logic.
- Application services.
- Infrastructure.
- APIs.
- UI.
- Background processing.
- External integrations.

Define boundaries for:

- Identity and authentication.
- Customers.
- Shops.
- Catalog.
- Search.
- Cart.
- Checkout.
- Orders.
- Payments.
- Fulfillment.
- Dispatch.
- Riders.
- Tracking.
- Subscriptions.
- Promotions.
- Pricing.
- Commission.
- Settlement.
- Cash reconciliation.
- Notifications.
- Support.
- Refunds.
- Reporting.
- Administration.
- Town configuration.

Avoid tightly coupled modules.

Do not put business rules inside UI components.

Do not make database access from UI components.

Do not allow controllers to become business logic containers.

Use well-defined APIs and application services.

Use background jobs for appropriate asynchronous workloads.

Use transactional boundaries carefully.

Use event-driven communication internally where appropriate without introducing unnecessary distributed infrastructure.

==================================================
5. DATABASE AND DATA INTEGRITY
==================================================

Design a robust database schema.

Consider:
- Primary keys.
- Foreign keys.
- Unique constraints.
- Indexes.
- Composite indexes.
- Transactions.
- Soft deletion where appropriate.
- Audit history.
- Tenant isolation.
- Town isolation.
- Data retention.
- Data migrations.
- Optimistic concurrency.
- Inventory concurrency.
- Order concurrency.
- Payment idempotency.
- Duplicate requests.
- Referential integrity.

Money must never be represented using floating-point types.

Use appropriate decimal precision and explicit currency.

Never calculate monetary values using binary floating-point arithmetic.

Design inventory to prevent overselling.

Consider simultaneous orders for the same item.

Consider multiple checkout requests racing for limited stock.

Define reservation, release, expiry and consumption of inventory.

Define how stock changes are recorded and audited.

Orders, payments, refunds and settlements must have traceable histories.

Never silently overwrite financial records.

==================================================
6. ORDER AND FULFILLMENT ENGINE
==================================================

Implement an explicit state machine for orders and fulfillment.

Define all valid states and transitions.

Prevent invalid transitions at the server level.

Consider:

- Order creation.
- Checkout.
- Payment pending.
- Payment successful.
- Payment failed.
- Payment timeout.
- Order acceptance.
- Shop rejection.
- Preparation.
- Ready for pickup.
- Rider assignment.
- Rider acceptance.
- Rider timeout.
- Pickup.
- Delivery.
- Failed delivery.
- Customer unavailable.
- Cancellation.
- Partial cancellation.
- Refund.
- Partial refund.
- Order completion.
- Dispute.

Define state transitions for both parent orders and individual shop orders.

A multi-shop order must not assume that all shops accept, prepare or deliver simultaneously.

Define how the customer experience behaves when:
- One shop accepts and another rejects.
- One shop is out of stock.
- One delivery succeeds and another fails.
- A payment succeeds but order creation fails.
- A payment callback arrives twice.
- A rider cancels.
- A rider goes offline.
- A shop closes during order processing.
- The customer requests cancellation.
- An order is partially refunded.

State transitions must be auditable.

Use idempotent processing.

Never depend on the frontend to enforce business rules.

==================================================
7. DELIVERY AND DISPATCH ALGORITHM
==================================================

Implement a production-grade dispatch engine.

Do not use simplistic nearest-rider-only assignment.

Consider:

- Rider location.
- Rider availability.
- Rider capacity.
- Rider's current deliveries.
- Distance.
- Estimated travel time.
- Pickup location.
- Drop location.
- Delivery zones.
- Shop preparation time.
- Pickup readiness.
- Rider acceptance.
- Rider rejection.
- Rider timeout.
- Rider connectivity.
- Traffic when available.
- Delivery priority.
- Order age.
- Batching.
- Delivery deadlines.
- Rider workload.
- Fair assignment.
- Delivery mode.
- Shop rider eligibility.
- Town rider eligibility.
- Shop first and town backup.
- Assignment retries.
- Manual admin intervention.
- Failed deliveries.
- Rider cancellation.
- Shop cancellation.
- Customer cancellation.

Define assignment scoring and eligibility separately.

Do not assign riders who are:
- Offline.
- Suspended.
- Ineligible.
- Already over capacity.
- Outside configured assignment limits.

Prevent two concurrent dispatch processes from assigning the same rider or order incorrectly.

Define dispatch locking or equivalent concurrency-safe mechanisms.

Define reassignment rules.

Define timeouts.

Define escalation.

Define fallback behavior when:
- No rider is available.
- Location is stale.
- GPS is unavailable.
- Maps service is unavailable.
- Rider rejects.
- Rider does not respond.
- Shop rider fails.
- Town rider fallback fails.

Automatic assignment must always have an operational fallback.

Do not claim an optimal route unless the algorithm can substantiate it.

==================================================
8. DELIVERY MODE RULES
==================================================

Implement:

MODE 1: SHOP DELIVERY
Shop manages delivery using its own riders.

MODE 2: TOWN HUB DELIVERY
Platform dispatches town riders.

MODE 3: SHOP FIRST, TOWN HUB BACKUP
Shop delivery is attempted first.
If configured criteria are met, the delivery is escalated to Town Hub.

Define:
- Timeout.
- Eligibility.
- Rider availability.
- Escalation.
- Ownership of fulfillment.
- Reassignment.
- Customer notifications.
- Delivery fees.
- Commission.
- Cash handling.
- Refund behavior.

Ensure that a delivery cannot be actively owned by two riders simultaneously.

==================================================
9. PAYMENTS AND FINANCIAL SYSTEM
==================================================

Design a financially reliable system.

Support:
- Cash on delivery.
- UPI through an appropriate payment gateway.
- Payment confirmation.
- Payment retries.
- Payment timeout.
- Payment reconciliation.
- Refunds.
- Partial refunds.
- Commission.
- Delivery fees.
- Taxes.
- Shop settlements.
- Rider payouts.
- Platform earnings.
- Cash reconciliation.
- Disputes.

Implement an auditable financial ledger.

Use immutable financial entries where appropriate.

Define:
- Debit and credit semantics.
- Payment transaction records.
- Refund records.
- Commission calculations.
- Delivery fee calculations.
- Shop payable.
- Platform payable.
- Rider payable.
- Cash collected.
- Cash deposited.
- Settlement batches.

Shop-delivered COD:
The shop collects cash and owes the platform its commission or other agreed charges.

Town Hub delivery:
Define cash collection ownership and settlement responsibilities explicitly.

Prevent:
- Duplicate payouts.
- Duplicate refunds.
- Duplicate commission charges.
- Incorrect settlement.
- Negative balance anomalies.
- Settlement race conditions.

All financial operations must be idempotent.

Do not claim UPI split payments are supported unless the selected gateway and merchant arrangement support them.

Keep the financial model extensible for future payment providers.

==================================================
10. SECURITY
==================================================

Implement security as a first-class concern.

Consider:
- Authentication.
- OTP abuse.
- Rate limiting.
- Login lockout.
- Session management.
- Token expiration.
- Token rotation where appropriate.
- Authorization.
- Role-based permissions.
- Shop-level permissions.
- Town-level permissions.
- Rider-level permissions.
- Admin privileges.
- Audit logs.
- Sensitive data access.
- Encryption.
- Secure document storage.
- Secure file uploads.
- Malware scanning where appropriate.
- Input validation.
- Output encoding.
- SQL injection.
- XSS.
- CSRF.
- SSRF.
- API abuse.
- Bot abuse.
- Enumeration.
- Privacy.
- Account recovery.
- Device/session management.
- Secrets management.
- Data minimization.
- Abuse reporting.

Use least privilege.

Do not expose customer addresses or phone numbers except when required for an active operational workflow.

Define when customer and shop contact information becomes visible and when it expires.

Define data-access auditing for sensitive operations.

Never store OTPs in plaintext.

Never expose secrets in client-side code.

Never rely exclusively on frontend authorization.

==================================================
11. SEARCH AND DISCOVERY
==================================================

Implement robust search.

Support:
- Hindi.
- English.
- Mixed-language queries.
- Transliteration where practical.
- Typo tolerance.
- Product search.
- Shop search.
- Categories.
- Synonyms.
- Filters.
- Sorting.
- Availability.
- Delivery area.
- Shop hours.
- Search relevance.
- Search history.
- Popular searches.

Search must respect:
- Shop availability.
- Product availability.
- Town.
- Delivery eligibility.
- Stock.
- Categories.

Design search so the search engine can be replaced or upgraded later.

==================================================
12. LOCATION AND DELIVERY ZONES
==================================================

Implement reliable location handling.

Consider:
- GPS.
- Manual address.
- Map pin.
- Address validation.
- Landmark.
- Delivery zones.
- Zone overlap.
- Shop-specific zones.
- Town-wide zones.
- Rider location.
- Stale location.
- GPS permission denial.
- GPS errors.
- Geocoding errors.
- Maps service outage.
- Delivery distance.
- Fee calculations.

Do not assume straight-line distance equals travel distance.

Define fallback behavior when route calculation is unavailable.

The server must enforce delivery eligibility.

==================================================
13. WHATSAPP, VOICE AND PHOTO ORDERING
==================================================

Architect these as assisted ordering channels.

WhatsApp:
- User identity validation.
- Conversation handling.
- Order confirmation.
- Consent.
- Duplicate messages.
- Retry.
- Delivery of status notifications.

Voice:
- Speech recognition.
- Hindi and English.
- Confirmation before checkout.
- Product ambiguity handling.
- Quantity interpretation.
- Address confirmation.

Photo:
- Shopping list extraction.
- Product matching.
- Quantity extraction.
- Confidence.
- Human confirmation.
- Unrecognized products.
- Ambiguous items.

AI must never place an order, charge money or finalize an ambiguous shopping list without explicit customer confirmation.

==================================================
14. SUBSCRIPTIONS AND SCHEDULED ORDERS
==================================================

Support:
- Daily.
- Weekly.
- Custom schedules.
- Pause.
- Resume.
- Skip.
- Cancellation.
- Quantity changes.
- Product changes.
- Scheduled delivery.
- Shop holidays.
- Stock shortages.
- Payment failures.
- Delivery availability.
- Customer notifications.

Define recurring order generation carefully.

Prevent duplicate recurring orders.

Use idempotency.

Define customer notification and confirmation requirements.

==================================================
15. NOTIFICATIONS
==================================================

Design notification infrastructure.

Channels:
- Push.
- SMS.
- WhatsApp.
- Email where appropriate.

Consider:
- Notification preferences.
- Templates.
- Hindi and English.
- Retry.
- Delivery failure.
- Duplicate notifications.
- Rate limits.
- Notification priority.
- Transactional notifications.
- Order status notifications.
- Payment notifications.
- Rider notifications.
- Shop notifications.

Notifications must not be the source of truth for order state.

==================================================
16. RELIABILITY AND FAILURE RECOVERY
==================================================

Design for failures.

Consider:
- Database outages.
- Redis outages.
- API outages.
- Payment gateway outages.
- Maps outages.
- SMS failures.
- Push failures.
- Worker crashes.
- Application restarts.
- Network interruption.
- Mobile offline behavior.
- Duplicate requests.
- Delayed events.
- Out-of-order events.
- Concurrent operations.
- Partial processing.

Implement:
- Retry policies.
- Exponential backoff.
- Circuit breakers where appropriate.
- Idempotency.
- Dead-letter handling where applicable.
- Transactional outbox where appropriate.
- Health checks.
- Recovery mechanisms.
- Operational alerting.

Do not retry non-idempotent operations blindly.

==================================================
17. PERFORMANCE AND SCALABILITY
==================================================

Target:

- Fast page loading.
- Responsive interactions.
- Efficient API calls.
- Mobile-friendly performance.
- Efficient database queries.
- Appropriate indexes.
- Pagination.
- Rate limiting.
- Caching.
- Efficient image loading.
- Lazy loading.
- Background processing.
- Efficient realtime updates.

Target page load under 2 seconds on reasonable 4G conditions where practical.

Avoid:
- N+1 queries.
- Unbounded result sets.
- Excessive polling.
- Large payloads.
- Blocking operations.
- Memory leaks.
- Excessive database locks.

Use performance profiling and measurement rather than assumptions.

==================================================
18. TESTING
==================================================

Build a comprehensive testing strategy.

Include:

UNIT TESTS:
- Domain rules.
- Order state transitions.
- Commission.
- Delivery fees.
- Financial calculations.
- Assignment scoring.
- Eligibility.
- Inventory.
- Refunds.
- Subscriptions.

INTEGRATION TESTS:
- Database.
- API.
- Authentication.
- Authorization.
- Payment workflows.
- Order workflows.
- Dispatch.
- Reconciliation.

END-TO-END TESTS:
- Customer order.
- Multi-shop checkout.
- COD.
- UPI.
- Shop acceptance.
- Shop rejection.
- Town delivery.
- Shop delivery.
- Fallback delivery.
- Rider reassignment.
- Refund.
- Subscription.
- Admin intervention.

CONCURRENCY TESTS:
- Simultaneous checkout.
- Inventory contention.
- Rider assignment contention.
- Duplicate payment callbacks.
- Concurrent cancellation.
- Settlement concurrency.

SECURITY TESTS:
- Unauthorized access.
- Cross-shop access.
- Cross-town access.
- Rider data access.
- Privilege escalation.
- Input validation.
- File upload security.

FAILURE TESTS:
- Payment timeout.
- Network interruption.
- Maps failure.
- Rider offline.
- Shop unavailable.
- Database transient failures.
- Worker restart.

Use automated testing.

Tests must be deterministic where possible.

Avoid relying on production services for test execution.

==================================================
19. OBSERVABILITY
==================================================

Implement:

- Structured logging.
- Metrics.
- Tracing.
- Error monitoring.
- Health checks.
- Dashboarding.
- Alerting.
- Audit logs.

Track:
- Orders created.
- Orders failed.
- Checkout conversion.
- Payment success.
- Payment failures.
- Dispatch time.
- Rider acceptance.
- Pickup time.
- Delivery time.
- Delivery failures.
- Refunds.
- Cash discrepancies.
- Shop performance.
- Rider performance.
- API latency.
- Error rates.
- Background worker failures.

Avoid logging sensitive information.

Define operational dashboards and actionable alerts.

==================================================
20. DEPLOYMENT
==================================================

Build a production-ready deployment strategy.

Include:
- Development.
- Test.
- Staging.
- Production.

Implement:
- CI/CD.
- Automated tests.
- Build validation.
- Database migrations.
- Secrets management.
- HTTPS.
- Backups.
- Backup restoration tests.
- Monitoring.
- Rollback.
- Deployment safety.
- Environment configuration.
- Containerization where appropriate.

Define infrastructure with repeatable deployment.

Do not rely on manual server configuration as the only deployment method.

==================================================
21. LEGAL AND OPERATIONAL READINESS
==================================================

Design extensible capabilities for:

- Shop licence verification.
- FSSAI for relevant food businesses.
- Pharmacy compliance.
- Restricted product controls.
- Privacy.
- Terms of service.
- Customer consent.
- Refund policies.
- Delivery policies.
- Platform fees.
- Tax reporting.
- GST-compatible invoicing where applicable.
- Rider agreements.
- Shop agreements.
- Dispute handling.
- Record retention.

Do not assume all regulatory requirements are satisfied automatically.

Identify requirements requiring professional legal, tax or regulatory validation.

==================================================
22. MULTI-TOWN ARCHITECTURE
==================================================

Prepare the platform for multiple towns.

Define:
- Town configuration.
- Town administrators.
- Shops.
- Riders.
- Delivery zones.
- Pricing.
- Commission.
- Operational settings.
- Town-specific catalogues where needed.
- Town-specific availability.
- Town isolation.
- Reporting.
- Expansion.

Do not hardcode a town into business logic.

Ensure data isolation.

Design ONDC integration as a separate integration boundary.

Do not claim ONDC readiness merely because the application has a connector placeholder.

==================================================
23. ENGINEERING STANDARDS
==================================================

Follow professional engineering practices.

- Clean architecture where useful.
- SOLID where applicable.
- Readable code.
- Explicit business rules.
- Meaningful names.
- Reusable components.
- Consistent conventions.
- Strict typing.
- API contracts.
- Versioning where appropriate.
- Code reviews.
- Automated formatting.
- Static analysis.
- Secure coding.
- Documentation.

Avoid unnecessary abstraction.

Avoid overengineering.

Avoid introducing technologies just because they are fashionable.

Prefer proven, maintainable solutions.

==================================================
24. AI IMPLEMENTATION RULES
==================================================

When building this application:

1. Inspect the existing repository before making changes.
2. Understand the existing architecture and conventions.
3. Do not blindly replace existing implementations.
4. Create a clear implementation plan.
5. Identify dependencies.
6. Implement in incremental, verifiable steps.
7. Run tests after changes.
8. Fix regressions.
9. Never leave broken builds.
10. Never leave non-functional buttons.
11. Never present mock data as real production functionality.
12. Clearly identify unfinished features.
13. Do not silently omit requirements.
14. Validate server-side business rules.
15. Validate security.
16. Validate error handling.
17. Validate accessibility.
18. Validate responsiveness.
19. Validate concurrency-sensitive operations.
20. Document tradeoffs.

If a feature cannot yet be implemented:
- Explain why.
- Identify the dependency.
- Implement the appropriate interface or boundary only if useful.
- Do not pretend the feature is complete.
- Track it as incomplete.

Do not implement the entire application in one massive uncontrolled code generation step.

Build incrementally.

==================================================
25. EXECUTION STRATEGY
==================================================

First produce:

1. System architecture.
2. Technology selection and rationale.
3. Domain boundaries.
4. Database schema.
5. API design.
6. Order state machines.
7. Delivery state machines.
8. Financial model.
9. Dispatch algorithm design.
10. Security architecture.
11. UI/UX design system.
12. Screen inventory.
13. Failure scenarios.
14. Testing strategy.
15. Deployment strategy.
16. Development roadmap.
17. Risk register.

Then implement in phases.

For each phase:

- Define scope.
- Define acceptance criteria.
- Implement.
- Test.
- Review.
- Validate.
- Document.
- Fix defects.
- Move to the next phase only when the phase is stable.

Maintain a living checklist of all requirements.

Track:
- Complete.
- In progress.
- Blocked.
- Not started.
- Requires external integration.
- Requires operational validation.
- Requires regulatory validation.

==================================================
26. DEFINITION OF DONE
==================================================

A feature is not done simply because the UI exists.

A feature is complete only when:

- UI works.
- API works.
- Business logic is implemented.
- Authorization is enforced.
- Validation is implemented.
- Error handling exists.
- Loading states exist.
- Empty states exist.
- Database persistence works.
- Tests exist.
- Tests pass.
- Performance is reasonable.
- Accessibility has been considered.
- Logs and monitoring are adequate.
- Documentation exists where needed.
- No critical known defects remain.

The application must be designed for actual customers, shops, riders and administrators.

Think beyond the happy path.

Think like the person responsible for operating this application at 2 AM when something goes wrong.

Prioritize correctness, security, reliability, user experience and maintainability.

BEGIN by inspecting the repository and producing the architecture and execution plan.

Do not start by generating random UI screens.
```r

==================================================
ADDENDUM 1 (2026-11-29) — ADDITIONAL MARKETPLACE VERTICALS
==================================================

The platform must support a multi-vertical hyperlocal marketplace.

The platform supports:

1. Local retail.
2. Food and restaurants.
3. Electronics and consumer goods.
4. Home and personal services.
5. Local pickup and drop.
6. Future configurable marketplace verticals.

Do not assume every marketplace transaction is a product purchase or delivery.

Distinguish between:

PRODUCT COMMERCE:
- Products. SKUs. Variants. Inventory. Cart. Checkout. Payments. Fulfillment. Delivery. Returns. Refunds.

SERVICE COMMERCE:
- Services. Providers. Professionals. Skills. Service areas. Availability. Appointment slots. Scheduling. Booking. Assignment. Diagnosis. Quotes. Customer approval. Job execution. Completion. Service payment. Warranty. Complaints. Disputes.

==================================================
ELECTRONICS MARKETPLACE
==================================================

Support electronics and consumer goods.

Implement:
- Product specifications. Brands. Models. Variants. SKU-level inventory.
- Serial numbers and IMEI where applicable.
- Warranty. Manufacturer warranty. Seller warranty.
- High-value transaction controls.
- Scheduled delivery. Special handling. Installation.
- Returns. Replacements.
- Product comparison. Structured search. Category-specific attributes.

Do not assume all products have identical return policies, warranty rules, inventory semantics or delivery requirements.

==================================================
SERVICE MARKETPLACE
==================================================

Implement a configurable services marketplace.

Support:
- Independent professionals. Service businesses. Multi-technician teams.
- Service categories. Service catalogue. Skills. Certifications. Provider verification.
- Service areas. Availability. Working hours. Calendar. Breaks. Leave.
- Appointment slots. Job duration. Travel time. Scheduling buffers. Customer-selected appointments.
- Provider assignment. Auto-assignment. Manual assignment.
- Booking acceptance. Booking rejection. Rescheduling. Cancellation. Customer no-show. Provider no-show.
- Service inspection. Diagnosis. Quotes. Quote revisions. Customer quote approval.
- Job execution. Job status. Before/after photos. Completion confirmation.
- Service payments. Refunds. Complaints. Disputes. Ratings. Service warranty.
- Provider commission. Provider settlements.

==================================================
SERVICE PRICING
==================================================

Support: fixed pricing, package pricing, starting price, inspection fees, hourly pricing, unit-based pricing, quotation-based pricing.

Never allow unauthorized or unapproved price changes.
Maintain quote revisions and customer approval records.
Require explicit customer approval before executing additional work that changes the agreed price or scope.

==================================================
SERVICE SCHEDULING ENGINE
==================================================

Build a dedicated scheduling and assignment engine. Do not reuse delivery dispatch logic blindly.

Consider: professional skills, availability, existing appointments, service duration, travel time, buffer, working hours, breaks, leave, service areas, customer time preference, team availability, equipment requirements, provider acceptance, assignment timeout, rescheduling, cancellation, no-show, concurrent bookings.

Prevent overlapping assignments. Make scheduling concurrency-safe. Define booking lifecycle states and valid transitions.

==================================================
SERVICE PROVIDER APPLICATION
==================================================

Build a dedicated professional experience. Professionals can: register, complete verification, manage profile, manage skills, configure availability, manage service areas, accept and reject bookings, navigate to customers, contact customers securely, inspect jobs, submit quotations, request customer approval, update job status, upload evidence, complete jobs, view earnings, view payouts, view reviews, raise disputes, manage leave.

Support service businesses with multiple professionals and technician assignment.

Do not force service providers into the shop or rider data model.

==================================================
SERVICE ADMINISTRATION
==================================================

Admin must be able to: approve providers, verify credentials, manage service categories, manage pricing rules, manage service zones, manage bookings, manage appointment schedules, assign professionals, reassign professionals, handle cancellations, resolve disputes, manage refunds, review job evidence, suspend providers, manage provider payouts, monitor service quality, monitor customer complaints.

==================================================
UNIFIED MARKETPLACE
==================================================

The platform must offer one unified customer experience while maintaining appropriate distinct workflows for products, deliveries and services.

Do not force service bookings into the product cart or delivery order state machine.

Define shared platform capabilities and separate domain-specific capabilities.

Reuse infrastructure where appropriate: identity, notifications, location, payments, financial ledger, reviews, support, promotions, analytics, audit.

Keep product fulfillment and service execution separate domain models.
```
