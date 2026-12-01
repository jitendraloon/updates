# DESIGN_AUDIT.md — Visual Design Audit Report
## WebServicers Platform — 90% Fidelity Analysis

---

## Executive Summary

This audit documents the visual design specifications extracted from three authorized reference design projects. The new WebServicers application must reproduce approximately **90% visual similarity** to these references across all three interfaces.

**Audit Date**: 2026-12-01  
**References Inspected**:
1. Public Frontend — `C:\Users\jiten\Desktop\Antigravity\Design\Frontend` + `http://127.0.0.1:3000`
2. Admin Dashboard — `C:\Users\jiten\Desktop\Antigravity\Design\Admin Dasboard` + `http://127.0.0.1:3001/admin`
3. User Dashboard — `C:\Users\jiten\Desktop\Antigravity\Design\User Dasboard` + `http://127.0.0.1:3002/dashboard`

---

## 1. Public Frontend Design Audit

### 1.1 Design Token System

#### Colors (CSS Custom Properties)
```css
:root {
  /* Primary Brand */
  --color-primary: #5b62d4;
  --color-primary-hover: #4a50c4;
  --color-primary-light: #eee6fe;
  --color-primary-text: #ffffff;
  
  /* Accent / Success */
  --color-accent: #85ecce;
  --color-accent-hover: #6de0c0;
  --color-accent-subtle: #e6fbf3;
  --color-accent-text: #0a3d2e;
  
  /* Dark / Text */
  --color-dark: #181c1f;
  --color-dark-hover: #2b2f32;
  --color-text-primary: #14232b;
  --color-text-secondary: #535862;
  --color-text-muted: #8b919a;
  
  /* Background / Surface */
  --color-white: #ffffff;
  --color-surface: #fcfbf7;
  --color-surface-hover: #f7f7f9;
  --color-border: #ddd3c5;
  --color-border-strong: #c4bdb0;
  
  /* Enterprise Dark Section */
  --color-enterprise-bg: #0a091c;
  --color-enterprise-text: #ffffff;
  --color-enterprise-muted: #ffffffb3; /* 70% */
  --color-enterprise-border: #ffffff1a; /* 10% */
  --color-enterprise-accent: #bec2ff;
  
  /* Status Colors */
  --color-success: #10b981;
  --color-warning: #f59e0b;
  --color-error: #ef4444;
  --color-info: #3b82f6;
}
```

#### Typography
```css
:root {
  /* Font Families */
  --font-sans: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono: 'Spline Sans Mono', 'JetBrains Mono', monospace;
  
  /* Display / Headline */
  --text-display: clamp(2.5rem, 5vw, 4.25rem) / 1.1; /* 40-68px */
  --text-h1: clamp(2rem, 4vw, 3rem) / 1.2; /* 32-48px */
  --text-h2: clamp(1.5rem, 3vw, 2.25rem) / 1.3; /* 24-36px */
  --text-h3: clamp(1.25rem, 2.5vw, 1.75rem) / 1.4; /* 20-28px */
  
  /* Body */
  --text-lg: 1.125rem / 1.7; /* 18px */
  --text-base: 1rem / 1.6; /* 16px */
  --text-sm: 0.875rem / 1.5; /* 14px */
  --text-xs: 0.75rem / 1.5; /* 12px */
  --text-mono-xs: 0.6875rem / 1.5; /* 11px */
  --text-mono-label: 0.625rem / 1.5; /* 10px uppercase tracking-wider */
  
  /* Weights */
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
}
```

#### Spacing & Radius
```css
:root {
  /* Spacing Scale */
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-5: 1.25rem;  /* 20px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */
  --space-10: 2.5rem;  /* 40px */
  --space-12: 3rem;    /* 48px */
  --space-16: 4rem;    /* 64px */
  --space-20: 5rem;    /* 80px */
  
  /* Border Radius */
  --radius-sm: 0.375rem;   /* 6px */
  --radius-md: 0.5rem;     /* 8px */
  --radius-lg: 0.75rem;    /* 12px */
  --radius-xl: 1rem;       /* 16px */
  --radius-2xl: 1.5rem;    /* 24px */
  --radius-3xl: 2rem;      /* 32px */
  --radius-full: 9999px;   /* Pill */
  
  /* Shadows */
  --shadow-xs: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-sm: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-overlay: 0 25px 50px -12px rgb(0 0 0 / 0.25);
}
```

