# DESIGN_PAGE_MAPPING.md — Page-by-Page Implementation Mapping
## WebServicers Platform — Complete Route Inventory & Reference Mapping

---

## Overview

This document maps every route in the new WebServicers application to its design reference source. Three distinct design languages must be preserved:
- **Public Frontend** → `C:\Users\jiten\Desktop\Antigravity\Design\Frontend` + `http://127.0.0.1:3000`
- **Admin Dashboard** → `C:\Users\jiten\Desktop\Antigravity\Design\Admin Dasboard` + `http://127.0.0.1:3001/admin`
- **User Dashboard** → `C:\Users\jiten\Desktop\Antigravity\Design\User Dasboard` + `http://127.0.0.1:3002/dashboard`

**Total Routes**: ~65 unique pages across 3 interfaces

---

## 1. Public Frontend Routes (Marketing Website)

| Route | Reference File | Layout | Priority | Notes |
|-------|----------------|--------|----------|-------|
| `/` | `src/app/page.tsx` | MarketingShell | P0 | Full homepage: audience selector, hero, stats, service selector, growth diagnostic, enterprise band, testimonials, blog, FAQ, CTA |
| `/services` | `src/app/services/page.tsx` | MarketingShell | P0 | Service grid with 13 categories, filter pills, CTA section |
| `/services/[slug]` | `src/app/services/[slug]/page.tsx` | MarketingShell | P0 | Dynamic service detail: hero, deliverables, process, FAQ, pricing tiers, related services |
| `/pricing` | `src/app/pricing/page.tsx` | MarketingShell | P0 | 3-tier comparison (Standard/Growth/Enterprise), monthly/annual toggle, feature matrix, FAQ |
| `/seo` | `src/app/seo/page.tsx` | MarketingShell | P0 | SEO tool landing: feature highlights, demo interface, pricing, CTA |
| `/blog` | `src/app/blog/page.tsx` | MarketingShell | P1 | Article grid, category filters, pagination, newsletter signup |
| `/blog/[slug]` | `src/app/blog/[slug]/page.tsx` | MarketingShell | P1 | Article layout: hero image, TOC, content, related posts, author bio |
| `/google-search-ads` | `src/app/google-search-ads/page.tsx` | MarketingShell | P1 | Service page: hero, benefits, process, case studies, pricing tiers, FAQ |
| `/google-shopping-ads` | `src/app/google-shopping-ads/page.tsx` | MarketingShell | P1 | Same structure as above |
| `/google-my-business` | `src/app/google-my-business/page.tsx` | MarketingShell | P1 | Same structure |
| `/facebook-ads` | `src/app/facebook-ads/page.tsx` | MarketingShell | P1 | Same structure |
| `/instagram-ads` | `src/app/instagram-ads/page.tsx` | MarketingShell | P1 | Same structure |
| `/linkedin-marketing` | `src/app/linkedin-marketing/page.tsx` | MarketingShell | P1 | Same structure |
| `/tiktok-marketing` | `src/app/tiktok-marketing/page.tsx` | MarketingShell | P1 | Same structure |
| `/youtube-ads` | `src/app/youtube-ads/page.tsx` | MarketingShell | P1 | Same structure |
| `/android-marketing` | `src/app/android-marketing/page.tsx` | MarketingShell | P1 | Same structure |
| `/website-design` | `src/app/website-design/page.tsx` | MarketingShell | P1 | Portfolio showcase, process, tiers, FAQ |
| `/website` | `src/app/website/page.tsx` | MarketingShell | P1 | Managed website service page |
| `/marketing-analytics` | `src/app/marketing-analytics/page.tsx` | MarketingShell | P1 | Analytics service page |
| `/talk-to-an-expert` | `src/app/talk-to-an-expert/page.tsx` | MarketingShell | P1 | Contact form, calendar embed, service selector, FAQ |
| `/help` | `src/app/help/page.tsx` | MarketingShell | P2 | Search, category grid, article list, contact CTA |
| `/tools` | `src/app/tools/page.tsx` | MarketingShell | P2 | Free tools grid: SEO audit, keyword planner, etc. |
| `/contact` | `src/app/contact/page.tsx` | MarketingShell | P1 | Contact form, office locations, map, response time |
| `/about` | `src/app/about/page.tsx` | MarketingShell | P2 | Team, values, timeline, mission, careers link |
| `/press` | `src/app/press/page.tsx` | MarketingShell | P2 | Press releases, media kit, logos, contact |
| `/careers` | `src/app/careers/page.tsx` | MarketingShell | P2 | Job listings, culture, benefits, apply form |
| `/sitemap` | `src/app/sitemap/page.tsx` | MarketingShell | P2 | Hierarchical link map of all pages |
| `/login` | `src/app/login/page.tsx` | MarketingShell | P0 | Centered card, email/password, social OAuth, forgot password, register link |
| `/register` | `src/app/register/page.tsx` | MarketingShell | P0 | Multi-step: account info → profile → verification → welcome |
| `/terms` | `src/app/terms/page.tsx` | MarketingShell | P2 | Legal prose, anchored navigation, last updated |
| `/privacy` | `src/app/privacy/page.tsx` | MarketingShell | P2 | Privacy policy, cookie details, GDPR rights |
| `/legal` | `src/app/legal/page.tsx` | MarketingShell | P2 | Legal hub linking to all policies |
| `/cookie-settings` | `src/app/cookie-settings/page.tsx` | MarketingShell | P2 | Cookie categories, toggle preferences, save |

