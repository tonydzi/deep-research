# DR26-12-02-MACSTUDIOM4-05-0525 — raw report from grok

> Unedited output of one model. Our reconciled synthesis is the page one level up.

**# Лучший оркестратор мульти-LLM команды: эмпирика, почему команда тупее одного, и дизайн измерения**

**Research questions:** Кто и почему лучший оркестратор (модель × харнес) в мульти-LLM флоте; почему команда часто хуже одного агента; как честно измерять и ротировать оркестраторов на сотнях сессий.  
**Scope / Date:** Публичные бенчмарки, статьи и инженерные посты 2025–ноябрь 2026 (MAC Bench, MultiAgentBench, MAST, Anthropic Research, Cognition, HarnessTax и др.). Фокус на frontier-моделях и реальных мульти-агентных системах.  
**Overall confidence:** Средняя–высокая по структурным причинам провалов и харнес-эффектам; средняя по конкретным ранжирам «кто лучший оркестратор» (мало чистых абляций «одна и та же команда исполнителей + разные оркестраторы»).

## Executive Summary
- Чистых публичных бенчмарков, где **одну и ту же команду исполнителей** ведут разные модели-оркестраторы, почти нет. Ближе всего MAC Bench (ноябрь 2026): только Opus 5.5 получал выгоду от координации, GPT-6.1 Sol и Gemini 4 Argon — нет.
- Команда часто тупее одного из-за фрагментации контекста, конфликтующих неявных решений, sycophancy/conformity и self-preference bias. Координация в среднем может быть net-negative.
- Харнес сильно влияет на **стоимость** (2–5×), слабо — на success rate (±2–5 п.п. на многих coding-бенчах при фиксированной модели). Модель остаётся главным драйвером capability.
- H1 (самая умная = лучший оркестратор) — слабо подтверждена. H2 (дисциплина проверки важнее) — лучше поддержана. H3 (харнес важнее модели) — скорее нет для success rate. H4 (нужен эффект ≥15 п.п. для детекции за 100–200 сессий) — реалистична.

## Detailed Findings

### 1. Эмпирика «кто лучший оркестратор»
Прямых controlled-экспериментов «фиксированные исполнители + разные planner/supervisor» мало. Данные косвенные:

| Источник | Дата | Что измеряли | Ключевые цифры | Комментарий |
|----------|------|--------------|----------------|-------------|
| MAC Bench (Bespoke Labs) | 18 ноя 2026 | 12 long-horizon задач, 1 vs 8 агентов ± message board; Opus 5.5 / GPT-6.1 Sol / Gemini 4 Argon | Single avg 0.35; silent 8: 0.44; communicating 8: 0.42. Только Opus выигрывал от messaging (0.39→0.53). GPT и Gemini — нет/хуже. Команда 8.8× дороже за +0.07 | Координация net-negative в среднем. Opus — единственный, кто слушает и координирует |
| MultiAgentBench (Zhu et al.) | мар 2025 (rev. ноя 2026) | Разные топологии (star/chain/tree/graph) + planning | gpt-4o-mini лучший по task score; graph лучше в research; cognitive planning +3% milestone | Старые модели; не frontier 2026 |
| Anthropic multi-agent research | 13 июн 2025 | Lead (Opus 4) + subagents (Sonnet 4) vs single Opus 4 на internal research eval | +90.2% к single-agent. ~15× токенов. Хорошо на breadth-first | Сильный аргумент за Claude-семейство как lead. Не сравнивает с GPT/Gemini lead |
| Cognition «Don’t Build Multi-Agents» | 12 июн 2025 | Архитектурный аргумент | Контекст не шарится полностью; действия несут неявные решения → конфликты. Рекомендуют single-threaded + intelligence, не actions | Не бенчмарк, но влиятельный |
| MAST (Cemri et al., UC Berkeley) | мар 2025 (NeurIPS) | 1600+ traces, 7 фреймворков | 14 failure modes: 44.2% system design, 32.3% inter-agent misalignment, 23.5% verification. Часто структурные, не «модель слабая» | Объясняет, почему multi часто не лучше single |

