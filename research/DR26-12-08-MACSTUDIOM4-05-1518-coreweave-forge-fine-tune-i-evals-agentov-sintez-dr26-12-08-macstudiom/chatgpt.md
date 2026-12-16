# DR26-12-08-MACSTUDIOM4-05-1518 — raw report from chatgpt

> Unedited output of one model. Our reconciled synthesis is the page one level up.

---
source: chatgpt.com Deep research (a2 Pro, Extra High)
chat: https://приватный чат
dr_id: DR26-12-08-MACSTUDIOM4-05-1518
collected: 2026-12-08T23:43:26.019Z
---

# CoreWeave Forge / Serverless SFT & RL / Agent Lens: проверка продуктов, цен, кейсов и конкурентной позиции на 8 декабря 2026

## Резюме исследования

Я провёл **40 отдельных веб-поисков** и проверил более двух десятков первичных страниц: CoreWeave/Investor Relations, SEC EDGAR, Weights & Biases/CoreWeave Forge, OpenPipe, marimo, You.com, NVIDIA, а также официальные страницы Together AI, Fireworks AI, Modal, Thinking Machines Lab и OpenAI. Ключевой вывод: исходный контекст вебинара подтверждается — **8 декабря 2026 года, 11:30 ET, 90 минут, Travis DePuy**, а упражнение действительно проходит полный цикл `Inference → Agent Lens → dataset/failures → LoRA fine-tune → W&B Models → повторная evaluation`. Это именно демонстрация возможностей CoreWeave Forge, а не опубликованный клиентский benchmark. Источник: 08.12.2026, https://coreweave.com/events/fine-tune-and-evaluate-an-ai-agent. citeturn669949search0turn669949search6

**Главное уточнение по “бесплатно до конца 2026”: я нашёл ровно одно явное публичное обещание с такой датой — Agent Lens Insights и online LLM judges бесплатны до конца 2026 года.** Для всего Forge, Serverless SFT, Serverless RL, Serverless Inference, W&B Models/Weave, ARIA или Sandboxes такого обещания я не нашёл. Forge Free стоит $0 постоянно; Forge Pro имеет 30-дневный trial; ARIA и inference credits помечены лишь как “for a limited time”, без даты окончания; ARENA даёт отдельный 14-дневный бесплатный evaluation для отобранных команд. Источники: 30.09.2026 и проверка 08.12.2026, https://wf.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens, https://coreweave.com/forge-pricing, https://coreweave.com/coreweave-arena. citeturn139219view6turn332689view0turn332689view4

По клиентским результатам картина намного слабее маркетинга. **Единственный найденный мной публичный, технически достаточно подробно описанный и именованный пример реального post-training на инфраструктуре CoreWeave — совместная работа You.com + NVIDIA + CoreWeave над Nemotron 3.5 Lightning.** Там есть модель, SFT, GRPO/RL, датасет, количество задач, GPU, время обучения и до/после по BrowseComp. Однако это не независимая проверка: результат измеряла сама совместная команда, а не внешняя лаборатория. Большая часть остальных сильных цифр CoreWeave/OpenPipe — ART-E и анонимизированные customer-support/voice-ordering эксперименты самого поставщика. citeturn332689view5turn615116search10

Поэтому позиционирование CoreWeave разумнее читать не как «у нас доказанно лучший RL», а как **вертикально интегрированный improvement loop**: Weave/Agent Lens для telemetry/evals, W&B Models для экспериментов, ART/RULER для post-training, Serverless SFT/RL для GPU backend, Inference для rollout/production serving и Registry/Artifacts для lineage. Это действительно отличается от более инфраструктурного Modal, token-training API Tinker и более узких fine-tuning/inference платформ Together/Fireworks, но одновременно создаёт экономический и workflow lock-in. citeturn404423search1turn491034search3turn669949search4

## Что реально существует и сколько стоит

CoreWeave Forge был официально запущен **30 сентября 2026 года** на Fully Connected. В релизе прямо названы W&B Models, Agent Lens, Registry, Sandboxes, Notebooks, Training/Post-Training, Inference и ARIA; OpenPipe и marimo к этому моменту уже были приобретены и интегрировались в общий developer layer. Источник: 30.09.2026, https://www.coreweave.com/news/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent. citeturn404423search7turn446856search3

