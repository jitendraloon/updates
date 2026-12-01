# DESIGN_IMPLEMENTATION_CHECKLIST.md — 90% Fidelity Verification Checklist
## WebServicers Platform — Visual Implementation Quality Gates

---

## Overview

This checklist defines the acceptance criteria for achieving **approximately 90% visual similarity** to the three authorized design references. Each item must be verified before marking a page/component complete.

**Verification Method**: Side-by-side screenshot comparison at matching viewport sizes (1920px, 1366px, 768px, 375px).

---

## 1. Design Token Verification (Global)

### 1.1 Colors
| Token | Reference Value | Implemented | Verified | Notes |
|-------|-----------------|-------------|----------|-------|
| `--color-primary` | `#5b62d4` | ☐ | ☐ | Primary brand |
| `--color-primary-hover` | `#4a50c4` | ☐ | ☐ | Button hover |
| `--color-primary-light` | `#eee6fe` | ☐ | ☐ | Badge backgrounds |
| `--color-accent` | `#85ecce` | ☐ | ☐ | Success/accent |
| `--color-accent-light` | `#e6fbf3` | ☐ | ☐ | Badge backgrounds |
| `--color-dark` | `#181c1f` | ☐ | ☐ | Dark buttons/text |
| `--color-dark-hover` | `#2b2f32` | ☐ | ☐ | Dark button hover |
| `--color-text-primary` | `#14232b` | ☐ | ☐ | Primary text |
| `--color-text-secondary` | `#535862` | ☐ | ☐ | Secondary text |
| `--color-text-muted` | `#8b919a` | ☐ | ☐ | Muted text |
| `--color-white` | `#ffffff` | ☐ | ☐ | White surface |
| `--color-surface` | `#fcfbf7` | ☐ | ☐ | Light surface |
| `--color-surface-hover` | `#f7f7f9` | ☐ | ☐ | Hover surface |
| `--color-border` | `#ddd3c5` | ☐ | ☐ | Default border |
| `--color-border-strong` | `#c4bdb0` | ☐ | ☐ | Strong border |
| `--color-enterprise-bg` | `#0a091c` | ☐ | ☐ | Enterprise section |
| `--color-enterprise-border` | `#ffffff1a` | ☐ | ☐ | Enterprise borders |
| `--color-enterprise-accent` | `#bec2ff` | ☐ | ☐ | Enterprise accents |
| `--color-success` | `#10b981` | ☐ | ☐ | Success state |
| `--color-warning` | `#f59e0b` | ☐ | ☐ | Warning state |
| `--color-error` | `#ef4444` | ☐ | ☐ | Error state |
| `--color-info` | `#3b82f6` | ☐ | ☐ | Info state |

### 1.2 Typography
| Token | Reference Value | Implemented | Verified | Notes |
|-------|-----------------|-------------|----------|-------|
| `--font-sans` | `'Plus Jakarta Sans'` | ☐ | ☐ | UI font |
| `--font-mono` | `'Spline Sans Mono'` | ☐ | ☐ | Mono font |
| `--text-display` | `clamp(2.5rem, 5vw, 4.25rem)/1.1` | ☐ | ☐ | Hero headlines |
| `--text-h1` | `clamp(2rem, 4vw, 3rem)/1.2` | ☐ | ☐ | Page titles |
| `--text-h2` | `clamp(1.5rem, 3vw, 2.25rem)/1.3` | ☐ | ☐ | Section headers |
| `--text-h3` | `clamp(1.25rem, 2.5vw, 1.75rem)/1.4` | ☐ | ☐ | Card titles |
| `--text-base` | `1rem/1.6` | ☐ | ☐ | Body text |
| `--text-sm` | `0.875rem/1.5` | ☐ | ☐ | Small text |
| `--text-xs` | `0.75rem/1.5` | ☐ | ☐ | Extra small |
| `--text-mono-xs` | `0.6875rem/1.5` | ☐ | ☐ | Mono 11px |
| `--text-mono-label` | `0.625rem/1.5` uppercase | ☐ | ☐ | Labels 10px |

