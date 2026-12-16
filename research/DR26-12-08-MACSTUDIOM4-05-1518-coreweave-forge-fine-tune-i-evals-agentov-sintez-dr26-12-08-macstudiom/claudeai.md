# DR26-12-08-MACSTUDIOM4-05-1518 — raw report from claudeai

> Unedited output of one model. Our reconciled synthesis is the page one level up.

---
source: claude.ai Research (590983a Max, Fable 5.2 Extra)
chat: https://приватный чат
dr_id: DR26-12-08-MACSTUDIOM4-05-1518
collected: 2026-12-08T23:43:53.915Z
---

# CoreWeave Forge и дообучение агентов: продукты, цены, кейсы, альтернативы и риски (по состоянию на 8 декабря 2026)

Главный вывод: CoreWeave Forge (анонсирован 30.09.2026, дата подтверждена первоисточником) — это реальный и уже платный пакет. В него сведены W&B Models/Weave, OpenPipe (ART/RULER → Serverless RL), marimo (→ Notebooks), Serverless SFT/RL, инференс и Agent Lens. Но подтверждённый публичный кейс дообучения с метриками «до/после» с названным клиентом всего один: You.com + NVIDIA на Nemotron 3.5 Lightning. Его измеряла сама совместная команда, независимой проверки нет. До конца 2026 года официально бесплатны только Insights и онлайн‑LLM‑судьи в Agent Lens. Обучение в Serverless SFT/RL уже стоит $2.70 за GPU‑час. Бесплатный период public preview фактически закончился, хотя часть документации до сих пор говорит обратное.

## TL;DR

- **Продукты и цены (факт).** Forge Free — $0/мес. Forge Pro — от $60/мес, только для команд меньше 50 сотрудников. Enterprise — по договору. Serverless SFT и Serverless RL — $2.70 за GPU‑час активного обучения; инференс, роллауты и хранение оплачиваются отдельно. «Бесплатно до конца 2026» относится только к Insights и online LLM judges в Agent Lens. ARIA и кредит на инференс $5/мес в Pro бесплатны «на ограниченное время» без даты окончания. Model Distillation бесплатна на время Private Preview, ARENA — для «квалифицированных» команд.
- **Кейсы (факт + оценка).** You.com/NVIDIA/CoreWeave: SFT + GRPO‑RL дали на BrowseComp рост с 36.97% до 45.45% и сокращение вызовов инструментов со 168 до 115. Цифры опубликованы самими участниками, независимой репликации нет. Остальные «кейсы» — либо демо OpenPipe (ART·E: Qwen 2.5 14B «обходит o3»), либо клиенты, использующие только трассировку и инференс без дообучения (MasterClass, Cline, Grammarly), либо клиенты без опубликованных метрик (Canva, SquadStack).
- **Позиционирование и риски (оценка).** Главное отличие CoreWeave — замкнутый цикл «прод‑трейсы → датасет → SFT/RL → автохостинг LoRA → оценка» в одном аккаунте. Конкуренты продают отдельные звенья: Together и Fireworks — дешёвый SFT за токен, Tinker — низкоуровневый API для обучения, Modal — «голые» GPU по секундам. OpenAI RFT сворачивается. Цена этой связности — привязка к экосистеме: сервисный слой работает только на CoreWeave. Добавляются метрируемые «хвосты» (Weave $0.10/МБ = $100/ГБ), депрекейты моделей и финансовый профиль CoreWeave: долг $46.9 млрд на 30.09.2026 (recourse $41.6 млрд, non‑recourse $5.27 млрд, по разбору 10‑Q на sec-api.io), два клиента дают 54% выручки за 3 кв. 2026.

## Key Findings

### 1. Вебинар 8 декабря 2026

- **Факт.** «CoreWeave Virtual Workshop: Fine-Tune and Evaluate an AI Agent» проходит 8 декабря 2026 года в 11:30 ET / 8:30 PT и длится 90 минут. Ведущий — Travis DePuy, Senior Account Solutions Architect в CoreWeave. Регистрация закрыта («Sold Out»). Источник: https://luma.com/wandb-dpo1 (страница открыта 08.12.2026).
- **Факт.** Программа: базовая модель плохо справляется с задачей «логистики в пустыне», участники запускают задачу на CoreWeave Inference и смотрят поведение модели в Agent Lens. Затем они находят ошибки, дообучают LoRA‑адаптер с отслеживанием в Weights & Biases Models и обслуживают обновлённую модель на CoreWeave Inference. В конце задача перезапускается, и трейсы и оценки сравниваются. Обещан разбор того, когда дообучение — правильный инструмент, а когда нет. Призы: топ‑3, за первое место — Ray‑Ban Meta. Тот же источник.
- **Оценка.** В описании нет Serverless RL, ART, RULER, marimo/Notebooks и ARENA. Скорее всего, показывают Serverless SFT (LoRA) → Serverless Inference → Agent Lens, а не RL.

