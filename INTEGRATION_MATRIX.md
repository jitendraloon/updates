# INTEGRATION_MATRIX.md — External Integration Capability Matrix
## WebServicers Platform — Complete Provider Integration Reference

---

## Overview

This document defines all external integrations supported by the WebServicers platform, their capabilities, configuration requirements, and implementation status. All integrations are managed through the **centralized Integration Hub** at `/admin/integrations` — no duplicate credential forms in individual modules.

**Integration Pattern:**
- **Category** → **Provider** → **Encrypted Config** → **Health Monitoring** → **Failover Priority**
- All credentials encrypted at rest (AES-256-GCM)
- Connection testing built-in
- Budget caps for metered APIs
- Automatic failover for multi-provider categories

---

## 1. Payment Gateways (8 Providers)

| Provider | Category | Status | Capabilities | Configuration | Webhook | Refunds | Test Mode |
|----------|----------|--------|--------------|---------------|---------|---------|-----------|
| **Stripe** | payment | ✅ Core | Checkout Sessions, Payment Intents, Subscriptions, Apple Pay, Google Pay, Link | `secret_key`, `webhook_secret`, `publishable_key` | ✅ Signed (Stripe-Signature) | ✅ Full/Partial | ✅ Test keys |
| **PayPal** | payment | ✅ Core | Orders v2, Capture, Subscriptions, Vault, Smart Buttons | `client_id`, `client_secret`, `webhook_id`, `sandbox` | ✅ Verified (transmission-sig) | ✅ Full/Partial | ✅ Sandbox |
| **Razorpay** | payment | ✅ Core | Payment Links, Orders, Subscriptions, International Cards, UPI, Wallets | `key_id`, `key_secret`, `webhook_secret` | ✅ Signed (x-razorpay-signature) | ✅ Full/Partial | ✅ Test keys |
| **PayU** | payment | ✅ Core | Redirect Checkout, Recurring, EMI, International Cards | `merchant_key`, `merchant_salt`, `sandbox` | ✅ Hash verification | ⚠️ Manual | ✅ Test env |
| **Cashfree** | payment | ✅ Core | Orders API, Payment Links, Subscriptions, Bank Transfers, UPI | `app_id`, `secret_key`, `webhook_secret`, `sandbox` | ✅ Signed (x-webhook-signature) | ✅ Full/Partial | ✅ Sandbox |
| **CoinPayments** | payment | ✅ Core | 100+ Cryptocurrencies, IPN, Multi-coin Wallets | `public_key`, `private_key`, `ipn_secret`, `settlement_currency` | ✅ HMAC verification | ❌ Manual only | ✅ Test coins |
| **Wallet** | payment | ✅ Built-in | Internal balance, Instant, No fees | Internal (no external config) | N/A | ✅ Internal | N/A |
| **Bank Manual** | payment | ✅ Built-in | Offline transfer, Admin verification, Instructions | `instructions` (HTML) | N/A | ✅ Manual | N/A |

### 1.1 Payment Gateway Configuration Schema

```json
{
  "stripe": {
    "secretKey": "sk_live_...",
    "publishableKey": "pk_live_...",
    "webhookSecret": "whsec_...",
    "commissionRateBps": 290,
    "providerFeeBps": 0,
    "minAmountCents": 50,
    "maxAmountCents": 999999900,
    "acceptedCountries": ["US", "CA", "GB", "EU"],
    "processingCurrency": "USD",
    "settlementCurrency": "USD"
  },
  "paypal": {
    "clientId": "AYx...",
    "clientSecret": "EGx...",
    "webhookId": "WH-...",
    "sandbox": false,
    "commissionRateBps": 349,
    "providerFeeBps": 0,
    "minAmountCents": 100,
    "maxAmountCents": 10000000
  },
  "razorpay": {
    "keyId": "rzp_live_...",
    "keySecret": "xxx...",
    "webhookSecret": "xxx...",
    "commissionRateBps": 200
  }
  // ... similar for others
}
```

---

## 2. SEO Data Providers (6 Providers, Waterfall Failover)

