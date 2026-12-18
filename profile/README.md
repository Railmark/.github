<div align="center">
  <a href="https://github.com/Railmark/Railmark">
    <img src="https://raw.githubusercontent.com/Railmark/Railmark/main/resources/icon.png" alt="Railmark Logo" width="84" height="84" />
  </a>

  <h1>Railmark</h1>

  <p>
    <strong>Requirement-driven release, approval &amp; Git workbench for human–agent engineering teams.</strong>
  </p>

  <p>
    <a href="https://github.com/Railmark/Railmark"><strong>Explore Railmark</strong></a>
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

Modern engineering teams juggle business requirements, release schedules, code branches, and AI coding agents across disconnected tools. **Railmark** brings them into one **local-first desktop workbench**—connecting requirement intake, atomic team & Bot orchestration, human review/approval queues, and local Git branch verification without turning into another chat app or wiki.

## How It Works

| Stage | What Railmark Handles |
| :--- | :--- |
| **1. Requirement Intake** | Parse specs from DingTalk Docs, authenticated web pages (Ego Lite), or pasted text into structured requirements and sub-issues. |
| **2. Atomic Teams & Multi-Bot Orchestration** | Compose flexible squads of human members and pluggable coding agents (**Codex**, **Claude Code**, **Gemini**, **Cursor**, **OpenCode**, **Grok**, or custom CLIs) on a visual workflow canvas (`@xyflow/react`). |
| **3. Review, Approval & Handoff** | Manage backlogs, review queues, Kanban boards, calendars, and traceable decision sign-offs so work stays handoff-ready when people or Bots change. |
| **4. Isolated Execution & Release Checks** | Run AI CLI tasks in isolated repo copies, inspect local Git branches, diffs, and stashes, and catch branch drift or cross-version conflicts before release. |

## Runtime Modes

- **Local Desktop (Go + MyGo + SQLite)**: Full local Git inspection, isolated CLI automation, and local workspace storage for macOS (with a Windows x64 candidate build).
- **Cloud Team Control Plane (Optional · Supabase + Vercel)**: Sync teams, squads, Bot configurations, workflows, releases, and delivery logs with Postgres + Row-Level Security (RLS).
- **Static Web Preview**: Runs directly in the browser with `localStorage` fallback before signing in.

## Featured Repository

- **[Railmark/Railmark](https://github.com/Railmark/Railmark)** — Local-first, requirement-driven delivery workbench uniting atomic teams, multi-Bot automation workflows, release planning, review/approval queues, and local Git branch verification.