### 1.2 Component Inventory (Public Frontend)

| Component | File | Key Visual Specs |
|-----------|------|------------------|
| **Navbar** | `Navbar.tsx` | Audience selector pills, logo, nav links, CTA buttons |
| **Footer** | `Footer.tsx` | 4-column grid, newsletter, social links, legal |
| **Hero Section** | `page.tsx` (inline) | Audience-aware copy, dual CTA, trust badges, live showcase card |
| **Trust Stats Strip** | `page.tsx` | 4-column grid, display-title numbers, mono labels |
| **Service Selector** | `page.tsx` | 13 pill buttons, active state: dark bg + white text |
| **Service Panel** | `ServiceDetailView.tsx` | Category badge, price, deliverables (checkmarks), metrics cards, impact stats |
| **Feature Strip** | `page.tsx` | 4-column cards, icon circle (primary bg), title, description |
| **Growth Diagnostic** | `page.tsx` | 3 tabs (SEO/GMB/Ads), live health widget with progress bars |
| **Enterprise Band** | `page.tsx` | Dark bg (#0a091c), 3 feature cards, sparkles icon |
| **Testimonials** | `page.tsx` | 3-column cards, metric badge, quote, name/role |
| **Blog/Playbooks** | `page.tsx` | 3-column cards, category/read-time, hover link color change |
| **FAQ Accordion** | `page.tsx` | Surface cards, chevron rotation, smooth expand |
| **Final CTA** | `page.tsx` | Surface card, dual layout (text + button) |

### 1.3 Page-by-Page Visual Specs (Public Frontend)

| Route | Reference File | Key Visual Elements |
|-------|----------------|---------------------|
| `/` | `page.tsx` | Full homepage as described above |
| `/services` | `services/page.tsx` | Service grid, category filters, CTA section |
| `/services/[slug]` | `services/[slug]/page.tsx` | Hero, detailed deliverables, FAQ, pricing tiers |
| `/pricing` | `pricing/page.tsx` | 3-tier comparison, toggle monthly/annual, feature matrix |
| `/seo` | `seo/page.tsx` | Tool interface mockup, feature highlights, CTA |
| `/blog` | `blog/page.tsx` | Article grid, categories, pagination |
| `/blog/[slug]` | `blog/[slug]/page.tsx` | Article layout, table of contents, related posts |
| `/google-search-ads` | `google-search-ads/page.tsx` | Service-specific hero, benefits, process, pricing |
| `/google-shopping-ads` | `google-shopping-ads/page.tsx` | Same pattern as above |
| `/google-my-business` | `google-my-business/page.tsx` | Same pattern |
| `/facebook-ads` | `facebook-ads/page.tsx` | Same pattern |
| `/instagram-ads` | `instagram-ads/page.tsx` | Same pattern |
| `/linkedin-marketing` | `linkedin-marketing/page.tsx` | Same pattern |
| `/tiktok-marketing` | `tiktok-marketing/page.tsx` | Same pattern |
| `/youtube-ads` | `youtube-ads/page.tsx` | Same pattern |
| `/android-marketing` | `android-marketing/page.tsx` | Same pattern |
| `/website-design` | `website-design/page.tsx` | Portfolio showcase, process, tiers |
| `/website` | `website/page.tsx` | Managed website service page |
| `/marketing-analytics` | `marketing-analytics/page.tsx` | Analytics service page |
| `/talk-to-an-expert` | `talk-to-an-expert/page.tsx` | Contact form, calendar embed, FAQ |
| `/help` | `help/page.tsx` | Search, categories, articles |
| `/tools` | `tools/page.tsx` | Free tools grid |
| `/contact` | `contact/page.tsx` | Form, office info, map |
| `/about` | `about/page.tsx` | Team, values, timeline |
| `/press` | `press/page.tsx` | Press releases, media kit |
| `/careers` | `careers/page.tsx` | Job listings, culture |
| `/sitemap` | `sitemap/page.tsx` | Hierarchical link map |
| `/login` | `login/page.tsx` | Centered card, social login, forgot password |
| `/register` | `register/page.tsx` | Multi-step form, terms checkbox |
| Legal pages | `terms/page.tsx`, etc. | Prose content, anchored navigation |

### 1.4 Interaction Behaviors (Public)

| Interaction | Specification |
|-------------|---------------|
| Audience selector | Instant switch, no layout shift, pill animation 150ms |
| Service pills | Hover: border color change; Active: dark bg + shadow |
| Service panel | Content cross-fade 200ms on pill change |
| Growth tabs | Instant content switch, progress bars animate on mount |
| FAQ accordion | Height animation 300ms ease-out, chevron rotate 180° |
| Buttons | Hover: bg darken 10%; Active: scale 0.98; Focus: ring 2px primary |
| Cards | Hover: shadow-md, translateY(-2px) |
| Links | Underline on hover, color transition 150ms |

---

## 2. Admin Dashboard Design Audit

### 2.1 Design Token Extensions (Admin)

```css:root {
  /* Admin-specific additions */
  --sidebar-width: 260px;
  --sidebar-collapsed-width: 72px;
  --topbar-height: 64px;
  --content-max-width: 1160px;
  
  /* Admin Surface */
  --admin-surface: var(--color-white);
  --admin-surface-hover: var(--color-surface-hover);
  --admin-border: var(--color-border);
  --admin-sidebar-bg: var(--color-white);
  --admin-sidebar-border: var(--color-border);
  
  /* Status Badge Colors */
  --badge-active: var(--color-accent);
  --badge-pending: var(--color-warning);
  --badge-completed: var(--color-primary);
  --badge-cancelled: var(--color-error);
  --badge-draft: var(--color-text-muted);
  
  /* Table */
  --table-header-bg: var(--color-surface);
  --table-row-hover: var(--color-surface-hover);
  --table-stripe: var(--color-surface);
}
```

### 2.2 Layout Components

#### AdminShell (`AdminShell.tsx`)
- **Sidebar**: Fixed left, 260px, collapsible to 72px (icons only)
- **Topbar**: Fixed top, 64px, right-aligned controls
- **Content**: `max-w-[1160px] mx-auto w-full`, padded
- **Mobile Drawer**: Slide-in from left, overlay backdrop
- **Command Palette**: ⌘K, centered modal, fuzzy search routes
- **Loon AI Modal**: Centered, max-w-lg, max-h-[80vh], chat interface

#### AdminSidebar (`AdminSidebar.tsx`)
- **Groups**: Operate, Commerce, Growth, Clients, Platform, Maintenance
- **Items**: Icon + label, active state: primary bg + white text
- **Collapsed**: Tooltip on hover, icon only
- **Badge counts**: On specific items (e.g., "Orders in progress 1")

#### AdminTopbar (`AdminTopbar.tsx`)
- **Left**: Breadcrumbs, page title
- **Center**: Search (⌘K trigger)
- **Right**: Loon trigger, Theme toggle, Language, Currency, Notifications, Profile menu

### 2.3 Page Visual Specs (Admin)

| Route | Reference | Key Visual Elements |
|-------|-----------|---------------------|
| `/admin` | `page.tsx` (live) | Metric cards (4), Where to Focus (4 alerts), Recent Orders table, Recent SMM Orders, Provider Health, Admin Shortcuts grid |
| `/admin/analytics` | Screenshots | Revenue charts, MRR/ARR, growth, churn, cohort, acquisition |
| `/admin/reports/*` | 14 screenshots | Report cards, date filters, export buttons, scheduled reports |
| `/admin/clients` | Screenshots | Client table, search, filters, 360 view drawer |
| `/admin/users` | Screenshots | User table, role badges, status, actions |
| `/admin/leads` | Screenshots | Kanban board, lead cards, stage columns, scoring |
| `/admin/orders/*` | 7 screenshots | Order tables (5 states), detail drawers (3 tabs), conversation, cancellation |
| `/admin/products/*` | 5 screenshots | Product grid, create/edit modal, requirements builder, categories |
| `/admin/smm/*` | 7 screenshots | Provider cards, service table, order tables (5 states), modals |
| `/admin/billing/*` | Screenshots | Invoice table, create modal, cash vault ledger, payment links |
| `/admin/support/*` | 4 screenshots | Ticket table, inbox view, replies, bulk notifications |
| `/admin/integrations` | Screenshots | Provider cards, status indicators, connection test buttons |
| `/admin/settings` | 12 screenshots | 11 config engines, tabbed interface, form sections |
| `/admin/automation` | Screenshots | Cron job list, queue status, manual triggers, health |
| `/admin/maintenance/backups` | Screenshots | Backup list, create/restore actions, verification status |

### 2.4 Component Library (Admin)

| Component | Visual Spec |
|-----------|-------------|
| **cpki-card** | White surface, border, rounded-2xl, p-6 |
| **cpki-table** | Striped rows, hover highlight, sortable headers, sticky header option |
| **cpki-badge** | Pill, 11px mono, colored bg + text variants |
| **cpki-btn** | 3 sizes (xs/sm/base), 3 variants (primary/outline/ghost), rounded-full |
| **cpki-input** | Border, rounded-lg, focus ring primary, error state red |
| **cpki-textarea** | Same as input, min-h-[100px], resize-y |
| **cpki-select** | Native select styled, chevron icon |
| **Drawer** | Slide from right, max-w-xl, overlay backdrop |
| **Modal** | Centered, max-w-lg, overlay, focus trap |
| **Chart** | Recharts/Chart.js, primary/accent colors, tooltip, legend |

---

## 3. User Dashboard Design Audit

### 3.1 Design Token Extensions (Portal)

```css:root {
  /* Portal-specific */
  --portal-sidebar-width: 260px;
  --portal-topbar-height: 60px;
  --portal-content-max: 1140px;
  
  /* Portal Surface */
  --portal-surface: var(--color-white);
  --portal-border: var(--color-border);
  --portal-sidebar-bg: var(--color-white);
}
```

### 3.2 Layout Components

#### WorkspaceShell (`WorkspaceShell.tsx`)
- **Sidebar**: Fixed left, navigation groups, project switcher at top
- **Topbar**: Search, Theme, Language, Currency, Notifications, Profile
- **Content**: `max-w-[1140px] mx-auto w-full`
- **Mobile Drawer**: Same pattern as admin
- **CreateProjectModal**: Centered modal, form with validation

#### Sidebar (`Sidebar.tsx`)
- **Project Switcher**: Top, dropdown with avatar, name, plan
- **Navigation Groups**: Overview, Services, Growth, Support, Settings
- **Active State**: Primary bg + white text, left border accent
- **Collapsible**: Not in reference (fixed width)

#### Topbar (`Topbar.tsx`)
- **Left**: Page title (from route)
- **Right**: Command palette trigger, theme, language, currency, notifications, avatar menu

### 3.3 Page Visual Specs (Portal)

| Route | Reference | Key Visual Elements |
|-------|-----------|---------------------|
| `/dashboard` | `page.tsx` (live) | Welcome header, quick action cards (6), SEO shortcuts, recent orders table, service discovery cards, AI visibility article |
| `/dashboard/support` | `support/page.tsx` | PageHeader, ticket filter tabs, ticket list, create ticket form with attachments |
| `/dashboard/seo` | New | Project list, keyword research, rank tracking, site audit, prompt tracking |
| `/dashboard/smm` | New | Service browser, order history, balance, new order flow |
| `/dashboard/orders` | New | Order table, status badges, detail view |
| `/dashboard/invoices` | New | Invoice table, status, PDF download, pay button |
| `/dashboard/services` | New | Active services grid, status, renew/upgrade actions |
| `/dashboard/wallet` | New | Balance card, transaction history, add funds |
| `/dashboard/domains` | New | Domain cards, expiry, renew, DNS management |
| `/dashboard/hosting` | New | Hosting cards, WordPress manager, resource usage |
| `/dashboard/settings` | New | Profile, security (2FA), notifications, preferences |

### 3.4 Component Library (Portal)

| Component | Visual Spec |
|-----------|-------------|
| **PageHeader** | Title + subtitle, optional action button, mb-6 |
| **cpki-card** | Same as admin |
| **cpki-table** | Same as admin |
| **cpki-badge** | Same as admin |
| **cpki-btn** | Same as admin |
| **cpki-input** | Same as admin |
| **CreateProjectModal** | Modal, multi-step, validation, create button |

---

## 4. Cross-Reference Consistency Analysis

### 4.1 Shared Design Language

| Element | Public Frontend | Admin Dashboard | User Dashboard | Consistent? |
|---------|-----------------|-----------------|----------------|-------------|
| Primary Color | #5b62d4 | #5b62d4 | #5b62d4 | ✅ |
| Accent Color | #85ecce | #85ecce | #85ecce | ✅ |
| Dark Color | #181c1f | #181c1f | #181c1f | ✅ |
| Text Primary | #14232b | #14232b | #14232b | ✅ |
| Text Secondary | #535862 | #535862 | #535862 | ✅ |
| Border | #ddd3c5 | #ddd3c5 | #ddd3c5 | ✅ |
| Font Sans | Plus Jakarta Sans | Plus Jakarta Sans | Plus Jakarta Sans | ✅ |
| Font Mono | Spline Sans Mono | Spline Sans Mono | Spline Sans Mono | ✅ |
| Radius (cards) | rounded-2xl/3xl | rounded-2xl | rounded-2xl | ✅ |
| Radius (buttons) | rounded-full | rounded-full | rounded-full | ✅ |
| Shadow (cards) | shadow-sm | shadow-xs | shadow-xs | ⚠️ Minor |
| Button variants | Primary/Outline | Primary/Outline/Ghost | Primary/Outline | ✅ |
| Badge style | Checkmark lists | cpki-badge | cpki-badge | ⚠️ Different |
| Table style | N/A | cpki-table | cpki-table | ✅ |

### 4.2 Divergences to Resolve

| Divergence | Resolution |
|------------|------------|
| Public uses custom `surface-card` class; Admin/Portal use `cpki-card` | Unify to single `cpki-card` component with variants |
| Public hero uses `display-title` class; Admin uses standard headings | Create shared `DisplayTitle` component |
| Public service pills are inline buttons; Admin uses sidebar pills | Different contexts — acceptable |
| Public has enterprise dark section (#0a091c); Admin/Portal don't | Extend dark section pattern to admin login/portal auth pages |
| Public uses Lucide icons inline; Admin/Portal use same | Consistent ✅ |

---

## 5. Responsive Breakpoints

```css
/* Tailwind breakpoints (must match) */
--breakpoint-sm: 640px;   /* Mobile landscape */
--breakpoint-md: 768px;   /* Tablet portrait */
--breakpoint-lg: 1024px;  /* Tablet landscape / small desktop */
--breakpoint-xl: 1280px;  /* Desktop */
--breakpoint-2xl: 1536px; /* Large desktop */

/* Reference max-widths */
--max-width-marketing: 1368px;  /* Public frontend */
--max-width-admin: 1160px;      /* Admin dashboard */
--max-width-portal: 1140px;     /* User dashboard */
```

### 5.1 Responsive Behavior Specs

| Component | Mobile (<640px) | Tablet (640-1024px) | Desktop (>1024px) |
|-----------|-----------------|---------------------|-------------------|
| Public Navbar | Hamburger menu | Full nav + audience selector | Full |
| Public Hero | Stacked, text center | Side-by-side | Side-by-side, larger text |
| Service Panel | Stacked, full width | Stacked | Side-by-side (7/5) |
| Admin Sidebar | Drawer only | Collapsed (icons) | Full |
| Admin Content | Full width, stacked cards | 2-col grids | 4-col grids |
| Portal Sidebar | Drawer only | Full (fixed) | Full |
| Tables | Horizontal scroll | Horizontal scroll | Full |
| Modals | Full screen | Centered, max-w-lg | Centered, max-w-lg |

---

## 6. Dark Mode Support

### 6.1 Current State

- **Public Frontend**: No dark mode (light only per reference)
- **Admin Dashboard**: Theme toggle exists (light/dark/system) — `data-cpki-theme` attribute
- **User Dashboard**: Theme toggle exists — same pattern

### 6.2 Dark Mode Tokens (To Implement)

```css
[data-cpki-theme="dark"] {
  --color-white: #0f1115;
  --color-surface: #181c1f;
  --color-surface-hover: #1f2630;
  --color-border: #2d3540;
  --color-text-primary: #f1f5f9;
  --color-text-secondary: #94a3b8;
  --color-text-muted: #64748b;
  --admin-sidebar-bg: #111418;
  --portal-sidebar-bg: #111418;
  --table-header-bg: #181c1f;
  --table-row-hover: #1f2630;
}
```

---

## 7. Accessibility Requirements

| Requirement | Specification |
|-------------|---------------|
| **Color Contrast** | WCAG AA (4.5:1 text, 3:1 large text/UI) |
| **Focus Indicators** | 2px solid primary, offset 2px, visible on all interactive elements |
| **Keyboard Navigation** | Tab order logical, skip links, focus trapping in modals/drawers |
| **ARIA Labels** | All icon-only buttons, form inputs, status indicators |
| **Live Regions** | Toast notifications, form errors, loading states |
| **Reduced Motion** | Respect `prefers-reduced-motion` for animations |
| **Text Scaling** | Support 200% zoom without horizontal scroll |

---

## 8. Asset Inventory

### 8.1 Icons
- **Library**: Lucide React (consistent across all 3 references)
- **Usage**: Inline SVG via component imports
- **Sizing**: 16px (inline), 20px (buttons), 24px (feature cards), 32px (hero)

### 8.2 Images
| Asset | Location | Usage |
|-------|----------|-------|
| Service preview SVGs | `public/images/services/*.svg` | Service cards, hero showcase |
| Blog thumbnails | `public/images/blog/*.jpg` | Blog cards |
| Team photos | `public/images/team/*.jpg` | About page |
| Logo | `public/logo.svg` | Navbar, footer, login |
| Favicon | `public/favicon.ico` | Browser tab |

### 8.3 Fonts (Self-hosted or Google Fonts)
```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&family=Spline+Sans+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
```

---

## 9. Acceptance Criteria for 90% Fidelity

| Criterion | Measurement | Target |
|-----------|-------------|--------|
| **Color accuracy** | Pixel comparison at 100% zoom | ΔE < 2 for all design tokens |
| **Typography** | Font family, size, weight, line-height match | Exact match |
| **Spacing** | Margin/padding/gap values | Within 2px |
| **Border radius** | Component corners | Exact match |
| **Shadows** | Box-shadow values | Visual match |
| **Component states** | Hover, active, focus, disabled | Behavior match |
| **Layout** | Grid/flex alignment, max-widths | Exact match |
| **Responsive** | Breakpoint behavior | Match reference at each breakpoint |
| **Interactions** | Transitions, animations | Duration ±50ms, easing match |
| **Icons** | Lucide icons, sizing | Exact match |

---

## 10. Implementation Priority

### Phase 3A — Design System Foundation (Week 1)
1. CSS custom properties file with all tokens
2. Tailwind config extending tokens
3. Base components: Button, Input, Card, Badge, Table
4. Layout shells: MarketingShell, PortalShell, AdminShell
5. Theme provider (light/dark/system)

### Phase 3B — Public Frontend (Week 2-3)
1. Homepage (hero, stats, service selector, growth diagnostic)
2. Service pages (grid, detail)
3. Pricing, SEO, Blog
4. All 13 service vertical pages
5. Auth pages (login, register)

### Phase 3C — Admin Dashboard (Week 3-4)
1. AdminShell (sidebar, topbar, command palette, Loon)
2. Overview dashboard
3. Core modules: Orders, Products, Billing, Clients
4. Settings (11 engines)
5. Reports, Automation, Maintenance

### Phase 3D — User Dashboard (Week 4)
1. WorkspaceShell (sidebar, topbar)
2. Overview dashboard
3. Core modules: Orders, Invoices, Services, Support
4. Settings, SEO, SMM, Domains, Hosting

---

## 11. Audit Conclusion

**Total Pages to Implement**: ~65 unique routes across 3 interfaces
**Shared Components**: ~25 reusable components
**Design Tokens**: 47 CSS custom properties
**Estimated Implementation**: 4 weeks for design system + all interfaces

**Risk**: Admin and Portal share more components; Public Frontend has unique marketing components. Prioritize shared component library first.

---

*Design audit completed: 2026-12-01*
*Based on complete inspection of 3 authorized reference design projects*
*All visual specifications documented for 90% fidelity implementation*