### 1.1 Dynamic Route Parameters

| Parameter | Values | Source |
|-----------|--------|--------|
| `[slug]` (services) | `google-search-ads`, `google-shopping-ads`, `google-my-business`, `facebook-ads`, `instagram-ads`, `linkedin-marketing`, `tiktok-marketing`, `youtube-ads`, `android-marketing`, `website-design`, `website`, `marketing-analytics`, `seo` | `SERVICES` array in `src/data/services.ts` |
| `[slug]` (blog) | From `BLOG_POSTS` in `src/data/site.ts` | CMS/Database |

### 1.2 Shared Marketing Components

| Component | Used In | Reference |
|-----------|---------|-----------|
| `Navbar` | All marketing pages | `Navbar.tsx` |
| `Footer` | All marketing pages | `Footer.tsx` |
| `ServiceDetailView` | `/`, `/services/[slug]` | `ServiceDetailView.tsx` |
| `ServiceIcon` | `/services`, `/services/[slug]` | `ServiceIcon.tsx` |
| `PageHeader` | All marketing pages | Custom per page |

---

## 2. Customer Dashboard Routes (Portal)

| Route | Reference File | Layout | Priority | Notes |
|-------|----------------|--------|----------|-------|
| `/dashboard` | `src/app/page.tsx` (redirects to `/dashboard`) + live `http://127.0.0.1:3002/dashboard` | PortalShell | P0 | Overview: welcome, quick actions (6 cards), SEO shortcuts, recent orders table, service discovery, AI visibility article |
| `/dashboard/account` | New — extend design | PortalShell | P0 | Profile form, avatar upload, email/password, 2FA, preferences, linked accounts |
| `/dashboard/orders` | New — extend design | PortalShell | P0 | Order table: reference, service, status, date, amount, actions (view, pay, cancel) |
| `/dashboard/orders/[id]` | New — extend design | PortalShell | P0 | Order detail: timeline, requirements, conversation, invoices, status history |
| `/dashboard/services` | New — extend design | PortalShell | P0 | Active services grid: status, renewal date, upgrade/downgrade, cancel, manage |
| `/dashboard/services/[id]` | New — extend design | PortalShell | P1 | Service detail: configuration, usage, billing, support, transfer |
| `/dashboard/invoices` | New — extend design | PortalShell | P0 | Invoice table: number, status, date, due, amount, actions (view PDF, pay) |
| `/dashboard/invoices/[id]` | New — extend design | PortalShell | P0 | Invoice detail: line items, PDF download, payment history, formalization |
| `/dashboard/transactions` | `src/app/wallet/page.tsx` + live | PortalShell | P0 | Wallet balance, transaction history (credits/debits), filter, export |
| `/dashboard/wallet` | `src/app/wallet/page.tsx` + live | PortalShell | P0 | Balance card, add funds (gateways), transaction ledger, auto-topup |
| `/dashboard/topup` | `src/app/topup/page.tsx` + live | PortalShell | P1 | Gateway selection, amount, checkout flow |
| `/dashboard/subscriptions` | New — extend design | PortalShell | P1 | Subscription list: plan, cycle, next renewal, payment method, cancel |
| `/dashboard/domains` | New — extend design | PortalShell | P1 | Domain cards: name, expiry, status, nameservers, actions (renew, DNS, transfer) |
| `/dashboard/domains/[id]` | New — extend design | PortalShell | P1 | Domain detail: DNS records, contacts, auth code, history |
| `/dashboard/hosting` | New — extend design | PortalShell | P1 | Hosting cards: plan, server, domain, resources, WordPress manager |
| `/dashboard/hosting/[id]` | New — extend design | PortalShell | P1 | Hosting detail: resource usage, backups, SSL, WP installations |
| `/dashboard/seo` | New — extend design | PortalShell | P1 | Project list, keyword research, rank tracking, site audit, prompt tracking |
| `/dashboard/seo/projects/[id]` | New — extend design | PortalShell | P1 | SEO project dashboard: overview, keywords, ranks, audits, prompts |
| `/dashboard/smm` | `src/app/smm/page.tsx` + live | PortalShell | P1 | Service browser, order history, balance, new order flow |
| `/dashboard/smm/services` | `src/app/smm/services/page.tsx` | PortalShell | P1 | SMM service catalog with categories, search, filters |
| `/dashboard/smm/orders` | `src/app/smm/orders/page.tsx` | PortalShell | P1 | SMM order table: service, link, qty, status, charge, timeline |
| `/dashboard/smm/new-order` | `src/app/smm/new-order/page.tsx` | PortalShell | P1 | Multi-step: select service → enter link → qty → confirm |
| `/dashboard/support` | `src/app/support/page.tsx` | PortalShell | P0 | Ticket list, filter tabs, create ticket form |
| `/dashboard/support/new` | `src/app/support/new/page.tsx` | PortalShell | P0 | Create ticket: subject, message, attachments, department |
| `/dashboard/support/[id]` | New — extend design | PortalShell | P0 | Ticket conversation: messages, attachments, status, reply form |
| `/dashboard/notifications` | New — extend design | PortalShell | P1 | Notification center: list, filter, mark read, preferences |
| `/dashboard/settings` | `src/app/settings/page.tsx` | PortalShell | P0 | Profile, security (2FA, sessions), notifications, preferences, billing |
| `/dashboard/team` | `src/app/team/page.tsx` | PortalShell | P1 | Sub-accounts: invite, roles, permissions, activity |
| `/dashboard/referrals` | New — extend design | PortalShell | P2 | Affiliate dashboard: link, clicks, conversions, commissions, payouts |

