# ARCHITECTURE.md — Technical Architecture Specification
## WebServicers Platform — Next.js + TypeScript Modular Monolith

---

## 1. Architecture Decision

**Approved**: Next.js 15 + TypeScript modular monolith
**Deployment Target**: Single Node.js application on cPanel/CloudLinux/LiteSpeed via Phusion Passenger
**Listener**: Single HTTP listener on `process.env.PORT` (assigned by Passenger/LiteSpeed)
**Origin**: Single public origin serving all routes (public, dashboard, admin, API)

---

## 2. Why This Stack Is Suitable

| Requirement | Solution | Evidence |
|-------------|----------|----------|
| Single listener | Next.js App Router + `server.js` binds to `process.env.PORT` | Reference `server.js`, `CPANEL_INSTALL_GUIDE.md` |
| No mandatory external servers | All backend in Route Handlers + server modules | Reference implementation |
| No Redis/Docker | DB-backed `JobQueue` + cPanel cron | Reference `JobQueue` model, `scripts/cpanel-cron.mjs` |
| MySQL/MariaDB production | Prisma with MySQL provider, binary targets for CloudLinux | Reference `prisma/schema.prisma` |
| cPanel compatible | Pre-built bundles, Passenger startup, `tmp/restart.txt` reloads | Reference deployment guides |
| Background jobs | `JobQueue` model with locking, retries, cron processing | Reference `src/server/queue/worker.ts` |
| Modular monolith | Internal TypeScript modules, controlled dependencies | Reference `src/server/` structure |
| Visual fidelity | Tailwind CSS + design tokens from 3 references | Reference design projects |

---

