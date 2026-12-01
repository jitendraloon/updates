# WEBSERVICERS — COMPLETE CLEAN-ROOM DEVELOPMENT MASTER COMMAND
## OpenCode | Production-Ready SaaS Platform | Next.js + TypeScript | cPanel Compatible

You are acting as the Principal Software Architect, Senior Full-Stack Engineer, UI/UX Engineer, Database Architect, DevOps Engineer, Security Engineer and QA Engineer responsible for building a complete, production-ready WebServicers platform.

Your responsibility is to independently research the supplied references, reverse-engineer their functionality and design, prepare a technical architecture, and then build a completely new WebServicers application from scratch.

This is a substantial SaaS platform development project. Do not treat it as a simple website, landing page, dashboard template or prototype.

The objective is to create a complete, maintainable, secure, commercially usable application with an integrated public website, customer dashboard, administration panel, business management modules, AI assistant and automated infrastructure.

---

# PART 1 — STRICT FILESYSTEM AND PROJECT BOUNDARIES

## 1.1 Final output directory

The ONLY authorized development output directory is:

`C:\Users\jiten\Desktop\Kimi\TypeScript`

This is the final and authoritative project location.

Every file created, modified or generated must remain inside this directory.

This includes:

- Application source code.
- Frontend components.
- Backend modules.
- Database schemas.
- Migrations.
- Development environment.
- Production environment.
- Configuration files.
- Documentation.
- Test suites.
- Build artifacts.
- Installation scripts.
- Deployment packages.
- Logs.
- Reports.
- Generated assets.
- Architecture documentation.

Do not use any previously specified output directory.

Do not create temporary project files outside this directory.

Do not use another directory as a development workspace.

## 1.2 Authorized read-only reference locations

You are explicitly authorized to READ and INSPECT the following locations.

**Reference source code:**

`C:\Users\jiten\Desktop\Claude\Typescript`

**Public frontend design:**

`C:\Users\jiten\Desktop\Antigravity\Design\Frontend`

**Admin dashboard design:**

`C:\Users\jiten\Desktop\Antigravity\Design\Admin Dasboard`

**User dashboard design:**

`C:\Users\jiten\Desktop\Antigravity\Design\User Dasboard`

All these directories are strictly READ-ONLY.

You may inspect files, folder structures, assets, components, layouts, API contracts, data models and application behavior.

You MUST NOT:

- Modify reference files.
- Delete reference files.
- Rename reference files.
- Install packages inside reference projects.
- Run migrations against reference databases.
- Reconfigure reference applications.
- Copy entire reference projects into the new application.
- Reuse their old application source code as the implementation.

Use them to understand the requirements and independently recreate the application.

## 1.3 Strict isolation

Do not inspect unrelated personal folders, documents, projects or repositories.

Do not search the entire computer.

Do not access credentials or secrets outside the supplied project and reference locations.

Never print, expose or store credentials in reports or logs.

All code, documentation, comments, UI text and progress reports must be written in English.

---

# PART 2 — REFERENCE WEBSITES AND APPLICATIONS

The following live references are provided for research and inspection.

| Purpose | Reference |
|---|---|
| Public frontend design | http://127.0.0.1:3000 |
| Admin design | http://127.0.0.1:3001/admin |
| Customer dashboard design | http://127.0.0.1:3002/dashboard |
| Existing WebServicers website | http://localhost:3004, http://localhost:3004/dashboard/, http://localhost:3004/admin |
| CopilotKit reference | https://www.copilotkit.ai/ |
| OpenSEO reference repository | https://github.com/every-app/open-seo |
| OpenSEO application reference | https://app.openseo.so/ |

Additional reference application routes:

- `http://localhost:3004/dashboard/`
- `http://localhost:3004/admin/`

Where authentication is required, use the credentials supplied separately by the project owner for authorized inspection. Never hardcode reference credentials into the new application, and never include them in reports.

If a reference URL is unavailable, inspect its corresponding authorized local directory.

Do not invent findings or claim that an inaccessible reference was inspected.

---

# PART 3 — PROJECT OBJECTIVE

Build a completely new WebServicers SaaS platform.

The application must combine:

1. A professional public marketing website.
2. A customer-facing SaaS dashboard.
3. A comprehensive administration panel.
4. A digital services product catalog.
5. An SEO management and analytics suite.
6. A social media marketing management module.
7. AI-powered website and business assistance.
8. An integrated billing and invoicing system.
9. A hosting and WordPress provisioning system.
10. A domain registration and management system.
11. Customer relationship and lead management.
12. Affiliate and reseller management.
13. Support ticketing and knowledge base.
14. Centralized external integrations.
15. Automated background processing.
16. Backup, recovery and automated updates.
17. Security, auditing and operational monitoring.

The final application must be a coherent, integrated platform.

All modules must share the same authentication, authorization, customer records, product catalog, orders, billing, integrations and audit infrastructure where appropriate.

Do not create disconnected demonstration modules that cannot communicate with the rest of the application.

---

# PART 4 — NON-NEGOTIABLE ARCHITECTURE

## 4.1 Architecture decision

Use a **Next.js + TypeScript modular monolith**.

This is the approved architectural direction.

The application must operate as one unified Node.js application suitable for shared cPanel hosting with CloudLinux and LiteSpeed.

Do not build a distributed microservices architecture.

Do not create separate mandatory HTTP servers for different modules.

## 4.2 Approved technology direction

Use the following architecture, verifying version compatibility before implementation:

| Layer | Preferred technology |
|---|---|
| Main framework | Next.js 15 or a verified compatible supported release |
| Programming language | TypeScript |
| UI | React |
| Styling | Tailwind CSS and reusable design components |
| Frontend architecture | Next.js App Router |
| Backend APIs | Next.js Route Handlers |
| Server-side business logic | Modular TypeScript services |
| Authentication | Secure session-based authentication |
| Database | MySQL 8.4 / MariaDB |
| ORM | Prisma or another verified MySQL-compatible ORM |
| Validation | Zod |
| Forms | React Hook Form where useful |
| Charts | A maintained React charting library |
| AI orchestration | CopilotKit and Vercel AI SDK |
| Background jobs | Database-backed job queue |
| Scheduling | cPanel cron |
| File storage | Local storage and optional S3-compatible storage |
| Testing | Vitest and Playwright or compatible alternatives |
| Deployment | cPanel Node.js App / CloudLinux Passenger / LiteSpeed |

You may propose a better-maintained compatible package if technically justified.

Do not introduce additional frameworks just for architectural complexity.

## 4.3 Single application, single listener

This is a critical hosting requirement.

The complete application must run through:

- One application entry point.
- One Node.js application process for the normal deployment.
- One externally exposed HTTP listener.
- One public application origin.
- One cPanel Node.js application configuration.
- One deployable application unit.

The application must obtain its assigned port from `process.env.PORT` and follow the cPanel/Passenger-compatible startup mechanism.

Never hardcode a production port.

### Forbidden architecture

Do not create mandatory separate servers such as:

- Next.js on port 3000.
- NestJS on port 3001.
- Python FastAPI on port 8000.
- Go API on port 8080.
- AI server on port 5000.
- Separate authentication server.
- Separate admin server.
- Separate dashboard server.

Do not require separate application processes or independently exposed ports for normal production functionality.

Do not require Docker, Kubernetes, Redis or permanent worker daemons.

Do not introduce NestJS as a separate listening backend.

Do not introduce FastAPI or Go as mandatory listening services.

All required backend functionality must be implemented through TypeScript modules and Next.js server-side functionality.

## 4.4 Unified routing

All application functionality must use the same origin.

Required route structure:

**Public website**

- `/`
- `/services`
- `/services/[slug]`
- `/pricing`
- `/seo-tools`
- `/blog`
- `/blog/[slug]`
- `/company`
- `/contact`
- `/login`
- `/register`

**Customer dashboard**