### 2. Дата запуска Forge — подтверждена

- **Факт.** Пресс‑релиз Business Wire «CoreWeave Forge Launches…» датирован 30 сентября 2026 года, Сан‑Франциско, конференция Fully Connected 2026. В нём MasterClass и Canva названы компаниями, «уже строящими на Forge»: https://finance.yahoo.com/technology/ai/articles/coreweave-forge-launches-turning-ai-130000595.html. Блог CoreWeave (Chen Goldberg) опубликован 30.09.2026: https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement
- **Факт.** По словам Unite.ai, сайт Forge прямо говорит: «Weights & Biases is now CoreWeave Forge», и старые учётные данные W&B работают. Источник: https://www.unite.ai/coreweave-launches-forge-development-layer-for-models-and-agents/ (30.09.2026).

## Details

### 3. Продукты: что это, что входит, цена, что бесплатно

Все цены взяты со страниц, открытых 08.12.2026, если не указано иное.

| Продукт | Что это | Цена / лимиты | Что бесплатно | Статус пометки | Источник (дата) |
|---|---|---|---|---|---|
| CoreWeave Forge (зонтик) | Слой разработки: Agent Lens, Registry, Sandboxes, Notebooks, Training, Inference, ARIA, Automations, W&B Models | Free $0/мес; Pro от $60/мес с помесячной оплатой вперёд, 30‑дневный триал, только для команд <50 сотрудников; Enterprise — custom, счёт раз в год вперёд | Free‑тариф; академическая лицензия «free forever»: функции Pro, 200 ГБ, 25 ГБ/мес Weave, до 100 мест | факт | https://wf.coreweave.com/forge-pricing (страница цен, 08.12.2026); https://www.coreweave.com/products/coreweave-forge |
| W&B Models | Трекинг экспериментов, свипы, реестр | Места: Free до 5, Pro до 10. Хранилище: Free 5 ГБ, Pro 100 ГБ, сверх — $0.03/ГБ | Free‑тариф (только личное использование) | факт | https://wf.coreweave.com/forge-pricing |
| W&B Weave | Трассировка, оценки, LLM‑as‑judge, прод‑мониторинг | Ингест: Free 1 ГБ/мес, Pro 1.5 ГБ/мес, сверх — $0.10/МБ (Pro) и $0.20/МБ (Enterprise) | Квоты Free | факт | https://wf.coreweave.com/forge-pricing |
| Serverless SFT | Управляемое LoRA‑дообучение с учителем на CoreWeave | $2.70 за GPU‑час активного обучения, поминутная пропорция. Генерация датасета, инференс, оценка и хранение — отдельно | Нет; бесплатное обучение на время public preview больше не действует по странице цен | факт; противоречие в документации — см. Caveats | https://www.coreweave.com/forge-pricing/post-training |
| Serverless RL (ART, RULER) | Управляемый RL (GRPO) поверх открытого ART от OpenPipe; RULER — LLM‑судья, ранжирующий траектории | $2.70 за GPU‑час; роллауты и инференс — по тарифам Serverless Inference, хранение — отдельно | ART и RULER — open source (Apache‑2.0); 5 ГБ хранения бесплатно (около 30 LoRA) | факт | https://www.coreweave.com/forge-pricing/post-training; https://docs.coreweave.com/products/post-training/serverless-training/usage-limits; https://art.openpipe.ai/fundamentals/ruler/ |
| Serverless Inference | Открытые модели через единый API с оплатой за токены; LoRA‑модели после SFT/RL хостятся автоматически | Пример: Nemotron 3.5 Super VL — $0.15 вход / $0.02 кэш / $0.47 выход за 1M токенов. LoRA тарифицируется по цене базовой модели без платы за хостинг | В Pro кредит $5/мес «на ограниченное время»; во Free инференса нет | факт | https://www.coreweave.com/products/coreweave-forge/serverless-inference; https://docs.coreweave.com/products/inference/serverless/lora |
| Agent Lens | Наблюдаемость агентов: OTel‑трейсы, семантические кластеры ошибок, кастомные LLM‑судьи, превращение сбоев в тест‑кейсы; статус Preview | Трассировка и оценка входят во все тарифы | **Insights и online LLM judges бесплатны до конца 2026 года**; дальнейшая цена не объявлена | факт (бесплатность); цифра вендора: «+20% к обнаружению сбоев, исправление вдвое дешевле» | https://www.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens; https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement (30.09.2026) |
| ARIA | Исследовательский агент: анализ прогонов, предложения экспериментов, код в GitHub | Тариф по токенам агента | Free и Pro — «For a limited time», без даты окончания | факт | https://wf.coreweave.com/forge-pricing |
| Sandboxes | Изолированные CPU/GPU‑среды для агентов, RL и оценок | Поминутный (по мс) учёт CPU и памяти, GPU — в Private Preview. По данным стороннего трекера: $0.128 за CPU‑ядро‑час и $0.0212 за GiB‑час; 22.10.2026 бесплатные кредиты заменены метрированием | Во Free недоступны | факт (структура); сторонний трекер (ставки) | https://www.coreweave.com/forge-pricing/inference-agents; https://www.usagepricing.com/blueprint/weights-biases |
| Model Distillation | Дистилляция в меньшую открытую модель с head‑to‑head‑оценкой | — | Бесплатна на время Private Preview | факт | https://wf.coreweave.com/forge-pricing |
| OpenPipe | Сделка анонсирована 03.09.2025; команда стала RL‑командой CoreWeave. Serverless RL запущен 08.10.2025 | Старый сервис OpenPipe не принимает новую работу после 30.07.2026, клиенты переведены в W&B | — | факт (сделка); вторичный источник (закрытие сервиса) | https://coreweave.com/news/coreweave-to-acquire-openpipe-leader-in-reinforcement-learning; https://startups.rip/company/openpipe |
| marimo | Реактивные Python‑ноутбуки; сделка анонсирована 30.10.2025; в Forge стали «CoreWeave Notebooks» | Сам ноутбук — open source, «free, open-source, and permissively licensed» | Open‑source marimo | факт | https://www.coreweave.com/news/coreweave-acquires-marimo-to-unify-the-generative-ai-developer-workflow; https://simonwillison.net/2025/Oct/31/coreweave-acquires-marimo/ |
| CoreWeave ARENA | Лаборатория оценки своей нагрузки на инфраструктуре и в Forge с экспертом CoreWeave; запуск 05.02.2026; типичный цикл — 14 дней | — | «Free for qualified teams» | факт; цифры вендора: «>2× производительности», «~30% снижения TCO» у неназванных клиентов | https://www.coreweave.com/coreweave-arena; https://www.businesswire.com/news/home/20260205676969/en/Introducing |