| Компонент | Что подтверждено на 08.12.2026 | Цена / бесплатный режим | Дата факта | Статус и первоисточник |
|---|---|---|---|---|
| **CoreWeave Forge Free** | tracing, evaluations, scorers, experiment tracking, registry/lineage; до 5 model seats | **$0/мес**; 5 GB storage; 1 GB/mo Weave ingestion | проверено 08.12.2026 | **Факт.** https://coreweave.com/forge-pricing citeturn332689view0turn332689view3 |
| **Forge Pro** | Free + unlimited teams, RBAC/team controls, service accounts, CI/CD automations, alerts/support | **от $60/мес**, 30-дневный trial; до 10 model seats; 100 GB storage | проверено 08.12.2026 | **Факт.** https://coreweave.com/forge-pricing citeturn332689view3 |
| **Weave ingestion** | трассы, inputs/outputs и метаданные считаются как ingestion | Free 1 GB/mo; Pro 1.5 GB/mo, затем **$0.10/MB**; Enterprise на опубликованной таблице — $0.20/MB сверх включённого | проверено 08.12.2026 | **Факт; потенциально крупная скрытая статья расходов.** https://coreweave.com/forge-pricing citeturn446856search1turn332689view3 |
| **Serverless SFT** | managed LoRA SFT; training loop через ART; CoreWeave управляет distributed GPU backend; adapter хранится как W&B Artifact, может быть сохранён вне платформы | **$2.70/GPU-hour активного training**, prorated; 32K context; dataset generation/evaluation/inference/storage отдельно | проверено 08.12.2026 | **Факт.** https://coreweave.com/products/coreweave-forge/serverless-sft и https://coreweave.com/forge-pricing/post-training citeturn669949search3turn332689view2 |
| **Serverless RL** | managed RL для multi-turn agents; ART; GRPO и другие algorithms через framework; rollout inference отделён от trainer | **$2.70/GPU-hour активного training**, 32K context; rollout generation, eval и storage оплачиваются отдельно | проверено 08.12.2026 | **Факт.** https://coreweave.com/products/coreweave-forge/serverless-rl и https://coreweave.com/forge-pricing/post-training citeturn669949search4turn332689view2 |
| **ART** | open-source Agent Reinforcement Trainer; код agent/environment остаётся у разработчика; CoreWeave Serverless RL — один из backend paths | open source; сам compute не бесплатен | ART существовал до покупки OpenPipe; Serverless RL запущен 08.10.2025 | **Факт.** https://art.openpipe.ai/getting-started/notebooks/ и https://investors.coreweave.com/news/news-details/2025/CoreWeave-Launches-First-Publicly-Available-Serverless-Reinforcement-Learning-Capability-to-Build-Reliable-AI-Agents/default.aspx citeturn348597search8turn139219view0 |
| **RULER** | LLM-as-judge relative reward: сравнивает группы trajectories без task-specific labels/reward code | отдельной платы за RULER не опубликовано; возникают judge/inference расходы | опубликован OpenPipe до интеграции в Forge; актуален в продукте на 08.12.2026 | **Факт о продукте; заявленная эффективность — vendor claim.** https://openpipe.ai/blog/ruler и https://coreweave.com/products/coreweave-forge/serverless-rl citeturn348597search2turn615116search3 |
| **Serverless Inference** | OpenAI-compatible endpoint; hosted OSS models и собственные LoRA; tracing/evals; per-token billing | зависит от модели | проверено 08.12.2026 | **Факт.** https://coreweave.com/products/coreweave-forge/serverless-inference и https://www.coreweave.com/forge-pricing/inference-agents citeturn491034search2turn332689view1 |
| **Agent Lens** | trace inspection, automatic failure/intent clustering, LLM judges, eval sets, production monitoring; OpenTelemetry/integrations | Agent Lens доступен внутри Forge; для пользователей Weave заявлен без дополнительной платы; **Insights и online LLM judges бесплатно до 31.12.2026** | 30.09.2026 | **Факт.** https://coreweave.com/products/coreweave-forge/agent-lens и https://wf.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens citeturn491034search3turn139219view6 |
| **W&B Models** | experiment tracking, runs, artifacts, model registry/lineage, hyperparameter work | входит в Forge Free/Pro/Enterprise по соответствующим limits | W&B acquisition завершён 05.05.2025; SaaS sign-in объединён с Forge 30.09.2026 | **Факт.** https://www.coreweave.com/companies/weights-and-biases и https://coreweave.com/products/coreweave-forge/weights-and-biases-models citeturn503406search0turn503406search6 |
| **W&B Weave** | agent/app tracing, evaluations, production monitoring, LLM-as-judge | базовая функциональность есть в Free; стоимость масштабируется через ingestion и plan | проверено 08.12.2026 | **Факт.** https://coreweave.com/forge-pricing citeturn332689view3 |
| **OpenPipe** | прежняя SaaS-платформа training/inference более не является отдельным актуальным продуктом | legacy platform перестала принимать новые training jobs и inference **30.07.2026**; функциональность мигрирована в W&B/CoreWeave | 18.05.2026 | **Факт. Не следует считать OpenPipe отдельным конкурентным продуктом внутри текущего Forge.** https://openpipe.ai/blog/openpipe-training-inference-migrating-to-wandb citeturn404423search4 |
| **marimo** | open-source reactive Python notebook остаётся самостоятельным OSS-проектом; CoreWeave использует его технологии в notebook workflow | **marimo OSS остаётся бесплатным и permissively licensed**; отдельную цену «marimo внутри Forge» я не нашёл | acquisition 30.10.2025 | **Факт + пробел по отдельной SaaS-цене.** https://marimo.io/blog/joining-coreweave и https://www.coreweave.com/news/coreweave-acquires-marimo-to-unify-the-generative-ai-developer-workflow citeturn404423search5turn404423search3 |
| **CoreWeave ARENA** | guided production-scale evaluation реального workload: training, inference, RL, Forge, Mission Control; не обычный self-service trial | **14 дней бесплатно для qualified teams**, application-only; квалифицированным участникам может быть предложен 90-day Forge Enterprise trial | проверено 08.12.2026 | **Факт.** https://coreweave.com/coreweave-arena citeturn918033search4turn332689view4 |

Для Serverless Inference текущий каталог динамический. Например, на проверенной странице были опубликованы цены за 1 млн токенов: **OpenAI GPT-OSS 20B — $0.03 input / $0.13 output; GPT-OSS 120B — $0.03 / $0.17; Qwen3 30B-A3B — $0.10 / $0.30; OpenPipe Qwen3 14B Instruct — $0.05 / $0.22; Llama 3.3 70B — $0.71 / $0.71**. Поскольку каталог меняется, это цены **на момент проверки 08.12.2026**, а не гарантированный долгосрочный прайс. Источник: https://coreweave.com/products/coreweave-forge/serverless-inference и https://www.coreweave.com/forge-pricing/inference-agents. citeturn491034search2turn491034search0