### 2.1 Portal Navigation Structure (from `DashboardContext`)

```
Dashboard (Overview)
├── Services
│   ├── All Services
│   ├── My Services
│   └── Subscriptions
├── Growth
│   ├── SEO Suite
│   ├── SMM Panel
│   └── AI Visibility
├── Billing
│   ├── Orders
│   ├── Invoices
│   ├── Wallet
│   └── Transactions
├── Infrastructure
│   ├── Domains
│   ├── Hosting
│   └── WordPress
├── Support
│   ├── Tickets
│   └── Knowledge Base
├── Team
│   ├── Members
│   └── Invitations
└── Settings
    ├── Profile
    ├── Security
    ├── Notifications
    ├── Billing
    └── Preferences
```

---

## 3. Administration Panel Routes (Admin)

| Route | Reference File | Layout | Priority | Notes |
|-------|----------------|--------|----------|-------|
| `/admin` | Live `http://127.0.0.1:3001/admin` + screenshots | AdminShell | P0 | Overview: metrics (8 cards), Where to Focus (4 alerts), Recent Orders table, Recent SMM Orders, Provider Health, Admin Shortcuts (9 cards) |
| `/admin/analytics` | Screenshots | AdminShell | P1 | Revenue charts, MRR/ARR, growth, churn, retention, cohorts, acquisition, conversion |
| `/admin/incidents` | Screenshots | AdminShell | P1 | Incident timeline: app, providers, payments, email, queue, hosting, domains |
| `/admin/reports` | 14 report screenshots | AdminShell | P1 | Report center: 14 report types, date filters, custom filters, CSV/PDF export, scheduled |
| `/admin/clients` | Screenshots | AdminShell | P0 | Universal registry: all contacts, search, filters, 360 drawer, timeline, merge |
| `/admin/clients/[id]` | Screenshots | AdminShell | P0 | Client 360: profile, activity, orders, services, invoices, tickets, notes, tags |
| `/admin/users` | `src/app/admin/users/page.tsx` | AdminShell | P0 | Registered users table: name, email, role, status, last login, actions |
| `/admin/users/[id]` | New — extend design | AdminShell | P0 | User detail: profile, orders, services, invoices, tickets, impersonate |
| `/admin/leads` | Screenshots | AdminShell | P0 | Kanban board: stages (New→Converted), scoring, assignment, activities |
| `/admin/leads/[id]` | Screenshots | AdminShell | P0 | Lead detail: timeline, notes, conversion, create order |
| `/admin/affiliates` | `src/app/admin/affiliates/page.tsx` | AdminShell | P1 | Affiliate table: code, status, commissions, payouts, referrals |
| `/admin/affiliates/[id]` | New | AdminShell | P1 | Affiliate detail: performance, payouts, referred customers |
| `/admin/resellers` | New — extend design | AdminShell | P1 | Reseller table: wholesale tier, customers, orders, commissions |
| `/admin/kyc` | Screenshots | AdminShell | P1 | KYC queue: documents, review, approve/reject, notes, audit |
| `/admin/gdpr` | Screenshots | AdminShell | P1 | GDPR requests: export/delete queue, status, processing |
| `/admin/orders` | Screenshots (7 states) | AdminShell | P0 | Order tables with tabs: All, Pending, In Progress, Awaiting Brief, In Review, Completed, Cancelled |
| `/admin/orders/new` | Screenshots | AdminShell | P0 | Create order: customer, products, options, addons, discounts, invoice, fulfillment |
| `/admin/orders/[id]` | Screenshots (3 tabs) | AdminShell | P0 | Order detail: Overview, Requirements, Conversation, Cancellation/Refund |
| `/admin/orders/abandoned` | Screenshots | AdminShell | P1 | Abandoned checkouts: recovery campaigns, reminders, conversion tracking |
| `/admin/fulfillment` | Screenshots | AdminShell | P1 | Fulfillment queue: priority, deps, assignment, SLA, logs, retry |
| `/admin/services` | New — extend design | AdminShell | P0 | Active services: activation, suspension, upgrade, transfer, renewal |
| `/admin/services/transfers` | New | AdminShell | P1 | Service transfer requests: approve, reject, execute |
| `/admin/services/upgrades` | New | AdminShell | P1 | Upgrade/downgrade requests: proration, approval, invoice |
| `/admin/products` | Screenshots (5 states) | AdminShell | P0 | Product catalog: grid/table, create/edit, status, visibility, sorting |
| `/admin/products/new` | Screenshots | AdminShell | P0 | Create product: details, packages, addons, requirements, images, SEO |
| `/admin/products/[id]` | Screenshots | AdminShell | P0 | Edit product: same as create + history |
| `/admin/categories` | `src/app/admin/categories/page.tsx` | AdminShell | P0 | Hierarchical categories: tree view, create/edit, ordering, visibility |
| `/admin/addons` | New | AdminShell | P0 | Product addons: one-time/recurring, assignment, pricing |
| `/admin/requirements` | Screenshots | AdminShell | P0 | Requirement templates: field types, validation, conditional, assignment |
| `/admin/billing/invoices` | Screenshots | AdminShell | P0 | Invoice listing: all statuses, PDF, print, payment allocation |
| `/admin/billing/invoices/new` | `src/app/admin/invoices/new/page.tsx` | AdminShell | P0 | Create invoice: customer, lines, qty, price, discount, tax, due, recurring |
| `/admin/billing/invoices/[id]` | New | AdminShell | P0 | Invoice detail: items, payments, refunds, formalization, PDF |
| `/admin/billing/subscriptions` | New | AdminShell | P1 | Subscription management: schedules, dunning, retries, plan changes |
| `/admin/billing/cash` | Screenshots | AdminShell | P1 | Cash & Vault ledger: income/expense/transfer, reconciliation, reserves |
| `/admin/billing/coupons` | Screenshots | AdminShell | P1 | Coupons: percent/fixed, restrictions, limits, expiry, stacking |
| `/admin/payments/transactions` | Screenshots | AdminShell | P0 | Payment transactions: gateway, status, fees, settlement, refunds |
| `/admin/payments/gateways` | New | AdminShell | P0 | Gateway config: credentials, test/live, webhook, commission, limits |
| `/admin/payments/links` | Screenshots | AdminShell | P1 | Payment links: create, manage, track, expire |
| `/admin/payments/checkout` | `src/app/admin/checkout/page.tsx` | AdminShell | P1 | Checkout config: gateway binding, fields, redirects |
| `/admin/domains` | New | AdminShell | P1 | Domain management: pricing, registrars, sync, bulk actions |
| `/admin/domains/pricing` | New | AdminShell | P1 | TLD pricing: reg/transfer/renewal, periods, currency, promos |
| `/admin/domains/registrars` | New | AdminShell | P1 | Registrar adapters: config, capabilities, health, sync |
| `/admin/hosting` | New | AdminShell | P1 | Hosting servers: config, capacity, resource usage, health |
| `/admin/hosting/servers` | New | AdminShell | P1 | Server list: add/edit, UAPI tokens, default assignment |
| `/admin/hosting/wordpress` | New | AdminShell | P1 | WP installations: provisioning, status, logs, retry |
| `/admin/seo/api` | Screenshots | AdminShell | P0 | SEO provider config: credentials, priority, budget, health, test |
| `/admin/seo/projects` | New | AdminShell | P1 | SEO projects oversight: all customer projects, status |
| `/admin/support/tickets` | `src/app/admin/support/tickets/page.tsx` | AdminShell | P0 | Ticket table: filters, assignment, SLA, bulk actions |
| `/admin/support/tickets/[id]` | New | AdminShell | P0 | Ticket detail: conversation, internal notes, history, actions |
| `/admin/support/inbox` | `src/app/admin/support/inbox/page.tsx` | AdminShell | P1 | Unified inbox: chat, email, WhatsApp, assignment, replies |
| `/admin/support/replies` | `src/app/admin/support/replies/page.tsx` | AdminShell | P1 | Predefined replies: create, edit, categories, variables |
| `/admin/support/bulk-notifications` | `src/app/admin/support/bulk-notifications/page.tsx` | AdminShell | P1 | Mass mail: segments, consent, schedule, queue, stats |
| `/admin/integrations` | Screenshots | AdminShell | P0 | Integration Hub: all categories, provider cards, test, enable/disable |
| `/admin/integrations/[id]` | `src/app/admin/integrations/[id]/page.tsx` | AdminShell | P0 | Provider detail: config, credentials, health, logs, rotation |
| `/admin/settings` | 12 settings screenshots | AdminShell | P0 | 11 config engines + general: tabbed, forms, validation |
| `/admin/settings/branding` | Screenshot | AdminShell | P0 | Identity, logo, favicon, contact, footer |
| `/admin/settings/localization` | Screenshot | AdminShell | P0 | Currencies, exchange rates, timezone, formats, languages |
| `/admin/settings/auth` | Screenshot | AdminShell | P0 | Registration, login, password, SSO, 2FA, sessions |
| `/admin/settings/billing` | Screenshot | AdminShell | P0 | VAT/GST, tax rates, regions, deposit limits, fees |
| `/admin/settings/invoicing` | Screenshot | AdminShell | P0 | Numbering, terms, due dates, reminders, dunning |
| `/admin/settings/support` | Screenshot | AdminShell | P0 | Departments, hours, SLA, priorities, escalations |
| `/admin/settings/seo` | Screenshot | AdminShell | P0 | Metadata, OG, robots, sitemap, canonical, schema |
| `/admin/settings/notifications` | Screenshot | AdminShell | P0 | SMTP, admin alerts, customer alerts, webhooks, retries |
| `/admin/settings/security` | Screenshot | AdminShell | P0 | Rate limits, CAPTCHA, IP blacklist, sessions, headers |
| `/admin/settings/compliance` | Screenshot | AdminShell | P0 | Cookie consent, privacy, export, erasure, retention |
| `/admin/settings/developer` | Screenshot | AdminShell | P0 | API keys, access policies, maintenance, webhooks, rate limits |
| `/admin/automation` | Screenshots | AdminShell | P1 | Cron & Queue manager: jobs, manual run, pause, monitor, retries |
| `/admin/maintenance/backups` | Screenshots | AdminShell | P1 | Backup list: create, restore, verify, retention, logs |
| `/admin/maintenance/updates` | `src/app/admin/updates/page.tsx` | AdminShell | P1 | OTA updates: check, preview, install, rollback, logs |
| `/admin/team` | Screenshots | AdminShell | P1 | Staff: accounts, departments, roles, 2FA, assignment |
| `/admin/team/roles` | Screenshots | AdminShell | P1 | RBAC matrix: modules, actions, custom roles |
| `/admin/team/hiring` | Screenshots | AdminShell | P1 | Job openings, applications, stages, requisitions |
| `/admin/ai` | `src/app/admin/ai/page.tsx` | AdminShell | P1 | AI Copilot config: provider, model, temp, tools, access |
| `/admin/audit-logs` | `src/app/admin/audit-logs/page.tsx` | AdminShell | P1 | Centralized audit trail: filters, export, retention |

