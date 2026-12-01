# TEST_STRATEGY.md — Comprehensive Test Plan
## WebServicers Platform — Quality Assurance Strategy

---

## 1. Testing Philosophy

| Principle | Approach |
|-----------|----------|
| **Test Pyramid** | 70% Unit → 20% Integration → 10% E2E |
| **Shift Left** | Tests in CI, lint/typecheck on PR, contract tests |
| **Production Parity** | Same DB (MySQL), same config, same deployment |
| **Visual Fidelity** | 90% match to 3 design references |
| **Security First** | Security tests in every pipeline stage |
| **No Flaky Tests** | Deterministic, isolated, fast feedback |

---

## 2. Test Architecture

### 2.1 Technology Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| **Unit** | Vitest | Fast, isolated component/logic tests |
| **Integration** | Vitest + Testcontainers | API routes, DB operations, external mocks |
| **E2E** | Playwright | Full user journeys, cross-browser |
| **Visual** | Playwright + pixelmatch | Screenshot comparison |
| **Contract** | Pact / Zod schemas | API contract validation |
| **Performance** | k6 / Lighthouse | Load testing, Core Web Vitals |
| **Security** | OWASP ZAP / npm audit | Vulnerability scanning |

### 2.2 Test Organization

```
tests/
├── unit/
│   ├── components/           # React component tests
│   ├── lib/                  # Utility function tests
│   ├── modules/              # Business logic tests
│   └── validators/           # Zod schema tests
├── integration/
│   ├── api/                  # API route tests
│   ├── database/             # Prisma operation tests
│   ├── payments/             # Gateway integration tests
│   ├── seo/                  # Provider waterfall tests
│   ├── smm/                  # PerfectPanel adapter tests
│   ├── ai/                   # Copilot tool tests
│   └── queue/                # Job worker tests
├── e2e/
│   ├── public/               # Public website journeys
│   ├── portal/               # Customer dashboard journeys
│   ├── admin/                # Admin panel journeys
│   ├── auth/                 # Auth flows
│   ├── checkout/             # Payment flows
│   └── copilot/              # AI assistant journeys
├── visual/
│   ├── baselines/            # Reference screenshots
│   ├── public/               # Public page comparisons
│   ├── admin/                # Admin page comparisons
│   └── portal/               # Portal page comparisons
├── performance/
│   ├── load/                 # k6 scripts
│   └── lighthouse/           # CI budgets
├── security/
│   ├── zap/                  # OWASP ZAP scans
│   └── audit/                # Dependency audits
└── fixtures/
    ├── users/                # Test user data
    ├── products/             # Test product data
    └── mocks/                # External service mocks
```

---

## 3. Unit Tests (Vitest)

### 3.1 Coverage Targets

| Category | Target | Critical Paths |
|----------|--------|----------------|
| **Components** | 80% | Button, Input, Card, Modal, Table, FormField |
| **Utilities** | 90% | formatCurrency, formatDate, cn, encryption |
| **Business Logic** | 85% | Payment calculation, SEO waterfall, SMM sync |
| **Validators** | 100% | All Zod schemas |
| **Hooks** | 80% | useAuth, useTheme, useDashboard |

### 3.2 Unit Test Patterns