Отдельно важен billing semantics. Формулировка «Serverless RL = $2.70/GPU-hour» неполна: CoreWeave прямо пишет, что **training GPU, rollout inference, evaluation и checkpoint/artifact storage — раздельные статьи**. Поэтому $2.70 — не стоимость полного RL experiment. Аналогично Serverless SFT может потреблять teacher/model inference или evaluation calls, а Weave/Agent Lens генерирует ingestion. Источник: проверено 08.12.2026, https://coreweave.com/forge-pricing/post-training. citeturn669949search2turn332689view2

### Что именно бесплатно до конца 2026

Публично проверяемая матрица выглядит так:

| Продукт | Бесплатность на 08.12.2026 | До конца 2026? |
|---|---|---|
| Forge Free | $0/mo постоянно в текущем прайсе | **Не промо до 31.12; это обычный Free plan** citeturn332689view0 |
| Forge Pro | 30 дней | **Нет** citeturn332689view3 |
| Agent Lens Insights | бесплатно | **Да, прямо заявлено “until the end of 2026”** citeturn139219view6 |
| Agent Lens online LLM judges | бесплатно | **Да, прямо заявлено до конца 2026** citeturn139219view6 |
| Serverless SFT/RL | платный usage | **Нет подтверждения бесплатности** citeturn332689view2 |
| Serverless Inference | credits «for a limited time» в части планов | **Дата 31.12.2026 не подтверждена** citeturn332689view3 |
| ARIA | «for a limited time» на Free/Pro | **Конкретный конец промо не опубликован на проверенной pricing page** citeturn503406search3 |
| marimo OSS | бесплатный OSS | **Не промо; обещан free/open-source/permissive** citeturn404423search5 |
| ARENA Pass | 14 дней для qualified teams | **Не “до конца года”** citeturn332689view4 |

Таким образом, утверждение «CoreWeave Forge бесплатен до конца 2026» было бы **неверным**. Подтверждается только более узкая акция Agent Lens для Insights и online judges. citeturn139219view6

## Реальные post-training кейсы и качество доказательств

Ниже я намеренно разделяю **обучение на CoreWeave**, **использование Forge/Weave без обучения**, **вендорский benchmark** и **объявленное намерение клиента**. Это критично: пресс-релиз «customer uses CoreWeave» не доказывает, что конкретная модель была дообучена Serverless SFT/RL.

| Клиент / workload | Базовая модель | Метод | До → после | Кто измерял | Что реально подтверждено | Дата / URL / статус |
|---|---|---|---|---|---|---|
| **You.com + NVIDIA + CoreWeave, agentic web search** | **NVIDIA Nemotron 3.5 Lightning**, 30B total / 3B active | 4,932 SFT traces → 1,480 GRPO RL tasks; binary reward; You.com Search; NeMo; RL Rollouts на CoreWeave | **BrowseComp 36.97% → 45.45%**; относительный +22.94%; tool calls примерно 168 → 115, то есть −31.55% | Совместная команда; You.com прогоняла вопросы многократно, использовался LLM judge | **Подтверждён реальный post-training на CoreWeave infrastructure. Но это не доказательство использования именно Serverless RL; публикация описывает managed training/RL Rollouts.** | ноябрь 2026; https://www.coreweave.com/blog/post-training-at-the-frontier и https://about.you.com/resources/retrieval-api-for-post-training-data. **Факт + vendor/partner-measured, не независимый.** citeturn332689view5turn615116search9 |
| Та же работа: checkpoint deployment | Nemotron 3.5 Lightning | RL Rollouts / Dynamo hot-loading | **reload latency 15× лучше baseline** | CoreWeave/NVIDIA/You.com | Инфраструктурная метрика, не качество модели | 2026; https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement и https://luma.com/CWDynOctMeetup. **Цифра вендора/партнёров.** citeturn793723search4turn615116search0 |
| **ART-E email research** | Qwen 2.5 14B Instruct | GRPO через ART; в RULER experiment — GRPO+RULER | base **41% → 95% RULER-RL**; manual reward 96%; OpenAI o3 90% на таблице OpenPipe | OpenPipe | Это **не клиент** и не независимый benchmark; internal/reference workload | 2025; https://openpipe.ai/blog/ruler и https://openpipe.ai/blog/art-e-mail-agent. **Vendor benchmark.** citeturn348597search2turn348597search3 |
| **Reasoning classifier, customer requirements for edge deployment** | Qwen 2.5 1.5B Instruct | rejection-sampling SFT warm-up + RLVR; сравнение с RULER | base **60% → 90% RULER**; handcrafted/labeled RL 89%; o3 86% | OpenPipe; labels от клиента | Клиент не назван; нельзя независимо проверить deployment или ownership | 2025; https://openpipe.ai/blog/ruler. **Анонимизированный vendor case.** citeturn348597search2 |
| **Voice-ordering agent, “large Fortune 500 e-commerce customer”** | Qwen 2.5 14B Instruct | GRPO+RULER | **73% → 96%**; handcrafted reward 95%; GPT-4.1 95% | OpenPipe | Клиент анонимный; публичного customer-side подтверждения не найдено | 2025; https://openpipe.ai/blog/ruler. **Vendor claim, не независимый.** citeturn348597search2 |
| **Customer-support agent, “tier-1 financial services company”** | Qwen 2.5 14B Instruct | GRPO+RULER | **62% → 93%**; handcrafted reward 92%; o3 50% | OpenPipe | Клиент не назван; evaluator и benchmark разработаны поставщиком | 2025; https://openpipe.ai/blog/ruler. **Vendor claim, не независимый.** citeturn348597search2 |
| **Summary-RL / ServiceNow RepliQA benchmark** | Qwen 2.5 14B | ART/GRPO | baseline Qwen **43%**; Sonnet 4 baseline 72%; OpenPipe заявляет RL model выше frontier baselines | OpenPipe | Не клиент CoreWeave; benchmark experiment на публичном dataset | 2025; https://openpipe.ai/blog/summary-rl. **Vendor experiment.** citeturn348597search4 |
| **SquadStack.ai** | не раскрыто | планировался Serverless RL | нет публичного before/after | — | Пресс-релиз говорит **“will use”**, а не сообщает завершённое обучение | 08.10.2025; https://investors.coreweave.com/news/news-details/2025/CoreWeave-Launches-First-Publicly-Available-Serverless-Reinforcement-Learning-Capability-to-Build-Reliable-AI-Agents/default.aspx. **Факт об объявленном намерении, не кейс результата.** citeturn139219view0 |
| **QA Wolf** | не раскрыто | планировался Serverless RL | нет публичного before/after | — | Аналогично: есть цитата CEO об ожидании улучшения quality, нет опубликованного результата | 08.10.2025; тот же URL. **Не подтверждённый completed case.** citeturn139219view0 |
| **MasterClass Executive** | модели не раскрыты | Weave tracing/evals; четыре collaborating agents | quantitative before/after отсутствует | MasterClass/CoreWeave case study | **Использование Forge/Weave подтверждено, обучение весов — нет** | проверено 08.12.2026; https://coreweave.com/resources/case-studies/how-masterclass-builds-multi-agent-ai-that-learners-can-trust. **Факт об observability, не fine-tuning case.** citeturn139219view5 |
| **Canva** | не раскрыто | не раскрыто | нет | — | CoreWeave лишь говорит, что Canva «already building on Forge»; технических данных обучения на найденной публичной странице нет | 30.09.2026; https://investors.coreweave.com/news/news-details/2026/CoreWeave-Forge-Launches-Turning-the-AI-Loop-Production-Run-Into-a-Better-Model-and-Agent/default.aspx. **Факт об использовании Forge, не доказательство fine-tuning.** citeturn793723search6 |

