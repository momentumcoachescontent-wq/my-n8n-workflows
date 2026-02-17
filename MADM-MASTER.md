# MADM Master Reference — Consolidated Ecosystem Document

> **Maintained by:** Momentum Coaches
> **Last updated:** 2026-02-17
> **Purpose:** Unified reference for the Mas Allá del Miedo (MADM) ecosystem, covering both the educational portal and the mindfulness application, to guide content generation and cross-platform strategy.

> **Workflow Status Legend:**
> `[ ]` Not started · `[~]` In progress · `[x]` Complete · `[!]` Blocked

---

## Table of Contents

1. [Ecosystem Overview](#1-ecosystem-overview)
2. [MADM Portal — Mas Allá del Miedo](#2-madm-portal--mas-allá-del-miedo)
   - [2.1 Mission & Audience](#21-mission--audience)
   - [2.2 Production URLs](#22-production-urls)
   - [2.3 Core Content Pillars](#23-core-content-pillars)
   - [2.4 Courses & Curriculum](#24-courses--curriculum)
   - [2.5 Tech Stack](#25-tech-stack)
   - [2.6 Database Architecture](#26-database-architecture)
   - [2.7 API Surface](#27-api-surface)
   - [2.8 Payments & Monetization](#28-payments--monetization)
   - [2.9 Pending Features (Phase 6)](#29-pending-features-phase-6)
3. [MADM Application — Mindful Navigator](#3-madm-application--mindful-navigator)
   - [3.1 Mission & Audience](#31-mission--audience)
   - [3.2 Key Features](#32-key-features)
   - [3.3 Tech Stack](#33-tech-stack)
   - [3.4 Database Architecture](#34-database-architecture)
   - [3.5 Mobile & Cross-Platform](#35-mobile--cross-platform)
   - [3.6 Admin Capabilities](#36-admin-capabilities)
4. [Ecosystem Relationship & Synergies](#4-ecosystem-relationship--synergies)
   - [4.1 Complementary Roles](#41-complementary-roles)
   - [4.2 Shared Technical Foundation](#42-shared-technical-foundation)
   - [4.3 User Journey Across Platforms](#43-user-journey-across-platforms)
5. [Content Generation Strategy](#5-content-generation-strategy)
   - [5.1 Content Types by Platform](#51-content-types-by-platform)
   - [5.2 Content Pillars & Themes](#52-content-pillars--themes)
   - [5.3 Cross-Platform Content Flow](#53-cross-platform-content-flow)
   - [5.4 n8n Workflow Registry](#54-n8n-workflow-registry)
6. [Repositories & Development Setup](#6-repositories--development-setup)
   - [6.1 MADM Portal Setup](#61-madm-portal-setup)
   - [6.2 Mindful Navigator Setup](#62-mindful-navigator-setup)
7. [Infrastructure & Deployment](#7-infrastructure--deployment)
8. [Security & Credentials Reference](#8-security--credentials-reference)
9. [Roadmap & Open Items](#9-roadmap--open-items)
10. [n8n Workflow Implementation Guide](#10-n8n-workflow-implementation-guide)
    - [10.1 P0-A — Topic Pillars, Keywords & Hashtags Engine](#101-p0-a--topic-pillars-keywords--hashtags-engine)
    - [10.2 P0-B — Trend & Hook Identification Engine](#102-p0-b--trend--hook-identification-engine)
    - [10.3 P1-A — Social Media Content & Publishing](#103-p1-a--social-media-content--publishing)
    - [10.4 P1-B — Meditation Audio Generation](#104-p1-b--meditation-audio-generation)
    - [10.5 P1-C — Short Video Creation Pipeline](#105-p1-c--short-video-creation-pipeline)
    - [10.6 P3/P4 — Sales Support Workflow](#106-p3p4--sales-support-workflow)
    - [10.7 P3/P4 — Discord Channel Support](#107-p3p4--discord-channel-support)
    - [10.8 P3/P4 — Journal Intelligence & Brand Strategy](#108-p3p4--journal-intelligence--brand-strategy)
    - [10.9 Shared Infrastructure Setup](#109-shared-infrastructure-setup)

---

## 1. Ecosystem Overview

The **Mas Allá del Miedo (MADM)** ecosystem is a two-product platform built by Momentum Coaches to serve adolescents and young adults in their emotional growth journey. The two products are deeply complementary:

| Dimension | MADM Portal (`madm`) | Mindful Navigator (`mindful-navigator`) |
|---|---|---|
| **Primary role** | Educational portal — courses, book, blog | Daily wellness app — tools, meditations, journal |
| **Delivery model** | Web-first (Cloudflare Pages) | Web + Mobile (React + Capacitor) |
| **Backend** | Hono on Cloudflare Workers + D1 | Supabase (Postgres + Edge Functions) |
| **Auth** | Custom (bcrypt sessions) | Supabase Auth |
| **Monetization** | Course sales (Stripe + PayPal) | Premium subscription + Shop |
| **Content focus** | Structured curriculum (4 courses, book) | Daily practices (meditations, journal, tools) |
| **GitHub** | `momentumcoachescontent-wq/madm` | `momentumcoachescontent-wq/mindful-navigator` |
| **Commits** | 15+ | 255+ |

Together they form a complete **learning-to-living pipeline**: users learn the theory and frameworks in the Portal, then apply them daily through the Application.

---

## 2. MADM Portal — Mas Allá del Miedo

### 2.1 Mission & Audience

**Mas Allá del Miedo** ("Beyond Fear") is an educational and emotional support ecosystem for adolescents and young adults. Its mission is to help young people:

- Understand their emotions and internal states
- Detect manipulation and unhealthy relational patterns
- Use psychological tools ethically and responsibly
- Lead their lives with clarity and personal power

The content is **explicitly educational** and positions itself as a complement to — not a substitute for — professional therapy.

### 2.2 Production URLs

| Environment | URL |
|---|---|
| Primary (Cloudflare Pages) | https://mas-alla-del-miedo.pages.dev |
| Alternative | https://cab283a2.mas-alla-del-miedo.pages.dev |
| Demo account | demo@masalladelmiedo.com / demo123 |
| Demo access | All 4 courses unlocked |

### 2.3 Core Content Pillars

The Portal delivers content across these primary formats:

1. **The Book** — The central artifact of the MADM method; serves as the theoretical anchor
2. **The Method** — A structured psychological framework adapted for youth
3. **Online Courses** — 4 self-paced courses with video, notes, and resources
4. **Free Resources** — Lead-capture materials and educational assets
5. **Blog** — 10+ seeded articles on emotional psychology topics
6. **Community** — Social connection and peer support space
7. **Contact / Lead Capture** — Forms for subscriptions and inquiries

### 2.4 Courses & Curriculum

The portal currently offers **4 complete courses with 20 total lessons**:

| # | Course Title | Theme |
|---|---|---|
| 1 | Límites personales | Personal boundaries |
| 2 | Miedo al rechazo | Fear of rejection |
| 3 | Manejo de conflictos | Conflict management |
| 4 | Inteligencia emocional | Emotional intelligence |

Each lesson includes:
- Video content (Cloudflare Stream — pending Phase 6)
- Written lesson body
- Downloadable resources
- Student notes functionality
- Progress tracking

### 2.5 Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Backend framework | Hono | 4.10.7 |
| Runtime | Cloudflare Pages + Workers | — |
| Database | Cloudflare D1 (SQLite) | — |
| Object storage | Cloudflare R2 | — |
| Frontend styling | Tailwind CSS | — |
| Build tool | Vite | 6.3.5 |
| Deployment CLI | Wrangler | 4.51.0 |
| Process manager | PM2 | — |
| Language | TypeScript | — |
| Auth | bcryptjs (password hashing + sessions) | — |
| Payments | Stripe SDK + PayPal SDK | — |
| Validation | Zod | — |
| HTML parsing | Cheerio | — |
| Image processing | @jsquash | — |
| XSS protection | xss library | — |
| Node.js requirement | 22.x | — |

**Build stats:** ~384 KB compiled Worker, ~2-3s build time, 261 modules transformed.

### 2.6 Database Architecture

The D1 database contains **24 tables** across **5 migration files**:

| Migration | Tables Created |
|---|---|
| `0001_initial_schema.sql` | `users`, `user_sessions`, `contacts`, `subscribers` |
| `0002_blog_posts.sql` | `blog_posts` |
| `0003_courses.sql` | `courses`, `paid_enrollments`, `payment_transactions`, `payment_refunds` |
| `0004_learning_platform.sql` | `lessons`, `lesson_resources`, `student_progress` |
| `0005_quizzes.sql` | `quizzes`, `quiz_questions`, `quiz_options`, `quiz_attempts`, `quiz_answers`, `certificates` |

### 2.7 API Surface

19 functional API endpoints covering:

- Contact forms
- Subscription / lead capture
- User authentication (register, login, session management)
- Payment processing (Stripe + PayPal webhooks)
- Lesson management
- Student progress tracking

### 2.8 Payments & Monetization

| Gateway | Integration |
|---|---|
| Stripe | Full SDK + webhook handler |
| PayPal | Full SDK + webhook handler |

Course purchases trigger:
1. Payment intent creation
2. Webhook validation
3. `paid_enrollments` record creation
4. Access grant to course content

### 2.9 Pending Features (Phase 6)

| Feature | Status |
|---|---|
| Video hosting via Cloudflare Stream | Planned |
| Quizzes and course evaluations | Schema ready (`0005_quizzes.sql`) |
| Automated certificates | Schema ready |
| Video transcriptions | Planned |
| Discord community integration | Planned |
| Gamification system | Planned |
| Discussion forums | Planned |

---

## 3. MADM Application — Mindful Navigator

### 3.1 Mission & Audience

**Mindful Navigator** is the daily companion application for the MADM ecosystem. Where the Portal teaches the frameworks, the Application is where users practice them daily. It provides guided meditations, journaling, wellness tools, community, and gamified challenges — all designed to make emotional intelligence a daily habit.

- **Repository created:** January 27, 2026
- **Commits:** 255+ (actively developed)
- **Built with:** Lovable (AI-assisted development platform)
- **Supabase Project ID:** `dcncnrlbwvknssanwlgp`

### 3.2 Key Features

| # | Feature | Description |
|---|---|---|
| 1 | **Authentication & Onboarding** | Registration, login, onboarding flow |
| 2 | **Meditations** | Guided audio meditation sessions |
| 3 | **Journal** | Personal journaling with individual entry pages |
| 4 | **Wellness Tools** | Curated psychological tools with detail views |
| 5 | **Library** | Content library (audio, articles, resources) |
| 6 | **Community** | Social feed / group space |
| 7 | **Daily Challenges** | Gamified daily wellness challenges |
| 8 | **Gamification & Rankings** | Points system, leaderboards, rewards |
| 9 | **SOS Feature** | Crisis / emergency support widget |
| 10 | **Shop / E-commerce** | Products, order history, admin product management |
| 11 | **Premium Tier** | Subscription gate for premium content |
| 12 | **Scanner** | Barcode / QR scanner (physical product integration) |
| 13 | **Admin Panel** | Dashboard, user/audio/product management |
| 14 | **Data Management** | Admin-level data tooling |
| 15 | **Profile & Settings** | User profile customization and app settings |

### 3.3 Tech Stack

#### Frontend

| Technology | Role |
|---|---|
| React 18.3.1 | UI framework |
| TypeScript | Type-safe JavaScript |
| Vite + SWC | Build tool and fast compiler |
| Tailwind CSS + PostCSS | Utility-first styling |
| shadcn/ui + Radix UI (30+ packages) | Accessible component library |
| React Router | Client-side navigation |
| TanStack Query | Server state and data fetching |
| React Hook Form + Zod | Forms and validation |
| Recharts | Data visualizations / charts |
| Embla Carousel | Carousel / slider components |
| Lucide React | Icon library |
| Sonner | Toast notifications |
| EmailJS | Email sending from frontend |

#### Backend / Database

| Technology | Role |
|---|---|
| Supabase | Auth, database (Postgres), storage, edge functions |
| PLpgSQL | Stored procedures / SQL migrations |

#### Mobile

| Technology | Role |
|---|---|
| Capacitor | Cross-platform wrapper (iOS / Android) |

#### DevOps / Tooling

| Technology | Role |
|---|---|
| Vitest | Unit testing |
| ESLint | Code linting |
| GitHub Actions | CI/CD automation |

**Language distribution:** TypeScript 90.9% · PLpgSQL 7.9% · Other 1.2%

### 3.4 Database Architecture

Managed via Supabase migrations with notable schema components:

| File | Purpose |
|---|---|
| `restore_complete_schema.sql` | Full schema restore |
| `setup_metrics.sql` | Usage and engagement metrics |
| `setup_commerce_v2.sql` | Shop / e-commerce schema |
| `supabase/migrations/` | Incremental migration files |
| `supabase/functions/` | Edge functions |

### 3.5 Mobile & Cross-Platform

Capacitor enables the React web app to be packaged as a native iOS and Android application, providing:

- Native device APIs (camera for scanner, audio playback)
- App store distribution
- Push notifications (planned)
- Offline capabilities (planned)

### 3.6 Admin Capabilities

The built-in admin panel supports:

| Page | Capability |
|---|---|
| `AdminDashboard.tsx` | Overview metrics and system health |
| `AdminUsers.tsx` | User management, roles, access |
| `AdminAudio.tsx` | Upload and manage meditation audio |
| `AdminProducts.tsx` | Shop product CRUD |
| `DataManagement.tsx` | Raw data operations and exports |

---

## 4. Ecosystem Relationship & Synergies

### 4.1 Complementary Roles

```
┌──────────────────────────────────────────────────┐
│              MADM Ecosystem                      │
│                                                  │
│  ┌──────────────────┐    ┌─────────────────────┐ │
│  │   MADM Portal    │    │  Mindful Navigator  │ │
│  │  (Learn)         │───▶│  (Practice)         │ │
│  │                  │    │                     │ │
│  │  • Courses       │    │  • Daily tools      │ │
│  │  • Book          │    │  • Meditations      │ │
│  │  • Blog          │    │  • Journal          │ │
│  │  • Method        │    │  • Community        │ │
│  │  • Free content  │    │  • Challenges       │ │
│  └──────────────────┘    └─────────────────────┘ │
│           │                        │             │
│           └──────────┬─────────────┘             │
│                      ▼                           │
│              Single User Journey                 │
│         Discover → Learn → Practice → Grow       │
└──────────────────────────────────────────────────┘
```

### 4.2 Shared Technical Foundation

Despite different backend choices, both platforms share:

| Component | Both Use |
|---|---|
| Language | TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS |
| Validation | Zod |
| Form handling | React Hook Form (Navigator) / Hono forms (Portal) |
| Auth sessions | bcrypt-based (Portal) · Supabase Auth (Navigator) |
| Content auth | Email + password |

### 4.3 User Journey Across Platforms

```
DISCOVERY
   │
   ▼
Free Blog Content (Portal)
   │
   ▼
Free Resources / Lead Capture (Portal)
   │
   ▼
Book Purchase / Course Purchase (Portal — Stripe/PayPal)
   │
   ├──▶ Complete Courses (Portal)
   │         ↕
   └──▶ Daily Practice (Mindful Navigator)
              │
              ├── Meditations aligned with course themes
              ├── Journal entries processing course insights
              ├── Tools reinforcing method concepts
              └── Community for peer accountability
```

**Key integration opportunity:** Course completions on the Portal should unlock content or achievements on the Navigator. This cross-platform auth bridge is an open integration item.

---

## 5. Content Generation Strategy

### 5.1 Content Types by Platform

#### MADM Portal Content Types

| Type | Format | Cadence |
|---|---|---|
| Blog articles | Long-form HTML/Markdown (~800-1500 words) | Weekly |
| Course lessons | Structured text + video script | Per module |
| Free resource PDFs | Guide / worksheet format | Monthly |
| Email sequences | Lead nurture / onboarding | Per campaign |
| Landing page copy | Conversion-focused | Per launch |
| Social proof / testimonials | Short quotes | Ongoing |

#### Mindful Navigator Content Types

| Type | Format | Cadence |
|---|---|---|
| Guided meditation scripts | Audio-ready prose (5-20 min) | Weekly |
| Daily challenge prompts | Short (50-100 words) | Daily |
| Journal prompts | Open-ended questions | Daily |
| Wellness tool descriptions | Instructional (200-400 words) | Per tool |
| Community posts / announcements | Short-form social | Weekly |
| Push notification copy | Ultra-short (max 100 chars) | Daily |
| Premium content descriptions | Marketing copy | Per product |

### 5.2 Content Pillars & Themes

All content across both platforms anchors to these core themes derived from the MADM Method and course curriculum:

| Pillar | Portal Course | Navigator Feature | Keywords |
|---|---|---|---|
| **Personal Boundaries** | Curso 1 — Límites personales | Tools, Journal | límites, autorespeto, decisiones, NO, espacio personal |
| **Fear of Rejection** | Curso 2 — Miedo al rechazo | Meditations, Challenges | aprobación, pertenencia, autovalía, vulnerabilidad |
| **Conflict Management** | Curso 3 — Manejo de conflictos | Community, Tools | comunicación, empatía, resolución, asertividad |
| **Emotional Intelligence** | Curso 4 — Inteligencia emocional | Journal, Tools | emociones, autoconciencia, regulación, gestión |
| **Mindfulness** | Method (cross-cutting) | Meditations | presente, atención, respiración, calma, observación |
| **Identity & Power** | Book (foundational) | Profile, Gamification | identidad, claridad, propósito, agencia, poder personal |

### 5.3 Cross-Platform Content Flow

The n8n workflow engine (this repository) should orchestrate the following content generation flows:

```
[AI Content Generator]
        │
        ├──▶ Blog post (Portal) ──▶ Push to D1 via Portal API
        │
        ├──▶ Meditation script ──▶ Push to Supabase admin_audio table
        │
        ├──▶ Daily challenge ──▶ Push to Supabase daily_challenges table
        │
        ├──▶ Journal prompt ──▶ Push to Supabase journal_prompts table
        │
        ├──▶ Social post ──▶ Queue for manual review / direct publish
        │
        └──▶ Email sequence ──▶ Push to email platform (integration TBD)
```

### 5.4 n8n Workflow Registry

All workflows follow the dependency order: **P0 (foundations) → P1 (primary content) → P3/P4 (advanced).**
P0 outputs feed into every downstream workflow as shared context.

| Priority | ID | Workflow | Trigger | Key Output | Section |
|---|---|---|---|---|---|
| **P0** | `WF-00A` | Topic Pillars, Keywords & Hashtags Engine | Weekly (Mon 06:00) | Enriched pillar JSON stored in n8n static data | [10.1](#101-p0-a--topic-pillars-keywords--hashtags-engine) |
| **P0** | `WF-00B` | Trend & Hook Identification Engine | Daily (07:00) | Ranked hook list → shared context | [10.2](#102-p0-b--trend--hook-identification-engine) |
| **P1** | `WF-01A` | Social Media Content & Publishing | Daily (09:00) | Posts published to TikTok / IG / FB / LinkedIn | [10.3](#103-p1-a--social-media-content--publishing) |
| **P1** | `WF-01B` | Meditation Audio Generation | Weekly (Tue 08:00) | Audio file → Supabase Storage + `audio_library` row | [10.4](#104-p1-b--meditation-audio-generation) |
| **P1** | `WF-01C` | Short Video Creation Pipeline | Weekly (Wed 08:00) | Video file → social queue + YouTube upload | [10.5](#105-p1-c--short-video-creation-pipeline) |
| **P3** | `WF-03A` | Sales Support Workflow | Event-driven (lead/payment) | CRM update + email sequence trigger | [10.6](#106-p3p4--sales-support-workflow) |
| **P3** | `WF-03B` | Discord Channel Support | Event-driven + scheduled | Discord messages + moderation alerts | [10.7](#107-p3p4--discord-channel-support) |
| **P4** | `WF-04A` | Journal Intelligence & Brand Strategy | Weekly (Sun 20:00) | Anonymized insight report → brand strategy feed | [10.8](#108-p3p4--journal-intelligence--brand-strategy) |

---

## 6. Repositories & Development Setup

### 6.1 MADM Portal Setup

**Repository:** https://github.com/momentumcoachescontent-wq/madm

```bash
# Clone and install
git clone https://github.com/momentumcoachescontent-wq/madm
cd madm
npm install

# Development
npm run dev               # Local dev with Vite + Tailwind
npm run dev:sandbox       # Development with Wrangler (Workers environment)

# Database
npm run db:migrate:local  # Apply migrations locally
npm run db:migrate:prod   # Apply migrations to production D1

# Deployment
npm run build             # Compile for production
npm run deploy            # Build + deploy to Cloudflare Pages
```

**Wrangler config (`wrangler.jsonc`):**

```json
{
  "name": "madm",
  "pages_build_output_dir": "dist",
  "compatibility_date": "2025-11-26",
  "compatibility_flags": ["nodejs_compat"],
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "mas-alla-del-miedo-db",
      "database_id": "4e3ef353-1198-4cd5-b415-a70e817b0b22"
    }
  ],
  "r2_buckets": [
    {
      "binding": "IMAGES_BUCKET",
      "bucket_name": "mas-alla-del-miedo-images"
    }
  ]
}
```

**Local secrets (`.dev.vars` — not committed):**
- Stripe keys
- PayPal keys
- Session secret

### 6.2 Mindful Navigator Setup

**Repository:** https://github.com/momentumcoachescontent-wq/mindful-navigator

```bash
# Clone and install
git clone https://github.com/momentumcoachescontent-wq/mindful-navigator
cd mindful-navigator
npm install

# Development
npm run dev       # Local dev server (Vite)
npm run build     # Production build
npm run test      # Run Vitest tests
npm run lint      # ESLint

# Mobile (Capacitor)
npx cap sync      # Sync web assets to native projects
npx cap open ios  # Open in Xcode
npx cap open android  # Open in Android Studio
```

**Supabase config:**
- Project ID: `dcncnrlbwvknssanwlgp`
- Config: `supabase/config.toml`
- Migrations: `supabase/migrations/`
- Edge functions: `supabase/functions/`

---

## 7. Infrastructure & Deployment

### MADM Portal Infrastructure

```
Cloudflare Pages (CDN + hosting)
    └── Cloudflare Workers (Hono API)
        ├── Cloudflare D1 (SQLite database)
        └── Cloudflare R2 (image storage)

Payment Processing:
    ├── Stripe (cards + webhooks)
    └── PayPal (alternative payment + webhooks)
```

### Mindful Navigator Infrastructure

```
Lovable (hosted deployment) / Custom hosting
    └── React SPA (Vite build)
        └── Supabase Backend
            ├── PostgreSQL database
            ├── Supabase Auth
            ├── Supabase Storage (audio files, images)
            └── Supabase Edge Functions

Mobile:
    ├── Capacitor → iOS App (App Store)
    └── Capacitor → Android App (Play Store)
```

### n8n Workflows Infrastructure (this repo)

```
n8n (self-hosted or cloud)
    ├── HTTP Request → Portal API endpoints
    ├── Supabase node → Navigator database
    ├── AI/LLM nodes → Content generation
    └── Scheduling → Daily/weekly triggers
```

---

## 8. Security & Credentials Reference

> All actual credentials are stored in environment secrets and never committed to version control.

| Platform | Secret Type | Storage Location |
|---|---|---|
| MADM Portal | Stripe keys | Cloudflare Pages secrets (`wrangler pages secret put`) |
| MADM Portal | PayPal keys | Cloudflare Pages secrets |
| MADM Portal | Session secret | `.dev.vars` (local) / Cloudflare secrets (prod) |
| Mindful Navigator | Supabase URL + anon key | Supabase dashboard / env vars |
| Mindful Navigator | Supabase service role key | Server-side env only |
| n8n workflows | All API credentials | n8n credential store (encrypted) |

**Demo access (MADM Portal):**
- Email: `demo@masalladelmiedo.com`
- Password: `demo123`
- Access: All 4 courses

---

## 9. Roadmap & Open Items

### Cross-Platform Integration (Highest Priority)

- [ ] **Unified auth bridge** — Single SSO so Portal course completions unlock Navigator content
- [ ] **Course-to-practice mapping** — Each Portal lesson suggests a Navigator meditation/tool
- [ ] **Progress sync** — Portal course progress visible in Navigator profile

### MADM Portal Phase 6

- [ ] Video hosting via Cloudflare Stream
- [ ] Quizzes and course evaluations (schema ready)
- [ ] Automated certificates (schema ready)
- [ ] Video transcriptions for accessibility
- [ ] Discord community integration
- [ ] Gamification system
- [ ] Discussion forums

### Mindful Navigator

- [ ] Push notifications via Capacitor
- [ ] Offline mode for meditations
- [ ] App store submissions (iOS + Android)
- [ ] Premium subscription billing integration

### n8n Workflows — Implementation Status

| ID | Workflow | Status | Blocker |
|---|---|---|---|
| `WF-00A` | Topic Pillars, Keywords & Hashtags Engine | `[ ]` Not started | Shared infra setup (§10.9) |
| `WF-00B` | Trend & Hook Identification Engine | `[ ]` Not started | Shared infra setup (§10.9) |
| `WF-01A` | Social Media Content & Publishing | `[ ]` Not started | WF-00A + WF-00B + social API keys |
| `WF-01B` | Meditation Audio Generation | `[ ]` Not started | ElevenLabs API key |
| `WF-01C` | Short Video Creation Pipeline | `[ ]` Not started | Video AI service selection |
| `WF-03A` | Sales Support Workflow | `[ ]` Scope TBD | — |
| `WF-03B` | Discord Channel Support | `[ ]` Scope TBD | Discord bot token |
| `WF-04A` | Journal Intelligence & Brand Strategy | `[ ]` Scope TBD | Supabase service role access |

### Analytics & Metrics

- [ ] Unified analytics dashboard across both platforms
- [ ] Funnel tracking: Portal visitor → course buyer → Navigator user
- [ ] Content performance metrics feeding back into WF-00A pillar weights

---

*This document is the single source of truth for the MADM ecosystem. Update it whenever significant changes are made to either platform or the content strategy evolves.*

---

## 10. n8n Workflow Implementation Guide

> **Dependency rule:** Always complete §10.9 (Shared Infrastructure Setup) before building any individual workflow. WF-00A and WF-00B must be operational before P1 workflows are activated.

---

### 10.1 P0-A — Topic Pillars, Keywords & Hashtags Engine

**File:** `workflows/WF-00A-pillar-keywords-hashtags.json`

#### Purpose

Maintains a living, trend-aware knowledge base of the MADM content pillars enriched with current keywords, hashtags, and search volumes. This output becomes the **shared context payload** consumed by every downstream workflow (WF-00B, WF-01A, WF-01B, WF-01C).

#### Trigger

- **Schedule:** Every Monday at 06:00
- **Manual:** On-demand via n8n UI (for initial setup and testing)

#### Data Flow

```
[Cron Trigger — Mon 06:00]
        │
        ▼
[Load Base Pillars]          ← Static JSON: 6 MADM pillars + seed keywords
        │
        ├──▶ [Google Trends API / SerpAPI]   ← Trend volume per keyword
        │
        ├──▶ [Web Scraper / RSS — Social Listening]
        │         ├── TikTok trending audio/tags (via third-party scraper)
        │         ├── Instagram Explore hashtags (via Apify or RapidAPI)
        │         └── Reddit r/mentalhealth, r/psychology trending posts
        │
        ├──▶ [Claude AI Node — Keyword Enrichment]
        │         Prompt: "Given the MADM pillars and trend data below,
        │         generate 20 SEO keywords and 15 hashtags per pillar
        │         ranked by relevance and current trend velocity."
        │
        └──▶ [Write to n8n Static Data / Google Sheets]
                  Key: `madm_pillar_context_latest`
                  Fields: pillar, keywords[], hashtags[], trend_score,
                          updated_at, sample_hooks[]
```

#### n8n Nodes Required

| Node | Purpose |
|---|---|
| `Cron` | Weekly trigger |
| `Code` (JS) | Load base pillar definitions |
| `HTTP Request` | Google Trends / SerpAPI calls |
| `HTTP Request` | Social listening API (Apify / RapidAPI) |
| `Anthropic` (Claude) | Keyword and hashtag enrichment |
| `Google Sheets` | Persistent output store (human-readable) |
| `n8n Static Data` (Code node) | Machine-readable store for downstream workflows |
| `Slack` (optional) | Weekly summary notification to team |

#### External Services & Credentials

| Service | Purpose | n8n Credential Name |
|---|---|---|
| SerpAPI or DataForSEO | Google Trends keyword volumes | `serp_api_key` |
| Apify | TikTok / Instagram scraping | `apify_api_token` |
| Anthropic (Claude) | AI enrichment | `anthropic_api_key` |
| Google Sheets API | Persistent pillar store | `google_sheets_oauth` |

#### Setup Tasks

- [ ] **10.1.1** Create `WF-00A-pillar-keywords-hashtags.json` workflow file
- [ ] **10.1.2** Define base pillar JSON (6 pillars + 10 seed keywords each) as a `Code` node constant
- [ ] **10.1.3** Register SerpAPI account and add `serp_api_key` credential to n8n
- [ ] **10.1.4** Register Apify account, create TikTok Hashtag Scraper actor, add `apify_api_token`
- [ ] **10.1.5** Create Google Sheet `MADM-Pillar-Keywords` with columns: `pillar | keyword | hashtag | trend_score | platform | updated_at`
- [ ] **10.1.6** Connect Google Sheets OAuth in n8n, configure sheet ID
- [ ] **10.1.7** Write Claude prompt template for keyword/hashtag enrichment
- [ ] **10.1.8** Test end-to-end with a single pillar (Límites Personales)
- [ ] **10.1.9** Validate output structure matches the schema expected by WF-00B and WF-01A
- [ ] **10.1.10** Enable weekly schedule and document the output sheet URL in §8

#### Output Schema

```json
{
  "updated_at": "2026-02-17T06:00:00Z",
  "pillars": [
    {
      "id": "limites_personales",
      "label": "Límites Personales",
      "seo_keywords": ["límites saludables", "poner límites", "..."],
      "hashtags": {
        "tiktok": ["#limites", "#saludmental", "..."],
        "instagram": ["#limitessaludables", "..."],
        "linkedin": ["#InteligenciaEmocional", "..."]
      },
      "trend_score": 87,
      "current_hooks": ["Hook 1...", "Hook 2..."]
    }
  ]
}
```

---

### 10.2 P0-B — Trend & Hook Identification Engine

**File:** `workflows/WF-00B-trend-hook-engine.json`

#### Purpose

Runs daily to surface the **most resonant, timely hooks** for MADM content — specific phrases, angles, or cultural moments that make social posts and blog intros instantly compelling. Outputs a ranked hook list that WF-01A pulls from when composing social posts.

#### Trigger

- **Schedule:** Daily at 07:00 (before WF-01A at 09:00)

#### Data Flow

```
[Cron Trigger — Daily 07:00]
        │
        ▼
[Load Pillar Context]       ← Read WF-00A output (n8n Static Data)
        │
        ├──▶ [RSS Feed Aggregator]
        │         ├── Psychology Today RSS
        │         ├── Verywell Mind RSS
        │         ├── Medium (#mentalhealth, #emotionalintelligence)
        │         └── El País / BBC Mundo (youth/psychology topics)
        │
        ├──▶ [YouTube Trending API]   ← Trending videos in Health/Education ES
        │
        ├──▶ [Twitter/X API v2]       ← Trending topics filtered by pillar keywords
        │
        ├──▶ [Claude AI Node — Hook Synthesis]
        │         Prompt: "Based on today's trending content and the MADM
        │         pillar themes, generate 5 high-impact hooks per pillar.
        │         Each hook must: start with tension/curiosity, be under
        │         12 words, be appropriate for youth (14-25), be in Spanish."
        │
        └──▶ [Write to n8n Static Data]
                  Key: `madm_daily_hooks`
                  Fields: pillar_id, hook_text, hook_type,
                          source_trend, relevance_score, created_at
```

#### n8n Nodes Required

| Node | Purpose |
|---|---|
| `Cron` | Daily trigger |
| `Code` (JS) | Load WF-00A pillar context |
| `RSS Feed Read` | Multiple psychology/wellness RSS feeds |
| `HTTP Request` | YouTube Data API v3 (trending) |
| `HTTP Request` | Twitter/X API v2 (trends) |
| `Anthropic` (Claude) | Hook synthesis and ranking |
| `n8n Static Data` (Code node) | Store daily hooks for WF-01A |
| `Google Sheets` (append) | Log hooks for performance analysis |

#### External Services & Credentials

| Service | Purpose | n8n Credential Name |
|---|---|---|
| YouTube Data API v3 | Trending video topics | `youtube_api_key` |
| Twitter/X API v2 | Daily trending topics | `twitter_bearer_token` |
| Anthropic (Claude) | Hook generation | `anthropic_api_key` |
| Google Sheets API | Hook performance log | `google_sheets_oauth` |

#### Setup Tasks

- [ ] **10.2.1** Create `WF-00B-trend-hook-engine.json` workflow file
- [ ] **10.2.2** Curate list of RSS feeds (min 5 Spanish-language, 3 English-language) and configure `RSS Feed Read` nodes
- [ ] **10.2.3** Register Google Cloud project, enable YouTube Data API v3, add `youtube_api_key`
- [ ] **10.2.4** Apply for Twitter/X API v2 Developer access, add `twitter_bearer_token`
- [ ] **10.2.5** Write Claude hook synthesis prompt template with few-shot examples of good MADM hooks
- [ ] **10.2.6** Create Google Sheet `MADM-Daily-Hooks` for logging (columns: `date | pillar | hook | type | score | used_in`)
- [ ] **10.2.7** Define hook types taxonomy: `curiosity_gap | stat_shock | identity_challenge | story_open | question`
- [ ] **10.2.8** Test with a single pillar and validate hook quality with team
- [ ] **10.2.9** Confirm WF-00B completes before WF-01A trigger (verify timing buffer ≥ 30 min)
- [ ] **10.2.10** Enable daily schedule

---

### 10.3 P1-A — Social Media Content & Publishing

**File:** `workflows/WF-01A-social-media-publish.json`

#### Purpose

Generates platform-native social media posts for **TikTok, Instagram, Facebook, and LinkedIn** using the active pillar context (WF-00A) and daily hooks (WF-00B), then publishes or queues them via each platform's API. Also generates blog posts for the MADM Portal.

#### Trigger

- **Schedule:** Daily at 09:00
- **Prerequisite:** WF-00A (weekly) and WF-00B (daily 07:00) must have run

#### Platform Strategy

| Platform | Format | Tone | Content Focus | Post Frequency |
|---|---|---|---|---|
| **TikTok** | Hook + script (60-90s video caption + hashtags) | Gen-Z, raw, direct | Hooks, challenges, emotional truth | 1/day |
| **Instagram** | Caption + carousel text + hashtags | Warm, visual, aspirational | Tips, quotes, behind-the-scenes | 1/day |
| **Facebook** | Long-form post + link | Informative, community | Articles, course promos, stories | 4-5/week |
| **LinkedIn** | Professional insight + CTA | Authoritative, reflective | Method explainers, research, team | 2-3/week |

#### Data Flow

```
[Cron Trigger — Daily 09:00]
        │
        ▼
[Load Pillar Context]         ← WF-00A output
[Load Daily Hooks]            ← WF-00B output
        │
        ▼
[Determine Active Pillar]     ← Rotate through 6 pillars weekly
        │
        ├──▶ [Claude AI — TikTok Script + Caption]
        │         Output: hook (≤12 words) + video script (60s) +
        │                 5 hashtags from WF-00A
        │
        ├──▶ [Claude AI — Instagram Caption + Carousel]
        │         Output: caption (150 words) + 5 carousel slide texts +
        │                 12 hashtags + CTA
        │
        ├──▶ [Claude AI — Facebook Post]
        │         Output: long-form post (300 words) + link to Portal blog
        │
        ├──▶ [Claude AI — LinkedIn Post]
        │         Output: professional insight (250 words) + 3 hashtags
        │
        ├──▶ [Claude AI — Blog Post Draft]
        │         Output: full article (800-1200 words) for Portal
        │
        ├──▶ [Human Review Gate]  ← Optional: send to Slack for approval
        │
        ├──▶ [TikTok API / Buffer]     → Publish or schedule TikTok
        ├──▶ [Instagram Graph API]     → Publish or schedule IG post
        ├──▶ [Facebook Graph API]      → Publish or schedule FB post
        ├──▶ [LinkedIn API / Buffer]   → Publish or schedule LinkedIn
        └──▶ [HTTP POST — Portal API]  → Push blog draft to D1 `blog_posts`
```

#### n8n Nodes Required

| Node | Purpose |
|---|---|
| `Cron` | Daily trigger |
| `Code` (JS) | Load shared context, pillar rotation logic |
| `Anthropic` (Claude) × 5 | One per content type |
| `Slack` | Human review / approval gate |
| `HTTP Request` | TikTok Content Posting API |
| `HTTP Request` | Instagram Graph API |
| `HTTP Request` | Facebook Graph API |
| `HTTP Request` | LinkedIn API |
| `HTTP Request` | MADM Portal blog post endpoint |
| `Google Sheets` (append) | Content calendar log |

#### External Services & Credentials

| Service | Purpose | n8n Credential Name |
|---|---|---|
| Anthropic (Claude) | All content generation | `anthropic_api_key` |
| TikTok Content Posting API | Publish TikTok posts | `tiktok_access_token` |
| Instagram Graph API (Meta) | Publish IG posts | `meta_access_token` |
| Facebook Graph API (Meta) | Publish FB posts | `meta_access_token` (shared) |
| LinkedIn API | Publish LinkedIn posts | `linkedin_access_token` |
| Buffer (optional) | Unified social scheduling | `buffer_api_key` |
| MADM Portal API | Push blog posts | `madm_portal_api_key` |
| Slack | Team review notifications | `slack_webhook_url` |

#### Setup Tasks

- [ ] **10.3.1** Create `WF-01A-social-media-publish.json` workflow file
- [ ] **10.3.2** Register Meta Developer App, enable Instagram + Facebook Graph API, obtain `meta_access_token`
- [ ] **10.3.3** Apply for TikTok Content Posting API access, obtain `tiktok_access_token`
- [ ] **10.3.4** Register LinkedIn Developer App, enable Share API + Community Management API, obtain `linkedin_access_token`
- [ ] **10.3.5** Decide: direct API publishing vs. Buffer aggregator — configure accordingly
- [ ] **10.3.6** Write Claude prompt templates for each platform (include brand voice guidelines, tone by platform, hashtag count)
- [ ] **10.3.7** Implement pillar rotation logic (6 pillars over 6 weekdays, rest on Sunday)
- [ ] **10.3.8** Build human review Slack gate: post preview to `#content-review` channel, wait for `:white_check_mark:` reaction before publishing
- [ ] **10.3.9** Create Portal API endpoint (or use existing) to accept `POST /api/blog-posts` for draft insertion
- [ ] **10.3.10** Create Google Sheet `MADM-Content-Calendar` (columns: `date | platform | pillar | hook | content_preview | status | published_url`)
- [ ] **10.3.11** Add token refresh logic for Meta OAuth (60-day expiry)
- [ ] **10.3.12** Test each platform connection individually before enabling full daily schedule
- [ ] **10.3.13** Define fallback: if a platform API fails, log to Slack and continue publishing to others

---

### 10.4 P1-B — Meditation Audio Generation

**File:** `workflows/WF-01B-meditation-audio.json`

#### Purpose

Generates a full guided meditation — script, voice synthesis, and audio file — aligned to the active MADM content pillar, then uploads it to the Mindful Navigator app via Supabase Storage and inserts the metadata row into `audio_library`.

#### Trigger

- **Schedule:** Every Tuesday at 08:00 (weekly meditation)

#### Data Flow

```
[Cron Trigger — Tue 08:00]
        │
        ▼
[Load Pillar Context]        ← WF-00A output (active pillar for the week)
        │
        ▼
[Claude AI — Meditation Script]
        │  Prompt: "Write a guided meditation script (10 minutes,
        │  ~1400 words) for adolescents and young adults on [pillar].
        │  Structure: opening breath (90s) → body scan (2min) →
        │  visualization (4min) → affirmations (2min) → closing (30s).
        │  Tone: calm, warm, non-clinical. Language: Spanish."
        │
        ▼
[ElevenLabs API — Text-to-Speech]
        │  Voice: pre-selected calm female/male Spanish voice
        │  Model: eleven_multilingual_v2
        │  Output: MP3 file (binary)
        │
        ├──▶ [Cloudflare R2 / Supabase Storage — Upload MP3]
        │         Path: `meditations/{pillar_id}/{YYYY-MM-DD}.mp3`
        │
        └──▶ [Supabase — Insert `audio_library` row]
                  Fields: title, description, pillar_id, duration_seconds,
                          file_url, is_premium, created_at, script_text
```

#### n8n Nodes Required

| Node | Purpose |
|---|---|
| `Cron` | Weekly trigger |
| `Code` (JS) | Load WF-00A context, calculate duration |
| `Anthropic` (Claude) | Meditation script generation |
| `HTTP Request` | ElevenLabs Text-to-Speech API |
| `HTTP Request` | Supabase Storage upload (multipart) |
| `Supabase` | Insert row into `audio_library` |
| `Slack` | Notify team when audio is ready for QA |

#### External Services & Credentials

| Service | Purpose | n8n Credential Name |
|---|---|---|
| Anthropic (Claude) | Script generation | `anthropic_api_key` |
| ElevenLabs | Voice synthesis (Spanish) | `elevenlabs_api_key` |
| Supabase | Storage upload + DB insert | `supabase_service_role_key` |
| Slack | QA ready notification | `slack_webhook_url` |

#### Setup Tasks

- [ ] **10.4.1** Create `WF-01B-meditation-audio.json` workflow file
- [ ] **10.4.2** Register ElevenLabs account, select 1-2 Spanish voice IDs, add `elevenlabs_api_key`
- [ ] **10.4.3** Write Claude meditation script prompt template with full structure (opening / body scan / visualization / affirmations / closing) and word count targets per section
- [ ] **10.4.4** Add Supabase service role key to n8n as `supabase_service_role_key`
- [ ] **10.4.5** Confirm `audio_library` table schema in Supabase (columns: `id, title, description, pillar_id, duration_seconds, file_url, is_premium, created_at, script_text`)
- [ ] **10.4.6** Configure Supabase Storage bucket `meditations` with public read policy
- [ ] **10.4.7** Test ElevenLabs HTTP Request node with a short sample script (30 seconds)
- [ ] **10.4.8** Test Supabase Storage multipart upload from n8n binary data
- [ ] **10.4.9** Implement audio duration calculation (character count ÷ average speech rate ≈ 13 chars/sec)
- [ ] **10.4.10** Set `is_premium: true` for all AI-generated meditations (configurable via workflow parameter)
- [ ] **10.4.11** Add Slack notification with audio preview URL to `#content-qa` channel
- [ ] **10.4.12** Enable weekly schedule and log first 4 outputs for quality review

---

### 10.5 P1-C — Short Video Creation Pipeline

**File:** `workflows/WF-01C-short-video.json`

#### Purpose

Produces short-form video content (30-90 seconds) aligned to the active MADM pillar for use in TikTok, Instagram Reels, Facebook Reels, and YouTube Shorts. Also generates longer YouTube explainer videos (3-5 min) monthly.

#### Trigger

- **Schedule:** Every Wednesday at 08:00

#### Video Formats

| Format | Duration | Platform | Frequency |
|---|---|---|---|
| Short Reel / TikTok | 30-60s | TikTok, IG Reels, FB Reels | Weekly |
| YouTube Short | 50-59s | YouTube Shorts | Weekly |
| YouTube Explainer | 3-5 min | YouTube main channel | Monthly |

#### Data Flow

```
[Cron Trigger — Wed 08:00]
        │
        ▼
[Load Pillar Context + Daily Hook]  ← WF-00A + WF-00B outputs
        │
        ▼
[Claude AI — Video Script + Storyboard]
        │  Output: hook (0-3s) + problem (3-10s) + insight (10-40s)
        │           + CTA (40-60s) + visual cues per segment
        │
        ├──▶ [ElevenLabs — Voiceover MP3]    ← Spanish narration
        │
        ├──▶ [Video AI — Visual Generation]
        │         Options (choose one):
        │         • Runway ML (text-to-video clips)
        │         • Pictory AI (script-to-video with stock footage)
        │         • HeyGen (AI avatar presenter)
        │
        ├──▶ [Video Assembly]
        │         • Combine voiceover + video clips
        │         • Add captions (auto-generated from script)
        │         • Add MADM branding overlay + music bed
        │
        ├──▶ [Cloudflare R2 / Supabase Storage]  → Store final video file
        │
        ├──▶ [YouTube Data API v3]   → Upload to YouTube channel
        │         Title, description, tags from WF-00A keywords
        │
        └──▶ [Social Queue (Buffer / direct API)]
                  → TikTok + Instagram Reels + Facebook Reels
```

#### n8n Nodes Required

| Node | Purpose |
|---|---|
| `Cron` | Weekly trigger |
| `Code` (JS) | Load shared context, storyboard structuring |
| `Anthropic` (Claude) | Script + storyboard + metadata (title, description, tags) |
| `HTTP Request` | ElevenLabs voiceover |
| `HTTP Request` | Video AI service (Runway / Pictory / HeyGen) |
| `HTTP Request` | YouTube Data API v3 upload |
| `HTTP Request` | TikTok / Instagram / Facebook publish |
| `Supabase` | Log video metadata |
| `Slack` | QA notification |

#### External Services & Credentials

| Service | Purpose | n8n Credential Name |
|---|---|---|
| Anthropic (Claude) | Script + metadata | `anthropic_api_key` |
| ElevenLabs | Spanish voiceover | `elevenlabs_api_key` |
| Runway ML or Pictory AI | Video generation | `runway_api_key` / `pictory_api_key` |
| YouTube Data API v3 | Video upload | `youtube_oauth_token` |
| TikTok Content Posting API | TikTok publish | `tiktok_access_token` |
| Meta Graph API | IG Reels + FB Reels | `meta_access_token` |
| Supabase | Video metadata log | `supabase_service_role_key` |

#### Setup Tasks

- [ ] **10.5.1** Create `WF-01C-short-video.json` workflow file
- [ ] **10.5.2** Evaluate and select video AI service: test Runway ML, Pictory AI, and HeyGen with a sample MADM script — select best quality/cost ratio
- [ ] **10.5.3** Register selected service and add API key to n8n
- [ ] **10.5.4** Enable YouTube Data API v3 on Google Cloud project, set up OAuth consent screen, obtain `youtube_oauth_token`
- [ ] **10.5.5** Design video script template: define segment timings (hook / problem / insight / CTA) and visual cue format
- [ ] **10.5.6** Create MADM branding overlay assets (logo, lower-third, end card) and store in Cloudflare R2 / Supabase Storage
- [ ] **10.5.7** Decide on caption style (hard-coded vs. auto-caption API) and implement
- [ ] **10.5.8** Write Claude prompts for: (a) short reel script, (b) YouTube explainer script, (c) title/description/tags optimized for YouTube SEO using WF-00A keywords
- [ ] **10.5.9** Test YouTube upload via API including thumbnail auto-generation
- [ ] **10.5.10** Build monthly trigger branch for longer YouTube explainer videos
- [ ] **10.5.11** Add Slack QA gate: post video preview URL to `#content-qa` before publishing
- [ ] **10.5.12** Log all videos in Google Sheet `MADM-Video-Log` (columns: `date | pillar | format | platform | youtube_url | views_7d | status`)

---

### 10.6 P3/P4 — Sales Support Workflow

**File:** `workflows/WF-03A-sales-support.json`

> **Status:** Scope TBD — tasks below represent the initial scoping checklist.

#### Purpose

Automates the lead-to-sale pipeline for MADM Portal courses: capture → nurture → conversion → post-purchase onboarding. Also supports upsell from free resources to paid courses and from Portal to Mindful Navigator premium.

#### Scope Definition Tasks

- [ ] **10.6.1** Map current lead sources: Portal contact form, free resource downloads, blog subscribers, social media link-in-bio
- [ ] **10.6.2** Define lead scoring model: assign points for actions (page view, resource download, course page visit, return visit)
- [ ] **10.6.3** Select email marketing platform (Mailchimp, ActiveCampaign, or Resend) and confirm n8n integration
- [ ] **10.6.4** Design nurture sequence: number of emails, timing, content per stage (awareness → consideration → decision)
- [ ] **10.6.5** Define trigger events from Portal D1 database (`contacts` and `subscribers` tables) — webhook vs. polling
- [ ] **10.6.6** Design post-purchase onboarding sequence (welcome email, course start guide, day 3 / day 7 check-in)
- [ ] **10.6.7** Define upsell trigger: Portal course completion → Mindful Navigator premium offer
- [ ] **10.6.8** Document CRM requirements (fields, tags, segments) — determine if a lightweight CRM (Airtable, HubSpot free) is needed
- [ ] **10.6.9** Create `WF-03A-sales-support.json` workflow file after scope is confirmed

#### Anticipated Data Flow (Draft)

```
[Portal Webhook — New Subscriber / Lead]
        │
        ▼
[Lead Scoring Engine]
        │
        ├── Score ≥ threshold ──▶ [Email Nurture Sequence — Day 1/3/7/14]
        │
        ├── Course Purchased ──▶ [Post-Purchase Onboarding Sequence]
        │
        └── Course Completed ──▶ [Navigator Premium Upsell Email]
```

---

### 10.7 P3/P4 — Discord Channel Support

**File:** `workflows/WF-03B-discord-support.json`

> **Status:** Scope TBD — tasks below represent the initial scoping checklist.

#### Purpose

Automates MADM community management on Discord: scheduled community posts, daily challenge prompts mirroring the Mindful Navigator, moderation alerts, and Q&A support using AI-assisted responses.

#### Scope Definition Tasks

- [ ] **10.7.1** Set up MADM Discord server (or confirm existing server structure: channels, roles, rules)
- [ ] **10.7.2** Create Discord Bot application via Discord Developer Portal, obtain Bot Token
- [ ] **10.7.3** Add `discord_bot_token` credential to n8n
- [ ] **10.7.4** Define Discord channel taxonomy: `#daily-challenge`, `#meditation-of-the-week`, `#ask-a-coach`, `#announcements`, `#general`
- [ ] **10.7.5** Map Mindful Navigator daily challenge → Discord `#daily-challenge` post (sync with WF-01A schedule)
- [ ] **10.7.6** Map weekly meditation (WF-01B output) → Discord `#meditation-of-the-week` post with audio link
- [ ] **10.7.7** Design AI moderation: keyword-based flagging + Claude-powered review of flagged messages
- [ ] **10.7.8** Design `#ask-a-coach` auto-responder: Claude answers common questions using MADM pillar context; escalates to human for edge cases
- [ ] **10.7.9** Define weekly community engagement post schedule and content format
- [ ] **10.7.10** Create `WF-03B-discord-support.json` workflow file after scope is confirmed

---

### 10.8 P3/P4 — Journal Intelligence & Brand Strategy

**File:** `workflows/WF-04A-journal-intelligence.json`

> **Status:** Scope TBD — tasks below represent the initial scoping checklist. **Privacy and anonymization are mandatory before any data is processed.**

#### Purpose

Extracts **anonymized, aggregated** insights from Mindful Navigator journal entries to understand what topics, emotions, and themes resonate most with users. These insights feed back into WF-00A to refine pillar weights and into WF-01A to sharpen content angles.

#### Privacy Requirements (Non-Negotiable)

- [ ] **10.8.1** Define legal basis for processing journal data — confirm with legal counsel / privacy policy update
- [ ] **10.8.2** Implement k-anonymity: no entry is processed unless the aggregate group has ≥ k (e.g., 20) similar entries
- [ ] **10.8.3** Strip all PII before any AI processing: user IDs replaced with cohort IDs, dates generalized to week
- [ ] **10.8.4** Data stays within the Supabase → n8n → output pipeline; no raw text is stored externally
- [ ] **10.8.5** Add user consent mechanism in Mindful Navigator settings: "Allow anonymized journal insights to improve content"

#### Scope Definition Tasks

- [ ] **10.8.6** Confirm Supabase `journal_entries` table structure (columns available for aggregation)
- [ ] **10.8.7** Define aggregation query: cluster entries by sentiment, theme, and pillar keyword co-occurrence
- [ ] **10.8.8** Design Claude prompt for theme extraction from anonymized text clusters
- [ ] **10.8.9** Define output format: weekly insight report → feeds into WF-00A pillar weight adjustment
- [ ] **10.8.10** Define brand strategy output: monthly "Voice of User" report for content team
- [ ] **10.8.11** Create `WF-04A-journal-intelligence.json` workflow file after privacy and scope are confirmed

#### Anticipated Data Flow (Draft)

```
[Cron Trigger — Sun 20:00]
        │
        ▼
[Supabase Query — Anonymized Journal Entries (7-day window)]
        │
        ▼
[Anonymization Layer]    ← Strip PII, apply k-anonymity
        │
        ▼
[Claude AI — Theme & Sentiment Extraction]
        │
        ├──▶ [Update WF-00A Pillar Weights]   ← Boost trending themes
        └──▶ [Generate Weekly Insight Report]  → Slack / Google Sheets
```

---

### 10.9 Shared Infrastructure Setup

These tasks must be completed **before any individual workflow is built.** They establish the credentials, data stores, and conventions that all workflows depend on.

#### n8n Instance

- [ ] **10.9.1** Confirm n8n hosting method (self-hosted Docker vs. n8n Cloud) and document base URL
- [ ] **10.9.2** Enable n8n API and set strong `N8N_API_KEY` for external triggers
- [ ] **10.9.3** Configure timezone to `America/Mexico_City` (or relevant MADM audience timezone)
- [ ] **10.9.4** Enable workflow version history and set retention policy

#### Shared Credentials (add to n8n Credential Store)

| Credential Name | Type | Used By |
|---|---|---|
| `anthropic_api_key` | API Key | All WFs |
| `google_sheets_oauth` | OAuth2 | WF-00A, WF-00B, WF-01A, WF-01C |
| `slack_webhook_url` | Webhook | WF-00A, WF-01A, WF-01B, WF-01C |
| `supabase_service_role_key` | API Key | WF-01B, WF-04A |
| `madm_portal_api_key` | API Key | WF-01A |
| `elevenlabs_api_key` | API Key | WF-01B, WF-01C |

- [ ] **10.9.5** Add all shared credentials listed above to n8n
- [ ] **10.9.6** Create Slack channels: `#content-review`, `#content-qa`, `#n8n-alerts`
- [ ] **10.9.7** Create Google Sheets workbook `MADM-n8n-Data` with sheets: `Pillar-Keywords`, `Daily-Hooks`, `Content-Calendar`, `Video-Log`
- [ ] **10.9.8** Define n8n Static Data key naming convention: `madm_{workflow_id}_{data_type}` (e.g., `madm_wf00a_pillar_context`)
- [ ] **10.9.9** Create a shared `Code` node library (via n8n `$function` or sub-workflows) for: pillar rotation logic, pillar context loader, date formatting
- [ ] **10.9.10** Document all workflow file names and confirm they are committed to `workflows/` directory in this repo
- [ ] **10.9.11** Set up error alerting: global error workflow that posts to `#n8n-alerts` Slack channel on any workflow failure
- [ ] **10.9.12** Schedule first full dry-run: WF-00A → WF-00B → WF-01A (manual trigger, no publishing) and review outputs with team
