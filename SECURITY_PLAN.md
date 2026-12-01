# SECURITY_PLAN.md — Security Architecture & Implementation Plan
## WebServicers Platform — Comprehensive Security Model

---

## 1. Security Principles

| Principle | Implementation |
|-----------|----------------|
| **Defense in Depth** | Network → Transport → Application → Data → Operations |
| **Least Privilege** | RBAC with module/action granularity, scoped tokens |
| **Zero Trust** | Never trust client input; verify server-side always |
| **Encryption by Default** | TLS 1.3, AES-256-GCM at rest, RS256 for JWT |
| **Audit Everything** | Append-only logs for all sensitive actions |
| **Fail Secure** | Default deny, explicit allow, graceful degradation |
| **Supply Chain Security** | Pinned dependencies, signed updates, vulnerability scanning |

---

## 2. Network & Transport Security

### 2.1 HTTPS Enforcement
```apache
# .htaccess - Force HTTPS
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# HSTS (after SSL verified)
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" env=HTTPS
```

### 2.2 Security Headers
```apache
# .htaccess - Security Headers
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-XSS-Protection "1; mode=block"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=()"
Header always set Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://cdn.jsdelivr.net https://fonts.googleapis.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self' https://api.stripe.com https://api.paypal.com https://generativelanguage.googleapis.com https://api.openai.com https://api.anthropic.com; frame-src https://js.stripe.com https://www.paypal.com; object-src 'none'; base-uri 'self'; form-action 'self';"
```

### 2.3 TLS Configuration (cPanel/Let's Encrypt)
- **AutoSSL** via cPanel for Let's Encrypt certificates
- **TLS 1.2+** only (configured at LiteSpeed level)
- **Certificate Transparency** monitoring
- **OCSP Stapling** enabled via LiteSpeed

---

## 3. Authentication & Session Security

### 3.1 Session Management

```typescript
// Session Cookie Configuration
const sessionCookieOptions = {
  httpOnly: true,           // No JS access
  secure: true,             // HTTPS only
  sameSite: 'lax',          // CSRF protection
  path: '/',                // All paths
  maxAge: 15 * 60 * 1000,   // 15 minutes (rolling)
  domain: undefined,        // Current domain
};
```

### 3.2 JWT Token (API Authentication)

```typescript
// JWT Claims (RS256, 15-min expiry)
interface JWTPayload {
  sub: string;           // User ID
  role: UserRole;        // USER | ADMIN | STAFF
  planId?: string;       // Subscription plan
  iat: number;           // Issued at
  exp: number;           // Expires at (15 min)
  jti: string;           // JWT ID (for revocation)
}

// JWKS Endpoint for external verification
// GET /.well-known/jwks.json
```

### 3.3 Password Security

```typescript
// Argon2id (preferred) or bcrypt
const passwordConfig = {
  algorithm: 'argon2id',
  memoryCost: 65536,      // 64 MB
  timeCost: 3,            // 3 iterations
  parallelism: 4,
  hashLength: 32,
};

// Or bcrypt fallback
const bcryptConfig = {
  rounds: 12,             // ~250ms per hash
};

// Requirements enforced at registration
const passwordPolicy = {
  minLength: 12,
  requireUppercase: true,
  requireLowercase: true,
  requireNumbers: true,
  requireSpecialChars: true,
  maxLength: 128,
  preventCommonPasswords: true,  // Check against HaveIBeenPwned
  preventUserInfo: true,         // No email/name in password
};
```

### 3.4 Multi-Factor Authentication (TOTP)

```typescript
// TOTP Implementation (RFC 6238)
const totpConfig = {
  algorithm: 'SHA-256',
  digits: 6,
  period: 30,
  issuer: 'WebServicers',
  backupCodes: 8,          // 8 single-use codes
  backupCodeLength: 10,
};

// Enforcement by role
const mfaRequiredRoles = ['ADMIN', 'STAFF'];  // Optional for CUSTOMER
```

### 3.5 OAuth 2.0 / OIDC Providers

| Provider | Scopes | PKCE | State | Nonce |
|----------|--------|------|-------|-------|
| Google | `openid email profile` | ✅ | ✅ | ✅ |
| Microsoft | `openid email profile` | ✅ | ✅ | ✅ |
| GitHub | `read:user user:email` | ✅ | ✅ | ❌ |