Важное различие в You.com/NVIDIA case: **NVIDIA Nemotron 3.5 Lightning сам по себе уже является post-trained model** — NVIDIA документирует SFT + RLVR/GRPO в его исходном pipeline. Совместный эксперимент дополнительно адаптировал его под web-search workload. Это не сравнение «pretrained foundation model против CoreWeave RL», а ещё один post-training pass над уже instruction/RL-tuned base. Источник NVIDIA, проверено 08.12.2026: https://docs.nvidia.com/nemotron/nightly/nemotron/lightning35/rl.html и https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Super-and-Lightning/. citeturn615116search4turn615116search5

Ещё один нюанс: You.com пишет, что перед собственно training изменение retrieval/search layer дало около **4% улучшения**, то есть часть потолка качества определяется инфраструктурой и инструментами агента, а не weights. Это хороший пример того, почему нельзя автоматически приписывать весь итоговый gain RL. Источник: ноябрь 2026, https://about.you.com/resources/retrieval-api-for-post-training-data. citeturn615116search9

**Независимого публичного исследования**, где третья сторона взяла один и тот же agent workload, обучила его на CoreWeave Serverless RL и конкуренте и независимо измерила качество после обучения, я не нашёл. Полезные внешние инфраструктурные benchmark’и CoreWeave существуют, но они не валидируют claims о качестве SFT/RL-агентов. Поэтому цифры `1.4× faster`, `40% cheaper`, RULER 90–96% и BrowseComp improvement следует считать соответственно **vendor benchmark** или **joint partner benchmark**, а не независимыми результатами. citeturn139219view0turn348597search2turn332689view5

## Зачем клиенту Forge и чем он отличается от альтернатив

Боль, которую CoreWeave пытается решить, реальна: современный agent loop обычно распределён между inference provider, tracing system, datasets, experiment tracker, trainer, reward/eval framework, artifact registry и отдельным deployment system. Forge сводит `Run → Observe → Curate → Improve → Evaluate` в одну модель данных, причём production traces могут стать eval set или training data, а LoRA после SFT/RL — сразу доступным inference endpoint. Это сокращает интеграционный код и latency между итерациями; именно это, а не какой-то уникальный RL algorithm, является основным коммерческим дифференциатором. Источник: 30.09.2026, https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement и https://coreweave.com/products/coreweave-forge. citeturn793723search4turn404423search8

В то же время ART — open source, GRPO не уникален, LoRA стандартен, LLM-as-judge rewards доступны в других формах, а GPU infrastructure продают многие. Поэтому конкурентное преимущество CoreWeave — прежде всего **integration + large-scale AI infrastructure + acquisition bundle W&B/OpenPipe/marimo**, а не эксклюзивный training method. citeturn404423search0turn503406search0turn404423search3

