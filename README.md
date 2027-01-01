# Side Project Evaluator

An AI-powered evaluation system that analyzes your side project across six dimensions and estimates its dollar value based on real-world acquisition comparables.

Submit a text description or a GitHub repository URL, and six specialized AI evaluators run in parallel to produce a scored report with strengths, improvements, a valuation tier, and matching real-world project comparisons.

https://eval-side.vercel.app/

---

## Features

- **6 specialized AI evaluators** running in parallel (Tech, Market, UX, Feasibility, Growth, Risk)
- **Balanced scoring weights** — Tech 20 / Market 20 / UX 15 / Feasibility 15 / Growth 15 / Risk 15, reflecting what buyers and hiring managers value without letting one dimension dominate
- **Dollar valuation** — maps your total score to a 7-tier value range, interpolated from comparable transactions
- **Real-world comparable matching** — searches 84 curated comparables (e.g., Wordle, Plausible, Buttondown, Cal.com) and returns the 3 closest outcomes
- **Leaderboard** — compare your project against all previously evaluated projects
- **GitHub repo analysis** — when a GitHub URL is provided, the system reads the repo structure, README, languages, CI/CD setup, commit history, and open issues to enrich the evaluation
- **Confidence rating** — high/medium/low confidence based on how much information was available
- **Cross-category consistency checks** — prevents inflated scores in one area when a dependent area is critically weak

---

## Scoring System

Each evaluator scores its category out of its maximum weight. Technical Quality and Market Fit carry the largest share (20 points each); UX, Feasibility, Growth Potential, and Risk Assessment carry 15 each.

| Category | Max Points | Rationale |
|---|---|---|
| Technical Quality | 20 | Code quality, architecture, and documentation — necessary but not sufficient; buyers can hire engineers |
| Market Fit | 20 | Problem definition, differentiation, traction, and market timing — the core drivers of acquisition value |
| User Experience | 15 | Flow, design system, accessibility, and polish signal whether users will adopt and retain |
| Feasibility | 15 | Realistic scope, maintainability, and deployment readiness reduce execution risk |
| Growth Potential | 15 | Revenue model, distribution, community, and retention determine long-term upside |
| Risk Assessment | 15 | Technical, legal, and competitive risk (higher score = lower risk); high-risk projects are discounted heavily at acquisition |
| **Total** | **100** | |

### Why the weights are 20 / 20 / 15 / 15 / 15 / 15

In real acquisition and hiring markets, no single dimension decides value. A CRUD app with a beautiful UI and no user demand sells for almost nothing — but so does a strong market thesis with no working product, and buyers discount dependency, legal, and competitive risk heavily. The rubric therefore gives Technical Quality and Market Fit the largest share (20 each) and keeps the other four at 15 each, so a project has to be strong across the board to score high.

### Verdicts

| Score Range | Verdict |
|---|---|
| 75 – 100 | PASS |
| 55 – 74 | CONDITIONAL PASS |
| 35 – 54 | NEEDS WORK |
| 0 – 34 | FAIL |

> **Floor rule**: If any single category scores below 25% of its maximum, the verdict cannot be PASS regardless of the total score (a PASS is downgraded to CONDITIONAL PASS).

### Cross-category consistency checks

Applied after the six categories are scored and before the total is computed:

- Tech < 30% and Feasibility > 70% → Feasibility is capped at 50% of its maximum
- Market < 30% and Growth > 70% → Growth is capped at 50% of its maximum
- Risk < 30% and the other five average > 70% → 10% of the maximum is deducted from the highest-scoring category

### Grades per category

Each category receives a letter grade: A (≥90%), B (≥75%), C (≥60%), D (≥40%), F (<40%). Grades are recomputed after any consistency adjustment.

---

## Valuation Tiers

Dollar value is interpolated linearly within the matched tier based on the exact score: `value = round(valueMin + t × (valueMax − valueMin))`, where `t = (score − scoreMin) / (scoreMax − scoreMin)`.

| Tier | Score Range | Value Range | Description |
|---|---|---|---|
| Learning Project | 0 – 15 | $0 | Personal learning exercise with no market value yet |
| Portfolio Piece | 16 – 30 | $0 – $2,000 | Demonstrates skills, may boost hiring prospects by $2–5K salary |
| Side Hustle | 31 – 45 | $2,000 – $10,000 | Small Flippa-tier asset, potential micro-revenue stream |
| Early Product | 46 – 60 | $10,000 – $50,000 | Real users, early revenue signals, Acquire.com lower tier |
| Growth Stage | 61 – 75 | $50,000 – $150,000 | Proven traction, recurring revenue, Acquire.com mid-tier |
| Acquisition Target | 76 – 90 | $150,000 – $500,000 | Strong product-market fit, scalable revenue, acqui-hire potential |
| Breakout / Exit-Ready | 91 – 100 | $500,000 – $2,000,000 | Exceptional traction, strategic value, venture-scale potential |

The dollar figure is an estimate derived from the score — not an appraisal or an offer.

---

## Comparable Projects Database

The system matches your project against 84 curated comparables — named real products in the upper bands and common project archetypes in the lower bands — each tagged with a score band, deal type, tags, and tech stack:

| Score band | Cases | Examples |
|---|---|---|
| 90 – 100 | 10 | Wordle ($1–5M to NYT), I Done This (~$1M on Acquire.com), Mailbox (~$100M to Dropbox), Superhuman |
| 75 – 89 | 12 | Plausible Analytics ($1M+ ARR), Buttondown ($500K+/yr), Carrd ($1M+ ARR), Nomad List |
| 55 – 74 | 14 | Typebot, Cal.com (early), Dub.co (early), Excalidraw |
| 36 – 54 | 14 | Umami Analytics, Flippa Average SaaS ($10–40K), PocketBase, Documenso |
| 26 – 35 | 12 | RealWorld (gothinkster), Hacker News Clone, URL Shortener (Full-Stack) |
| 11 – 25 | 12 | Personal Blog (Gatsby/Next), Hackathon MVP, Portfolio Website (Personal) |
| 0 – 10 | 10 | TODO MVC Clone, Tutorial Follow-Along, Calculator App |

**How matching works:** candidates are the cases whose score band falls within ±15 points of your total score. They are ranked by `0.3 × score proximity + 0.3 × tag overlap + 0.2 × deal-type match + 0.2 × tech-stack overlap`, and the top 3 are shown. Tag-based matching means, for example, a B2B SaaS project surfaces B2B comparables before generic ones.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Database | Neon PostgreSQL (serverless) |
| ORM | Prisma |
| AI — primary | Google Gemini (via `@ai-sdk/google`) |
| AI — fallback | OpenRouter (via `@ai-sdk/openai-compatible`) |
| AI SDK | Vercel AI SDK v6 |

---

## Getting Started

### Prerequisites

- Node.js 18+
- A [Neon](https://neon.tech) PostgreSQL database (free tier works)
- A [Google AI Studio](https://aistudio.google.com) API key for Gemini
- (Optional) An [OpenRouter](https://openrouter.ai) API key as fallback

### Installation

```bash
git clone https://github.com/MunhyeongKIm/eval-side.git
cd eval-side
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
# Neon PostgreSQL connection string
DATABASE_URL="postgresql://user:password@host/dbname?sslmode=require"

# Google Gemini (primary AI)
GOOGLE_GENERATIVE_AI_API_KEY="your-gemini-api-key"

# OpenRouter (fallback AI — optional but recommended)
OPENROUTER_API_KEY="your-openrouter-api-key"
```

### Database Setup

```bash
npx prisma migrate dev
npx prisma generate
```

To seed the database with initial data (optional):

```bash
npx prisma db seed
```

### Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Production Build

```bash
npm run build
npm start
```

---

## Project Structure

```
eval-side/
├── src/
│   ├── app/
│   │   ├── page.tsx              # Home — project submission form
│   │   ├── projects/[id]/        # Individual evaluation report page
│   │   ├── leaderboard/          # Ranked list of all evaluations
│   │   └── api/                  # API routes (evaluation endpoint)
│   ├── components/
│   │   ├── Header.tsx
│   │   └── ProjectCard.tsx
│   └── lib/
│       ├── types.ts              # Shared TypeScript interfaces
│       ├── evaluator.ts          # Main orchestrator — runs all 6 evaluators in parallel
│       ├── ai-client.ts          # Gemini + OpenRouter AI client with fallback logic
│       ├── ai-prompts.ts         # System prompts for each evaluator
│       ├── valuation.ts          # Tier definitions and dollar value calculation
│       ├── comparables.ts        # Real-world comparable project database
│       └── evaluators/
│           ├── tech-evaluator.ts
│           ├── market-evaluator.ts
│           ├── ux-evaluator.ts
│           ├── feasibility-evaluator.ts
│           ├── growth-evaluator.ts
│           └── risk-evaluator.ts
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
└── package.json
```

---

## How It Works

```
User Input
  │
  ├── Text concept description
  └── GitHub repository URL
         │
         ▼
  [GitHub Analysis] (if URL provided)
  Reads: repo structure, README, languages, CI/CD,
         commit frequency, stars, forks, open issues
         │
         ▼
  [6 Parallel AI Evaluations]
  ┌──────────────┬────────────────┬─────────────┐
  │ Tech (20pts) │ Market (20pts) │  UX (15pts) │
  └──────────────┴────────────────┴─────────────┘
  ┌──────────────────┬──────────────┬────────────┐
  │ Feasibility(15pt)│ Growth(15pt) │ Risk(15pt) │
  └──────────────────┴──────────────┴────────────┘
         │
         ▼
  [Cross-category Consistency Check]
  Prevents inflated scores in dependent categories
         │
         ▼
  [Score Aggregation + Verdict]
  Total 0–100, PASS / CONDITIONAL PASS / NEEDS WORK / FAIL
         │
         ▼
  [Dollar Valuation]
  Maps score to a tier + interpolated dollar value
         │
         ▼
  [Comparable Matching]
  Finds the 3 most similar real-world project outcomes
         │
         ▼
  [AI Summary Generation]
  Synthesizes findings into a human-readable narrative
         │
         ▼
  Evaluation Report saved to PostgreSQL
  Displayed on report page + leaderboard
```

### Evaluation Confidence

| Input Type | AI Success | Confidence |
|---|---|---|
| Text concept | Any | Low |
| GitHub URL | Partial AI responses | Medium |
| GitHub URL | All 6 AI calls succeed | High |

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## License

MIT — see [LICENSE](LICENSE). (`package.json` sets `private: true` only to prevent an accidental npm publish; the source is MIT-licensed.)

---

*Running evaluations inside your own Claude Code session? The same rubric is packaged as a drop-in skill: [EvalSide Skill](https://payhip.com/b/Hpmr0).*
