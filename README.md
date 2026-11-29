# Ziyi Yang

Developer building **full-stack web apps**, **developer tools** and small, well-tested projects across **data/ML, systems, desktop and games** — in TypeScript, Python, Go and Rust. I care about clear documentation, tests, and software that other people can actually run.

开发者，用 TypeScript、Python、Go 和 Rust 做全栈 Web 应用、开发者工具，以及数据/机器学习、系统工具、桌面应用和小游戏等项目。注重文档、测试，以及别人也能跑起来的代码。

## Featured project: [StayDeal](https://github.com/ziyiyang2000/staydeal-app)

**Compare hotel prices across providers, explore 90-day price history, and get alerted when a watched hotel gets cheaper.**

[![CI](https://github.com/ziyiyang2000/staydeal-app/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/staydeal-app/actions/workflows/ci.yml)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma)
![Auth.js](https://img.shields.io/badge/Auth.js-NextAuth-black)
![Recharts](https://img.shields.io/badge/Recharts-charts-8884d8)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-48_unit_tests-6E9F18?logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-e2e-2EAD33?logo=playwright&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/ziyiyang2000/staydeal-app/blob/main/LICENSE)

<p align="center">
  <img src="https://raw.githubusercontent.com/ziyiyang2000/staydeal-app/main/docs/screenshots/home.png" alt="StayDeal home page showing hotel search and featured stays" width="900" />
</p>

- Multi-provider price comparison, filters, and a deal score
- Interactive 90-day price history charts
- Watchlist and price-drop alerts, including a scheduled price-check API route
- Auth.js login, English / 简体中文, and dark mode
- 48 Vitest unit tests and Playwright end-to-end tests, with GitHub Actions CI on every push

Prices and providers are **seeded demo data** behind a mock adapter — no live booking sites are called. The adapter interface is written so a real integration can be added later.

[Repository](https://github.com/ziyiyang2000/staydeal-app) · [Chinese README](https://github.com/ziyiyang2000/staydeal-app/blob/main/README_zh.md)

## Projects by area

Each project has tests, GitHub Actions CI and an English / 中文 README; everything except StayDeal also ships a v0.1.0 release.

| Area | Project | Stack |
|------|---------|-------|
| Web | [StayDeal](https://github.com/ziyiyang2000/staydeal-app) — hotel price comparison and price-drop alerts (featured above) | Next.js · Prisma · Auth.js |
| Developer tools | [pingboard](https://github.com/ziyiyang2000/pingboard) · [envguard](https://github.com/ziyiyang2000/envguard) · [hookrelay](https://github.com/ziyiyang2000/hookrelay) | Go · TypeScript · Python |
| Data & ML | [ledgerml](https://github.com/ziyiyang2000/ledgerml) — reproducible ML experiments | Python · scikit-learn |
| Systems | [dupehound](https://github.com/ziyiyang2000/dupehound) — fast duplicate-file finder | Rust · BLAKE3 · rayon |
| Desktop | [Pomodesk](https://github.com/ziyiyang2000/pomodesk) — Pomodoro timer and time tracker | Electron · React |
| Games & graphics | [Stackfall](https://github.com/ziyiyang2000/stackfall) — browser puzzle game, [playable online](https://ziyiyang2000.github.io/stackfall/) | TypeScript · Canvas |

### Developer tools

#### [pingboard](https://github.com/ziyiyang2000/pingboard) · Go

**HTTP uptime and latency monitor with a static status page.** One YAML file of endpoints; status, body and latency assertions; p50/p95/p99 stats; JSONL history; output as a table, JSON, Markdown or a self-contained HTML page. Prebuilt binaries for Linux, macOS and Windows.

[![CI](https://github.com/ziyiyang2000/pingboard/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/pingboard/actions/workflows/ci.yml)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)

#### [envguard](https://github.com/ziyiyang2000/envguard) · TypeScript

**Validate `.env` files against a typed schema and catch config drift between environments.** Flags missing, empty and undeclared variables and secrets reused across dev / staging / production. Also generates `.env.example`. CLI plus a zero-dependency library.

[![CI](https://github.com/ziyiyang2000/envguard/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/envguard/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)

#### [hookrelay](https://github.com/ziyiyang2000/hookrelay) · Python

**Self-hosted webhook relay.** Verifies GitHub, Stripe and HMAC signatures, stores events durably in SQLite, and fans them out to several destinations. Failed deliveries retry with exponential backoff and can be replayed. Includes a live dashboard.

[![CI](https://github.com/ziyiyang2000/hookrelay/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/hookrelay/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

### Data & machine learning

#### [ledgerml](https://github.com/ziyiyang2000/ledgerml) · Python

**Reproducible tabular ML experiments from one TOML file.** Cross-validates several scikit-learn models, selects the best without touching the holdout set, and records every run in a local ledger with dataset SHA-256 fingerprints, environment versions, fitted models, an HTML report and a model card.

[![CI](https://github.com/ziyiyang2000/ledgerml/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/ledgerml/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

### Systems

#### [dupehound](https://github.com/ziyiyang2000/dupehound) · Rust

**Find and safely remove duplicate files, fast.** Narrows candidates by size, then a head/tail hash, then a parallel streaming BLAKE3 hash, so most files are never read in full. JSON/CSV output; cleanup is a dry run by default and re-verifies files byte-for-byte before deleting or hard-linking. Prebuilt binaries for Linux, macOS and Windows.

[![CI](https://github.com/ziyiyang2000/dupehound/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/dupehound/actions/workflows/ci.yml)
![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)

### Desktop

#### [Pomodesk](https://github.com/ziyiyang2000/pomodesk) · Electron + React

**A focused Pomodoro timer and time tracker for the desktop.** Tags, daily goal, streaks, 14-day and per-tag stats, history with CSV export and native notifications. Wall-clock timer logic lives in a pure, unit-tested core; data stays in a local JSON file. Installers for Linux, macOS and Windows.

[![CI](https://github.com/ziyiyang2000/pomodesk/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/pomodesk/actions/workflows/ci.yml)
![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?logo=react&logoColor=white)

<p align="center">
  <img src="https://raw.githubusercontent.com/ziyiyang2000/pomodesk/main/docs/stats.png" alt="Pomodesk stats view" width="560" />
</p>

### Games & graphics

#### [Stackfall](https://github.com/ziyiyang2000/stackfall) · TypeScript · [Play online](https://ziyiyang2000.github.io/stackfall/)

**A falling-block puzzle game for the browser on a deterministic, fully tested engine.** SRS rotation and wall kicks, 7-bag randomizer, hold, T-spins and combos; Marathon, Sprint and Daily modes; a heuristic bot; and replays encoded into shareable links that re-simulate exactly.

[![CI](https://github.com/ziyiyang2000/stackfall/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/stackfall/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Canvas](https://img.shields.io/badge/Canvas_2D-E34F26?logo=html5&logoColor=white)

<p align="center">
  <img src="https://raw.githubusercontent.com/ziyiyang2000/stackfall/main/docs/gameplay.png" alt="Stackfall gameplay" width="560" />
</p>

## Other projects

| Project | Description |
|---------|-------------|
| [personal-task-manager](https://github.com/ziyiyang2000/personal-task-manager) | Python CLI task manager with categories, priorities, due dates, and reporting |
| [knowledge-base-cli](https://github.com/ziyiyang2000/knowledge-base-cli) | Modular CLI for personal notes with tags, categories, and search |
| [file-organizer](https://github.com/ziyiyang2000/file-organizer) | Python CLI to organize files by extension or date, with dry-run preview |
| [open-source-contribution-toolkit](https://github.com/ziyiyang2000/open-source-contribution-toolkit) | GitHub issue/PR templates and a first-time contributor checklist |
| [docs-helper](https://github.com/ziyiyang2000/docs-helper) | README and CONTRIBUTING templates plus a documentation checklist |
| [cli-utils](https://github.com/ziyiyang2000/cli-utils) | Small Python utilities for organizing files and summarizing text |
| [simple-file-tools](https://github.com/ziyiyang2000/simple-file-tools) | Python script for batch-renaming files with a prefix |
| [open-source-notes](https://github.com/ziyiyang2000/open-source-notes) | Personal notes on contributing to open source |

## Tech stack

Technologies used in the repositories above:

**Languages** &nbsp;
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)

**Web & desktop** &nbsp;
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?logo=react&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![Auth.js](https://img.shields.io/badge/Auth.js-000000)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)

**Backend & data** &nbsp;
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)

**Testing & CI** &nbsp;
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![cargo test](https://img.shields.io/badge/cargo_test-000000?logo=rust&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

## Why sponsor

Sponsorship helps me put time into maintaining these projects and building new open-source tools — writing tests, improving documentation, and keeping the code usable for other people.

赞助将用于投入时间维护现有开源项目、完善测试与文档，以及继续开发新的实用工具。