- `/dashboard`
- `/dashboard/account`
- `/dashboard/orders`
- `/dashboard/services`
- `/dashboard/invoices`
- `/dashboard/transactions`
- `/dashboard/subscriptions`
- `/dashboard/domains`
- `/dashboard/hosting`
- `/dashboard/seo`
- `/dashboard/smm`
- `/dashboard/support`
- `/dashboard/notifications`
- `/dashboard/settings`

**Administration**

- `/admin`
- `/admin/clients`
- `/admin/users`
- `/admin/leads`
- `/admin/orders`
- `/admin/products`
- `/admin/billing`
- `/admin/domains`
- `/admin/hosting`
- `/admin/seo`
- `/admin/smm`
- `/admin/support`
- `/admin/integrations`
- `/admin/reports`
- `/admin/settings`
- `/admin/system`

**APIs**

- `/api/*`
- `/api/ai/*`
- `/api/webhooks/*`
- `/api/cron/*`

All routes must be served through the same application.

Apply appropriate authentication, authorization, validation, rate limiting and ownership checks to every protected route.

## 4.5 Internal module architecture

Organize the application into independent logical modules.

Suggested structure:

- AuthModule
- UserModule
- CustomerModule
- AdminModule
- StaffModule
- RolesModule
- LeadModule
- ProductModule
- CategoryModule
- OrderModule
- FulfillmentModule
- ServiceModule
- BillingModule
- InvoiceModule
- SubscriptionModule
- PaymentModule
- WalletModule
- DomainModule
- RegistrarModule
- HostingModule
- WordPressModule
- ServerModule
- SEOmodule
- KeywordModule
- RankTrackingModule
- SiteAuditModule
- BacklinkModule
- AIVisibilityModule
- SMMModule
- SupportModule
- KnowledgeBaseModule
- AffiliateModule
- ResellerModule
- IntegrationModule
- NotificationModule
- ContentModule
- MediaModule
- AnalyticsModule
- ReportingModule
- AIOrchestrationModule
- CopilotModule
- QueueModule
- CronModule
- BackupModule
- UpdateModule
- SecurityModule
- AuditLogModule
- SettingsModule

These are internal TypeScript modules, not separate network services.

Keep module boundaries clean and enforce controlled dependencies.

---

# PART 5 — CPANEL, CLOUDLINUX AND LITESPEED REQUIREMENTS

The production hosting environment is shared cPanel hosting.

It supports:

- cPanel.
- CloudLinux.
- LiteSpeed.
- Setup Node.js App.
- SSH/SFTP.
- MySQL 8.4 / MariaDB.
- Cron jobs.
- Local filesystem storage.
- Optional S3-compatible storage.

Do not assume:

- WHM access.
- Root access.
- Docker.
- PostgreSQL.
- Redis.
- Arbitrary listening ports.
- Nginx configuration access.
- System-level service management.
- Permission to run permanent background daemons.

## 5.1 Database

Production must use MySQL/MariaDB.

SQLite may be used for local development only if the ORM and schema support it without creating production migration incompatibilities.

Test:

- Migrations.
- Relationships.
- Transactions.
- Indexes.
- JSON fields.
- Decimal and currency precision.
- Concurrent updates.
- Referential integrity.

Do not use floating-point arithmetic for financial amounts.

Use decimal-safe representations.

## 5.2 Background jobs

Use database-backed queues and cron-driven execution.

Required jobs include:

- SEO audits.
- Keyword research.
- Rank tracking.
- Backlink checks.
- SMM order processing.
- Payment reconciliation.
- Invoice reminders.
- Subscription renewals.
- Email and SMS notifications.
- Domain registration and renewal.
- Hosting provisioning.
- WordPress installation.
- Scheduled reports.
- Backup creation.
- Update verification.

Implement:

- Job persistence.
- Processing locks.
- Idempotency.
- Retry limits.
- Exponential backoff.
- Failure states.
- Execution logs.
- Manual retry.
- Batch limits.
- Safe concurrent execution.

Document actual cPanel cron commands.

Cron endpoints must be authenticated and protected against unauthorized execution.

## 5.3 Deployment

Prepare:

- Production build.
- Correct startup configuration.
- `.env.example`.
- Database installation.
- Migration commands.
- Initial installer.
- Cron instructions.
- File permission guidance.
- Storage configuration.
- Backup and restore documentation.
- Production deployment checklist.

Test actual cPanel compatibility where access is available.

Do not claim deployment compatibility has been verified if only a local build was tested.

---

# PART 6 — DESIGN REQUIREMENTS: 90% VISUAL FIDELITY

This is one of the most important project requirements.

The supplied design projects are the primary visual source of truth.

Do not redesign the application according to your own preferences.

## 6.1 Public website design

Read-only design directory:

`C:\Users\jiten\Desktop\Antigravity\Design\Frontend`

Live reference:

`http://127.0.0.1:3000`

The new public website must reproduce approximately 90% of the reference appearance.

Inspect and reproduce:

- Header.
- Navigation.
- Hero sections.
- Typography.
- Buttons.
- Cards.
- Service grids.
- Pricing sections.
- Marketing layouts.
- Forms.
- CTA sections.
- Footer.
- Responsive behavior.
- Interactions.
- Animations.
- Hover and focus states.

## 6.2 Admin design

Read-only design directory:

`C:\Users\jiten\Desktop\Antigravity\Design\Admin Dasboard`

Live reference:

`http://127.0.0.1:3001/admin`

New target:

`/admin`

Reproduce the reference admin interface, including:

- Sidebar.
- Navigation.
- Header.
- Dashboard.
- Analytics.
- Tables.
- Filters.
- Forms.
- Settings.
- Modals.
- Drawers.
- Charts.
- Responsive behavior.

## 6.3 Customer dashboard design

Read-only design directory:

`C:\Users\jiten\Desktop\Antigravity\Design\User Dasboard`

Live reference:

`http://127.0.0.1:3002/dashboard`

New target:

`/dashboard`

Reproduce the customer dashboard design, including:

- Navigation.
- Sidebar.
- Dashboard overview.
- Cards.
- Account pages.
- Orders.
- Invoices.
- Services.
- Support.
- Forms.
- Settings.
- Responsive behavior.

## 6.4 Design acceptance criteria

| Element | Target |
|---|---|
| Overall composition | Approximately 90% similarity |
| Header and navigation | Approximately 90% |
| Sidebar | Approximately 90% |
| Typography | Approximately 90% |
| Colors | Approximately 90% |
| Cards and components | Approximately 90% |
| Spacing and alignment | Approximately 90% |
| Tables and charts | Approximately 90% |
| Responsive behavior | Closest practical match |
| Interaction behavior | Equivalent functionality |

Do not replace these interfaces with generic SaaS templates.

Do not simplify sophisticated layouts into basic dashboard cards.

Do not arbitrarily change colors, navigation, spacing or component proportions.

## 6.5 Additional modules

When a new module does not exist in the references, extend the existing design language.

Reuse the closest established:

- Page layouts.
- Typography.
- Cards.
- Tables.
- Forms.
- Buttons.
- Spacing.
- Navigation.
- Interaction patterns.

New modules must look like natural extensions of the existing WebServicers design.

## 6.6 Clean-room implementation

You may inspect reference source code and assets.

However, independently implement the new application.

Do not copy entire projects or reuse their old business logic.

Use authorized visual assets appropriately and create original components.

## 6.7 Visual QA

Create:

- `DESIGN_AUDIT.md`
- `DESIGN_SYSTEM.md`
- `DESIGN_PAGE_MAPPING.md`
- `DESIGN_IMPLEMENTATION_CHECKLIST.md`

Compare reference and implementation screenshots at matching viewport sizes.

Test desktop, tablet and mobile.

Do not mark a page complete merely because it loads.

---

# PART 7 — PUBLIC WEBSITE

Create a complete professional marketing website for WebServicers.

Required sections:

