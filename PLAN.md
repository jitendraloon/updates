# PLAN.md — Phase 1 Implementation Plan
## WebServicers Platform — Complete Clean-Room Development

---

## Overview

This plan documents the complete Phase 1 research findings and the approved implementation roadmap for building the WebServicers platform as a Next.js + TypeScript modular monolith deployable on cPanel/CloudLinux/LiteSpeed.

**Phase 1 Status**: ✅ **COMPLETE** — Research, audit, and master planning finished.
**Next Phase**: Phase 2 — Project Foundation (requires explicit approval)

---

## Phase 1 Deliverables (All Created)

| Document | Status | Description |
|----------|--------|-------------|
| `REA_REPORT.md` | ✅ Complete | Reverse engineering analysis of all references |
| `ARCHITECTURE.md` | ✅ Complete | Technical architecture specification |
| `DESIGN_AUDIT.md` | ✅ Complete | Visual design audit of 3 references |
| `DESIGN_SYSTEM.md` | ✅ Complete | Design tokens, components, patterns |
| `DESIGN_PAGE_MAPPING.md` | ✅ Complete | Page-by-page implementation mapping |
| `DESIGN_IMPLEMENTATION_CHECKLIST.md` | ✅ Complete | 90% fidelity verification checklist |
| `DATABASE_DESIGN.md` | ✅ Complete | MySQL/MariaDB schema design |
| `CPANEL_DEPLOYMENT_PLAN.md` | ✅ Complete | cPanel/CloudLinux deployment strategy |
| `INTEGRATION_MATRIX.md` | ✅ Complete | External integrations & capabilities |
| `SECURITY_PLAN.md` | ✅ Complete | Security model & implementation |
| `TEST_STRATEGY.md` | ✅ Complete | Comprehensive test plan |
| `PROGRESS.md` | ✅ Complete | Progress tracker |

---

## Phase 2 — Project Foundation (Pending Approval)

### 2.1 Workspace Initialization
- [ ] Create Next.js 15 project with TypeScript strict mode
- [ ] Configure `tsconfig.json` with path aliases
- [ ] Set up Tailwind CSS with design tokens from `DESIGN_SYSTEM.md`
- [ ] Configure ESLint, Prettier, Husky pre-commit hooks
- [ ] Set up Vitest + Playwright test infrastructure

### 2.2 Database & ORM
- [ ] Initialize Prisma with MySQL provider
- [ ] Create schema from `DATABASE_DESIGN.md` (47 models)
- [ ] Generate and test migrations
- [ ] Create seed scripts for development data
- [ ] Verify MySQL/MariaDB compatibility

### 2.3 Authentication & RBAC
- [ ] Implement session-based auth with HttpOnly cookies
- [ ] JWT with RS256 (15-min expiry) for API
- [ ] Role hierarchy: Guest → Customer → Staff → Admin → Super Admin
- [ ] Permission matrix (module/action based)
- [ ] OAuth providers: Google, Microsoft, GitHub
- [ ] 2FA (TOTP) with backup codes

### 2.4 Application Entry Point
- [ ] `server.js` reading `process.env.PORT`
- [ ] Passenger/LiteSpeed compatible startup
- [ ] Middleware for auth, RBAC, installer guard
- [ ] Route groups: `(marketing)`, `(portal)`, `(admin)`, `(api)`

### 2.5 Shared UI Component Library
- [ ] Design token CSS variables
- [ ] Base components: Button, Input, Card, Badge, Modal, Dropdown, Table, Tabs
- [ ] Layout shells: MarketingShell, PortalShell, AdminShell
- [ ] Navigation: Navbar, Sidebar, Topbar, Command Palette
- [ ] Feedback: Toast, Tooltip, Loading states

### 2.6 Module Boundaries
- [ ] Define internal module structure (38 modules per Master Command)
- [ ] Establish dependency rules
- [ ] Create barrel exports for each module
- [ ] Set up integration hub pattern

### 2.7 Configuration & Environment
- [ ] `.env.example` with all required variables
- [ ] Settings model for runtime configuration
- [ ] 11 Configuration engines (Part 17)
- [ ] Development vs production configs

### 2.8 Testing Infrastructure
- [ ] Unit tests: Vitest
- [ ] Integration tests: Vitest + Testcontainers (MySQL)
- [ ] E2E tests: Playwright
- [ ] Visual regression: Playwright screenshots
- [ ] CI pipeline configuration

---