**Итог по вопросу «что бесплатно до конца 2026».**
- **Явно датировано концом 2026 — факт:** только Insights и online LLM judges в Agent Lens.
- **Бесплатно «на ограниченное время» без даты — факт:** ARIA на Free и Pro; кредит $5/мес на инференс в Pro.
- **Бесплатно на время превью — факт:** Model Distillation.
- **Serverless SFT/RL сейчас не бесплатны — факт по странице цен.** Утверждение «обучение бесплатно до конца 2026» в первоисточниках **не найдено**.

### 4. Таблица кейсов клиентов

| # | Клиент | Базовая модель | Метод | Метрика до → после | Кто измерял | Независимая проверка | URL первоисточника | Дата |
|---|---|---|---|---|---|---|---|---|
| 1 | You.com + NVIDIA (с CoreWeave) | NVIDIA Nemotron 3.5 Lightning (30B‑A3B) | SFT: 4,932 трейса, около 1 ч на 4× HGX B200. Затем RL (GRPO, бинарная награда от LLM‑судьи): 1,480 задач, около 8 ч; всего около 9 ч обучения в рамках трёхнедельного спринта, начатого в начале сентября 2026 (блог CoreWeave). Работа на CoreWeave RL Rollouts (Hot‑Load), не Serverless RL | BrowseComp: 36.97% → 45.45% (+22.94% отн.). Вызовы инструментов: 168 → 115 на задачу (в блоге −31.55%, в других постах −30.24%). По блогу CoreWeave, самый быстрый delta Hot‑Load был примерно в 15× быстрее среднего cold‑start‑редеплоя (бенчмарк: 4 реплики на GB300 NVL72) | Совместная команда вендора и клиента; авторы блога — Ching‑Chia Wang (CoreWeave), Eddy Nassif (You.com), Aastha Jhunjhunwala (NVIDIA). Карточка модели You.com помечает результат как «self-reported» | **Нет** | https://www.coreweave.com/blog/post-training-at-the-frontier ; https://huggingface.co/youdotcom/nemotron35-rl-step32-20260925 ; https://x.com/CoreWeave/status/2114773756325347494 | 22.10.2026 (блог); 26.10.2026 (X) |
| 2 | OpenPipe, внутреннее демо ART·E (не клиент) | Qwen 2.5 14B | RL (GRPO) + RULER | По данным вендора, точность выше o3, задержка ниже в 5×, стоимость ниже в 64× | OpenPipe | Нет | https://threadreaderapp.com/thread/1943723142054391997.html ; https://openpipe.ai/blog/art-e | 2025 |
| 3 | OpenPipe, бенчмарк Serverless RL (не клиент) | Qwen 2.5 14B (задача ART·E) | RL: Serverless против локального H100 | Стоимость прогона −40%; время 22 ч → 16 ч (−28%); качество «не пострадало» | OpenPipe/W&B | Нет | https://openpipe.ai/blog/serverless-rl | окт. 2025 |
| 4 | 4 «production tasks» неназванных клиентов | Малые модели Qwen 2.5 | RL (GRPO) + RULER | На всех 4 задачах лучше лучшей промптованной фронтир‑модели; на 3 из 4 лучше ручной функции награды | OpenPipe | Нет | https://news.ycombinator.com/item?id <tg-id> ; https://art.openpipe.ai/fundamentals/ruler/ | июль 2025 |
| 5 | Неназванный клиент OpenPipe | н/д | Промпт → оптимизация промпта (GEPA, аналог APO) → RL | ~50% → 56% (GEPA) → 96% (RL) | OpenPipe, пересказ Latent Space | Нет; метрики задачи не раскрыты | https://latent.space/reading/why-rl-won-openpipe/ | 2026 (точная дата не установлена) |
| 6 | Учебный проект «Fine-Tune an Open Model» (автор — viktoriasemaan; аффилиация не проверена) | Nemotron 3.5 Lightning | Serverless SFT на 243 примерах | На 38 отложенных рыночных днях: ошибочные решения 5 → 2 по оценке обоих судей; стоимость прогона ниже в 3×; обучение стоило $0.57 | Автор туториала | Нет | https://github.com/viktoriasemaan/ai-cloud-tutorials/pull/1 | дата не установлена |
| 7 | MasterClass | н/д | **Без дообучения**: трассировка и мониторинг агентов-учителей в W&B Weave | Метрик качества нет; около 10 агентов на одно взаимодействие с учеником | Клиент и вендор (пресс‑релиз) | — | https://www.coreweave.com/news/coreweave-ai-cloud-platform-powers-masterclasss-ai-teaching-agents ; https://siliconangle.com/2026/10/06/ai-teaching-agents-masterclass-tackles-tutoring-costs-fullyconnected/ | 13.08.2026; 06.10.2026 |
| 8 | Canva | н/д | Не раскрыт | Нет | — | — | https://finance.yahoo.com/technology/ai/articles/coreweave-forge-launches-turning-ai-130000595.html | 30.09.2026 |
| 9 | Cline / Grammarly | открытые модели / н/д | **Без дообучения**: Serverless Inference (Cline), Dedicated Inference (Grammarly) | Нет | Вендор | — | https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement | 30.09.2026 |
| 10 | SquadStack.ai | н/д | Заявлено как «will use Serverless RL» | Нет | Вендор | — | https://investors.coreweave.com/news/news-details/2025/CoreWeave-Launches-First-Publicly-Available-Serverless-Reinforcement-Learning-Capability-to-Build-Reliable-AI-Agents/default.aspx | 08.10.2025 |