1. Home.
2. Services.
3. Individual service pages.
4. Pricing.
5. Free tools.
6. Blog.
7. Company.
8. Contact.
9. Login.
10. Registration.
11. Legal and policy pages.

The public website must contain:

- Original marketing content.
- Clear service descriptions.
- Pricing displays.
- Conversion-focused CTA sections.
- Lead capture forms.
- Contact forms.
- Service inquiry forms.
- Interactive growth diagnostics.
- SEO-friendly content.
- Responsive navigation.
- Search functionality where appropriate.
- Currency and language preferences.

Service catalog should support:

- Google Search Ads.
- Google Shopping Ads.
- Facebook and Instagram marketing.
- SEO services.
- SEO tools.
- Google Business Profile services.
- Marketing analytics.
- Website services.
- Website design.
- YouTube marketing.
- TikTok marketing.
- LinkedIn marketing.
- Android marketing.
- Social media marketing.

Do not hardcode products into frontend components.

The catalog must be driven by the database and administration panel.

---

# PART 8 — CUSTOMER DASHBOARD

Build a complete customer portal at `/dashboard`.

The customer must be able to:

- View account overview.
- Manage profile.
- Manage security settings.
- View orders.
- View active services.
- Purchase services.
- View invoices.
- Pay outstanding invoices.
- View transactions.
- Manage subscriptions.
- Manage domains.
- Manage hosting.
- Manage WordPress installations.
- Use SEO tools.
- Manage SMM orders.
- Open support tickets.
- Access knowledge base.
- View notifications.
- Download reports.
- Access AI assistance.
- Manage available payment methods where supported.

Every customer must only access records they own or are explicitly authorized to access.

Enforce ownership at the server/database layer, not only in the interface.

---

# PART 9 — COMPLETE ADMINISTRATION PANEL

Build the administration panel at `/admin`.

The admin panel must be a comprehensive operations console.

Implement the following menu structure and functionality.

## 9.1 Overview

### Admin Dashboard Overview

Show:

- Total customers.
- New registrations.
- Leads.
- Orders.
- Active services.
- Revenue.
- Outstanding invoices.
- MRR.
- Subscription metrics.
- Domain count.
- Hosting account count.
- Support tickets.
- Failed provisioning jobs.
- Provider health.
- Recent activities.
- Important operational alerts.

### Analytics

Include:

- Revenue analytics.
- MRR and ARR.
- Growth.
- Churn.
- Retention.
- Cohort analysis.
- Service profitability.
- Customer acquisition.
- Conversion.
- Payment performance.
- Refunds.
- Product performance.

### Incidents & Status Log

Track:

- Application incidents.
- Provider failures.
- Payment failures.
- Email delivery problems.
- Queue failures.
- Hosting issues.
- Domain registrar issues.
- Resolution timelines.
- Incident ownership.
- Status and severity.

### Reports

Build a central report center supporting:

- Sales and revenue.
- MRR/ARR.
- Churn and retention.
- Customer acquisition.
- Leads and conversion.
- Orders and fulfillment.
- Service margins.
- Hosting utilization.
- Domain performance.
- SEO and SMM.
- Support and SLA.
- Payment fees.
- Refunds and taxes.
- Affiliates and commissions.
- Staff performance.
- Platform and provider health.

Include:

- Date filters.
- Custom filters.
- CSV export.
- PDF export.
- Scheduled reports.
- Permission-controlled access.

## 9.2 Clients & Users

### Customers

Universal registry for:

- Website visitors who submit inquiries.
- Contact form submissions.
- Prospects.
- Registered customers.
- Former customers.
- Business contacts.

Include:

- Contact details.
- Consent.
- Source and UTM information.
- Activity history.
- Lifecycle status.
- Notes.
- Tags.
- Customer timeline.
- Duplicate detection.
- Merge functionality.

### Registered Users

A separate registry for customer accounts.

Include:

- Account profile.
- Verification status.
- Registration date.
- Last login.
- Account status.
- Orders.
- Services.
- Invoices.
- Tickets.
- Domains.
- Hosting.

Internal staff and administrators must be stored separately from customer-facing registered users.

### Leads

Support:

- Form capture.
- Contact inquiries.
- Abandoned checkouts.
- Campaign imports.
- Manual creation.
- Lead stages.
- Lead scoring.
- Ownership.
- Follow-ups.
- Notes.
- Tags.
- Conversion into customers and orders.
- Deduplication.

### Affiliates Manager

Include:

- Affiliate registration.
- Approval.
- Referral codes.
- Commission rules.
- Conversion tracking.
- Commission ledger.
- Payout requests.
- Withdrawal approval.
- Fraud checks.

### Partner / Resellers Manager

Include:

- Reseller accounts.
- Wholesale pricing.
- Commission tiers.
- Referral codes.
- Customer attribution.
- Reseller orders.
- Payouts.
- Partner performance.

Keep affiliate and reseller relationships distinct.

### GDPR Export & Delete Queue

Support:

- Personal data export.
- Erasure requests.
- Anonymization.
- Legal holds.
- Retention policies.
- Request status.
- Processing logs.

### KYC Verification Queue

Support:

- Identity documents.
- Corporate documents.
- Review workflow.
- Approval/rejection.
- Reviewer notes.
- Risk flags.
- Secure storage.
- Access audit logs.

Do not claim regulatory compliance certification simply because KYC features exist.

## 9.3 Orders & Services

### Orders

Manage all orders and their lifecycle.

### Create Order

Allow administrators to:

- Create customer orders.
- Select products.
- Add configurable options.
- Add addons.
- Apply discounts.
- Generate invoices.
- Create fulfillment tasks.

### Cancellation Requests

Include:

- Cancellation reason.
- Refund eligibility.
- Approval.
- Rejection.
- Service termination.
- Refund processing.

### Abandoned Checkouts

Include:

- Incomplete checkout records.
- Customer contact where available.
- Abandonment reason where detectable.
- Recovery campaigns.
- Reminder scheduling.
- Consent and frequency controls.
- Conversion tracking.

### Fulfillment Queue

Build a centralized fulfillment engine.

Support:

- Automatic and manual fulfillment.
- Queue priority.
- Dependencies.
- Assignment.
- SLA timers.
- Provisioning logs.
- Retry.
- Failure handling.
- Idempotency.
- Manual retry.
- Rollback where supported.

Handle fulfillment for:

- SEO services.
- SMM orders.
- Hosting.
- Domains.
- Website services.
- Other catalog products.

### Products Catalog

Manage:

- Products.
- Services.
- Product types.
- Pricing.
- Recurring billing.
- One-time billing.
- Categories.
- Product visibility.
- Ordering requirements.

### Create Product

Provide a complete product creation workflow.

### Product Categories

Support:

- Categories.
- Subcategories.
- Ordering.
- Visibility.
- Filters.
- Navigation grouping.

### Product Requirements

Create reusable requirements templates.

Field types should include:

- Text.
- Textarea.
- Number.
- Email.
- URL.
- Select.
- Radio.
- Checkbox.
- File upload.
- Date.

Support:

- Required fields.
- Conditional fields.
- Validation.
- Sorting.
- Reusable templates.
- Assignment to categories and products.

### Product Add-ons

Support:

- One-time addons.
- Optional services.
- Priority SLA.
- Onboarding.
- Additional deliverables.
- Initial checkout purchase.
- Later purchase for existing services.

### Active Services

Manage:

- Activation.
- Suspension.
- Cancellation.
- Upgrade.
- Downgrade.
- Transfer.
- Renewal.
- Service history.

### Service Transfers

Allow controlled transfer of service ownership or workspace assignment.

### Upgrades & Downgrades

Support:

- Package changes.
- Price adjustments.
- Proration.
- Approval.
- Invoice generation.
- Effective date.

### Checkout Experience

Manage checkout configuration and bind payment gateways through the central Integration Hub.

