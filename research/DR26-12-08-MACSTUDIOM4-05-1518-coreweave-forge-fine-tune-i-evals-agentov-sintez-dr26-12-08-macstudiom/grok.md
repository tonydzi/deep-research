# DR26-12-08-MACSTUDIOM4-05-1518 — raw report from grok

> Unedited output of one model. Our reconciled synthesis is the page one level up.

---
source: grok.com Expert + skill deep-research (Tony Dzi; Heavy = paywall Ultra)
chat: https://приватный чат
dr_id: DR26-12-08-MACSTUDIOM4-05-1518
model_shown: grok-4
collected: 2026-12-08T23:43:54.457Z
---

**# CoreWeave Forge и fine-tune агентов — Deep Research Report (8 декабря 2026)**

**Research questions:** Продукты/цены Forge и serverless-сервисов (SFT, RL/ART/RULER, Inference, Agent Lens, W&B, OpenPipe, marimo, Arena); реальные кейсы клиентов с метриками; бизнес-причины и альтернативы; риски/ограничения.  
**Scope / Date:** Состояние на 8 декабря 2026 (вебинар Travis DePuy «Fine-Tune and Evaluate an AI Agent» сегодня). Фокус на primary-источники CoreWeave/W&B/OpenPipe + независимые.  
**Overall confidence:** Medium-High по продуктам/ценам (официальные страницы и docs); Medium по кейсам (большинство — вендорные или совместные); Low по независимой верификации performance-claims.

## Executive Summary
- **Forge** (запуск 30.09.2026) — unified loop Run → Observe (Agent Lens/Weave) → Curate → Improve (Serverless SFT/RL + Model Distillation) → Evaluate, поверх собственного GPU-cloud. Интегрирует W&B, OpenPipe (ART/RULER), marimo.  
- **Цены:** Serverless SFT и RL — $2.70/GPU-час (только active time, 64K context, public preview). Inference — per-token по каталогу моделей. Forge Free ($0) для трекинга/трассировки/eval, но Inference и Sandboxes с ~7.12.2026 требуют Pro ($60/мес + 30-дневный trial). ARIA бесплатна «limited time», Model Distillation — free в Private Preview. **Нет** подтверждённого «бесплатно до конца 2026».  
- **Кейсы:** You.com+NVIDIA+CoreWeave (Nemotron 3.5 Lightning, SFT+GRPO RL, BrowseComp 36.97% → 45.45%, −31.55% tool calls — вендор); Method (Llama 3.1 8B distillation, +57.5% head-to-head — вендор); Willow Voice (ASR + small LLM, SFT→RL scorers, независимые интервью подтверждают использование, но без жёстких before/after цифр).  
- **Отличия:** Полный loop + high-perf GPU cloud + open-source ART/RULER + Agent Lens/ARIA. Альтернативы (Together/Fireworks/Modal — больше inference/GPU; Thinking Machines Tinker — fine-tune API; OpenAI RFT — на reasoning-моделях, winding down) не дают такой же integrated post-training + observability.  
- **Риски:** Performance-цифры (1.4× / −40% RL; Agent Lens +20% detection / 10× cheaper) — только вендорные, без независимой проверки. Скрытые: inference/rollouts, storage, Weave overages. Lock-in умеренный (open formats/LoRA, но артефакты и inference на платформе). Компания несёт высокие финансовые риски (долг, концентрация).

## 1. Продукты и цены (состояние ~30.09–08.12.2026)