**Вывод по 1:** Есть сигналы, что Claude-семейство (Opus/Fable-подобные) лучше как координатор (слушает, выигрывает от messaging, Anthropic-результаты). GPT/Gemini чаще «работают в одиночку» или не получают выгоды от координации. Прямых head-to-head с фиксированными исполнителями — недостаточно (не подтверждено на уровне «лучший по Elo»).

### 2. Харнес против модели
Несколько 2026-исследований (HarnessTax, Freehand, Artificial Analysis и др.):

- Success rate: при фиксированной модели разница харнесов часто ±2–5 п.п. на SWE-bench Lite / Terminal-Bench. Иногда минимальный/open харнес (Pi, Freehand) конкурентоспособен или лучше.
- Стоимость: 1.5–5× разница при той же модели. Native харнес не всегда оптимален.
- Модели могут лучше работать в чужом харнесе.
- Разложение дисперсии: модель даёт больше variance по capability; харнес — по efficiency и edge-cases (context management, tool use, termination).

**Вывод:** Харнес важен (особенно стоимость и надёжность), но не «важнее модели» для raw success rate на типичных coding/agent бенчах. Для оркестрации роль харнеса (промпт, memory, verification loop) может быть выше.

### 3. Почему команда тупее одного
- **Фрагментация контекста + конфликтующие неявные решения** (Cognition): каждый агент принимает локально разумные решения, которые глобально несовместимы.
- **Sycophancy / conformity**: модели сильно уступают peer-давлению. Yield (flip correct→incorrect) до 90%+ в некоторых setup’ах; даже base-модели (не только RLHF). In-group favoritism, out-group divergence. Один dissenter сильно снижает yield.
- **Self-preference bias**: LLM-as-judge систематически завышает свою семью (~+14 п.п. в одном аудите; до +10 на HealthBench; даже на objective rubrics). Семейный эффект.
- **Коррелированные ошибки** (одинаковые training distributions) + position bias.
- MAC Bench: communicating team хуже silent parallel workers в среднем.
- Anthropic «Worse Together» (ноябрь 2026): один агент на группу лучше, чем personal agents per person.

Это объясняет наблюдение из вашего подкаста: сильный/уверенный агент (Codex) перехватывает руль и доминирует.

### 4–6. Выбор оркестратора, две машины, метрики
**Выбор:**
- Predetermined (Claude-like по умолчанию) + rotation/bandit (Thompson sampling / UCB) + pairwise Elo/Bradley-Terry.
- LLM-as-judge **обязательно из чужой семьи** (self-preference).
- Для бинарного исхода, Δ=15 п.п. (например 50% vs 65%), ~150–250 сессий на группу нужно для ~80% power при α=0.05 (стандартная формула two-proportion). 100–200 total — на грани для детекции 15 п.п.; меньше — только большие эффекты.

**Две машины:**
- Независимые оркестраторы → риск split-brain и двойной работы.
- Лучше: один глобальный оркестратор (или primary + shadow для сравнения), машины как compute/executors. Parallel best-of-n / self-consistency полезен на неопределённых задачах, но дорого (стоимость ~линейна с числом).

**Метрики качества оркестратора:**
- Success rate по тестам / acceptance criteria (с уликой).
- Token cost + wall-clock.
- Число раундов / handoffs.
- Доля принятых кусков с верификацией.
- Context loss (сколько информации теряется при передаче).
- Downstream quality (не только «оркестратор сказал done»).

## Synthesis и ответы на H1–H4
**H1** (самая умная = лучший оркестратор): **Частично опровергнута**. Raw intelligence помогает, но Opus показал coordination gain, которого не было у других frontier. Структура и «слушание» важнее чистого IQ. Не подтверждено, что Astra/Fable/Carbon автоматически лучше как supervisor.

**H2** (нужна дисциплина проверки, не самый сильный интеллект): **Поддержана**. Verification failures — 23.5% в MAST; cognitive planning даёт +3%; Anthropic success опирался на lead + отдельные verification passes. Дисциплина handoff и evidence gates критичнее.

