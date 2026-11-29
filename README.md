# Ziyi Yang

Developer building **full-stack web apps** and **developer tools** in TypeScript, Go and Python. I care about clear documentation, tests, and software that other people can actually run.

开发者，用 TypeScript、Go 和 Python 做全栈 Web 应用和开发者工具，注重文档、测试，以及别人也能跑起来的代码。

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

## Developer tools

Three newer open-source tools, each with tests, CI, a v0.1.0 release and an English / 中文 README.

### [pingboard](https://github.com/ziyiyang2000/pingboard) · Go

**HTTP uptime and latency monitor with a static status page.** One YAML file of endpoints; status, body and latency assertions; p50/p95/p99 stats; JSONL history; output as a table, JSON, Markdown or a self-contained HTML page. Prebuilt binaries for Linux, macOS and Windows.

[![CI](https://github.com/ziyiyang2000/pingboard/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/pingboard/actions/workflows/ci.yml)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)

### [envguard](https://github.com/ziyiyang2000/envguard) · TypeScript

**Validate `.env` files against a typed schema and catch config drift between environments.** Flags missing, empty and undeclared variables and secrets reused across dev / staging / production. Also generates `.env.example`. CLI plus a zero-dependency library.

[![CI](https://github.com/ziyiyang2000/envguard/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/envguard/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)

### [hookrelay](https://github.com/ziyiyang2000/hookrelay) · Python

**Self-hosted webhook relay.** Verifies GitHub, Stripe and HMAC signatures, stores events durably in SQLite, and fans them out to several destinations. Failed deliveries retry with exponential backoff and can be replayed. Includes a live dashboard.

[![CI](https://github.com/ziyiyang2000/hookrelay/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/hookrelay/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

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

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-087EA4?logo=react&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![Auth.js](https://img.shields.io/badge/Auth.js-000000)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-8884d8)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

## Why sponsor

Sponsorship helps me put time into maintaining these projects and building new open-source tools — writing tests, improving documentation, and keeping the code usable for other people.

赞助将用于投入时间维护现有开源项目、完善测试与文档，以及继续开发新的实用工具。