| Продукт | Что входит | Цена / статус | Бесплатное? | Источник / дата |
|---------|------------|---------------|-------------|-----------------|
| **Forge** | Unified AI loop (Run/Observe/Curate/Improve/Evaluate). Интеграция W&B Models, OpenPipe, marimo Notebooks, Agent Lens, ARIA, Sandboxes, Registry. | Free $0/мес (personal: tracing, evals, scorers, experiment tracking, registry). Pro от $60/мес (30-дневный trial). Enterprise custom. | Free tier есть; Pro trial 30 дней. Inference/Sandboxes на Free убраны ~7.12.2026. | https://www.coreweave.com/forge-pricing (открыто); https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement (30.09.2026) |
| **Serverless SFT** | LoRA fine-tune на curated examples (distillation, style, warmup перед RL). Автохостинг чекпоинтов на Inference. Через ART или API. | $2.70/GPU-hr (только active), 64K context. Public preview. Inference/eval отдельно. | Нет (кроме Model Distillation в preview). | https://www.coreweave.com/forge-pricing/post-training; docs.coreweave.com (окт–ноя 2026) |
| **Serverless RL (ART, RULER)** | Post-train multi-turn агентов: reward function → GRPO/LoRA. ART — open-source framework OpenPipe; RULER — relative LLM-as-judge ranking (OpenPipe, 2025). | $2.70/GPU-hr (active), 64K. Rollouts/inference отдельно. Public preview. | Нет. Вендор: ~1.4× быстрее и −40% vs self-managed H100. | Pricing page; https://www.coreweave.com/solutions/reinforcement-learning; OpenPipe acquisition (TechCrunch 3.09.2025) |
| **Serverless Inference** | OpenAI-compatible API, open-weight модели (Nemotron, DeepSeek, Qwen, GLM и др.). | Per 1M tokens (пример: DeepSeek V4.1-Flash $0.13 in / $0.59 out; Nemotron 3.5 Super VL $0.15/$0.47; cache-hit дешевле). | Не на Free plan (с 7.12.2026). Pro: $5/мес credit limited time. | https://www.coreweave.com/forge-pricing/inference-agents |
| **Agent Lens** | Observability агентов: traces, clustering failures/intents, insights → fixes. Дополняет Weave. | Включено в Forge (no extra cost при использовании Weave). Public preview. | В Free/Pro. | https://www.coreweave.com/products/coreweave-forge/agent-lens; docs (ноя 2026). Вендор: +20% critical failures, fixes 1/10 cost. |
| **W&B Weave / Models** | Tracing, evals, experiment tracking, leaderboards. Интегрировано в Forge. | Через Forge tiers + usage (Weave ingestion overage $0.10/MB Pro). | Tracing/evals в Free. | Forge pricing; docs.coreweave.com |
| **OpenPipe** | Acquired Sept 2025. ART (open-source RL), RULER, distillation migrated в Forge. | Часть Serverless SFT/RL. | ART open-source. | TechCrunch 3.09.2025; openpipe.ai/blog; CoreWeave press. |
| **marimo** | Reactive Python notebooks (open-source). CoreWeave Notebooks = marimo runtime + Sandboxes. | Open-source free. Notebooks в Forge. | Open-source бесплатно; molab preview с GPU. | marimo.io/blog (30.10.2025); CoreWeave news; docs. |
| **Arena / ARENA** | Guided evaluation workloads (fine-tune demos, inference, agents) на Forge+infra. | Для qualified enterprise teams. | Pass открыт. | https://www.coreweave.com/blog/coreweave-arena-delivers-results-welcomes-new-teams (30.09.2026) |

**Факт:** Нет публичного обещания «бесплатно до конца 2026». ARIA free «limited time», Distillation free in Private Preview, Pro 30-day trial. **Цифра вендора:** 1.4× / 40% cheaper RL — только в их материалах.

## 2. Реальные кейсы клиентов

