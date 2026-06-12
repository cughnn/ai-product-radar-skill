# ai-product-radar-skill

English | [中文](#中文)

## English

`ai-product-radar-skill` is a Codex skill for generating a daily AI hardware and AI product intelligence radar. It helps an agent discover, verify, deduplicate, rank, and summarize high-signal opportunities from:

- Kickstarter
- GitHub
- YouTube
- X / Twitter
- Amazon
- Optional Horizon signals from GitHub/OSSInsight, RSS, Reddit, Hacker News, and X/Twitter

### What It Is For

Use this skill when you need a concise operator-style briefing about AI hardware, AI companion devices, robotics, edge AI, AI toys, smart devices, AI cameras, AI audio, AI wearables, AI NAS, developer hardware, and AI product launches.

The skill is designed for founders, CTOs, product teams, investors, and AI hardware operators who care about product traction and commercialization signals rather than generic AI news.

### Core Capabilities

- Finds TOP candidates from Kickstarter, GitHub, YouTube, X/Twitter, and Amazon.
- Verifies every selected item with clickable source links.
- Captures public metrics such as funding, backers, stars, star gain, views, likes, rankings, ratings, review count, price, or launch status.
- Deduplicates against previous reports and only repeats items when there is a material update.
- Ranks each source independently using traction, novelty, relevance, business signal, technical value, and evidence quality.
- Produces concise daily reports with concrete product, market, and go-to-market implications.
- Integrates with Horizon when available for GitHub/OSSInsight, X/Twitter, RSS, Reddit, Hacker News, scoring, enrichment, and summarization.

### Suggested Prompt

```text
Use $ai-product-radar-skill to generate today's AI hardware and AI product radar. Pick TOP 3 from Kickstarter, GitHub, YouTube, X/Twitter, and Amazon, avoid repeats, include public metrics and links, and end with 3 operator actions.
```

### Installation

Install globally with the Codex/skills CLI after this repository is available on GitHub:

```bash
npx skills add <owner>/ai-product-radar-skill -g
```

Then verify:

```bash
npx skills list -g
```

### Optional Horizon Setup

If Horizon is installed locally, the skill can use it for multi-source collection, deduplication, scoring, enrichment, and summarization.

Example local path:

```powershell
D:\00aiwei\tools\Horizon
```

Useful check:

```powershell
uv run horizon --help
```

Horizon does not natively cover Kickstarter, YouTube, or Amazon. The skill uses live web search for those sources and applies Horizon-style ranking and deduplication.

## 中文

`ai-product-radar-skill` 是一个 Codex skill，用来生成每日 AI 硬件和 AI 产品趋势雷达。它帮助智能体从以下来源发现、验证、去重、排序并总结高价值机会：

- Kickstarter
- GitHub
- YouTube
- X / Twitter
- Amazon
- 可选 Horizon 信号：GitHub/OSSInsight、RSS、Reddit、Hacker News、X/Twitter

### 适用场景

当你需要一份面向经营者、CTO、产品负责人或投资人的 AI 硬件/AI 产品简报时，使用这个 skill。

重点方向包括 AI companion、机器人、端侧 AI、AI 玩具、智能硬件、AI 相机、AI 音频、AI 可穿戴、AI NAS、开发者硬件和 AI 产品发布。

这个 skill 关注产品牵引力和商业化信号，不做泛泛的 AI 新闻摘要。

### 核心能力

- 从 Kickstarter、GitHub、YouTube、X/Twitter、Amazon 中筛选 TOP 候选。
- 每个入选条目都要求有可点击来源链接。
- 收集公开指标，例如众筹金额、支持者、星标、增星、播放量、点赞、榜单、评分、评论数、价格或发布状态。
- 与历史日报去重；只有出现重大更新时才允许重复推荐。
- 按来源独立排序，综合牵引力、新颖性、AI 硬件相关性、商业信号、技术价值和证据质量。
- 生成简洁、可执行的每日播报，并给出产品、市场和商业化启发。
- 如本地安装了 Horizon，可优先利用 Horizon 的 GitHub/OSSInsight、X/Twitter、RSS、Reddit、Hacker News 抓取、去重、评分、补背景和总结能力。

### 推荐调用方式

```text
使用 $ai-product-radar-skill 生成今天的 AI 硬件和 AI 产品趋势雷达。Kickstarter、GitHub、YouTube、X/Twitter、Amazon 各选 TOP 3，不要重复，包含公开指标和链接，最后给 3 条经营者行动建议。
```

### 安装方式

上传到 GitHub 后，可全局安装：

```bash
npx skills add <owner>/ai-product-radar-skill -g
```

验证：

```bash
npx skills list -g
```

### 可选 Horizon 配置

如果本地安装了 Horizon，本 skill 可以用 Horizon 做多源收集、去重、评分、补背景和总结。

示例本地路径：

```powershell
D:\00aiwei\tools\Horizon
```

验证命令：

```powershell
uv run horizon --help
```

Horizon 原生不覆盖 Kickstarter、YouTube、Amazon。这些来源需要通过联网检索补齐，然后按 Horizon-style 方法做去重和排序。