### 3.1 Admin Navigation Groups (from `AdminShell.tsx`)

| Group | Routes | Count |
|-------|--------|-------|
| **Operate** | Overview, Products, Orders, Services, SMM | 7 |
| **Commerce** | Invoices, Cash & Vault, Transactions | 3 |
| **Growth** | SEO Providers, Reports, Workspace Manager | 3 |
| **Clients** | Customers, KYC/GDPR, Support | 3 |
| **Platform** | Integrations, Settings | 2 |
| **Maintenance** | Automation, Backups & Updates | 2 |
| **Total** | | **20** |

---

## 4. API Routes (Backend Endpoints)

| Route | Purpose | Auth | Reference |
|-------|---------|------|-----------|
| `/api/auth/login` | Email/password login | Public | `src/app/api/auth/login/route.ts` |
| `/api/auth/register` | User registration | Public | `src/app/api/auth/register/route.ts` |
| `/api/auth/logout` | Session destruction | User | `src/app/api/auth/logout/route.ts` |
| `/api/auth/me` | Current user session | User | `src/app/api/auth/me/route.ts` |
| `/api/auth/oauth/[provider]` | OAuth initiation | Public | `src/app/api/auth/oauth/[provider]/route.ts` |
| `/api/auth/oauth/[provider]/callback` | OAuth callback | Public | `src/app/api/api/auth/oauth/[provider]/callback/route.ts` |
| `/api/auth/2fa` | 2FA setup/verify | User | `src/app/api/auth/2fa/route.ts` |
| `/api/users` | User management | Admin | `src/app/api/user/...` |
| `/api/orders` | Order CRUD | User/Admin | `src/app/api/orders/route.ts` |
| `/api/orders/[id]` | Order detail | User/Admin | `src/app/api/orders/[id]/route.ts` |
| `/api/orders/[id]/requirements` | Order requirements | User/Admin | `src/app/api/orders/[id]/requirements/route.ts` |
| `/api/orders/[id]/conversations` | Order messages | User/Admin | `src/app/api/orders/[id]/conversations/route.ts` |
| `/api/services` | Service catalog | User/Admin | `src/app/api/services/route.ts` |
| `/api/payments/gateways` | Gateway config | Admin | `src/app/api/payments/gateways/route.ts` |
| `/api/payments/checkout` | Initiate payment | User | `src/app/api/payments/checkout/route.ts` |
| `/api/payments/webhook/[gateway]` | Payment webhooks | Public (verified) | `src/app/api/payments/webhook/[gateway]/route.ts` |
| `/api/seo/research` | Keyword research | User | `src/app/api/seo/research/route.ts` |
| `/api/seo/audit` | Site audit | User | `src/app/api/seo/audit/route.ts` |
| `/api/seo/projects` | SEO projects | User | `src/app/api/seo/projects/route.ts` |
| `/api/seo/prompts` | Prompt tracking | User | `src/app/api/seo/prompts/route.ts` |
| `/api/seo/mcp/[projectId]` | MCP endpoint | User | `src/app/api/seo/mcp/[projectId]/route.ts` |
| `/api/smm/services` | SMM service sync | Admin/User | `src/app/api/smm/services/route.ts` |
| `/api/smm/providers` | SMM provider config | Admin | `src/app/api/smm/providers/route.ts` |
| `/api/smm/orders` | SMM orders | User | `src/app/api/smm/orders/route.ts` |
| `/api/crm/tickets` | Support tickets | User/Admin | `src/app/api/crm/tickets/route.ts` |
| `/api/crm/leads` | Lead management | Admin | `src/app/api/crm/leads/route.ts` |
| `/api/crm/kyc` | KYC verification | Admin | `src/app/api/crm/kyc/route.ts` |
| `/api/crm/gdpr` | GDPR requests | User/Admin | `src/app/api/crm/gdpr/route.ts` |
| `/api/affiliates` | Affiliate program | Admin/User | `src/app/api/affiliates/route.ts` |
| `/api/copilotkit` | AI assistant | User/Admin | `src/app/api/copilotkit/route.ts` |
| `/api/cron/tick` | Cron job trigger | Secret | `src/app/api/cron/tick/route.ts` |
| `/api/install/check` | Installer requirements | Public | `src/app/api/install/check/route.ts` |
| `/api/install/database` | DB setup | Public | `src/app/api/install/database/route.ts` |
| `/api/install/admin` | Admin creation | Public | `src/app/api/install/admin/route.ts` |
| `/api/install/finalize` | Complete install | Public | `src/app/api/install/finalize/route.ts` |
| `/api/admin/updates/*` | Update management | Super Admin | `src/app/api/admin/updates/...` |
| `/api/health/*` | Health checks | Public | `src/app/api/health/...` |