| Provider | Category | Status | Capabilities | Configuration | Rate Limits | Cost/Call | Failover Priority |
|----------|----------|--------|--------------|---------------|-------------|-----------|-------------------|
| **SE Ranking** | seo | ✅ Primary | Keyword Research, SERP, Domain Overview, Backlinks, Site Audit, Competitor Research | `api_key`, `base_url` | 1000/day | $0.005 | 1 (Highest) |
| **DataForSEO** | seo | ✅ Primary | Keywords Data, SERP, Domain Analytics, Backlinks, On-Page, Content Analysis | `login`, `password` | 1000/min | $0.008 | 2 |
| **Mangools** | seo | ✅ Secondary | KWFinder, SERPChecker, LinkMiner, SiteProfiler | `api_key`, `base_url` | 100/day | $0.01 | 3 |
| **Serper.dev** | seo | ✅ Secondary | Google Search API, Places, Maps, Shopping, News | `api_key` | 2500/mo | $0.002 | 4 |
| **Semrush** | seo | ✅ Tertiary | Domain Analytics, Keyword Analytics, Backlinks, Traffic, Advertising | `api_key` | 10000/day | $0.02 | 5 |
| **Ahrefs** | seo | ✅ Tertiary | Site Explorer, Keywords Explorer, Content Explorer, Rank Tracker | `api_key` | 500/day | $0.03 | 6 (Lowest) |

### 2.2 SEO Provider Capabilities Matrix

| Capability | SE Ranking | DataForSEO | Mangools | Serper | Semrush | Ahrefs |
|------------|------------|------------|----------|--------|---------|--------|
| Keyword Volume/CPC | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Keyword Difficulty | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| SERP Analysis | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Domain Overview | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| Backlink Analysis | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| Site Audit | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Rank Tracking | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| Competitor Research | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| Content Gap | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| Local SEO | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |

### 2.3 SEO Provider Budget Caps (Enforced in Code)

```typescript
// Default caps (configurable in admin)
const DEFAULT_BUDGETS = {
  seranking: { daily: 10, monthly: 200 },      // USD
  dataforseo: { daily: 15, monthly: 300 },
  mangools: { daily: 5, monthly: 100 },
  serper: { daily: 20, monthly: 400 },
  semrush: { daily: 5, monthly: 150 },
  ahrefs: { daily: 3, monthly: 100 },
};
```

---

## 3. AI/LLM Providers (7+ Providers, Failover)

| Provider | Category | Status | Models | Configuration | Pricing | Failover Priority |
|----------|----------|--------|--------|---------------|---------|-------------------|
| **Google Gemini** | ai | ✅ Primary | gemini-2.5-flash, gemini-2.5-pro, gemini-1.5-flash | `api_key` | $0.075/1M in, $0.30/1M out | 1 |
| **OpenAI** | ai | ✅ Primary | gpt-4o, gpt-4o-mini, o1-preview, o1-mini, gpt-3.5-turbo | `api_key`, `base_url` (optional) | $2.50/1M in, $10/1M out (4o) | 2 |
| **Anthropic Claude** | ai | ✅ Primary | claude-3.5-sonnet, claude-3.5-haiku, claude-3-opus | `api_key` | $3/1M in, $15/1M out (sonnet) | 3 |
| **xAI Grok** | ai | ✅ Secondary | grok-2, grok-2-mini, grok-1 | `api_key`, `base_url` | $2/1M in, $10/1M out | 4 |
| **Mistral** | ai | ✅ Secondary | mistral-large, mistral-small, mistral-embed | `api_key`, `base_url` | $2/1M in, $6/1M out | 5 |
| **Groq (Llama)** | ai | ✅ Secondary | llama-3.3-70b, llama-3.1-8b, mixtral-8x7b | `api_key`, `base_url` | Free tier / $0.27/1M | 6 |
| **Custom OpenAI-Compatible** | ai | ✅ Extensible | Any | `api_key`, `base_url`, `model` | Varies | 7 |

### 3.1 AI Provider Configuration Schema