**Как читать таблицу (оценка).**
- Единственный кейс с названным внешним клиентом, базовой моделью, методом и метриками — №1. Его авторы — сами участники; эффект смешан со сменой поискового инструмента: базовая линия использовала «default search tool», обученная модель — поиск You.com. Сам блог CoreWeave «Post-Training at the Frontier» (22.10.2026) признаёт, что настройка поисковых эндпоинтов You.com улучшила результат примерно на 4% ещё до начала обучения (в блоге — «~4%», а не «4 п.п.»).
- Кейсы №2–5 — данные OpenPipe о собственных демо или анонимных клиентах.
- Кейсы №7–10 вообще не связаны с дообучением весов.
- Отдельного продукта или кейса CoreWeave с названием «APO (automatic prompt optimization)» в первоисточниках не найдено. Ближайший аналог — сравнение GEPA и RL в кейсе №5.

### 5. Зачем это клиентам: боль, альтернативы, отличия

**Бизнес‑боль (цифры и позиция вендора).** По формулировке CoreWeave, производственные трейсы не попадают в следующий цикл обучения, потому что наблюдаемость, данные, обучение и оценка живут в инструментах разных вендоров. Forge продаётся как связанный цикл «run → observe → curate → improve → evaluate». Источник: https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement (30.09.2026). Вторая боль — стоимость и задержка фронтир‑API для узких агентных задач: малая открытая модель после RL дешевле, быстрее и иногда точнее. Это подтверждают кейсы №1–5, но только данными вендора.

**Альтернативы (цены на конец 2026).**