---

## 5. Cross-Reference Mapping Summary

### 5.1 Pages by Design Reference

| Reference | Page Count | Unique Routes |
|-----------|------------|---------------|
| Public Frontend | 30 | 30 |
| Admin Dashboard | 35+ | 35+ |
| User Dashboard | 15+ | 15+ |
| **Total** | **~80** | **~80** |

### 5.2 Shared Components Across References

| Component | Public | Admin | Portal |
|-----------|--------|-------|--------|
| Button | ✅ | ✅ | ✅ |
| Input | ✅ | ✅ | ✅ |
| Card | ✅ | ✅ | ✅ |
| Badge | ✅ | ✅ | ✅ |
| Table | — | ✅ | ✅ |
| Modal | ✅ | ✅ | ✅ |
| Dropdown | ✅ | ✅ | ✅ |
| Tabs | ✅ | ✅ | ✅ |
| Sidebar | — | ✅ | ✅ |
| Topbar | — | ✅ | ✅ |
| Command Palette | — | ✅ | — |
| Loon AI | — | ✅ | — |

### 5.3 New Pages Not in References (Require Design Extension)

| Page | Interface | Design Approach |
|------|-----------|-----------------|
| `/dashboard/subscriptions` | Portal | Extend service card pattern |
| `/dashboard/domains` | Portal | New card grid, extend billing patterns |
| `/dashboard/hosting` | Portal | New card grid, extend service patterns |
| `/dashboard/seo` | Portal | Extend admin SEO patterns for customer view |
| `/dashboard/smm/*` | Portal | Extend admin SMM patterns for customer view |
| `/dashboard/notifications` | Portal | New list pattern |
| `/dashboard/referrals` | Portal | New affiliate patterns |
| `/admin/analytics` | Admin | Extend report card patterns |
| `/admin/incidents` | Admin | New timeline pattern |
| `/admin/fulfillment` | Admin | Extend order queue patterns |
| `/admin/services/*` | Admin | Extend order/service patterns |
| `/admin/domains/*` | Admin | New domain management patterns |
| `/admin/hosting/*` | Admin | New hosting management patterns |
| `/admin/seo/projects` | Admin | Extend SEO provider patterns |
| `/admin/support/inbox` | Admin | Extend ticket patterns |
| `/admin/team/*` | Admin | Extend user management patterns |
| `/admin/ai` | Admin | New AI config patterns |