Do not create duplicate API credential forms.

## 9.4 Billing & Finance

### Invoices

Support:

- Invoice listing.
- Invoice details.
- Issued, unpaid, paid, overdue, cancelled and refunded statuses.
- Tax information.
- PDF generation.
- Printing.
- Payment allocation.

### Create Invoice

Support:

- Customer.
- Itemized lines.
- Quantity.
- Unit price.
- Discounts.
- Taxes.
- Due date.
- Notes.
- Currency.
- Recurring invoice option.

### Subscriptions

Support:

- Recurring schedules.
- Billing periods.
- Automatic payments.
- Renewal.
- Dunning.
- Retry schedules.
- Cancellation.
- Plan changes.
- Subscription history.

### Cash & Vault Ledger

Support:

- Offline cash collections.
- Bank settlements.
- Payment provider top-ups.
- Reserves.
- Adjustments.
- Reconciliation.

Maintain an auditable double-entry or equivalent balanced ledger design.

### Coupons & Promotions

Support:

- Percentage discounts.
- Fixed discounts.
- Category restrictions.
- Product restrictions.
- Minimum purchase.
- Redemption limits.
- Expiration.
- New-customer eligibility.
- Stacking rules.

### Payment Transactions

Track:

- Gateway.
- Transaction ID.
- Customer.
- Invoice.
- Amount.
- Currency.
- Fees.
- Settlement.
- Refunds.
- Status.
- Webhook events.

### Payment Link Generator

Generate secure hosted checkout links for:

- One-time services.
- Custom quotes.
- Retainers.
- Invoices.
- Deposits.

## 9.5 Support & Helpdesk

### Support Tickets

Include:

- Ticket creation.
- Departments.
- Priorities.
- Ownership.
- SLA.
- Replies.
- Attachments.
- Status.
- Escalation.
- Internal notes.
- History.

### Customer Inbox

Provide a unified inbox architecture for:

- Live chat.
- Email.
- WhatsApp, where an authorized provider is configured.

### Predefined Replies & Custom Fields

Provide a configuration overview.

### Predefined Replies

Manage reusable canned replies and macros.

### Custom Ticket Fields

Support:

- Field types.
- Department assignment.
- Required rules.
- Ordering.
- Validation.

### Custom Ticket Statuses

Support configurable statuses, ordering and transitions.

### Knowledge Base

Support:

- Categories.
- Articles.
- FAQs.
- Public/private visibility.
- Search.
- Related articles.
- Staff documentation.

Avoid duplicating the underlying configuration data between the combined configuration page and its dedicated pages.

## 9.6 Communications & Content

### Email Templates

Manage reusable transactional and marketing email templates.

### Mass Mail Composer

Support:

- Audience segments.
- Consent.
- Unsubscribe.
- Scheduling.
- Queueing.
- Rate limits.
- Delivery statistics.

### Audit Logs

Provide a centralized audit trail.

### Notifications

Support:

- In-app announcements.
- Maintenance alerts.
- Billing reminders.
- Service updates.
- Email.
- SMS.
- Push notifications.

Use configured channels and customer consent.

### Pages

Build a CMS page manager.

### Blogs

Build a blog manager with:

- Categories.
- Authors.
- Drafts.
- Scheduling.
- Publishing.
- SEO metadata.

### Navigation Builder

Manage:

- Header menus.
- Footer menus.
- Dashboard navigation.
- Ordering.
- Visibility.
- Nested menu items.

### Media Library

Support:

- Image upload.
- SVG assets.
- Documents.
- Downloadable assets.
- Metadata.
- Access control.
- Optional CDN-backed storage.

## 9.7 Integrations & API

Create a central App & Integration Hub.

See Part 13.

## 9.8 System & Maintenance

### Platform Settings

Create the 11 configuration engines described in Part 17.

### Staff & Departments

Manage:

- Staff accounts.
- Departments.
- Access.
- Staff status.
- 2FA.
- Assignment.

### Roles & Privileges Matrix

Implement fine-grained RBAC.

### Hiring & Applications

Support:

- Job openings.
- Applications.
- Department requisitions.
- Interview stages.
- Application status.

### Audit Logs

Use the same centralized audit data as the Communications section.

### Security & Access Control

Manage:

- 2FA.
- CAPTCHA.
- Session lifetime.
- IP restrictions.
- Rate limits.
- Login security.
- Access rules.

### Backup & Recovery

See Part 20.

### Permanent Automated Updates

See Part 21.

### Cron & Queue Manager

Support:

- Scheduled jobs.
- Manual execution.
- Pause/resume where safe.
- Queue monitoring.
- Retries.
- Error logs.
- Health indicators.

### System & Provider Health

Monitor:

- Application.
- Database.
- Storage.
- Payments.
- SEO providers.
- AI providers.
- Email.
- SMS.
- Domains.
- Hosting.
- Queues.

### AI Copilot Configuration

Manage:

- Active AI provider.
- Model.
- Temperature.
- Provider priority.
- System instructions.
- Tool permissions.
- Role-based access.

---

# PART 10 — SEO SUITE

Build a comprehensive SEO platform inspired by OpenSEO and the supplied references.

Required modules:

1. SEO overview.
2. Keyword research.
3. Keyword suggestions.
4. Search volume.
5. Keyword difficulty.
6. Search intent.
7. Rank tracking.
8. Competitor research.
9. Backlink analysis.
10. Backlink monitoring.
11. Technical website audit.
12. On-page SEO.
13. Content optimization.
14. SERP analysis.
15. AI search visibility.
16. Website performance analysis.
17. SEO reporting.
18. Scheduled audits.

## 10.1 SEO integrations

Support:

- DataForSEO.
- SE Ranking.
- Semrush.
- Ahrefs.
- Serper.dev.
- Mangools.
- Custom REST API adapters.

Do not assume every provider supports every capability.

Build capability-based provider adapters.

## 10.2 Provider failover

For each capability, allow administrators to configure provider priority.

Examples:

- Keyword research provider priority.
- SERP provider priority.
- Backlink provider priority.
- Rank tracking provider priority.
- AI analysis provider priority.

The engine should:

1. Select the highest-priority active provider.
2. Execute the request.
3. Validate the response.
4. Handle timeouts.
5. Handle rate limits.
6. Handle quota exhaustion.
7. Handle authentication errors.
8. Handle empty or unusable results.
9. Retry where appropriate.
10. Fall back to the next eligible provider.
11. Record provider execution and failure logs.

Do not retry permanent errors indefinitely.

## 10.3 Development mode

Provide deterministic mock SEO providers.

The development application must be usable without paid API credentials.

Mock data must be clearly identified as demonstration data.

Never silently use mock results in production.

---

# PART 11 — SOCIAL MEDIA MARKETING MODULE

Implement an SMM panel using the Perfect Panel API v2-compatible interface.

Reference:

`https://demo.perfectpanel.com/api`

Support these operations:

- `services`
- `add`
- `status`
- `balance`
- `refill`
- `cancel`

Build:

- Provider configuration.
- Service synchronization.
- Service categories.
- Price markup.
- Customer orders.
- Order status tracking.
- Refill handling.
- Cancellation handling.
- Provider balance.
- Order history.
- Error logs.
- Retry handling.
- Queue integration.

Validate all requests and responses.

Protect API secrets.

Do not expose provider credentials to customers.

Use mock SMM providers for development.

---

# PART 12 — COPILOTKIT AI ASSISTANT

Build an integrated agentic AI assistant.

Reference:

`https://www.copilotkit.ai/`

Use CopilotKit and Vercel AI SDK where compatible with the approved single-listener architecture.

## 12.1 AI architecture

Use:

- CopilotSidebar or CopilotPopup.
- A self-hosted CopilotRuntime endpoint.
- Vercel AI SDK.
- Server-side model adapters.
- Tool execution through validated internal business services.
- Database-backed conversation persistence where appropriate.

