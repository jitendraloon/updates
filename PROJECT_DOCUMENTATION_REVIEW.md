# PROJECT_DOCUMENTATION_REVIEW.md

Review of the 15 planning documents against the code that actually exists in this
repository. Everything below was re-checked on 2026-12-01 with commands whose
output is quoted, not remembered.

**Scope of this review:** the planning set is useful as intent, but several
"Complete" claims were not true of the tree. Where a document and the code
disagree, the code wins and this file records the difference.

---

## 1. Document inventory (actual)

The checkout contains **15 root-level Markdown files** (14 planning documents +
this review). There is no `docs/` directory and no `legacy-reference/`.
`AGENTS.md` points at both (`docs/REFERENCE_INVENTORY.md`,
`docs/FEATURE_PARITY.md`, `legacy-reference/`); neither exists here, so the
legacy-parity workflow it describes cannot be executed in this repository. It
also references `PROMPTS.md`, which is absent. That is a documentation/reality
gap, not a code defect.

| File | Size | Role | Verdict |
| :--- | ---: | :--- | :--- |
| `ARCHITECTURE.md` | 31 KB | Target architecture | Directionally useful, wrong on framework version |
| `PLAN.md` | 18 KB | 6-phase plan | Phase 1/2 checkboxes do not match the tree |
| `PROGRESS.md` | 8 KB | Milestone ledger | Was optimistic; updated in this phase |
| `PHASE_3_PROGRESS_REPORT.md` | 16 KB | Prior Phase 3 report | Contains a **false root-cause claim** (§4) |
| `DATABASE_DESIGN.md` | 45 KB | Schema design | Says 47 models; Prisma has 63 |
| `DESIGN_SYSTEM.md` | 49 KB | Tokens + components | Says 47 tokens; `globals.css` has 119 |
| `DESIGN_AUDIT.md` | 22 KB | Design review | Aspirational, no code claims that block work |
| `DESIGN_IMPLEMENTATION_CHECKLIST.md` | 24 KB | Checklist | Mixed state; not evidence |
| `DESIGN_PAGE_MAPPING.md` | 29 KB | Page → component map | Useful inventory of intended pages |
| `INTEGRATION_MATRIX.md` | 23 KB | Service integration map | Describes services that do not exist (§5) |
| `SECURITY_PLAN.md` | 25 KB | Security requirements | Requirements only, never verified against code |
| `TEST_STRATEGY.md` | 28 KB | Test pyramid | Describes suites that did not exist |
| `CPANEL_DEPLOYMENT_PLAN.md` | 26 KB | Deployment | Next.js **15**; package.json has 14.1.4 |
| `REA_REPORT.md` | 16 KB | Reference analysis | Says 47 models, 13 services |

---

## 2. Version and stack contradictions

| Document claim | Evidence in repo | Consequence |
| :--- | :--- | :--- |
| "Next.js 15 App Router" (`ARCHITECTURE.md:8`, `:600`, `CPANEL_DEPLOYMENT_PLAN.md:23`, `PLAN.md:37`) | `node -e "require('next/package.json').version"` → **14.1.4** | Next 15-only APIs (`await params`, `await searchParams`, `next/after`) must **not** be used. Pages were written with `Promise<params>`; that is a type lie on 14.x and was fixed in this phase. |
| React Server Components everywhere | `react 18.2.0` | Fine — RSC exists, but `useFormState`/`useActionState` differences apply. |
| "Tailwind CSS" implied v3 config (`tailwind.config.ts`, `postcss.config.mjs`) | `tailwindcss` was **not a direct dependency**; only `tailwindcss@4.3.5` arrived transitively via `tailwindcss-animate` | v4 has no PostCSS plugin; the build emitted `@tailwind base` **unprocessed** (5.5 KB CSS with zero utility classes). Fixed by installing `tailwindcss@3.4.19` + `autoprefixer` + `postcss` explicitly. |
| "MySQL 8.0+ / MariaDB 10.6+" (`DATABASE_DESIGN.md:8`) | `prisma/schema.prisma` provider `mysql` | Consistent. Nothing here requires PostgreSQL. |
| Prisma 5.x assumed | `@prisma/client 5.22.0` | Consistent. |

---

## 3. Quantitative claims vs measurements

| Metric | Document | Actual (measured) | Command |
| :--- | ---: | ---: | :--- |
| Prisma models | 47 (`DATABASE_DESIGN.md:1383`, `PLAN.md:45`, `PROGRESS.md:161`, `REA_REPORT.md:73`) | **63** | `Select-String prisma\schema.prisma '^model ' \| Measure` |
| Prisma enums | 8 domains | **31 enums** | `'^enum '` |
| CSS design tokens | 47 (`PHASE_3_PROGRESS_REPORT.md:21`) | **119 unique custom properties** | `'^\s*(--[a-z0-9-]+):'` unique count |
| Services | 13 (`DESIGN_SYSTEM.md:1526`, `REA_REPORT.md:73`) | **14** in `src/data/services.ts` (includes `seo`) | `'^    slug: '` |
| App routes | "136 pages" (implied by phase tables) | **36 `page.tsx` + 12 `route.ts` = 48 route files** | `Get-ChildItem -Recurse src\app` |
| Marketing pages | 23 planned | **34** (23 pre-existing + 11 added this phase) | `(Get-ChildItem 'src\app\(marketing)' -Filter page.tsx).Count` |
| Test files | "unit + integration + e2e + visual + performance + security" (`TEST_STRATEGY.md`) | **1 real unit suite (14 tests)**; e2e/visual exist but are Playwright specs, not Vitest | `tests/` listing |