## Phase 3 — Core Application & Design Implementation

### 3.1 Public Website (Marketing)
| Page | Reference | Priority |
|------|-----------|----------|
| `/` (Home) | Frontend `page.tsx` | P0 |
| `/services` | Frontend `services/page.tsx` | P0 |
| `/services/[slug]` | Frontend `services/[slug]/page.tsx` | P0 |
| `/pricing` | Frontend `pricing/page.tsx` | P0 |
| `/seo` | Frontend `seo/page.tsx` | P0 |
| `/blog` + `/blog/[slug]` | Frontend `blog/page.tsx` | P1 |
| `/google-search-ads` | Frontend `google-search-ads/page.tsx` | P1 |
| `/google-shopping-ads` | Frontend `google-shopping-ads/page.tsx` | P1 |
| `/google-my-business` | Frontend `google-my-business/page.tsx` | P1 |
| `/facebook-ads` | Frontend `facebook-ads/page.tsx` | P1 |
| `/instagram-ads` | Frontend `instagram-ads/page.tsx` | P1 |
| `/linkedin-marketing` | Frontend `linkedin-marketing/page.tsx` | P1 |
| `/tiktok-marketing` | Frontend `tiktok-marketing/page.tsx` | P1 |
| `/youtube-ads` | Frontend `youtube-ads/page.tsx` | P1 |
| `/android-marketing` | Frontend `android-marketing/page.tsx` | P1 |
| `/website-design` | Frontend `website-design/page.tsx` | P1 |
| `/website` | Frontend `website/page.tsx` | P1 |
| `/marketing-analytics` | Frontend `marketing-analytics/page.tsx` | P1 |
| `/talk-to-an-expert` | Frontend `talk-to-an-expert/page.tsx` | P1 |
| `/help` | Frontend `help/page.tsx` | P2 |
| `/tools` | Frontend `tools/page.tsx` | P2 |
| `/contact` | Frontend `contact/page.tsx` | P1 |
| `/login` | Frontend `login/page.tsx` | P0 |
| `/register` | Frontend `register/page.tsx` | P0 |
| Legal pages (terms, privacy, legal, cookie-settings) | Frontend | P2 |

### 3.2 Customer Dashboard (Portal)
| Page | Reference | Priority |
|------|-----------|----------|
| `/dashboard` | User Dashboard `page.tsx` | P0 |
| `/dashboard/account` | User Dashboard profile | P0 |
| `/dashboard/orders` | User Dashboard orders | P0 |
| `/dashboard/services` | User Dashboard services | P0 |
| `/dashboard/invoices` | User Dashboard invoices | P0 |
| `/dashboard/transactions` | User Dashboard wallet | P0 |
| `/dashboard/subscriptions` | User Dashboard services | P1 |
| `/dashboard/domains` | New — extend design | P1 |
| `/dashboard/hosting` | New — extend design | P1 |
| `/dashboard/seo` | User Dashboard SEO | P1 |
| `/dashboard/smm` | User Dashboard SMM | P1 |
| `/dashboard/support` | User Dashboard `support/page.tsx` | P0 |
| `/dashboard/notifications` | New — extend design | P1 |
| `/dashboard/settings` | User Dashboard settings | P0 |

### 3.3 Administration Panel (Admin)
| Section | Routes | Reference | Priority |
|---------|--------|-----------|----------|
| Overview | `/admin` | Admin `page.tsx` | P0 |
| Analytics | `/admin/analytics` | Admin screenshots | P1 |
| Incidents | `/admin/incidents` | Admin screenshots | P1 |
| Reports | `/admin/reports/*` | Admin 14 reports | P1 |
| Clients & Users | `/admin/clients`, `/admin/users`, `/admin/leads` | Admin screenshots | P0 |
| Affiliates | `/admin/affiliates` | Admin screenshots | P1 |
| Resellers | `/admin/resellers` | Admin screenshots | P1 |
| GDPR/KYC | `/admin/customers/kyc`, `/admin/customers/gdpr` | Admin screenshots | P1 |
| Orders | `/admin/orders/*` | Admin 7 order states | P0 |
| Products | `/admin/products/*` | Admin 5 product states | P0 |
| Fulfillment | `/admin/fulfillment` | New — extend design | P1 |
| Billing | `/admin/billing/*` | Admin screenshots | P0 |
| Support | `/admin/support/*` | Admin 4 support states | P0 |
| Communications | `/admin/communications/*` | Admin screenshots | P1 |
| Integrations | `/admin/integrations` | Admin screenshots | P0 |
| System | `/admin/system/*` | Admin screenshots | P1 |