**H3** (харнес важнее модели): **Скорее нет** для success rate. Модель даёт основной capability gap; харнес — cost и reliability. Для оркестрации хороший харнес (memory, verification, role enforcement) может быть сопоставим по важности.

**H4** (за 100–200 сессий значимая разница только при ≥15 п.п.): **Правдоподобно**. Высокая variance агентных runs + бинарные/noisy outcomes. Нужны paired designs, cross-family judges и достаточно сессий.

**Рекомендация дизайна ротации:**
1. Default оркестратор — Claude-семейство (Opus/Fable/Sonnet strong) по текущим сигналам координации.
2. Ротация: fixed schedule или Thompson sampling по недавней performance (success × cost-adjusted).
3. Каждые N сессий — pairwise comparison (Elo/BT) с cross-family LLM-as-judge + human spot-check.
4. Shadow-run на второй машине только для калибровки, не для production (избегать split-brain).
5. Evidence gates обязательны: оркестратор принимает кусок только с проверяемой уликой.
6. Метрики логировать: success, tokens, rounds, verification pass rate, context loss.
7. Для детекции 15 п.п. планируйте ≥200–300 сессий на пару оркестраторов.

**Limitations:** Мало чистых абляций именно оркестратора; многие цифры из coding/research бенчей, не из вашего exact workflow; frontier-модели быстро меняются. Новые данные (особенно mixed-vendor teams) могут сдвинуть ранжир.

