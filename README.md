<div align="center">

# ZIYI YANG

### Engineering simulations, generative systems and developer tools — from the physics engine to the interface.

### 从物理引擎到用户界面，构建仿真系统、生成式系统与开发者工具。

<br/>

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)

<br/>

**Interactive simulations that run entirely in the browser · 在浏览器中完整运行的交互式仿真**

</div>

---

## ✦ AI & large language models · AI 与大语言模型

<table>
<tr>
<td width="50%" valign="top" align="center">

### 🧠 Tensoria
**In-Browser LLM Training Lab**
**浏览器内大语言模型训练实验室**

<a href="https://github.com/ziyiyang2000/tensoria"><img src="https://raw.githubusercontent.com/ziyiyang2000/tensoria/main/docs/training-curve.png" alt="Tensoria training a tiny GPT-style language model with live loss curves and attention maps" /></a>

Train a tiny GPT-style large language model (LLM) from scratch, entirely in your browser, on a hand-written tensor engine with automatic differentiation.<br/>
在浏览器中从零训练一个微型 GPT 式大语言模型（LLM），底层是手写的张量引擎与自动微分。

**[▶ Train a model · 开始训练](https://ziyiyang2000.github.io/tensoria/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/tensoria)

</td>
<td width="50%" valign="top" align="center">

### 🔬 Lexiscope
**LLM Tokenizer & Attention Microscope**
**大语言模型分词与注意力显微镜**

<a href="https://github.com/ziyiyang2000/lexiscope"><img src="https://raw.githubusercontent.com/ziyiyang2000/lexiscope/main/docs/model.png" alt="Lexiscope showing causal attention maps, next-token prediction and the residual stream of a small GPT" /></a>

Look inside a small GPT: watch byte-level BPE tokenization merge step by step, and inspect attention maps, token embeddings and next-token predictions.<br/>
深入观察小型 GPT：逐步回放字节级 BPE 分词的合并过程，查看注意力图、词嵌入与下一词预测。

**[▶ Open the microscope · 打开显微镜](https://ziyiyang2000.github.io/lexiscope/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/lexiscope)

</td>
</tr>

<tr>
<td width="50%" valign="top" align="center">

### 🧩 Mixoria
**Mixture-of-Experts Routing Lab**
**混合专家路由实验室**

<a href="https://github.com/ziyiyang2000/mixoria"><img src="https://raw.githubusercontent.com/ziyiyang2000/mixoria/main/docs/routing.png" alt="Mixoria Mixture-of-Experts routing heatmap and expert utilisation" /></a>

Sparse Mixture-of-Experts transformer: Switch-style top-k routing, load-balancing loss, token→expert assignment and expert utilisation — a tiny sparse LLM in the browser.<br/>
稀疏混合专家（MoE）Transformer：Switch 风格 top-k 路由、负载均衡损失、token→专家分配与利用率可视化——浏览器里的微型稀疏大语言模型。

**[▶ Open the MoE lab · 打开实验室](https://ziyiyang2000.github.io/mixoria/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/mixoria)

</td>
<td width="50%" valign="top" align="center">

### ⚡ Speclens
**Speculative Decoding & KV-Cache Microscope**
**推测解码与 KV 缓存显微镜**

<a href="https://github.com/ziyiyang2000/speclens"><img src="https://raw.githubusercontent.com/ziyiyang2000/speclens/main/docs/speculative.png" alt="Speclens speculative decoding acceptance tree and KV-cache" /></a>

Speculative decoding for LLM inference: tiny draft + larger target GPT, acceptance tree, KV-cache occupancy and estimated FLOPs speedup.<br/>
大语言模型推测解码：小草稿 + 较大目标 GPT、接受树、KV 缓存占用与 FLOPs 加速估计。

**[▶ Open the microscope · 打开显微镜](https://ziyiyang2000.github.io/speclens/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/speclens)

</td>
</tr>
</table>

---

## ✦ Flagship projects · 旗舰项目

<table>
<tr>
<td width="50%" valign="top" align="center">

### 🪐 Orbitalis
**Gravitational N-Body Observatory**
**引力 N 体模拟观测台**

<a href="https://github.com/ziyiyang2000/orbitalis"><img src="https://raw.githubusercontent.com/ziyiyang2000/orbitalis/main/docs/collision.png" alt="Orbitalis simulating a collision of two galaxies" /></a>

**[▶ Launch the observatory · 启动观测台](https://ziyiyang2000.github.io/orbitalis/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/orbitalis)

</td>
<td width="50%" valign="top" align="center">

### 🎛️ AetherFlow
**Node-Based Generative Art Studio**
**节点式生成艺术工作室**

<a href="https://github.com/ziyiyang2000/aetherflow"><img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/studio.png" alt="AetherFlow node editor with a live generative art preview" /></a>

**[▶ Open the studio · 打开工作室](https://ziyiyang2000.github.io/aetherflow/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/aetherflow)

</td>
</tr>
</table>

---

### 🪐 [Orbitalis](https://github.com/ziyiyang2000/orbitalis) — Gravitational N-Body Observatory

[![CI](https://github.com/ziyiyang2000/orbitalis/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/orbitalis/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white) ![Canvas](https://img.shields.io/badge/Canvas_2D-E34F26?logo=html5&logoColor=white) ![Dependencies](https://img.shields.io/badge/runtime%20dependencies-0-success) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Thousands of bodies, one force: gravity. Watch galaxies collide in real time, right in your browser.**

**数千个天体，同一种力：引力。在浏览器中实时观看星系碰撞。**

<p align="center">
  <a href="https://ziyiyang2000.github.io/orbitalis/"><img src="https://raw.githubusercontent.com/ziyiyang2000/orbitalis/main/docs/galaxy.png" alt="Orbitalis spiral galaxy scenario" width="900" /></a>
</p>

<table>
<tr>
<td width="33%"><img src="https://raw.githubusercontent.com/ziyiyang2000/orbitalis/main/docs/quadtree.png" alt="Barnes–Hut quadtree overlay" /></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ziyiyang2000/orbitalis/main/docs/figure8.png" alt="Figure-eight three-body choreography" /></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ziyiyang2000/orbitalis/main/docs/solar-zh.png" alt="Star system with asteroid belt, Chinese UI" /></td>
</tr>
<tr>
<td align="center"><sub>Barnes–Hut quadtree · 四叉树可视化</sub></td>
<td align="center"><sub>Figure-eight three-body orbit · 三体 8 字轨道</sub></td>
<td align="center"><sub>Star system, 中文界面 · 恒星系统</sub></td>
</tr>
</table>

| | |
|---|---|
| 🌳 **Barnes–Hut quadtree** | Near O(n log n) gravity with an adjustable opening angle θ, checked against an exact O(n²) reference solver · 近似 O(n log n) 引力计算，θ 可调，并与精确的 O(n²) 求解器对照验证 |
| 🧭 **Three integrators** | Symplectic leapfrog, RK4 and semi-implicit Euler — switch live and compare · 辛蛙跳、RK4 与半隐式欧拉，可实时切换对比 |
| 🌌 **Seven scenarios** | Galaxy collision, spiral galaxy, star system, figure-eight orbit, cluster collapse, circumbinary disk, random cloud · 星系碰撞、螺旋星系、恒星系统、8 字轨道、星团坍缩、双星盘、随机云 |
| 📈 **Live telemetry** | FPS, step time, total energy and energy drift, with a scrolling energy chart · 帧率、单步耗时、总能量与能量漂移，附实时能量曲线 |
| 🖱️ **Hands-on** | Launch bodies by dragging, inspect and remove bodies, pan, zoom, export JSON / PNG, share via URL · 拖拽发射天体，查看与移除，平移缩放，导出 JSON / PNG，通过链接分享 |
| 🪶 **Zero dependencies** | TypeScript + Canvas 2D, bilingual English / 中文 UI, deployed to GitHub Pages by CI · 零运行时依赖，中英双语界面，由 CI 部署到 GitHub Pages |

<div align="center">

**[▶ Launch Orbitalis · 启动 Orbitalis](https://ziyiyang2000.github.io/orbitalis/)** &nbsp;·&nbsp; [Repository · 仓库](https://github.com/ziyiyang2000/orbitalis) &nbsp;·&nbsp; [中文说明](https://github.com/ziyiyang2000/orbitalis/blob/main/README_zh.md)

</div>

---

### 🎛️ [AetherFlow](https://github.com/ziyiyang2000/aetherflow) — Node-Based Generative Art Studio

[![CI](https://github.com/ziyiyang2000/aetherflow/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/aetherflow/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white) ![Canvas](https://img.shields.io/badge/Canvas_2D-E34F26?logo=html5&logoColor=white) ![Dependencies](https://img.shields.io/badge/runtime%20dependencies-0-success) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Wire nodes together, watch art emerge. Procedural visuals and looping motion graphics — no code, no install, no account.**

**连接节点，让艺术自然生长。程序化视觉与循环动态图形——无需代码、无需安装、无需账号。**

<p align="center">
  <a href="https://ziyiyang2000.github.io/aetherflow/"><img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/studio.png" alt="AetherFlow studio with the node graph and live output" width="900" /></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/art-aurora.png" alt="Aurora flow" width="150" />
  <img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/art-plasma.png" alt="Neon plasma" width="150" />
  <img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/art-cells.png" alt="Organic cells" width="150" />
  <img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/art-kaleido.png" alt="Kaleidoscope" width="150" />
  <img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/art-tiles.png" alt="Pulsing tiles" width="150" />
  <br/><sub>Five starter templates: Aurora flow · Neon plasma · Organic cells · Kaleidoscope · Pulsing tiles<br/>五个内置模板：极光流 · 霓虹等离子 · 有机细胞 · 万花筒 · 脉动瓷砖</sub>
</p>

| | |
|---|---|
| 🧩 **Visual node editor** | Infinite canvas, typed ports (number, vector, colour) with automatic conversion · 无限画布，类型化端口（数值、向量、颜色），自动类型转换 |
| 🔢 **28 node types** | Noise, fractal noise, Worley cells, SDFs, domain warp, tiling, polar coordinates, kaleidoscope, colour ramps and blend modes · 噪声、分形噪声、Worley 细胞、SDF、域扭曲、平铺、极坐标、万花筒、色彩渐变与混合模式 |
| 👁️ **Live previews** | Every node shows a thumbnail of its own output · 每个节点都实时显示自身输出的缩略图 |
| ⏱️ **Animation timeline** | Play, pause, scrub; the Time node drives evolving motion · 播放、暂停、拖动时间轴，由 Time 节点驱动动态变化 |
| 🛡️ **Safe editing** | Cycle detection, undo/redo, duplicate, and auto layout · 环路检测、撤销/重做、复制与自动布局 |
| 📤 **Save, share, export** | JSON projects, graphs shared inside a URL, PNG up to 4096², 6-second WebM clips · JSON 工程、通过链接分享整张图、最高 4096² PNG、6 秒 WebM 视频 |

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/kaleidoscope.png" alt="AetherFlow kaleidoscope graph" /></td>
<td width="50%"><img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/plasma-zh.png" alt="AetherFlow neon plasma with the Chinese UI" /></td>
</tr>
<tr>
<td align="center"><sub>Kaleidoscope graph · 万花筒节点图</sub></td>
<td align="center"><sub>Neon plasma, 中文界面 · 霓虹等离子</sub></td>
</tr>
</table>

<div align="center">

**[▶ Open AetherFlow · 打开 AetherFlow](https://ziyiyang2000.github.io/aetherflow/)** &nbsp;·&nbsp; [Repository · 仓库](https://github.com/ziyiyang2000/aetherflow) &nbsp;·&nbsp; [中文说明](https://github.com/ziyiyang2000/aetherflow/blob/main/README_zh.md)

</div>

---

## ◈ More projects · 更多项目

The projects below all have GitHub Actions CI.
以下项目均配有 GitHub Actions CI。

<table>
<tr>
<td width="50%" valign="top">

**[StayDeal](https://github.com/ziyiyang2000/staydeal-app)** · Next.js · Prisma · Auth.js<br/>
Hotel price comparison, 90-day price history and price-drop alerts. Uses seeded demo data, not live booking sites.<br/>
酒店比价、90 天价格走势与降价提醒。使用预置演示数据，不连接真实订票网站。<br/>
[![CI](https://github.com/ziyiyang2000/staydeal-app/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/staydeal-app/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

**[Stackfall](https://github.com/ziyiyang2000/stackfall)** · TypeScript · Canvas · [▶ Play online](https://ziyiyang2000.github.io/stackfall/)<br/>
Falling-block puzzle game on a deterministic, tested engine, with a heuristic bot and shareable replay links.<br/>
基于确定性、经过测试的引擎的下落方块游戏，带启发式机器人与可分享的回放链接。<br/>
[![CI](https://github.com/ziyiyang2000/stackfall/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/stackfall/actions/workflows/ci.yml)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[dupehound](https://github.com/ziyiyang2000/dupehound)** · Rust · BLAKE3 · rayon<br/>
Fast duplicate-file finder with staged hashing; cleanup is a dry run by default and verifies files before acting.<br/>
快速重复文件查找工具，分阶段哈希；清理默认仅预览，执行前会逐字节校验。<br/>
[![CI](https://github.com/ziyiyang2000/dupehound/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/dupehound/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

**[ledgerml](https://github.com/ziyiyang2000/ledgerml)** · Python · scikit-learn<br/>
Reproducible tabular ML experiments from one TOML file, with a run ledger, HTML reports and model cards.<br/>
用一个 TOML 文件完成可复现的表格机器学习实验，附实验记录、HTML 报告与模型卡片。<br/>
[![CI](https://github.com/ziyiyang2000/ledgerml/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/ledgerml/actions/workflows/ci.yml)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Pomodesk](https://github.com/ziyiyang2000/pomodesk)** · Electron · React<br/>
Desktop Pomodoro timer and time tracker with tags, streaks, stats and CSV export; data stays local.<br/>
桌面番茄钟与时间追踪，支持标签、连续记录、统计与 CSV 导出，数据保存在本地。<br/>
[![CI](https://github.com/ziyiyang2000/pomodesk/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/pomodesk/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

**[hookrelay](https://github.com/ziyiyang2000/hookrelay)** · Python · FastAPI<br/>
Self-hosted webhook relay: signature verification, durable SQLite storage, retries, replay and a live dashboard.<br/>
自托管 Webhook 中继：签名校验、SQLite 持久化、失败重试、重放与实时面板。<br/>
[![CI](https://github.com/ziyiyang2000/hookrelay/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/hookrelay/actions/workflows/ci.yml)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[pingboard](https://github.com/ziyiyang2000/pingboard)** · Go<br/>
HTTP uptime and latency monitor with YAML config, assertions, p50/p95/p99 stats and a static status page.<br/>
HTTP 可用性与延迟监控，支持 YAML 配置、断言、p50/p95/p99 统计与静态状态页。<br/>
[![CI](https://github.com/ziyiyang2000/pingboard/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/pingboard/actions/workflows/ci.yml)

</td>
<td width="50%" valign="top">

**[envguard](https://github.com/ziyiyang2000/envguard)** · TypeScript · Node.js<br/>
Validate `.env` files against a typed schema and catch configuration drift between environments.<br/>
按类型化模式校验 `.env` 文件，发现不同环境之间的配置漂移。<br/>
[![CI](https://github.com/ziyiyang2000/envguard/actions/workflows/ci.yml/badge.svg)](https://github.com/ziyiyang2000/envguard/actions/workflows/ci.yml)

</td>
</tr>
</table>

<details>
<summary><b>Smaller tools &amp; notes · 小型工具与笔记</b></summary>

<br/>

| Project | Description · 说明 |
|---|---|
| [personal-task-manager](https://github.com/ziyiyang2000/personal-task-manager) | Python CLI task manager · Python 命令行任务管理 |
| [knowledge-base-cli](https://github.com/ziyiyang2000/knowledge-base-cli) | CLI for personal notes with tags and search · 带标签与搜索的笔记命令行工具 |
| [file-organizer](https://github.com/ziyiyang2000/file-organizer) | Organize files by extension or date, with dry-run preview · 按扩展名或日期整理文件，支持预览 |
| [cli-utils](https://github.com/ziyiyang2000/cli-utils) | Small Python utilities for files and text · Python 文件与文本小工具 |
| [simple-file-tools](https://github.com/ziyiyang2000/simple-file-tools) | Batch-rename files with a prefix · 批量为文件添加前缀 |
| [open-source-contribution-toolkit](https://github.com/ziyiyang2000/open-source-contribution-toolkit) | Issue/PR templates and a first-contribution checklist · Issue/PR 模板与首次贡献清单 |
| [docs-helper](https://github.com/ziyiyang2000/docs-helper) | README / CONTRIBUTING templates and a docs checklist · 文档模板与文档检查清单 |
| [open-source-notes](https://github.com/ziyiyang2000/open-source-notes) | Personal notes on open-source contribution · 开源贡献笔记 |

</details>

---

## ◈ Tech stack · 技术栈

<div align="center">

**Languages · 语言** &nbsp;
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)

**Graphics & UI · 图形与界面** &nbsp;
![Canvas](https://img.shields.io/badge/Canvas_2D-E34F26?logo=html5&logoColor=white) ![React](https://img.shields.io/badge/React-087EA4?logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

**Backend & data · 后端与数据** &nbsp;
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

**Quality · 质量保障** &nbsp;
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white) ![cargo test](https://img.shields.io/badge/cargo_test-000000?logo=rust&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

</div>

---

<div align="center">

### ☕ Support · 支持

Sponsorship goes toward maintaining these projects — tests, documentation and new features — and building the next ones.

赞助将用于维护这些项目（测试、文档与新功能），以及开发新的开源项目。

</div>