| Альтернатива на 08.12.2026 | Сильная сторона | Публичная цена / модель оплаты | Сравнение с Forge |
|---|---|---|---|
| **Together AI** | зрелый managed SFT/DPO + отдельный programmable Post-Training с GRPO/multi-turn RL/custom losses | Fine-tuning per 1M training tokens; Post-Training GPU-minute. B200 list $11/GPU-h, promo $9 до 14.12.2026 | Больше вариантов full-weight/custom training; меньше встроенного production observability loop, чем Forge. Источники: https://www.together.ai/pricing и https://www.together.ai/post-training. citeturn748427search0turn748427search4 |
| **Fireworks AI** | сильная inference platform + managed SFT/DPO + Serverless Training API для custom/RL loop | Managed LoRA SFT: $0.50/1M tokens ≤16B, $3 до 80B, $6 до 300B, $10 >300B; Dedicated H100/H200 $8/GPU-h | Очень конкурентен для training+serving; billing Serverless Training идёт по prefill/sample/train tokens, поэтому сравнивать напрямую с $2.70 CoreWeave GPU-h нельзя. https://fireworks.ai/pricing. citeturn748427search7 |
| **Modal** | максимальная гибкость: обычный Python/containers, свои TRL/Unsloth/slime/verl и т.п.; training, rollout services, sandboxes | H100 SXM5 $0.001192/s ≈ $4.29/h; B200 $0.002081/s ≈ $7.49/h; Starter включает $30 compute/mo | Меньше lock-in и больше control, но пользователь сам собирает RL stack. Modal сознательно позиционируется как infrastructure, а не закрытый managed trainer. https://modal.com/pricing и https://modal.com/blog/reinforcement-learning-infrastructure-problem. citeturn782060search0turn782060search2 |
| **Thinking Machines Tinker** | очень простой low-level training API с token billing; работает с крупными open-weight models; можно скачать LoRA | например Qwen3.8-27B 64K: prefill $0.6975/1M, sample $5.595/1M, train $4.103/1M; storage $0.10/GB/mo | Очень чистый programmable training API; **только LoRA**, full fine-tuning не поддерживает; production Serverless Inference ещё Beta и ограничен Inkling family. https://thinkingmachines.ai/tinker/pricing/ и https://tinker-docs.thinkingmachines.ai/tinker/. citeturn782060search5turn782060search6 |
| **OpenAI RFT** | закрытая end-to-end optimisation proprietary reasoning model без управления GPU/rollouts | o4-mini-2025-04-16: **$100/hour core training**, grader model tokens отдельно | Самая простая абстракция, но нет open weights и portability; на 08.12.2026 OpenAI pricing page также говорит, что fine-tuning platform сворачивается для новых пользователей, что резко снижает его привлекательность как новой стратегической зависимости. https://help.openai.com/en/articles/11323177-billing-guide-for-the-reinforcement-fine-tuning-api и https://platform.openai.com/pricing. citeturn918033search0turn918033search2 |

Together и Fireworks предлагают более традиционное «train this model» ценообразование, Tinker — «плати за token operations», Modal — «плати за raw compute», а CoreWeave пытается продавать **весь feedback loop**. Поэтому сравнение только `$2.70/GPU-hour` ошибочно: CoreWeave переносит часть стоимости в inference, traces, judges/evals, artifacts и platform plan; Tinker/Fireworks — в token operations; Modal — в utilisation GPU. citeturn332689view2turn748427search7turn782060search5turn782060search0

Практически CoreWeave особенно логичен для команды, которая уже использует W&B Models/Weave и хочет добавить RL/SFT без построения отдельной GPU control plane. Если же команда уже имеет собственный observability/eval stack и сильную infra expertise, преимущество вертикальной интеграции уменьшается, а Modal/Together/Tinker могут давать больше свободы. Это **оценка**, основанная на различиях официальных product models, а не измеренный benchmark. citeturn503406search0turn782060search2turn748427search4turn782060search6

## Риски, скрытые расходы и lock-in

Первый риск — **маркетинговая асимметрия evidence**. CoreWeave пишет «1.4× faster» и «up to 40% lower cost», но исходный benchmark — ART-E: одинаковый Qwen 2.5 14B сравнивался с local H100 setup. Это benchmark поставщика, а не нейтральное сравнение с Together, Fireworks, Modal или Tinker. CoreWeave/OpenPipe объясняет gain multiplexing rollouts и решением straggler problem, что технически правдоподобно, но диапазон workloads слишком узок для универсального вывода. Источник: 08.10.2025, https://openpipe.ai/blog/serverless-rl и https://investors.coreweave.com/news/news-details/2025/CoreWeave-Launches-First-Publicly-Available-Serverless-Reinforcement-Learning-Capability-to-Build-Reliable-AI-Agents/default.aspx. **Цифра вендора, без независимой проверки.** citeturn404423search11turn139219view0

Второй риск — **rollout cost может доминировать над training cost**. В agent RL один update может требовать десятки или сотни длинных trajectories; CoreWeave отдельно тарифицирует rollout inference, evaluation и checkpoint storage. RULER дополнительно требует judge calls. Поэтому headline `$2.70/GPU-hour` особенно плохо отражает economics multi-turn RL. При длинных contexts и дорогом judge model inference может оказаться существенно дороже самого optimizer step. Последнее предложение — **оценка**, но сама раздельная тарификация документирована CoreWeave. citeturn332689view2turn669949search4

Третий риск — **observability tax**. В Pro включено лишь 1.5 GB/mo Weave ingestion, после чего текущая публичная ставка составляет $0.10/MB. Агент с полными prompts, tool outputs, reasoning metadata и длинными traces может производить много данных. Agent Lens становится особенно полезен именно при больших объёмах production traces, то есть продукт естественным образом увеличивает тот billing meter, по которому затем платит клиент. Это не означает, что система экономически невыгодна; это означает, что cost model нужно считать по реальному trace volume, а не по seat price `$60/month`. Источник: проверено 08.12.2026, https://coreweave.com/forge-pricing. citeturn446856search1turn332689view3

