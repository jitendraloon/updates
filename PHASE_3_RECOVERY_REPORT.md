# PHASE_3_RECOVERY_REPORT.md

What was actually in this repository before recovery, what the earlier progress
reports claimed, what was preserved, and what had to be built.

Recovery principle applied throughout: **nothing was deleted or rewritten
wholesale.** Existing files were repaired in place; only genuinely broken
artifacts were moved (e.g. a binary file masquerading as a `.tsx` page).

---

## 1. Starting condition (measured, before changes)

| Metric | Value |
| :--- | ---: |
| `tsc --noEmit` errors | **409** |
| JSX parse diagnostics (`scripts/diagnose-syntax.mjs`) | **61** across 8 files |
| `npm run build` | fails at compilation |
| `src/**/*.{ts,tsx}` files | 84 |
| `page.tsx` files | 23 |
| `route.ts` (API) files | 11 |
| Prisma models / enums | 63 / 31 |
| CSS tokens in `globals.css` | 119 |
| Unit tests runnable | **0** (Vitest could not start) |
| Lint | could not complete (build-blocking errors) |
| Git repository | **none** (`git status` → not a repository) |

## 2. Historical claims verified against the tree

Each claim comes from `PROGRESS.md`, `PHASE_3_PROGRESS_REPORT.md`, `PLAN.md`,
`INTEGRATION_MATRIX.md` or `TEST_STRATEGY.md`.

| # | Claim | Verdict | Evidence |
| :-: | :--- | :--- | :--- |
| 1 | "Milestone 3.1 ~60% complete, 15/23 marketing pages" | **Understated and wrong-shaped.** 23 pages existed but 11 planned route directories were empty and 1 file was a binary artifact. | Directory listing of `src/app/(marketing)`. |
| 2 | "47 Prisma models across 8 domains" | **False — 63 models, 31 enums.** | `Select-String prisma\schema.prisma '^model '`. |
| 3 | "47 design tokens" | **False — 119 unique custom properties.** | Unique `--*:` declarations in `src/app/globals.css`. |
| 4 | "Payment gateways, SEO providers, SMM sync, AI services implemented" | **False — all four directories are empty (0 files).** | `src/server/{payments,seo,smm,ai}` each contain 0 files. |
| 5 | "`src/hooks` custom hooks" | **False — directory exists with 0 files.** | File count. |
| 6 | "cPanel packaging implemented" | **False — `scripts/build-cpanel-zip.mjs` does not exist and no `package:cpanel` script is defined.** | `package.json` scripts + `scripts/` listing (only `cpanel-cron.mjs`, which is the cron runner). |
| 7 | "Test pyramid: unit, integration, e2e, visual, performance, security" | **False as described.** Only `tests/unit/utils.test.ts` is a real Vitest suite (14 assertions). `tests/e2e` and `tests/visual` are Playwright specs that Vitest was wrongly trying to execute. No integration/performance/security suites exist. | `tests/` listing + `vitest-log-1.txt`. |
| 8 | "Build failure is a Next/SWC/Node bug, not a syntax error" | **False — 61 genuine JSX syntax errors.** Detailed in `BUILD_FAILURE_DIAGNOSTIC.md` rows 2–4 and `PROJECT_DOCUMENTATION_REVIEW.md` §4. | `scripts/diagnose-syntax.mjs` reproduced identical diagnostics with the TypeScript parser. |
| 9 | "Next.js 15" | **False — Next 14.1.4.** | `require('next/package.json').version`. |
| 10 | "Middleware enforces role-based access" | **Partially true at best.** Role checks only ever ran for Bearer tokens; cookie sessions were never role-checked, and a public-path bug made `/dashboard` and `/admin` fully public. | `curl /dashboard` returned 200 with full HTML before the fix. |

## 3. What was preserved (not recreated)

These existed and were kept, repaired, or extended — never regenerated from
scratch:

- `prisma/schema.prisma` (63 models, 31 enums) and `prisma/seed.ts`.
- `src/app/globals.css` with its 119-token design system and light/dark blocks.
- Every UI component in `src/components/ui` and `src/components/shell`
  (`Button`, `Card`, `Badge`, `DataTable`, `Modal`, `Dropdown`, `Sidebar`,
  `Topbar`, `AdminShell`, `PortalShell`, …).
- All 23 pre-existing marketing pages, the homepage, services listing, pricing,
  blog, contact, legal pages, and auth pages.
- All 11 pre-existing API routes (`auth/*`, `health/*`, `install/*`).
- The server helpers: `api-helpers.ts`, `auth/*`, `crypto.ts`, `env.ts`,
  `db.ts`, `queue/worker.ts`, `integrations/vault.ts`.
- All 15 planning documents (annotated, not rewritten).

Repairs made to preserved code are listed in `BUILD_FAILURE_DIAGNOSTIC.md`; none
of them changed a visible feature.

## 4. What was genuinely missing and is now built

### 4.1 Eleven empty marketing routes → complete pages

