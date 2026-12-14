---
dr_id: DR26-12-11-MAYAK-02
title: "Why obsidian-second-brain reached ~5,600 stars: growth teardown and playbook"
date: 2026-12-11
lang: en
source: Palo Alto AI Research Lab — deep research programme
---

# Insight (DR DR26-12-11-MAYAK-02): Why obsidian-second-brain reached ~5,600 stars: growth teardown and playbook

> What drove the GitHub star growth of eugeniughelbur/obsidian-second-brain to ~5,600, and which tactics a lab with three sub-50-star repos can copy in two weeks.

## Ключевые выводы
- Main traffic source was X/Twitter: the author's own GitHub Insights (2026-05-10, 1,024 stars, 99 forks, 1,374 unique cloners, 5,910 unique visitors in 14 days) name Twitter top referrer 'by a wide margin' and Google second. No Hacker News, Reddit, Product Hunt or GitHub Trending appearance was found (absence is not proof).
- Biggest visible spike was a curator post by @tom_doerr on 2026-05-31 (680 likes, 1,023 bookmarks); stars went ~1,024 -> ~2,407 between 05-10 and 05-31 (~66/day vs ~22/day before). Attribution is circumstantial, hypothesis-level, with no daily stargazer data.
- Timing: repo went public 2026-03-24, 11 days before Karpathy's 'LLM Wiki' gist (2026-04-04), and positions itself as an evolution of it, with a comparison table and the topic karpathy-llm-wiki. The niche leader claude-obsidian (17.1k stars, same hook, near-identical topics) suggests the wave lifted everyone.
- Growth then settled into a long tail: ~14/day in June (2,824 stars on 06-30), ~7/day late Sep to mid Oct (4,736 total), ~15/day Oct to Dec; 5.2k on 2026-11-06, ~5.6k / 683 forks in Dec 2026 (v0.21.0). Rates are the report's own interpolation.
- Strong packaging and SEO/GEO machine: README first screen has banner, platform badges, GIF, 'start with three commands', Karpathy comparison table and an FAQ phrased as search queries; 20 topics, llms.txt, CITATION.cff, 5-language GitHub Pages docs; repo name equals the search phrase 'obsidian second brain'.
- Conversion mechanics: an explicit 'star the repo, it is how other people find it' line and an in-tool star prompt once per machine (on setup, clean health check, or day 7 of use; off via OBSIDIAN_NO_STAR_PROMPT=1). Effect is unmeasured. Installs via /plugin marketplace add, npx skills add and curl; listed on skills.sh, skillsllm, claudepluginhub, skillcritic, context7, deepwiki, devsly, awesome-llm-wiki.
- Content engine: Substack The AI Operator (>1,000 subscribers; posts on Tuesday/Thursday), every post carries a running star count and links the repo; the author self-reports 24% click-to-repo conversion from Substack readers. Monetization is indirect (Substack, Sponsors, consulting), nothing sold via the repo. Author is Eugeniu Ghelbur, AI Automation Engineer at Single Grain.
- Release and contributor funnel: ~21 minor versions in ~8.5 months with named releases, release PRs crediting contributors inline, Claude co-authored commits, 763-test CI, 'close to 50' contributors (self-claimed), issue #171 'own a platform build' and pinned good-first-issue #163 (i18n). Judged strong for product quality and forks (683), weak for stars.
- Code differentiators (8-platform adapter build, Crew shared logbook, write-time validation hook, reconcile, retrieval eval) are real but not the main growth cause; MCP server and ~48 commands are table stakes or mixed. Weak spots: skillcritic recommends only with caveats, Mondoo rates the skill high risk (prompt injection via /obsidian-ingest), and his benchmark admits Obsidian's official AI Connectors scored 18/20 vs 17/20.
- claude-obsidian (~3x stars) differs mainly by GitHub Trending exposure (5 days, best #4 on 2026-08-26; Trendshift #14 Python Repository of the Day) and a Skool community funnel; obsidian-second-brain has no Trending evidence.

## Рекомендации / решения
- Add an opt-in once-per-machine star prompt after a success moment (setup, first recall, day 7) with an env-var off switch and no telemetry, plus a README star line (~1 day).
- Package for one-command install (.claude-plugin marketplace manifest, npx skills add / SKILL.md, curl) and list on skills.sh, claudepluginhub, skillsllm, context7, deepwiki, awesome-llm-wiki, hashgraph awesome-ai-plugins (~2-3 days).
- Rebuild each README first screen to his template: banner, badges, one-sentence problem, 10-second GIF, 'start with three commands', comparison table vs Karpathy LLM Wiki / claude-mem / basic-memory, search-query FAQ, 15-20 topics, llms.txt, GitHub Pages (~2 days).
- Engineer one curator moment on X: one-line framing plus visual card per repo, pitched with a working demo to dev-tool curator accounts; highest variance, potentially largest lift (~2-3 days).
- Use the existing relationship: the lab owns his codex-cli build and has 9 merged PRs; ask for a listing in ECOSYSTEM.md, ensure the handle is in OWNERS.md and release notes, and make each lab repo do something his lacks (sqlite-graph-memory as backend, vault-recall as retrieval layer, second-brain-starter-kit as beginner on-ramp).
- Start a weekly numbers-first content cadence (benchmarks, dated metrics, recall@k on a public vault), always ending with repo links and star counts (~4 h/week).
- Open low-cost contributor on-ramps: one pinned file-and-line-scoped good-first-issue per repo and an OWNERS-style 'own a platform' table; low direct star impact but compounds via credits and forks. Consider consolidating the three repos behind one flagship name (hypothesis, no direct evidence).

## Сущности
- **Люди:** Eugeniu Ghelbur, Andrej Karpathy, @tom_doerr, Kevin Liu, @tonydzi, @jeonpapa
- **Компании:** Single Grain, Anthropic, Mondoo, Trendshift, Skool
- **Продукты/инструменты:** obsidian-second-brain, claude-obsidian, claude-mem, basic-memory, mem0, cognee, Karpathy LLM Wiki, The AI Operator (Substack), Claude Code plugin marketplace, npx skills add, skills.sh, skillsllm, claudepluginhub, skillcritic, context7, deepwiki, devsly, awesome-claude-code, awesome-ai-plugins, star-history.com, Crew, Obsidian, Codex CLI, Gemini CLI, Grok Bot, OpenCode

## Открытые вопросы
- No daily stargazer timestamps were obtained (star-history, GitHub API, OSSInsight), so attribution of spikes after 2026-05-31 is weak.
- Hacker News, Reddit, Product Hunt, YouTube and newsletter coverage unverified (hn.algolia.com blocked; only 18 web searches against a 30-search requirement).
- Actual effect of the in-tool star prompt and README star ask is unmeasured.
- Self-reported figures (24% Substack conversion, referrer ranking, ~50 contributors, LinkedIn praise) are unverified; X/LinkedIn follower counts are login-walled.
- Files not opened directly (OWNERS.md, build.sh, llms.txt, Pages site, Discussions, contributors graph); PR response times and external-contributor share not computed.
- Star counts differ across snapshots (5.2k vs 5.6k) and the Karpathy gist date is stated inconsistently (one author post says 2026-02, independent sources say 2026-04-04).
- Whether consolidating three repos behind one flagship name concentrates stars has no direct evidence.

## Источник
- DR-ID `DR26-12-11-MAYAK-02` · реестр _DR-Registry
- оригинал: «внутренний путь лаборатории»

## Связано
- GitHub star growth playbook
- X/Twitter curator amplification
- Karpathy LLM Wiki
- AI agent memory tools
- SEO/GEO for repos
- Claude Code plugin marketplace and skills directories
- README first-screen conversion
- Contributor on-ramps and good first issues

## 🤔 Факт-линт (dr_fact_lint)
<!-- авто-секция dr_fact_lint.py: перезаписывается при каждом прогоне, при разборе вырезается -->
Проверено 2026-12-12 через gh: 4 ссылок · ✅ 0 · ⚠️ 0 · ❓ 0 · ⚪ 4 · 🤷 0.

> ⚠️ Поправка судьи 13.12: «2 407 звёзд к 31.05» опровергнуто в insight-DR-DR26-12-11-MAYAK-01-причины-5-640-звёзд-у-obsidian-second-brain-и-план (архив: 1 672 на 01.06). См. hub-DR-judge-20261213-osb-stars-and-private-data.