```json
{
  "gemini": {
    "apiKey": "AIza...",
    "defaultModel": "gemini-2.5-flash",
    "baseUrl": "https://generativelanguage.googleapis.com"
  },
  "openai": {
    "apiKey": "sk-...",
    "defaultModel": "gpt-4o-mini",
    "baseUrl": "https://api.openai.com/v1"
  },
  "anthropic": {
    "apiKey": "sk-ant-...",
    "defaultModel": "claude-3.5-sonnet-latest",
    "baseUrl": "https://api.anthropic.com"
  },
  "grok": {
    "apiKey": "xai-...",
    "defaultModel": "grok-2-latest",
    "baseUrl": "https://api.x.ai/v1"
  },
  "mistral": {
    "apiKey": "xxx...",
    "defaultModel": "mistral-small-latest",
    "baseUrl": "https://api.mistral.ai/v1"
  },
  "llama": {
    "apiKey": "gsk_...",
    "defaultModel": "llama-3.3-70b-versatile",
    "baseUrl": "https://api.groq.com/openai/v1"
  }
}
```

---

## 4. SMM Provider (PerfectPanel API v2 Compatible)

| Provider | Category | Status | Operations | Configuration | Sync | Refill | Cancel |
|----------|----------|--------|------------|---------------|------|--------|--------|
| **PerfectPanel** | smm | ✅ Primary | services, add, status, balance, refill, cancel | `api_url`, `api_key` (encrypted) | ✅ Auto/Manual | ✅ Auto | ✅ Auto |
| **Custom (Extensible)** | smm | 🔧 Adapter | Same interface | Same + custom fields | Adapter | Adapter | Adapter |

### 4.1 PerfectPanel API Operations

| Operation | Endpoint | Method | Parameters | Response |
|-----------|----------|--------|------------|----------|
| `services` | `/api/v2` | POST | `action=services` | Array of services |
| `add` | `/api/v2` | POST | `action=add`, `service`, `link`, `quantity` | `{order: "12345"}` |
| `status` | `/api/v2` | POST | `action=status`, `order` | `{charge, start_count, status, remains}` |
| `balance` | `/api/v2` | POST | `action=balance` | `{balance: "100.00", currency: "USD"}` |
| `refill` | `/api/v2` | POST | `action=refill`, `order` | `{refill: "true"}` |
| `cancel` | `/api/v2` | POST | `action=cancel`, `order` | `{cancel: "true"}` |

### 4.2 SMM Service Categories (from PerfectPanel)

- Instagram: Followers, Likes, Views, Comments, Reels, Saves
- Facebook: Page Likes, Post Likes, Views, Shares, Comments
- YouTube: Views, Subscribers, Likes, Comments, Watch Time
- TikTok: Followers, Views, Likes, Shares, Comments
- Twitter/X: Followers, Retweets, Likes, Views, Impressions
- LinkedIn: Connections, Followers, Likes, Shares
- Spotify: Plays, Followers, Saves, Playlist Followers
- SoundCloud: Plays, Followers, Likes, Reposts
- Telegram: Members, Views, Votes, Reactions
- Discord: Members, Server Boosts
- SEO: Backlinks, Traffic, Signals
- Website: Traffic, Visit Duration, Bounce Rate

---

## 5. Email Providers (5 Providers)

| Provider | Category | Status | Capabilities | Configuration | Templates | Tracking | Webhooks |
|----------|----------|--------|--------------|---------------|-----------|----------|----------|
| **SMTP** | email | ✅ Built-in | Raw SMTP, TLS/SSL, Auth | `host`, `port`, `user`, `pass`, `from`, `secure` | ✅ Custom | ❌ | ❌ |
| **SendGrid** | email | ✅ Core | Transactional, Marketing, Templates, Suppression | `api_key`, `from_email`, `from_name` | ✅ Dynamic | ✅ Open/Click | ✅ Event |
| **Mailgun** | email | ✅ Core | Transactional, Templates, Suppression, Routing | `api_key`, `domain`, `from` | ✅ Template | ✅ Open/Click | ✅ Webhook |
| **Amazon SES** | email | ✅ Core | High-volume, Templates, Configuration Sets | `access_key`, `secret_key`, `region`, `from` | ✅ Template | ✅ Open/Click | ✅ SNS |
| **Mailchimp** | email | ✅ Core | Marketing, Automation, Audiences, Templates | `api_key`, `server_prefix`, `from` | ✅ Template | ✅ Open/Click | ✅ Webhook |