Do not create a separate AI HTTP server.

## 12.2 AI providers

Support:

- Google Gemini.
- OpenAI.
- Anthropic Claude.
- xAI Grok.
- Groq.
- Mistral.
- Llama-compatible providers.
- Custom OpenAI-compatible endpoints.

Implement provider priorities, connection testing, timeouts, usage tracking and fallback.

## 12.3 Context awareness

The assistant should understand the current application context.

Use suitable CopilotKit readable state for:

- Current page.
- Current user.
- Customer dashboard statistics.
- Selected order.
- Selected service.
- Current report.
- Admin context.
- Current product.

Never expose another customer's information.

## 12.4 Retrieval

Build an internal knowledge retrieval system for:

- Service descriptions.
- Pricing.
- FAQs.
- Knowledge base.
- Product documentation.
- Operational guides.
- Platform workflows.

Use a database-backed keyword/full-text retrieval approach initially, with an extensible vector-search adapter if appropriate.

Do not require a separate vector database service for normal shared-hosting operation.

## 12.5 Agent actions

### Guest permissions

- `search_services`
- `get_pricing`
- `explain_workflow`

### Customer permissions

- `get_user_analytics`
- `generate_report_pdf_csv`
- `create_order_session`
- `create_custom_order`
- `update_profile`

### Admin permissions

- `get_all_users`
- `modify_order_status`
- `refund_order`
- `update_user_role`
- `generate_revenue_report`

Add further tools only when required and properly authorized.

## 12.6 Human confirmation

Every write, financial or destructive action requires explicit confirmation.

Examples:

- Creating an order.
- Creating an invoice.
- Refunding a payment.
- Changing a user's role.
- Cancelling a service.
- Modifying a domain.
- Provisioning hosting.

Use confirmation cards or CopilotKit `renderAndWaitForResponse` where supported.

Provide:

- Confirm.
- Cancel.
- Action summary.
- Impact.
- Relevant amount or affected record.

Never allow the AI assistant to execute arbitrary SQL or unrestricted shell commands.

## 12.7 Security

- Forward authentication securely.
- Enforce RBAC.
- Enforce customer ownership.
- Validate tool arguments.
- Apply rate limits.
- Audit tool execution.
- Never expose secrets.
- Never trust model output as authorization.

## 12.8 Generative UI

Where appropriate, render:

- Reports.
- Service summaries.
- Quote builders.
- Invoice previews.
- PDF/CSV export actions.
- Order summaries.
- Checkout actions.

AI actions must call the same business services as the normal application UI.

---

# PART 13 — CENTRAL INTEGRATION HUB

Create one centralized integration management area:

`/admin/integrations`

All provider credentials, API configuration, connection tests and provider health must be managed here.

Do not duplicate credential forms inside individual modules.

Modules should reference configured integrations and maintain only their own operational preferences.

## 13.1 Payment integrations

Support:

1. Website Wallet.
2. Stripe.
3. PayPal.
4. Razorpay.
5. PayU.
6. Cashfree.
7. CoinPayments.
8. Bank Manual Transfer.

For each provider support, where applicable:

- API credentials.
- Test/live mode.
- Webhook configuration.
- Commission percentage.
- Provider fee percentage.
- Minimum accepted amount.
- Maximum accepted amount.
- Supported countries.
- Restricted countries.
- Processing currency.
- Settlement currency.
- Exchange rate configuration.
- Cached/live exchange rate.
- Connection testing.

Use secure, signed and idempotent webhook processing.

Never trust frontend payment success without server-side verification.

## 13.2 Authentication and SSO

Support:

- Google OAuth/OIDC.
- Microsoft OAuth/OIDC.
- GitHub OAuth/OIDC.
- Built-in authentication.

Allow administrators to enable/disable login methods.

Configure secrets and callback URLs centrally.

## 13.3 SEO and AI integrations

Support:

- SE Ranking.
- DataForSEO.
- Mangools.
- Serper.dev.
- Semrush.
- Ahrefs.
- Gemini.
- OpenAI.
- Claude.
- Grok.
- Mistral.
- Llama.
- Groq.
- Custom REST.
- OpenAI-compatible custom endpoints.

## 13.4 Email integrations

Support:

- SMTP.
- Mailchimp.
- SendGrid.
- Amazon SES.
- Mailgun.

## 13.5 SMS and OTP

Support:

- Twilio.
- Vonage.

## 13.6 Storage

Support:

- Local storage.
- FTP.
- SFTP.
- Cloudflare R2.
- Amazon S3.

## 13.7 CAPTCHA and security

Support:

- Google reCAPTCHA.
- Cloudflare Turnstile.
- hCaptcha.

## 13.8 Push notifications

Support:

- Built-in notifications.
- OneSignal.

## 13.9 Analytics

Support:

- Google Analytics 4.
- Google Tag Manager.
- Google Search Console.

## 13.10 Website AI

Support:

- Gemini.
- OpenAI.
- Claude.
- Grok.
- Groq.
- Mistral.
- Llama.

## 13.11 Hosting and domain registrars

Support configurable adapters for:

- cPanel UAPI servers.
- GoDaddy.
- Namecheap.
- eNom.
- ResellerClub.
- Other registrar APIs through an extensible adapter interface.

Do not claim unsupported provider capabilities.

## 13.12 Integration security

Every integration must support as appropriate:

- Encrypted credentials at rest.
- Masked secrets.
- Connection testing.
- Enabled/disabled status.
- Health status.
- Last-tested time.
- Provider priority.
- Permissions/scopes.
- Error logs.
- Rotation of credentials.

Never log API keys or complete authentication headers.

Use a single source of truth for provider credentials.

---

# PART 14 — BILLING, PAYMENTS AND FINANCE

Implement a complete billing system.

Include:

- Customer invoices.
- Admin-created invoices.
- Recurring invoices.
- Subscriptions.
- Payment collection.
- Payment links.
- Wallet.
- Transaction ledger.
- Refunds.
- Coupons.
- Taxes.
- Discounts.
- Provider fees.
- Settlement records.
- Dunning.
- Invoice reminders.
- Currency conversion.
- Payment reconciliation.

Financial requirements:

- Use decimal-safe money handling.
- Store currency explicitly.
- Preserve original transaction amounts.
- Record exchange rates used.
- Use immutable transaction references.
- Maintain ledger consistency.
- Prevent duplicate webhook processing.
- Validate payment ownership.
- Audit refunds and financial adjustments.

Do not mark an invoice paid merely because a frontend redirect indicates success.

---

# PART 15 — PRODUCTS, CONFIGURABLE OPTIONS, ADDONS AND BUNDLES

Build a flexible product catalog.

## 15.1 Products and groups

Products must be assigned to product groups.

Support:

- Public visibility.
- Hidden groups.
- Hidden individual products.
- Active/inactive products.
- Direct order links.
- Product-specific pricing.
- Recurring and one-time billing.

Hidden products must not appear in public catalog browsing.

However, administrators must be able to generate a direct order link for a hidden product.

A direct link does not bypass authorization, pricing validation or checkout security.

## 15.2 Configurable options

Support:

- Option groups.
- Checkbox.
- Select.
- Radio.
- Text.
- Quantity.
- Other appropriate validated input types.

Options may have:

- One-time pricing.
- Recurring pricing.
- Conditional availability.
- Product assignments.
- Validation rules.

## 15.3 Product addons

Support:

- One-time addon charges.
- Checkout upsells.
- Purchase after activation.
- Assignment to eligible products.
- Addon lifecycle and billing history.

Use configurable options for recurring customizations where appropriate.

## 15.4 Product bundles

Support:

- Multiple products.
- Bundle discounts.
- Eligibility.
- Automatic cart population.
- Direct signup links.
- Stacking restrictions.
- Bundle-specific pricing.

---

# PART 16 — DOMAIN AND HOSTING MANAGEMENT

Implement independent domain and hosting business modules with WHMCS-like capabilities.

