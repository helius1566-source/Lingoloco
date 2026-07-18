<div align="center">
  <h1>⚡ LingoLoco</h1>
  <p><strong>AI-powered language learning — with live typing duels, roleplay, flashcards, and leaderboards.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js" alt="Next.js 16">
    <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
    <img src="https://img.shields.io/badge/Groq-10a37f?style=flat-square&logo=groq&logoColor=white" alt="Groq">
    <img src="https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
    <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License">
  </p>

  <br>

  <p>
    <a href="#features">Features</a> •
    <a href="#demo">Demo</a> •
    <a href="#tech-stack">Tech Stack</a> •
    <a href="#quick-start">Quick Start</a> •
    <a href="#contributing">Contributing</a> •
    <a href="https://github.com/helius1566-source/Lingoloco/issues">Issues</a>
  </p>

  <br>
</div>

---

## 🎯 What is LingoLoco?

LingoLoco turns language practice into a **competitive, AI-powered game**. Instead of boring drills, you:

- ⚔️ **Duel friends in real-time** — who can translate faster?
- 🎭 **Roleplay real-world scenarios** — order coffee in Paris, check into a Tokyo hotel
- 🧠 **Get AI-generated flashcards & exercises** — tailored to your level, every session
- 🏆 **Climb the leaderboard** — earn ELO, rank up through leagues, compete globally

Built by a solo developer, now open-source for the community.

---

## ✨ Features

<div align="center">

| Feature | What it does |
|---------|-------------|
| ⚔️ **1v1 Real-Time Duels** | Type translations head-to-head. First to 3 wins. ELO rating + league progression (Bronze → Diamond). |
| 🤖 **AI Tutor Chat** | Practice conversations with Groq-powered AI that corrects your grammar and vocabulary. |
| 🎭 **Roleplay Scenarios** | 20+ real-life situations — airport, restaurant, job interview, pharmacy, and more. |
| 🃏 **Flashcards** | AI-generated decks with swipe gestures, flip animation, and text-to-speech. |
| 🏅 **Leaderboards** | Global top 100 + friends leaderboard. Weekly XP resets keep it fresh. |
| 🛡️ **Group Challenges** | Join squads, compete together toward weekly word goals. |
| 📝 **Practice Exercises** | Multiple choice, fill-in-blank, matching, reorder-sentence, translation. |

</div>

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|-------|-----------|
| **Framework** | [Next.js 16](https://nextjs.org) (App Router) |
| **Language** | [TypeScript](https://typescriptlang.org) (strict mode) |
| **Auth & Database** | [Supabase](https://supabase.com) — PostgreSQL, RLS, Realtime |
| **AI Inference** | [Groq](https://groq.com) — LLaMA 3.3 70B |
| **Styling** | Tailwind CSS v4 + CSS Modules |
| **Animations** | [Framer Motion](https://framer.com/motion) |
| **Testing** | [Vitest](https://vitest.dev) |

</div>

---

## 🚀 Quick Start

### Prerequisites

- Node.js 20+
- npm
- A Supabase project ([free tier](https://supabase.com))
- A Groq API key ([free tier](https://console.groq.com))

### Setup

```bash
# 1. Clone
git clone https://github.com/helius1566-source/Lingoloco.git
cd Lingoloco

# 2. Install
npm install

# 3. Environment variables
cp .env.example .env.local
# Edit .env.local with your Supabase + Groq credentials

# 4. Database migrations
#    Open Supabase Dashboard → SQL Editor → run each file in
#    lib/db/migrations/ in order (001 → 002 → ... → 012)

# 5. Start developing
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and start learning.

---

## 📁 Project Structure

```
app/                  # App Router — pages & API routes
├── api/              # Backend endpoints (compete, duel, practice, chat...)
├── compete/          # Duel arena, matchmaking, challenges
├── roleplay/         # Roleplay scenarios & results
├── flashcards/       # Swipeable flashcard deck
├── learn/            # Dashboard, practice, onboarding
└── dashboard/        # User progress hub
components/           # Reusable React components (Sidebar, TopNav, AuthProvider)
lib/                  # Utilities, helpers, shared logic
├── db/migrations/    # 12 SQL migrations (run in numeric order)
├── supabase/         # Server + browser Supabase client factories
└── elo.ts            # ELO calculation logic
public/               # Static assets
supabase/             # Edge Functions (weekly-reset)
```

---

## 📜 Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm test` | Run Vitest (ELO, rate limit, progress tests) |

---

## 🤝 Contributing

This project is open-source and looking for contributors! Here's how to help:

- 🐛 **Report bugs** — open a [GitHub Issue](https://github.com/helius1566-source/Lingoloco/issues/new)
- 💡 **Suggest features** — check the [existing feature requests](https://github.com/helius1566-source/Lingoloco/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement) or create a new one
- 🔧 **Submit PRs** — see [CONTRIBUTING.md](CONTRIBUTING.md) for setup and guidelines
- ⭐ **Star the repo** — it helps others discover the project

### Good First Issues

Looking for a place to start? Check out issues tagged [`good first issue`](https://github.com/helius1566-source/Lingoloco/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

---

## 📄 License

[MIT](LICENSE) © 2026 [Bexley RamsBottom](https://github.com/helius1566-source)

---

<div align="center">
  <sub>Built with ☕, 🎧, and a lot of ⌨️</sub>
</div>
