# Contributing to LingoLoco

Thanks for your interest in contributing! This guide will help you get started.

## Reporting Bugs

Open a [GitHub Issue](https://github.com/helius1566-source/Lingoloco/issues/new) with:
- A clear title and description
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable

## Setting Up the Development Environment

### 1. Prerequisites

- Node.js 20+
- npm
- A [Supabase](https://supabase.com) project (free tier)
- A [Groq](https://console.groq.com) API key (free tier)

### 2. Clone and Install

```bash
git clone https://github.com/helius1566-source/Lingoloco.git
cd Lingoloco
npm install
```

### 3. Environment Variables

```bash
cp .env.example .env.local
```

Fill in the values:

| Variable | Where to get it |
|----------|----------------|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase dashboard → Project Settings → API |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase dashboard → Project Settings → API (anon/public key) |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase dashboard → Project Settings → API (service_role key — keep secret) |
| `GROQ_API_KEY` | [console.groq.com](https://console.groq.com) → API Keys |

### 4. Database Migrations

There are 12 migration files in `lib/db/migrations/` numbered `001_supabase_schema.sql` through `012_roleplay_sessions.sql`.

**Option A — Supabase SQL Editor (recommended for first-time setup):**
1. Go to your Supabase dashboard → SQL Editor
2. Open each `.sql` file from `lib/db/migrations/`
3. Run them **in numeric order** (001 → 002 → ... → 012)

**Option B — Supabase CLI:**
```bash
# Move migrations to the standard location first
mkdir -p supabase/migrations
cp lib/db/migrations/*.sql supabase/migrations/

# Link your project and push
npx supabase link --project-ref your-project-ref
npx supabase db push
```

> The `weekly-reset` Edge Function in `supabase/functions/` requires a separate deployment via `npx supabase functions deploy weekly-reset`.

### 5. Start Developing

```bash
npm run dev
```

The app runs at [http://localhost:3000](http://localhost:3000).

## Code Conventions

- **TypeScript strict mode** is enabled — avoid `any` types where possible
- Use **named exports** for components and utilities
- API routes go in `app/api/<feature>/route.ts`
- Shared logic goes in `lib/`
- Database queries use the Supabase client factories in `lib/supabase/`
- Use the **admin client** (`createSupabaseAdminClient`) for server-to-server cross-user reads
- Use the **server client** (`createSupabaseServerClient`) for user-scoped requests

## Pull Request Process

1. Fork the repo and create a branch from `main`
2. Make your changes
3. Run `npm run lint` and `npm test` to verify
4. Write a clear PR description explaining what and why
5. Link any related issues

## Running Tests

```bash
npm test          # Run all tests
npm run test:watch  # Watch mode
```

Current tests cover: ELO calculation (`lib/elo.test.ts`), rate limiting (`lib/rateLimit.test.ts`), and progress tracking (`lib/progress.test.ts`).
