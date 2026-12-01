# CPANEL_DEPLOYMENT_PLAN.md — cPanel/CloudLinux/LiteSpeed Deployment Strategy
## WebServicers Platform — Production Deployment Architecture

---

## 1. Deployment Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         cPanel Shared Hosting Environment                     │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Phusion Passenger / LiteSpeed                       │    │
│  │  • Node.js Application Manager                                        │    │
│  │  • Dynamic PORT assignment via process.env.PORT                      │    │
│  │  • Worker process management                                         │    │
│  │  • Graceful reload via tmp/restart.txt                               │    │
│  └─────────────────────────────┬────────────────────────────────────────┘    │
│                                │                                             │
│                                ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Single Node.js Process                             │    │
│  │  ┌─────────────────────────────────────────────────────────────────┐  │    │
│  │  │                    Next.js 15 App Router                          │  │    │
│  │  │  • Server-side rendering (SSR)                                   │  │    │
│  │  │  • Static Site Generation (SSG)                                  │  │    │
│  │  │  • API Routes (/api/*)                                           │  │    │
│  │  │  • Middleware (auth, RBAC, rate limiting)                        │  │    │
│  │  │  • Image Optimization                                            │  │    │
│  │  └─────────────────────────────────────────────────────────────────┘  │    │
│  │  ┌─────────────────────────────────────────────────────────────────┐  │    │
│  │  │                    Server Modules                                 │  │    │
│  │  │  • Authentication & Sessions                                     │  │    │
│  │  │  • Payment Gateway Registry (8 providers)                        │  │    │
│  │  │  • SEO Provider Waterfall (6 providers)                          │  │    │
│  │  │  • SMM PerfectPanel Adapter                                      │  │    │
│  │  │  • AI Multi-Provider Orchestration                               │  │    │
│  │  │  • Integration Vault (encrypted credentials)                     │  │    │
│  │  │  • Job Queue Worker (DB-backed)                                  │  │    │
│  │  │  • Automated Update Runner                                       │  │    │
│  │  │  • Backup Manager                                                │  │    │
│  │  └─────────────────────────────────────────────────────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                │                                             │
│           ┌────────────────────┼────────────────────┐                      │
│           ▼                    ▼                    ▼                      │
│  ┌───────────────┐    ┌───────────────┐    ┌───────────────┐              │
│  │  MariaDB/     │    │  File Storage │    │  External     │              │
│  │  MySQL        │    │  (Local/S3)   │    │  APIs         │              │
│  │  • 47 tables  │    │  • Uploads    │    │  • Payments   │              │
│  │  • JobQueue   │    │  • Backups    │    │  • SEO        │              │
│  │  • AuditLog   │    │  • Logs       │    │  • AI         │              │
│  └───────────────┘    └───────────────┘    └───────────────┘              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. cPanel Requirements Verification

### 2.1 Verified Compatible Features

| Feature | cPanel Support | Notes |
|---------|----------------|-------|
| **Node.js App Manager** | ✅ Full | Creates Passenger app, manages versions |
| **Node.js 20/22 LTS** | ✅ Available | Select in Node.js Selector |
| **Phusion Passenger** | ✅ Built-in | Automatic process management |
| **LiteSpeed (LSWS)** | ✅ Compatible | Better performance than Apache |
| **MariaDB 10.6+ / MySQL 8.0+** | ✅ Standard | Via MySQL Databases |
| **Cron Jobs** | ✅ Full | Standard cPanel cron |
| **SSH/SFTP** | ✅ Standard | For deployment & maintenance |
| **File Manager** | ✅ Standard | ZIP upload/extract |
| **SSL/TLS** | ✅ AutoSSL | Let's Encrypt integration |
| **Environment Variables** | ✅ Via .env | In app root |

### 2.2 Confirmed Limitations (Must Work Around)

| Limitation | Workaround |
|------------|------------|
| No root/WHM access | All config via cPanel UI or `.htaccess` |
| No arbitrary ports | Use `process.env.PORT` only |
| No Redis | Database-backed `JobQueue` + cron |
| No permanent daemons | Cron-triggered workers |
| No Docker | Pre-built deployment ZIP |
| No systemd | Passenger manages processes |
| CPU/Memory limits (CloudLinux) | Efficient queries, batch jobs, caching |
| Execution time limits (60-120s) | Async jobs for long operations |

---

## 3. Directory Structure on cPanel

```
/home/username/
├── app/                          # Application root (Node.js App root)
│   ├── .env                      # Production environment (git-ignored)
│   ├── .htaccess                 # LiteSpeed/Passenger config
│   ├── server.js                 # Entry point (reads process.env.PORT)
│   ├── package.json              # Production dependencies only
│   ├── package-lock.json
│   ├── .next/                    # Next.js build output
│   │   ├── server/               # Server bundles
│   │   ├── static/               # Static assets
│   │   └── required-server-files.json
│   ├── prisma/
│   │   ├── schema.prisma         # Schema for migrations
│   │   └── migrations/           # Migration history
│   ├── public/                   # Static files served directly
│   ├── storage/                  # Shared persistent storage
│   │   ├── uploads/              # User uploads
│   │   ├── backups/              # System backups
│   │   ├── logs/                 # Application logs
│   │   └── payment-modules/      # Custom payment ZIP modules
│   ├── releases/                 # Update releases (for OTA)
│   ├── updater/
│   │   ├── keys/                 # Ed25519 public keys
│   │   └── runner.cjs            # Update runner
│   ├── tmp/                      # Temporary files
│   │   └── restart.txt           # Touch to trigger Passenger reload
│   └── scripts/
│       └── cpanel-cron.mjs       # Cron entry point
├── shared/                       # Persistent across deployments (symlinked)
│   └── .env -> ../app/.env       # Shared environment
└── logs/                         # cPanel/Passenger logs
    └── cpanel_error.log
```

---

## 4. Deployment Package Creation

### 4.1 Build Process (Local/CI)

```bash
# 1. Install dependencies
npm ci --production=false

# 2. Generate Prisma Client
npx prisma generate

# 3. Build Next.js (production)
npm run build

# 4. Prune dev dependencies
npm prune --production

# 5. Create deployment ZIP
# Includes: .next/, prisma/, public/, server.js, package.json, 
#           package-lock.json, scripts/, updater/, .htaccess
# Excludes: node_modules/, .git/, .env*, storage/, releases/, tmp/
```

### 4.2 Deployment ZIP Contents

```
webservicers-deploy.zip
├── .htaccess
├── server.js
├── package.json
├── package-lock.json
├── .next/                    # ~200MB pre-built
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── public/
├── scripts/
│   └── cpanel-cron.mjs
├── updater/
│   ├── keys/
│   │   └── release-pubkey.pem
│   └── runner.cjs
└── README_DEPLOY.md
```

### 4.3 Automated Build Script

```javascript
// scripts/build-cpanel-zip.mjs
import { createWriteStream } from 'fs';
import { archiver } from 'archiver';
import { glob } from 'glob';

const output = createWriteStream('webservicers-deploy.zip');
const archive = archiver('zip', { zlib: { level: 9 } });

archive.pipe(output);

const includePatterns = [
  '.htaccess',
  'server.js',
  'package.json',
  'package-lock.json',
  '.next/**',
  'prisma/**',
  'public/**',
  'scripts/**',
  'updater/**',
];

for (const pattern of includePatterns) {
  const files = await glob(pattern, { dot: true });
  for (const file of files) {
    archive.file(file, { name: file });
  }
}

await archive.finalize();
console.log(`Deployment ZIP created: ${archive.pointer()} bytes`);
```

---

## 5. cPanel Node.js App Configuration

### 5.1 Setup Steps

1. **Log in to cPanel**
2. **Open "Setup Node.js App"** (or "Node.js Selector")
3. **Click "Create Application"**
4. **Configure:**
   ```
   Node.js version:     22.x (LTS) or 20.x (LTS)
   Application mode:    Production
   Application root:    your-subdomain-folder (e.g., dash.webservicers.com)
   Application URL:     https://your-subdomain.yourdomain.com
   Application startup file: server.js
   ```
5. **Click "Create"**
6. **Environment Variables tab:** Add all from `.env.example` (see Section 7)
7. **Click "Save" then "Restart"**

### 5.2 Required `.htaccess` for LiteSpeed/Passenger

```apache
# .htaccess (in application root)
# Disable directory browsing
Options -Indexes

# LiteSpeed Cache Control
<IfModule LiteSpeed>
  CacheDisable public /
  RewriteEngine On
  # Pass through to Passenger
  RewriteRule ^(.*)$ - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
</IfModule>

# Security Headers
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-XSS-Protection "1; mode=block"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"

# HSTS (enable after SSL verified)
# Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains" env=HTTPS

# Compression
<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/css text/javascript application/javascript application/json
</IfModule>

# Cache static assets
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/svg+xml "access plus 1 year"
  ExpiresByType image/webp "access plus 1 year"
  ExpiresByType image/png "access plus 1 year"
  ExpiresByType image/jpeg "access plus 1 year"
  ExpiresByType text/css "access plus 1 month"
  ExpiresByType application/javascript "access plus 1 month"
  ExpiresByType application/json "access plus 1 hour"
</IfModule>

# Next.js static files
RewriteEngine On
RewriteRule ^_next/static/(.*)$ .next/static/$1 [L]
RewriteRule ^_next/image/(.*)$ .next/image/$1 [L]

# Pass all other requests to Node.js (Passenger handles this automatically)
# But ensure proper headers
<IfModule mod_headers.c>
  Header set X-Powered-By "WebServicers"
</IfModule>
```

---

## 6. Database Setup on cPanel

### 6.1 Create Database

1. **cPanel → MySQL Databases**
2. **Create Database:** `webservicers_prod` (cPanel prefixes: `username_webservicers_prod`)
3. **Create User:** `ws_admin` + strong password
4. **Add User to Database:** Check **ALL PRIVILEGES**
5. **Note:** Database name, username, password, host (`localhost`), port (`3306`)

### 6.2 Run Migrations

```bash
# Via SSH (preferred)
cd /home/username/app
npx prisma migrate deploy

# Or via installer UI at /install
# Step 2: Database Setup → Test Connection & Install Tables
```

### 6.3 Connection String Format

```env
DATABASE_URL="mysql://username:password@localhost:3306/username_webservicers_prod?connection_limit=10&pool_timeout=20"
```

---

## 7. Environment Variables (Production)

### 7.1 Required Variables

```env
# Application
NODE_ENV=production
NEXT_TELEMETRY_DISABLED=1
APP_URL=https://dash.webservicers.com
APP_NAME=WebServicers

# Database
DATABASE_URL=mysql://user:pass@localhost:3306/dbname

# Authentication
ENCRYPTION_KEY=base64-encoded-32-byte-key  # For AES-256-GCM
JWT_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----...  # RS256 for JWT
JWT_PUBLIC_KEY=-----BEGIN PUBLIC KEY-----...
SESSION_SECRET=random-64-char-string
SESSION_MAX_AGE=900000  # 15 minutes in ms

# OAuth (configure in Integration Hub after install)
# GOOGLE_CLIENT_ID=
# GOOGLE_CLIENT_SECRET=
# MICROSOFT_CLIENT_ID=
# MICROSOFT_CLIENT_SECRET=
# GITHUB_CLIENT_ID=
# GITHUB_CLIENT_SECRET=

# Email (configure in Integration Hub)
# SMTP_HOST=
# SMTP_PORT=587
# SMTP_USER=
# SMTP_PASS=
# SMTP_FROM=noreply@webservicers.com

# Payment Gateways (configure in Integration Hub)
# STRIPE_SECRET_KEY=
# STRIPE_WEBHOOK_SECRET=
# PAYPAL_CLIENT_ID=
# PAYPAL_CLIENT_SECRET=
# PAYPAL_SANDBOX=false
# RAZORPAY_KEY_ID=
# RAZORPAY_KEY_SECRET=
# PAYU_MERCHANT_KEY=
# PAYU_MERCHANT_SALT=
# CASHFREE_APP_ID=
# CASHFREE_SECRET_KEY=
# COINPAYMENTS_PUBLIC_KEY=
# COINPAYMENTS_PRIVATE_KEY=

# SEO Providers (configure in Integration Hub)
# DATAFORSEO_LOGIN=
# DATAFORSEO_PASSWORD=
# SERANKING_API_KEY=
# MANGOOLS_API_KEY=
# SERPER_API_KEY=
# SEMRUSH_API_KEY=
# AHREFS_API_KEY=

# AI Providers (configure in Integration Hub)
# OPENAI_API_KEY=
# ANTHROPIC_API_KEY=
# GEMINI_API_KEY=
# GROK_API_KEY=
# MISTRAL_API_KEY=
# GROQ_API_KEY=

# SMM Provider
# PERFECTPANEL_API_URL=
# PERFECTPANEL_API_KEY=

# Storage
# STORAGE_DRIVER=local  # or s3, r2
# AWS_S3_BUCKET=
# AWS_S3_REGION=
# AWS_ACCESS_KEY_ID=
# AWS_SECRET_ACCESS_KEY=
# AWS_S3_ENDPOINT=  # For R2

# Domain Registrars (configure in Integration Hub)
# GODADDY_API_KEY=
# GODADDY_API_SECRET=
# NAMECHEAP_API_USER=
# NAMECHEAP_API_KEY=

# Hosting (cPanel UAPI)
# CPANEL_UAPI_URL=https://server:2083/execute
# CPANEL_UAPI_TOKEN=

# Monitoring
# SENTRY_DSN=
# LOG_LEVEL=info
```

### 7.2 Generating Secure Keys

```bash
# ENCRYPTION_KEY (32 bytes = 256 bits)
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"

# JWT Keys (RS256)
openssl genrsa -out jwt-private.pem 2048
openssl rsa -in jwt-private.pem -pubout -out jwt-public.pem

# SESSION_SECRET
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

---

## 8. Cron Job Configuration

### 8.1 Main Application Cron (Every Minute)

```bash
# cPanel → Cron Jobs → Add New Cron Job
# Common Setting: Once Per Minute (* * * * *)
# Command:
/usr/local/bin/node /home/username/app/scripts/cpanel-cron.mjs >/dev/null 2>&1
```

### 8.2 Updater Cron (Every 5 Minutes)

```bash
# Common Setting: Once Every 5 Minutes (*/5 * * * *)
# Command:
/usr/local/bin/node /home/username/app/updater/runner.cjs --cron >> /home/username/app/storage/logs/updater.log 2>&1
```

### 8.3 Backup Cron (Daily at 2 AM)

```bash
# Common Setting: 2:00 AM Daily (0 2 * * *)
# Command:
/usr/local/bin/node /home/username/app/scripts/backup.mjs >> /home/username/app/storage/logs/backup.log 2>&1
```

### 8.4 Log Rotation Cron (Weekly)

```bash
# Common Setting: Weekly (0 3 * * 0)
# Command:
find /home/username/app/storage/logs -name "*.log" -mtime +7 -delete
```

---

## 9. File Permissions

```bash
# Application root
chmod 755 /home/username/app
chmod 644 /home/username/app/.env
chmod 755 /home/username/app/server.js
chmod 755 /home/username/app/scripts/*.mjs
chmod 755 /home/username/app/updater/runner.cjs

# Storage directories (writable by Node.js process)
chmod 775 /home/username/app/storage
chmod 775 /home/username/app/storage/uploads
chmod 775 /home/username/app/storage/backups
chmod 775 /home/username/app/storage/logs
chmod 775 /home/username/app/storage/payment-modules

# Releases directory (for updates)
chmod 755 /home/username/app/releases

# Prisma
chmod 644 /home/username/app/prisma/schema.prisma
chmod -R 755 /home/username/app/prisma/migrations

# tmp for Passenger restart
chmod 775 /home/username/app/tmp
```

---

## 10. SSL/TLS Configuration

### 10.1 AutoSSL (Let's Encrypt via cPanel)

1. **cPanel → SSL/TLS Status**
2. **Select domain** → **Run AutoSSL**
3. **Verify** certificate issued and installed
4. **Force HTTPS** in `.htaccess` (after verified):

```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

### 10.2 HSTS Header (Add to `.htaccess` after SSL confirmed)

```apache
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" env=HTTPS
```

---

## 11. Installation Workflow

### 11.1 Automated Installer (`/install`)

```
https://your-domain.com/install
├── Step 1: Requirements Check
│   ├── Node.js version ≥ 20
│   ├── MySQL/MariaDB connection
│   ├── File permissions
│   └── PHP extensions (not required)
├── Step 2: Database Setup
│   ├── Host, Port, Database, User, Password
│   ├── Test Connection
│   └── Run Migrations (prisma migrate deploy)
├── Step 3: Super Administrator
│   ├── Name, Email, Password
│   ├── 2FA Setup (optional)
│   └── Create First User
├── Step 4: Cron & Finish
│   ├── Display cron commands
│   ├── Copy to cPanel Cron Jobs
│   ├── Lock Installer
│   └── Redirect to /admin
```

### 11.2 Post-Install Checklist

- [ ] Installer locked (`.env` has `INSTALLER_LOCKED=true`)
- [ ] Super admin can login at `/admin`
- [ ] Cron jobs added in cPanel
- [ ] SSL certificate active
- [ ] Test email sending (Integration Hub → Email → Test)
- [ ] Configure at least one payment gateway
- [ ] Configure SEO provider (or enable mock)
- [ ] Configure AI provider (or enable fallback)
- [ ] Create first product/service
- [ ] Test checkout flow

---

## 12. Zero-Downtime Deployment (Updates)

### 12.1 Automated Update Flow

```
1. Updater cron runs (every 5 min)
   ↓
2. Check GitHub releases (or S3/manual)
   ↓
3. Verify Ed25519 signature on manifest
   ↓
4. Verify SHA-256 checksum of package
   ↓
5. Compatibility checks (Node version, migration safety)
   ↓
6. Create pre-update backup (DB + files)
   ↓
7. Download & extract to releases/v1.2.3/
   ↓
8. Run migrations (prisma migrate deploy)
   ↓
9. Atomic symlink switch: current -> releases/v1.2.3
   ↓
10. Touch tmp/restart.txt (Passenger graceful reload)
    ↓
11. Health check /api/health/readiness
    ↓
12. Mark update COMPLETED or ROLLBACK on failure
```

### 12.2 Manual Update (Fallback)

```bash
# 1. Backup
cd /home/username/app
./scripts/backup.mjs --label "pre-manual-update"

# 2. Download new release
wget https://github.com/.../webservicers-v1.2.3.zip -O /tmp/update.zip

# 3. Extract to new release folder
mkdir -p releases/v1.2.3
unzip -q /tmp/update.zip -d releases/v1.2.3

# 4. Install deps & migrate
cd releases/v1.2.3
npm ci --production
npx prisma migrate deploy

# 5. Switch symlink
cd /home/username/app
ln -sfn releases/v1.2.3 current

# 6. Restart
touch tmp/restart.txt

# 7. Verify
curl -f https://your-domain.com/api/health/readiness
```

---

## 13. Monitoring & Troubleshooting

### 13.1 Health Endpoints

| Endpoint | Purpose | Expected Response |
|----------|---------|-------------------|
| `/api/health/liveness` | Process alive | `{"status":"ok"}` |
| `/api/health/readiness` | DB, queue, integrations | `{"status":"ready","checks":{...}}` |
| `/api/health` | Detailed status | Full system status (admin only) |

### 13.2 Log Locations

| Log | Location | Rotation |
|-----|----------|----------|
| Application | `storage/logs/app.log` | Daily, 30 days |
| Updater | `storage/logs/updater.log` | Daily, 30 days |
| Backup | `storage/logs/backup.log` | Daily, 30 days |
| Cron | `storage/logs/cron.log` | Daily, 30 days |
| Passenger | `logs/cpanel_error.log` | cPanel managed |
| Nginx/LiteSpeed | `/usr/local/lsws/logs/` | Server managed |

### 13.3 Common Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| `503 Service Unavailable` | Passenger not started | Restart Node.js app in cPanel |
| `Database connection failed` | Wrong credentials/host | Verify `.env` DATABASE_URL |
| `Prisma migration failed` | Schema drift | `prisma migrate resolve --applied` |
| `Cron not running` | Wrong path/node binary | Use full `/usr/local/bin/node` path |
| `File upload fails` | Permissions/storage full | Check `storage/uploads` permissions |
| `SSL certificate error` | AutoSSL failed | Run AutoSSL manually in cPanel |
| `Update stuck` | Previous update incomplete | Check `update_jobs` table, manual rollback |
| `Out of memory` | CloudLinux limit | Optimize queries, reduce batch sizes |

---

## 14. Performance Optimization for Shared Hosting

### 14.1 Next.js Config Optimizations

```javascript
// next.config.mjs
export default {
  output: 'standalone',           // Smaller deployment
  compress: true,                 // gzip compression
  poweredByHeader: false,         // Remove X-Powered-By
  reactStrictMode: true,
  swcMinify: true,
  images: {
    formats: ['image/webp', 'image/avif'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
  },
  experimental: {
    serverActions: { bodySizeLimit: '2mb' },
  },
};
```

### 14.2 Database Connection Pooling

```env
# In DATABASE_URL
connection_limit=10
pool_timeout=20
```

### 14.3 Caching Strategy

| Layer | Implementation |
|-------|----------------|
| **Browser** | `Cache-Control` headers via `.htaccess` |
| **CDN** | Cloudflare (if used) for static assets |
| **Application** | `SeoResultCache` table for SEO API responses |
| **Database** | MySQL query cache (if enabled) |
| **API Responses** | `stale-while-revalidate` for GET endpoints |

---

## 15. Security Hardening Checklist

- [ ] `.env` file permissions `640` (not world-readable)
- [ ] `ENCRYPTION_KEY` generated and stored only in `.env`
- [ ] JWT keys generated (RS256), private key only in `.env`
- [ ] All integration credentials stored in encrypted `Integration.config_enc`
- [ ] HTTPS enforced via `.htaccess` redirect
- [ ] HSTS header enabled
- [ ] Security headers in `.htaccess` (CSP, X-Frame-Options, etc.)
- [ ] Rate limiting on auth endpoints (middleware)
- [ ] Webhook signature verification on all payment gateways
- [ ] File upload validation (type, size, malware scan if possible)
- [ ] Admin panel on separate subdomain (optional but recommended)
- [ ] Installer locked after setup
- [ ] Backup encryption enabled
- [ ] Update signature verification (Ed25519) enforced
- [ ] Audit logging enabled for all sensitive actions

---

## 16. Rollback Procedure

### 16.1 Application Rollback

```bash
# 1. Identify previous release
ls -la /home/username/app/releases/

# 2. Switch symlink
cd /home/username/app
ln -sfn releases/v1.2.2 current

# 3. Restart
touch tmp/restart.txt

# 4. If DB migrated, restore DB backup
# (Run restore script from backup)
```

### 16.2 Database Rollback

```bash
# 1. Stop app
touch /home/username/app/tmp/maintenance.txt

# 2. Restore from backup
gunzip < /home/username/app/storage/backups/db-2026-01-15.sql.gz | mysql -u user -p dbname

# 3. Restart app
rm /home/username/app/tmp/maintenance.txt
touch /home/username/app/tmp/restart.txt
```

---

## 17. Disaster Recovery Plan

| Scenario | RTO | RPO | Procedure |
|----------|-----|-----|-----------|
| Server hardware failure | 2 hours | 24 hours | Restore from S3/R2 backup to new cPanel account |
| Database corruption | 30 min | 1 hour | Restore latest DB dump + replay binlog if available |
| Accidental data deletion | 15 min | 1 hour | Restore specific tables from backup |
| Ransomware/encryption | 4 hours | 24 hours | Full restore from offline/immutable backup |
| DNS/hostname change | 1 hour | 0 | Update `APP_URL`, SSL, DNS records |

---

## 18. Cost Estimation (cPanel Hosting)

| Resource | Typical Shared Plan | Recommended |
|----------|---------------------|-------------|
| CPU | 2-4 vCPU | 4 vCPU (CloudLinux) |
| RAM | 2-4 GB | 4 GB minimum |
| Disk | 50-100 GB SSD | 100 GB NVMe |
| Bandwidth | Unmetered | Unmetered |
| Node.js | Included | Included |
| MariaDB | Included | Included |
| Backups | Daily (host) | Daily + S3/R2 |
| **Monthly Cost** | **$15-40** | **$30-60** |

---

*Deployment plan completed: 2026-12-01*
*Based on verified reference implementation and cPanel documentation*
*Ready for production deployment upon Phase 6 completion*