| Платформа | Модель тарификации дообучения / RL | Ключевые цифры | Статус пометки | Источник (дата) |
|---|---|---|---|---|
| CoreWeave Forge | SFT и RL — за GPU‑час активного обучения; инференс по токенам; LoRA хостится автоматически по цене базовой модели | $2.70/GPU‑час | факт | https://www.coreweave.com/forge-pricing/post-training (08.12.2026) |
| Together AI | SFT/DPO — за 1M токенов; отдельный Post‑Training для своих RL/SFT‑циклов — за GPU‑время | LoRA SFT до 16B — $0.48/1M (по другому обзору от $0.34/1M, минимум $4 за задачу). Post‑Training — $9/GPU‑час на HGX B200 по акции до 14.12.2026, обычная цена $11 | сторонние обзоры; расхождение $0.48 и $0.34 не разрешено | https://www.morphllm.com/together-ai-pricing (окт. 2026); https://fruitpunch.ai/review/together-ai (20.11.2026) |
| Fireworks AI | SFT/DPO — за 1M токенов; RFT — по on‑demand ставке GPU‑часа | LoRA SFT до 16B — $0.50/1M; RFT — $7/ч за H100/H200 и $10/ч за B200 (июль 2026); трекер сообщает о повышении on‑demand ставок до $8–20/ч с 01.09.2026; дообученные модели обслуживаются по цене базовых | сторонние обзоры; есть расхождение | https://www.morphllm.com/fireworks-ai-pricing ; https://www.usagepricing.com/blueprint/fireworks-ai |
| Modal | Голые serverless‑GPU с посекундной оплатой; RL/SFT пишете сами (TRL, verl, Unsloth) | H100 — $0.001097/с (около $3.95/ч) по снимку от 01.12.2026; другой обзор даёт $0.001192/с (около $4.29/ч); Starter — $30 кредитов в месяц | сторонние обзоры; расхождение | https://www.usagepricing.com/blueprint/modal ; https://www.beam.cloud/blog/modal-pricing-explained |
| Thinking Machines Tinker | Низкоуровневый API обучения (LoRA), оплата за токены prefill / sample / train | Qwen3‑8B: $0.195 / $0.60 / $0.44 за 1M. Многие модели в прайсе помечены «Retiring Dec 14, 2026». Сообщение о снижении цен до 71% (07.12.2026) не подтверждено первоисточником | факт (документация); снижение цен не проверено | https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ ; https://wpnews.pro/news/tinker-price-cuts-is-cached-prefill-really-71-cheaper-claimed-vs-verified |
| OpenAI RFT | Почасовая оплата обучения | o4‑mini RFT — $100 за час обучения. Платформа дообучения сворачивается: новые организации не принимаются с 07.05.2026, новые задачи нельзя создать после 06.01.2027, o4‑mini отключается 23.10.2026 | сторонние обзоры; первоисточник OpenAI не открывался | https://www.nops.io/blog/openai-api-pricing/ ; https://guptadeepak.com/tools/top-8-fine-tuning-model-customization-platforms-2026/ |

**Чем CoreWeave отличается.**
- **Факт.** Только у CoreWeave в одном аккаунте есть трейсы агентов (Weave/Agent Lens), SFT, RL с готовым LLM‑судьёй (RULER), автохостинг каждого чекпоинта на Serverless Inference и сравнение «до/после». Платформа заявлена как открытая для других облаков и моделей, артефакты хранятся в портативных форматах в Registry. Источники: https://www.coreweave.com/products/coreweave-forge ; https://docs.coreweave.com/training/sft-training
- **Оценка.** По цене за час обучения CoreWeave ($2.70/GPU‑ч) выглядит дешевле RFT у Fireworks ($7+/ч) и OpenAI ($100/ч). Но тип GPU в прайсе CoreWeave не указан, а RL‑роллауты оплачиваются отдельно, поэтому прямое сравнение некорректно.
- **Оценка.** Для чистого SFT на малых моделях Together и Fireworks с оплатой за токен могут оказаться дешевле и проще. Tinker и Modal дают больше контроля, но требуют своей инженерии. Преимущество CoreWeave — в связке наблюдаемости и обучения, а не в цене одного прогона.
- **Оценка.** Уход OpenAI из дообучения освобождает рынок для провайдеров открытых моделей. Это аргумент в пользу CoreWeave, Together, Fireworks и Tinker одновременно, а не одного CoreWeave.

### 6. Риски и ограничения

**6.1. Цифры вендора без независимой проверки**
- Agent Lens: «+20% обнаружения сбоев, исправление вдвое дешевле» — https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement (30.09.2026).
- Serverless RL: «−40% стоимости, −28% времени» на собственном демо OpenPipe — https://openpipe.ai/blog/serverless-rl
- ARENA: «>2× производительности» и «~30% снижения TCO» у неназванных клиентов — https://www.businesswire.com/news/home/20260205676969/en/Introducing (05.02.2026).
- RL Rollouts: «15× быстрее перезагрузка» — это лучший delta Hot‑Load против среднего cold‑start, а не медианы — https://www.coreweave.com/blog/post-training-at-the-frontier
- Независимый аналитик Futurum отдельно отмечает, что RL Rollouts в превью и пока нет названных клиентов, кроме демо на запуске: https://futurumgroup.com/insights/coreweave-fully-connected-2026-forge-brings-frontier-lab-rl-to-every-ai-team/ (06.10.2026).