### 1.3 Spacing & Radius
| Token | Reference Value | Implemented | Verified | Notes |
|-------|-----------------|-------------|----------|-------|
| `--space-4` | `1rem` (16px) | ☐ | ☐ | Base unit |
| `--space-6` | `1.5rem` (24px) | ☐ | ☐ | Section gap |
| `--space-8` | `2rem` (32px) | ☐ | ☐ | Large gap |
| `--radius-md` | `0.5rem` (8px) | ☐ | ☐ | Input/button |
| `--radius-xl` | `1rem` (16px) | ☐ | ☐ | Cards |
| `--radius-2xl` | `1.5rem` (24px) | ☐ | ☐ | Large cards |
| `--radius-3xl` | `2rem` (32px) | ☐ | ☐ | Hero cards |
| `--radius-full` | `9999px` | ☐ | ☐ | Pills |

### 1.4 Shadows
| Token | Reference Value | Implemented | Verified | Notes |
|-------|-----------------|-------------|----------|-------|
| `--shadow-xs` | `0 1px 2px 0 rgb(0 0 0 / 0.05)` | ☐ | ☐ | Subtle |
| `--shadow-sm` | `0 1px 3px...` | ☐ | ☐ | Cards |
| `--shadow-md` | `0 4px 6px...` | ☐ | ☐ | Elevated |
| `--shadow-overlay` | `0 25px 50px -12px...` | ☐ | ☐ | Modals |

---

## 2. Component Verification

### 2.1 Button Component
| State | Visual Spec | Implemented | Verified | Screenshot Match |
|-------|-------------|-------------|----------|------------------|
| Primary (base) | `h-12 px-6 bg-dark text-white rounded-full` | ☐ | ☐ | ☐ |
| Primary hover | `bg-dark-hover` | ☐ | ☐ | ☐ |
| Primary active | `scale-[0.98]` | ☐ | ☐ | ☐ |
| Primary focus | `ring-2 ring-primary ring-offset-2` | ☐ | ☐ | ☐ |
| Outline (base) | `h-12 px-6 border border-border bg-white text-text-primary rounded-full` | ☐ | ☐ | ☐ |
| Outline hover | `bg-surface-hover` | ☐ | ☐ | ☐ |
| Ghost (base) | `h-12 px-6 bg-transparent text-text-primary rounded-full` | ☐ | ☐ | ☐ |
| Ghost hover | `bg-surface-hover` | ☐ | ☐ | ☐ |
| Danger | `bg-error text-white` | ☐ | ☐ | ☐ |
| Size xs | `h-8 px-3 text-mono-xs` | ☐ | ☐ | ☐ |
| Size sm | `h-10 px-4 text-sm` | ☐ | ☐ | ☐ |
| Size lg | `h-14 px-8 text-lg` | ☐ | ☐ | ☐ |
| Loading spinner | Centered, `animate-spin` | ☐ | ☐ | ☐ |
| Icon left/right | `gap-2`, proper alignment | ☐ | ☐ | ☐ |
| Full width | `w-full` | ☐ | ☐ | ☐ |

### 2.2 Input Component
| State | Visual Spec | Implemented | Verified | Screenshot Match |
|-------|-------------|-------------|----------|------------------|
| Default | `border-border rounded-lg px-4 py-3` | ☐ | ☐ | ☐ |
| Hover | `border-border-strong` | ☐ | ☐ | ☐ |
| Focus | `ring-2 ring-primary border-transparent` | ☐ | ☐ | ☐ |
| Error | `border-error ring-error` | ☐ | ☐ | ☐ |
| Disabled | `bg-surface cursor-not-allowed` | ☐ | ☐ | ☐ |
| With label | `block text-sm font-medium mb-1.5` | ☐ | ☐ | ☐ |
| With hint | `mt-1.5 text-xs text-text-muted` | ☐ | ☐ | ☐ |
| With error | `mt-1.5 text-xs text-error role=alert` | ☐ | ☐ | ☐ |
| Icon left | `pl-10` + absolute positioned | ☐ | ☐ | ☐ |
| Icon right | `pr-10` + absolute positioned | ☐ | ☐ | ☐ |

### 2.3 Card Component
| Variant | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Default | `bg-white border border-border rounded-2xl p-6` | ☐ | ☐ | ☐ |
| Surface | `bg-surface border border-border/60 rounded-2xl p-6` | ☐ | ☐ | ☐ |
| Enterprise | `bg-enterprise-bg border border-enterprise-border text-enterprise-text rounded-2xl p-6` | ☐ | ☐ | ☐ |
| Hover (when enabled) | `shadow-md -translate-y-0.5 transition-all duration-base` | ☐ | ☐ | ☐ |
| Padding sm | `p-4` | ☐ | ☐ | ☐ |
| Padding lg | `p-8` | ☐ | ☐ | ☐ |