```typescript
// OAuth State stored in HTTP-only cookie (short-lived)
const oauthStateCookie = {
  name: 'oauth_state',
  value: crypto.randomBytes(32).toString('hex'),
  maxAge: 600,  // 10 minutes
  httpOnly: true,
  secure: true,
  sameSite: 'lax',
};
```

---

## 4. Authorization & RBAC

### 4.1 Role Hierarchy

```
GUEST (unauthenticated)
  ↓
CUSTOMER (authenticated user)
  ↓
STAFF (department-scoped: support, sales, finance, seo, smm, hosting, domain, operations)
  ↓
ADMIN (full access except system settings)
  ↓
SUPER_ADMIN (system settings, updates, staff management, integrations)
```

### 4.2 Permission Matrix (Module × Action)

| Module | READ | CREATE | UPDATE | DELETE | APPROVE | REFUND | EXPORT | CONFIGURE | EXECUTE |
|--------|------|--------|--------|--------|---------|--------|--------|-----------|---------|
| **Public Website** | GUEST | - | - | - | - | - | - | - | - |
| **Dashboard (own)** | CUSTOMER | CUSTOMER | CUSTOMER | - | - | - | CUSTOMER | CUSTOMER | - |
| **Dashboard (all)** | STAFF* | STAFF* | STAFF* | ADMIN | ADMIN | FINANCE | ADMIN | ADMIN | - |
| **Admin Panel** | ADMIN | ADMIN | ADMIN | SUPER_ADMIN | ADMIN | FINANCE | ADMIN | SUPER_ADMIN | SUPER_ADMIN |
| **Integrations** | - | - | - | - | - | - | - | ADMIN | - |
| **System Settings** | - | - | - | - | - | - | - | SUPER_ADMIN | - |
| **Updates/Backup** | - | - | - | - | - | - | - | SUPER_ADMIN | SUPER_ADMIN |

*Department-scoped: Staff only see data for their department

### 4.3 Permission Enforcement

```typescript
// Middleware check (every protected route)
async function authorize(request: Request, module: string, action: string) {
  const session = await getSession(request);
  if (!session) throw new UnauthorizedError();
  
  const hasPermission = await checkPermission(session.user.id, module, action);
  if (!hasPermission) throw new ForbiddenError();
  
  // Ownership check for customer-scoped resources
  if (action !== 'read' && module !== 'admin') {
    const resource = await getResource(request);
    if (resource.userId !== session.user.id && session.user.role === 'USER') {
      throw new ForbiddenError('Cross-customer access denied');
    }
  }
  
  return session;
}
```

### 4.4 API Rate Limiting

```typescript
// Per-endpoint rate limits
const rateLimits = {
  '/api/auth/login': { window: '15m', max: 10 },           // 10 per 15 min
  '/api/auth/register': { window: '1h', max: 5 },          // 5 per hour
  '/api/auth/password-reset': { window: '1h', max: 3 },    // 3 per hour
  '/api/payments/checkout': { window: '1m', max: 30 },     // 30 per minute
  '/api/seo/*': { window: '1m', max: 60 },                 // 60 per minute
  '/api/copilotkit': { window: '1m', max: 20 },            // 20 per minute
  'default': { window: '1m', max: 100 },                   // 100 per minute
};

// Implemented via middleware with Redis-like in-memory store (or DB)
```

---

## 5. Data Protection & Encryption

### 5.1 Encryption at Rest

| Data Type | Algorithm | Key Management |
|-----------|-----------|----------------|
| **Integration Credentials** | AES-256-GCM | `ENCRYPTION_KEY` (32-byte base64 in env) |
| **OAuth Tokens** | AES-256-GCM | Same key |
| **API Keys** | AES-256-GCM | Same key |
| **PII (optional fields)** | AES-256-GCM | Same key |
| **Database Backups** | AES-256-GCM | Per-backup key, wrapped with master |
| **File Uploads** | AES-256-GCM | Per-file key, wrapped with master |

