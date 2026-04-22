# Kitchen Signal

Kitchen Signal is a production-oriented, mobile-first social recipe platform built with Next.js App Router, Prisma, PostgreSQL, Better Auth, and Supabase Storage.

## Product Highlights

- Browse and search recipes with category/cuisine/time/difficulty filters
- Create and publish rich recipes (ingredients, steps, gallery, equipment, tips, notes)
- Follow creators, like/save recipes, and view following feed
- Internal direct messaging with message requests and anti-spam rate limiting
- Dedicated Cooking Mode with one-step focus, ingredient checklist, timers, scaling, and resume
- Pinterest sharing support (share button + tall share card route + metadata)
- SEO-ready recipe pages with canonical metadata, JSON-LD, sitemap, robots
- Admin moderation area for reports, recipes, and users

## Tech Stack

- Next.js 15+ (App Router) + TypeScript
- Tailwind CSS + shadcn-style accessible UI primitives
- Framer Motion
- Prisma ORM + PostgreSQL
- Better Auth (email/password + Google OAuth)
- Supabase Storage
- PostHog integration-ready analytics hooks
- Vitest + Playwright

## Project Structure

- `app/` routes, layouts, API handlers, SEO files
- `components/` shared UI, forms, layout/navigation, recipe/profile components
- `features/` domain server actions and feature-specific logic
- `lib/` core utilities (auth, db, env, storage, seo, rate limiting)
- `server/` repositories and service orchestration
- `prisma/` schema + seed script
- `tests/` unit, integration, e2e
- `styles/` global CSS tokens and base styles

## Setup

1. Install tooling

- Node.js 22+
- pnpm 9+ (recommended) or npm
- PostgreSQL 15+

2. Configure environment

```bash
cp .env.example .env
```

3. Install dependencies

```bash
pnpm install
```

4. Generate Prisma client + migrate

```bash
pnpm db:generate
pnpm db:migrate
```

5. Seed demo data

```bash
pnpm db:seed
```

6. Start development

```bash
pnpm dev
```

Open `http://localhost:3000`.

## Demo Credentials (after seeding)

- Email: `ava@example.com`
- Password: `Password123!`

## Core Routes

Public:

- `/`
- `/explore`
- `/search`
- `/category/[slug]`
- `/cuisine/[slug]`
- `/r/[slug]`
- `/profile/[username]`
- `/cook/[slug]`

Authenticated:

- `/dashboard`
- `/my-recipes`
- `/saved`
- `/feed`
- `/notifications`
- `/messages`
- `/messages/[threadId]`
- `/recipes/new`
- `/recipes/[id]/edit`
- `/settings/account`
- `/settings/profile`

Admin:

- `/admin`
- `/admin/reports`
- `/admin/recipes`
- `/admin/users`

## API Endpoints

- `GET /api/search`
- `POST /api/uploads/sign`
- `GET /api/recipes/[slug]/share-card`
- `POST /api/messages/send`
- `GET|POST /api/auth/[...all]`

## Testing

```bash
pnpm test
pnpm test:e2e
```

E2E tests are gated by `E2E_EMAIL`, `E2E_PASSWORD`, and `E2E_SECONDARY_PROFILE`.

## Docker (Optional)

```bash
docker compose up --build
```

## Deployment Notes

- Deploy app to Vercel
- Use Supabase Postgres + Storage in production
- Set all auth/storage/env variables in Vercel project settings
- Ensure `BETTER_AUTH_URL` and `NEXT_PUBLIC_APP_URL` match the deployed domain

## Accessibility and UX Notes

- Semantic HTML and keyboard-reachable controls in primary flows
- High-contrast palette and explicit focus ring styling
- Mobile-first layouts with sticky action bars in recipe editor/detail/cooking mode
- Reduced-motion support can be expanded in component-level motion primitives