Do not require WHMCS licensing or WHMCS installation.

## 16.1 WordPress Hosting

Automate WordPress installation through documented cPanel UAPI capabilities.

Support:

- Hosting server assignment.
- Domain selection.
- Installation path.
- Database creation where supported.
- WordPress installation.
- Admin setup.
- SSL status where supported.
- Installation status.
- Provisioning logs.
- Error handling.
- Retry.

Use encrypted cPanel API tokens.

Never expose tokens to customers.

Never construct unsafe shell commands from customer input.

Check actual server API capabilities before enabling features.

Do not assume WordPress Toolkit or any particular UAPI function is installed.

If a feature requires an optional cPanel component, clearly report its availability.

## 16.2 Servers

Manage hosting servers.

Fields should include:

- Server name.
- Hostname.
- IP address.
- Module type.
- API endpoint.
- Username.
- Encrypted API token.
- Connection status.
- Maximum accounts.
- Resource usage where supported.
- Notes.
- Enabled/disabled.

Allow a default server for each applicable module.

Mark the default server clearly.

Require an appropriate default server before automatic provisioning.

## 16.3 Domain pricing

Support:

- TLD.
- Registration price.
- Transfer price.
- Renewal price.
- Pricing periods.
- Currency.
- EPP requirements.
- Registrar assignment.
- Promotional pricing.
- Addons.
- Renewal rules.

## 16.4 Domain registrars

Use capability-based adapters.

Support, subject to actual API availability:

- Availability search.
- Registration.
- Transfer.
- Renewal.
- DNS.
- Nameservers.
- Contacts.
- EPP/auth codes.
- Domain synchronization.
- Webhooks.
- Retry.

Support multiple registrar providers.

Do not assume every registrar offers the same features.

## 16.5 Domain lifecycle

Support:

- Registration.
- Transfer.
- Renewal.
- Expiration.
- Grace period.
- Redemption where supported.
- Transfer locks.
- Privacy addons where supported.
- Contact verification.
- Ownership controls.
- Abuse and authorization controls.

## 16.6 Customer domain management

Customers must be able to:

- View domains.
- View expiry dates.
- Renew.
- Request transfers.
- Manage nameservers.
- Manage DNS where supported.
- Access domain information.
- View invoices.
- View renewal history.

Protect sensitive actions with appropriate authentication and confirmation.

## 16.7 Customer hosting management

Customers must be able to:

- View hosting packages.
- View service status.
- View assigned domain.
- View renewal information.
- Manage WordPress installations.
- Access permitted hosting actions.
- View invoices.
- Request upgrades.
- Request cancellation.

## 16.8 Order integration

Domain and hosting purchases must integrate with:

- Product catalog.
- Configurable options.
- Addons.
- Bundles.
- Checkout.
- Invoices.
- Subscriptions.
- Payment.
- Fulfillment.
- Provisioning queues.

---

# PART 17 — SYSTEM SETTINGS: 11 CONFIGURATION ENGINES

Build these as distinct configuration sections.

Settings must be stored centrally and applied to the running application through validated configuration services.

### 1. General & Branding

- Website identity.
- Company name.
- Logo.
- Favicon.
- Contact information.
- Footer.
- Branding preferences.

### 2. Localization & Currency

- Supported currencies.
- Default currency.
- Exchange rates.
- Timezone.
- Date formats.
- Number formats.
- Language preferences.

### 3. Authentication & 2FA

- Registration.
- Login.
- Password policies.
- SSO.
- Two-factor authentication.
- Session rules.

### 4. Billing & Tax Rules

- VAT/GST.
- Tax rates.
- Tax regions.
- Deposit limits.
- Payment fees.
- Tax exemptions where applicable.

### 5. Invoicing & Dunning

- Invoice numbering.
- Invoice terms.
- Due dates.
- Reminder schedules.
- Dunning retries.
- Late-payment rules.

### 6. Support & SLA

- Departments.
- Business hours.
- SLA targets.
- Priority rules.
- Escalations.

### 7. SEO & Metadata

- Default metadata.
- Open Graph.
- Robots configuration.
- Sitemap.
- Canonical settings.
- Structured data defaults.

### 8. Notifications & Webhooks

- SMTP relay selection.
- Admin alerts.
- Customer alerts.
- Webhook settings.
- Retry policies.

### 9. Security & Rate Limits

- Rate limiting.
- CAPTCHA.
- IP blacklist.
- Session policies.
- Login protection.
- Security headers.

### 10. Compliance & GDPR

- Cookie consent.
- Privacy policies.
- Data export.
- Data erasure.
- Retention.
- Legal holds.

### 11. Developer & API

- API key management.
- API access policies.
- Maintenance mode.
- Webhook endpoints.
- API rate limits.
- Developer diagnostics.

---

# PART 18 — AUTHENTICATION, RBAC AND SECURITY

Build secure authentication and role-based access.

## 18.1 Authentication

Support:

- Email/password.
- Email verification.
- Password reset.
- Secure session management.
- Optional social login.
- Optional two-factor authentication.
- Login rate limits.
- Session revocation.

Use secure password hashing and secure cookie settings.

Never store plaintext passwords.

## 18.2 Roles

At minimum:

- Guest.
- Customer.
- Support Agent.
- Sales Agent.
- Finance Manager.
- SEO Manager.
- SMM Manager.
- Hosting Manager.
- Domain Manager.
- Operations Manager.
- Administrator.
- Super Administrator.

Support custom roles.

## 18.3 Permissions

Implement a fine-grained permission matrix.

Support:

- Read.
- Create.
- Update.
- Delete.
- Approve.
- Refund.
- Export.
- Configure.
- Execute sensitive actions.

Enforce authorization on the server.

## 18.4 Audit logs

Record:

- Login attempts.
- Authentication changes.
- Staff actions.
- Role changes.
- Financial actions.
- Refunds.
- Data exports.
- Sensitive customer changes.
- Integration changes.
- Domain operations.
- Hosting provisioning.
- AI tool execution.
- Backup and restore.
- Software updates.

Use append-only audit behavior and restrict modification/deletion.

## 18.5 General security

Implement:

- CSRF protection where applicable.
- XSS protection.
- SQL injection prevention.
- Input validation.
- Secure file uploads.
- SSRF protections.
- Rate limiting.
- Secure secret handling.
- Secure webhooks.
- Session security.
- Authorization checks.
- Security headers.
- Dependency vulnerability review.

Do not expose stack traces or secrets in production.

---

# PART 19 — NOTIFICATIONS AND COMMUNICATIONS

Build a unified notification service.

Support:

- In-app notifications.
- Email.
- SMS.
- Push notifications where configured.

Use centralized templates.

Support:

- Customer preferences.
- Consent.
- Unsubscribe.
- Delivery status.
- Retry.
- Queueing.
- Audit.

Provide transactional notifications for:

- Registration.
- Verification.
- Order creation.
- Invoice generation.
- Payment success/failure.
- Subscription renewal.
- Domain expiry.
- Hosting provisioning.
- Ticket updates.
- Password changes.
- Security events.

---

# PART 20 — BACKUP AND RECOVERY

Build a production backup and restore system.

Support:

- Application backup where permitted.
- Database backup.
- Uploaded files.
- Configuration backup with secrets protected.
- Local backup.
- S3-compatible storage.
- Cloudflare R2.
- Scheduled backup.
- Manual backup.
- Retention policies.
- Checksum verification.
- Backup integrity tests.
- Restore preview.
- Staged recovery.

Never restore unverified data directly over a live installation.

Require explicit confirmation for destructive restoration.

Create recovery logs.

---

# PART 21 — PERMANENT AUTOMATED UPDATE SYSTEM

Build a permanent automated update system inside the admin panel.

Location:

`/admin/system/updates`

Objective:

Allow future development releases to be installed on the live website using one **Update Now** action.

## 21.1 Providers