Четвёртый риск — **soft lock-in через workflow**, несмотря на техническую portability. CoreWeave справедливо заявляет, что W&B остаётся cloud-agnostic, ART open source, LoRA можно сохранить локально/в third-party storage, а Forge использует portable artifacts. Это существенно лучше жёсткого lock-in. Но если production traces, failure clusters, eval sets, model lineage, W&B artifacts, Agent Lens judges, Serverless RL и Serverless Inference связаны в одном workspace, стоимость миграции перестаёт быть просто «скачать LoRA». Нужно переносить историю, data pipelines, evaluation semantics, monitoring и deployment automation. Первая часть — **факт**, вторая — **оценка архитектурного lock-in**. citeturn503406search0turn669949search3turn404423search8

Пятый риск — **LLM-as-judge reward hacking**. RULER удобен именно потому, что убирает ручной reward engineering, но judge становится частью objective. Если judge систематически предпочитает определённые superficial patterns, policy может оптимизироваться под judge, а не под реальный user utility. OpenPipe сам отмечает, что RULER использует Gemini 2.5 Flash как judge в одном из экспериментов и что результаты зависят от относительного ranking trajectories. Следовательно, production use требует held-out human-labelled evals, а не только reward curve. Это **методологическая оценка**, основанная на описанной схеме RULER. citeturn348597search2

Шестой риск — **путаница между model improvement и system improvement**. You.com/CoreWeave case особенно показателен: изменение retrieval endpoints уже улучшило performance приблизительно на 4% до обучения; затем SFT/RL добавили дальнейший gain. Для agentic systems tool quality, search, context construction и agent harness часто дают comparable improvements без изменения weights. Сам CoreWeave прямо пишет, что RL следует применять только когда prompts, tools и context уже недостаточны. Источники: https://about.you.com/resources/retrieval-api-for-post-training-data и https://coreweave.com/products/coreweave-forge/serverless-rl. citeturn615116search9turn615116search3

Наконец, существует **vendor/capacity risk CoreWeave как компании**. В 10-Q за квартал, закончившийся 30.09.2026, CoreWeave сообщает **$47.5 млрд total indebtedness**, а два крупнейших анонимизированных клиента дали **24% и 30% квартальной выручки**. Компания также перечисляет capital-expenditure requirements, supplier/power constraints и концентрацию customer revenue как material risks; на 30.09.2026 она продолжала remediation ранее выявленных material weaknesses в internal control over financial reporting. Это не означает неминуемую операционную проблему, но для многолетней инфраструктурной зависимости такой balance-sheet/counterparty risk учитывать разумно. SEC filing: 12.11.2026, https://www.sec.gov/Archives/edgar/data/1769628/000176962826000465/crwv-20260930.htm. **Факт SEC + моя оценка последствий.** citeturn425612view0turn425612view1turn425612view3

## Что подтверждено, а что остаётся пробелом

По состоянию на **8 декабря 2026 года** я считаю хорошо подтверждёнными: существование Forge и его launch 30.09.2026; текущие Free/Pro/Enterprise tiers; Serverless SFT и RL по $2.70/GPU-hour активного training; отдельную оплату inference/evaluation/storage; ART и RULER; интеграцию W&B/OpenPipe/marimo; 14-дневный ARENA Pass; промо Agent Lens Insights/online judges до конца 2026; а также совместный You.com/NVIDIA/CoreWeave Nemotron experiment с BrowseComp 36.97→45.45. citeturn446856search3turn332689view2turn139219view6turn332689view4turn332689view5

Не удалось подтвердить публичными источниками, что **Serverless SFT или Serverless RL полностью бесплатны до конца 2026**, что MasterClass или Canva уже обучили конкретную модель на этих сервисах, что SquadStack или QA Wolf опубликовали завершённые training results, или что RULER/CoreWeave RL gains были воспроизведены независимой стороной. Поэтому я не считаю эти утверждения доказанными. citeturn793723search6turn139219view0turn139219view5

Также я не нашёл отдельного публичного прайса «marimo внутри Forge»: подтверждено, что **сам open-source marimo остаётся бесплатным и permissively licensed**, но cloud/notebook compute следует считать частью соответствующего CoreWeave продукта, а не автоматически бесплатным marimo. citeturn404423search5turn404423search3

Самая сильная фактическая формулировка для вебинара на сегодня выглядит так: **CoreWeave может показать end-to-end workflow, где production/eval trace превращается в LoRA через Serverless SFT, отслеживается W&B Models и снова обслуживается Serverless Inference; компания также имеет отдельный Serverless RL/ART/RULER path. Но публичный corpus именованных customer-quality case studies для Serverless SFT/RL пока очень мал.** citeturn669949search0turn669949search3turn669949search4

## Реестр ключевых первичных источников

В отчёте использованы следующие основные первичные источники; даты без даты публикации помечены датой проверки, а не придуманной датой публикации.

