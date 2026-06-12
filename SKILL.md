---
name: ai-product-radar-skill
description: Daily AI hardware and AI product intelligence radar for discovering, verifying, deduplicating, ranking, and briefing TOP opportunities from Kickstarter, GitHub, YouTube, X/Twitter, Amazon, and optional Horizon signals. Use when creating daily AI hardware reports, startup/product trend briefings, AI product opportunity scans, or investor/operator-style market radars.
---

# AI Product Radar Skill

## Purpose

Generate a high-signal AI hardware and AI product radar for operators, founders, CTOs, and product teams. Focus on commercial product signals, not generic AI news.

Use this skill for:

- Daily AI hardware/product trend reports.
- Kickstarter, GitHub, YouTube, X/Twitter, and Amazon TOP lists.
- AI companion, robotics, edge AI, smart devices, AI toys, wearables, AI cameras, AI audio, AI NAS, developer hardware, and agentic hardware opportunities.
- Product opportunity notes for aiwei.ai or similar AI hardware/platform companies.

## Core Workflow

1. Define the window.
   - Default: last 24 hours for daily reports.
   - Expand to 7-30 days only when a source has too little fresh signal.

2. Collect candidates by source.
   - Kickstarter: hot, new, fastest-funded AI hardware and tech hardware campaigns.
   - GitHub: trending or fast-star-gaining AI repos, preferably through GitHub Trending, OSSInsight, or Horizon.
   - YouTube: recent or hot videos about AI startups, AI products, AI hardware, AI Agents, product launches, and commercialization.
   - X/Twitter: public posts, product announcements, founder/operator posts, robotics/edge AI company updates, and community-discussed launches.
   - Amazon: Best Sellers, New Releases, Movers and Shakers, high-review or fast-rising AI hardware and smart-device products.

3. Verify evidence.
   - Every selected item must have a clickable source URL.
   - Include visible public metrics when available: funding, backers, remaining days, stars, star gain, release date, views, likes, reposts, ranking, rating, reviews, price, launch status, or media/community references.
   - If direct metrics are not visible, state the proxy signal and avoid overclaiming.

4. Deduplicate.
   - Do not repeat items already recommended in the current automation/thread/history.
   - A repeated item is allowed only if there is a material update, such as launch, funding jump, major release, viral post, new Amazon ranking, or strategic partnership. Mark it as "major update".

5. Score and rank.
   - Rank each source independently.
   - Prefer items that combine clear public traction, product novelty, AI hardware relevance, and commercial learnings.
   - Use `references/ranking-rubric.md` when a more explicit scoring pass is useful.

6. Synthesize for the operator.
   - Explain why the item matters now.
   - Add a concrete product, market, or go-to-market implication.
   - For aiwei.ai, connect findings to edge AI, Qualcomm ecosystem fit, companion robotics, AI hardware platformization, FDE/co-creation, or personal IP topics when relevant.

## Horizon Integration

Use Horizon when available for GitHub/OSSInsight, X/Twitter, RSS, Reddit, Hacker News, deduplication, scoring, enrichment, and summarization.

Recommended local path on Nan Ge's Windows machine:

```powershell
D:\00aiwei\tools\Horizon
```

Useful checks:

```powershell
uv run horizon --help
```

Horizon cannot natively cover Kickstarter, Amazon, or YouTube. For those sources, use live web search/browsing and apply the same deduplication, ranking, and evidence standards.

If Horizon AI scoring or X/Twitter scraping is blocked by a missing configured provider key such as `MINIMAX_API_KEY`, missing `APIFY_TOKEN`, or missing cookies, continue with web verification and label the method as Horizon-style filtering rather than a native Horizon run.

## Output Format

Use this structure for the daily radar:

```markdown
## Kickstarter TOP 3
- [Name](URL): metric. Why it ranked. aiwei.ai/product implication.

## GitHub TOP 3
- [owner/repo](URL): stars/star-gain signal. Core use. Why it matters.

## YouTube TOP 3
- [Title](URL): channel, date, views/heat signal. Why to watch.

## X / Twitter TOP 3
- [Account or event](URL): heat signal. Why it matters. Product implication.

## Amazon TOP 3
- [Product](URL): rank/rating/reviews/price signal. Why it ranked. Product implication.

## 3 Actions for Nan Ge
- aiwei.ai opportunity:
- Personal IP topic:
- Product/technology judgment:
```

Keep the report concise, evidence-backed, and operator-oriented.

## Quality Bar

- Prefer AI hardware and AI product commercialization signals over broad AI news.
- Reject pure crypto, generic marketing courses, unrelated software, weak affiliate pages, and items without public evidence.
- Avoid copying source text. Summarize and link.
- Be explicit about uncertainty and metric freshness.
- Use Chinese for Nan Ge's daily report unless the user asks otherwise.