**6.2. Скрытые затраты**
- **Факт.** Weave‑ингест сверх квоты стоит $0.10/МБ, то есть около $100/ГБ (Pro), и $0.20/МБ (Enterprise). В учёт входят метаданные трейсов, промпты и ответы. Источники: https://wf.coreweave.com/forge-pricing ; https://markaicode.com/pricing/wandb-weave-pricing/ (17.11.2026).
- **Факт.** Цена RL ≠ $2.70/ч. Роллауты, оценки и LLM‑судьи (RULER) тарифицируются по ставкам инференса, хранение чекпоинтов — отдельно. Источник: https://docs.coreweave.com/products/post-training/serverless-training/usage-limits
- **Факт.** Pro оплачивается помесячно вперёд, за снятые места деньги не возвращаются. Enterprise оплачивается за год вперёд. Pro закрыт для компаний от 50 сотрудников и имеет «rate limits and performance constraints». Источник: https://wf.coreweave.com/forge-pricing
- **Факт.** После 2026 года цена Insights и LLM‑судей Agent Lens не объявлена; у ARIA и кредита $5 нет даты окончания. Источник тот же.
- **Факт (сторонний трекер).** Каталог Serverless Inference сократился с 28 до 20 моделей; для снятых моделей опубликованной цены больше нет. LoRA, обученная на снятой базовой модели, теряет хостинг. В ART 05.10.2026 убрали Qwen3.6‑27B. Источники: https://www.usagepricing.com/blueprint/activity/weights-biases-2026-10-22-inference-catalog-cut-to-20 ; https://github.com/OpenPipe/ART/pull/1189
- **Факт.** Внутренний egress в Sandboxes бесплатен, а у CoreWeave есть программа Zero Egress Migration. Плата за выгрузку данных в сам Forge в просмотренных первоисточниках не описана — для договора это вопрос к вендору. Источник: https://www.coreweave.com/forge-pricing/inference-agents
- **Оценка.** Минимальных обязательств для Free и Pro нет. Объёмные скидки на Weave требуют годового контракта.

**6.3. Привязка к экосистеме**
- **Оценка независимого аналитика.** Futurum: сервисный слой Forge — Sandboxes, Serverless RL и инференс — работает только на CoreWeave, бесплатный тариф завязан на вычисления CoreWeave. Поэтому «открытость» Forge — это и воронка в облако CoreWeave. Источник: https://futurumgroup.com/insights/coreweave-fully-connected-2026-forge-brings-frontier-lab-rl-to-every-ai-team/ (06.10.2026).
- **Факт / смягчающие обстоятельства.** ART, RULER и marimo остаются open source. LoRA‑веса можно сохранить локально или у третьей стороны, артефакты хранятся в «open, portable formats». Источники: https://docs.coreweave.com/training/sft-training ; https://www.coreweave.com/products/coreweave-forge
- **Оценка.** Реальный lock‑in создают не веса, а накопленные трейсы, датасеты, судьи и оценки в Weave/Agent Lens, а также тарификация RL‑роллаутов на инфраструктуре CoreWeave.

**6.4. Финансовые риски CoreWeave (SEC)**
- **Факт.** 10‑Q за 3 кв. 2026: https://www.sec.gov/Archives/edgar/data/1769628/000176962826000465/crwv-20260930.htm (подан 12.11.2026, accession 0001769628-26-000465 по данным sec-api.io; копия на IR‑сайте: https://s205.q4cdn.com/133937190/files/doc_financials/2026/q3/CoreWeave-Inc-10-Q-Q3-2026.pdf).
  - **Концентрация клиентов.** «Customer B» дал 30% выручки 3 кв., «Customer A» — 24%. За 9 месяцев доли составили 33% и 26%. Годом ранее один клиент давал 67%.
  - **Долг на 30.09.2026, $ млн.** Recourse: текущий 9,183, долгосрочный 32,417. Non‑recourse: текущий 1,389, долгосрочный 3,884. В сумме $46.9 млрд — это совпадает с разбором 10‑Q на sec-api.io (recourse $41.6 млрд, non‑recourse $5.27 млрд; основной долг по номиналу — $47.51 млрд).
  - **Мета.** По 8‑K от 09.04.2026 (в пересказе sec-api.io) Meta обязалась заплатить около $21 млрд по заказу от 31.03.2026 с мощностями до 20.12.2032; ранее — до около $14.2 млрд до декабря 2031. Компания ожидает, что концентрация на ограниченном числе крупных клиентов сохранится.
