# DATABASE_DESIGN.md — MySQL/MariaDB Schema Design
## WebServicers Platform — Complete Database Architecture

---

## Overview

This document specifies the complete database schema for the WebServicers platform, designed for **MySQL 8.0+ / MariaDB 10.6+** with Prisma ORM. The schema contains **47 models** organized into 8 logical domains.

**Design Principles:**
- `BigInt` for all monetary values (cents) — no floating point
- `cuid()` for primary keys — short, collision-resistant, URL-safe
- Explicit `@@map` for table names — avoids Prisma naming conventions
- Enum types for status fields — data integrity
- JSON for flexible metadata — avoids schema migrations
- Comprehensive indexing on foreign keys and query patterns
- Soft deletes via status enums — audit trail preservation
- `updatedAt` on all models — optimistic locking support

---

## 1. Schema Overview

### 1.1 Domain Model Count

| Domain | Models | Tables |
|--------|--------|--------|
| Identity & Auth | 7 | 7 |
| Products & Orders | 8 | 8 |
| Billing & Finance | 8 | 8 |
| CRM & Support | 9 | 9 |
| SMM Panel | 3 | 3 |
| SEO Suite | 16 | 16 |
| System Infrastructure | 8 | 8 |
| Automated Updates & Backup | 4 | 4 |
| **Total** | **47** | **47** |

### 1.2 Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Tables | `snake_case`, plural | `users`, `client_services` |
| Columns | `snake_case` | `created_at`, `price_cents` |
| Primary Keys | `id` (cuid) | `id` |
| Foreign Keys | `{model}_id` | `user_id`, `product_id` |
| Indexes | `{table}_{column(s)}_idx` | `users_email_idx` |
| Enums | `PascalCase` | `UserRole`, `OrderStatus` |
| JSON columns | `{name}_json` | `brief_json`, `metadata_json` |

---

## 2. Identity & Auth (7 Models)

### 2.1 User
```sql
CREATE TABLE users (
  id CHAR(25) PRIMARY KEY,                    -- cuid()
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(255),                 -- bcrypt/argon2
  role ENUM('USER','ADMIN','STAFF') DEFAULT 'USER',
  role_group_id CHAR(25),                     -- FK roles.id
  department_id CHAR(25),                     -- FK departments.id
  trust_score INT DEFAULT 0,
  support_pin VARCHAR(10),
  kyc_status ENUM('NONE','PENDING','VERIFIED','REJECTED') DEFAULT 'NONE',
  two_factor_secret VARCHAR(255),
  two_factor_enabled BOOLEAN DEFAULT FALSE,
  status ENUM('ACTIVE','SUSPENDED','BANNED') DEFAULT 'ACTIVE',
  email_verified_at DATETIME,
  last_login_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_users_role_group (role_group_id),
  INDEX idx_users_department (department_id),
  FOREIGN KEY (role_group_id) REFERENCES roles(id) ON DELETE SET NULL,
  FOREIGN KEY (department_id) REFERENCES departments(id) ON DELETE SET NULL
);
```