### 5.1 Email Configuration Schema

```json
{
  "smtp": {
    "host": "smtp.example.com",
    "port": 587,
    "secure": false,
    "user": "noreply@example.com",
    "pass": "xxx...",
    "from": "WebServicers <noreply@example.com>"
  },
  "sendgrid": {
    "apiKey": "SG.xxx...",
    "fromEmail": "noreply@example.com",
    "fromName": "WebServicers"
  }
}
```

---

## 6. SMS/OTP Providers (2 Providers)

| Provider | Category | Status | Capabilities | Configuration | Countries | Templates | Webhooks |
|----------|----------|--------|--------------|---------------|-----------|-----------|----------|
| **Twilio** | sms | ✅ Core | SMS, MMS, WhatsApp, Verify, Lookup | `account_sid`, `auth_token`, `from_number`, `messaging_service_sid` | 180+ | ✅ | ✅ Status |
| **Vonage** | sms | ✅ Core | SMS, Verify, Number Insight | `api_key`, `api_secret`, `from`, `signature_secret` | 190+ | ✅ | ✅ Delivery |

### 6.1 SMS Configuration Schema

```json
{
  "twilio": {
    "accountSid": "ACxxx...",
    "authToken": "xxx...",
    "fromNumber": "+15551234567",
    "messagingServiceSid": "MGxxx..."
  },
  "vonage": {
    "apiKey": "xxx...",
    "apiSecret": "xxx...",
    "from": "WebServicers",
    "signatureSecret": "xxx..."
  }
}
```

---

## 7. Storage Providers (5 Providers)

| Provider | Category | Status | Capabilities | Configuration | CDN | Signed URLs | Multipart |
|----------|----------|--------|--------------|---------------|-----|-------------|-----------|
| **Local** | storage | ✅ Built-in | Filesystem, Basic auth | `path` (relative to storage/) | ❌ | ❌ | ❌ |
| **Cloudflare R2** | storage | ✅ Core | S3-compatible, Zero egress, Global | `account_id`, `access_key`, `secret_key`, `bucket`, `public_url` | ✅ Workers | ✅ | ✅ |
| **Amazon S3** | storage | ✅ Core | Full S3, Versioning, Lifecycle | `access_key`, `secret_key`, `region`, `bucket`, `endpoint` | ✅ CloudFront | ✅ | ✅ |
| **FTP** | storage | ✅ Legacy | File transfer, Passive mode | `host`, `port`, `user`, `pass`, `path`, `passive` | ❌ | ❌ | ❌ |
| **SFTP** | storage | ✅ Legacy | Secure file transfer | `host`, `port`, `user`, `pass`/`key`, `path` | ❌ | ❌ | ❌ |

### 7.1 Storage Configuration Schema

```json
{
  "local": {
    "driver": "local",
    "path": "storage/uploads"
  },
  "r2": {
    "driver": "s3",
    "accountId": "xxx...",
    "accessKeyId": "xxx...",
    "secretAccessKey": "xxx...",
    "bucket": "webservicers-uploads",
    "region": "auto",
    "endpoint": "https://xxx.r2.cloudflarestorage.com",
    "publicUrl": "https://cdn.webservicers.com"
  }
}
```

---

## 8. CAPTCHA Providers (3 Providers)