### 3.4 Core Modules
- [ ] AuthModule — Authentication, sessions, OAuth, 2FA
- [ ] UserModule — Profiles, preferences, avatar
- [ ] CustomerModule — Customer 360, timeline, tags, notes
- [ ] AdminModule — Admin-specific utilities
- [ ] StaffModule — Staff accounts, departments
- [ ] RolesModule — RBAC, permissions matrix
- [ ] LeadModule — Lead capture, scoring, conversion
- [ ] ProductModule — Catalog, packages, addons, requirements
- [ ] CategoryModule — Hierarchical categories
- [ ] OrderModule — Order lifecycle, briefs, conversations
- [ ] FulfillmentModule — Queue, SLA, provisioning logs
- [ ] ServiceModule — Client services, activation, suspension
- [ ] BillingModule — Invoices, payments, wallet, ledger
- [ ] InvoiceModule — Invoice generation, PDF, formalization
- [ ] SubscriptionModule — Recurring, dunning, proration
- [ ] PaymentModule — Gateway registry, webhooks, refunds
- [ ] WalletModule — Balance, movements, top-ups
- [ ] SupportModule — Tickets, inbox, replies, SLA
- [ ] KnowledgeBaseModule — Articles, categories, search
- [ ] NotificationModule — In-app, email, SMS, push
- [ ] ContentModule — Pages, blogs, navigation, media
- [ ] SettingsModule — 11 configuration engines

---

## Phase 4 — Advanced Modules

### 4.1 SEO Suite
- [ ] SEOModule — Projects, context, overview
- [ ] KeywordModule — Research, suggestions, volume, difficulty
- [ ] RankTrackingModule — Domains, keywords, schedules, history
- [ ] SiteAuditModule — Crawler, issues, lighthouse
- [ ] BacklinkModule — Analysis, monitoring, disavow
- [ ] AIVisibilityModule — Prompt tracking, engine monitoring
- [ ] Provider adapters: DataForSEO, SE Ranking, Mangools, Serper, Semrush, Ahrefs
- [ ] Provider failover with budget caps
- [ ] Mock providers for development

### 4.2 SMM Panel
- [ ] SMMModule — Provider config, service sync
- [ ] PerfectPanel API v2 adapter
- [ ] Service categories, markup, margins
- [ ] Customer orders, status tracking
- [ ] Refill/cancel handling
- [ ] Provider balance monitoring
- [ ] Mock provider for development

### 4.3 AI Copilot
- [ ] CopilotModule — Sidebar/Popup, runtime endpoint
- [ ] AIOrchestrationModule — Multi-provider, fallback
- [ ] Context awareness: readable state per scope
- [ ] Retrieval system: KB, services, pricing, workflows
- [ ] Agent actions: Guest, Customer, Admin permissions
- [ ] Human confirmation for write/financial actions
- [ ] Generative UI: reports, summaries, previews

### 4.4 Payment Integrations
- [ ] Stripe (Checkout Sessions, webhooks, refunds)
- [ ] PayPal (Orders v2, capture, refunds)
- [ ] Razorpay (Payment Links, webhooks)
- [ ] PayU (Redirect, hash verification)
- [ ] Cashfree (Orders API, webhooks)
- [ ] CoinPayments (Crypto, IPN)
- [ ] Wallet (Internal balance)
- [ ] Bank Manual (Instructions, manual verification)

### 4.5 Hosting & WordPress
- [ ] HostingModule — Server management, UAPI
- [ ] WordPressModule — Installation, admin setup, SSL
- [ ] ServerModule — cPanel UAPI adapters
- [ ] Provisioning queue integration

### 4.6 Domains & Registrars
- [ ] DomainModule — Lifecycle, pricing, customer management
- [ ] RegistrarModule — Capability-based adapters
- [ ] Adapters: GoDaddy, Namecheap, eNom, ResellerClub
- [ ] DNS management, nameservers, contacts
- [ ] Availability search, registration, transfer, renewal

### 4.7 Affiliates & Resellers
- [ ] AffiliateModule — Registration, codes, commissions, payouts
- [ ] ResellerModule — Wholesale pricing, tiers, attribution