### 2.4 Badge Component
| Variant | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Default | `bg-border text-text-secondary` | ☐ | ☐ | ☐ |
| Success | `bg-success-light text-success-text` | ☐ | ☐ | ☐ |
| Warning | `bg-warning-light text-warning-text` | ☐ | ☐ | ☐ |
| Error | `bg-error-light text-error-text` | ☐ | ☐ | ☐ |
| Info | `bg-info-light text-info-text` | ☐ | ☐ | ☐ |
| Primary | `bg-primary-light text-primary` | ☐ | ☐ | ☐ |
| Accent | `bg-accent-light text-accent-text` | ☐ | ☐ | ☐ |
| Size xs | `px-2 py-0.5 text-mono-xs` | ☐ | ☐ | ☐ |
| Size sm | `px-2.5 py-1 text-xs` | ☐ | ☐ | ☐ |
| Size base | `px-3 py-1 text-sm` | ☐ | ☐ | ☐ |
| Dot indicator | `h-1.5 w-1.5 rounded-full bg-current opacity-60` | ☐ | ☐ | ☐ |

### 2.5 DataTable Component
| Feature | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Header | `bg-surface border-b border-border px-4 py-3 text-mono-xs uppercase tracking-wider` | ☐ | ☐ | ☐ |
| Header sortable | `cursor-pointer hover:text-text-primary` | ☐ | ☐ | ☐ |
| Sort indicator | `ChevronUp/Down h-3.5 w-3.5` | ☐ | ☐ | ☐ |
| Row striped | `bg-surface/50` (odd rows) | ☐ | ☐ | ☐ |
| Row hover | `hover:bg-surface-hover` | ☐ | ☐ | ☐ |
| Cell padding | `px-4 py-3 text-text-primary` | ☐ | ☐ | ☐ |
| Divider | `divide-y divide-border` | ☐ | ☐ | ☐ |
| Empty state | `px-4 py-12 text-center text-text-muted` | ☐ | ☐ | ☐ |
| Horizontal scroll | `overflow-x-auto` wrapper | ☐ | ☐ | ☐ |

### 2.6 Modal Component
| Feature | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Backdrop | `fixed inset-0 bg-black/45 backdrop-blur-sm` | ☐ | ☐ | ☐ |
| Container | `bg-white rounded-2xl shadow-overlay` | ☐ | ☐ | ☐ |
| Animation | `animate-in fade-in zoom-in-95 duration-base` | ☐ | ☐ | ☐ |
| Header | `px-6 py-4 border-b border-border flex items-start justify-between` | ☐ | ☐ | ☐ |
| Title | `text-h4 font-semibold text-text-primary` | ☐ | ☐ | ☐ |
| Description | `mt-1 text-sm text-text-secondary` | ☐ | ☐ | ☐ |
| Close button | `w-8 h-8 rounded-lg text-text-muted hover:text-text-primary hover:bg-surface` | ☐ | ☐ | ☐ |
| Content | `p-6` | ☐ | ☐ | ☐ |
| Sizes | sm/lg/xl/full max-widths | ☐ | ☐ | ☐ |
| Focus trap | Tab cycles within modal | ☐ | ☐ | ☐ |
| ESC to close | ✅ | ☐ | ☐ | ☐ |
| Click backdrop to close | ✅ | ☐ | ☐ | ☐ |

### 2.7 Dropdown Component
| Feature | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Portal rendering | ✅ | ☐ | ☐ | ☐ |
| Container | `min-w-[180px] bg-white rounded-xl border border-border shadow-overlay` | ☐ | ☐ | ☐ |
| Animation | `animate-in fade-in-0 zoom-in-95 duration-fast` | ☐ | ☐ | ☐ |
| Item | `px-3 py-2 text-sm flex items-center gap-2` | ☐ | ☐ | ☐ |
| Item hover | `hover:bg-surface-hover` | ☐ | ☐ | ☐ |
| Item danger | `text-error hover:bg-error-light` | ☐ | ☐ | ☐ |
| Item disabled | `opacity-50 cursor-not-allowed` | ☐ | ☐ | ☐ |
| Divider | `border-t border-border my-1.5` | ☐ | ☐ | ☐ |
| Icon | `h-4 w-4 flex-shrink-0` | ☐ | ☐ | ☐ |
| Click outside closes | ✅ | ☐ | ☐ | ☐ |