| Provider | Category | Status | Types | Configuration | Invisible | Enterprise |
|----------|----------|--------|-------|---------------|-----------|------------|
| **Google reCAPTCHA** | captcha | ✅ Core | v2 Checkbox, v2 Invisible, v3 Score | `site_key`, `secret_key`, `version` | ✅ v2/v3 | ✅ |
| **Cloudflare Turnstile** | captcha | ✅ Core | Managed, Non-interactive, Invisible | `site_key`, `secret_key` | ✅ | ✅ Free |
| **hCaptcha** | captcha | ✅ Core | Checkbox, Invisible, Enterprise | `site_key`, `secret_key`, `enterprise` | ✅ | ✅ |

### 8.1 CAPTCHA Configuration Schema

```json
{
  "recaptcha": {
    "siteKey": "6Lc...",
    "secretKey": "6Lc...",
    "version": "v3",
    "scoreThreshold": 0.5
  },
  "turnstile": {
    "siteKey": "0x4...",
    "secretKey": "0x4..."
  }
}
```

---

## 9. Push Notifications (2 Providers)

| Provider | Category | Status | Capabilities | Configuration | Platforms | Segments |
|----------|----------|--------|--------------|---------------|-----------|----------|
| **Built-in** | push | ✅ Core | Web Push (VAPID), In-app | `vapid_public_key`, `vapid_private_key`, `vapid_subject` | Web | ✅ |
| **OneSignal** | push | ✅ Core | Web, iOS, Android, Email, SMS | `app_id`, `api_key`, `user_auth_key` | All | ✅ |

### 9.1 Push Configuration Schema

```json
{
  "builtin": {
    "vapidPublicKey": "BJx...",
    "vapidPrivateKey": "xxx...",
    "vapidSubject": "mailto:admin@webservicers.com"
  },
  "onesignal": {
    "appId": "xxx...",
    "apiKey": "xxx...",
    "userAuthKey": "xxx..."
  }
}
```

---

## 10. Analytics Providers (3 Providers)

| Provider | Category | Status | Capabilities | Configuration | Events | Ecommerce |
|----------|----------|--------|--------------|---------------|--------|-----------|
| **Google Analytics 4** | analytics | ✅ Core | Events, Ecommerce, Audiences, Attribution | `measurement_id`, `api_secret` | ✅ | ✅ GA4 |
| **Google Tag Manager** | analytics | ✅ Core | Tags, Triggers, Variables, Data Layer | `container_id` | ✅ | Via GA4 |
| **Google Search Console** | analytics | ✅ Core | Search Performance, Indexing, Sitemaps | `site_url`, `service_account_key` | ✅ | ❌ |

---

## 11. Domain Registrars (5+ Providers, Capability-Based)

| Provider | Category | Status | Capabilities | Configuration | TLDs | Webhooks |
|----------|----------|--------|--------------|---------------|------|----------|
| **cPanel UAPI** | registrar | ✅ Native | Register, Transfer, Renew, DNS, NS, Contacts, Sync | `server_url`, `api_token` | All cPanel | ❌ |
| **GoDaddy** | registrar | ✅ Adapter | Availability, Register, Transfer, Renew, DNS, NS, Contacts, Privacy | `api_key`, `api_secret`, `shopper_id`, `test` | 500+ | ✅ |
| **Namecheap** | registrar | ✅ Adapter | Availability, Register, Transfer, Renew, DNS, NS, Contacts, WhoisGuard | `api_user`, `api_key`, `username`, `sandbox` | 400+ | ❌ |
| **eNom** | registrar | ✅ Adapter | Availability, Register, Transfer, Renew, DNS, NS, Contacts, Privacy | `uid`, `pw`, `test` | 300+ | ✅ |
| **ResellerClub** | registrar | ✅ Adapter | Availability, Register, Transfer, Renew, DNS, NS, Contacts, Privacy | `api_key`, `username`, `test` | 500+ | ✅ |

### 11.1 Registrar Capability Matrix