### 4.8 Reports & Analytics
- [ ] ReportingModule — 14 report types, filters, CSV/PDF
- [ ] AnalyticsModule — Revenue, MRR, churn, cohorts
- [ ] Scheduled reports with delivery

### 4.9 Infrastructure
- [ ] QueueModule — JobQueue worker, retries, dead letter
- [ ] CronModule — cPanel cron, manual trigger, monitoring
- [ ] BackupModule — DB, files, config, S3/R2, verification
- [ ] UpdateModule — Signed manifests, staged deploy, rollback
- [ ] SecurityModule — Audit logs, rate limits, CAPTCHA, headers
- [ ] AuditLogModule — Centralized append-only logs

---

## Phase 5 — Testing & Refinement

### 5.1 Functional Testing
- [ ] Registration, login, password reset flows
- [ ] Customer permissions & data isolation
- [ ] Admin permissions & RBAC
- [ ] Product creation → order → fulfillment → service activation
- [ ] Checkout with all 8 gateways
- [ ] Payment webhook handling (success, failure, refund)
- [ ] Invoice generation, PDF, formalization
- [ ] Subscription lifecycle (renewal, dunning, cancellation)
- [ ] SEO jobs (audit, rank, backlink, keyword)
- [ ] SMM orders (create, sync, refill, cancel)
- [ ] Hosting provisioning (mock UAPI)
- [ ] Domain operations (mock registrar)
- [ ] Support tickets (create, reply, escalate)
- [ ] Notifications (in-app, email, SMS)
- [ ] AI tool permissions per role
- [ ] Queue retries & failure handling
- [ ] Backup creation & verification
- [ ] Update validation (signature, checksum, migration)

### 5.2 Security Testing
- [ ] Unauthorized access attempts
- [ ] Cross-customer data access
- [ ] Role escalation attempts
- [ ] Invalid webhook signatures
- [ ] Duplicate payment events
- [ ] File upload restrictions
- [ ] Rate limiting effectiveness
- [ ] Secret leakage scans
- [ ] AI tool misuse prevention
- [ ] CSRF/XSS/SQL injection defenses

### 5.3 Visual Testing
- [ ] Desktop (1920px, 1366px)
- [ ] Tablet (768px, 1024px)
- [ ] Mobile (375px, 414px)
- [ ] All 3 reference designs compared
- [ ] Component-level visual regression
- [ ] Dark/light theme consistency
- [ ] RTL support (if needed)

### 5.4 Architecture Testing
- [ ] Single entry point verification
- [ ] Single HTTP listener verification
- [ ] No mandatory external servers
- [ ] All routes on same origin
- [ ] DB-backed jobs functional
- [ ] Cron processing functional
- [ ] MySQL/MariaDB compatibility
- [ ] Production build successful
- [ ] cPanel startup instructions accurate

### 5.5 Build & Deployment Testing
- [ ] TypeScript strict check passes
- [ ] ESLint/Prettier pass
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Production build completes
- [ ] Database migration test (clean + seeded)
- [ ] Production config validation
- [ ] Deployment package creation

---

## Phase 6 — Final Delivery

### 6.1 Development Environment
- [ ] Complete source code in `C:\Users\jiten\Desktop\Kimi\TypeScript`
- [ ] Local development config (`.env.development`)
- [ ] Seeded demo database with realistic data
- [ ] Demo accounts: admin, customer, staff
- [ ] Example orders, invoices, services, SEO/SMM data
- [ ] Mock provider adapters enabled
- [ ] Local diagnostics & test scripts

### 6.2 Production Environment
- [ ] Clean production build (`.next/`, `prisma/`, `public/`)
- [ ] No demo records or test accounts
- [ ] No hardcoded credentials
- [ ] No mock providers enabled
- [ ] Production configuration template (`.env.example`)
- [ ] Database migrations (idempotent)
- [ ] Installer workflow (`/install`)
- [ ] Cron instructions for cPanel
- [ ] Deployment documentation
- [ ] Backup/recovery instructions
- [ ] Automated update documentation

### 6.3 Documentation Package
- [ ] Exact local startup command
- [ ] Exact local application URL
- [ ] Development demo credentials
- [ ] Admin demo credentials
- [ ] Production build command
- [ ] cPanel startup instructions
- [ ] Database migration commands
- [ ] Cron configuration
- [ ] Required environment variables
- [ ] Known limitations document
- [ ] Production readiness checklist
- [ ] Visual comparison report
- [ ] Test reports (functional, security, visual)
- [ ] Final architecture documentation

---