### 2.8 Tabs Component
| Variant | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Pills | `inline-flex gap-1 p-1 bg-surface rounded-full` | ☐ | ☐ | ☐ |
| Pills active | `bg-white text-text-primary shadow-xs` | ☐ | ☐ | ☐ |
| Pills inactive | `text-text-secondary hover:text-text-primary` | ☐ | ☐ | ☐ |
| Underline | `flex gap-6 border-b border-border` | ☐ | ☐ | ☐ |
| Underline active | `border-b-2 border-primary text-text-primary` | ☐ | ☐ | ☐ |
| Segmented | `inline-flex gap-0 p-1 bg-surface rounded-lg` | ☐ | ☐ | ☐ |
| Segmented active | `bg-white text-text-primary shadow-xs` | ☐ | ☐ | ☐ |
| Keyboard nav | Arrow keys, Home, End | ☐ | ☐ | ☐ |

---

## 3. Layout Shell Verification

### 3.1 MarketingShell (Public Frontend)
| Element | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Navbar | Fixed top, audience selector, nav links, CTA buttons | ☐ | ☐ | ☐ |
| Audience selector | Pill toggle, dark active, smooth transition | ☐ | ☐ | ☐ |
| Mobile menu | Hamburger → drawer, same links | ☐ | ☐ | ☐ |
| Footer | 4-column grid, newsletter, social, legal | ☐ | ☐ | ☐ |
| Max width | `max-w-[1368px]` | ☐ | ☐ | ☐ |
| Page content | `flex-1` main area | ☐ | ☐ | ☐ |

### 3.2 PortalShell (Customer Dashboard)
| Element | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Sidebar | Fixed left 260px, project switcher, nav groups | ☐ | ☐ | ☐ |
| Active nav item | `bg-primary text-white` + left border accent | ☐ | ☐ | ☐ |
| Topbar | Page title left, actions right (theme, lang, currency, notifications, profile) | ☐ | ☐ | ☐ |
| Content | `max-w-[1140px] mx-auto w-full` | ☐ | ☐ | ☐ |
| Mobile drawer | Slide from left, overlay backdrop | ☐ | ☐ | ☐ |
| CreateProjectModal | Centered, multi-step form | ☐ | ☐ | ☐ |

### 3.3 AdminShell (Admin Dashboard)
| Element | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Sidebar | Fixed left 260px, collapsible to 72px, grouped routes | ☐ | ☐ | ☐ |
| Collapsed state | Icons only, tooltip on hover | ☐ | ☐ | ☐ |
| Route badges | Count badges on specific items | ☐ | ☐ | ☐ |
| Topbar | Breadcrumbs, search (⌘K), Loon, theme, lang, currency, notifications, profile | ☐ | ☐ | ☐ |
| Content | `max-w-[1160px] mx-auto w-full` | ☐ | ☐ | ☐ |
| Mobile drawer | Same as portal | ☐ | ☐ | ☐ |
| Command Palette | ⌘K, centered, fuzzy search, groups | ☐ | ☐ | ☐ |
| Loon Modal | Centered, max-w-lg, max-h-[80vh], chat UI, quick chips | ☐ | ☐ | ☐ |

---

## 4. Page-Level Verification (Public Frontend)