- **Факт.** 10‑Q за 2 кв. 2026 содержит раздел «Risks Related to Our Indebtedness» о «substantial indebtedness»: https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000366/crwv-20260630.htm. Выручка за 2 кв. 2026 — $2,575.0 млн (+112% год к году) по 8‑K Ex 99.1 от 11.08.2026 в пересказе sec-api.io; ту же цифру приводит TokenPost: https://www.tokenpost.com/news/technology/25893
- **Вторичные источники, сверены не построчно.** Выручка 3 кв. 2026 — $3.66 млрд, GAAP‑чистый убыток — $(709) млн: https://dev.to/dicaria_data/coreweave-says-nine-of-the-top-ten-ai-labs-are-customers-its-10-q-shows-two-customers-at-54-2ckb. Дебиторская задолженность по 10‑Q за 3 кв. 2026 в пересказе sec-api.io: 33%, 18%, 14% и 12% у четырёх клиентов (в сумме 77%). Бэклог — $132.5 млрд: https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
- **Оценка.** Для покупателя Forge прямой риск невысок: это недорогая подписка, а веса переносимы. Но выручка Forge ничтожна на фоне GPU‑бизнеса с высоким долгом, поэтому приоритеты, цены и депрекейты продуктов разработчиков могут меняться быстро. Пример — переход Serverless Training из бесплатного превью в платный режим вокруг запуска Forge.

## Recommendations

1. **Для пилота (решение «да», с ограничениями).**
   - Используйте Forge Pro (30‑дневный триал) или Free. Пилот стоит строить вокруг вопроса «улучшает ли SFT/RL наш агент на нашей метрике», а не вокруг цифр вендора.
   - Бюджет на один эксперимент в масштабе туториала невелик: в кейсе №6 обучение стоило $0.57. Но заранее лимитируйте Weave‑ингест (семплирование трейсов) и учитывайте инференс на роллауты и LLM‑судью.
2. **До 31.12.2026.** Используйте бесплатные Insights и онлайн‑судей Agent Lens, чтобы собрать карту сбоев продакшен‑агента. Это самый дешёвый способ понять, нужна ли вообще работа с весами или хватит промпта и харнесса. Вебинар 8 декабря на это и нацелен.
3. **Контроль переносимости.**
   - Выгружайте LoRA‑адаптеры и датасеты после каждого успешного прогона.
   - Выбирайте базовые модели с долгим горизонтом поддержки, учитывая сокращение каталога и депрекейты.
   - Держите судей и оценки воспроизводимыми вне Weave (open source RULER/ART).
4. **Сравнение с альтернативами.**
   - Для чистого SFT на малой модели сделайте контрольный прогон на Together или Fireworks с оплатой за токен.
   - Для нестандартного RL сравните с Tinker.
   - На OpenAI RFT не стройте планы: платформа сворачивается.
5. **Переговоры по Enterprise.** Зафиксируйте в договоре цены Agent Lens после 2026 года, ставки на роллауты и инференс, сроки поддержки базовых моделей, условия выгрузки данных и SLA. Учитывайте, что концентрация выручки и долг CoreWeave — фактор долгосрочной стабильности продуктовой линейки.

## Caveats

- **Противоречие в документации (факт).** Страница цен и раздел «About serverless training» говорят о $2.70/GPU‑ч. При этом страница Usage limits местами всё ещё содержит «Training is free during the public preview period» (возможно, устаревшая копия), а старая страница W&B Training Pricing тоже обещает бесплатное обучение. Точная дата перехода на платную модель в первоисточниках не найдена; вероятно, это период запуска Forge, конец сентября — начало октября 2026 (оценка). Источники: https://docs.coreweave.com/products/post-training/serverless-training ; https://wandb.ai/site/pricing/training/
- **Противоречие на странице цен (факт).** Лимит контекста для SFT указан как 64K в тексте и как 32K во встроенных структурированных данных той же страницы.
- **Расхождения в метриках (факт).** Сокращение вызовов инструментов в кейсе You.com в разных публикациях CoreWeave приводится как 31.55% и 30.24%, в карточке модели — как −32%.
- **Ограничения источников.** Цены Together, Fireworks, Modal и OpenAI взяты из сторонних обзоров и трекеров, а не со страниц самих вендоров. Между обзорами есть расхождения, они указаны в таблице. Перед закупкой их нужно перепроверить на сайтах вендоров.
- **Чего не найдено.** Не найдено ни одной независимой (третьей стороной) репликации результатов дообучения на CoreWeave, ни одного опубликованного кейса Canva с метриками и ни одного кейса с отдельным продуктом «APO».
- **Дата исследования.** Все данные актуальны на 8 декабря 2026 года. Бесплатные периоды и каталоги моделей меняются часто.

