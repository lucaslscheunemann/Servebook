# ServeBook — SaaS Architecture Specification

**Version:** 1.0  
**Date:** 2026-05-09  
**Author:** Lucas Scheunemann  
**Status:** Draft — awaiting approval

---

## 1. Overview

ServeBook is a multi-tenant SaaS platform for tennis club court booking management. It is derived from the TC Schwarzenbek booking system and extended to serve multiple clubs under a unified product offering.

### 1.1 Business Goals

- Offer tennis clubs a fully-branded, self-contained court booking system
- Minimize operational overhead per new club (hybrid onboarding)
- Allow clubs to use their own domain or a servebook.de subdomain
- Maintain TC Schwarzenbek as Tenant #1 without any disruption

### 1.2 Core Decisions

| Decision | Choice | Reason |
|---|---|---|
| Multi-tenancy model | Model B: separate Supabase project per club | Full data isolation; no cross-tenant RLS risk |
| Frontend hosting | One React codebase on Vercel | Single deployment, domain-based config switching |
| Tenant identification | HTTP request domain | Zero client-side leakage of other tenants |
| Onboarding | Hybrid (form + manual setup by Lucas) | Low automation cost; realistic for <50 clubs |
| Branding scope | Full white-label (name, logo, primary color) | Clubs appear independent, not "powered by ServeBook" |

---

## 2. Architecture

### 2.1 High-Level Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        Vercel CDN                           │
│                  (one React build, all clubs)               │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP request with domain
          ┌────────────────▼────────────────┐
          │         Tenant Resolver          │
          │  reads domain → loads config     │
          │  sets CSS variables + Supabase   │
          │  client for this request         │
          └──┬──────────────────────────┬───┘
             │                          │
   ┌─────────▼──────┐        ┌──────────▼─────────┐
   │ Supabase (TC   │  ...   │ Supabase (TC       │
   │ Schwarzenbek)  │        │ Hamburg)            │
   │ Project A      │        │ Project B           │
   └────────────────┘        └────────────────────┘
```

### 2.2 Domain → Tenant Resolution

At application startup, the React app reads `window.location.hostname` and fetches
the matching tenant configuration. This determines:

1. Which Supabase project URL and anon key to use
2. Which branding (club name, logo URL, primary color) to apply

The tenant registry is a static JSON file served from Vercel. It maps each domain
to a tenant configuration object.

**Why static JSON?** A dedicated registry API adds latency and a single point of
failure. A static file is cached at the CDN edge, loads in milliseconds, and can
be updated via a simple file deployment.

**What happens on unknown domain?** The app shows an error page: "Diese Seite ist
nicht konfiguriert." This prevents any data leakage.

### 2.3 Supported Domain Patterns

| Pattern | Example | Tier |
|---|---|---|
| servebook.de subdomain | `tc-hamburg.servebook.de` | Starter, Club |
| Custom domain (club-owned) | `buchung.tc-hamburg.de` | Club Pro |

Both patterns resolve to the same Vercel deployment via Vercel's wildcard domain
and custom domain features.

---

## 3. Tenant Configuration

### 3.1 Tenant Registry Format

Stored at `/public/tenants.json` in the React app repository:

```json
{
  "tc-schwarzenbek.servebook.de": {
    "id": "tc-schwarzenbek",
    "supabase": {
      "url": "https://xyz.supabase.co",
      "anonKey": "eyJ..."
    },
    "branding": {
      "clubName": "TC Schwarzenbek",
      "logoUrl": "/logos/tc-schwarzenbek.png",
      "primaryColor": "#1A427A",
      "faviconUrl": "/favicons/tc-schwarzenbek.ico"
    }
  },
  "buchung.tc-hamburg.de": {
    "id": "tc-hamburg",
    "supabase": {
      "url": "https://abc.supabase.co",
      "anonKey": "eyJ..."
    },
    "branding": {
      "clubName": "TC Hamburg e.V.",
      "logoUrl": "/logos/tc-hamburg.png",
      "primaryColor": "#C8102E",
      "faviconUrl": "/favicons/tc-hamburg.ico"
    }
  }
}
```

### 3.2 Supabase Per-Club Schema

Each Supabase project is an independent copy of the TC Schwarzenbek schema.
No shared tables exist across projects. This means:

- Complete data isolation by design — no RLS misconfiguration can expose another club's data
- Each club can have its own admin users, roles, and settings
- Migrations are applied per project (manual for now; scripted tooling can be added later)

### 3.3 club_settings Table

Within each Supabase project, club-level configuration is stored in a `club_settings` table:

```sql
create table club_settings (
  key   text primary key,
  value text not null
);