| Клиент | Базовая модель | Метод | Метрика до → после | Кто измерял | Тип | URL / дата |
|--------|----------------|-------|---------------------|-------------|-----|------------|
| You.com + NVIDIA + CoreWeave | Nemotron 3.5 Lightning (30B-A3B) | SFT (4932 traces You.com Search + NeMo) → RL GRPO (1480 tasks, binary reward) | BrowseComp 36.97% → 45.45% (+22.94% rel.); tool calls −31.55% (168→115) | Коллаборация (CoreWeave blog) | Цифра вендора / совместный | https://www.coreweave.com/blog/post-training-at-the-frontier (22.10.2026); X CoreWeave 26.11.2026 |
| Method (ex-OpenPipe) | Llama 3.1 8B | Distillation (2024: GPT-4o outputs для bank IVR); Aug 2026: relabel GPT-5.6 + Model Distillation в Forge | Head-to-head 57.5% wins vs previous production version | CoreWeave blog | Цифра вендора | https://www.coreweave.com/blog/closing-the-loop-between-inference-and-post-training (05.10.2026) |
| Willow Voice (Willow Care) | Custom ASR (quiet/real-world audio) + small LLM post-processor | SFT → RL scorers (filler words, readability, self-corrections). Еженедельные checkpoints | Качественно: «much better grasp on text styling», weekly ships. Нет публичных % before/after | CTO Lawrence Liu (интервью); CoreWeave materials | Факт использования (независимые источники), метрики — вендор/qualitative | SiliconANGLE 08.10.2026; CoreWeave blog; Fully Connected session |
| MasterClass | Multi-agent teaching system | Weave tracing (не fine-tune weights) | Лучше insight в failure patterns, replay для тестов | CoreWeave case study | Факт (observability) | https://www.coreweave.com/resources/case-studies/how-masterclass-builds-multi-agent-ai-that-learners-can-trust |
| QA Wolf / SquadStack.ai | Агенты | Serverless RL | «Strong interest» / улучшение quality | Press release quotes | Цифра вендора (interest) | BusinessWire Oct 2025 / May 2026 |

**Отделение:** Большинство quantitative results — из CoreWeave blogs/press (вендорные). Willow подтверждён независимыми интервью (SiliconANGLE, theCUBE). Нет peer-reviewed или third-party audit цифр. MasterClass — observability, не post-training weights.

## 3. Зачем клиентам и альтернативы

**Бизнес-боль:**  
- Управление GPU-кластерами под RL/SFT (stragglers, utilization, «left it on»).  
- Разрыв между production traces и улучшением модели/агента.  
- Reliability multi-turn агентов (tool calls, multi-agent).  
- Cost/latency больших моделей → distillation в smaller open models.  
- Быстрая итерация (hot-load checkpoints, seconds vs hours).

**Альтернативы:**  
- **Together / Fireworks:** Сильнее в serverless inference и open models, иногда дешевле GPU-hr. Меньше integrated post-training + agent observability loop.  
- **Modal:** Serverless GPU, per-second. Хорош для burst, но не full AI loop + W&B-level tracking.  
- **Thinking Machines Tinker:** API для fine-tune open models (Llama/Qwen) с SFT/RL, open cookbook. Research-oriented, не enterprise agent observability.  
- **OpenAI RFT:** Reinforcement fine-tuning на reasoning models (o-series), programmable graders. Платформа winding down для новых пользователей (доступ до ~янв 2027 для существующих).

**Отличия CoreWeave:** Полный closed loop на одном стеке (собственный high-perf NVIDIA cloud + W&B + OpenPipe ART/RULER + Agent Lens/ARIA). LoRA serverless, hot-load, open formats. Позиционирование «Essential Cloud for AI» с agentic focus.  

## 4. Риски и ограничения

- **Цифры вендора без независимой проверки:** 1.4× speed / −40% cost Serverless RL; Agent Lens +20% failure detection / 10× cheaper fixes; You.com BrowseComp gains. Нет third-party benchmarks в открытых источниках.  
- **Скрытые затраты:** Training $2.70/GPU-hr только active, но rollouts/inference/eval/storage отдельно. Weave/storage overages. Pro обязателен для Inference/Sandboxes.  
- **Lock-in:** Артефакты в W&B, модели на их Inference. CoreWeave заявляет open/portable formats и free to build on any cloud/model/framework. На практике loop удобнее внутри. Зависимость от NVIDIA hardware.  
- **Компания:** Высокий долг, CapEx, историческая концентрация клиентов (Microsoft и др.). Может влиять на приоритеты/стабильность сервиса (финансовые риски из 10-K/10-Q и аналитики).  
- **Ограничения продуктов:** Serverless SFT/RL — public preview, 64K context, LoRA only. Agent Lens — public preview. Не все workflows Weave сразу в Agent Lens.

## Synthesis and Implications
Forge закрывает реальный gap «агент в проде → continuous improvement» за счёт интеграции acquisitions (W&B, OpenPipe, marimo) с GPU cloud. Для команд, уже на CoreWeave или нуждающихся в managed RL + observability, это сильно. Для pure inference или research fine-tune дешевле/проще Together/Fireworks/Modal/Tinker. Performance claims требуют собственного тестирования (ARENA или trial).  