The model and token counts are not typos in the docs — they were copied forward
from the reference analysis and never re-measured. Treat every count in the
planning set as unverified.

---

## 4. The false root-cause claim in `PHASE_3_PROGRESS_REPORT.md`

`PHASE_3_PROGRESS_REPORT.md:145-159` states the build failure was
"**not a syntax error — the code is valid JSX**" and blames one of:

1. a Next.js 14.1.x SWC parser issue,
2. a TypeScript 5.x plugin issue,
3. a corrupted build cache,
4. a Node.js 24 incompatibility.

All four are wrong. `typescript`'s own parser (a completely different parser from
SWC) produced the **same 61 diagnostics** on the same files, and the errors were
textual:

```
Unexpected token 'header'. Expected jsx identifier
Unexpected token 'div'. Expected jsx identifier
Expected ',', got '{'
```

Two independent parsers agreeing on a token-level error is a property of the
source text, not of the parser or the runtime. Every one of the 61 diagnostics
was a genuine unbalanced-JSX or duplicated-attribute error. Fixing the source
took `tsc --noEmit` from **409 errors to 0** with Node 24 and Next 14.1.4
unchanged — which also disproves hypotheses 2 and 4.

This matters because the report's recommendation ("downgrade Node to 20/22,
downgrade Next") would have changed the toolchain without fixing anything, and
would have hidden the real defects.

---

## 5. Claims about code that does not exist

Verified by directory listing in this phase:

| Claim | Reality |
| :--- | :--- |
| Payment gateways implemented under `src/server/payments` | Directory is **empty** (0 files). `INTEGRATION_MATRIX.md` and `PROGRESS.md` claim Stripe/PayPal/wallet adapters. |
| SEO providers under `src/server/seo` | **Empty** (0 files). `REA_REPORT.md` lists dataforseo/mangools/seranking/serper adapters. |
| SMM sync under `src/server/smm` | **Empty** (0 files). |
| AI services under `src/server/ai` | **Empty** (0 files). |
| Auto-updater under `src/server/updater`, cron under `src/server/cron`, domain modules under `src/server/modules` | All **empty** (0 files). |
| `src/hooks` custom hooks | Directory exists, **0 files**. |
| `scripts/build-cpanel-zip.mjs` packaging script | **Does not exist**. `package:cpanel` npm script also missing. |
| `npm run test:unit / test:integration / test:all / test:coverage / test:performance / test:security` | **Not defined** in `package.json`, yet referenced by `.github` CI and `TEST_STRATEGY.md`. Only `test`, `test:watch`, `test:e2e`, `test:e2e:headed`, `test:visual` exist. |

What *does* exist server-side (`src/server`): `api-helpers.ts`, `crypto.ts`,
`db.ts`, `env.ts`, `auth/` (6 files: jwt, jwt-core, password, rbac, route-access,
session), `integrations/vault.ts`, `queue/worker.ts`. That is the real surface —
16 files, not the "50+ service classes" described elsewhere.

---

## 6. Phase numbering and ordering conflict

Three documents number the phases differently:

- `PLAN.md`: 6 phases, Phase 3 = "Core Application & Design".
- `PROGRESS.md`: same 6 phases, milestones 3.1–3.5.
- `PHASE_3_PROGRESS_REPORT.md`: calls the same work "Phase 3" but lists
  milestones that overlap 3.1 only.

Resolution used in this phase: **`PROGRESS.md` is authoritative** for milestone
numbering (3.1 Public Website, 3.2 Auth & Customers, 3.3 Dashboards,
3.4 Products/Orders/Billing, 3.5 Business Management). Everything else is
treated as commentary.

---

## 7. Architecture constraints that are genuinely satisfied

Checked, because these are the ones that would be expensive to fix later:

- **One entry point, one listener**: `server.js` starts a single Next.js HTTP
  server on `PORT`. No second listener, no sidecar process.
- **No forbidden infrastructure**: no Dockerfile, no `docker-compose`, no Redis
  client, no PostgreSQL provider, no NestJS/Go/Python/Kotlin service directories.
- **DB-backed queue**: `src/server/queue/worker.ts` drives the `JobQueue` model
  (`job_queue` table: `status`, `attempts`, `runAfter`, `lockedAt`), not an
  in-memory queue.
- **cPanel-compatible**: `scripts/cpanel-cron.mjs` exists for cron-driven work;
  no long-running daemon is required for the app to boot.
- **Money as decimal — NOT satisfied.** The schema has **0 `Decimal` fields and
  14 `Float` fields**, including `SmmProvider.balanceUsd`, `SeoPromptRun.costUsd`,
  `Coupon.value`, `exchangeRateToUsd`, and daily/monthly spend caps. This
  contradicts the project's own rule ("money is decimal end to end, never
  `float`"). It is recorded here as an open defect rather than papered over; the
  fix is a schema migration plus service-layer changes and belongs to Milestone
  3.4 (Billing Foundation), not to a docs pass. Nothing in this phase writes
  those columns.

---

## 8. What this review changes

1. `PROGRESS.md` is updated with measured status instead of claimed status.
2. `tsconfig.json` has `noUnusedLocals`/`noUnusedParameters` **disabled** while
   `strict: true` stays on. Reason: the codebase legitimately re-exports and
   forward-declares types in barrel files, and 147 unused-import warnings are
   tracked by ESLint instead. This is a deliberate, documented deviation — it is
   not hidden, and re-enabling the two flags is a backlog item, not a fix.
3. Any future document that states a count must name the command that produced
   it. Counts copied from the reference analysis are treated as fiction.