-- Example rows:
-- ('club_name',     'TC Schwarzenbek')
-- ('primary_color', '#1A427A')
-- ('logo_url',      'https://...')
-- ('court_count',   '6')
-- ('timezone',      'Europe/Berlin')
```

This allows admins to update settings via the UI without redeploying code.

---

## 4. Branding Engine

### 4.1 Responsibility

The Branding Engine runs once at app startup. It:

1. Resolves the current tenant from `window.location.hostname`
2. Loads the tenant's Supabase config and branding from `tenants.json`
3. Applies CSS custom properties to `document.documentElement`
4. Sets the page `<title>` and favicon
5. Exposes a `TenantContext` React context for use throughout the app

### 4.2 CSS Custom Properties

The branding engine sets these variables, which the rest of the app reads
via `var(--color-primary)` etc.:

```css
--color-primary: <from branding>;
--color-primary-dark: <darkened variant>;
--color-primary-light: <lightened variant>;
```

All other colors (background, text, borders) remain theme-wide defaults.
Only the accent/brand color is tenant-specific.

### 4.3 What Is NOT Club-Specific

- Layout and page structure
- Booking rules (booking duration limits etc. are handled by `app_config` per club)
- Email templates (Supabase Edge Functions are deployed per project)

---

## 5. Onboarding Flow

### 5.1 Steps

```
1. Club fills out interest form on servebook.de
      ↓
2. Lucas receives email notification with club details
      ↓
3. Lucas manually:
   a. Creates new Supabase project
   b. Runs database migration script
   c. Configures club_settings rows
   d. Adds DNS entry / Vercel domain
   e. Adds entry to tenants.json + deploys
      ↓
