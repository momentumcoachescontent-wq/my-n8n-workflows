# MADM Master Reference — Consolidated Ecosystem Document

> **Maintained by:** Momentum Coaches
> **Last updated:** 2026-02-17
> **Purpose:** Unified reference for the Mas Allá del Miedo (MADM) ecosystem, covering both the educational portal and the mindfulness application, to guide content generation and cross-platform strategy.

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
   - [5.4 n8n Automation Opportunities](#54-n8n-automation-opportunities)
6. [Repositories & Development Setup](#6-repositories--development-setup)
   - [6.1 MADM Portal Setup](#61-madm-portal-setup)
   - [6.2 Mindful Navigator Setup](#62-mindful-navigator-setup)
7. [Infrastructure & Deployment](#7-infrastructure--deployment)
8. [Security & Credentials Reference](#8-security--credentials-reference)
9. [Roadmap & Open Items](#9-roadmap--open-items)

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

### 5.4 n8n Automation Opportunities

Based on both platforms' capabilities, the following n8n workflows are highest-priority:

| Priority | Workflow | Source | Target |
|---|---|---|---|
| P1 | **Weekly blog post generation** | AI + MADM pillars | Portal D1 `blog_posts` table via API |
| P1 | **Daily challenge generation** | AI + active pillar | Navigator Supabase `daily_challenges` |
| P1 | **Daily journal prompt generation** | AI + active pillar | Navigator Supabase `journal_prompts` |
| P2 | **Meditation script pipeline** | AI + audio template | Navigator Supabase `audio_library` |
| P2 | **Lead nurture email sequence** | Portal subscriber events | Email platform |
| P2 | **Course lesson drafts** | AI + curriculum outline | Content review queue |
| P3 | **Social media repurposing** | Blog posts | Review queue → social platforms |
| P3 | **Push notification scheduling** | Daily challenges | Navigator push service |
| P3 | **Community post generation** | Weekly themes | Navigator community feed |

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

### Content Generation (n8n Workflows)

- [ ] P1: Weekly blog post generation workflow
- [ ] P1: Daily challenge + journal prompt automation
- [ ] P2: Meditation script pipeline
- [ ] P2: Lead nurture email sequences
- [ ] P3: Social media repurposing pipeline
- [ ] P3: Course lesson draft generation

### Analytics & Metrics

- [ ] Unified analytics dashboard across both platforms
- [ ] Funnel tracking: Portal visitor → course buyer → Navigator user
- [ ] Content performance metrics feeding back into generation prompts

---

*This document is the single source of truth for the MADM ecosystem. Update it whenever significant changes are made to either platform or the content strategy evolves.*
