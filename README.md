# Harsh Singh Rawat — Developer Portfolio

An interactive portfolio with a 3D hero, a **self-trained agentic AI assistant (ARIA)** that runs on a local neural network with zero API keys, live GitHub data, and a full SEO / accessibility / theming pass.

## Features

- **Interactive 3D hero** — Three.js / React Three Fiber scene that follows the site theme (dark / light)
- **ARIA — agentic AI assistant** — intent classification via a self-trained MLP (1501→48→24→19) + nearest-centroid ensemble, ~74k parameters, trained on ~775 samples (83% validation accuracy); runs fully in-process, no external LLM API. Answers questions about skills / projects / education, drafts contact messages, and persists them to the database
- **Live GitHub section** — contribution heatmap, top repositories and commit counts fetched from the public GitHub API (no key) with server-side caching
- **Resume download** — real PDF served from `/harsh-singh-rawat-resume.pdf` (Navbar + Hero buttons)
- **Experience & Certifications** timelines
- **Dark / light theme** toggle (next-themes), reduced-motion support (`MotionConfig reducedMotion="user"`), skip-to-content link, aria-labelled controls
- **Ctrl+K / Cmd+K command palette** — navigate sections, toggle theme, open links
- **Contact form** — zod-validated API route, persisted to SQLite via Prisma, rate-limited
- **SEO** — Open Graph (1200×630) + Twitter card images, sitemap.xml, robots.txt, canonical URL, JSON-LD Person schema, favicon set

## Tech stack

Next.js 16 (App Router) · TypeScript · Tailwind CSS 4 · shadcn/ui · Framer Motion · Three.js · Prisma (SQLite) · Zod

## Getting started

Prerequisites: **Node.js 18+** (or Bun) and npm.

```bash
# 1. Install dependencies
npm install

# 2. Generate the Prisma client and create the SQLite database
npx prisma generate
npx prisma db push

# 3. Start the dev server
npm run dev
```

Open http://localhost:3000.

The database lives at `db/custom.db` (configured in `.env` as `DATABASE_URL=file:../db/custom.db`, resolved relative to `prisma/schema.prisma`).

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Dev server on port 3000 |
| `npm run build` | Production build (standalone output) |
| `npm run lint` | ESLint |
| `npx tsc --noEmit` | Type-check |
| `npm run db:push` | Sync Prisma schema with the database |
| `npx tsx scripts/eval-agent.ts` | Offline evaluation of the ARIA intent model |
| `npx tsx scripts/train-agent-model.ts` | Re-train the intent model (writes `src/lib/agent/model-weights.json`) |
| `python3 scripts/generate-resume.py` | Regenerate `public/harsh-singh-rawat-resume.pdf` |
| `python3 scripts/generate-brand-assets.py` | Regenerate favicon / OG / Twitter images |

## Customizing content

Everything on the site (and in ARIA's answers) comes from **one file**: `src/lib/portfolio-data.ts`.

> **Before publishing, replace the sample entries** — they are clearly marked in the file:
> - `profile.socials` — GitHub / LinkedIn URLs
> - `profile.email` — contact email
> - `experience`, `certifications` — realistic sample entries showing the intended shape
> - `profile.socials.github` — a real GitHub URL: the live GitHub section derives the username from it and hides itself gracefully if the account is unreachable or rate-limited

## Deploying

Set `NEXT_PUBLIC_SITE_URL` (e.g. `https://your-domain.com`) so the canonical URL, OG tags, sitemap and robots.txt point at the real domain.

## Project structure

```
src/
  app/                 # layout (SEO + JSON-LD), page, API routes, icons, sitemap, robots
  components/
    portfolio/         # Hero, Hero3D, About, Skills, Education, Experience, Projects,
                       # GitHubLive, Contact, Navbar, Footer, AgentChat,
                       # CommandPalette, ThemeToggle, Providers
    ui/                # shadcn/ui primitives
  lib/
    portfolio-data.ts  # ← single source of truth for all content
    agent/             # local inference engine, NLP pipeline, model weights, training data
  hooks/
scripts/               # model training / eval / asset generation
prisma/schema.prisma   # ContactMessage model
db/                    # SQLite database files
```