4. Club receives access credentials and goes live
```

### 5.2 What the Club Provides

Via the interest form on servebook.de:
- Club name and contact person
- Preferred domain (custom or servebook.de subdomain)
- Number of courts
- Logo file (upload)
- Primary brand color (hex)
- Desired pricing tier

### 5.3 Estimated Setup Time per Club

Approximately 30–60 minutes for Lucas to complete steps 3a–3e.
This is acceptable for <50 clubs. Automation can be added later.

---

## 6. Super-Admin Dashboard

A protected route accessible only to the `SUPER_ADMIN` role (Lucas's account).
This role exists in the ServeBook tenant (a special internal Supabase project).

### 6.1 Features (v1)

- List of all onboarded clubs with their domain, status, and tier
- Link to each club's Supabase dashboard
- Basic usage stats (pulled manually or via admin API)
- Ability to mark a club as active/inactive in `tenants.json`

### 6.2 Implementation Note

In v1, the super-admin dashboard is a simple read-only view. No automated
provisioning. This keeps the implementation simple while providing the
visibility needed to manage the platform.

---

## 7. Pricing Tiers

| Tier | Monthly Price | Domain | Branding | Support |
|---|---|---|---|---|
| Starter | 29 € | `club.servebook.de` | Logo + color | Email |
| Club | 49 € | `club.servebook.de` | Logo + color + custom name | Priority email |
| Club Pro | 79 € | Custom domain (`buchung.club.de`) | Full white-label | Priority email |

### 7.1 Cost Structure (Lucas's cost per club)

- Vercel Pro: ~20 € / month flat (covers all clubs)
- Supabase Pro per project: ~10 € / month per club

**Break-even:** At 29 € / club, Lucas covers Supabase cost at 1 club and
Vercel cost spread across clubs. Profitable from club #3+.

### 7.2 Custom Domain Extra Cost

Custom domain support requires a Supabase custom domain add-on (+10 €/month/project)
for the auth email links to resolve correctly. This is why Club Pro is priced at 79 €
instead of 59 €.

---

## 8. Code Quality Standards

This project must be maintainable by human developers — not just AI assistants.
The following standards are non-negotiable:

### 8.1 File and Module Organization

- **One concern per file.** A file handles one feature or one layer (e.g., `TenantContext.jsx`, `useBranding.js`, `bookingService.js`).
- **No God components.** Components render UI. Business logic lives in hooks or service modules.
- **Feature folders.** Group related files by feature: `src/features/booking/`, `src/features/admin/`, `src/features/tenant/`.

### 8.2 Naming

- **Be explicit.** `fetchClubSettings()` not `getData()`. `TenantProvider` not `Provider`.
- **No abbreviations** unless universally understood (e.g., `id`, `url`, `css`).
- **Consistent tense.** Event handlers: `handleSubmit`, `handleChange`. Async fetchers: `fetchX`, `loadX`. Booleans: `isLoading`, `hasError`, `canBook`.

### 8.3 Comments

- Comments explain **why**, not what. If the code says what it does, a comment that repeats it is noise.
- Document non-obvious constraints: "Supabase invite links use PKCE — session must be exchanged before form submission."
- Do not use comments as a substitute for readable code.

### 8.4 Component Design

- **Props are the public API.** Keep prop lists short (<6 props). Group related props into objects.
- **No prop drilling past 2 levels.** Use React context for shared state (tenant config, user session).
- **Separate data fetching from rendering.** Hooks fetch; components render.

### 8.5 Testing Strategy

- Unit tests for pure business logic functions (pricing calculations, date utilities, validation).
- Integration tests for Supabase interactions (use a test Supabase project).
- Manual smoke tests for the full onboarding and booking flows before each release.

### 8.6 Git Discipline

- Commits are atomic and describe a single logical change.
- Commit message format: `type(scope): short description` (e.g., `feat(tenant): add domain-based tenant resolution`).
- Feature branches; PR review before merging to main.
- No force-pushing main.

---

## 9. Technical Constraints and Non-Goals

### 9.1 Constraints

- React + Vite (same stack as TC Schwarzenbek for familiarity)
- Plain CSS (no Tailwind, no CSS-in-JS — keeps styles readable and debuggable)
- No new runtime dependencies unless strongly justified
- Supabase only (no other backend services in v1)

### 9.2 Non-Goals (v1)

- Automated club provisioning (manual setup is intentional)
- Self-service club signup (requires payment integration)
- Payment processing (clubs are invoiced manually)
- Mobile apps
- Real-time multiplayer features beyond what Supabase Realtime already provides

---

## 10. Repository Structure

```
servebook/
├── docs/
│   └── specs/                  # Architecture and feature specs
├── public/
│   ├── tenants.json            # Domain → tenant config registry
│   ├── logos/                  # Per-club logo assets
│   └── favicons/               # Per-club favicons
├── src/
│   ├── features/
│   │   ├── tenant/             # TenantContext, useTenant, TenantProvider
│   │   ├── booking/            # Booking pages, hooks, service
│   │   ├── admin/              # Admin pages and analytics
│   │   └── auth/               # Login, register, welcome flows
│   ├── shared/
│   │   ├── components/         # Reusable UI components
│   │   ├── hooks/              # Shared hooks (useSupabase, etc.)
│   │   └── utils/              # Pure utility functions
│   ├── services/
│   │   └── apiClient.js        # Supabase client factory (tenant-aware)
│   └── App.jsx
├── scripts/
│   └── provision-club.sh       # Manual setup helper script
└── README.md
```

---

## 11. Open Questions

| # | Question | Owner | Due |
|---|---|---|---|
| 1 | Should TC Schwarzenbek migrate to the new repo or stay independent? | Lucas | Before dev starts |
| 2 | Which email sending service for transactional emails? (Supabase Auth emails vs. Resend) | Lucas | Before first club onboarding |
| 3 | How should logo assets be stored? (in-repo vs. Supabase Storage) | Lucas | Before first club onboarding |

---

## 12. Rollout Plan

**Phase 1:** Scaffold ServeBook repo, implement tenant resolution, validate with TC Schwarzenbek as Tenant #1.

**Phase 2:** Implement branding engine, club_settings table, full white-label UI.

**Phase 3:** Implement super-admin dashboard, onboarding form on servebook.de.

**Phase 4:** First external club onboarding (end-to-end test of the full flow).

**Phase 5:** Launch servebook.de publicly.