---

## 6. Implementation Sequence

### Sprint 1: Public Frontend Core (Week 1-2)
1. `/` (Homepage) — Full implementation
2. `/services` + `/services/[slug]` — Service catalog
3. `/pricing` — Pricing comparison
4. `/login` + `/register` — Auth pages
5. Shared: `Navbar`, `Footer`, `ServiceDetailView`, `MarketingShell`

### Sprint 2: Public Frontend Verticals (Week 2-3)
6. 13 service vertical pages (google-search-ads, etc.)
7. `/seo`, `/blog`, `/blog/[slug]`
8. `/talk-to-an-expert`, `/contact`, `/help`, `/tools`
9. Legal pages (terms, privacy, legal, cookie-settings)
10. `/about`, `/press`, `/careers`, `/sitemap`

### Sprint 3: Admin Dashboard Core (Week 3-4)
11. `/admin` (Overview) — Full implementation
12. `AdminShell` — Sidebar, Topbar, Command Palette, Loon
13. `/admin/products` + create/edit — Product catalog
14. `/admin/orders` (7 states) + detail — Order management
15. `/admin/billing/invoices` + create — Invoicing
16. `/admin/clients` + 360 — Customer management
17. `/admin/integrations` — Integration Hub

### Sprint 4: Admin Dashboard Advanced (Week 4-5)
18. `/admin/settings` (11 engines) — Platform settings
19. `/admin/reports` (14 types) — Report center
20. `/admin/analytics` — Analytics dashboard
21. `/admin/support/*` — Support system
22. `/admin/smm/*` — SMM management
23. `/admin/seo/api` — SEO providers
24. `/admin/automation` + `/admin/maintenance/*` — Operations
25. `/admin/team` + roles — Staff management
26. `/admin/ai` — AI config
27. `/admin/audit-logs` — Audit trail