```typescript
// Encryption Key Derivation (from env)
const MASTER_KEY = Buffer.from(process.env.ENCRYPTION_KEY!, 'base64'); // 32 bytes
assert(MASTER_KEY.length === 32, 'ENCRYPTION_KEY must be 32 bytes base64');

// AES-256-GCM with 96-bit IV, 128-bit auth tag
function encrypt(plaintext: string): string {
  const iv = crypto.randomBytes(12);
  const cipher = crypto.createCipheriv('aes-256-gcm', MASTER_KEY, iv);
  const ciphertext = Buffer.concat([cipher.update(plaintext, 'utf8'), cipher.final()]);
  const authTag = cipher.getAuthTag();
  return Buffer.concat([iv, ciphertext, authTag]).toString('base64');
}

function decrypt(encrypted: string): string {
  const data = Buffer.from(encrypted, 'base64');
  const iv = data.subarray(0, 12);
  const authTag = data.subarray(data.length - 16);
  const ciphertext = data.subarray(12, data.length - 16);
  const decipher = crypto.createDecipheriv('aes-256-gcm', MASTER_KEY, iv);
  decipher.setAuthTag(authTag);
  return Buffer.concat([decipher.update(ciphertext), decipher.final()]).toString('utf8');
}
```

### 5.2 Key Rotation

```typescript
// Key rotation procedure (manual, admin-initiated)
async function rotateEncryptionKey(newKeyBase64: string) {
  const newKey = Buffer.from(newKeyBase64, 'base64');
  assert(newKey.length === 32);
  
  // 1. Decrypt all encrypted fields with old key
  // 2. Re-encrypt with new key
  // 3. Update ENCRYPTION_KEY in .env
  // 4. Restart application (touch tmp/restart.txt)
  
  // Tables to migrate: integrations.config_enc, oauth_accounts.*, 
  // payment_gateways.config_enc, smm_providers.api_key_enc, 
  // kyc_documents.file_path (if encrypted), etc.
}
```

### 5.3 Financial Data Protection

```typescript
// Money handling - NEVER use floating point
// All amounts stored as BIGINT (cents)
// Prisma schema: price_cents BigInt, amount_cents BigInt

// Currency stored explicitly on every transaction
interface Money {
  amountCents: bigint;
  currency: string;  // ISO 4217
}

// Exchange rates stored with precision
// exchange_rate_to_usd DECIMAL(18,8)
```

### 5.4 PII Handling

```typescript
// Fields considered PII (require encryption/access control)
const piiFields = [
  'users.email',
  'users.name',
  'users.phone',
  'users.address',
  'users.ip_address',
  'orders.brief_json',      // May contain PII
  'tickets.body',           // May contain PII
  'kyc_documents.*',        // All KYC data
  'media.alt_text',         // May describe people
];

// GDPR Compliance
// - Right to Access: /api/crm/gdpr (EXPORT)
// - Right to Erasure: /api/crm/gdpr (DELETE)
// - Data Minimization: Only collect required fields
// - Purpose Limitation: Use only for stated purpose
// - Storage Limitation: Retention policies per data type
```

---

## 6. Payment Security

### 6.1 Webhook Signature Verification

```typescript
// All payment gateways verify signatures BEFORE processing
async function verifyPaymentWebhook(gateway: string, headers: Headers, rawBody: string) {
  const gatewayImpl = getPaymentGateway(gateway);
  const result = await gatewayImpl.verifyWebhook({ headers, rawBody });
  
  if (!result.valid) {
    await auditLog({
      action: 'WEBHOOK_VERIFICATION_FAILED',
      metadata: { gateway, error: 'Invalid signature' },
    });
    throw new WebhookError('Invalid signature');
  }
  
  // Idempotency: Check if event already processed
  const existing = await db.paymentEvent.findUnique({
    where: { gateway_event_id: result.eventId },
  });
  if (existing) return { duplicate: true };
  
  return result;
}
```

### 6.2 Payment Flow Security

```
1. Customer initiates checkout
   → Server creates PaymentEvent (INITIATED)
   → Returns redirect URL / client secret
   
2. Customer completes payment on provider's site
   → Provider sends webhook
   → Server verifies signature
   → Server updates PaymentEvent (SUCCESS/FAILED)
   → Server updates Invoice (PAID/OVERDUE)
   → Server creates BalanceMovement (CREDIT)
   → All in SINGLE TRANSACTION
   
3. Refund
   → Server verifies admin permission
   → Server calls provider refund API
   → Server creates PaymentEvent (REFUNDED)
   → Server creates BalanceMovement (DEBIT)
   → All in SINGLE TRANSACTION
```

### 6.3 PCI DSS Considerations

- **SAQ A** eligible: No card data touches our servers
- **Stripe/PayPal/Razorpay** handle card collection via hosted fields/redirects
- **No card numbers** stored, logged, or transmitted through our API
- **Webhook verification** prevents spoofed payment notifications

---

## 7. Input Validation & Sanitization

### 7.1 Zod Schemas (All API Inputs)