```typescript
// Component test example
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from '@/components/ui/Button';

describe('Button', () => {
  it('renders with correct variant classes', () => {
    render(<Button variant="primary">Click</Button>);
    expect(screen.getByRole('button')).toHaveClass('bg-dark');
  });
  
  it('shows loading spinner when loading', () => {
    render(<Button loading>Click</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
    expect(screen.getByRole('button')).toContainHTML('svg.animate-spin');
  });
  
  it('calls onClick handler', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click</Button>);
    fireEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});

// Utility test example
import { formatCurrency } from '@/lib/utils';

describe('formatCurrency', () => {
  it('formats USD cents correctly', () => {
    expect(formatCurrency(4999n, 'USD')).toBe('$49.99');
    expect(formatCurrency(0n, 'USD')).toBe('$0.00');
    expect(formatCurrency(1000000n, 'USD')).toBe('$10,000.00');
  });
  
  it('formats INR correctly', () => {
    expect(formatCurrency(4999n, 'INR', 'en-IN')).toBe('₹49.99');
  });
});

// Business logic test example
import { calculateOrderTotal } from '@/server/modules/order/calculations';

describe('calculateOrderTotal', () => {
  it('calculates total with package and addons', () => {
    const result = calculateOrderTotal({
      packagePriceCents: 4900n,
      addonPrices: [500n, 300n],
      quantity: 2,
      coupon: { type: 'PERCENT', value: 10 },
    });
    expect(result.subtotalCents).toBe(11600n); // (4900+500+300)*2
    expect(result.discountCents).toBe(1160n);  // 10%
    expect(result.totalCents).toBe(10440n);
  });
});
```

### 3.3 Mock Strategy

```typescript
// External service mocks
vi.mock('@/server/db', () => ({
  db: {
    user: { findUnique: vi.fn() },
    order: { create: vi.fn(), findMany: vi.fn() },
    // ...
  },
}));

vi.mock('@/server/integrations/vault', () => ({
  getIntegrationConfig: vi.fn().mockResolvedValue({ enabled: true, config: {} }),
}));

// Prisma mock for unit tests
import { PrismaClient } from '@prisma/client';
vi.mock('@prisma/client', () => ({
  PrismaClient: vi.fn().mockImplementation(() => ({
    user: { findUnique: vi.fn() },
    $transaction: vi.fn((cb) => cb(mockTx)),
  })),
}));
```

---

## 4. Integration Tests (Vitest + Testcontainers)

### 4.1 Database Integration Tests

```typescript
// tests/integration/database/order.test.ts
import { describe, it, expect, beforeAll, afterAll, beforeEach } from 'vitest';
import { PrismaClient } from '@prisma/client';
import { startContainer, stopContainer } from '@/test/utils/testcontainers';
import { createOrder, getOrder, updateOrderStatus } from '@/server/modules/order/service';

let prisma: PrismaClient;

beforeAll(async () => {
  const { client } = await startContainer('mysql:8.4');
  prisma = client;
  await prisma.$executeRawUnsafe(`CREATE DATABASE test_webservicers`);
  await prisma.$executeRawUnsafe(`USE test_webservicers`);
  await prisma.migrate.deploy();
});

afterAll(async () => {
  await prisma.$disconnect();
  await stopContainer();
});

beforeEach(async () => {
  await prisma.$executeRawUnsafe(`TRUNCATE TABLE orders, order_items, client_services`);
});

describe('Order Service', () => {
  it('creates order with items and client service', async () => {
    const user = await prisma.user.create({ data: { /* ... */ } });
    const product = await prisma.product.create({ data: { /* ... */ } });
    const pkg = await prisma.productPackage.create({ data: { /* ... */ } });
    
    const order = await createOrder({
      userId: user.id,
      items: [{ productId: product.id, packageId: pkg.id, quantity: 1 }],
    });
    
    expect(order.reference).toMatch(/^WS-/);
    expect(order.status).toBe('PENDING');
    
    const items = await prisma.orderItem.findMany({ where: { orderId: order.id } });
    expect(items).toHaveLength(1);
    expect(items[0].unitPriceCents).toBe(pkg.priceCents);
  });
  
  it('transitions order status correctly', async () => {
    const order = await createTestOrder();
    
    await updateOrderStatus(order.id, 'IN_PROGRESS');
    const updated = await getOrder(order.id);
    expect(updated.status).toBe('IN_PROGRESS');
    
    // Invalid transition should fail
    await expect(updateOrderStatus(order.id, 'PENDING')).rejects.toThrow();
  });
});
```

### 4.2 API Route Tests

