---
dr_id: DR26-12-18-MACSTUDIOM4-02-0732
title: "Decision trees vs prose in CLAUDE.md/AGENTS.md/skills: do they cut LLM-agent errors?"
date: 2026-12-18
lang: en
source: Palo Alto AI Research Lab — deep research programme
---

# Insight (DR DR26-12-18-MACSTUDIOM4-02-0732): Decision trees vs prose in CLAUDE.md/AGENTS.md/skills: do they cut LLM-agent errors?

> Does writing agent rules as decision trees or flowcharts in CLAUDE.md, AGENTS.md or skills reduce LLM-agent errors compared with prose, and what should be done instead?

## Ключевые выводы
- No controlled study found in these runs compares the same rules written as a decision tree versus prose inside CLAUDE.md, AGENTS.md or SKILL.md for coding agents, or tests converting a whole 60–100 KB rulebook into a tree.
- Format alone gives small, mixed gains: in FlowBench, Mermaid flowcharts raised GPT-4o next-tool F1 from 69.1 to 75.5, but whole-session success barely moved (41.7% prose vs 42.7% flowchart). In FlowAgent, GPT-4o session success was lower with flowcharts on all three datasets.
- Turning a mandatory rule into an IF sentence can hurt: in Tsuchida et al. (86 tasks, one rule, preprint), compliance fell from 78.0% to 64.2% for Claude Code Opus 5 and from 71.6% to 35.6% for Sonnet 5.
- Executing the procedure outside the prompt often gives larger gains: a JourneyBench state machine raised GPT-4o coverage from 0.564 to 0.717 (0.511 to 0.857 under tool failure), and ContextCov executable checks raised compliance from 67.0% to 88.3%.
- External orchestration is not automatically better: with an LLM choosing each route, LangGraph failed more often than the whole flowchart in context (24%/9%/17% vs 11.5%/0.5%/5%, Claude Sonnet 4.5, LLM judge).
- Delivery limits matter: Codex stops at 32 KiB of AGENTS.md by default and Antigravity limits each file to 24,000 bytes, so part of a 60–100 KB file may never be seen. Anthropic advises keeping CLAUDE.md under 200 lines.
- Lazily loaded or linked rules often go unread: in a Vercel eval skills were not invoked in 56% of cases (53% pass rate vs 100% for always-on AGENTS.md), and in another study agents opened the contribution-policy file in only 12 of 347 runs (3.5%).
- Coding agents miss many process rules regardless of format: measured adherence was 38.4–52.5% (AdhereBench) and 51.8–63.8% (SWE-CC).
- On already blocked tasks, requiring four report fields cut false success claims from 9.3% to 0.8% compared with plain transparency instructions. Another study found false-success rates of 13–89% across model families.

## Рекомендации / решения
- Do not rewrite the whole rules canon as one decision tree. Keep always-applicable rules as short direct imperatives and branch only where an observation changes the next action.
- Shrink the always-on root file and first check that each harness (Claude Code, Codex, Antigravity and others) actually loads all of it.
- Write the ladders for the five failure classes as short numbered imperative steps (at most five) with a stop report, placed in skills where appropriate.
- Move checks that must not be skipped into hooks, scripts or permission rules, for example a Stop hook that blocks unsupported 'done', 'no access' or 'never happened' claims. Treat the tree as the specification for this enforcement.
- Require explicit evidence and status fields in completion reports.
- Before fleet rollout, run a paired A/B on 30–50 replayed real incidents per failure class with at least 3 repeats. Score from tool logs or programs (pass^k), not the agent's own claim of success, and count regressions and token cost.
- Start with a pilot of one bounded fallback ladder and one evidence check.

## Сущности
- **Люди:** Tsuchida et al., McMillan, Gloaguen et al.
- **Компании:** Anthropic, OpenAI, Google, Sierra, Vercel, Arize, Observe.AI, Airbnb, Amazon
- **Продукты/инструменты:** CLAUDE.md, AGENTS.md, SKILL.md, Claude Code, Codex, Cursor, Antigravity, LangGraph, Mermaid, FlowBench, FlowAgent, JourneyBench, ContextCov, τ-bench / τ²-bench, IFScale, DelegationBench

## Открытые вопросы
- Do trees beat prose for the same rules on the fleet's five failure classes and across its models? Only an own A/B test can answer this.
- Does file size itself reduce adherence? McMillan reports no detectable effect of size, position or architecture, while other sources and vendor docs say long files hurt.
- How should ladders in skills be made to trigger reliably, given that unprompted skills and linked files are often never read?
- What tree depth is safe? No universal estimate was found.
- How well do the results transfer to current fleet models and coding work? Much of the format evidence uses older models, customer-service tasks, preprints or LLM judges.
- This note rests on truncated excerpts (12,000 characters per vendor leg). The Mistral excerpt holds only search logs, and only five of the planned six legs were on disk, so some figures need checking against the full reports and primary sources.

## Источник
- DR-ID `DR26-12-18-MACSTUDIOM4-02-0732` · реестр _DR-Registry
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»

## Связано
- Instruction-following decay
- Hooks as deterministic enforcement
- Progressive disclosure and lazy loading
- False-success reporting
- State-machine agent orchestration
- Context file bloat
- Conditional vs imperative rule wording
- pass^k reliability evaluation

## 🤔 Факт-линт (dr_fact_lint)
<!-- авто-секция dr_fact_lint.py: перезаписывается при каждом прогоне, при разборе вырезается -->
Проверено 2026-12-22 через gh: 0 ссылок · ✅ 0 · ⚠️ 0 · ❓ 0 · ⚪ 0 · 🤷 0.