```typescript
// Example: Order Creation
const createOrderSchema = z.object({
  productId: z.string().cuid(),
  packageId: z.string().cuid().optional(),
  quantity: z.number().int().min(1).max(999),
  addonIds: z.array(z.string().cuid()).max(10).optional(),
  brief: z.record(z.unknown()).optional(),
  couponCode: z.string().max(50).optional(),
});

// All API routes use parse/validate middleware
export async function validateRequest<T>(schema: z.ZodSchema<T>, request: Request) {
  const body = await request.json();
  const result = schema.safeParse(body);
  if (!result.success) {
    throw new ValidationError(result.error.flatten());
  }
  return result.data;
}
```

### 7.2 SQL Injection Prevention

- **Prisma ORM** — Parameterized queries by default
- **No raw SQL** in application code (except migrations)
- **`$queryRaw`** only for reporting with validated inputs

### 7.3 XSS Prevention

- **React** — Auto-escapes by default
- **`dangerouslySetInnerHTML`** — Only for sanitized content (DOMPurify)
- **CSP Header** — Restricts inline scripts/styles
- **Content-Type** — `application/json` for APIs, `text/html` for pages

### 7.4 CSRF Protection

```typescript
// Double-submit cookie pattern for state-changing operations
const csrfCookie = {
  name: 'csrf_token',
  value: crypto.randomBytes(32).toString('hex'),
  httpOnly: true,
  secure: true,
  sameSite: 'lax',
  maxAge: 86400, // 24 hours
};

// Middleware validates on POST/PUT/DELETE
if (['POST', 'PUT', 'DELETE', 'PATCH'].includes(request.method)) {
  const cookieToken = request.cookies.get('csrf_token')?.value;
  const headerToken = request.headers.get('x-csrf-token');
  if (!cookieToken || !headerToken || !timingSafeEqual(cookieToken, headerToken)) {
    throw new CSRFError();
  }
}
```

### 7.5 File Upload Security

```typescript
const uploadConfig = {
  maxFileSize: 10 * 1024 * 1024,  // 10 MB
  allowedMimeTypes: [
    'image/jpeg', 'image/png', 'image/webp', 'image/svg+xml',
    'application/pdf',
    'text/csv',
  ],
  allowedExtensions: ['.jpg', '.jpeg', '.png', '.webp', '.svg', '.pdf', '.csv'],
  // Validation
  validate: async (file: File) => {
    // 1. Check extension
    // 2. Check MIME (file-type package)
    // 3. Scan for malware (ClamAV if available)
    // 4. Sanitize filename
    // 5. Store with random name
  },
  // Storage
  storage: {
    driver: 'local',  // or 's3', 'r2'
    path: 'uploads/{userId}/{random}.{ext}',
  },
};
```

---

## 8. API Security

### 8.1 API Key Management

```typescript
// API Keys for external integrations (not user sessions)
model ApiKey {
  id           String   @id @default(cuid())
  name         String
  keyHash      String   @unique  // SHA-256 of key
  keyPrefix    String   // First 8 chars for identification
  permissions  Json     // { modules: ['orders:read', 'invoices:write'] }
  rateLimit    Int      @default(1000)  // per hour
  expiresAt    DateTime?
  lastUsedAt   DateTime?
  createdAt    DateTime @default(now())
  revokedAt    DateTime?
  
  @@index([keyHash])
}

// Usage: Authorization: Bearer wsk_live_xxx...
```

### 8.2 Webhook Security (Outgoing)

```typescript
// All outgoing webhooks signed
function signWebhook(payload: string, secret: string): string {
  return crypto.createHmac('sha256', secret).update(payload).digest('hex');
}

// Headers sent:
// X-Webhook-Signature: sha256=...
// X-Webhook-Timestamp: unix_epoch
// X-Webhook-Id: unique_id
// Content-Type: application/json
```

### 8.3 CORS Policy

```typescript
// Restrictive CORS
const corsOptions = {
  origin: process.env.APP_URL,  // Only our domain
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization', 'X-CSRF-Token'],
  credentials: true,  // For cookies
  maxAge: 86400,
};
```

---

## 9. AI Copilot Security

### 9.1 Tool Execution Security