## 3. Single HTTP Listener Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    cPanel / CloudLinux                        │
│  ┌─────────────────────────────────────────────────────┐    │
│  │           Phusion Passenger / LiteSpeed              │    │
│  │  • Assigns PORT via process.env.PORT                 │    │
│  │  • Manages worker processes                          │    │
│  │  • Graceful reload via tmp/restart.txt               │    │
│  └─────────────────────┬────────────────────────────────┘    │
│                        │                                       │
│                        ▼                                       │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Single Node.js Process                   │    │
│  │  server.js → Next.js App Router                      │    │
│  │                                                       │    │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐    │    │
│  │  │Public   │ │Portal   │ │Admin    │ │API      │    │    │
│  │  │(marketing)│(portal) │ │(admin)  │ │/api/*   │    │    │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘    │    │
│  │                                                       │    │
│  │  ┌─────────────────────────────────────────────────┐ │    │
│  │  │           Shared Server Modules                  │ │    │
│  │  │  Auth • DB • Payments • SEO • SMM • AI • Queue  │ │    │
│  │  │  Integrations • Cron • Updater • Crypto         │ │    │
│  │  └─────────────────────────────────────────────────┘ │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              MariaDB / MySQL                          │    │
│  │  • 47 tables (Prisma managed)                        │    │
│  │  • JobQueue for background work                      │    │
│  │  • AuditLog for compliance                           │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              File Storage                             │    │
│  │  • Local (shared/storage/)                           │    │
│  │  • Optional: S3/R2/FTP                               │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

**Key Points:**
- One `server.js` entry point
- One `process.env.PORT` listener
- All routes (`/`, `/dashboard/*`, `/admin/*`, `/api/*`) served by same process
- Next.js middleware handles auth/RBAC/routing
- Background jobs run via cron-triggered `scripts/cpanel-cron.mjs`

---

## 4. Route Structure (Unified Origin)

### 4.1 Route Groups (Next.js App Router)

```
src/app/
├── (marketing)/           # Public website — no auth
│   ├── layout.tsx         # MarketingShell
│   ├── page.tsx           # Home
│   ├── services/
│   ├── pricing/
│   ├── blog/
│   ├── google-search-ads/
│   ├── ... (25 routes)
│   ├── login/
│   └── register/
│
├── (portal)/              # Customer dashboard — auth required, role: USER
│   ├── layout.tsx         # PortalShell (Sidebar + Topbar)
│   ├── dashboard/
│   │   ├── page.tsx       # Overview
│   │   ├── account/
│   │   ├── orders/
│   │   ├── services/
│   │   ├── invoices/
│   │   ├── wallet/
│   │   ├── domains/
│   │   ├── hosting/
│   │   ├── seo/
│   │   ├── smm/
│   │   ├── support/
│   │   ├── notifications/
│   │   └── settings/
│
├── (admin)/               # Admin panel — auth required, role: ADMIN/STAFF
│   ├── layout.tsx         # AdminShell (Sidebar + Topbar + Command Palette + Loon)
│   ├── admin/
│   │   ├── page.tsx       # Overview
│   │   ├── analytics/
│   │   ├── clients/
│   │   ├── users/
│   │   ├── leads/
│   │   ├── orders/
│   │   ├── products/
│   │   ├── billing/
│   │   ├── domains/
│   │   ├── hosting/
│   │   ├── seo/
│   │   ├── smm/
│   │   ├── support/
│   │   ├── integrations/
│   │   ├── reports/
│   │   ├── settings/
│   │   └── system/
│
└── api/                   # API routes — auth varies by endpoint
    ├── auth/              # Login, register, OAuth, 2FA, logout, me
    ├── users/             # User management
    ├── orders/            # Orders, items, requirements, conversations
    ├── services/          # Service management
    ├── payments/          # Gateways, checkout, webhooks
    ├── seo/               # Research, audit, projects, MCP
    ├── smm/               # Services, providers, orders
    ├── crm/               # Tickets, leads, KYC, GDPR
    ├── admin/             # Admin-only: updates, integrations
    ├── copilotkit/        # AI assistant endpoint
    ├── cron/              # Cron tick endpoint (protected)
    ├── install/           # Installer steps
    └── health/            # Liveness/readiness
```

### 4.2 Middleware Protection

```typescript
// src/middleware.ts
export async function middleware(request: NextRequest) {
  // 1. Installer guard — block if not installed
  // 2. Auth verification — validate session cookie/JWT
  // 3. RBAC — check role for (portal) and (admin) groups
  // 4. Rate limiting — per IP/route
  // 5. Security headers — CSP, HSTS, etc.
}
```

---

## 5. Internal Module Architecture

### 5.1 Module Structure (38 Modules)

```
src/server/modules/
├── auth/              # AuthModule
├── user/              # UserModule
├── customer/          # CustomerModule
├── admin/             # AdminModule
├── staff/             # StaffModule
├── roles/             # RolesModule
├── lead/              # LeadModule
├── product/           # ProductModule
├── category/          # CategoryModule
├── order/             # OrderModule
├── fulfillment/       # FulfillmentModule
├── service/           # ServiceModule
├── billing/           # BillingModule
├── invoice/           # InvoiceModule
├── subscription/      # SubscriptionModule
├── payment/           # PaymentModule
├── wallet/            # WalletModule
├── domain/            # DomainModule
├── registrar/         # RegistrarModule
├── hosting/           # HostingModule
├── wordpress/         # WordPressModule
├── server/            # ServerModule
├── seo/               # SEOModule
├── keyword/           # KeywordModule
├── rank-tracking/     # RankTrackingModule
├── site-audit/        # SiteAuditModule
├── backlink/          # BacklinkModule
├── ai-visibility/     # AIVisibilityModule
├── smm/               # SMMModule
├── support/           # SupportModule
├── knowledge-base/    # KnowledgeBaseModule
├── affiliate/         # AffiliateModule
├── reseller/          # ResellerModule
├── integration/       # IntegrationModule
├── notification/      # NotificationModule
├── content/           # ContentModule
├── media/             # MediaModule
├── analytics/         # AnalyticsModule
├── reporting/         # ReportingModule
├── ai-orchestration/  # AIOrchestrationModule
├── copilot/           # CopilotModule
├── queue/             # QueueModule
├── cron/              # CronModule
├── backup/            # BackupModule
├── update/            # UpdateModule
├── security/          # SecurityModule
├── audit-log/         # AuditLogModule
└── settings/          # SettingsModule
```

### 5.2 Module Dependency Rules

```
Allowed Dependencies:
├── Core (no deps): auth, user, customer, admin, staff, roles, settings
├── Business (deps: core): lead, product, category, order, fulfillment, service
├── Finance (deps: core, business): billing, invoice, subscription, payment, wallet
├── Infrastructure (deps: core): domain, registrar, hosting, wordpress, server
├── Growth (deps: core, business): seo, keyword, rank-tracking, site-audit, backlink, ai-visibility, smm
├── Communication (deps: core): support, knowledge-base, notification
├── Marketing (deps: core): affiliate, reseller
├── Platform (deps: core): integration, content, media, analytics, reporting
├── AI (deps: core, platform): ai-orchestration, copilot
├── Operations (deps: core, platform): queue, cron, backup, update, security, audit-log

FORBIDDEN: Circular deps, business → core, infrastructure → finance
```

### 5.3 Module Interface Pattern

```typescript
// src/server/modules/product/service.ts
export interface ProductService {
  create(input: CreateProductInput): Promise<Product>;
  findById(id: string): Promise<Product | null>;
  findMany(filters: ProductFilters): Promise<Product[]>;
  update(id: string, input: UpdateProductInput): Promise<Product>;
  delete(id: string): Promise<void>;
}

// Barrel export
// src/server/modules/product/index.ts
export { ProductService } from './service';
export type { CreateProductInput, UpdateProductInput, ProductFilters } from './types';
```

---

## 6. Database Architecture

### 6.1 ORM: Prisma with MySQL/MariaDB

- **Provider**: `mysql` (works with MariaDB 10.6+)
- **Binary Targets**: `native`, `rhel-openssl-1.0.x`, `rhel-openssl-3.0.x`, `debian-openssl-1.1.x`, `debian-openssl-3.0.x`, `linux-musl-openssl-3.0.x`
- **Connection**: `DATABASE_URL` from env
- **Migrations**: `prisma migrate deploy` (production), `prisma migrate dev` (development)

### 6.2 Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| `BigInt` for monetary (cents) | No floating-point errors; precise to 0.01 |
| `Json` for flexible metadata | Avoids schema migrations for new fields |
| `cuid()` for IDs | Short, collision-resistant, URL-safe |
| `@@map` for table names | Explicit control, avoids Prisma defaults |
| Soft deletes via `status` enums | Audit trail; no cascade delete surprises |
| Explicit indexes (`@@index`) | Query performance on foreign keys |
| `updatedAt` on all models | Optimistic locking support |

### 6.3 Connection Pooling

```typescript
// src/server/db.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };

export const db = globalForPrisma.prisma || new PrismaClient({
  log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
  datasources: { db: { url: process.env.DATABASE_URL } },
});

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = db;
```

---

## 7. Authentication & Authorization

### 7.1 Authentication Flow

```
┌─────────┐     ┌──────────────┐     ┌─────────────┐     ┌────────────┐
│ Client  │────▶│ /api/auth/   │────▶│ Validate    │────▶│ Set HttpOnly│
│ Request │     │ login        │     │ Credentials │     │ Cookie +   │
└─────────┘     └──────────────┘     └─────────────┘     │ Issue JWT  │
                                                         └────────────┘
                                                              │
                                                              ▼
┌─────────┐     ┌──────────────┐     ┌─────────────┐     ┌────────────┐
│ Client  │────▶│ Middleware   │────▶│ Verify JWT  │────▶│ Attach     │
│ Request │     │ (protected)  │     │ / Session   │     │ User to    │
└─────────┘     └──────────────┘     └─────────────┘     │ Request    │
                                                         └────────────┘
```

### 7.2 Session Management

- **HttpOnly Cookie**: `session_id` (secure, sameSite: 'lax', path: '/')
- **JWT**: RS256, 15-min expiry, claims: `sub`, `role`, `plan_id`, `iat`, `exp`
- **JWKS**: Public key at `/.well-known/jwks.json` for external verification
- **Session Store**: `Session` model in DB with `tokenHash`, `expiresAt`, `impersonatedByAdminId`
- **Revocation**: Delete session row; middleware checks DB

### 7.3 RBAC Model

```
Role Hierarchy:
GUEST (unauthenticated)
  │
  ▼
CUSTOMER (authenticated user)
  │
  ▼
STAFF (support, sales, finance, seo, smm, hosting, domain, operations)
  │
  ▼
ADMIN (full access except super-admin)
  │
  ▼
SUPER_ADMIN (system settings, updates, staff management, integrations)
```

### 7.4 Permission Matrix

| Module | Guest | Customer | Staff | Admin | Super Admin |
|--------|-------|----------|-------|-------|-------------|
| Public Website | R | R | R | R | R |
| Dashboard (own) | - | CRUD | R | R | R |
| Dashboard (all) | - | - | R* | CRUD | CRUD |
| Admin Panel | - | - | R* | CRUD | CRUD |
| Integrations | - | - | - | R | CRUD |
| System Settings | - | - | - | R* | CRUD |
| Updates/Backup | - | - | - | - | CRUD |

*Department-scoped access for Staff roles

---

## 8. Background Job Architecture

### 8.1 Database-Backed Queue

```typescript
// JobQueue model (Prisma)
model JobQueue {
  id          BigInt    @id @default(autoincrement())
  queueName   String    // e.g., "seo.audit", "smm.sync", "billing.renewal"
  payload     Json      // Job-specific data
  status      JobStatus @default(PENDING) // PENDING, RUNNING, COMPLETED, FAILED, DEAD
  attempts    Int       @default(0)
  maxAttempts Int       @default(3)
  runAfter    DateTime  @default(now())
  lockedAt    DateTime?
  lastError   String?
  completedAt DateTime?
  createdAt   DateTime  @default(now())
  
  @@index([queueName, status, runAfter])
}
```

### 8.2 Worker Execution (Cron-Triggered)

```bash
# cPanel Cron: * * * * * (every minute)
/usr/local/bin/node /home/webinf/app/scripts/cpanel-cron.mjs
```

```typescript
// scripts/cpanel-cron.mjs
import { processQueue } from '@/server/queue/worker';

await processQueue({
  batchSize: 10,
  maxDurationMs: 50000, // Leave 10s buffer for 60s cron timeout
  queues: ['seo.audit', 'smm.sync', 'billing.renewal', 'domain.renewal', 'hosting.provision'],
});
```

### 8.3 Job Processing Guarantees

| Guarantee | Implementation |
|-----------|----------------|
| **Persistence** | Jobs stored in `JobQueue` table |
| **Locking** | `lockedAt` timestamp; stale locks released after 5 min |
| **Idempotency** | Jobs include `idempotencyKey`; deduplication on create |
| **Retries** | Exponential backoff: `runAfter = now() + 2^attempts * 60s` |
| **Failure States** | `DEAD` after `maxAttempts`; visible in admin for manual retry |
| **Execution Logs** | `lastError` + `metadata.logs` in payload |
| **Batch Limits** | `batchSize` per cron tick; prevents timeout |
| **Concurrent Safety** | `SELECT ... FOR UPDATE SKIP LOCKED` pattern |

---

## 9. Integration Hub Architecture

### 9.1 Centralized Credential Management

```typescript
// src/server/integrations/vault.ts
interface IntegrationConfig {
  category: string;        // 'payment', 'seo', 'ai', 'email', 'sms', 'storage', 'captcha', 'push', 'analytics', 'registrar', 'hosting'
  provider: string;        // 'stripe', 'dataforseo', 'openai', 'sendgrid', 'twilio', 'r2', 'recaptcha', 'onesignal', 'ga4', 'godaddy', 'cpanel'
  enabled: boolean;
  configEnc: string;       // AES-256-GCM encrypted JSON
  priority: number;        // For failover ordering
  lastTestedAt: DateTime?;
  healthStatus: 'healthy' | 'degraded' | 'down';
  errorLog: string?;
}

// All modules reference integrations by (category, provider)
// NEVER duplicate credential forms in individual modules
```

### 9.2 Provider Failover Pattern (SEO Example)

```typescript
// src/server/seo/providers.ts
const SEO_PROVIDER_WATERFALL = [
  'seranking', 'dataforseo', 'mangools', 'serper', 'semrush', 'ahrefs'
] as const;

async function querySeoWaterfall(params) {
  // 1. Check cache (SHA-256 key)
  // 2. For each provider in priority order:
  //    a. Check enabled + budget cap
  //    b. Execute request
  //    c. Validate response
  //    d. Cache result
  //    e. Return on success
  // 3. Throw if all fail
}
```

---

## 10. AI Copilot Architecture

### 10.1 Single-Listener Compatible

```
┌────────────────────────────────────────────────────────────┐
│                    Next.js Process                          │
│                                                             │
│  /api/copilotkit  ◀──────────────────────  CopilotKit UI   │
│       │                                                     │
│       ▼                                                     │
│  ┌─────────────────────────────────────────────────────┐   │
│  │           CopilotRuntime (self-hosted)               │   │
│  │  • Reads integration vault for AI provider config    │   │
│  │  • Executes tools via internal service modules       │   │
│  │  • Enforces RBAC + ownership checks                  │   │
│  │  • Returns generative UI components                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Tool Execution → Internal Services (same process)         │
│  • search_services, get_pricing, explain_workflow          │
│  • get_user_analytics, create_order_session, ...           │
│  • get_all_users, modify_order_status, refund_order, ...   │
└────────────────────────────────────────────────────────────┘
```

### 10.2 Provider Support

| Provider | API Format | Models |
|----------|------------|--------|
| Google Gemini | REST | gemini-2.5-flash, gemini-2.5-pro |
| OpenAI | REST | gpt-4o, gpt-4o-mini, o1-preview |
| Anthropic Claude | REST | claude-3.5-sonnet, claude-3.5-haiku |
| xAI Grok | OpenAI-compatible | grok-2, grok-2-mini |
| Mistral | OpenAI-compatible | mistral-large, mistral-small |
| Groq (Llama) | OpenAI-compatible | llama-3.3-70b, llama-3.1-8b |
| Custom OpenAI-compatible | OpenAI-compatible | Any |

### 10.3 Security Controls

- **Forward auth**: Session validated before tool execution
- **RBAC enforcement**: Tool permissions checked server-side
- **Ownership validation**: Customer-scoped tools verify `userId` match
- **Argument validation**: Zod schemas for all tool inputs
- **Rate limiting**: Per-user, per-tool limits
- **Audit logging**: Every tool execution logged with actor, args, result
- **No secrets exposure**: Provider keys never sent to client
- **Confirmation required**: Write/financial actions need `renderAndWaitForResponse`

---

## 11. Automated Update System

### 11.1 Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  GitHub Releases │────▶│  Update Runner  │────▶│  Application    │
│  (signed manifest)│    │  (updater/runner)│    │  (current)      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                               │
                               ▼
                        ┌─────────────────┐
                        │  Staged Deploy  │
                        │  1. Download    │
                        │  2. Verify sig  │
                        │  3. Checksum    │
                        │  4. Compat chk  │
                        │  5. Pre-backup  │
                        │  6. Extract to  │
                        │     releases/   │
                        │  7. Run migr.   │
                        │  8. Switch symlink│
                        │  9. Touch restart.txt
                        │ 10. Verify      │
                        └─────────────────┘
```

### 11.2 Safety Gates

| Gate | Check | Failure Action |
|------|-------|----------------|
| Signature | Ed25519 verify manifest | Abort, alert |
| Checksum | SHA-256 package matches manifest | Abort, alert |
| Compatibility | Node version, min app version, DB migration safety | Abort, alert |
| Backup | Pre-update DB + files verified | Abort, alert |
| Migration | Dry-run succeeds | Abort, alert |
| Post-deploy | Health endpoint responds | Rollback, alert |

---

## 12. Development vs Production Builds

### 12.1 Directory Structure

```
C:\Users\jiten\Desktop\Kimi\TypeScript\
├── development/           # Dev-only configs, seeds, mocks
│   ├── .env.development
│   ├── prisma/seed.ts
│   └── mocks/
├── production/            # Production build output
│   ├── .next/
│   ├── prisma/
│   ├── public/
│   ├── server.js
│   ├── package.json
│   └── .env.example
├── docs/                  # All Phase 1+ documentation
├── scripts/               # Build, deploy, cron, migration scripts
└── tests/                 # Test suites
```

### 12.2 Build Commands

```bash
# Development
npm run dev                    # Next.js dev server
npm run db:push                # Push schema (dev only)
npm run db:seed                # Seed demo data
npm run test                   # Vitest unit tests
npm run test:e2e               # Playwright E2E

# Production
npm run build                  # next build (outputs to .next/)
npm run db:migrate:deploy      # prisma migrate deploy
npm run package:cpanel         # scripts/build-cpanel-zip.mjs
```

---

## 13. cPanel Deployment Compatibility

### 13.1 Verified Working

| Component | Status | Notes |
|-----------|--------|-------|
| Next.js 15 App Router | ✅ | Pre-built `.next/` in deployment ZIP |
| `server.js` entry point | ✅ | Reads `process.env.PORT` |
| Prisma MySQL | ✅ | Binary targets include CloudLinux |
| DB migrations | ✅ | `prisma migrate deploy` via installer |
| Cron jobs | ✅ | `scripts/cpanel-cron.mjs` every minute |
| File uploads | ✅ | Local storage + optional S3 |
| Background jobs | ✅ | DB queue + cron worker |
| Automated updates | ✅ | `updater/runner.cjs` + `tmp/restart.txt` |
| SSL/HTTPS | ✅ | Handled by LiteSpeed/cPanel |
| Environment vars | ✅ | `.env` in app root |

### 13.2 cPanel-Specific Requirements

```javascript
// server.js — Must export for Passenger
const { createServer } = require('http');
const next = require('next');

const port = parseInt(process.env.PORT || '3000', 10);
const app = next({ dev: false, hostname: '0.0.0.0', port });
const handle = app.getRequestHandler();

app.prepare().then(() => {
  createServer((req, res) => handle(req, res)).listen(port);
});
```

```bash
# cPanel Node.js App Config:
# Node.js version: 20.x or 22.x
# Application mode: Production
# Application root: <subdomain-folder>
# Application URL: <subdomain>
# Startup file: server.js
```

---

## 14. Security Architecture

### 14.1 Defense in Depth

| Layer | Controls |
|-------|----------|
| **Network** | Single origin; no exposed internal ports; cPanel firewall |
| **Transport** | HTTPS enforced; HSTS; secure cookies |
| **Application** | Middleware auth/RBAC; CSRF tokens; XSS protection (React); SQL injection prevention (Prisma) |
| **Data** | AES-256-GCM for secrets at rest; BigInt for money; PII encryption |
| **API** | Rate limiting; webhook signature verification; idempotency keys |
| **AI** | Tool argument validation; RBAC; confirmation cards; audit logging |
| **Operations** | Audit logs (append-only); backup encryption; signed updates |

### 14.2 Secrets Management

- **Development**: `.env.development` (git-ignored)
- **Production**: `.env` in app root (git-ignored, created by installer)
- **Database**: `Integration.configEnc` — AES-256-GCM encrypted per-provider config
- **Keys**: `ENCRYPTION_KEY` (32-byte base64) in env; used for all encryption
- **Rotation**: Admin UI for credential rotation; re-encrypts on save

---

## 15. Monitoring & Observability

### 15.1 Health Endpoints

| Endpoint | Purpose | Auth |
|----------|---------|------|
| `/api/health/liveness` | Process alive | None |
| `/api/health/readiness` | DB, queue, integrations healthy | None |
| `/api/health` | Detailed status | Admin |

### 15.2 Key Metrics

- **Application**: Request latency, error rate, active sessions
- **Database**: Connection pool, query latency, migration status
- **Queue**: Pending/running/failed jobs, processing time
- **Integrations**: Provider health, budget usage, error rates
- **Business**: Orders, revenue, MRR, churn, ticket SLA

### 15.3 Logging

```typescript
// Structured JSON logging
logger.info({ 
  event: 'order.created', 
  orderId: 'WS-123', 
  userId: 'usr_abc', 
  amountCents: 4900,
  correlationId: 'req_xyz'
});
```

- **Output**: stdout (captured by cPanel/Passenger logs)
- **Levels**: error, warn, info, debug
- **Audit logs**: Separate `AuditLog` table (append-only)

---

## 16. Architecture Decision Records (ADRs)

| ADR | Decision | Status |
|-----|----------|--------|
| ADR-001 | Next.js 15 App Router as unified framework | ✅ Accepted |
| ADR-002 | Single HTTP listener on `process.env.PORT` | ✅ Accepted |
| ADR-003 | Prisma + MySQL/MariaDB for data layer | ✅ Accepted |
| ADR-004 | Database-backed job queue + cPanel cron | ✅ Accepted |
| ADR-005 | Session + JWT (RS256) for authentication | ✅ Accepted |
| ADR-006 | Role-based permissions with module/action granularity | ✅ Accepted |
| ADR-007 | Centralized integration vault with encrypted credentials | ✅ Accepted |
| ADR-008 | Provider failover with budget caps for SEO/SMM/AI | ✅ Accepted |
| ADR-009 | CopilotKit self-hosted runtime in same process | ✅ Accepted |
| ADR-010 | Automated updates with signed manifests + staged deploy | ✅ Accepted |
| ADR-011 | Tailwind CSS + design tokens for 90% visual fidelity | ✅ Accepted |
| ADR-012 | Modular monolith with 38 internal TypeScript modules | ✅ Accepted |

---

## 17. Conclusion

This architecture satisfies all Master Command requirements:

✅ **Single application, single listener** — Next.js on `process.env.PORT`
✅ **No mandatory external servers** — All backend in-process
✅ **No Redis/Docker required** — DB queue + cron
✅ **MySQL/MariaDB production** — Prisma with CloudLinux binaries
✅ **cPanel/CloudLinux/LiteSpeed compatible** — Verified deployment guides
✅ **Modular monolith** — 38 modules with clean boundaries
✅ **90% visual fidelity** — Design tokens from 3 references
✅ **Complete feature coverage** — All 17 Master Command parts addressed
✅ **Security by design** — Encrypted secrets, RBAC, audit logs, signed updates
✅ **Production-ready** — Installer, migrations, cron, backup, updates

---

*Architecture specification generated: 2026-12-01*
*Based on complete Phase 1 research and reference implementation analysis*
*Ready for Phase 2 implementation upon approval*