| Route | Kind | Notes |
| :--- | :--- | :--- |
| `/about` | content | Stats pulled from shared `TRUSTED_STATS`, no invented company facts. |
| `/press` | content | Media contact + boilerplate; placeholder "founded 2014" removed as unverifiable. |
| `/careers` | content | Four role cards, apply → `/contact`. |
| `/sitemap` | index | HTML sitemap generated from `SERVICES`, `BLOG_POSTS`, and static route lists. |
| `/help` | content | Reuses `HOMEPAGE_FAQS`; links to contact and expert booking. |
| `/tools` | interactive | Two **real** calculators (ROAS forecast, monthly plan builder). The reference version's fake "SEO audit" that always returned 74/100 was **not** ported. |
| `/talk-to-an-expert` | interactive | Real form → `POST /api/leads` → `Lead` table; shows server errors instead of a fake success. |
| `/google-shopping-ads` | vertical | Data-driven page. |
| `/google-my-business` | vertical | Data-driven page. |
| `/marketing-analytics` | vertical | Data-driven page. |
| `/social-media-marketing-services` | vertical | Data-driven page. |

### 4.2 Service verticals de-duplicated

The nine existing vertical pages (`/android-marketing`, `/facebook-ads`,
`/google-search-ads`, `/instagram-ads`, `/linkedin-marketing`,
`/tiktok-marketing`, `/website`, `/website-design`, `/youtube-ads`) each carried
their own 200-line copy of the same markup. They now share
`src/components/marketing/ServiceVerticalPage.tsx` and take their copy from
`src/data/service-verticals.ts`, which holds all **13** verticals. Each page is
a 13-line server component with its own `metadata` export. Copy strings were
extracted verbatim from the original pages; the only markup differences are
added `aria-hidden` attributes, `key` values switched from array index to stable
values, and the price/`pricePeriod` join. No headline or body copy was rewritten.

Side effect: those pages are no longer `"use client"`, so they render on the
server (better for SEO and first paint) and the static page count rose from 36
to 71.

### 4.3 Forms that were fake are now real

| Form | Before | After |
| :--- | :--- | :--- |
| Contact (`/contact`) | `// TODO: Submit to API` + `setTimeout(1500)` then a fake success | `POST /api/leads`, persists a `Lead`, surfaces errors |
| Newsletter (blog article) | `<form onSubmit={e => e.preventDefault()}>` — a dead button | `NewsletterForm` → `POST /api/leads` with `source: 'newsletter'` |
| Blog share icons | `<button>` with no handler | Real share URLs (X, LinkedIn, Facebook) with `rel="noopener noreferrer"` |
| Expert booking | Not present | New page + endpoint |

`POST /api/leads` validates with Zod (name/email length limits, source enum),
silently ignores a honeypot, writes an audit-log entry, and returns `201` with
the lead id. Without a database it returns `500` and a safe message — verified
by `curl`.

### 4.4 Blog article page

Converted from an `async` **client** component (a Next anti-pattern that
prevented static generation) to a server component with `generateStaticParams`
and `generateMetadata`. The "Article content would appear here / in production
this would be replaced with CMS content" placeholder was removed; the standfirst
now renders `post.excerpt`. Full article bodies are **not** present in
`src/data/blog.ts` — that is a real content gap, tracked in §6.

## 5. Verification performed after recovery

| Check | Result |
| :--- | :--- |
| `npx tsc --noEmit` | 0 errors |
| `npm run build` | `✓ Compiled successfully`; 71 static pages; both `[slug]` routes now SSG |
| `npx next lint` | 0 errors, 147 warnings |
| `npx vitest run` | 14/14 passed |
| Tailwind output | 47.5 KB with real utilities (`.rounded-full`, `.px-6`, `.bg-white/80`, `.border-border/60`) |
| `curl` smoke (`npm start`, production mode) | Public pages 200; `/dashboard`, `/admin`, `/dashboard/orders` → 307 to `/login`; `/api/auth/me` → 401; `POST /api/leads` invalid body → 400 |

## 6. Known gaps carried forward (not hidden)

1. **Full blog article bodies** do not exist; only excerpts are stored. Requires
   CMS work (Milestone 3.5).
2. **Money columns are `Float`** throughout `schema.prisma` (0 `Decimal`
   fields). This violates the project's decimal-money rule and must be fixed in
   Milestone 3.4 before any ledger code is written.
3. **`session_id` cookie is opaque** and only its presence is checked in Edge
   middleware; forged cookies reach the Node runtime, which rejects them. No
   role enforcement for cookie sessions at the edge.
4. **`Modal`** uses static `modal-title`/`modal-description` ids (collide when two
   modals stack) and has no focus trap.
5. **147 lint warnings** — overwhelmingly unused icon imports in large page
   components, plus 6 `any` in `integrations/vault.ts`.
6. **No database, no browser binaries, no provider credentials**, so nothing
   that touches MySQL, Playwright, Stripe/PayPal, or SEO/SMM providers could be
   executed here.