| Дата | Организация | Источник |
|---|---|---|
| 08.12.2026 | CoreWeave | Webinar “Fine-Tune and Evaluate an AI Agent”: https://coreweave.com/events/fine-tune-and-evaluate-an-ai-agent citeturn669949search0 |
| 30.09.2026 | CoreWeave | Forge launch: https://www.coreweave.com/news/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent citeturn404423search7 |
| проверено 08.12.2026 | CoreWeave | Forge pricing: https://coreweave.com/forge-pricing citeturn332689view0 |
| проверено 08.12.2026 | CoreWeave | Post-training pricing: https://coreweave.com/forge-pricing/post-training citeturn332689view2 |
| проверено 08.12.2026 | CoreWeave | Serverless SFT: https://coreweave.com/products/coreweave-forge/serverless-sft citeturn669949search3 |
| проверено 08.12.2026 | CoreWeave | Serverless RL: https://coreweave.com/products/coreweave-forge/serverless-rl citeturn615116search3 |
| проверено 08.12.2026 | CoreWeave | Serverless Inference: https://coreweave.com/products/coreweave-forge/serverless-inference citeturn491034search2 |
| проверено 08.12.2026 | CoreWeave | Inference pricing: https://www.coreweave.com/forge-pricing/inference-agents citeturn332689view1 |
| 30.09.2026 | CoreWeave | Agent Lens launch/blog: https://wf.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens citeturn139219view6 |
| 05.05.2025 / обновлено 2026 | CoreWeave | W&B integration/acquisition status: https://www.coreweave.com/companies/weights-and-biases citeturn503406search0 |
| 03.09.2025 | CoreWeave | OpenPipe acquisition: https://www.coreweave.com/news/coreweave-to-acquire-openpipe-leader-in-reinforcement-learning citeturn404423search0 |
| 18.05.2026 | OpenPipe | Legacy platform migration: https://openpipe.ai/blog/openpipe-training-inference-migrating-to-wandb citeturn404423search4 |
| 2025 | OpenPipe | RULER benchmarks: https://openpipe.ai/blog/ruler citeturn348597search2 |
| 2025 | OpenPipe | ART-E: https://openpipe.ai/blog/art-e-mail-agent citeturn348597search3 |
| 08.10.2025 | CoreWeave | Serverless RL launch: https://investors.coreweave.com/news/news-details/2025/CoreWeave-Launches-First-Publicly-Available-Serverless-Reinforcement-Learning-Capability-to-Build-Reliable-AI-Agents/default.aspx citeturn139219view0 |
| 30.10.2025 | CoreWeave / marimo | marimo acquisition: https://www.coreweave.com/news/coreweave-acquires-marimo-to-unify-the-generative-ai-developer-workflow и https://marimo.io/blog/joining-coreweave citeturn404423search3turn404423search5 |
| ноябрь 2026 | CoreWeave | You.com/NVIDIA Nemotron experiment: https://www.coreweave.com/blog/post-training-at-the-frontier citeturn332689view5 |
| ноябрь 2026 | You.com | Data/post-training analysis: https://about.you.com/resources/retrieval-api-for-post-training-data citeturn615116search9 |
| проверено 08.12.2026 | NVIDIA | Nemotron RL recipe: https://docs.nvidia.com/nemotron/nightly/nemotron/lightning35/rl.html citeturn615116search4 |
| 12.11.2026 | SEC/CoreWeave | Q3 2026 10-Q: https://www.sec.gov/Archives/edgar/data/1769628/000176962826000465/crwv-20260930.htm citeturn793723search1 |
| проверено 08.12.2026 | Together AI | Pricing/Post-Training: https://www.together.ai/pricing и https://www.together.ai/post-training citeturn748427search0turn748427search4 |
| проверено 08.12.2026 | Fireworks AI | Pricing: https://fireworks.ai/pricing citeturn748427search7 |
| проверено 08.12.2026 | Modal | Pricing: https://modal.com/pricing citeturn782060search0 |
| 19.10.2026 pricing basis | Thinking Machines | Tinker pricing: https://thinkingmachines.ai/tinker/pricing/ citeturn782060search5 |
| обновлено 07.12.2026 | OpenAI | RFT billing: https://help.openai.com/en/articles/11323177-billing-guide-for-the-reinforcement-fine-tuning-api citeturn918033search0 |