```typescript
// tests/integration/api/orders.test.ts
import { describe, it, expect, beforeAll } from 'vitest';
import { createTestApp } from '@/test/utils/testApp';
import { createTestUser, createTestProduct } from '@/test/fixtures';

const app = createTestApp();

describe('POST /api/orders', () => {
  it('creates order for authenticated user', async () => {
    const user = await createTestUser();
    const product = await createTestProduct();
    const token = await getAuthToken(user);
    
    const response = await app.inject({
      method: 'POST',
      url: '/api/orders',
      headers: { authorization: `Bearer ${token}` },
      payload: {
        productId: product.id,
        quantity: 1,
      },
    });
    
    expect(response.statusCode).toBe(201);
    expect(response.json()).toMatchObject({
      ok: true,
      order: { reference: expect.stringMatching(/^WS-/) },
    });
  });
  
  it('rejects unauthenticated requests', async () => {
    const response = await app.inject({
      method: 'POST',
      url: '/api/orders',
      payload: { productId: 'xxx', quantity: 1 },
    });
    expect(response.statusCode).toBe(401);
  });
});
```

### 4.3 Payment Gateway Integration Tests

```typescript
// tests/integration/payments/stripe.test.ts
import { describe, it, expect, vi } from 'vitest';
import { StripeGateway } from '@/server/payments/stripe';

describe('Stripe Gateway', () => {
  const gateway = new StripeGateway();
  const config = { secretKey: 'sk_test_xxx', webhookSecret: 'whsec_xxx' };
  
  it('initiates checkout session', async () => {
    const result = await gateway.initiatePayment({
      invoiceId: 'inv_123',
      userId: 'usr_123',
      amountCents: 4900n,
      currency: 'USD',
      returnUrl: 'https://app.example.com/success',
      cancelUrl: 'https://app.example.com/cancel',
      customerEmail: 'test@example.com',
      description: 'Test Invoice',
    }, config);
    
    expect(result.status).toBe('INITIATED');
    expect(result.redirectUrl).toContain('checkout.stripe.com');
    expect(result.transactionId).toMatch(/^cs_test_/);
  });
  
  it('verifies valid webhook signature', async () => {
    const payload = { type: 'checkout.session.completed', data: { object: { /* ... */ } } };
    const rawBody = JSON.stringify(payload);
    const timestamp = Math.floor(Date.now() / 1000).toString();
    const signature = crypto
      .createHmac('sha256', config.webhookSecret!)
      .update(`${timestamp}.${rawBody}`)
      .digest('hex');
    
    const result = await gateway.verifyWebhook({
      headers: { 'stripe-signature': `t=${timestamp},v1=${signature}` },
      rawBody,
    }, config);
    
    expect(result.valid).toBe(true);
    expect(result.status).toBe('SUCCESS');
  });
  
  it('rejects invalid webhook signature', async () => {
    const result = await gateway.verifyWebhook({
      headers: { 'stripe-signature': 't=123,v1=invalid' },
      rawBody: '{}',
    }, config);
    
    expect(result.valid).toBe(false);
  });
});
```

---

## 5. E2E Tests (Playwright)

### 5.1 Test Configuration

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [['html', { outputFolder: 'playwright-report' }]],
  use: {
    baseURL: process.env.TEST_BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'mobile-chrome', use: { ...devices['Pixel 5'] } },
    { name: 'mobile-safari', use: { ...devices['iPhone 12'] } },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
    timeout: 120000,
  },
});
```

### 5.2 Critical User Journeys

```typescript
// tests/e2e/auth/registration.test.ts
import { test, expect } from '@playwright/test';

