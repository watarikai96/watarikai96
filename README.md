<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-dark.svg" alt="Rahul" width="100%">
  </picture>

  <h1>Rahul</h1>

  <p>
    <strong>Solo founder, Tokyo.</strong><br>
    Building local-first software and AI tooling under one craft standard: <strong>匠</strong> (<em>takumi</em>).
  </p>

  <p>
    <code>React</code> &nbsp;·&nbsp;
    <code>Expo</code> &nbsp;·&nbsp;
    <code>TypeScript</code> &nbsp;·&nbsp;
    <code>Python</code> &nbsp;·&nbsp;
    <code>GSAP</code> &nbsp;·&nbsp;
    <code>SQLite</code> &nbsp;·&nbsp;
    <code>MCP / AI</code>
  </p>

  <p>
    <a href="#stratabase">Stratabase</a> ·
    <a href="#quizy">QUiZY</a> ·
    <a href="#time">TiME</a> ·
    <a href="#research">Research</a> ·
    <a href="#how-i-work">How I work</a>
  </p>
</div>

---

## What I build

| Product | Focus | Stack |
|---|---|---|
| **Stratabase** | Self-hosted work-life OS in a single SQLite file | Python stdlib · Hand-written JS · SQLite · 0 runtime deps |
| **QUiZY** | Learning platform with spaced review and nine card types | React 19 · Vite · GSAP · Expo · Python 3.13 · FastAPI · MCP |
| **TiME** | Calm time and focus app across iOS, Android, macOS and Web | Expo SDK 58 · React Native · Reanimated · GSAP · CRDT · MCP |

---

## Stratabase

A work-life operating system you host yourself. Documents, projects, planning, time, money, and the graph that ties them together, in one SQLite file that never leaves your machine.

The server is the Python standard library. The browser code is hand-written JavaScript. No framework, no package manager, no bundler—and a build gate fails the entire repository if a runtime dependency appears.

| | | |
|---|---|---|
| **1,337** commits | **78,378** lines of product code | **325** automated gates |
| **62** active days | **20,615** lines of design system | **241** test suites |
| Since 2 June 2026 | **26,390** lines of audit tooling | **0** runtime dependencies |

**Ten modules:** documents and block editor, work board, daily planning, projects and issues, life trackers, time accounting, link graph, and command palette—with local-model querying and focus sessions in design.

Two engineering guarantees I care about more than the feature list:
- **Durability built after losing real work:** every document mirrors to plain Markdown as you type, verified snapshots address workspaces by UUID rather than path so moved folders keep their history, and an append-only operation log replays and diffs against the live SQLite database.
- **Proven write-path concurrency:** a silent lost-update bug (111 of 320 revision increments dropped under concurrent load) was isolated, fixed, and pinned by a regression test that fails on the old code.

---

## QUiZY

**Learn anything. Keep it. Know that you know it.**

A cross-platform learning system for web, iOS and iPadOS, online or offline. It combines nine native card types, SM-2 and FSRS-6 scheduling, mistake-driven review, and an MCP server so any AI you choose can inspect progress within explicit scopes.

- **Clients:** React 19, Vite, and **GSAP** on the web; Expo and React Native on iOS and iPadOS, sharing one TypeScript core (`@quizy/core`).
- **Backend & Quality:** Python 3.13, FastAPI, SQLite, property-based tests (Hypothesis), Playwright + axe browser checks, and automated voice and contract censuses.

---

## TiME

**Your time, returned to you. · あなたの時間を、あなたへ。**

A calm time and HyperFocus app built for iOS, Android, macOS and the web.

- **Clients & Motion:** Expo SDK 58 (`expo-dev-client`), React Native 0.88, iOS 26 Liquid Glass, Reanimated 4.7 springs on mobile, and **GSAP 3** timelines on macOS and the web—bound to one four-level motion contract (`Full`, `Calm`, `Still`, `Off`).
- **Data & AI:** Local SQLite with commutative CRDT sync over personal iCloud Drive or Google Drive, PKCE OAuth with Google Calendar and Meet, a local MCP 2.0 stdio server, and automated **関所 (SEKISHO)** quality gates.

---

## Research

LLM inference, quantization, retrieval-augmented generation, and Japanese natural language processing.  
Published work under [ORCID 0009-0004-7132-3883](https://orcid.org/0009-0004-7132-3883).

---

## How I work

| | |
|---|---|
| **Weekday schedule** | `06:00–07:30 JST` planning & design · `20:00–22:00 JST` coding · hard stop at `22:00 JST` |
| **Weekend** | `6–10h` deep work and parallel research |
| **Cadence** | Daily: move at least one ticket · Weekly: Sunday five-line log · Monthly: metric thread · Quarterly: doctrine review |
| **Discipline** | One platform at a time · One entry point · One market · One voice · AI maximalist |

<br>

<div align="center">
  <a href="https://rahuls.vercel.app"><strong>rahuls.vercel.app</strong></a>
  &nbsp;·&nbsp;
  <a href="mailto:watarikai@outlook.com">watarikai@outlook.com</a>
  &nbsp;·&nbsp;
  <a href="https://orcid.org/0009-0004-7132-3883">ORCID</a>
</div>