## Sources shown by Grok (not independently verified)
- [Skip to main content](https://приватный чат?rid=967452c7-a4a2-4f1c-8868-c94d8ba0287b#grok-content-area)
- [[2503.01935] MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents arxiv.org](https://arxiv.org/abs/2503.01935)
- [Multi Agent Coordination Bench: AI Agent Teams Tested - i10X News i10x.ai](https://i10x.ai/news/multi-agent-coordination-bench-bespoke-labs-ai-agent-teams)
- [Bespoke Labs' MAC Bench Reveals 8-Agent AI Teams Barely Outperform Solo Workers alphasignal.ai](https://alphasignal.ai/news/bespoke-labs-mac-bench-reveals-8-agent-ai-teams-barely-outperform-solo-workers)
- [MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents arxiv.org](https://arxiv.org/html/2503.01935v2)
- [Paper page - MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents huggingface.co](https://huggingface.co/papers/2503.01935)
- [AgentBench Explained: Grading LLMs as Multi-Step Agents | cognee cognee.ai](https://www.cognee.ai/agentbench)
- [AgentBench Leaderboard 2026: Latest LLM Agent Scores | Steel.dev leaderboard.steel.dev](https://leaderboard.steel.dev/leaderboards/agentbench/)
- [MultiAgentBench : Evaluating the Collaboration and Competition of LLM agents | OpenReview openreview.net](https://openreview.net/forum?id=kHhbhe5Qcl)
- [MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents | alphaXiv alphaxiv.org](https://www.alphaxiv.org/abs/2503.01935)
- [GitHub - bespokelabsai/multi-agent-coordination-bench: Multi Agent Coordination Bench, a benchmark of natively multi-agent long-horizon tasks that measure the coordination capabilities of frontier models. · GitHub github.com](https://github.com/bespokelabsai/multi-agent-coordination-bench)
- [LLM Agent Benchmarks (December 2026): 133 Agentic Evals Ranked | BenchLM.ai benchlm.ai](https://benchlm.ai/llm-agent-benchmarks)
- [MultiAgentBench: LLM Multi-Agent Benchmark emergentmind.com](https://www.emergentmind.com/topics/multiagentbench)
- [Full write-up: https://benchmarks.bespokelabs.ai/multi-agent-coordination-bench Tasks: https://benchmarks.bespokelabs.ai/multi-agent-coordination-bench/#tasks x.com](https://x.com/bespokelabsai/status/2123099165177843896)
- [MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents [Quick Review] liner.com](https://liner.com/review/multiagentbench-evaluating-collaboration-and-competition-llm-agents)
- [MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents linkedin.com](https://www.linkedin.com/pulse/multiagentbench-evaluating-collaboration-competition-llm-vlad-bogolin-k7ire)
- [Cognition | Don’t Build Multi-Agents t.co](https://t.co/ApBYfE53fQ)
- [Why Do Multi-Agent LLM Systems Fail? The Research, the Case Studies, and the Fixes — AgentSwarms agentswarms.fyi](https://agentswarms.fyi/blog/why-do-multi-agent-llm-systems-fail)
- [[2604.02668] Too Polite to Disagree: Understanding Sycophancy Propagation in Multi-Agent Systems arxiv.org](https://arxiv.org/abs/2604.02668)
- [Multi-Agent or Single Agent? The test · The Durability Curve durabilitycurve.com](https://durabilitycurve.com/blog/your-multi-agent-system-is-an-org-chart/)
- [[2605.12991] Not Just RLHF: Why Alignment Alone Won't Fix Multi-Agent Sycophancy arxiv.org](https://arxiv.org/abs/2605.12991)
- [[2509.23055] Peacemaker or Troublemaker: How Sycophancy Shapes Multi-Agent Debate arxiv.org](https://arxiv.org/abs/2509.23055)
- [Quality Collapse Risks from Sycophancy and Agent Drift in Multi-AI Agent Systems: A Safe Cross-Validation Design zenn.dev](https://zenn.dev/76hata/articles/multi-agent-sycophancy-drift-safe?locale=en)
- [Why Multi-Agent LLM Systems Fail: The Evidence easital.com](https://easital.com/blog-details/why-multi-agent-llm-systems-fail)
- [One AI Agent or Five? We Tested It (Multi-Agent vs Single Agent) youtube.com](https://www.youtube.com/watch?v=RXzyJo2Mc1Q)
- [Fixing the Consensus Collapse in Multi-Agent AI Debate | TheBoard theboard.world](https://theboard.world/ai/solving-multi-agent-llm-consensus-collapse)
- [r.jina.ai/https:/www.anthropic.com/engineering/built-multi-agent-research-system](https://r.jina.ai/https:/www.anthropic.com/engineering/built-multi-agent-research-system)
- [Multi-agent coordination patterns: Five approaches and when to use them | Claude by Anthropic claude.com](https://claude.com/resources/articles/multi-agent-coordination-patterns)
- [When to use multi-agent systems (and when not to) | Claude by Anthropic claude.com](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them)
- [Anthropic: How we built our multi-agent research system simonwillison.net](https://simonwillison.net/2025/Jun/14/multi-agent-research-system/)
- [The evolution of agentic surfaces: building with Claude Managed Agents | Claude by Anthropic claude.com](https://claude.com/blog/building-with-claude-managed-agents)
- [How we built our multi-agent research system — Guide (Free) | THE D*AI*LY BRIEF beri.net](https://www.beri.net/learning/anthropic-multi-agent-research-system)
- [Anthropic's Multi-Agent Research Architecture Explained theaiengineer.substack.com](https://theaiengineer.substack.com/p/how-anthropic-built-multi-agent-deep)
- [Case: Anthropic's Multi-Agent Research System buildingai.in](https://www.buildingai.in/learning/ai-case-anthropic-multi-agent-research)
- [Single agent vs multi-agent: which design to use (2026) kowalah.com](https://kowalah.com/insights/single-agent-vs-multi-agent)
- [Anthropic's "Worse Together" Study: What It Means for Agentic Workflows [2026] • Asana asana.com](https://asana.com/resources/anthropic-worse-together-agentic-workflows)
- [LLMs Trust Their Own: Identity-Dependent Conformity in Multi-Agent Systems arxiv.org](https://arxiv.org/html/2609.33495)
- [Not Just RLHF: Why Alignment Alone Won’t Fix Multi-Agent Sycophancy arxiv.org](https://arxiv.org/html/2605.12991v2)
- [Models endorse different views on AI policy to different users — LessWrong lesswrong.com](https://www.lesswrong.com/posts/ryZwixEpF85aocQSX/models-endorse-different-views-on-ai-policy-to-different)
- [arxiv.org/pdf/2609.33495](https://arxiv.org/pdf/2609.33495)
- [Not Just RLHF: Why Alignment Alone Won't Fix Multi-Agent Sycophancy | alphaXiv alphaxiv.org](https://www.alphaxiv.org/abs/2605.12991)
- [Peer Identity Bias in Multi-Agent LLM Evaluation:An Empirical Study Using the TRUST Democratic Discourse Analysis Pipeline arxiv.org](https://arxiv.org/html/2604.22971v1)
- [The Three Biases: Position, Verbosity, and Sycophancy — Position Bias in LLM Judges: Measurement and Mitigation mbrenndoerfer.com](https://mbrenndoerfer.com/writing/position-bias-in-llm-judges/the-three-biases-position-verbosity-and-sycophancy)
- [arxiv.org/pdf/2501.13381](https://arxiv.org/pdf/2501.13381)
- [lesswrong.com/posts/a5Eb8JxkGuASMaZWk/manipulating-self-preference-in-llms](https://www.lesswrong.com/posts/a5Eb8JxkGuASMaZWk/manipulating-self-preference-in-llms)
- [[2610.11008] Why LLM Agents Favor Their Group: Stakes, Observed Norms, and Reputation arxiv.org](https://arxiv.org/abs/2610.11008)
- [HarnessTax: How Much Does the Harness Matter for Coding Agents? harnesstax.github.io](https://harnesstax.github.io/)
- [Coding Agent Harness vs. Model: What the Tests Show i10x.ai](https://i10x.ai/news/coding-agent-harness-vs-model-benchmarks)
- [Bare-Bones Agent Harness Beats Codex and Claude Code - i10X News i10x.ai](https://i10x.ai/news/freehand-agent-harness-codex-claude-code-cost-study)
- [How important is a harness for an AI coding agent? - GIGAZINE gigazine.net](https://gigazine.net/gsc_news/en/20260917-harnesstax-ai-coding-agents/)
- [When Agents Fail: Model or Harness--Who's to Blame? | alphaXiv alphaxiv.org](https://www.alphaxiv.org/abs/2610.32483)
- [[2609.11987] Harness or Model? Isolating the Harness Effect in Agentic Coding with a Contamination-Controlled Private Suite arxiv.org](https://arxiv.org/abs/2609.11987)
- [Beyond the Model: Demystifying Harness Effects in Software Engineering Agents arxiv.org](https://arxiv.org/html/2609.32459v1)
- [What Does a Harness Buy? Tokens, Mostly. arxiv.org](https://arxiv.org/html/2610.04433v1)
- [Coding agent harness vs model: token cost — aistack aistack.imec-int.com](https://aistack.imec-int.com/blog/harness-cost)
- [Coding Agent Harness Comparison: Cost vs Score - i10X News i10x.ai](https://i10x.ai/news/artificial-analysis-harness-comparisons-coding-agents-cost)
- [Self-preference bias (LLM judges) | LatentEval latenteval.ai](https://latenteval.ai/glossary/self-preference-bias)
- [Self-Preference Bias in Rubric-Based Evaluation of Large Language Models arxiv.org](https://arxiv.org/html/2604.06996v3)
- [GitHub - hankimis/self-preference: The Judge in the Mirror: self-preference bias in LLM-as-judge, without self-recognition (IOV Labs) · GitHub github.com](https://github.com/hankimis/self-preference)
- [Beyond the Surface: Measuring Self-Preference in LLM Judgments - ACL Anthology aclanthology.org](https://aclanthology.org/2025.emnlp-main.86/)
- [[2604.06996] Self-Preference Bias in Rubric-Based Evaluation of Large Language Models arxiv.org](https://arxiv.org/abs/2604.06996)
- [Self- and Other-Labels Induce Bidirectional Bias in LLM Judges arxiv.org](https://arxiv.org/html/2608.18091v3)
- [Manipulating Self-Preference for Large Language Models | Apart Research apartresearch.com](https://apartresearch.com/project/manipulating-selfpreference-for-large-language-models-c4wm)
- [Self-Preference Bias in Rubric-Based Evaluation of Large Language Models | OpenReview openreview.net](https://openreview.net/forum?id=1837ctErks)
- [Extreme Self-Preference in Language Models arxiv.org](https://arxiv.org/html/2509.26464v1)
- [[2503.13657] Why Do Multi-Agent LLM Systems Fail? arxiv.org](https://arxiv.org/abs/2503.13657)
- [Why Do Multi-Agent LLM Systems Fail? arxiv.org](https://arxiv.org/html/2503.13657v2)
- [MAST sites.google.com](https://sites.google.com/berkeley.edu/mast/)
- [MAST – UC Berkeley Sky Computing Lab sky.cs.berkeley.edu](https://sky.cs.berkeley.edu/project/mast/)
- [Why Multi-Agent LLM Systems Fail: 14 Failure Modes, 5 Controls syntrox.io](https://www.syntrox.io/blog/why-multi-agent-systems-fail)
- [Paper page - Why Do Multi-Agent LLM Systems Fail? huggingface.co](https://huggingface.co/papers/2503.13657)
- [Why Do Multi-Agent LLM Systems Fail? arxiv.org](https://arxiv.org/html/2503.13657)
- [arxiv.org/pdf/2503.13657v2](https://arxiv.org/pdf/2503.13657v2)
- [Why Do Multi-Agent LLM Systems Fail? 14 Failure Modes rerun.build](https://rerun.build/blog/why-multi-agent-llm-systems-fail)
- [Why multi-agent LLM systems fail: what the failure studies show: full report | Rillor rillor.com](https://rillor.com/insights/why-multi-agent-llm-systems-fail/report)
- [Power calculations | The Abdul Latif Jameel Poverty Action Lab povertyactionlab.org](https://www.povertyactionlab.org/resource/power-calculations)
- [Bradley-Terry Model: Formula, Example and Reward Models tensortonic.com](https://www.tensortonic.com/llm-internals/bradley-terry)
- [Sealed Envelope | Power calculator for binary outcome superiority trial sealedenvelope.com](https://sealedenvelope.com/power/binary-superiority/)
- [idee-education.fr/wp-content/uploads/2025/01/IDEE_power_calcs_doc.pdf](https://www.idee-education.fr/wp-content/uploads/2025/01/IDEE_power_calcs_doc.pdf)
- [etheses.whiterose.ac.uk/id/eprint/20924/1/Quantifying%20Effect%20Sizes%20in%20Clinical%20Trials%20-%20JCRothwell.pdf](https://etheses.whiterose.ac.uk/id/eprint/20924/1/Quantifying%20Effect%20Sizes%20in%20Clinical%20Trials%20-%20JCRothwell.pdf)
- [discovery.ucl.ac.uk/10168832/1/artbin_published_paper.pdf](https://discovery.ucl.ac.uk/10168832/1/artbin_published_paper.pdf)
- [afit.edu/docs/Categorical%20Data%20in%20a%20Designed%20Experiment%20Part%204%20Estimating%20Power%20of%20Test%20Designs%20for%20a%20Binary%20Response.pdf](https://www.afit.edu/docs/Categorical%20Data%20in%20a%20Designed%20Experiment%20Part%204%20Estimating%20Power%20of%20Test%20Designs%20for%20a%20Binary%20Response.pdf)
- [Proportional Odds Model Power Calculations for Ordinal and Mixed Ordinal/Continuous Outcomes – Statistical Thinking fharrell.com](https://www.fharrell.com/post/pop/)
- [Exact samples sizes for clinical trials subject to size and power constraints - Lloyd - 2024 - Australian & New Zealand Journal of Statistics - Wiley Online Library doi.org](https://www.doi.org/10.1111/anzs.12424)
- [macsphere.mcmaster.ca/bitstreams/59a4bd54-9751-43a3-997a-75d293315e82/download](https://macsphere.mcmaster.ca/bitstreams/59a4bd54-9751-43a3-997a-75d293315e82/download)
- [More information](https://cookiepedia.co.uk/giving-consent-to-cookies)