**Confidence:** High на структуру продуктов/цен; Medium на кейсы (вендор-heavy); Low на absolute superiority без independent benchmarks.

## Limitations and Open Questions
- Не все primary pricing pages дают полный rate card всех моделей (изменения быстрые).  
- Нет публичных independent audits performance claims.  
- Реальный TCO зависит от объёма rollouts/inference.  
- Долгосрочный lock-in и data portability — требуют проверки в контракте.  
- Статус «free until end 2026» не подтверждён.

## Source Catalog (ключевые открытые)
- https://www.coreweave.com/events/fine-tune-and-evaluate-an-ai-agent (вебинар 8.12.2026)  
- https://www.coreweave.com/forge-pricing + /post-training + /inference-agents  
- https://www.coreweave.com/blog/post-training-at-the-frontier  
- https://www.coreweave.com/blog/closing-the-loop-between-inference-and-post-training  
- https://docs.coreweave.com (serverless training, Agent Lens)  
- TechCrunch OpenPipe acquisition (3.09.2025); SiliconANGLE Willow (8.10.2026); marimo.io joining CoreWeave  
- BusinessWire Serverless RL launches  

**Verification pass:** Все ключевые факты взяты с открытых страниц (workshop, pricing, blogs, docs, press). Цитаты и цифры — из указанных URL. Вендорные claims явно помечены. Противоречий по ценам/статусу не обнаружено (изменения Free plan подтверждены несколькими источниками).