test.describe('User Registration', () => {
  test('registers new customer successfully', async ({ page }) => {
    await page.goto('/register');
    
    // Fill registration form
    await page.fill('[name="name"]', 'Test User');
    await page.fill('[name="email"]', `test-${Date.now()}@example.com`);
    await page.fill('[name="password"]', 'SecurePass123!');
    await page.fill('[name="confirmPassword"]', 'SecurePass123!');
    await page.check('[name="terms"]');
    
    await page.click('button[type="submit"]');
    
    // Should redirect to dashboard or verification page
    await expect(page).toHaveURL(/.*dashboard|.*verify/);
    await expect(page.locator('text=Welcome')).toBeVisible();
  });
  
  test('shows validation errors', async ({ page }) => {
    await page.goto('/register');
    await page.click('button[type="submit"]');
    
    await expect(page.locator('text=Name is required')).toBeVisible();
    await expect(page.locator('text=Email is required')).toBeVisible();
    await expect(page.locator('text=Password must be at least 12 characters')).toBeVisible();
  });
});

// tests/e2e/checkout/stripe.test.ts
test.describe('Stripe Checkout', () => {
  test('completes payment for order', async ({ page }) => {
    // Login as customer
    await loginAsCustomer(page);
    
    // Navigate to order checkout
    await page.goto('/dashboard/orders/WS-TEST123');
    await page.click('button:has-text("Pay Now")');
    
    // Should redirect to Stripe
    await expect(page).toHaveURL(/checkout\.stripe\.com/);
    
    // Fill test card (Stripe test mode)
    await page.fill('iframe[name^="__privateStripeFrame"] input[name="cardnumber"]', '4242 4242 4242 4242');
    await page.fill('iframe[name^="__privateStripeFrame"] input[name="exp-date"]', '12/30');
    await page.fill('iframe[name^="__privateStripeFrame"] input[name="cvc"]', '123');
    await page.fill('iframe[name^="__privateStripeFrame"] input[name="postal"]', '12345');
    
    await page.click('button[type="submit"]');
    
    // Should redirect back to success page
    await expect(page).toHaveURL(/.*success/);
    await expect(page.locator('text=Payment successful')).toBeVisible();
  });
});
```

### 5.3 Admin Panel E2E

```typescript
// tests/e2e/admin/products.test.ts
test.describe('Admin Product Management', () => {
  test.beforeEach(async ({ page }) => {
    await loginAsAdmin(page);
    await page.goto('/admin/products');
  });
  
  test('creates new product with packages', async ({ page }) => {
    await page.click('button:has-text("Create Product")');
    
    await page.fill('[name="name"]', 'Test Service');
    await page.fill('[name="slug"]', 'test-service');
    await page.selectOption('[name="categoryId"]', 'seo');
    await page.fill('[name="description"]', 'Test description');
    
    // Add package
    await page.click('button:has-text("Add Package")');
    await page.selectOption('[name="tier"]', 'STANDARD');
    await page.fill('[name="name"]', 'Standard Plan');
    await page.fill('[name="priceCents"]', '4900');
    await page.selectOption('[name="billingCycle"]', 'MONTHLY');
    
    await page.click('button:has-text("Save")');
    
    await expect(page.locator('text=Test Service')).toBeVisible();
    await expect(page.locator('text=Standard Plan')).toBeVisible();
  });
});
```

---

## 6. Visual Regression Tests

### 6.1 Screenshot Comparison

```typescript
// tests/visual/public/homepage.test.ts
import { test, expect } from '@playwright/test';

test.describe('Visual: Public Homepage', () => {
  test('matches reference at desktop', async ({ page }) => {
    await page.setViewportSize({ width: 1920, height: 1080 });
    await page.goto('/');
    await page.waitForLoadState('networkidle');
    
    await expect(page).toHaveScreenshot('homepage-desktop.png', {
      maxDiffPixels: 100,
      threshold: 0.1,
    });
  });
  
  test('matches reference at tablet', async ({ page }) => {
    await page.setViewportSize({ width: 768, height: 1024 });
    await page.goto('/');
    await page.waitForLoadState('networkidle');
    
    await expect(page).toHaveScreenshot('homepage-tablet.png', {
      maxDiffPixels: 100,
      threshold: 0.1,
    });
  });
  
  test('matches reference at mobile', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    await page.goto('/');
    await page.waitForLoadState('networkidle');
    
    await expect(page).toHaveScreenshot('homepage-mobile.png', {
      maxDiffPixels: 100,
      threshold: 0.1,
    });
  });
});
```

### 6.2 Baseline Management

```bash
# Update baselines (run locally, commit to repo)
npx playwright test --update-snapshots

