# GrowthHack: AI agent dashboard for open-source growth

![Rust and Axum](https://img.shields.io/badge/backend-Rust%20%2B%20Axum-orange)
![React 19 and Vite+](https://img.shields.io/badge/frontend-React%2019%20%2B%20Vite%2B-646CFF)

**GrowthHack is a local dashboard for growing an open-source project with AI agents.** It drafts articles, tracks directory listings and trends, and runs local **Antigravity (`agy`)** agents with live output. The backend is **Rust (`axum`)**, the frontend **React on Vite+ (`vp`)**.

[Architecture](#architecture-overview) · [Growth issues](#the-10-direct-action-growth-issues) · [Getting started](#getting-started) · [License](#license)

It is built to help grow [Ivy-Tendril](https://github.com/Ivy-Interactive/Ivy-Tendril) from ~175 to 100,000 GitHub stars through developer adoption, technical articles, directory listings and timely posts on developer trends.

---

## Architecture Overview

```
SpaceCorps/GrowthHack/
├── backend/                    # Rust backend (Axum + Tokio)
│   ├── src/
│   │   ├── main.rs             # Axum server entry point (Port 4200)
│   │   ├── config.rs           # Autodetects local agy.exe & environment
│   │   ├── db/mod.rs           # Data persistence (Issues, Articles, Trends, Listings)
│   │   ├── agent/              # Local Antigravity CLI runner & SSE stream broadcaster
│   │   └── api/                # REST API endpoints
│   └── Cargo.toml
├── frontend/                   # Dashboard frontend (Vite+ / vp, React 19, Tailwind)
│   ├── src/
│   │   ├── views/              # IssuesHub, ArticleEngine, TrendRadar, ListingBlitz, AgentConsole
│   │   ├── components/         # Navigation, LiveTerminal, ArticleModal
│   │   └── main.tsx
│   ├── vite.config.ts
│   └── package.json
└── README.md
```

---

## The 10 Direct-Action Growth Issues

1. **[ISSUE-01] Daily 10x Feature Article Engine (10 articles/day)**: Rotates through core Tendril capabilities (Worktrees, Multi-Agent, Issue-to-PR, Verification Gates, Voice, Tunneling) across 6 content archetypes with mandatory 3+ external authority citations and Tendril backlinks.
2. **[ISSUE-02] Ecosystem Listing & Awesome-Repo Blitz (50+ targets)**: Automated submission tracking and PR blurb generator for `awesome-ai-agents`, `awesome-devtools`, `AlternativeTo`, `OpenAlternative`, `DevHunt`, and software factory catalogs.
3. **[ISSUE-03] VS Code & Cursor Companion Extension**: Bridges developers directly from their active editor into Tendril background agent worktrees.
4. **[ISSUE-04] Package Manager & One-Line Install Blitz**: Homebrew, winget, scoop, and `npx @ivy-interactive/tendril` for <60s onboarding.
5. **[ISSUE-05] "Built with Tendril" Pull Request Badge Flywheel**: GitHub Action and PR templates embedding verification badges and viral backlinks on every PR generated. Includes fork-safe error handling for open-source repositories where `GITHUB_TOKEN` is read-only on fork pull requests, supporting both single-workflow graceful fallback (suppressing 403 errors with actionable warning notices) and a companion `workflow_run` pattern (`tendril-comment.yml`) that securely posts verification comments on external fork PRs with write permissions. Features automated companion workflow validation and dry-run simulation in CI (`tendril-verify.yml`) along with on-demand manual testing via `workflow_dispatch`.
6. **[ISSUE-06] Real-Time Social Radar & Technical Discussion Monitor**: Scans Hacker News, Reddit (`r/LocalLLaMA`, `r/programming`), and X for agent complaints and auto-drafts helpful technical solutions.
7. **[ISSUE-07] Public Daily "State of Coding Agents" Benchmark Matrix**: Automated daily benchmarks of Claude Code vs Codex vs Gemini vs OpenCode in Tendril worktrees (the #1 backlink magnet for tech newsletters).
8. **[ISSUE-08] Ready-to-Run Workflow Pack & Recipe Hub**: 1-click community recipes (`bugfixer`, `dependency-upgrader`, `test-generator`).
9. **[ISSUE-09] Daily Tech Radar & Trend Synthesizer (GitHub, Reddit, LinkedIn Trending → Website Posts)**: Autonomous scout that finds hot developer trends and synthesizes them into high-authority website posts with customizable Tendril tie-ins (Direct, Subtle, or Pure Tech Commentary).
10. **[ISSUE-10] Feature Video Demos & LinkedIn/Social Blitz (SpaceCorps/web-demo-generator)**: Generates 15-45 second animated UI video demos using `SpaceCorps/web-demo-generator` (Playwright headless browser + Claude + H.264 video recorder), paired with high-converting LinkedIn post scripts and video storyboards.

---

## Getting Started

### Prerequisites
- **Rust & Cargo** (1.95+)
- **Node.js** (v24+) & **Vite+** (`vp` CLI)
- **Antigravity CLI** (`agy`) installed at `C:\Users\<user>\AppData\Local\agy\bin\agy.exe` (or in `PATH`)

### Running the App

#### 1. Start the Rust Backend
```bash
cd backend
cargo run
```
Backend will start on `http://127.0.0.1:4200` with real-time SSE streaming.

#### 2. Start the Vite+ Frontend
```bash
cd frontend
vp dev
```
Open `http://localhost:5173` to access the interactive Cockpit.

Or run production mode where the Rust backend serves the compiled frontend assets directly from `frontend/dist`.

### Export Path Configuration

The Article Engine's "Export to Ivy Web" pipeline writes Markdoc posts and hero images into a local checkout of `ivy-web`. The backend resolves these two directories in the following order, so no developer-specific path is ever hardcoded:

1. **Request payload** — an explicit `target_dir`/`target_images_dir` passed on a single export call.
2. **Saved default** — an override persisted via `POST /api/settings/export-paths` (surfaced in the Cockpit's Export tab as "Save as Default").
3. **`IVY_WEB_CONTENT_PATH` / `IVY_WEB_IMAGES_PATH` environment variables** — set these to pin the paths for your machine without touching the UI. A blank value is treated as unset and falls through to auto-detection.
4. **Auto-detected fallback** — the backend probes common relative locations (e.g. `../ivy-web/apps/web-new/content/posts`, `~/git/ivy-web/apps/web-new/content/posts`) and finally falls back to `./content/posts` / `./public/site/images`.

`GET /api/settings/export-paths` returns the currently resolved paths along with which of `settings`/`environment`/`detected` produced each one.

---

## License
SpaceCorps / Ivy-Interactive Internal.