### 4.1 Homepage (`/`)
| Section | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Audience Selector | Pill nav, centered, `max-w-[1368px]` | ☐ | ☐ | ☐ |
| Hero | Grid 6/6 on desktop, stacked mobile | ☐ | ☐ | ☐ |
| Hero copy | Audience-aware, `text-display`, `text-h1` | ☐ | ☐ | ☐ |
| Dual CTA | Primary + Outline, `h-12`, icons | ☐ | ☐ | ☐ |
| Trust badges | 3 checkmarks, mono labels | ☐ | ☐ | ☐ |
| Live Showcase | Surface card, browser chrome, gradient preview | ☐ | ☐ | ☐ |
| Stats Strip | 4-column, `text-display` numbers, mono labels | ☐ | ☐ | ☐ |
| Service Selector | 13 pills, active state, horizontal scroll | ☐ | ☐ | ☐ |
| Service Panel | 7/5 grid, deliverables (checkmarks), metrics cards | ☐ | ☐ | ☐ |
| Feature Strip | 4 cards, icon circles (primary bg) | ☐ | ☐ | ☐ |
| Growth Diagnostic | 3 tabs, live widget with progress bars | ☐ | ☐ | ☐ |
| Enterprise Band | Dark bg `#0a091c`, 3 cards, sparkles | ☐ | ☐ | ☐ |
| Testimonials | 3 cards, metric badge, quote, name/role | ☐ | ☐ | ☐ |
| Blog/Playbooks | 3 cards, category/read-time, hover link | ☐ | ☐ | ☐ |
| FAQ Accordion | Surface cards, chevron rotate, animate height | ☐ | ☐ | ☐ |
| Final CTA | Surface card, text + button | ☐ | ☐ | ☐ |

### 4.2 Service Pages (`/services/[slug]`)
| Element | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Hero | Service-specific copy, dual CTA | ☐ | ☐ | ☐ |
| Benefits | 3-column cards, icons, descriptions | ☐ | ☐ | ☐ |
| Process | Numbered steps, connectors | ☐ | ☐ | ☐ |
| Case Studies | Carousel or grid | ☐ | ☐ | ☐ |
| Pricing Tiers | 3 tiers, feature comparison | ☐ | ☐ | ☐ |
| FAQ | Accordion pattern | ☐ | ☐ | ☐ |
| Related Services | Cross-links | ☐ | ☐ | ☐ |

### 4.3 Pricing Page (`/pricing`)
| Element | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Toggle | Monthly/Annual, pill style | ☐ | ☐ | ☐ |
| Tier Cards | 3 columns, popular badge | ☐ | ☐ | ☐ |
| Price | Large, period label | ☐ | ☐ | ☐ |
| Features | Checkmark list, categorized | ☐ | ☐ | ☐ |
| CTA | Primary button per tier | ☐ | ☐ | ☐ |
| FAQ | Accordion | ☐ | ☐ | ☐ |

---

## 5. Page-Level Verification (Admin Dashboard)

### 5.1 Admin Overview (`/admin`)
| Element | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Metric Cards | 4 cards: value + label, `text-display` | ☐ | ☐ | ☐ |
| Where to Focus | 4 alert cards, icons, links | ☐ | ☐ | ☐ |
| Recent Orders | Table: ref, customer, service, status, date | ☐ | ☐ | ☐ |
| Recent SMM Orders | List: service, status, charge | ☐ | ☐ | ☐ |
| Provider Health | 2 cards: SEO + SMM, status badges | ☐ | ☐ | ☐ |
| Admin Shortcuts | 9 cards in 3x3 grid, icons | ☐ | ☐ | ☐ |

### 5.2 Orders Pages (`/admin/orders/*`)
| State | Visual Spec | Implemented | Verified | Screenshot Match |
|-------|-------------|-------------|----------|------------------|
| All Orders | Table with status badges, actions | ☐ | ☐ | ☐ |
| Pending | Filtered view | ☐ | ☐ | ☐ |
| In Progress | Filtered view | ☐ | ☐ | ☐ |
| Awaiting Brief | Filtered view | ☐ | ☐ | ☐ |
| In Review | Filtered view | ☐ | ☐ | ☐ |
| Completed | Filtered view | ☐ | ☐ | ☐ |
| Cancelled | Filtered view | ☐ | ☐ | ☐ |
| Order Detail | 3 tabs: Overview, Requirements, Conversation | ☐ | ☐ | ☐ |
| Cancellation Drawer | Reason, refund eligibility, approve/reject | ☐ | ☐ | ☐ |

### 5.3 Products Pages (`/admin/products/*`)
| Page | Visual Spec | Implemented | Verified | Screenshot Match |
|------|-------------|-------------|----------|------------------|
| Product Grid | Cards with image, name, status, actions | ☐ | ☐ | ☐ |
| Create Product | Modal: details, packages, addons, requirements | ☐ | ☐ | ☐ |
| Edit Product | Same as create + history | ☐ | ☐ | ☐ |
| Categories | Tree view, create/edit drawer | ☐ | ☐ | ☐ |
| Requirements | Template builder: field types, validation | ☐ | ☐ | ☐ |