### Sprint 5: Customer Dashboard (Week 5-6)
28. `PortalShell` — Sidebar, Topbar, Mobile drawer
29. `/dashboard` (Overview) — Full implementation
30. `/dashboard/account` — Profile & security
31. `/dashboard/orders` + detail — Order history
31. `/dashboard/services` — Active services
32. `/dashboard/invoices` + detail — Billing
33. `/dashboard/wallet` + `/dashboard/topup` — Wallet
34. `/dashboard/support` + new ticket — Support
35. `/dashboard/seo` — SEO suite (customer view)
36. `/dashboard/smm` — SMM panel (customer view)
37. `/dashboard/domains` — Domain management
38. `/dashboard/hosting` — Hosting management
39. `/dashboard/settings` — Preferences
40. `/dashboard/team` — Sub-accounts
41. `/dashboard/notifications` — Notification center
42. `/dashboard/referrals` — Affiliate dashboard

---

## 7. Route Configuration (Next.js App Router)

```typescript
// src/app/(marketing)/layout.tsx
export default function MarketingLayout({ children }: { children: React.ReactNode }) {
  return <MarketingShell>{children}</MarketingShell>;
}

// src/app/(portal)/layout.tsx
export default function PortalLayout({ children }: { children: React.ReactNode }) {
  return <PortalShell>{children}</PortalShell>;
}

// src/app/(admin)/layout.tsx
export default function AdminLayout({ children }: { children: React.ReactNode }) {
  return <AdminShell>{children}</AdminShell>;
}

// src/app/(api)/layout.tsx (minimal, no shell)
export default function ApiLayout({ children }: { children: React.ReactNode }) {
  return children;
}
```

---

*Page mapping completed: 2026-12-01*
*All ~80 routes mapped to design references with implementation priority*
*Ready for Phase 3 implementation*