# CI: Fail if snapshots differ
npx playwright test
```

### 6.3 Visual Test Matrix

| Page | Desktop (1920px) | Tablet (768px) | Mobile (375px) | Dark Mode |
|------|------------------|----------------|----------------|-----------|
| `/` | ✅ | ✅ | ✅ | ✅ |
| `/services` | ✅ | ✅ | ✅ | ✅ |
| `/pricing` | ✅ | ✅ | ✅ | ✅ |
| `/login` | ✅ | ✅ | ✅ | ✅ |
| `/admin` | ✅ | ✅ | ✅ | ✅ |
| `/admin/orders` | ✅ | ✅ | ✅ | ✅ |
| `/dashboard` | ✅ | ✅ | ✅ | ✅ |
| `/dashboard/orders` | ✅ | ✅ | ✅ | ✅ |

---

## 7. Performance Tests

### 7.1 Load Testing (k6)

```javascript
// tests/performance/load/checkout.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 10 },   // Ramp up
    { duration: '5m', target: 50 },   // Sustained load
    { duration: '2m', target: 100 },  // Stress
    { duration: '2m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000'],  // 95th percentile < 2s
    http_req_failed: ['rate<0.01'],     // Error rate < 1%
  },
};

export default function() {
  const baseUrl = __ENV.BASE_URL || 'https://staging.webservicers.com';
  
  // Simulate checkout flow
  const loginRes = http.post(`${baseUrl}/api/auth/login`, {
    email: `loadtest-${__VU}@example.com`,
    password: 'LoadTest123!',
  });
  
  check(loginRes, { 'login successful': (r) => r.status === 200 });
  
  const token = loginRes.json('token');
  const headers = { Authorization: `Bearer ${token}` };
  
  const orderRes = http.post(`${baseUrl}/api/orders`, {
    productId: 'prod_seo_standard',
    quantity: 1,
  }, { headers });
  
  check(orderRes, { 'order created': (r) => r.status === 201 });
  
  sleep(1);
}
```

### 7.2 Lighthouse CI Budgets

```yaml
# .github/workflows/lighthouse.yml
ci:
  collect:
    numberOfRuns: 3
    startServerCommand: npm run start
    url:
      - http://localhost:3000/
      - http://localhost:3000/services
      - http://localhost:3000/dashboard
  assert:
    assertions:
      categories:performance: ['error', {minScore: 0.9}]
      categories:accessibility: ['error', {minScore: 0.95}]
      categories:best-practices: ['error', {minScore: 0.9}]
      categories:seo: ['error', {minScore: 0.9}]
```

---

## 8. Security Tests

### 8.1 Automated Security Scans

```yaml
# .github/workflows/security.yml
- name: npm audit
  run: npm audit --audit-level=high

- name: OWASP ZAP Scan
  uses: zaproxy/action-full-scan@v0.5.0
  with:
    target: 'https://staging.webservicers.com'
    rules_file_name: '.zap/rules.tsv'
    cmd_options: '-a'

- name: Snyk Dependency Scan
  uses: snyk/actions/node@master
  with:
    command: monitor
    severity-threshold: high