Primary:

- GitHub.

Optional:

- Cloudflare R2.
- Amazon S3.
- Manual package upload.

## 21.2 Update process

Support:

1. Release discovery.
2. Version comparison.
3. Signed manifest verification.
4. Package checksum verification.
5. Compatibility checking.
6. File change preview.
7. Migration inspection.
8. Pre-update backup.
9. Staged package preparation.
10. Safe deployment.
11. Database migration.
12. Post-update verification.
13. Rollback when supported.

## 21.3 Safety

Do not apply an update if:

- Signature is invalid.
- Checksum fails.
- Required compatibility checks fail.
- Backup verification fails.
- Package structure is invalid.
- Migration safety requirements are not met.

Use additive and backward-compatible migrations wherever possible.

Avoid unnecessary maintenance downtime.

Do not promise zero downtime where the hosting environment cannot support it.

The update process must be compatible with shared cPanel hosting and the application's single-listener deployment.

---

# PART 22 — DATABASE AND DATA ARCHITECTURE

Design a normalized, scalable MySQL/MariaDB schema.

At minimum consider:

- Users.
- Staff.
- Roles.
- Permissions.
- Customers.
- Leads.
- Customer activity.
- Products.
- Categories.
- Product groups.
- Product options.
- Addons.
- Bundles.
- Orders.
- Order items.
- Services.
- Fulfillment jobs.
- Invoices.
- Invoice items.
- Transactions.
- Refunds.
- Subscriptions.
- Wallets.
- Ledger entries.
- Coupons.
- Domains.
- Registrars.
- Domain pricing.
- Hosting servers.
- Hosting accounts.
- WordPress installations.
- SEO projects.
- Keywords.
- Rank records.
- Audits.
- Backlinks.
- SMM providers.
- SMM services.
- SMM orders.
- Support tickets.
- Ticket messages.
- Knowledge base.
- Affiliates.
- Resellers.
- Commissions.
- Payouts.
- Integrations.
- Encrypted credentials.
- AI conversations.
- AI tool execution logs.
- Notifications.
- Email templates.
- CMS pages.
- Blog posts.
- Media.
- Settings.
- API keys.
- Webhooks.
- Background jobs.
- Cron execution records.
- Audit logs.
- Backup records.
- Update records.

Use:

- Foreign keys.
- Appropriate indexes.
- Unique constraints.
- Transactions.
- Soft deletion where appropriate.
- Explicit status enums or validated state models.
- Consistent timestamps.
- Currency fields.
- Tenant/customer ownership where applicable.

Avoid giant tables and uncontrolled JSON blobs.

Document relationships and important design decisions.

---

# PART 23 — DEVELOPMENT AND PRODUCTION ENVIRONMENTS

Organize the project so the final deliverables are clearly separated.

Suggested output:

`C:\Users\jiten\Desktop\Kimi\TypeScript`

Inside it, provide:

- `development/`
- `production/`
- `docs/`
- `scripts/`
- `tests/`

Adapt this structure to the chosen Next.js workspace architecture without unnecessary duplication.

## 23.1 Development

Must include:

- Local development configuration.
- Seeded demo database.
- Demo customer accounts.
- Demo admin accounts.
- Example orders.
- Example invoices.
- Example services.
- Example SEO data.
- Example SMM data.
- Mock provider adapters.
- Local diagnostics.
- Test scripts.

Development-only credentials must be generated and documented safely.

Never reuse reference application credentials.

## 23.2 Production

Must include:

- Clean production build.
- No demo records.
- No test accounts.
- No hardcoded credentials.
- No mock provider silently enabled.
- Production configuration.
- Environment template.
- Database migrations.
- Installer.
- Cron instructions.
- Deployment documentation.
- Backup and recovery instructions.

Both environments must use the same single-listener application architecture.

---

# PART 24 — INSTALLER

Create a secure initial installation workflow at `/install`.

The installer should:

1. Check Node.js runtime compatibility.
2. Check required PHP-free Node.js dependencies and runtime requirements.
3. Check filesystem permissions.
4. Check database connectivity.
5. Check database version compatibility.
6. Configure the application URL.
7. Configure database details.
8. Configure initial company details.
9. Create the first Super Administrator.
10. Run migrations.
11. Create required default settings.
12. Verify installation.
13. Disable or lock the installer after successful setup.

Do not expose installation functionality after completion.

Never use default production passwords.

Validate all installation inputs.

Document manual installation as a fallback if the cPanel runtime requires a different startup workflow.

---

# PART 25 — PERFORMANCE AND RELIABILITY

Implement:

- Server-side rendering where appropriate.
- Efficient database queries.
- Pagination.
- Indexed filtering.
- Caching where safe.
- Optimized images.
- Lazy loading.
- Code splitting.
- Efficient bundle sizes.
- Background processing for expensive tasks.
- Timeouts.
- Retry policies.
- Error boundaries.
- Structured logging.

Do not block normal customer requests with long-running SEO, AI or provisioning operations.

Use asynchronous jobs for expensive operations.

Respect shared-hosting CPU, memory, execution-time and process limits.

Provide graceful degradation when optional providers are unavailable.

---

# PART 26 — TESTING AND QUALITY ASSURANCE

The application must not be considered complete merely because it builds.

Implement a comprehensive test plan.

## 26.1 Functional tests

Test:

- Registration.
- Login.
- Password reset.
- Customer permissions.
- Admin permissions.
- Product creation.
- Product ordering.
- Checkout.
- Payment webhooks.
- Invoice generation.
- Subscription lifecycle.
- Refund handling.
- SEO jobs.
- SMM jobs.
- Hosting provisioning adapters.
- Domain operations.
- Support tickets.
- Notifications.
- AI tool permissions.
- Queue retries.
- Backup verification.
- Update validation.

## 26.2 Security tests

Test:

- Unauthorized access.
- Cross-customer data access.
- Role escalation.
- Invalid webhook signatures.
- Duplicate payment events.
- File upload restrictions.
- Rate limits.
- Secret leakage.
- AI tool misuse.
- CSRF/XSS/SQL injection defenses.

## 26.3 Visual tests

Compare the new application against all three supplied design references.

Use matching:

- Viewport sizes.
- Routes.
- UI states.
- Screenshots.

Record deviations and correct them.

## 26.4 Architecture tests

Verify:

- One application entry point.
- One externally exposed HTTP listener.
- No mandatory additional HTTP servers.
- All frontend and API routes use one origin.
- Database-backed jobs work.
- Cron processing works.
- MySQL/MariaDB compatibility.
- Production build works.
- cPanel startup instructions are accurate.

## 26.5 Build and deployment tests

Run:

- TypeScript checks.
- Linting.
- Unit tests.
- Integration tests.
- Production build.
- Database migration tests.
- Production configuration validation.

Do not hide failed tests.

Document any unavailable external integration tests and why they could not be completed.

---

# PART 27 — PHASED EXECUTION AND APPROVAL GATE

This project must follow a strict phased workflow.

## PHASE 1 — COMPLETE RESEARCH AND REVERSE ENGINEERING

Before coding the application:

1. Inspect all authorized reference source directories.
2. Inspect all available live reference applications.
3. Analyze all three visual design systems.
4. Map public website pages.
5. Map dashboard pages.
6. Map administration pages.
7. Identify available functionality.
8. Identify existing data structures and workflows.
9. Analyze API contracts.
10. Identify reusable design patterns.
11. Research the technical compatibility of the selected stack.
12. Validate Next.js single-listener deployment options.
13. Assess cPanel/CloudLinux/Passenger compatibility.
14. Assess MySQL/MariaDB schema compatibility.
15. Identify external integrations and their limitations.
16. Prepare the final technical architecture.

Create these files inside:

`C:\Users\jiten\Desktop\Kimi\TypeScript`

Required documents:

- `REA_REPORT.md`
- `PLAN.md`
- `ARCHITECTURE.md`
- `DESIGN_AUDIT.md`
- `DESIGN_SYSTEM.md`
- `DESIGN_PAGE_MAPPING.md`
- `DESIGN_IMPLEMENTATION_CHECKLIST.md`
- `DATABASE_DESIGN.md`
- `CPANEL_DEPLOYMENT_PLAN.md`
- `INTEGRATION_MATRIX.md`
- `SECURITY_PLAN.md`
- `TEST_STRATEGY.md`
- `PROGRESS.md`

The architecture document must explicitly confirm:

- Why the selected stack is suitable.
- How the single HTTP listener works.
- How the application will run on cPanel.
- How background jobs work without separate services.
- How MySQL/MariaDB is used.
- How development and production builds are separated.
- How the three reference designs will be reproduced.
- Which features depend on external provider credentials.
- Which features require optional hosting capabilities.

### PHASE 1 STOP CONDITION

After completing Phase 1, STOP.

Present:

1. Research findings.
2. Design findings.
3. Proposed stack.
4. Architecture.
5. Single-listener deployment approach.
6. cPanel compatibility assessment.
7. Database design.
8. Module implementation plan.
9. Risks and limitations.
10. Estimated implementation stages.

Wait for explicit project-owner approval before writing application source code.

You may create the Phase 1 documentation inside the output directory.

Do not scaffold or implement the application before approval.

## PHASE 2 — PROJECT FOUNDATION

After explicit approval:

1. Create the application workspace.
2. Initialize the approved stack.
3. Configure TypeScript.
4. Configure Next.js.
5. Configure the database.
6. Implement migrations.
7. Configure authentication.
8. Configure RBAC.
9. Implement the application startup entry point.
10. Verify the single-listener architecture.
11. Establish shared UI components.
12. Establish module boundaries.
13. Configure testing.
14. Configure logging and error handling.
15. Establish development and production configurations.

## PHASE 3 — CORE APPLICATION AND DESIGN IMPLEMENTATION

Build:

1. Public website.
2. Customer dashboard.
3. Admin dashboard.
4. Authentication.
5. Customers and users.
6. Product catalog.
7. Orders.
8. Billing.
9. Invoices.
10. Support.
11. Notifications.
12. CMS.
13. Integration Hub.
14. System settings.

Match the supplied designs as closely as possible.

## PHASE 4 — ADVANCED MODULES

Implement:

1. SEO Suite.
2. SMM.
3. AI Copilot.
4. Payment integrations.
5. Subscription billing.
6. Hosting.
7. WordPress provisioning.
8. Domains.
9. Registrars.
10. Affiliates.
11. Resellers.
12. Reports.
13. Fulfillment queue.
14. Backup and recovery.
15. Automated updates.
16. Cron and queue management.
17. Security monitoring.

## PHASE 5 — TESTING AND REFINEMENT

1. Run full functional testing.
2. Run security testing.
3. Run database tests.
4. Run production build.
5. Run visual comparisons.
6. Correct design deviations.
7. Test mobile responsiveness.
8. Test queue and cron behavior.
9. Test the single-listener architecture.
10. Verify MySQL/MariaDB compatibility.
11. Review performance.
12. Correct all critical and high-priority defects.

## PHASE 6 — FINAL DELIVERY

Deliver:

- Complete development environment.
- Clean production environment.
- Database migrations.
- Seed scripts.
- Installation workflow.
- cPanel deployment instructions.
- Cron instructions.
- Integration setup instructions.
- Backup and recovery instructions.
- Automated update documentation.
- Test reports.
- Visual comparison report.
- Final architecture documentation.
- Known limitations.
- Production readiness checklist.

Provide:

- Exact local startup command.
- Exact local application URL.
- Development demo credentials.
- Admin demo credentials.
- Production build command.
- cPanel startup instructions.
- Database migration commands.
- Cron configuration.
- Required environment variables.

Never invent successful test results or claim unsupported features work.

---

# PART 28 — IMPLEMENTATION RULES

Follow these rules throughout the project.

### Code quality

- Use strict TypeScript.
- Avoid `any` unless justified.
- Use reusable components.
- Maintain modular business logic.
- Keep database access out of presentation components.
- Validate all input.
- Handle errors consistently.
- Avoid duplicated business logic.
- Use transactions for critical operations.
- Document non-obvious decisions.

### Product quality

- No fake functionality.
- No dead buttons.
- No placeholder dashboards presented as completed modules.
- No hardcoded API responses in production.
- No fake payment success.
- No fake provisioning success.
- No misleading provider health.
- No customer data leakage.
- No unfinished critical workflows.

### Design quality

- Respect all three design references.
- Preserve their separate visual identities.
- Target 90% visual similarity.
- Build responsive pages.
- Use consistent components.
- Avoid generic redesigns.

### Infrastructure quality

- One application process.
- One external HTTP listener.
- One public origin.
- No mandatory external worker servers.
- No mandatory Redis.
- No Docker requirement.
- MySQL/MariaDB production support.
- cPanel and CloudLinux compatibility.

### Security quality

- Never hardcode production secrets.
- Never expose API keys.
- Never trust frontend permissions.
- Never bypass financial confirmation.
- Never execute unrestricted AI-generated commands.
- Never silently apply unverified software updates.

### Progress management

Maintain `PROGRESS.md`.

After every major milestone, record:

- Completed work.
- Files/modules created.
- Tests performed.
- Test results.
- Remaining tasks.
- Known issues.
- Next milestone.

Do not claim completion when the work is incomplete.

If context or execution time is interrupted, resume from `PROGRESS.md` and the existing implementation without rebuilding completed work unnecessarily.

---

# FINAL PROJECT ACCEPTANCE CRITERIA

The project is accepted only when the following conditions are met.

1. The application is independently implemented from scratch.
2. The public website works.
3. The customer dashboard works.
4. The administration panel works.
5. The three interfaces match their supplied designs approximately 90%.
6. The application uses a unified Next.js + TypeScript modular monolith.
7. The application uses one externally exposed HTTP listener.
8. All modules operate through the same application origin.
9. No mandatory separate NestJS, Python or Go server exists.
10. No mandatory Redis or Docker service exists.
11. Production supports MySQL/MariaDB.
12. cPanel/CloudLinux/LiteSpeed deployment is properly addressed.
13. Background processing works through database queues and cron.
14. Authentication and RBAC work correctly.
15. Products, orders, services and fulfillment are integrated.
16. Billing and invoices work correctly.
17. Payment integrations have secure webhook processing.
18. SEO tools have real provider adapters and development mocks.
19. SMM has a working provider adapter and order lifecycle.
20. AI Copilot uses secure, role-controlled tools.
21. Hosting and WordPress provisioning use documented provider capabilities.
22. Domain registration and management use capability-based adapters.
23. The integration hub is centralized.
24. Admin modules and settings are implemented.
25. Backup and recovery workflows are available.
26. Automated updates verify packages before deployment.
27. The installer is secure.
28. Tests and visual verification have been performed.
29. Development and production deliverables are separated.
30. All final project output is inside the authorized output directory.

---

# FINAL DIRECTIVE

Build WebServicers as a serious, production-oriented SaaS platform.

The supplied reference applications define its design direction and functional requirements.

The selected architecture must prioritize simplicity, maintainability, security, performance and real-world compatibility with shared cPanel hosting.

Do not overengineer the infrastructure.

Do not split the application into separate listening services.

Do not copy old source code.

Do not replace the approved designs with generic templates.

Do not skip the research and approval phase.

Do not create fake features to make the project appear complete.

**The final goal is one unified, professionally designed, independently implemented WebServicers platform, running through one Node.js application and one HTTP listener, ready for deployment on cPanel with CloudLinux and LiteSpeed.**

FINAL OUTPUT DIRECTORY:

`C:\Users\jiten\Desktop\Kimi\TypeScript`

This is the only authorized destination for all development output.