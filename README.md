# LingoLoco

An AI-powered language-learning app with real-time typing duels, roleplay scenarios, flashcards, and leaderboards.

Built with [Next.js 16](https://nextjs.org), [Supabase](https://supabase.com) (auth + database + storage), and [Groq](https://groq.com) (AI inference).

## Features

- **1v1 Real-Time Duels** — Type translations faster than your opponent in live head-to-head matches with ELO rating and league progression
- **AI Tutor Chat** — Practice conversations with a language tutor powered by Groq AI
- **Roleplay Scenarios** — Simulate real-world situations (ordering food, checking into a hotel, etc.)
- **Flashcards** — AI-generated vocabulary decks with swipe-to-review and text-to-speech
- **Leaderboards** — Global and friends leaderboards with weekly XP tracking
- **Group Challenges** — Join squads and compete together toward weekly goals
- **Practice Exercises** — Multiple choice, fill-in-the-blank, matching, and translation exercises

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript (strict mode) |
| Auth & DB | Supabase (Postgres + RLS + Realtime) |
| AI | Groq (LLaMA 3.3 70B) |
| Styling | Tailwind CSS v4 + CSS Modules |
| Animations | Framer Motion |
| Testing | Vitest |

## Prerequisites

- Node.js 20+
- npm
- A Supabase project ([free tier works](https://supabase.com))
- A Groq API key ([free tier available](https://console.groq.com))

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/helius1566-source/Lingoloco.git
cd Lingoloco

# 2. Install dependencies
npm install

# 3. Copy and fill in environment variables
cp .env.example .env.local
# Edit .env.local with your Supabase and Groq credentials

# 4. Run database migrations
#    Open your Supabase project's SQL Editor and run each file in
#    lib/db/migrations/ in numeric order (001 through 012).

# 5. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## Project Structure

```
app/               # App Router pages and API routes
  api/             # Backend API handlers
  compete/         # Duel, matchmaking, challenges pages
  roleplay/        # Roleplay and result pages
  flashcards/      # Flashcard review pages
components/        # Shared React components
lib/               # Utilities, helpers, shared logic
  db/migrations/   # SQL migrations (run in order 001–012)
  supabase/        # Supabase client factories
public/            # Static assets
supabase/          # Supabase Edge Functions
```

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm test` | Run Vitest tests |

## License

MIT
