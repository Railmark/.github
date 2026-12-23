<div align="center">
  <a href="https://railmark-website.vercel.app">
    <img src="https://raw.githubusercontent.com/Railmark/.github/main/profile/logo.jpg" alt="Railmark Logo" width="96" height="96" />
  </a>

  <h1>Railmark</h1>

  <p>
    <strong>Local-first release, approval &amp; Git workbench — lightweight cloud team sync with local-bound AI coding agents.</strong>
  </p>

  <p>
    <a href="https://railmark-website.vercel.app"><strong>Website</strong></a>
    &nbsp;·&nbsp;
    <a href="https://railmark-lake.vercel.app"><strong>Web App</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/Railmark/Railmark">Repository</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/Railmark/Railmark/blob/main/README.zh-CN.md">简体中文</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/Railmark/Railmark#quick-start">Quick Start</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/Railmark/Railmark/issues">Issues</a>
  </p>

  <p>
    <a href="https://github.com/Railmark/Railmark/stargazers"><img src="https://img.shields.io/github/stars/Railmark/Railmark?style=flat-square&logo=github" alt="GitHub Stars" /></a>
    <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20(candidate)%20%7C%20Web-111827?style=flat-square" alt="Platforms" />
    <img src="https://img.shields.io/badge/Stack-Go%20%C2%B7%20SQLite%20%C2%B7%20Next.js%20%C2%B7%20Supabase-2563eb?style=flat-square" alt="Tech Stack" />
  </p>
</div>

---

## Why Railmark

Engineering teams often split release schedules, requirement discussions, product sign-offs, local Git checks, and AI coding agents across disconnected tools. **Railmark** brings these steps into one **local-first desktop workbench** paired with a lightweight cloud collaboration ledger, without becoming another chat room or wiki.

## How It Works

| Stage | What Railmark Handles |
| :--- | :--- |
| **1. Requirement Pool & Planning** | Triage unscheduled and scheduled requirements, track Business Line × Version goals, review Kanban boards and calendars, and detect `> 100%` cross-version member capacity conflicts. |
| **2. Discussion & Product Sign-off** | Keep requirement comments, single-level quoted replies, `@` mentions, and an unread inbox alongside traceable product confirmation handoffs (`submit → confirm/return → continue`). |
| **3. Cloud Bot Ledger & Local Agents** | Sync atomic squads, `?invite=<token>` placeholder seats, built-in Bot workflow state, 90-second mutex execution leases, and redacted summaries in Supabase while running all AI coding agents (**Codex**, **Claude Code**, **Gemini**, **Cursor**, **OpenCode**, **Grok**, or custom CLIs) locally. |
| **4. Local Git Lifecycle & Release Checks** | Inspect local branches, working trees, stashes, history, and diffs (`react-diff-view`), and catch branch drift or cross-version duplicate bindings before shipping. |

## Runtime Architecture

- **Desktop App (Go + MyGo + SQLite)**: All Git repository reads/writes, isolated repo copy automation, and AI coding agent execution stay on each developer's machine (macOS and Windows x64 candidate). No source code, local filesystem paths, or credentials are uploaded.
- **Lightweight Cloud Ledger (Supabase Auth + Postgres + Realtime)**: Syncs accounts, teams, discussions, notifications, approval handoffs, and built-in Bot workflow state with zero hosted agent compute.
- **Web Workspace (Next.js Static Export + Vercel)**: Runs in the browser with `localStorage` fallback before signing in, and connects to the hosted cloud ledger once authenticated.

## Repositories

- **[Railmark/Railmark](https://github.com/Railmark/Railmark)** — Local-first release, approval, and Git workbench with lightweight cloud sync and local-bound AI coding agents.
- **[Railmark/website](https://github.com/Railmark/website)** — Official product website for Railmark.