## Источники (md_citations)
- https://www.unite.ai/coreweave-launches-forge-development-layer-for-models-and-agents/
- https://futurumgroup.com/insights/coreweave-fully-connected-2026-forge-brings-frontier-lab-rl-to-every-ai-team/
- https://www.coreweave.com/blog/post-training-at-the-frontier
- https://www.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens
- https://www.coreweave.com/forge-pricing/post-training
- https://docs.coreweave.com/products/post-training/serverless-training/usage-limits
- https://luma.com/wandb-dpo1
- https://www.hpcwire.com/aiwire/2026/09/30/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent/
- https://finance.yahoo.com/technology/ai/articles/coreweave-forge-launches-turning-ai-130000595.html
- https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement
- https://www.coreweave.com/products/coreweave-forge
- https://wf.coreweave.com/forge-pricing
- https://art.openpipe.ai/fundamentals/ruler/
- https://startups.rip/company/openpipe
- https://docs.coreweave.com/products/inference/serverless/lora
- https://www.coreweave.com/products/coreweave-forge/serverless-inference
- https://www.usagepricing.com/blueprint/activity/weights-biases-2026-10-22-inference-catalog-cut-to-20
- https://www.usagepricing.com/blueprint/weights-biases
- https://www.coreweave.com/forge-pricing/inference-agents
- https://coreweave.com/news/coreweave-to-acquire-openpipe-leader-in-reinforcement-learning?amp=&amp=&amp=&amp=
- https://www.coreweave.com/news/coreweave-acquires-marimo-to-unify-the-generative-ai-developer-workflow
- https://simonwillison.net/2025/Oct/31/coreweave-acquires-marimo/
- https://www.coreweave.com/coreweave-arena
- https://futurumgroup.com/insights/coreweave-arena-is-ai-production-readiness-redefined/
- https://www.businesswire.com/news/home/20260205676969/en/Introducing
- https://x.com/JayTL00/status/2068440285642977476
- https://prompts.brightcoding.dev/blog/stop-wasting-money-on-prompt-engineering-train-agents-with-art-instead
- https://threadreaderapp.com/thread/1943723142054391997.html
- https://github.com/openpipe/art
- https://openpipe.ai/blog/serverless-rl?refresh=1760042248153
- https://github.com/q-qp-p/OpenPipe-ART
- https://news.ycombinator.com/item?id <tg-id>
- https://latent.space/reading/why-rl-won-openpipe/
- https://github.com/viktoriasemaan/ai-cloud-tutorials/pull/1
- https://siliconangle.com/2026/10/06/ai-teaching-agents-masterclass-tackles-tutoring-costs-fullyconnected/
- https://finance.yahoo.com/technology/ai/articles/coreweave-ai-cloud-platform-powers-120000016.html
- https://investors.coreweave.com/news/news-details/2025/CoreWeave-Launches-First-Publicly-Available-Serverless-Reinforcement-Learning-Capability-to-Build-Reliable-AI-Agents/default.aspx
- https://x.com/NVIDIAAI/status/2105818757671338444
- https://www.morphllm.com/together-ai-pricing
- https://fruitpunch.ai/review/together-ai
- https://www.morphllm.com/fireworks-ai-pricing
- https://www.usagepricing.com/blueprint/fireworks-ai
- https://www.bearplex.com/best/fine-tuning-platforms
- https://www.beam.cloud/blog/modal-pricing-explained
- https://www.usagepricing.com/blueprint/modal
- https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/
- https://omr.com/en/reviews/product/tinker/pricing
- https://wpnews.pro/news/tinker-price-cuts-is-cached-prefill-really-71-cheaper-claimed-vs-verified
- https://www.nops.io/blog/openai-api-pricing/
- https://guptadeepak.com/tools/top-8-fine-tuning-model-customization-platforms-2026/
- https://upbusinessco.com/blogs/llm-fine-tuning-cost/
- https://docs.coreweave.com/products/post-training/serverless-training
- https://plans.apis.io/plans/fireworks-ai/fireworks-ai-plans-pricing/
- https://www.spheron.network/blog/llm-fine-tuning-cost-2026-api-vs-renting-gpus/
- https://daily.dev/posts/how-to-turn-ai-production-feedback-into-better-agents-icphs0wqr
- https://x.com/CoreWeave/status/2111862376198709501
- https://www.deepinspect.ai/blog/weights-and-biases-weave-pricing
- https://markaicode.com/pricing/wandb-weave-pricing/
- https://superpowerdaily.com/posts/coreweave-launches-forge-to-connect-ai-deployment-monitoring-and-improvement
- https://github.com/OpenPipe/ART/pull/1189
- https://s205.q4cdn.com/133937190/files/doc_financials/2026/q3/CoreWeave-Inc-10-Q-Q3-2026.pdf
- https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
- https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000366/crwv-20260630.htm
- https://wandb.ai/site/pricing/training/
- https://wf.coreweave.com/blog/post-training-at-the-frontier
- https://huggingface.co/youdotcom/nemotron35-rl-step32-20260925
- https://coreweave.com/blog/closing-the-loop-between-inference-and-post-training