```

### 8.2 Penetration Test Checklist

| Test | Method | Expected |
|------|--------|----------|
| SQL Injection | Payload in all inputs | Blocked/Parameterized |
| XSS | `<script>alert(1)</script>` in forms | Sanitized/CSP blocks |
| CSRF | Missing token on POST | 403 Forbidden |
| Auth Bypass | Access `/admin` without login | 401/Redirect to login |
| IDOR | Access `/dashboard/orders/OTHER_ID` | 403 Forbidden |
| Rate Limit | 20 rapid login attempts | 429 Too Many Requests |
| File Upload | `.php`, `.exe`, large files | Rejected |
| Webhook Replay | Duplicate payment webhook | Idempotent (no double charge) |

---

## 9. Test Data Management

### 9.1 Test Fixtures

```typescript
// tests/fixtures/users.ts
export const testUsers = {
  customer: {
    email: 'customer@test.webservicers.com',
    password: 'CustomerPass123!',
    name: 'Test Customer',
    role: 'USER',
  },
  admin: {
    email: 'admin@test.webservicers.com',
    password: 'AdminPass123!',
    name: 'Test Admin',
    role: 'ADMIN',
  },
  staff: {
    email: 'staff@test.webservicers.com',
    password: 'StaffPass123!',
    name: 'Test Staff',
    role: 'STAFF',
    departmentId: 'dept_support',
  },
};

// tests/fixtures/products.ts
export const testProducts = {
  seoStandard: {
    name: 'SEO Standard',
    slug: 'seo-standard',
    type: 'SERVICE',
    category: 'seo',
    packages: [
      { tier: 'STANDARD', name: 'Standard', priceCents: 19900, billingCycle: 'MONTHLY' },
      { tier: 'GROWTH', name: 'Growth', priceCents: 39900, billingCycle: 'MONTHLY' },
    ],
  },
  smmFollowers: {
    name: 'Instagram Followers',
    slug: 'ig-followers',
    type: 'SMM',
    externalId: '12345',
    category: 'instagram',
    ratePerThousand: 5.00,
    minQty: 100,
    maxQty: 10000,
  },
};
```

### 9.2 Database Seeding for Tests

```typescript
// tests/utils/seed.ts
export async function seedTestDatabase(prisma: PrismaClient) {
  // Clean slate
  await prisma.$executeRawUnsafe(`SET FOREIGN_KEY_CHECKS = 0`);
  for (const model of ['order_items', 'orders', 'invoices', 'users', 'products']) {
    await prisma.$executeRawUnsafe(`TRUNCATE TABLE ${model}`);
  }
  await prisma.$executeRawUnsafe(`SET FOREIGN_KEY_CHECKS = 1`);
  
  // Seed reference data
  await prisma.currency.createMany({ data: currencies, skipDuplicates: true });
  await prisma.role.createMany({ data: roles, skipDuplicates: true });
  await prisma.paymentGateway.createMany({ data: gateways, skipDuplicates: true });
  
  // Seed test users
  for (const [key, user] of Object.entries(testUsers)) {
    await prisma.user.create({ data: { ...user, passwordHash: await hash(user.password) } });
  }
  
  // Seed test products
  for (const product of Object.values(testProducts)) {
    const created = await prisma.product.create({ data: omit(product, 'packages') });
    for (const pkg of product.packages) {
      await prisma.productPackage.create({ data: { ...pkg, productId: created.id } });
    }
  }
}
```

---

## 10. CI/CD Pipeline

### 10.1 Pipeline Stages

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on: [push, pull_request]

jobs:
  lint-and-typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck

  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run test:unit -- --coverage
      - uses: codecov/codecov-action@v3

  integration-tests:
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8.4
        env: { MYSQL_ROOT_PASSWORD: test, MYSQL_DATABASE: test }
        ports: [3306:3306]
        options: --health-cmd="mysqladmin ping" --health-interval=10s
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npx prisma migrate deploy
        env: { DATABASE_URL: mysql://root:test@localhost:3306/test }
      - run: npm run test:integration

  build:
    runs-on: ubuntu-latest
    needs: [lint-and-typecheck, unit-tests, integration-tests]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v3
        with: { name: build, path: .next/, retention-days: 1 }

  e2e-tests:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run test:e2e
        env: { TEST_BASE_URL: http://localhost:3000 }
      - uses: actions/upload-artifact@v3
        if: failure()
        with: { name: playwright-report, path: playwright-report/ }

  visual-tests:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run test:visual
      - uses: actions/upload-artifact@v3
        if: failure()
        with: { name: visual-diffs, path: test-results/visual-diffs/ }

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm audit --audit-level=high
      - name: OWASP ZAP Scan
        uses: zaproxy/action-full-scan@v0.5.0
        with: { target: 'https://staging.webservicers.com' }
```