### 2.2 OAuthAccount
```sql
CREATE TABLE oauth_accounts (
  id CHAR(25) PRIMARY KEY,
  user_id CHAR(25) NOT NULL,
  provider VARCHAR(50) NOT NULL,              -- 'google', 'microsoft', 'github'
  provider_account_id VARCHAR(255) NOT NULL,
  access_token_enc TEXT,                      -- AES-256-GCM encrypted
  refresh_token_enc TEXT,
  expires_at DATETIME,
  
  UNIQUE KEY uk_oauth_provider_account (provider, provider_account_id),
  INDEX idx_oauth_user (user_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### 2.3 Session
```sql
CREATE TABLE sessions (
  id CHAR(25) PRIMARY KEY,
  user_id CHAR(25) NOT NULL,
  token_hash CHAR(64) NOT NULL UNIQUE,        -- SHA-256 of session token
  ip_address VARCHAR(45),
  user_agent TEXT,
  impersonated_by_admin_id CHAR(25),
  expires_at DATETIME NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_sessions_user (user_id),
  INDEX idx_sessions_impersonated (impersonated_by_admin_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (impersonated_by_admin_id) REFERENCES users(id) ON DELETE SET NULL
);
```

### 2.4 Role
```sql
CREATE TABLE roles (
  id CHAR(25) PRIMARY KEY,
  name VARCHAR(100) NOT NULL UNIQUE,
  description TEXT,
  permissions JSON,                           -- {module: [actions]}
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 2.5 RolePermission
```sql
CREATE TABLE role_permissions (
  id CHAR(25) PRIMARY KEY,
  role_id CHAR(25) NOT NULL,
  module VARCHAR(50) NOT NULL,                -- 'orders', 'billing', 'seo', etc.
  action VARCHAR(50) NOT NULL,                -- 'read', 'create', 'update', 'delete', 'approve', 'refund', 'export', 'configure', 'execute'
  
  UNIQUE KEY uk_role_module_action (role_id, module, action),
  INDEX idx_role_permissions_role (role_id),
  FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE
);
```

### 2.6 Department
```sql
CREATE TABLE departments (
  id CHAR(25) PRIMARY KEY,
  name VARCHAR(100) NOT NULL UNIQUE,
  description TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 2.7 Currency
```sql
CREATE TABLE currencies (
  code CHAR(3) PRIMARY KEY,                   -- ISO 4217
  symbol VARCHAR(10) NOT NULL,
  name VARCHAR(100) NOT NULL,
  exchange_rate_to_usd DECIMAL(18,8) DEFAULT 1.00000000,
  enabled BOOLEAN DEFAULT TRUE,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Seed data
INSERT INTO currencies (code, symbol, name, exchange_rate_to_usd) VALUES
('USD', '$', 'US Dollar', 1.00000000),
('EUR', '€', 'Euro', 0.92000000),
('GBP', '£', 'British Pound', 0.79000000),
('INR', '₹', 'Indian Rupee', 83.00000000);
```

---

## 3. Products & Orders (8 Models)

### 3.1 Category
```sql
CREATE TABLE categories (
  id CHAR(25) PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) NOT NULL UNIQUE,
  parent_id CHAR(25),
  sort_order INT DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_categories_parent (parent_id),
  FOREIGN KEY (parent_id) REFERENCES categories(id) ON DELETE SET NULL
);
```

### 3.2 Product
```sql
CREATE TABLE products (
  id CHAR(25) PRIMARY KEY,
  category_id CHAR(25),
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) NOT NULL UNIQUE,
  type ENUM('SERVICE','DIGITAL','SMM') DEFAULT 'SERVICE',
  description TEXT,
  short_description VARCHAR(500),
  image_url VARCHAR(500),
  status ENUM('ACTIVE','DRAFT','ARCHIVED') DEFAULT 'DRAFT',
  featured BOOLEAN DEFAULT FALSE,
  sort_order INT DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_products_category (category_id),
  FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL
);
```

### 3.3 ProductPackage
```sql
CREATE TABLE product_packages (
  id CHAR(25) PRIMARY KEY,
  product_id CHAR(25) NOT NULL,
  tier ENUM('STANDARD','GROWTH','ENTERPRISE') DEFAULT 'STANDARD',
  name VARCHAR(255) NOT NULL,
  price_cents BIGINT NOT NULL,                -- Cents, no decimals
  currency CHAR(3) NOT NULL DEFAULT 'USD',    -- FK currencies.code
  billing_cycle ENUM('MONTHLY','QUARTERLY','ANNUALLY','ONCE') DEFAULT 'MONTHLY',
  features JSON,                              -- Array of feature strings
  deliverables JSON,                          -- Array of deliverable strings
  setup_fee_cents BIGINT DEFAULT 0,
  is_popular BOOLEAN DEFAULT FALSE,
  sort_order INT DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_packages_product (product_id),
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
  FOREIGN KEY (currency) REFERENCES currencies(code)
);
```

### 3.4 ProductAddon
```sql
CREATE TABLE product_addons (
  id CHAR(25) PRIMARY KEY,
  product_id CHAR(25) NOT NULL,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price_cents BIGINT NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_addons_product (product_id),
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
  FOREIGN KEY (currency) REFERENCES currencies(code)
);
```

### 3.5 ProductRequirement
```sql
CREATE TABLE product_requirements (
  id CHAR(25) PRIMARY KEY,
  product_id CHAR(25) NOT NULL,
  field_type ENUM('TEXT','TEXTAREA','SELECT','FILE','URL','EMAIL','PHONE') NOT NULL,
  label VARCHAR(255) NOT NULL,
  placeholder VARCHAR(255),
  required BOOLEAN DEFAULT FALSE,
  options JSON,                               -- For SELECT: [{value, label}]
  sort_order INT DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_requirements_product (product_id),
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE
);
```

### 3.6 Order
```sql
CREATE TABLE orders (
  id CHAR(25) PRIMARY KEY,
  reference VARCHAR(50) NOT NULL UNIQUE,      -- WS-XXXXXXXXXX
  user_id CHAR(25) NOT NULL,
  status ENUM('PENDING','IN_PROGRESS','COMPLETED','CANCELLED','REFUNDED') DEFAULT 'PENDING',
  total_cents BIGINT NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  brief_json JSON,                            -- Customer requirements
  notes TEXT,
  assigned_to CHAR(25),                       -- FK users.id (staff)
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_orders_user (user_id),
  INDEX idx_orders_assigned (assigned_to),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (assigned_to) REFERENCES users(id) ON DELETE SET NULL,
  FOREIGN KEY (currency) REFERENCES currencies(code)
);
```

### 3.7 OrderItem
```sql
CREATE TABLE order_items (
  id CHAR(25) PRIMARY KEY,
  order_id CHAR(25) NOT NULL,
  product_id CHAR(25) NOT NULL,
  package_id CHAR(25),
  quantity INT DEFAULT 1,
  unit_price_cents BIGINT NOT NULL,
  addon_ids JSON,                             -- Array of product_addon ids
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_order_items_order (order_id),
  INDEX idx_order_items_product (product_id),
  INDEX idx_order_items_package (package_id),
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT,
  FOREIGN KEY (package_id) REFERENCES product_packages(id) ON DELETE SET NULL
);
```

### 3.8 ClientService
```sql
CREATE TABLE client_services (
  id CHAR(25) PRIMARY KEY,
  order_id CHAR(25) NOT NULL,
  user_id CHAR(25) NOT NULL,
  product_id CHAR(25) NOT NULL,
  package_id CHAR(25),
  cycle ENUM('MONTHLY','QUARTERLY','ANNUALLY','ONCE') NOT NULL,
  status ENUM('PENDING','ACTIVE','SUSPENDED','EXPIRED','CANCELLED') DEFAULT 'PENDING',
  activated_at DATETIME,
  next_due_at DATETIME,
  scheduled_action VARCHAR(50),               -- 'renew', 'suspend', 'cancel', 'upgrade'
  scheduled_action_at DATETIME,
  cancellation_reason TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_client_services_order (order_id),
  INDEX idx_client_services_user (user_id),
  INDEX idx_client_services_product (product_id),
  INDEX idx_client_services_package (package_id),
  INDEX idx_client_services_status_next_due (status, next_due_at),
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT,
  FOREIGN KEY (package_id) REFERENCES product_packages(id) ON DELETE SET NULL
);
```

---

## 4. Billing & Finance (8 Models)

### 4.1 Invoice
```sql
CREATE TABLE invoices (
  id CHAR(25) PRIMARY KEY,
  invoice_number VARCHAR(50) NOT NULL UNIQUE, -- INV-XXXXXXXXXX
  user_id CHAR(25) NOT NULL,
  order_id CHAR(25),
  subtotal_cents BIGINT NOT NULL,
  tax_cents BIGINT DEFAULT 0,
  discount_cents BIGINT DEFAULT 0,
  total_cents BIGINT NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  status ENUM('DRAFT','UNPAID','PAID','OVERDUE','CANCELLED','REFUNDED') DEFAULT 'UNPAID',
  paid_at DATETIME,
  due_at DATETIME,
  formalization VARCHAR(100),                 -- Legal formalization reference
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_invoices_user (user_id),
  INDEX idx_invoices_order (order_id),
  INDEX idx_invoices_status_due (status, due_at),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE SET NULL,
  FOREIGN KEY (currency) REFERENCES currencies(code)
);
```

### 4.2 InvoiceItem
```sql
CREATE TABLE invoice_items (
  id CHAR(25) PRIMARY KEY,
  invoice_id CHAR(25) NOT NULL,
  description VARCHAR(500) NOT NULL,
  amount_cents BIGINT NOT NULL,
  quantity INT DEFAULT 1,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_invoice_items_invoice (invoice_id),
  FOREIGN KEY (invoice_id) REFERENCES invoices(id) ON DELETE CASCADE
);
```

### 4.3 BalanceMovement
```sql
CREATE TABLE balance_movements (
  id CHAR(25) PRIMARY KEY,
  user_id CHAR(25) NOT NULL,
  type ENUM('CREDIT','DEBIT') NOT NULL,
  amount_cents BIGINT NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  reference VARCHAR(100),                     -- Invoice, order, transaction ref
  description TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_balance_movements_user (user_id),
  INDEX idx_balance_movements_user_currency (user_id, currency),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (currency) REFERENCES currencies(code)
);
```

### 4.4 PaymentGateway
```sql
CREATE TABLE payment_gateways (
  id CHAR(25) PRIMARY KEY,
  slug VARCHAR(50) NOT NULL UNIQUE,           -- 'stripe', 'paypal', 'wallet', etc.
  name VARCHAR(100) NOT NULL,
  is_builtin BOOLEAN DEFAULT TRUE,
  module_path VARCHAR(255),                   -- For custom ZIP modules
  enabled BOOLEAN DEFAULT FALSE,
  commission_rate_bps INT DEFAULT 0,          -- Basis points (0.01%)
  provider_fee_bps INT DEFAULT 0,
  min_amount_cents BIGINT DEFAULT 0,
  max_amount_cents BIGINT DEFAULT 0,
  accepted_countries JSON,                    -- ISO country codes
  config_enc TEXT,                            -- AES-256-GCM encrypted JSON
  sort_order INT DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 4.5 PaymentEvent
```sql
CREATE TABLE payment_events (
  id CHAR(25) PRIMARY KEY,
  gateway_slug VARCHAR(50) NOT NULL,
  gateway_event_id VARCHAR(255),              -- Provider's event ID
  invoice_id CHAR(25),
  amount_cents BIGINT NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  status ENUM('INITIATED','SUCCESS','FAILED','REFUNDED') DEFAULT 'INITIATED',
  metadata JSON,                              -- Raw provider response
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_payment_events_gateway (gateway_slug),
  INDEX idx_payment_events_invoice (invoice_id),
  FOREIGN KEY (gateway_slug) REFERENCES payment_gateways(slug) ON DELETE RESTRICT,
  FOREIGN KEY (invoice_id) REFERENCES invoices(id) ON DELETE SET NULL,
  FOREIGN KEY (currency) REFERENCES currencies(code)
);
```

### 4.6 Coupon
```sql
CREATE TABLE coupons (
  id CHAR(25) PRIMARY KEY,
  code VARCHAR(50) NOT NULL UNIQUE,
  type ENUM('PERCENT','FIXED') NOT NULL,
  value DECIMAL(10,2) NOT NULL,               -- Percent (0-100) or fixed amount
  max_uses INT,
  used_count INT DEFAULT 0,
  min_order_cents BIGINT DEFAULT 0,
  applicable_product_ids JSON,                -- Array of product ids
  expires_at DATETIME,
  enabled BOOLEAN DEFAULT TRUE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 4.7 CashVault
```sql
CREATE TABLE cash_vault (
  id CHAR(25) PRIMARY KEY,
  reference VARCHAR(100),
  amount_cents BIGINT NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  type ENUM('INCOME','EXPENSE','TRANSFER') NOT NULL,
  notes TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (currency) REFERENCES currencies(code)
);
```

---

## 5. CRM & Support (9 Models)

### 5.1 Lead
```sql
CREATE TABLE leads (
  id CHAR(25) PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255),
  phone VARCHAR(50),
  source VARCHAR(100),                        -- 'website', 'referral', 'campaign', etc.
  status ENUM('NEW','CONTACTED','QUALIFIED','CONVERTED','LOST') DEFAULT 'NEW',
  assigned_to CHAR(25),                       -- FK users.id
  notes TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_leads_assigned (assigned_to),
  FOREIGN KEY (assigned_to) REFERENCES users(id) ON DELETE SET NULL
);
```

### 5.2 Ticket
```sql
CREATE TABLE tickets (
  id CHAR(25) PRIMARY KEY,
  ticket_number VARCHAR(50) NOT NULL UNIQUE,  -- TKT-XXXXXXXXXX
  user_id CHAR(25) NOT NULL,
  department_id CHAR(25),
  subject VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  status ENUM('OPEN','AWAITING_REPLY','IN_PROGRESS','RESOLVED','CLOSED') DEFAULT 'OPEN',
  priority ENUM('LOW','MEDIUM','HIGH','URGENT') DEFAULT 'MEDIUM',
  assigned_to CHAR(25),                       -- FK users.id (staff)
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_tickets_user (user_id),
  INDEX idx_tickets_department (department_id),
  INDEX idx_tickets_assigned (assigned_to),
  INDEX idx_tickets_status_priority (status, priority),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (department_id) REFERENCES departments(id) ON DELETE SET NULL,
  FOREIGN KEY (assigned_to) REFERENCES users(id) ON DELETE SET NULL
);
```

### 5.3 TicketMessage
```sql
CREATE TABLE ticket_messages (
  id CHAR(25) PRIMARY KEY,
  ticket_id CHAR(25) NOT NULL,
  sender_id CHAR(25),
  sender_type ENUM('USER','ADMIN','SYSTEM') NOT NULL,
  body TEXT NOT NULL,
  attachments JSON,                           -- Array of {url, name, size, mime}
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_ticket_messages_ticket (ticket_id),
  INDEX idx_ticket_messages_sender (sender_id),
  FOREIGN KEY (ticket_id) REFERENCES tickets(id) ON DELETE CASCADE,
  FOREIGN KEY (sender_id) REFERENCES users(id) ON DELETE SET NULL
);
```

### 5.4 PredefinedReply
```sql
CREATE TABLE predefined_replies (
  id CHAR(25) PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  department_id CHAR(25),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_predefined_replies_department (department_id),
  FOREIGN KEY (department_id) REFERENCES departments(id) ON DELETE SET NULL
);
```

### 5.5 EmailTemplate
```sql
CREATE TABLE email_templates (
  id CHAR(25) PRIMARY KEY,
  slug VARCHAR(100) NOT NULL UNIQUE,          -- 'order_confirmation', 'invoice_due', etc.
  subject VARCHAR(255) NOT NULL,
  body_html TEXT NOT NULL,
  variables JSON,                             -- Available template variables
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 5.6 Notification
```sql
CREATE TABLE notifications (
  id CHAR(25) PRIMARY KEY,
  user_id CHAR(25) NOT NULL,
  type VARCHAR(50) NOT NULL,                  -- 'order_created', 'invoice_due', etc.
  title VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  href VARCHAR(500),                          -- Deep link
  read BOOLEAN DEFAULT FALSE,
  read_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_notifications_user (user_id),
  INDEX idx_notifications_user_read (user_id, read),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### 5.7 KycDocument
```sql
CREATE TABLE kyc_documents (
  id CHAR(25) PRIMARY KEY,
  user_id CHAR(25) NOT NULL,
  document_type VARCHAR(100) NOT NULL,        -- 'passport', 'driver_license', 'incorporation', etc.
  file_path VARCHAR(500) NOT NULL,
  status ENUM('PENDING','APPROVED','REJECTED') DEFAULT 'PENDING',
  reviewed_by CHAR(25),                       -- FK users.id (admin)
  reviewed_at DATETIME,
  rejection_reason TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_kyc_user (user_id),
  INDEX idx_kyc_reviewed (reviewed_by),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (reviewed_by) REFERENCES users(id) ON DELETE SET NULL
);
```

### 5.8 GdprRequest
```sql
CREATE TABLE gdpr_requests (
  id CHAR(25) PRIMARY KEY,
  user_id CHAR(25) NOT NULL,
  type ENUM('EXPORT','DELETE') NOT NULL,
  status ENUM('PENDING','PROCESSING','COMPLETED') DEFAULT 'PENDING',
  completed_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_gdpr_user (user_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### 5.9 KnowledgeBase
```sql
CREATE TABLE knowledge_base (
  id CHAR(25) PRIMARY KEY,
  category VARCHAR(100) NOT NULL,
  title VARCHAR(255) NOT NULL,
  slug VARCHAR(255) NOT NULL UNIQUE,
  body_html TEXT NOT NULL,
  published BOOLEAN DEFAULT FALSE,
  sort_order INT DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

## 6. SMM Panel (3 Models)

### 6.1 SmmProvider
```sql
CREATE TABLE smm_providers (
  id CHAR(25) PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  api_url VARCHAR(500) NOT NULL,
  api_key_enc TEXT NOT NULL,                  -- AES-256-GCM encrypted
  balance_usd DECIMAL(12,2) DEFAULT 0.00,
  status ENUM('ACTIVE','INACTIVE') DEFAULT 'ACTIVE',
  last_synced_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 6.2 SmmService
```sql
CREATE TABLE smm_services (
  id CHAR(25) PRIMARY KEY,
  provider_id CHAR(25) NOT NULL,
  external_id VARCHAR(100) NOT NULL,          -- Provider's service ID
  name VARCHAR(255) NOT NULL,
  category VARCHAR(100) NOT NULL,
  rate_per_thousand DECIMAL(10,4) NOT NULL,   -- Cost per 1000 units
  min_qty INT NOT NULL,
  max_qty INT NOT NULL,
  margin_percent DECIMAL(5,2) DEFAULT 0.00,   -- Markup percentage
  status ENUM('ACTIVE','INACTIVE') DEFAULT 'ACTIVE',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  UNIQUE KEY uk_smm_service_provider_external (provider_id, external_id),
  INDEX idx_smm_services_provider (provider_id),
  FOREIGN KEY (provider_id) REFERENCES smm_providers(id) ON DELETE CASCADE
);
```

### 6.3 SmmOrder
```sql
CREATE TABLE smm_orders (
  id CHAR(25) PRIMARY KEY,
  user_id CHAR(25) NOT NULL,
  service_id CHAR(25) NOT NULL,
  external_order_id VARCHAR(100),             -- Provider's order ID
  link VARCHAR(500) NOT NULL,                 -- Target URL
  quantity INT NOT NULL,
  charge_cents BIGINT NOT NULL,               -- Amount charged to customer
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  status ENUM('PENDING','IN_PROGRESS','COMPLETED','PARTIAL','CANCELLED','REFUNDED') DEFAULT 'PENDING',
  start_count INT,
  remains INT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_smm_orders_user (user_id),
  INDEX idx_smm_orders_service (service_id),
  INDEX idx_smm_orders_status (status),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (service_id) REFERENCES smm_services(id) ON DELETE RESTRICT,
  FOREIGN KEY (currency) REFERENCES currencies(code)
);
```

---

## 7. SEO Suite (16 Models)

### 7.1 SeoProject
```sql
CREATE TABLE seo_projects (
  id CHAR(25) PRIMARY KEY,
  user_id CHAR(25) NOT NULL,
  name VARCHAR(255) NOT NULL,
  domain VARCHAR(255) NOT NULL,
  brand_name VARCHAR(255),
  location_code CHAR(2) DEFAULT 'US',         -- ISO country
  language_code CHAR(2) DEFAULT 'EN',         -- ISO language
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_seo_projects_user (user_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### 7.2 SeoProjectContext
```sql
CREATE TABLE seo_project_context (
  id CHAR(25) PRIMARY KEY,
  project_id CHAR(25) NOT NULL UNIQUE,
  business_overview TEXT,
  current_goal VARCHAR(500),
  positioning TEXT,
  competitors JSON,                           -- Array of competitor domains
  key_pages JSON,                             -- Array of important URLs
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  FOREIGN KEY (project_id) REFERENCES seo_projects(id) ON DELETE CASCADE
);
```

### 7.3 SeoSavedKeyword
```sql
CREATE TABLE seo_saved_keywords (
  id CHAR(25) PRIMARY KEY,
  project_id CHAR(25) NOT NULL,
  keyword VARCHAR(255) NOT NULL,
  volume INT,
  cpc DECIMAL(10,2),
  difficulty INT,
  intent VARCHAR(50),                         -- 'informational', 'commercial', 'transactional', 'navigational'
  tags JSON,                                  -- User-defined tags
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_saved_keywords_project (project_id),
  FOREIGN KEY (project_id) REFERENCES seo_projects(id) ON DELETE CASCADE
);
```

### 7.4 SeoRankDomain
```sql
CREATE TABLE seo_rank_domains (
  id CHAR(25) PRIMARY KEY,
  project_id CHAR(25) NOT NULL,
  domain VARCHAR(255) NOT NULL,
  location_code CHAR(2) DEFAULT 'US',
  device ENUM('DESKTOP','MOBILE') DEFAULT 'DESKTOP',
  schedule ENUM('DAILY','WEEKLY','MONTHLY') DEFAULT 'DAILY',
  next_check_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_rank_domains_project (project_id),
  FOREIGN KEY (project_id) REFERENCES seo_projects(id) ON DELETE CASCADE
);
```

### 7.5 SeoRankKeyword
```sql
CREATE TABLE seo_rank_keywords (
  id CHAR(25) PRIMARY KEY,
  domain_id CHAR(25) NOT NULL,
  keyword VARCHAR(255) NOT NULL,
  position INT,
  previous_position INT,
  url VARCHAR(500),
  volume INT,
  kd INT,                                     -- Keyword difficulty
  last_checked_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_rank_keywords_domain (domain_id),
  INDEX idx_rank_keywords_keyword (keyword),
  FOREIGN KEY (domain_id) REFERENCES seo_rank_domains(id) ON DELETE CASCADE
);
```

### 7.6 SeoAudit
```sql
CREATE TABLE seo_audits (
  id CHAR(25) PRIMARY KEY,
  project_id CHAR(25) NOT NULL,
  target_url VARCHAR(500) NOT NULL,
  status ENUM('PENDING','RUNNING','COMPLETED','FAILED') DEFAULT 'PENDING',
  max_pages INT DEFAULT 100,
  pages_crawled INT DEFAULT 0,
  issues_found INT DEFAULT 0,
  avg_response_ms INT,
  render_js BOOLEAN DEFAULT FALSE,
  include_lighthouse BOOLEAN DEFAULT FALSE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_audits_project (project_id),
  FOREIGN KEY (project_id) REFERENCES seo_projects(id) ON DELETE CASCADE
);
```

### 7.7 SeoAuditPage
```sql
CREATE TABLE seo_audit_pages (
  id CHAR(25) PRIMARY KEY,
  audit_id CHAR(25) NOT NULL,
  url VARCHAR(500) NOT NULL,
  status_code INT,
  title VARCHAR(255),
  h1 VARCHAR(255),
  word_count INT,
  image_count INT,
  speed_ms INT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_audit_pages_audit (audit_id),
  FOREIGN KEY (audit_id) REFERENCES seo_audits(id) ON DELETE CASCADE
);
```

### 7.8 SeoAuditIssue
```sql
CREATE TABLE seo_audit_issues (
  id CHAR(25) PRIMARY KEY,
  audit_id CHAR(25) NOT NULL,
  issue_type VARCHAR(100) NOT NULL,           -- 'missing_title', 'duplicate_content', etc.
  severity ENUM('ERROR','WARNING','INFO') DEFAULT 'WARNING',
  pages_affected_count INT DEFAULT 0,
  affected_urls JSON,                         -- Array of URLs
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_audit_issues_audit (audit_id),
  FOREIGN KEY (audit_id) REFERENCES seo_audits(id) ON DELETE CASCADE
);
```

### 7.9 SeoPromptTracker
```sql
CREATE TABLE seo_prompt_trackers (
  id CHAR(25) PRIMARY KEY,
  project_id CHAR(25) NOT NULL,
  frequency ENUM('DAILY','WEEKLY','BIWEEKLY','MONTHLY') DEFAULT 'WEEKLY',
  engines JSON,                               -- ['chatgpt', 'gemini', 'grok']
  next_run_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_prompt_trackers_project (project_id),
  FOREIGN KEY (project_id) REFERENCES seo_projects(id) ON DELETE CASCADE
);
```

### 7.10 SeoPromptTopic
```sql
CREATE TABLE seo_prompt_topics (
  id CHAR(25) PRIMARY KEY,
  tracker_id CHAR(25) NOT NULL,
  name VARCHAR(255) NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_prompt_topics_tracker (tracker_id),
  FOREIGN KEY (tracker_id) REFERENCES seo_prompt_trackers(id) ON DELETE CASCADE
);
```

### 7.11 SeoTrackedPrompt
```sql
CREATE TABLE seo_tracked_prompts (
  id CHAR(25) PRIMARY KEY,
  topic_id CHAR(25) NOT NULL,
  query_text TEXT NOT NULL,
  is_branded BOOLEAN DEFAULT FALSE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_tracked_prompts_topic (topic_id),
  FOREIGN KEY (topic_id) REFERENCES seo_prompt_topics(id) ON DELETE CASCADE
);
```

### 7.12 SeoPromptRun
```sql
CREATE TABLE seo_prompt_runs (
  id CHAR(25) PRIMARY KEY,
  tracker_id CHAR(25) NOT NULL,
  executed_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  cost_usd DECIMAL(10,4) DEFAULT 0.0000,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_prompt_runs_tracker (tracker_id),
  FOREIGN KEY (tracker_id) REFERENCES seo_prompt_trackers(id) ON DELETE CASCADE
);
```

### 7.13 SeoPromptObservation
```sql
CREATE TABLE seo_prompt_observations (
  id CHAR(25) PRIMARY KEY,
  run_id CHAR(25) NOT NULL,
  prompt_id CHAR(25) NOT NULL,
  engine VARCHAR(50) NOT NULL,                -- 'chatgpt', 'gemini', 'grok'
  brand_mentioned BOOLEAN DEFAULT FALSE,
  competitors_named JSON,                     -- Array of competitor names
  cited_urls JSON,                            -- Array of URLs
  raw_response TEXT,                          -- Full AI response
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_prompt_observations_run (run_id),
  INDEX idx_prompt_observations_prompt (prompt_id),
  FOREIGN KEY (run_id) REFERENCES seo_prompt_runs(id) ON DELETE CASCADE,
  FOREIGN KEY (prompt_id) REFERENCES seo_tracked_prompts(id) ON DELETE CASCADE
);
```

### 7.14 SeoReport
```sql
CREATE TABLE seo_reports (
  id CHAR(25) PRIMARY KEY,
  project_id CHAR(25) NOT NULL,
  title VARCHAR(255) NOT NULL,
  content_md LONGTEXT NOT NULL,               -- Markdown content
  generated_by CHAR(25),                      -- FK users.id (or 'ai')
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_reports_project (project_id),
  INDEX idx_reports_generator (generated_by),
  FOREIGN KEY (project_id) REFERENCES seo_projects(id) ON DELETE CASCADE,
  FOREIGN KEY (generated_by) REFERENCES users(id) ON DELETE SET NULL
);
```

### 7.15 SeoResultCache
```sql
CREATE TABLE seo_result_cache (
  cache_key CHAR(64) PRIMARY KEY,             -- SHA-256 hex
  provider VARCHAR(50) NOT NULL,
  response_json LONGTEXT NOT NULL,
  cost_usd DECIMAL(10,4) DEFAULT 0.0000,
  expires_at DATETIME NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_seo_cache_expires (expires_at)
);
```

### 7.16 SeoProviderBudget
```sql
CREATE TABLE seo_provider_budgets (
  provider VARCHAR(50) PRIMARY KEY,
  daily_cap_usd DECIMAL(10,2) DEFAULT 10.00,
  monthly_cap_usd DECIMAL(10,2) DEFAULT 200.00,
  spent_today_usd DECIMAL(10,2) DEFAULT 0.00,
  spent_month_usd DECIMAL(10,2) DEFAULT 0.00,
  last_reset_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

## 8. System Infrastructure (8 Models)

### 8.1 Integration
```sql
CREATE TABLE integrations (
  id CHAR(25) PRIMARY KEY,
  category VARCHAR(50) NOT NULL,              -- 'payment', 'seo', 'ai', 'email', 'sms', 'storage', 'captcha', 'push', 'analytics', 'registrar', 'hosting'
  provider VARCHAR(50) NOT NULL,              -- 'stripe', 'dataforseo', 'openai', 'sendgrid', etc.
  enabled BOOLEAN DEFAULT FALSE,
  config_enc TEXT,                            -- AES-256-GCM encrypted JSON
  priority INT DEFAULT 1,                     -- For failover ordering
  last_tested_at DATETIME,
  health_status ENUM('HEALTHY','DEGRADED','DOWN') DEFAULT 'HEALTHY',
  error_log TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  UNIQUE KEY uk_integration_category_provider (category, provider),
  INDEX idx_integrations_category_enabled (category, enabled)
);
```

### 8.2 JobQueue
```sql
CREATE TABLE job_queue (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  queue_name VARCHAR(100) NOT NULL,           -- 'seo.audit', 'smm.sync', 'billing.renewal', etc.
  payload JSON NOT NULL,
  status ENUM('PENDING','RUNNING','COMPLETED','FAILED','DEAD') DEFAULT 'PENDING',
  attempts INT DEFAULT 0,
  max_attempts INT DEFAULT 3,
  run_after DATETIME DEFAULT CURRENT_TIMESTAMP,
  locked_at DATETIME,
  last_error TEXT,
  completed_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_job_queue_name_status_run (queue_name, status, run_after)
);
```

### 8.3 AuditLog
```sql
CREATE TABLE audit_logs (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  actor_type ENUM('USER','ADMIN','SYSTEM','COPILOT') NOT NULL,
  actor_id CHAR(25),
  action VARCHAR(100) NOT NULL,               -- 'order.created', 'invoice.paid', etc.
  target_type VARCHAR(50),                    -- 'order', 'invoice', 'user', etc.
  target_id CHAR(25),
  metadata JSON,
  ip VARCHAR(45),
  user_agent TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_audit_actor (actor_type, actor_id),
  INDEX idx_audit_target (target_type, target_id),
  INDEX idx_audit_created (created_at)
);
```

### 8.4 Setting
```sql
CREATE TABLE settings (
  key VARCHAR(100) PRIMARY KEY,
  value JSON NOT NULL,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 8.5 Page
```sql
CREATE TABLE pages (
  id CHAR(25) PRIMARY KEY,
  slug VARCHAR(255) NOT NULL UNIQUE,
  title VARCHAR(255) NOT NULL,
  body_html LONGTEXT NOT NULL,
  seo_title VARCHAR(255),
  seo_description VARCHAR(500),
  published BOOLEAN DEFAULT FALSE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 8.6 NavigationItem
```sql
CREATE TABLE navigation_items (
  id CHAR(25) PRIMARY KEY,
  menu_id VARCHAR(50) NOT NULL,               -- 'header', 'footer', 'dashboard', 'admin'
  label VARCHAR(255) NOT NULL,
  url VARCHAR(500) NOT NULL,
  parent_id CHAR(25),
  target VARCHAR(20) DEFAULT '_self',         -- '_self', '_blank'
  sort_order INT DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_navigation_menu (menu_id),
  INDEX idx_navigation_parent (parent_id),
  FOREIGN KEY (parent_id) REFERENCES navigation_items(id) ON DELETE SET NULL
);
```

### 8.7 Media
```sql
CREATE TABLE media (
  id CHAR(25) PRIMARY KEY,
  filename VARCHAR(255) NOT NULL,
  path VARCHAR(500) NOT NULL,
  mime_type VARCHAR(100) NOT NULL,
  size_bytes BIGINT NOT NULL,
  driver VARCHAR(50) DEFAULT 'local',         -- 'local', 's3', 'r2', 'ftp'
  uploaded_by CHAR(25),
  alt_text VARCHAR(255),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_media_uploader (uploaded_by),
  FOREIGN KEY (uploaded_by) REFERENCES users(id) ON DELETE SET NULL
);
```

### 8.8 BlogPost
```sql
CREATE TABLE blog_posts (
  id CHAR(25) PRIMARY KEY,
  slug VARCHAR(255) NOT NULL UNIQUE,
  title VARCHAR(255) NOT NULL,
  excerpt TEXT,
  body_html LONGTEXT NOT NULL,
  category VARCHAR(100),
  author_id CHAR(25),
  featured_image VARCHAR(500),
  published BOOLEAN DEFAULT FALSE,
  published_at DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_blog_author (author_id),
  FOREIGN KEY (author_id) REFERENCES users(id) ON DELETE SET NULL
);
```

---

## 9. Automated Updates & Backup (4 Models)

### 9.1 UpdateRelease
```sql
CREATE TABLE update_releases (
  id CHAR(36) PRIMARY KEY,                    -- UUID
  version VARCHAR(50) NOT NULL UNIQUE,        -- SemVer: '1.2.3'
  channel VARCHAR(20) DEFAULT 'stable',       -- 'stable', 'beta', 'alpha'
  manifest_json LONGTEXT NOT NULL,            -- File manifest with checksums
  package_url TEXT NOT NULL,                  -- Download URL
  package_checksum CHAR(64) NOT NULL,         -- SHA-256
  signature TEXT NOT NULL,                    -- Ed25519 signature
  changelog LONGTEXT,
  min_app_version VARCHAR(50),
  min_node_version VARCHAR(20),
  has_database_migration BOOLEAN DEFAULT FALSE,
  is_security_patch BOOLEAN DEFAULT FALSE,
  released_at DATETIME NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_update_releases_channel (channel)
);
```

### 9.2 UpdateJob
```sql
CREATE TABLE update_jobs (
  id CHAR(36) PRIMARY KEY,                    -- UUID
  target_version VARCHAR(50) NOT NULL,
  previous_version VARCHAR(50) NOT NULL,
  status VARCHAR(50) DEFAULT 'PENDING',       -- 'PENDING', 'DOWNLOADING', 'VERIFYING', 'BACKING_UP', 'MIGRATING', 'DEPLOYING', 'VERIFYING_POST', 'COMPLETED', 'FAILED', 'ROLLED_BACK'
  progress_percent INT DEFAULT 0,
  current_step VARCHAR(100),
  error_message TEXT,
  error_details LONGTEXT,
  logs_json LONGTEXT,
  backup_id CHAR(36),
  release_id CHAR(36),
  initiated_by CHAR(25),
  started_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  completed_at DATETIME,
  heartbeat_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_update_jobs_status (status),
  INDEX idx_update_jobs_target (target_version),
  FOREIGN KEY (release_id) REFERENCES update_releases(id) ON DELETE SET NULL
);
```

### 9.3 UpdateProviderConfig
```sql
CREATE TABLE update_provider_configs (
  id CHAR(36) PRIMARY KEY,                    -- UUID
  provider_type VARCHAR(50) NOT NULL,         -- 'github', 's3', 'manual'
  name VARCHAR(100) NOT NULL,
  enabled BOOLEAN DEFAULT TRUE,
  priority INT DEFAULT 1,
  config_enc TEXT,                            -- Encrypted credentials
  last_checked_at DATETIME,
  last_status VARCHAR(50),
  last_error TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_update_providers_enabled_priority (enabled, priority)
);
```

### 9.4 SystemBackup
```sql
CREATE TABLE system_backups (
  id CHAR(36) PRIMARY KEY,                    -- UUID
  label VARCHAR(255) NOT NULL,
  type VARCHAR(50) DEFAULT 'PRE_UPDATE',      -- 'PRE_UPDATE', 'SCHEDULED', 'MANUAL'
  version VARCHAR(50) NOT NULL,
  database_file TEXT,                         -- Path to SQL dump
  storage_archive TEXT,                       -- Path to file archive
  manifest_json LONGTEXT,
  checksum CHAR(64),
  size_bytes BIGINT,
  storage_target VARCHAR(50) DEFAULT 'LOCAL', -- 'LOCAL', 'S3', 'R2'
  status VARCHAR(50) DEFAULT 'VERIFIED',      -- 'VERIFIED', 'CORRUPTED', 'RESTORING'
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  
  INDEX idx_backups_status (status),
  INDEX idx_backups_type (type)
);
```

---

## 10. Relationship Diagram (Text Representation)

```
USERS (1) ──────< (M) OAUTH_ACCOUNTS
USERS (1) ──────< (M) SESSIONS
USERS (1) ──────< (M) ORDERS
USERS (1) ──────< (M) CLIENT_SERVICES
USERS (1) ──────< (M) INVOICES
USERS (1) ──────< (M) BALANCE_MOVEMENTS
USERS (1) ──────< (M) LEADS (assigned_to)
USERS (1) ──────< (M) TICKETS
USERS (1) ──────< (M) TICKET_MESSAGES
USERS (1) ──────< (M) KYC_DOCUMENTS
USERS (1) ──────< (M) GDPR_REQUESTS
USERS (1) ──────< (M) SMM_ORDERS
USERS (1) ──────< (M) SEO_PROJECTS
USERS (1) ──────< (M) NOTIFICATIONS
USERS (1) ──────< (M) MEDIA
USERS (1) ──────< (M) BLOG_POSTS
USERS (1) ──────< (M) ROLE (role_group_id)
USERS (1) ──────< (M) DEPARTMENT (department_id)

ROLES (1) ──────< (M) ROLE_PERMISSIONS
ROLES (1) ──────< (M) USERS (role_group_id)

DEPARTMENTS (1) ──────< (M) USERS
DEPARTMENTS (1) ──────< (M) TICKETS
DEPARTMENTS (1) ──────< (M) PREDEFINED_REPLIES

CATEGORIES (1) ──────< (M) CATEGORIES (self-ref)
CATEGORIES (1) ──────< (M) PRODUCTS

PRODUCTS (1) ──────< (M) PRODUCT_PACKAGES
PRODUCTS (1) ──────< (M) PRODUCT_ADDONS
PRODUCTS (1) ──────< (M) PRODUCT_REQUIREMENTS
PRODUCTS (1) ──────< (M) ORDER_ITEMS
PRODUCTS (1) ──────< (M) CLIENT_SERVICES

PRODUCT_PACKAGES (1) ──────< (M) ORDER_ITEMS
PRODUCT_PACKAGES (1) ──────< (M) CLIENT_SERVICES

ORDERS (1) ──────< (M) ORDER_ITEMS
ORDERS (1) ──────< (M) CLIENT_SERVICES
ORDERS (1) ──────< (M) INVOICES

INVOICES (1) ──────< (M) INVOICE_ITEMS
INVOICES (1) ──────< (M) PAYMENT_EVENTS

PAYMENT_GATEWAYS (1) ──────< (M) PAYMENT_EVENTS

SMM_PROVIDERS (1) ──────< (M) SMM_SERVICES
SMM_SERVICES (1) ──────< (M) SMM_ORDERS
USERS (1) ──────< (M) SMM_ORDERS

SEO_PROJECTS (1) ──────< (1) SEO_PROJECT_CONTEXT
SEO_PROJECTS (1) ──────< (M) SEO_SAVED_KEYWORDS
SEO_PROJECTS (1) ──────< (M) SEO_RANK_DOMAINS
SEO_PROJECTS (1) ──────< (M) SEO_AUDITS
SEO_PROJECTS (1) ──────< (M) SEO_PROMPT_TRACKERS
SEO_PROJECTS (1) ──────< (M) SEO_REPORTS

SEO_RANK_DOMAINS (1) ──────< (M) SEO_RANK_KEYWORDS
SEO_AUDITS (1) ──────< (M) SEO_AUDIT_PAGES
SEO_AUDITS (1) ──────< (M) SEO_AUDIT_ISSUES
SEO_PROMPT_TRACKERS (1) ──────< (M) SEO_PROMPT_TOPICS
SEO_PROMPT_TOPICS (1) ──────< (M) SEO_TRACKED_PROMPTS
SEO_PROMPT_TRACKERS (1) ──────< (M) SEO_PROMPT_RUNS
SEO_PROMPT_RUNS (1) ──────< (M) SEO_PROMPT_OBSERVATIONS
SEO_TRACKED_PROMPTS (1) ──────< (M) SEO_PROMPT_OBSERVATIONS

NAVIGATION_ITEMS (1) ──────< (M) NAVIGATION_ITEMS (self-ref)

INTEGRATIONS: Standalone, referenced by category+provider
JOB_QUEUE: Standalone, processed by cron worker
AUDIT_LOGS: Standalone, append-only
SETTINGS: Key-value store
PAGES: Standalone CMS
MEDIA: Standalone, linked to uploader
```

---

## 11. Migration Strategy

### 11.1 Initial Migration
```bash
# Development
npx prisma migrate dev --name init

# Production
npx prisma migrate deploy
```

### 11.2 Migration Principles
- **Additive only** — No destructive changes to existing tables
- **Backward compatible** — New columns nullable or with defaults
- **Data migrations** — Separate scripts for data transformation
- **Rollback plan** — Each migration must be reversible

### 11.3 Seed Data (Development)
```typescript
// prisma/seed.ts
await db.currency.createMany({ data: [...], skipDuplicates: true });
await db.role.createMany({ data: [...], skipDuplicates: true });
await db.paymentGateway.createMany({ data: [...], skipDuplicates: true });
await db.setting.create({ data: { key: 'app.installed', value: true } });
```

---

## 12. Performance Considerations

### 12.1 Critical Indexes
| Table | Index | Purpose |
|-------|-------|---------|
| `job_queue` | `(queue_name, status, run_after)` | Worker polling |
| `audit_logs` | `(actor_type, actor_id)` | User activity |
| `audit_logs` | `(target_type, target_id)` | Resource history |
| `client_services` | `(status, next_due_at)` | Renewal cron |
| `invoices` | `(status, due_at)` | Dunning cron |
| `seo_rank_keywords` | `(domain_id, keyword)` | Rank lookups |
| `payment_events` | `(gateway_slug, created_at)` | Webhook reconciliation |

### 12.2 Query Patterns
- **Pagination**: Always use `take` + `cursor` or `skip`
- **Relations**: Use `include` selectively; avoid N+1
- **Aggregations**: Use Prisma `$queryRaw` for complex reports
- **Full-text**: Consider MySQL FULLTEXT for knowledge base search

---

## 13. Backup & Recovery

### 13.1 Backup Strategy
| Type | Frequency | Retention | Storage |
|------|-----------|-----------|---------|
| Full DB dump | Daily (cron) | 30 days | Local + S3/R2 |
| Incremental | Hourly | 7 days | Local |
| Pre-update | Before each update | 90 days | Local + S3/R2 |
| File storage | Daily | 30 days | S3/R2 |

### 13.2 Recovery Procedure
1. Stop application (`touch tmp/maintenance.txt`)
2. Restore DB from latest verified backup
3. Restore files from storage archive
4. Run migrations if version changed
5. Verify health endpoints
6. Remove maintenance mode

---

*Database design completed: 2026-12-01*
*47 models, 8 domains, MySQL/MariaDB compatible*
*Ready for Prisma schema generation and migration*