```typescript
// Every tool execution validated
interface ToolExecution {
  tool: string;
  args: unknown;
  userId: string;
  sessionId: string;
  scope: 'public' | 'user' | 'admin';
  timestamp: Date;
}

// Validation pipeline
async function executeTool(tool: string, args: unknown, context: ExecutionContext) {
  // 1. Check tool exists and is enabled
  // 2. Validate args against Zod schema
  // 3. Check user permission for tool (RBAC)
  // 4. Check ownership for customer-scoped tools
  // 5. Check rate limit for tool
  // 6. Execute with timeout (30s)
  // 7. Audit log: tool, args, result, duration
  // 8. Return structured result or error
}

// Human confirmation required for:
const requiresConfirmation = [
  'create_order',
  'create_invoice',
  'refund_payment',
  'change_user_role',
  'cancel_service',
  'modify_domain',
  'provision_hosting',
  'run_migration',
  'trigger_backup',
  'apply_update',
];
```

### 9.2 Context Isolation

```typescript
// Copilot readable state - NEVER includes other customers' data
interface CopilotReadableState {
  currentPage: string;
  currentUser: {
    id: string;
    name: string;
    role: string;
    planId?: string;
  };
  // Customer-scoped data only
  dashboardStats?: {
    ordersCount: number;
    activeServices: number;
    walletBalance: number;
  };
  selectedOrder?: OrderSummary;  // Only if user owns it
  selectedService?: ServiceSummary;
  // Admin-scoped (only for admin users)
  adminStats?: {
    totalCustomers: number;
    pendingOrders: number;
    overdueInvoices: number;
  };
}
```

### 9.3 Prompt Injection Prevention

- **System prompts** — Hardcoded, not user-controllable
- **User input** — Sanitized, length-limited (16KB max)
- **Tool outputs** — Structured, not free-form text
- **Model instructions** — Explicit: "Never execute code, never reveal secrets, never bypass permissions"

---

## 10. Audit Logging

### 10.1 Audit Log Model (Append-Only)

```prisma
model AuditLog {
  id         BigInt    @id @default(autoincrement())
  actorType  ActorType // USER | ADMIN | SYSTEM | COPILOT
  actorId    String?
  action     String    // 'order.created', 'invoice.paid', 'user.login', etc.
  targetType String?
  targetId   String?
  metadata   Json?     // { before: {}, after: {}, ip: '', userAgent: '' }
  ip         String?
  userAgent  String?
  createdAt  DateTime  @default(now())

  @@index([actorType, actorId])
  @@index([targetType, targetId])
  @@index([createdAt])
}
```

### 10.2 Audited Actions (Mandatory)

| Category | Actions |
|----------|---------|
| **Authentication** | login, logout, register, password_reset, 2fa_enable, 2fa_disable, oauth_link, oauth_unlink, session_revoke |
| **Authorization** | role_change, permission_grant, permission_revoke, impersonation_start, impersonation_end |
| **Financial** | invoice_created, invoice_paid, invoice_refunded, payment_initiated, payment_succeeded, payment_failed, payment_refunded, wallet_credit, wallet_debit, subscription_created, subscription_cancelled, subscription_renewed |
| **Customer Data** | profile_updated, email_changed, phone_changed, address_changed, kyc_submitted, kyc_approved, kyc_rejected, gdpr_export, gdpr_delete |
| **Integrations** | integration_enabled, integration_disabled, integration_config_changed, credential_rotated |
| **AI/Copilot** | copilot_tool_executed, copilot_confirmation_requested, copilot_confirmation_approved |
| **System** | backup_created, backup_restored, update_started, update_completed, update_failed, update_rolled_back, migration_run, settings_changed |
| **Security** | rate_limit_exceeded, csrf_failed, webhook_verification_failed, file_upload_blocked, suspicious_activity |

### 10.3 Audit Log Retention

| Log Type | Retention | Storage |
|----------|-----------|---------|
| **Security** | 7 years | Database + S3 archive |
| **Financial** | 7 years | Database + S3 archive |
| **Operational** | 2 years | Database |
| **Debug/Info** | 90 days | Database (auto-purge) |

---

## 11. Vulnerability Management

### 11.1 Dependency Scanning

```bash
# CI Pipeline
npm audit --audit-level=high
npm audit --audit-level=moderate  # Warning only

# Automated
# Dependabot alerts enabled
# Weekly npm audit in CI
```

### 11.2 Container/Build Security

- **No Docker** in production (cPanel deployment)
- **Node.js** — Official LTS binaries only
- **npm** — `package-lock.json` committed, `npm ci` in CI
- **Supply chain** — Verify checksums on deployment ZIP

### 11.3 Penetration Testing