## Источники (safe_urls)
- https://about.you.com/resources/retrieval-api-for-post-training-data
- https://about.you.com/resources/retrieval-api-for-post-training-data?utm_source=chatgpt.com
- https://art.openpipe.ai/getting-started/notebooks/
- https://art.openpipe.ai/getting-started/notebooks/?utm_source=chatgpt.com
- https://coreweave.com/coreweave-arena
- https://coreweave.com/coreweave-arena?utm_source=chatgpt.com
- https://coreweave.com/events/fine-tune-and-evaluate-an-ai-agent
- https://coreweave.com/events/fine-tune-and-evaluate-an-ai-agent?utm_source=chatgpt.com
- https://coreweave.com/forge-pricing
- https://coreweave.com/forge-pricing/post-training
- https://coreweave.com/forge-pricing/post-training?utm_source=chatgpt.com
- https://coreweave.com/products/coreweave-forge
- https://coreweave.com/products/coreweave-forge/agent-lens
- https://coreweave.com/products/coreweave-forge/agent-lens?utm_source=chatgpt.com
- https://coreweave.com/products/coreweave-forge/serverless-inference
- https://coreweave.com/products/coreweave-forge/serverless-inference?utm_source=chatgpt.com
- https://coreweave.com/products/coreweave-forge/serverless-rl
- https://coreweave.com/products/coreweave-forge/serverless-rl?utm_source=chatgpt.com
- https://coreweave.com/products/coreweave-forge/serverless-sft
- https://coreweave.com/products/coreweave-forge/serverless-sft?utm_source=chatgpt.com
- https://coreweave.com/products/coreweave-forge/weights-and-biases-models
- https://coreweave.com/products/coreweave-forge/weights-and-biases-models?utm_source=chatgpt.com
- https://coreweave.com/products/coreweave-forge?utm_source=chatgpt.com
- https://coreweave.com/resources/case-studies/how-masterclass-builds-multi-agent-ai-that-learners-can-trust
- https://docs.nvidia.com/nemotron/nightly/nemotron/lightning35/rl.html
- https://docs.nvidia.com/nemotron/nightly/nemotron/lightning35/rl.html?utm_source=chatgpt.com
- https://fireworks.ai/pricing
- https://fireworks.ai/pricing?utm_source=chatgpt.com
- https://help.openai.com/en/articles/11323177-billing-guide-for-the-reinforcement-fine-tuning-api
- https://help.openai.com/en/articles/11323177-billing-guide-for-the-reinforcement-fine-tuning-api?utm_source=chatgpt.com
- https://investors.coreweave.com/news/news-details/2025/CoreWeave-Launches-First-Publicly-Available-Serverless-Reinforcement-Learning-Capability-to-Build-Reliable-AI-Agents/default.aspx
- https://investors.coreweave.com/news/news-details/2026/CoreWeave-Forge-Launches-Turning-the-AI-Loop-Production-Run-Into-a-Better-Model-and-Agent/default.aspx
- https://investors.coreweave.com/news/news-details/2026/CoreWeave-Forge-Launches-Turning-the-AI-Loop-Production-Run-Into-a-Better-Model-and-Agent/default.aspx?utm_source=chatgpt.com
- https://luma.com/CWDynOctMeetup
- https://luma.com/CWDynOctMeetup?utm_source=chatgpt.com
- https://marimo.io/blog/joining-coreweave
- https://marimo.io/blog/joining-coreweave?utm_source=chatgpt.com
- https://modal.com/blog/reinforcement-learning-infrastructure-problem
- https://modal.com/blog/reinforcement-learning-infrastructure-problem?utm_source=chatgpt.com
- https://modal.com/pricing
- https://modal.com/pricing?utm_source=chatgpt.com
- https://openpipe.ai/blog/art-e-mail-agent
- https://openpipe.ai/blog/art-e-mail-agent?utm_source=chatgpt.com
- https://openpipe.ai/blog/openpipe-training-inference-migrating-to-wandb
- https://openpipe.ai/blog/openpipe-training-inference-migrating-to-wandb?utm_source=chatgpt.com
- https://openpipe.ai/blog/ruler
- https://openpipe.ai/blog/ruler?utm_source=chatgpt.com
- https://openpipe.ai/blog/serverless-rl
- https://openpipe.ai/blog/serverless-rl?utm_source=chatgpt.com
- https://openpipe.ai/blog/summary-rl
- https://openpipe.ai/blog/summary-rl?utm_source=chatgpt.com
- https://platform.openai.com/pricing?client_id=1425989515.1786924802
- https://platform.openai.com/pricing?client_id=1425989515.1786924802&utm_source=chatgpt.com
- https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Super-and-Lightning/
- https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Super-and-Lightning/?utm_source=chatgpt.com
- https://thinkingmachines.ai/tinker/pricing/
- https://thinkingmachines.ai/tinker/pricing/?utm_source=chatgpt.com
- https://tinker-docs.thinkingmachines.ai/tinker/
- https://tinker-docs.thinkingmachines.ai/tinker/?utm_source=chatgpt.com
- https://wf.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens
- https://wf.coreweave.com/forge-pricing
- https://wf.coreweave.com/forge-pricing?utm_source=chatgpt.com
- https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement?trk=article-ssr-frontend-pulse_little-text-block
- https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com
- https://www.coreweave.com/blog/post-training-at-the-frontier
- https://www.coreweave.com/companies/weights-and-biases
- https://www.coreweave.com/companies/weights-and-biases?utm_source=chatgpt.com
- https://www.coreweave.com/events/fine-tune-and-evaluate-an-ai-agent
- https://www.coreweave.com/events/fine-tune-and-evaluate-an-ai-agent?utm_source=chatgpt.com
- https://www.coreweave.com/forge-pricing
- https://www.coreweave.com/forge-pricing/inference-agents
- https://www.coreweave.com/forge-pricing/inference-agents?utm_source=chatgpt.com
- https://www.coreweave.com/forge-pricing?refer=similarlabs_model-deployment_coreweave
- https://www.coreweave.com/forge-pricing?refer=similarlabs_model-deployment_coreweave&utm_source=chatgpt.com
- https://www.coreweave.com/news/coreweave-acquires-marimo-to-unify-the-generative-ai-developer-workflow
- https://www.coreweave.com/news/coreweave-acquires-marimo-to-unify-the-generative-ai-developer-workflow?utm_source=chatgpt.com
- https://www.coreweave.com/news/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent?trk=public_post_comment-text
- https://www.coreweave.com/news/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent?trk=public_post_comment-text&utm_source=chatgpt.com
- https://www.coreweave.com/news/coreweave-to-acquire-openpipe-leader-in-reinforcement-learning
- https://www.coreweave.com/news/coreweave-to-acquire-openpipe-leader-in-reinforcement-learning?utm_source=chatgpt.com
- https://www.coreweave.com/products/coreweave-forge
- https://www.coreweave.com/products/coreweave-forge/serverless-rl
- https://www.coreweave.com/products/coreweave-forge/serverless-rl?utm_source=chatgpt.com
- https://www.coreweave.com/products/coreweave-forge?utm_source=chatgpt.com
- https://www.sec.gov/Archives/edgar/data/1769628/000176962826000465/crwv-20260930.htm
- https://www.sec.gov/Archives/edgar/data/1769628/000176962826000465/crwv-20260930.htm?utm_source=chatgpt.com
- https://www.together.ai/post-training?trk=public_profile__reactions-text
- https://www.together.ai/post-training?trk=public_profile__reactions-text&utm_source=chatgpt.com
- https://www.together.ai/pricing?sid=829bca31-1052-41fb-9a5b-4baca8e62270
- https://www.together.ai/pricing?sid=829bca31-1052-41fb-9a5b-4baca8e62270&utm_source=chatgpt.com
- https://you.com/resources/introducing-inference-router
- https://you.com/resources/introducing-inference-router?utm_source=chatgpt.com