| Capability | cPanel UAPI | GoDaddy | Namecheap | eNom | ResellerClub |
|------------|-------------|---------|-----------|------|--------------|
| Availability Check | ✅ | ✅ | ✅ | ✅ | ✅ |
| Registration | ✅ | ✅ | ✅ | ✅ | ✅ |
| Transfer | ✅ | ✅ | ✅ | ✅ | ✅ |
| Renewal | ✅ | ✅ | ✅ | ✅ | ✅ |
| DNS Management | ✅ | ✅ | ✅ | ✅ | ✅ |
| Nameservers | ✅ | ✅ | ✅ | ✅ | ✅ |
| Contacts | ✅ | ✅ | ✅ | ✅ | ✅ |
| EPP/Auth Codes | ✅ | ✅ | ✅ | ✅ | ✅ |
| Domain Sync | ✅ | ✅ | ✅ | ✅ | ✅ |
| Privacy/WhoisGuard | ❌ | ✅ | ✅ | ✅ | ✅ |
| Webhooks | ❌ | ✅ | ❌ | ✅ | ✅ |

---

## 12. Hosting/Server Providers (cPanel UAPI + Extensible)

| Provider | Category | Status | Capabilities | Configuration |
|----------|----------|--------|--------------|---------------|
| **cPanel UAPI** | hosting | ✅ Native | Create Account, List Accounts, Suspend/Unsuspend, Change Password, Modify Package, DNS, SSL, Subdomains, Databases, Cron, File Manager | `server_url`, `username`, `api_token` |
| **Custom (Extensible)** | hosting | 🔧 Adapter | Same interface | Adapter pattern |

### 12.1 cPanel UAPI Operations Used

| Operation | UAPI Module/Function | Purpose |
|-----------|---------------------|---------|
| Create Account | `Whm::createacct` | Provision new hosting |
| List Accounts | `Whm::listaccts` | Sync account list |
| Suspend | `Whm::suspendacct` | Non-payment/abuse |
| Unsuspend | `Whm::unsuspendacct` | Payment received |
| Change Package | `Whm::changepackage` | Upgrade/downgrade |
| Change Password | `UserManager::create_user` + `Passwd::change_password` | Credential reset |
| DNS Zone | `Dns::add_zone`, `Dns::add_record` | DNS management |
| SSL | `SSL::install_ssl`, `SSL::fetch_certificates` | Certificate management |
| Subdomains | `SubDomain::add_subdomain` | Subdomain creation |
| Databases | `Mysql::create_database`, `Mysql::create_user` | DB provisioning |
| WordPress | `WPToolkit::install` (if available) | WP installation |

---

## 13. Integration Hub Configuration Schema

### 13.1 Integration Model (Prisma)

```prisma
model Integration {
  id            String   @id @default(cuid())
  category      String   // 'payment', 'seo', 'ai', 'email', 'sms', 'storage', 'captcha', 'push', 'analytics', 'registrar', 'hosting'
  provider      String   // 'stripe', 'dataforseo', 'openai', 'sendgrid', etc.
  enabled       Boolean  @default(false)
  configEnc     String?  @db.Text  // AES-256-GCM encrypted JSON
  priority      Int      @default(1) // Failover ordering
  lastTestedAt  DateTime?
  healthStatus  String   @default("UNKNOWN") // 'HEALTHY', 'DEGRADED', 'DOWN'
  errorLog      String?  @db.Text
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  @@unique([category, provider])
  @@index([category, enabled])
}
```

### 13.2 Vault Service (Encryption/Decryption)

```typescript
// src/server/integrations/vault.ts
const ENCRYPTION_KEY = Buffer.from(process.env.ENCRYPTION_KEY!, 'base64'); // 32 bytes

export async function encryptConfig(config: Record<string, unknown>): Promise<string> {
  const iv = crypto.randomBytes(12);
  const cipher = crypto.createCipheriv('aes-256-gcm', ENCRYPTION_KEY, iv);
  const plaintext = Buffer.from(JSON.stringify(config), 'utf8');
  const ciphertext = Buffer.concat([cipher.update(plaintext), cipher.final()]);
  const authTag = cipher.getAuthTag();
  return Buffer.concat([iv, ciphertext, authTag]).toString('base64');
}

export async function decryptConfig(encrypted: string): Promise<Record<string, unknown>> {
  const data = Buffer.from(encrypted, 'base64');
  const iv = data.subarray(0, 12);
  const authTag = data.subarray(data.length - 16);
  const ciphertext = data.subarray(12, data.length - 16);
  const decipher = crypto.createDecipheriv('aes-256-gcm', ENCRYPTION_KEY, iv);
  decipher.setAuthTag(authTag);
  const plaintext = Buffer.concat([decipher.update(ciphertext), decipher.final()]);
  return JSON.parse(plaintext.toString('utf8'));
}
```