| Test | Frequency | Scope |
|------|-----------|-------|
| **Automated SAST** | Every PR | CodeQL / SonarQube |
| **Dependency Scan** | Weekly | npm audit, Snyk |
| **Manual Pen Test** | Quarterly | OWASP Top 10 |
| **Bug Bounty** | Continuous | HackerOne/Internal |

---

## 12. Incident Response

### 12.1 Security Incident Classification

| Severity | Examples | Response Time | Escalation |
|----------|----------|---------------|------------|
| **Critical** | Active breach, data exfiltration, RCE | 1 hour | CTO, Legal, Customers |
| **High** | Auth bypass, payment manipulation, privilege escalation | 4 hours | Security Lead, CTO |
| **Medium** | XSS, CSRF, info disclosure, DoS | 24 hours | Security Team |
| **Low** | Rate limit bypass, minor config issue | 72 hours | Dev Team |

### 12.2 Incident Response Playbook

```
1. DETECT
   - Alert from monitoring (audit log anomaly, rate limit spike, error rate)
   - Customer report
   - Automated scan result

2. CONTAIN
   - Disable affected integration/feature
   - Revoke compromised credentials
   - Block malicious IPs at firewall/CDN
   - Enable maintenance mode if needed

3. INVESTIGATE
   - Query audit logs for affected actors/targets
   - Check application logs for exploit traces
   - Review database for unauthorized changes
   - Preserve evidence (logs, DB snapshots)

4. ERADICATE
   - Patch vulnerability
   - Rotate all potentially compromised secrets
   - Rebuild affected components
   - Verify fix in staging

5. RECOVER
   - Restore from clean backup if needed
   - Gradual rollout with monitoring
   - Verify all security controls active

6. LESSONS LEARNED
   - Root cause analysis
   - Update runbooks
   - Improve detection rules
   - Team retrospective
```

---

## 13. Compliance Considerations

### 13.1 GDPR (EU)

| Requirement | Implementation |
|-------------|----------------|
| **Lawful Basis** | Consent (marketing), Contract (services), Legitimate Interest (analytics) |
| **Data Subject Rights** | `/api/crm/gdpr` — Export (30 days), Delete (30 days) |
| **Data Processing Agreement** | Template available for customers |
| **Data Protection Officer** | Designated contact in privacy policy |
| **Breach Notification** | 72-hour notification procedure |
| **Privacy by Design** | Data minimization, purpose limitation, storage limitation |

### 13.2 PCI DSS (SAQ A)

- **No card data** on our systems
- **Redirect/hosted fields** for all payments
- **Annual SAQ A** self-assessment
- **Quarterly ASV scans** (if applicable)

### 13.3 SOC 2 Type II (Future)

- **Audit logging** — Comprehensive, tamper-evident
- **Access controls** — RBAC, MFA, least privilege
- **Encryption** — At rest and in transit
- **Monitoring** — Continuous, alerting
- **Incident response** — Documented, tested

---

## 14. Security Testing Checklist

### 14.1 Pre-Release Security Gate

- [ ] `npm audit --audit-level=high` passes
- [ ] All Zod schemas validate on API routes
- [ ] Rate limits tested on auth/payment endpoints
- [ ] Webhook signatures verified for all gateways
- [ ] CSRF tokens validated on state-changing routes
- [ ] File upload validation tested (malicious files)
- [ ] SQL injection attempts blocked (Prisma)
- [ ] XSS payloads sanitized (React + CSP)
- [ ] RBAC enforced on all protected routes
- [ ] Ownership checks on customer-scoped resources
- [ ] Audit logs written for all sensitive actions
- [ ] Encryption keys not in code/repo
- [ ] `.env` not committed (gitignore verified)
- [ ] Security headers present in responses
- [ ] HTTPS enforced, HSTS enabled
- [ ] Dependency licenses reviewed

### 14.2 Ongoing Security Monitoring

- [ ] Audit log anomaly detection (daily)
- [ ] Failed login rate alerts (hourly)
- [ ] Payment webhook failure alerts (real-time)
- [ ] Integration health checks (every 5 min)
- [ ] SSL certificate expiry alerts (30/14/7 days)
- [ ] Dependency vulnerability alerts (weekly)
- [ ] Backup verification (weekly)
- [ ] Update signature verification (on deploy)

---

*Security plan completed: 2026-12-01*
*Defense-in-depth architecture with encryption, RBAC, audit logging, and incident response*
*All security controls designed for cPanel shared hosting constraints*
*Ready for Phase 2 implementation with security-first approach*