---

## 6. Page-Level Verification (Customer Dashboard)

### 6.1 Dashboard Overview (`/dashboard`)
| Element | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| Welcome Header | Name, quick action links (6) | ☐ | ☐ | ☐ |
| Quick Actions | 6 cards: Find service, Profile, Orders, Invoices, Support | ☐ | ☐ | ☐ |
| SEO Shortcuts | Lighthouse score, Prompt tracking cards | ☐ | ☐ | ☐ |
| Recent Orders | Table: ref, service, status, date, amount | ☐ | ☐ | ☐ |
| Service Discovery | 3 cards: Website, SEO, Ads | ☐ | ☐ | ☐ |
| AI Visibility | Article preview card | ☐ | ☐ | ☐ |

### 6.2 Support Page (`/dashboard/support`)
| Element | Visual Spec | Implemented | Verified | Screenshot Match |
|---------|-------------|-------------|----------|------------------|
| PageHeader | Title + subtitle | ☐ | ☐ | ☐ |
| Ticket Filter | 3 tabs: Open, Closed, All | ☐ | ☐ | ☐ |
| Ticket List | Divided rows: subject, ID+date, status badge | ☐ | ☐ | ☐ |
| Create Ticket | Form: subject, message, attachments | ☐ | ☐ | ☐ |
| Attachments | Dashed border drop zone, image preview | ☐ | ☐ | ☐ |

---

## 7. Responsive Verification

### 7.1 Breakpoint Testing Matrix

| Page | 1920px | 1366px | 1024px | 768px | 375px |
|------|--------|--------|--------|-------|-------|
| `/` | ☐ | ☐ | ☐ | ☐ | ☐ |
| `/services` | ☐ | ☐ | ☐ | ☐ | ☐ |
| `/pricing` | ☐ | ☐ | ☐ | ☐ | ☐ |
| `/login` | ☐ | ☐ | ☐ | ☐ | ☐ |
| `/admin` | ☐ | ☐ | ☐ | ☐ | ☐ |
| `/admin/orders` | ☐ | ☐ | ☐ | ☐ | ☐ |
| `/dashboard` | ☐ | ☐ | ☐ | ☐ | ☐ |
| `/dashboard/support` | ☐ | ☐ | ☐ | ☐ | ☐ |

### 7.2 Responsive Behavior Checks
| Behavior | Mobile (<640px) | Tablet (640-1024px) | Desktop (>1024px) |
|----------|-----------------|---------------------|-------------------|
| Public Navbar → Hamburger | ☐ | ☐ | ☐ |
| Admin Sidebar → Drawer | ☐ | Collapsed (icons) | Full |
| Portal Sidebar → Drawer | ☐ | Full | Full |
| Tables → Horizontal scroll | ☐ | ☐ | Full |
| Grids → 1 col | ☐ | 2 col | 3-4 col |
| Modals → Full screen | ☐ | Centered | Centered |
| Hero → Stacked | ☐ | Side-by-side | Side-by-side |

---

## 8. Interaction Verification

| Interaction | Expected Behavior | Implemented | Verified |
|-------------|-------------------|-------------|----------|
| Button hover | Background darken 10%, `transition-colors duration-fast` | ☐ | ☐ |
| Button active | `scale-[0.98]` | ☐ | ☐ |
| Button focus | `ring-2 ring-primary ring-offset-2` | ☐ | ☐ |
| Input focus | Ring + border transparent | ☐ | ☐ |
| Card hover (enabled) | `shadow-md -translate-y-0.5` | ☐ | ☐ |
| Dropdown open | `animate-in fade-in-0 zoom-in-95` | ☐ | ☐ |
| Modal open | `animate-in fade-in zoom-in-95` | ☐ | ☐ |
| Accordion expand | Height animate 300ms, chevron rotate | ☐ | ☐ |
| Tab switch | Instant content, indicator animate | ☐ | ☐ |
| Sidebar collapse | Width animate 200ms | ☐ | ☐ |
| Mobile drawer | Slide from left 300ms | ☐ | ☐ |
| Command palette | Fade in + scale, focus input | ☐ | ☐ |
| Loon modal | Fade in + scale, focus input | ☐ | ☐ |
| Progress bars | Width animate on mount | ☐ | ☐ |
| Tooltip | Appear on hover, position correct | ☐ | ☐ |