## Источники (webSearchResults)
- https://www.coreweave.com/events/fine-tune-and-evaluate-an-ai-agent
- https://x.com/AvaSinclairAi_/status/2130192881025478741
- https://www.coreweave.com/events/engineered-for-agentic-ai-exploring-nvidia-vera-rubin-on-coreweave
- https://github.com/gautammanak1/ai-tech-daily/blob/main/articles/coreweave-2026-12-08.md
- https://www.youtube.com/playlist?list=PLD80i8An1OEGqqXeNZ5w0IBmeZcxpZEYL
- https://www.coreweave.com/blog/coreweave-closes-the-loop-between-training-and-inference
- https://www.coreweave.com/event-category/case-study
- https://www.coreweave.com/fully-connected-2026/on-demand
- https://www.youtube.com/watch?v=wpm6TuMGsSI
- https://wandb.ai/fully-connected/blog/agents
- https://www.youtube.com/playlist?list=PLe3XOkpXjd0I
- https://www.coreweave.com/blog/coreweave-aria-the-coding-agent-that-drives-continuous-improvement-across-the-ai-loop
- https://www.youtube.com/watch?v=vRh3PtkQOOo
- https://www.nvidia.com/en-us/on-demand/session/gtc26-s82201/
- https://www.coreweave.com/news/coreweave-closes-the-training-to-inference-gap-for-autonomous-agent-improvement
- https://www.coreweave.com/forge-pricing/post-training
- https://www.coreweave.com/forge-pricing/inference-agents
- https://docs.coreweave.com/products/post-training/serverless-training
- https://docs.coreweave.com/products/post-training/serverless-training/sft
- https://brandmediaworks.com/insights/coreweave-pricing
- https://docs.coreweave.com/products/post-training/serverless-training/rl
- https://www.usagepricing.com/blueprint/weights-biases
- https://docs.coreweave.com/products/inference/serverless/api-reference
- https://www.coreweave.com/products/coreweave-forge/serverless-sft
- https://www.youtube.com/watch?v=jzVIb-9WvdY
- https://www.coreweave.com/products/coreweave-forge/agent-lens
- https://techcrunch.com/2025/09/03/coreweave-acquires-agent-training-startup-openpipe/
- https://www.coreweave.com/blog/how-to-choose-open-models-for-coding-agents
- https://tech.yahoo.com/ai/articles/coreweave-ships-forge-gpu-compute-053114222.html
- https://www.unite.ai/coreweave-launches-forge-development-layer-for-models-and-agents/
- https://docs.coreweave.com/products/wandb/weave/guides/integrations/agents/openai-agents-sdk
- https://openpipe.ai/blog/openpipe-coreweave
- https://docs.coreweave.com/products/agent-lens/get-started/integrations
- https://docs.coreweave.com/fr/products/wandb/weave
- https://markets.ft.com/data/announce/detail?dockey=600-202609300900BIZWIRE_USPRX____20260930_BW545351-1
- https://www.coreweave.com/blog/post-training-at-the-frontier
- https://cohere.com/customer-stories/coreweave
- https://www.coreweave.com/blog/closing-the-loop-between-inference-and-post-training
- https://www.cognitiverevolution.ai/the-rl-fine-tuning-playbook-coreweave-s-kyle-corbitt-on-grpo-rubrics-environments-reward-hacking-newsletter/
- https://www.coreweave.com/solutions/reinforcement-learning
- https://x.com/CoreWeave/status/2125741358044344552
- https://www.casestudies.com/company/coreweave
- https://www.coreweave.com/forge-pricing
- https://fourweekmba.com/ai-coreweave-forge-puts-wb-training-inference-in-one-loop/
- https://x.com/CoreWeave/status/2112261360272720231
- https://x.com/CoreWeave/status/2108584603774570549
- https://x.com/CoreWeave/status/2122750347504427478
- https://pricingsaas.com/companies/coreweave
- https://maomu.com/p/www-coreweave-com
- https://you.com/resources/coreweave-webinar-closing-the-loop-inference-post-training
- https://www.coreweave.com/resources/case-studies/how-masterclass-builds-multi-agent-ai-that-learners-can-trust
- https://www.youtube.com/watch?v=ObzZcszkdSs
- https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement
- https://www.coreweave.com/events/closing-the-loop-between-inference-and-post-training
- https://openpipe.ai/
- https://sacra.com/research/openpipe/
- https://latent.space/wiki/openpipe-cf55dcb1/
- https://www.geekwire.com/2025/coreweave-to-acquire-openpipe-a-seattle-area-reinforcement-learning-startup/
- https://www.nasdaq.com/press-release/coreweave-acquire-openpipe-leader-reinforcement-learning-2025-09-03
- https://latent.space/p/why-rl-won-kyle-corbitt-openpipe/
- https://www.itechguides.com/coreweave-acquires-agent-training-startup-openpipe-what-the-deal-means-for-ai-infrastructure/
- https://en.shiftdelete.net/coreweave-acquires-openpipe-to-deepen-ai-infrastructure/
- https://siliconangle.com/2026/10/08/willow-taps-coreweave-simplify-ai-model-training-fullyconnected/
- https://www.tokenpost.com/news/technology/28275
- https://dealroom.co/news/talk-fsshYkbI83c-voice-as-the-universal-interface-willows-cto-on-owning-the-asr-to-llm-st/
- https://www.datagrom.com/ai-news/willow-voice-uses-coreweave-to-offload-ai-training-7fbd054a
- https://www.coreweave.com/resources/videos/building-the-voice-os-at-willow
- https://www.coreweave.com/fully-connected-sessions/building-voice-ai-at-scale-fine-tuning-reinforcement-learning-and-personalization-224
- https://www.youtube.com/watch?v=fsshYkbI83c
- https://x.com/WillowVoiceAI/status/2128578896207519755
- https://singletenant.ai/compare/coreweave-vs-fireworks-ai/
- https://www.usedby.ai/compare/coreweave-vs-together-ai
- https://getdeploying.com/coreweave-vs-together-ai
- https://www.respan.ai/market-map/compare/coreweave-vs-fireworks-ai
- https://computecomparison.com/compare-gpu-cloud-providers/coreweave-vs-modal
- https://hokai.io/guides/fireworks-ai-vs-together-ai
- https://jobsbyculture.com/compare/coreweave-vs-fireworksai
- https://www.challengingvoice.com/compare/coreweave-vs-together-ai/
- https://gpueconomy.com/compare/coreweave-vs-together
- https://newmarketpitch.com/blogs/news/ai-infrastructure-inference-startup
- https://docs.wandb.ai/llms-full.txt
- https://www.youtube.com/watch?v=yYZBd25rl4Q
- https://www.audioscrape.com/podcast/the-cognitive-revolution-ai-builders-researchers-and-live-player-analysis/episode/the-rl-fine-tuning-playbook-coreweaves-kyle-corbitt-on-grpo-rubrics-environments-reward-hacking-49250
- https://www.youtube.com/watch?v=i5mVgUXLwoY
- https://www.podscan.fm/podcasts/latent-space-the-ai-engineer-podcast/episodes/why-fine-tuning-lost-and-rl-won
- https://arxiv.org/abs/2612.09011
- https://docs.coreweave.com/_llms/ko/forge/post-training.md
- https://www.coreweave.com/blog/our-top-5-benchmark-results-of-2026-co-engineered-with-nvidia-and-dell
- https://www.coreweave.com/blog/coreweave-arena-delivers-results-welcomes-new-teams
- https://www.coreweave.com/resources/videos/coreweave-arena-fine-tuning-qwen3
- https://www.coreweave.com/resources/videos/coreweave-arena-prompt-engineering-and-serverless-inference
- https://www.coreweave.com/coreweave-arena
- https://getfinn.us/companies/crwv/
- https://www.insidedeeptech.com/coreweave-ai-neocloud-gpu-fleet-debt-full-guide/
- https://www.cv5capital.io/insights/ai-infrastructure-risk-coreweave-fund-investors
- https://seekingalpha.com/article/4969237-coreweave-an-unnecessary-middleman
- https://davefriedman.substack.com/p/coreweaves-ring-fence-runs-one-way
- https://www.tikr.com/fr/blog/top-investor-coreweave-locked-in-compute-way-way-under-market-rising-gpu-prices-wont-save-it
- https://www.reuters.com/legal/transactional/why-coreweave-is-crosshairs-ai-scare-2026-10-16/
- https://uk.news.yahoo.com/little-room-error-debt-laden-130001455.html
- https://www.useluminix.com/reports/industry-analysis/deep-dive-on-the-neocloud-gpu-rental-industry-coreweave-lambda-crusoe
- https://www.morningstar.com/stocks/coreweave-stock-neocloud-leader-ai-compute-many-risks-outlook
- https://developers.openai.com/api/docs/guides/reinforcement-fine-tuning
- https://www.wired.com/story/thinking-machines-lab-first-product-fine-tune/
- https://developers.openai.com/api/docs/guides/rft-use-cases
- https://github.com/thinking-machines-lab/tinker-cookbook.git
- https://www.coreweave.com/products/coreweave-forge/serverless-rl
- https://www.youtube.com/watch?v=p1CmPZ2j6Lk
- https://venturebeat.com/ai/thinking-machines-first-official-product-is-here-meet-tinker-an-api-for
- https://marimo.io/blog/joining-coreweave
- https://docs.coreweave.com/products/cks/tutorials/marimo-notebooks/tensorrt
- https://docs.coreweave.com/release-notes/marimo-jax-tensorrt
- https://www.coreweave.com/products/coreweave-forge/notebooks
- https://www.coreweave.com/news/coreweave-acquires-marimo-to-unify-the-generative-ai-developer-workflow
- https://docs.coreweave.com/fr/products/notebooks
- https://simonwillison.net/2025/Oct/31/coreweave-acquires-marimo/
- https://pypi.org/project/marimo/
- https://x.com/marimo_io/status/2061518422815682889
- https://www.businesswire.com/news/home/20260528048103/en/CoreWeave-Closes-the-Training-to-Inference-Gap-for-Autonomous-Agent-Improvement
- https://docs.coreweave.com/products/agent-lens/what-is-agent-lens
- https://www.businesswire.com/news/home/20251008983505/en/CoreWeave-Launches-First-Publicly-Available-Serverless-Reinforcement-Learning-Capability-to-Build-Reliable-AI-Agents
- https://www.theregister.com/software/2025/10/09/coreweave-woos-enterprises-with-serverless-rl-suite/1476309
- https://www.lightreading.com/ai-machine-learning/coreweave-closes-the-training-to-inference-gap-for-autonomous-agent-improvement
- https://www.webull.com/news/13646953261368320
- https://siliconangle.com/2026/05/28/coreweave-introduces-autonomous-improvement-capabilities-ai-agents/
- https://simplywall.st/ja/stocks/us/software/nasdaq-crwv/coreweave