### 10.2 Deployment Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  release:
    types: [published]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - name: Build deployment package
        run: npm run package:cpanel
      - name: Upload to cPanel
        uses: appleboy/scp-action@v0.1.4
        with:
          host: ${{ secrets.CPANEL_HOST }}
          username: ${{ secrets.CPANEL_USER }}
          key: ${{ secrets.CPANEL_SSH_KEY }}
          source: "webservicers-deploy.zip"
          target: "/home/${{ secrets.CPANEL_USER }}/"
      - name: Extract and Deploy
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.CPANEL_HOST }}
          username: ${{ secrets.CPANEL_USER }}
          key: ${{ secrets.CPANEL_SSH_KEY }}
          script: |
            cd /home/${{ secrets.CPANEL_USER }}
            unzip -o webservicers-deploy.zip
            npx prisma migrate deploy
            touch tmp/restart.txt
      - name: Health Check
        run: |
          sleep 10
          curl -f https://${{ secrets.PROD_URL }}/api/health/readiness
```

---

## 11. Test Execution Commands

```bash
# Local Development
npm run test              # Unit tests (watch mode)
npm run test:unit         # Unit tests (CI mode)
npm run test:integration  # Integration tests (requires MySQL)
npm run test:e2e          # E2E tests (requires dev server)
npm run test:visual       # Visual regression
npm run test:performance  # Load tests (k6)
npm run test:security     # Security scans
npm run test:all          # Full suite

# Coverage
npm run test:coverage     # Generate coverage report
open coverage/index.html  # View HTML report

# Debugging
npm run test:unit -- --reporter=verbose
npm run test:e2e -- --headed --debug
```

---

## 12. Quality Gates

### 12.1 Merge Requirements

| Gate | Threshold | Enforcement |
|------|-----------|-------------|
| **TypeScript** | Zero errors | Required |
| **ESLint** | Zero errors | Required |
| **Unit Tests** | 80% coverage | Required |
| **Integration Tests** | 100% pass | Required |
| **E2E Tests** | 100% pass | Required |
| **Visual Regression** | 0 pixel diff (threshold 0.1%) | Required |
| **Security Audit** | 0 high/critical | Required |
| **Bundle Size** | < 500KB JS (gzipped) | Warning |
| **Lighthouse** | Performance ≥ 90, Accessibility ≥ 95 | Required |

### 12.2 Release Criteria

| Criteria | Definition |
|----------|------------|
| **All CI checks pass** | Green across all pipeline stages |
| **No critical bugs** | Zero P0/P1 issues open |
| **Visual fidelity ≥ 90%** | All baseline comparisons pass |
| **Performance budgets met** | Lighthouse scores achieved |
| **Security scan clean** | No high/critical vulnerabilities |
| **Documentation updated** | CHANGELOG, README, API docs |
| **Migration tested** | Fresh DB + migration deploy works |

---

## 13. Test Environment Strategy

| Environment | Purpose | Data | External Services |
|-------------|---------|------|-------------------|
| **Local** | Development | SQLite/Seeded | Mocks |
| **CI** | Automated testing | MySQL Testcontainers | Mocks |
| **Staging** | Pre-production verification | Production-like (anonymized) | Test/Sandbox keys |
| **Production** | Live | Real | Live keys |

---

*Test strategy completed: 2026-12-01*
*Comprehensive QA approach covering unit, integration, E2E, visual, performance, and security*
*Designed for CI/CD automation with quality gates at every stage*
*Ready for implementation alongside Phase 2 development*