---

## 9. Dark Mode Verification

| Element | Light Mode | Dark Mode | Implemented | Verified |
|---------|------------|-----------|-------------|----------|
| Backgrounds | White/Surface | Dark/Surface-dark | ☐ | ☐ |
| Text | Primary/Secondary | Inverse/Muted | ☐ | ☐ |
| Borders | Border/Border-strong | Border-dark/Border-strong-dark | ☐ | ☐ |
| Cards | White border | Dark border | ☐ | ☐ |
| Buttons | Same | Same (semantic colors) | ☐ | ☐ |
| Badges | Light variants | Dark variants | ☐ | ☐ |
| Tables | Surface header | Dark header | ☐ | ☐ |
| Sidebar | White | Dark | ☐ | ☐ |
| Modals | White | Dark | ☐ | ☐ |
| Dropdowns | White | Dark | ☐ | ☐ |

---

## 10. Accessibility Verification

| Requirement | Test | Pass | Notes |
|-------------|------|------|-------|
| Color contrast (text) | WCAG AA 4.5:1 | ☐ | Use axe/WAVE |
| Color contrast (UI) | WCAG AA 3:1 | ☐ | |
| Focus visible | All interactive elements | ☐ | Tab through |
| Focus order | Logical, no traps | ☐ | |
| Skip links | Main content reachable | ☐ | |
| ARIA labels | Icon buttons, inputs | ☐ | |
| Live regions | Toasts, errors, loading | ☐ | |
| Reduced motion | `prefers-reduced-motion` respected | ☐ | |
| Text scaling | 200% zoom functional | ☐ | |
| Keyboard only | All features accessible | ☐ | |

---

## 11. Cross-Browser Verification

| Browser | Version | Tested | Issues |
|---------|---------|--------|--------|
| Chrome | Latest | ☐ | |
| Firefox | Latest | ☐ | |
| Safari | Latest | ☐ | |
| Edge | Latest | ☐ | |

---

## 12. Sign-Off Procedure

### 12.1 Per-Page Sign-Off
```
Page: _______________
Interface: [ ] Public  [ ] Admin  [ ] Portal
Reviewer: _______________
Date: _______________

☐ Design tokens match reference
☐ Component states verified
☐ Layout matches at all breakpoints
☐ Interactions behave correctly
☐ Dark mode verified
☐ Accessibility checks passed
☐ Screenshots captured for comparison

Deviations noted:
________________________________________________________________________
________________________________________________________________________

Approved: [ ] Yes  [ ] No (requires revision)
```

### 12.2 Component Library Sign-Off
```
Component: _______________
Reviewer: _______________
Date: _______________

☐ All variants implemented
☐ All states verified (default, hover, focus, active, disabled, error)
☐ Sizes implemented
☐ Props documented
☐ Storybook/visual tests added
☐ Used in at least 2 pages

Approved: [ ] Yes  [ ] No
```

### 12.3 Final Design System Sign-Off
```
Design System Version: 1.0
Reviewers: _______________
Date: _______________

☐ All 47 design tokens implemented
☐ All 10 base components verified
☐ All 3 layout shells verified
☐ All ~80 pages verified
☐ Responsive matrix complete
☐ Dark mode complete
☐ Accessibility audit passed
☐ Cross-browser tested

Known Limitations:
________________________________________________________________________
________________________________________________________________________

Final Approval: [ ] APPROVED  [ ] CONDITIONAL  [ ] REJECTED
```

---

## 13. Deviation Tracking

| ID | Page/Component | Deviation | Severity | Resolution | Status |
|----|----------------|-----------|----------|------------|--------|
| D001 | | | | | |
| D002 | | | | | |
| D003 | | | | | |
| D004 | | | | | |
| D005 | | | | | |

*Severity: Critical (blocks 90%), Major (visible difference), Minor (acceptable)*

---

*Checklist created: 2026-12-01*
*Use this checklist for every page/component during Phase 3 implementation*
*90% fidelity requires ALL Critical and Major items passing*