---

## 14. Development vs Production Integration Matrix

| Integration | Development | Production | Mock Available |
|-------------|-------------|------------|----------------|
| Stripe | Test keys | Live keys | ✅ Stripe CLI |
| PayPal | Sandbox | Live | ✅ Sandbox |
| Razorpay | Test keys | Live keys | ✅ Test mode |
| PayU | Test env | Live | ✅ Test env |
| Cashfree | Sandbox | Live | ✅ Sandbox |
| CoinPayments | Test coins | Live | ❌ |
| Wallet | Internal | Internal | N/A |
| Bank Manual | Internal | Internal | N/A |
| SE Ranking | Mock | Live | ✅ Mock |
| DataForSEO | Mock | Live | ✅ Mock |
| Mangools | Mock | Live | ✅ Mock |
| Serper | Mock | Live | ✅ Mock |
| Semrush | Mock | Live | ❌ |
| Ahrefs | Mock | Live | ❌ |
| Gemini | Mock | Live | ✅ Mock |
| OpenAI | Mock | Live | ✅ Mock |
| Anthropic | Mock | Live | ✅ Mock |
| Grok | Mock | Live | ✅ Mock |
| Mistral | Mock | Live | ✅ Mock |
| Groq | Mock | Live | ✅ Mock |
| PerfectPanel | Mock | Live | ✅ Mock |
| SMTP | Mailhog/Ethereal | Real | ✅ |
| SendGrid | Test API | Live | ✅ |
| Twilio | Test credentials | Live | ✅ |
| Local Storage | Local | Local/S3 | N/A |
| R2/S3 | Test bucket | Production | ✅ MinIO |

---

## 15. Integration Health Monitoring

### 15.1 Health Check Endpoints

```typescript
// Performed by cron job every 5 minutes
async function checkIntegrationHealth(integration: Integration) {
  try {
    const result = await testIntegrationConnection(integration.category, integration.provider);
    await db.integration.update({
      where: { id: integration.id },
      data: {
        healthStatus: result.success ? 'HEALTHY' : 'DEGRADED',
        lastTestedAt: new Date(),
        errorLog: result.error ?? null,
      },
    });
  } catch (error) {
    await db.integration.update({
      where: { id: integration.id },
      data: {
        healthStatus: 'DOWN',
        lastTestedAt: new Date(),
        errorLog: error.message,
      },
    });
  }
}
```

### 15.2 Health Status Display (Admin UI)

| Status | Icon | Color | Meaning |
|--------|------|-------|---------|
| `HEALTHY` | ✅ Check | Green | Last test successful |
| `DEGRADED` | ⚠️ Warning | Yellow | Partial functionality |
| `DOWN` | ❌ Error | Red | Connection failed |
| `UNKNOWN` | ❓ Help | Gray | Never tested |

---

## 16. Credential Rotation Procedure

### 16.1 Rotation Workflow (Admin UI)

1. **Navigate to** `/admin/integrations/[id]`
2. **Click "Rotate Credentials"**
3. **Enter new credentials** (validated via connection test)
4. **System encrypts and stores** new config
5. **Old credentials invalidated** immediately
6. **Audit log entry** created with actor, timestamp
7. **Health check triggered** automatically

### 16.2 Emergency Revocation

```typescript
// Disable integration instantly
await db.integration.update({
  where: { id: integrationId },
  data: { enabled: false, healthStatus: 'REVOKED' },
});
```

---

*Integration matrix completed: 2026-12-01*
*30+ providers across 13 categories documented*
*All managed via centralized Integration Hub with encrypted credentials*
*Ready for Phase 4 implementation*