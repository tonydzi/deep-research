---
dr_id: DR26-12-11-MAYAK-04
title: "Why obsidian-second-brain grew to ~5,640 GitHub stars (Mar–Dec 2026)"
date: 2026-12-11
lang: en
source: Palo Alto AI Research Lab — deep research programme
---

# Insight (DR DR26-12-11-MAYAK-04): Why obsidian-second-brain grew to ~5,640 GitHub stars (Mar–Dec 2026)

> What drove the growth of eugeniughelbur/obsidian-second-brain from creation on 2026-03-24 to ~5,640 stars and 684 forks by 2026-12-11, and what a small lab can copy in two weeks.

## Ключевые выводы
- Growth was driven mainly by building in public with exact dated numbers (stars, clones, visitors) plus a modest Substack (1,000+ readers, 3 posts/week) and a small X following (~426). The repo is the free product and the newsletter is the funnel. This was rated the strongest driver.
- Early timeline: 4 stars after 12 days, then about 11 a day 'until i made it findable'. By 2026-05-10 it had 1,024 stars, 1,374 unique clones over the prior 2 weeks and 5,910 unique visitors, with Twitter the top referrer and Google second.
- June 2026 was the best month (~1,335 stars). The best single day was ~378 stars on 2026-06-01, and the repo reached ~2,000 around 3 June. Later milestones: 3,000 on 2026-07-09, 4,000 on 2026-08-17, 5,000 on 2026-10-28 and ~5,640 on 2026-12-11. All of these are author-reported. Attributing the June spike to the 'Architect' feature plus Substack and X is a hypothesis.
- Repeated inclusion in viral X 'lists of second-brain / Claude+Obsidian repos' (accounts such as @imryven, @v1lrok, @rvaniaaaa and @danikkk_wqs) was rated a strong driver of late-year stars at roughly 10–15 a day. The share of stars these lists brought in is a hypothesis.
- Positioning as an 'evolution of Karpathy's LLM Wiki' combined with a keyword-rich repo name and dense topics (karpathy-llm-wiki, claude-code, second-brain, agent-memory, etc.). The README opens with the pain 'Claude forgets you when a chat ends', a comparison table and a Before/After table. The author says he built the repo 9 days before Karpathy's wiki post.
- The install is a one-liner through the Claude Code plugin marketplace. One source tree is compiled for 8 agent platforms (Claude Code, Codex, Grok Bot, Cursor, Gemini, etc.) via adapters and scripts/build.sh. The repo has ~48–53 slash commands and an llms.txt.
- Contributor funnel: releases every 1–3 weeks (v0.21.0 'The Idle Save' on 2026-12-05), good-first-issue labels with file/line pointers, pinned issues (#163 i18n, #171 platform ownership) and adapters/OWNERS.md, where codex-cli is owned by Palo-Alto-AI-Research-Lab. About 50 external people shipped fixes.
- Real code differentiators: Crew (a shared logbook across agents that works without Obsidian), a self-rewriting and contradiction-reconciling notes loop, scheduled maintenance agents, key-less research with a retrieval eval, and undo checkpoints. Plain Markdown, plugin install, slash commands, ingest, semantic search and MCP are table stakes by 2026.
- The niche is crowded and simpler rivals grew faster: AgriciDaniel/claude-obsidian (~17k stars), claude-mem (an order of magnitude larger, but a session observer rather than an Obsidian vault) and basic-memory, mem0 and cognee in adjacent slots. The report's searches found no Hacker News front-page hit and no Product Hunt launch for this repo. That search covered only hn.algolia.com and news.ycombinator.com queries plus a few Product Hunt and hunted.space pages. It does not show that none existed. The author's denial of paid promotion and star swaps is his own statement and was not independently checked.

## Рекомендации / решения
- Rewrite the README first screen. Lead with the pain and a one-line install, add an explicit comparison table against Karpathy's wiki, claude-obsidian and basic-memory, and add every relevant GitHub topic. Expected effect: high.
- Publish a dated origin or growth story on your own site, Substack or X with exact star, clone and visitor numbers, even if they are small, plus 'what we learned'. Expected effect: high.
- Get into the viral X 'second-brain repos' list format. Find recent list-makers and reply with a clean one-liner and the repo link, or publish your own short list that includes your repos. Expected effect: high.
- Make a Claude Code plugin marketplace entry with an install as simple as the one-liner. Expected effect: medium to high.
- Open a contributor funnel: 5–10 precise good-first issues and an OWNERS-style file for multi-tool adapters. Expected effect: medium.
- Tag at least one release in the next two weeks and announce 'what's new' on X with numbers, keeping a public changelog. Expected effect: medium.
- Add a small public benchmark, retrieval eval or before/after demo that shows the differentiating behavior. Expected effect: medium.
- Keep all public numbers truthful: the report treats honest, dated numbers as the credibility engine.

## Сущности
- **Люди:** Eugeniu Ghelbur (@eugeniu_ghelbur), Andrej Karpathy, @imryven, @v1lrok, @rvaniaaaa, @danikkk_wqs, @internetvin, @gregisenberg, kepano (Obsidian CEO), AgriciDaniel, thedotmack
- **Компании:** Palo-Alto-AI-Research-Lab, The AI Operator (Substack), Anthropic, Obsidian, Hacker News, Product Hunt
- **Продукты/инструменты:** obsidian-second-brain, Karpathy LLM Wiki, Claude Code, Codex, Grok Bot, Cursor, Gemini, claude-obsidian, claude-mem, basic-memory, mem0, cognee, Crew, Claude Code plugin marketplace, MCP, llms.txt, Substack, trendshift.io, star-history.com

## Открытые вопросы
- Exact daily star graphs and which individual spikes came from which channel; only the author's milestones are available.
- Share of stars from GitHub Trending vs organic search vs X lists vs Substack; the author named X as top early referrer and Google second.
- Whether any Hacker News or Product Hunt submission for this repo materially mattered. The report's searches found none, but their coverage was limited (see key findings).
- Whether the June 2026 spike came from the Architect feature plus content, as hypothesized.
- Whether a material share of later stars came from inclusion in viral X lists, as hypothesized.
- Size and impact of any YouTube or podcast appearances.
- Independent user sentiment beyond GitHub issues and directory summaries, and current follower counts on LinkedIn and YouTube.

## Источник
- DR-ID `DR26-12-11-MAYAK-04` · реестр _DR-Registry
- оригинал: «внутренний путь лаборатории»

## Связано
- building in public
- GitHub star growth
- README first-screen conversion
- topic and SEO optimization
- Claude Code plugin marketplace
- viral X repo lists
- Karpathy LLM Wiki
- multi-agent shared memory

## 🤔 Факт-линт (dr_fact_lint)
<!-- авто-секция dr_fact_lint.py: перезаписывается при каждом прогоне, при разборе вырезается -->
Проверено 2026-12-12 через gh: 2 ссылок · ✅ 0 · ⚠️ 0 · ❓ 0 · ⚪ 2 · 🤷 0.