## Approval Gates

| Gate | Requirement | Status |
|------|-------------|--------|
| **Phase 1 → 2** | All 12 Phase 1 docs complete; architecture approved | ✅ Ready |
| **Phase 2 → 3** | Foundation working: auth, DB, modules, UI kit, tests | ⏳ Pending |
| **Phase 3 → 4** | Core app complete: public, portal, admin, core modules | ⏳ Pending |
| **Phase 4 → 5** | Advanced modules integrated and functional | ⏳ Pending |
| **Phase 5 → 6** | All tests pass; visual fidelity ≥ 90%; architecture verified | ⏳ Pending |
| **Phase 6 → Acceptance** | All acceptance criteria met; deliverables packaged | ⏳ Pending |

---

## Resource Requirements

### Development Machine (Current)
- Node.js 24.22.1 ✅
- npm 11.19.1 ✅
- Git 2.56.0 ✅
- PHP 8.5.12 ✅ (for reference only)
- **Missing**: Go, Python, Java, Kotlin, Docker, pnpm
- **Note**: Only Node.js/TypeScript work can be verified locally

### Production Hosting (cPanel/CloudLinux)
- Node.js 20.x or 22.x LTS
- MariaDB 10.6+ / MySQL 8.0+
- Phusion Passenger / LiteSpeed
- Cron jobs
- SSH/SFTP access
- File Manager
- MySQL Databases

### External Services (Credentials Needed)
| Service | Purpose | Phase |
|---------|---------|-------|
| Stripe | Payments | 4 |
| PayPal | Payments | 4 |
| Razorpay | Payments | 4 |
| PayU | Payments | 4 |
| Cashfree | Payments | 4 |
| CoinPayments | Crypto payments | 4 |
| DataForSEO | SEO data | 4 |
| SE Ranking | SEO data | 4 |
| Mangools | SEO data | 4 |
| Serper.dev | SEO data | 4 |
| Semrush | SEO data | 4 |
| Ahrefs | SEO data | 4 |
| PerfectPanel | SMM provider | 4 |
| OpenAI | AI | 4 |
| Anthropic | AI | 4 |
| Google Gemini | AI | 4 |
| xAI Grok | AI | 4 |
| Mistral | AI | 4 |
| Groq | AI | 4 |
| SendGrid/Mailgun/SES | Email | 4 |
| Twilio/Vonage | SMS | 4 |
| Cloudflare R2/S3 | Storage | 4 |
| GoDaddy/Namecheap | Domains | 4 |
| cPanel UAPI | Hosting | 4 |

---

## Risk Register

| ID | Risk | Probability | Impact | Mitigation |
|----|------|-------------|--------|------------|
| R1 | cPanel Node.js version mismatch | MEDIUM | HIGH | Document exact version; test in staging |
| R2 | MySQL strict mode breaks queries | LOW | HIGH | Prisma handles; verify all migrations |
| R3 | File upload size limits | MEDIUM | MEDIUM | Chunked uploads; config via `.htaccess` |
| R4 | Cron job timeout (60-120s typical) | HIGH | MEDIUM | Batch processing; async job queue |
| R5 | LiteSpeed cache serves stale content | MEDIUM | MEDIUM | Cache-Control headers; purge on deploy |
| R6 | SEO provider API costs exceed budget | MEDIUM | HIGH | Budget caps in code; alerts in admin |
| R7 | PerfectPanel API breaking changes | LOW | MEDIUM | Version pin; adapter pattern |
| R8 | CopilotKit generative UI instability | LOW | LOW | Pin version; feature flags |
| R9 | Update signature verification fails | LOW | CRITICAL | Test Ed25519 thoroughly; rollback path |
| R10 | SSL cert renewal on shared hosting | MEDIUM | HIGH | Document Let's Encrypt via cPanel |
| R11 | WordPress Toolkit unavailable on server | HIGH | MEDIUM | Feature detect; graceful degradation |
| R12 | Registrar API rate limits | MEDIUM | MEDIUM | Exponential backoff; queue requests |

---

## Next Steps

1. **Review this plan** and all Phase 1 documents
2. **Provide explicit approval** to proceed to Phase 2
3. **Supply any missing credentials** for external integrations (can be added to `.env.example` as placeholders)
4. **Confirm production domain structure** and cPanel account details

---

*Plan generated: 2026-12-01*
*Based on complete Phase 1 research per Master Command*
*Ready for Phase 2 upon approval*