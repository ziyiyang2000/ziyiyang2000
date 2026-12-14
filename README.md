<div align="center">

# ZIYI YANG

### AI large-model training, computer vision, LLMs and corpus pipelines — with simulations as auxiliary work.

### 专注 AI 大模型训练、计算机视觉、大语言模型与语料管线；物理仿真作为辅助方向。

<br/>

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)

<br/>

**Teaching-scale, from-scratch labs that run in the browser · 在浏览器中运行的教学规模、从零实现实验室**

</div>

---

## ✦ AI large-model training · AI 大模型训练

<table>
<tr>
<td width="50%" valign="top" align="center">

### 🧠 Tensoria
**In-Browser LLM Training Lab**
**浏览器内大语言模型训练实验室**

<a href="https://github.com/ziyiyang2000/tensoria"><img src="https://raw.githubusercontent.com/ziyiyang2000/tensoria/main/docs/training-curve.png" alt="Tensoria training a tiny GPT-style language model with live loss curves and attention maps" /></a>

Train a tiny GPT-style LLM from scratch on a hand-written tensor engine with reverse-mode AD.<br/>
在手写张量引擎与反向自动微分上，从零训练微型 GPT 式大语言模型。

**[▶ Train a model · 开始训练](https://ziyiyang2000.github.io/tensoria/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/tensoria)

</td>
<td width="50%" valign="top" align="center">

### 🛠️ Trainlens
**Training Systems Lab**
**训练系统实验室**

<a href="https://github.com/ziyiyang2000/trainlens"><img src="https://raw.githubusercontent.com/ziyiyang2000/trainlens/main/docs/training.png" alt="Trainlens AdamW moments, LR schedule and LoRA telemetry" /></a>

AdamW moments, warmup + cosine schedules, gradient accumulation, clipping, loss scaling, LoRA and checkpoints.<br/>
AdamW 动量、warmup+余弦日程、梯度累积、裁剪、损失缩放、LoRA 与检查点。

**[▶ Open the lab · 打开实验室](https://ziyiyang2000.github.io/trainlens/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/trainlens)

</td>
</tr>
</table>

---

## ✦ Computer vision · 计算机视觉

<table>
<tr>
<td width="50%" valign="top" align="center">

### 👁️ Visoria
**Vision Transformer Lab**
**视觉 Transformer 实验室**

<a href="https://github.com/ziyiyang2000/visoria"><img src="https://raw.githubusercontent.com/ziyiyang2000/visoria/main/docs/inspect.png" alt="Visoria Vision Transformer patches and predictions" /></a>

Train a tiny ViT on synthetic 16×16 shapes; inspect patches, CLS→patch attention and class probabilities.<br/>
在合成 16×16 形状上训练微型 ViT；观察图像块、CLS→patch 注意力与类别概率。

**[▶ Open the lab · 打开实验室](https://ziyiyang2000.github.io/visoria/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/visoria)

</td>
<td width="50%" valign="top" align="center">

<p align="left">

Teaching-scale computer vision — not ImageNet production training.<br/>
教学规模计算机视觉，不是 ImageNet 生产训练。

</p>

</td>
</tr>
</table>

---

## ✦ Large language models · 大语言模型

<table>
<tr>
<td width="50%" valign="top" align="center">

### 🔬 Lexiscope
**Tokenizer & Attention Microscope**
**分词与注意力显微镜**

<a href="https://github.com/ziyiyang2000/lexiscope"><img src="https://raw.githubusercontent.com/ziyiyang2000/lexiscope/main/docs/model.png" alt="Lexiscope attention maps and next-token prediction" /></a>

Byte-level BPE merges, causal attention maps, embeddings and next-token probabilities of a small GPT.<br/>
字节级 BPE 合并、因果注意力图、词嵌入与小型 GPT 的下一词概率。

**[▶ Open the microscope · 打开显微镜](https://ziyiyang2000.github.io/lexiscope/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/lexiscope)

</td>
<td width="50%" valign="top" align="center">

### 🧩 Mixoria
**Mixture-of-Experts Routing Lab**
**混合专家路由实验室**

<a href="https://github.com/ziyiyang2000/mixoria"><img src="https://raw.githubusercontent.com/ziyiyang2000/mixoria/main/docs/routing.png" alt="Mixoria MoE routing heatmap" /></a>

Sparse MoE transformer: top-k routing, load-balancing loss, token→expert assignment and utilisation.<br/>
稀疏 MoE Transformer：top-k 路由、负载均衡损失、token→专家分配与利用率。

**[▶ Open the MoE lab · 打开实验室](https://ziyiyang2000.github.io/mixoria/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/mixoria)

</td>
</tr>
<tr>
<td width="50%" valign="top" align="center">

### ⚡ Speclens
**Speculative Decoding & KV-Cache**
**推测解码与 KV 缓存**

<a href="https://github.com/ziyiyang2000/speclens"><img src="https://raw.githubusercontent.com/ziyiyang2000/speclens/main/docs/speculative.png" alt="Speclens speculative decoding acceptance tree" /></a>

Draft + target GPT, acceptance tree, KV-cache occupancy and estimated FLOPs speedup.<br/>
草稿+目标 GPT、接受树、KV 缓存占用与 FLOPs 加速估计。

**[▶ Open the microscope · 打开显微镜](https://ziyiyang2000.github.io/speclens/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/speclens)

</td>
<td width="50%" valign="top" align="center">

<p align="left">

All LLM demos above are teaching-scale models that run entirely in the browser.<br/>
以上大语言模型演示均为可在浏览器中完整运行的教学规模模型。

</p>

</td>
</tr>
</table>

---

## ✦ Corpus & data · 语料与数据

<table>
<tr>
<td width="50%" valign="top" align="center">

### 📚 Corpura
**Corpus Pipeline Lab**
**语料管线实验室**

<a href="https://github.com/ziyiyang2000/corpura"><img src="https://raw.githubusercontent.com/ziyiyang2000/corpura/main/docs/pipeline.png" alt="Corpura corpus cleaning and dedup funnel" /></a>

Cleaning, normalization, quality filters, exact + MinHash near-dedup, script/token stats and n-gram contamination checks.<br/>
清洗、归一化、质量过滤、精确与 MinHash 近重复删除、文种/token 统计与 n-gram 污染检查。

**[▶ Open the lab · 打开实验室](https://ziyiyang2000.github.io/corpura/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/corpura)

</td>
<td width="50%" valign="top" align="center">

<p align="left">

Uses a tiny built-in original sample corpus — not scraped books.<br/>
使用内置原创小样本语料，不抓取书籍。

</p>

</td>
</tr>
</table>

---

## ◈ Auxiliary · 辅助方向（物理仿真与生成艺术）

Physics engines and generative art stay as secondary workstreams.<br/>
物理引擎与生成艺术保留为次要方向。

<table>
<tr>
<td width="50%" valign="top" align="center">

### 🪐 Orbitalis
**Gravitational N-Body Observatory**
**引力 N 体模拟观测台**

<a href="https://github.com/ziyiyang2000/orbitalis"><img src="https://raw.githubusercontent.com/ziyiyang2000/orbitalis/main/docs/collision.png" alt="Orbitalis galaxy collision" /></a>

**[▶ Launch · 启动](https://ziyiyang2000.github.io/orbitalis/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/orbitalis)

</td>
<td width="50%" valign="top" align="center">

### 🎛️ AetherFlow
**Node-Based Generative Art Studio**
**节点式生成艺术工作室**

<a href="https://github.com/ziyiyang2000/aetherflow"><img src="https://raw.githubusercontent.com/ziyiyang2000/aetherflow/main/docs/studio.png" alt="AetherFlow node editor" /></a>

**[▶ Open · 打开](https://ziyiyang2000.github.io/aetherflow/)** &nbsp;·&nbsp; [Source · 源码](https://github.com/ziyiyang2000/aetherflow)

</td>
</tr>
</table>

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
