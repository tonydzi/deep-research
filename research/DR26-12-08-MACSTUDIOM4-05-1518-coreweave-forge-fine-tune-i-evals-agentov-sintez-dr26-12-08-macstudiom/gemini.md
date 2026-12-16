# DR26-12-08-MACSTUDIOM4-05-1518 — raw report from gemini

> Unedited output of one model. Our reconciled synthesis is the page one level up.

---
source: gemini.google.com Deep research (почтовый ящик)
chat: https://приватный чат
dr_id: DR26-12-08-MACSTUDIOM4-05-1518
collected: 2026-12-08T23:43:11.421Z
---

Экосистема Дообучения ИИ-Агентов CoreWeave
Contents
Share & Export
Create
Дообучение и оценка ИИ-агентов на платформе CoreWeave Forge: продукты, цены, кейсы и риски

Платформа CoreWeave Forge, запущенная 30 сентября 2026 года на конференции Fully Connected (https://www.coreweave.com/news/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent, 30.09.2026)
, объединяет трекинг экспериментов Weights & Biases, пост-тренинг OpenPipe (Serverless SFT и Serverless RL на базе открытых библиотек ART и RULER), реактивные блокноты marimo, агентскую наблюдаемость Agent Lens и управляемый инференс
. По данным на четвёртый квартал 2026 года (https://www.coreweave.com/forge-pricing, https://www.coreweave.com/forge-pricing/post-training, дата на странице не указана)
, базовый тариф Forge Free стоит $0 в месяц, Forge Pro — от $60 в месяц (для команд менее 50 сотрудников), а активное обучение в Serverless SFT и Serverless RL тарифицируется по $2.70 за GPU-час, но без учёта отдельной платы за генерацию роллаутов, вызовы LLM-судей и хранение чекпоинтов
. Аналитика Insights и онлайн LLM-судьи в Agent Lens бесплатны лишь до конца 2026 года (https://www.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens, 30.09.2026)
, а Model Distillation не тарифицируется только на период Private Preview
, что формирует риск удорожания эксплуатационного контура в первом квартале 2027 года.   

На фоне закрытия self-serve дообучения OpenAI Direct — приём новых заданий прекращается 6 января 2027 года, а обслуживание дообученных моделей gpt-4o и gpt-4.1 отключается 14 января 2027 года (https://www.developersdigest.tech/models/fine-tuning, https://devtoollab.com/blog/best-ai-fine-tuning-platforms, 04.08.2026; https://www.beri.net/article/fine-tuning-pricing-openai-azure-bedrock-vertex-hosting-fee-monthly-cost-2026, 08.11.2026)
 — CoreWeave позиционирует Forge как замкнутую альтернативу на открытых весах. Однако верифицировать ключевые показатели эффективности платформы (ускорение RL-обучения в 1.4 раза при снижении цены на 40%
 и обнаружение на 20% больше критических сбоев в 10 раз дешевле пограничной LLM
) в независимых источниках не удаётся: все они представляют собой цифры вендора без независимой проверки
. Подтверждённые детали воркшопа 8 декабря 2026 года «Fine-Tune and Evaluate an AI Agent» ограничиваются именем спикера (Travis DePuy, Senior Account Solutions Architect в CoreWeave; https://luma.com/wandb-dpo1, дата на странице не указана)
, так как полная страница события на сайте CoreWeave не открылась для извлечения программы
.   

1. Продукты и цены CoreWeave Forge, включая бесплатные опции до конца 2026 года

Архитектура Forge стала итогом серии поглощений 2025 года: CoreWeave объявила о покупке Weights & Biases 4 марта 2025 года и закрыла сделку в мае 2025 года (https://investors.coreweave.com/news/news-details/2025/CoreWeave-to-Acquire-Weights--Biases---Industry-Leading-AI-Developer-Platform-for-Building-and-Deploying-AI-Applications/default.aspx, 04.03.2025; https://simonwillison.net/2025/Oct/31/coreweave-acquires-marimo/, 31.10.2025)
, приобрела OpenPipe в сентябре–октябре 2025 года
 и команду marimo в октябре 2025 года
. С 30 июля 2026 года самостоятельный сервис обучения и инференса OpenPipe был закрыт с переносом рабочих сценариев в CoreWeave (https://hokai.io/guides/hugging-face-vs-openpipe, 13.10.2026; https://openpipe.ai/blog/summary-rl)
, 30 сентября 2026 года облачные аккаунты W&B перевели на вход через Forge
, а 15 октября 2026 года прошёл этап переименования продуктов W&B, OpenPipe и marimo под единый бренд (https://layer2c.com/assessment/coreweave/, 15.10.2026)
.   

Продукт / Тариф	Состав и технические параметры	Актуальная цена и лимиты	Бесплатно до конца 2026 / Промо	Пометка, первоисточник и дата
CoreWeave Forge (Free / Pro / Enterprise)	

Единая среда цикла Run–Observe–Curate–Improve–Evaluate: W&B Models, Weave, Registry, CoreWeave Notebooks, скореры и трассировка
.

	

Free: $0/мес (до 5 мест моделей, 5 ГБ/мес хранения, 1 ГБ/мес ingestion Weave). Pro: от $60/мес (до 50 сотрудников; до 10 мест, 100 ГБ/мес хранения — далее $0.03/ГБ, 1.5 ГБ/мес ingestion — далее $0.10/МБ). Enterprise: кастомно (HIPAA, SSO, CMEK, BYO bucket, ingestion сверх квоты $0.20/МБ)
.

	

Free — $0/мес постоянно; Pro — 30-дневный триал с кредитами (https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement, 30.09.2026) + $5/мес кредит на инференс на ограниченное время
.

	

Факт (прайс вендора): https://www.coreweave.com/forge-pricing (дата не указана; проверено в Q4 2026)


Serverless SFT	

Управляемое дообучение с учителем (supervised fine-tuning) на открытых моделях через единый с RL API без выделения кластера
.

	

$2.70/GPU-час активного обучения (пропорционально времени: 20 мин = $0.90, 30 мин = $1.35, 1 ч = $2.70, 4 ч = $10.80)
. Контекст на странице вендора — 64K токенов (в обзоре от 13.10.2026 указано 32K)
. Инференс, оценка и хранение — отдельно
.

	

Бесплатного лимита на вычисления нет: сторонний разбор отмечает оплату pay-as-you-go даже при аккаунте Free
.

	

Факт (прайс вендора / обзор): https://www.coreweave.com/forge-pricing/post-training (Q4 2026)
; https://hokai.io/guides/hugging-face-vs-openpipe (13.10.2026)
; https://note.com/tfcxzaqwerds/n/n340cbc3e0fb6?hl=en (Q4 2026)


Serverless RL (ART + RULER)	

Управляемый RL (GRPO) для многошаговых агентов
. ART (pip install openpipe-art) связывает код агента с RL; RULER использует LLM-судью для ранжирования траекторий без ручной разметки; Environment-free training по логам в Preview
.

	

$2.70/GPU-час активного обучения (контекст 64K по сайту вендора / 32K по обзору от 13.10.2026)
. Генерация роллаутов, вызовы RULER/оценок и хранение чекпоинтов оплачиваются отдельно
.

	

Открытые библиотеки ART и RULER бесплатны
; облачное обучение, роллауты и хранение — pay-as-you-go
.

	

Факт (прайс/доки вендора): https://www.coreweave.com/forge-pricing/post-training
; https://www.coreweave.com/products/coreweave-forge/serverless-rl


Model Distillation	

Перенос знаний крупной модели-учителя в компактную модель-студента (генерация датасета, SFT студента, оценка)
.

	

Тариф после выхода из Private Preview не опубликован; вендор обещает уведомить до старта биллинга
.

	

Полностью бесплатно в Private Preview, включая инференс учителя, Serverless SFT студента, оценку и хранение в рамках этого пайплайна
.

	

Факт (прайс вендора): https://www.coreweave.com/forge-pricing/post-training


Serverless Inference и Dedicated Inference	

Serverless: каталог открытых моделей (DeepSeek V4.1-Flash, GPT OSS, Qwen3.8-27B, GLM-5.4, Nemotron 3.5 и др.) по OpenAI-совместимому API
. Dedicated: изолированные GPU с vLLM / NVIDIA Dynamo и функцией RL Rollouts (Preview) — горячая подгрузка чекпоинтов
.

	

Потокеновый биллинг в Serverless (полный прайс каталога не извлечён; сторонние примеры окт. 2026: Qwen3.8-27B — $0.40/$3.00 за 1M вх./вых., модель линейки Nemotron 3.5 — $0.25/$1.50 за 1M)
. Dedicated — за выделенные GPU
.

	

В таблице forge-pricing для Serverless Inference на Free указано «Upgrade to Pro»; на Pro действует кредит $5/мес ограниченное время
.

	

Факт (структура и сторонние примеры): https://www.coreweave.com/products/coreweave-forge/serverless-inference
; https://hokai.io/guides/hugging-face-vs-openpipe (13.10.2026)
; https://latent.space/p/ainews-agents-disprove-polysemanticity/ (Q4 2026)


CoreWeave Agent Lens (Preview)	

Наблюдаемость продакшен-агентов: семантическая кластеризация сбоев и пользовательских интентов по десяткам миллионов трасс, настройка кастомных LLM-судей, интеграция через MCP/Skills, деплой SaaS/on-prem/BYO bucket
.

	

Входит в экосистему Forge совместно с Weave; при выходе за квоту трафика действуют ставки Weave ($0.10/МБ на Pro, $0.20/МБ на Enterprise)
.

	

Insights и онлайн LLM-судьи бесплатны до конца 2026 года (объявлено 30.09.2026)
. В остальном — в пределах квоты Free/Pro
.

	

Факт (блог вендора; пометка Preview на страницах): https://www.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens (30.09.2026)
; https://layer2c.com/assessment/coreweave/ (15.10.2026)


W&B Weave и W&B Models	

Models — трекинг экспериментов, гиперпараметров и артефактов; Weave — трассировка вызовов, оценки и скореры в продакшене
.

	

Включены в Forge Free (1 ГБ/мес ingestion, 5 ГБ storage), Pro ($60/мес, 1.5 ГБ/мес, далее $0.10/МБ) и Enterprise ($0.20/МБ сверх квоты)
.

	

Базовые функции доступны в Forge Free в рамках 1 ГБ/мес трафика и 5 ГБ хранения
.

	

Факт (прайс вендора): https://www.coreweave.com/forge-pricing


OpenPipe	

Бывшая независимая платформа дистилляции и RL
. Закрыла хостинг 30.07.2026 и мигрировала в CoreWeave Forge
.

	

Облачные задания идут по тарифам Forge Serverless SFT/RL ($2.70/GPU-час) и Model Distillation (Private Preview)
.

	

Открытые проекты ART и RULER — бесплатное ПО под open-source лицензиями
.

	

Факт (сайт OpenPipe и обзор): https://openpipe.ai/blog/summary-rl
; https://hokai.io/guides/hugging-face-vs-openpipe (13.10.2026)


marimo и CoreWeave Notebooks	

Реактивный Python-блокнот marimo (поглощён в окт. 2025)
; питает кастомные визуализации в CoreWeave Notebooks внутри среды исполнения
.

	

Открытый проект marimo бесплатен; CoreWeave Notebooks интегрированы в Forge
.

	

Open-source marimo бесплатен бессрочно; облачные вычисления и хранение оплачиваются по тарифам Forge
.

	

Факт (пресс-релиз): https://investors.coreweave.com/news/news-details/2026/CoreWeave-Forge-Launches-Turning-the-AI-Loop-Production-Run-Into-a-Better-Model-and-Agent/default.aspx (30.09.2026)


CoreWeave ARENA	

Производственная тестовая лаборатория («ARENA Pass») для бенчмаркинга и демонстрации реальных ИИ-нагрузок на инфраструктуре CoreWeave
.

	

Доступ по одобренной заявке (ARENA Pass); публичного прайса нет
.

	

Бесплатно для квалифицированных команд (с доступом к Forge)
.

	

Факт (страница продукта): https://www.coreweave.com/coreweave-arena


CoreWeave ARIA и Sandboxes	

ARIA (GA с 30.09.2026; с 26.11.2026 в W&B MCP-сервере) — агент анализа экспериментов
. Sandboxes (GA) — изолированные среды для кода агентов, RL и оценок
.

	

Sandboxes: на Free указано «Upgrade to Pro»; на Pro биллинг по запрошенным CPU и памяти
. Прайс ARIA после промо не раскрыт
.

	

ARIA бесплатна «ограниченное время» на Free и Pro
.

	

Факт (прайс/обзор): https://www.coreweave.com/forge-pricing
; https://thursdai.news/releases/2026-11 (26.11.2026)

  

Монетизационная логика Forge строится на асимметричном входе: логирование базовых трасс, Agent Lens Insights до конца 2026 года, ARIA и Model Distillation в Private Preview не требуют капитальных затрат на старте, чтобы команды накапливали телеметрию внутри платформы
. Но фактическая разработка агента немедленно активирует платные счётчики: обучение по $2.70 за GPU-час, токены роллаутов и судей, песочницы Sandboxes и сверхлимитный трафик Weave
.   

2. Реальные кейсы клиентов: дообучение, трассировка и граница между маркетингом и проверкой

При оценке портфолио CoreWeave необходимо разделять три разных типа внедрений: (а) реальный пост-тренинг (SFT/RL) с опубликованными метриками до и после; (б) проекты на базе W&B Weave/Models без доказанного изменения весов на Forge или без указания облака GPU; (в) крупные контракты на чистый инференс или претренинг с нуля (Grammarly/Superhuman, Cline, Wayve, Cognition). Метод APO (Automatic Prompt Optimization) в продуктах и кейсах CoreWeave Forge как самостоятельный инструмент не фигурирует — платформа ориентирована на изменение весов (SFT, RL через ART/RULER, Model Distillation) и на агентный анализ экспериментов с помощью ARIA
.   

Клиент / Проект	Базовая модель / Система	Метод (SFT / RL / MLOps)	Метрика до и после	Кто измерял и статус проверки	URL первоисточника и дата
You.com + NVIDIA (совместно с CoreWeave)	

NVIDIA Nemotron 3.5 Lightning (веб-поиск в NeMo Gym с API You.com)

	

SFT + RL с использованием RL Rollouts на Dedicated Inference (NVIDIA Dynamo)

	

На бенчмарке BrowseComp точность выросла с 37% до 45% (+8 п.п., или +21.6% отн.; вендор заявляет +23%); на 30% меньше вызовов инструментов; задержка перезагрузки модели в 15 раз быстрее базового цикла редеплоя
.

	Инженеры CoreWeave, NVIDIA и You.com. Цифра вендора и партнёров без независимой проверки.	

https://www.coreweave.com/blog/post-training-at-the-frontier (Q4 2026)
; https://thursdai.news/companies/coreweave
; https://you.com/resources-authors/you-com-team?0300a435_page=25 (17.11.2026)


Кейс OpenPipe / ART (клиент в фрагменте не назван)	

Открытая модель 14B параметров (помещается на 1× A100)

	

RL через открытый тренер OpenPipe ART

	

Заявлено 96% точности после RL; базовая метрика «до» и наименование компании в открытом фрагменте выступления отсутствуют
.

	Kyle Corbitt (OpenPipe / CoreWeave). Цифра вендора без независимой проверки (неполные данные).	

https://one-shot.aitinkerers.org/p/build-better-ai-agents-with-rl-fine-tuning-kyle-from-openpipe (2025/2026)


Shell (энергетика; кейс W&B)	

Семейство Llama; генерация >2 млн синтетических инструкций с помощью Llama 3.3 405B на 64 GPU (9 млрд токенов из 154 тыс. документов)

	

DAPT + Instruction Tuning (SFT) с логированием и подбором гиперпараметров в W&B Sweeps (площадка GPU не названа)

	

+26% точности относительно недообученных моделей Llama и +30% роста понимания домена на внутренних бенчмарках Shell (исходный % не раскрыт)
.

	Внутренние исследователи Shell на сайте W&B. Самоотчёт клиента на ресурсе вендора (без внешнего аудита; не доказано обучение на GPU CoreWeave).	

https://wandb.ai/site/customers/shell/ (дата на странице не указана)


Walden Robotics	

Модели управления роботами-манипуляторами на автосборке (укладка распредвалов)

	

Итеративное дообучение на корректировках удалённых операторов (on-policy corrections) с трекингом экспериментов в W&B Models на Forge

	

Выход на завод за 2 месяца (запуск в мае 2026); 100% выполнения задач в 8-часовые смены при поддержке удалённых операторов в сложных точках
.

	

Walden Robotics / CoreWeave. Ограниченная достоверность: CoreWeave является инвестором в Walden Robotics
.

	

https://www.coreweave.com/resources/case-studies/how-walden-robotics-puts-general-purpose-robots-to-work (2026)


MasterClass (MasterClass Executive)	

Мультиагентный AI-тьютор (4 взаимодействующих агента)

	

Трассировка входов, выходов и вызовов инструментов через W&B Weave на CoreWeave Forge (факт SFT/RL весов не раскрыт)

	

Числовые метрики качества до/после не опубликованы; заявлено снижение затрат на тьюторинг
.

	MasterClass (комментарий в прессе) и CoreWeave. Факт использования Weave без публичных метрик до/после.	

https://www.coreweave.com/resources/case-studies/how-masterclass-builds-multi-agent-ai-that-learners-can-trust (2026)
; https://siliconangle.com/2026/10/06/ai-teaching-agents-masterclass-tackles-tutoring-costs-fullyconnected/ (06.10.2026)


Mercari (C2C-маркетплейс)	

Дообученная LLM для извлечения атрибутов из объявлений + Mercari Dev Assist

	

Fine-tuning LLM + eval-driven LLMOps и кастомные скореры в W&B Weave

	

Числовые метрики до/после не раскрыты; отмечено ускорение итераций и отладки
.

	Инженерная команда Mercari на сайте W&B. Факт использования W&B Weave без числовых метрик.	

https://wandb.ai/site/customers/mercari/ (дата не указана)


Canva	

Внутренние ML-системы; ранний пользователь CoreWeave Forge

	

Использование W&B для командной работы и переход на CoreWeave Forge

	Базовые модели, метод дообучения и метрики до/после не раскрыты.	Пресс-релиз CoreWeave (30.09.2026) и отзыв сотрудника на сайте W&B. Факт раннего внедрения без метрик.	

https://www.coreweave.com/news/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent (30.09.2026)
; https://wandb.ai/site/customers/


Cohere / Superhuman (Grammarly) / Cline / Wayve	

Cohere (LLM); Grammarly (vLLM); Cline (coding-агент); Wayve (AI Driver)

	

Cohere — трекинг в W&B
; Grammarly — Dedicated Inference
; Cline — Serverless/W&B Inference
; Wayve — обучение на Blackwell + W&B

	

Дообучение на Forge не заявлено: Grammarly масштабировала инференс до 100 000 запросов/с при целевой доступности 99.99%
.

	CoreWeave / клиенты. Факт использования инфраструктуры и W&B (не кейс Serverless SFT/RL).	

https://www.coreweave.com/resources/case-studies/superhuman-scales-grammarlys-model-to-100-000-requests-per-second-with-coreweave
; https://www.coreweave.com/news/cline-selects-coreweave-to-power-high-performance-autonomous-engineering
; https://www.coreweave.com/resources/case-studies/wayve-trains-the-ai-driver-on-coreweave-cloud-to-bring-autonomy-to-any-car-anywhere

  

Даже в единственном детальном RL-кейсе You.com + NVIDIA
 видна разница округления: переход с 37% до 45% на BrowseComp даёт +8 процентных пунктов, или +21.6% относительного прироста, тогда как в заголовке блога CoreWeave указаны 23% (вероятно, вычисленные от неокруглённых исходных значений)
. Среди сторонних оценок в открытом доступе присутствуют только модульный бенчмарк оценщиков Suprmind, где W&B Weave правильно классифицировал 91% кейсов против 90% у Arize Phoenix (https://suprmind.ai/hub/ai-hallucination-rates-and-benchmarks/, дата не указана)
, а также инфраструктурные достижения, которые CoreWeave приводит в своих релизах: запись MLPerf Training v6.1 (обучение DeepSeek-V3 671B на NVIDIA Vera Rubin NVL72 в 2.7 раза быстрее, чем на GB200 NVL72 при равном числе GPU) и трижды подряд полученный статус Platinum в рейтинге SemiAnalysis ClusterMAX (https://www.coreweave.com/news/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent, 30.09.2026)
. Независимого аудита утверждений о «1.4x быстрее и на 40% дешевле» для Serverless RL и «+20% критических сбоев в 10 раз дешевле» для Agent Lens не существует
.   

3. Бизнес-боли клиентов, сравнение альтернатив и отличия CoreWeave

Интерес корпоративных команд к Forge в конце 2026 года опирается на четыре практические боли. Первая — организационный и технический разрыв ИИ-цикла: продакшен-трассы живут в одном инструменте, датасеты и промпты — в другом, кластеры обучения и инференса — в третьем, из-за чего обратная связь с продуктом теряется на ручных стыках
. Вторая — принудительная миграция с OpenAI Fine-Tuning: после закрытия доступа новым организациям 7 мая 2026 года и ограничения для неактивных аккаунтов 2 июля 2026 года OpenAI остановит запуск новых заданий для всех текущих клиентов 6 января 2027 года и выключит модели gpt-4o, gpt-4.1 и gpt-4.1-mini 14 января 2027 года (https://metarix.io/fine-tuning-api-pricing, 24.11.2026; https://www.developersdigest.tech/models/fine-tuning)
. Третья — хрупкость многошаговых агентов при работе с инструментами: промпты и SFT плохо обобщают длинные цепочки действий
, а самостоятельный запуск RL требует сложной оркестрации роллаутов и дорогой ручной разработки функций награды
. Четвёртая — накопление миллионов неразмеченных логов, которые без автоматической кластеризации невозможно быстро превратить в регрессионные тесты и обучающие выборки
.   

Платформа	Поддерживаемые методы	Цены на обучение (II пол. 2026)	Цены на инференс / хранение	Ключевое отличие от CoreWeave Forge
CoreWeave Forge	

Serverless SFT, Serverless RL (GRPO через ART + RULER), Model Distillation (Preview), среда оценки и песочницы

	

$2.70/GPU-час активного обучения (SFT и RL); дистилляция бесплатно в Preview
. План Forge: $0 / от $60/мес
.

	

Роллауты, оценка и хранение — отдельно
. Serverless (примеры): $0.25/$1.50 (Nemotron 3.5), $0.40/$3.00 (Qwen3.8-27B) за 1M токенов
.

	

Вертикальная связка «наблюдаемость → RL без симулятора → горячий деплой RL Rollouts» поверх собственного железа CoreWeave
. Уступает в прозрачности полного счёта за RL-роллауты
.


Together AI	

LoRA SFT, Full SFT, DPO (управляемого агентского RL с роллаутами уровня ART/RULER нет)

	

LoRA SFT: $0.34/1M (Llama 3.1 8B, Qwen3.5 9B, мин. $4/задание), $1.05/1M (27B–31B), $2.03/1M (Llama 3.3 70B), $15.00/1M (Kimi K2.6) (https://metarix.io/fine-tuning-api-pricing, 24.11.2026)
.

	

Serverless по базовой ставке модели; выделенный H100 — от $4 008/мес при 24/7 (08.11.2026)
.

	

Ценовой лидер для классического SFT/DPO по готовым примерам (с полным возвратом средств за упавшие задания)
. Не закрывает мультишаговый RL и продакшен-трассировку.


Fireworks AI	

LoRA/Full SFT, LoRA/Full DPO, плюс Serverless Training API для кастомных циклов и RL (пользователь пишет цикл, Fireworks крутит роллауты)

	

LoRA SFT по размерным корзинам: $0.50/1M (до 16B), $3.00/1M (16.1B–80B), $6.00/1M (до 300B); DPO вдвое дороже
. Serverless Training API (train meter): $2.14/1M (Qwen 3.6 35B A3B), $4.10/1M (Qwen 3.8 27B), $14.58/1M (GLM 5.3), без prefill и sample
.

	

Serverless по базовой цене модели; выделенный H100 — $5 840/мес при постоянной работе (08.11.2026)
.

	

Сильнейший конкурент по скорости инференса (вендор заявляет до 9.9x быстрее TTFT vs vLLM
) и кастомному RL
, но тарифные «ступеньки» завышают SFT для 27B-моделей
, а аналога Weave/Agent Lens нет.


Modal (+ HF TRL / Unsloth)	

Полный DIY: TRL, PEFT, Unsloth, Axolotl, vLLM на бессерверных GPU

	

Посекундная аренда GPU: ~$3.95/час за H100 (https://hokai.io/guides/hugging-face-vs-openpipe, 13.10.2026); open-source софт бесплатен
.

	

Пользователь сам развёртывает и оплачивает GPU-эндпоинты
.

	

Минимум привязки к вендору и зачастую минимальная стоимость при наличии MLOps-инженеров
. Проигрывает Forge в скорости запуска распределённого RL, песочниц и сквозной трассировки.


Thinking Machines Lab (Tinker)	

Низкоуровневый API (forward_backward, optim_step, sample) поверх скрытого кластера GPU; SFT, RLHF, math/terminal/async RL, on-policy дистилляция

	

Потокеновый биллинг: Qwen3-8B — $0.44/1M (поднято с $0.40 17.07.2026); Inkling 2 Small — $0.30 prefill / $1.00 sample / $1.50 train за 1M; чекпоинты $0.10/ГБ-мес (https://www.subconscious.dev/providers/thinking-machines, https://devtoollab.com/blog/best-ai-fine-tuning-platforms, 04.08.2026)
.

	

Бета-эндпоинт сэмплинга и узкий serverless (Inkling Gen-1 $1.00/$4.05 и $0.30/$1.20) ограничены тестами и низким трафиком
.

	

Выбор для R&D: контроль градиентов и чистый экспорт PEFT LoRA-адаптеров (rank 32) без управления GPU
. Доступ проходит ручной отбор, продакшен-сервинга и трассировки уровня Weave нет
.


OpenAI RFT (и Microsoft Foundry)	

Reinforcement Fine-Tuning на o4-mini (плюс SFT/DPO на gpt-4.1, gpt-4o)

	

OpenAI RFT (o4-mini): $100 за час обучения (https://upbusinessco.com/blogs/llm-fine-tuning-cost/, https://devtoollab.com/blog/best-ai-fine-tuning-platforms, 04.08.2026)
.

	

Инференс o4-mini RFT: $4 вход / $16 выход за 1M токенов
. На Azure фикс. плата хостинга SFT $219–$1 241/мес при нулевом трафике
.

	

Ограничение: OpenAI Direct закрыт для новых клиентов и прекращает новые задания 06.01.2027 (сервинг — 14.01.2027)
. Microsoft Foundry продаёт RFT отдельно
, но CoreWeave радикально дешевле ($2.70/ч против $100/ч
) и оставляет веса клиенту.

  

Отличие CoreWeave от всех пяти альтернатив сводится к устранению межсервисных швов именно для агентного пост-тренинга. Поверх инфраструктуры специализированного облака (включая Vera Rubin NVL72 и единый поисковый слой партнёров Exa, Parallel Web Systems и You.com
) Forge объединяет автоматическую кластеризацию сбоев в Agent Lens, безразметочную награду через RULER, общий API ART для последовательного перехода «SFT-разогрев → RL» и горячую замену весов RL Rollouts на базе NVIDIA Dynamo
. У Together AI нет управляемого агентского RL, у Tinker нет продакшен-сервинга и наблюдаемости
, а у Modal всё это требуется собирать силами собственной команды.   

4. Риски и ограничения: цифры вендора, скрытые затраты и замок в экосистему
Цифры вендора без независимой проверки и сырость Preview-статуса

Ключевые аргументы продаж CoreWeave Forge на конец 2026 года — «1.4x быстрее и на 40% дешевле» для Serverless RL (https://www.coreweave.com/solutions/reinforcement-learning, 30.09.2026)
, «на 20% больше критических сбоев в 10 раз дешевле пограничной LLM» для Agent Lens (https://investors.coreweave.com/news/news-details/2026/CoreWeave-Forge-Launches-Turning-the-AI-Loop-Production-Run-Into-a-Better-Model-and-Agent/default.aspx, 30.09.2026)
 и «перезагрузка весов в 15 раз быстрее» в RL Rollouts (https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement, 30.09.2026)
 — не подтверждены независимыми тестами
. Методика сравнения (какой именно self-managed кластер, какие гиперпараметры и какая пограничная модель брались за базу) публично не раскрыта. Кроме того, в источниках зафиксировано расхождение лимита контекста: официальная страница forge-pricing/post-training указывает 64K токенов
, тогда как обзор hokai.io от 13 октября 2026 года сообщал о 32K
, поэтому допустимую длину траектории для выбранной модели необходимо проверять перед запуском. Одновременно критические элементы цикла — Agent Lens
, RL Rollouts
, Environment-free RL
 и Model Distillation
 — в четвёртом квартале 2026 года находятся в статусе Preview / Private Preview, что означает отсутствие финальных SLA и утверждённых коммерческих тарифов.   

Скрытые затраты и «обрыв промо» в начале 2027 года

Привлекательная ставка $2.70 за GPU-час отражает только время активного градиентного шага, оставляя за скобками несколько существенных статей бюджета. Согласно официальным условиям (https://www.coreweave.com/forge-pricing/post-training)
, генерация RL-роллаутов, вызовы LLM-судей (RULER), подготовка синтетических примеров, оценки и хранение чекпоинтов оплачиваются отдельно. В многошаговых агентных циклах GRPO, где на каждый шаг обновления генерируются десятки длинных траекторий с вызовами инструментов, стоимость токенов инференса и оценки способна кратно превзойти саму ставку $2.70/час. Вторая скрытая статья — трафик телеметрии Weave/Agent Lens: тариф Free включает лишь 1 ГБ/мес, а Pro — 1.5 ГБ/мес, тогда как каждый мегабайт сверх лимита стоит $0.10/МБ на Pro ($100 за 1 000 МБ) и $0.20/МБ на Enterprise ($200 за 1 000 МБ до корпоративных скидок; https://www.coreweave.com/forge-pricing)
. При потоковом логировании полных системных промптов и результатов RAG перерасход ingestion быстро перекрывает базовую подписку.   

Дополнительный ценовой удар приходится на переход из 2026 в 2027 год. Функции Agent Lens Insights и онлайн LLM-судьи бесплатны только до конца 2026 года (https://www.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens, 30.09.2026)
, ARIA бесплатна «ограниченное время»
, а будущая цена Model Distillation после Private Preview не объявлена
. Организации со штатом от 50 человек по правилам тарифа обязаны уйти с $60/мес Pro на индивидуальный контракт Enterprise (https://www.coreweave.com/forge-pricing)
. При этом в экономике продакшена обучение обычно занимает менее 5% бюджета, а основной счёт формирует инференс (https://upbusinessco.com/blogs/llm-fine-tuning-cost/, Q4 2026; https://www.beri.net/article/fine-tuning-pricing-openai-azure-bedrock-vertex-hosting-fee-monthly-cost-2026, 08.11.2026)
. При тарифах Serverless Inference вроде $3.00 за 1M выходных токенов на Qwen3.8-27B (https://hokai.io/guides/hugging-face-vs-openpipe, 13.10.2026)
 и ценах объектного хранилища CoreWeave AI Object Storage от $0.06/ГБ/мес (https://www.eesel.ai/blog/coreweave-pricing, дата не указана; детальные ставки egress в открытых фрагментах не приведены)
 на больших объёмах трафика выгоднее заблаговременно просчитывать Dedicated Inference или перенос весов на сторонние площадки.   

Замок в экосистему (lock-in) и финансовый профиль вендора (SEC 10-K / 10-Q)

Юридически и на уровне форматов Forge подчёркивает открытость: код ART и marimo открыт, чекпоинты в CoreWeave Registry версионируются в переносимых форматах, а в Enterprise доступны BYO bucket и on-prem деплой Agent Lens
. На практике же действует архитектурный и операционный lock-in. Самостоятельный облачный сервис OpenPipe был закрыт 30 июля 2026 года с миграцией на CoreWeave
, облачные аккаунты W&B 30 сентября 2026 года переведены на вход через Forge
, а ключевые ускорители цикла — горячая подгрузка RL Rollouts на базе NVIDIA Dynamo, преконфигурированные сигналы Agent Lens, CoreWeave Sandboxes и размещённая внутри кластеров CKS CoreWeave Database — спроектированы для устранения межоблачных задержек внутри периметра CoreWeave
. Выгрузить итоговые веса LoRA или модели можно, но сам пайплайн непрерывного дообучения при уходе в другое облако придётся пересобирать заново.   

Покупателям корпоративных подписок Enterprise стоит также учитывать финансовый профиль поставщика по отчётности SEC. Согласно вторичному анализу формы 10-K CoreWeave за 2025 финансовый год, около 67% выручки компании в 2025 году обеспечил один клиент — Microsoft (https://www.exent.ai/resources/who-are-coreweaves-customers, дата не указана)
. Анализ отчётности за третий квартал 2026 года фиксирует бэклог $132.5 млрд и 4.6 ГВт законтрактованных мощностей при совокупном долге $46.9 млрд (https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis, Q3 2026)
; кроме того, 30 сентября 2026 года компания объявила о программе размещения до 35 млн акций (ATM) и планах привлечь $3 млрд через конвертируемые облигации со сроком погашения в 2033 году (https://www.constellationr.com/insights/news/coreweave-launches-coreweave-forge-heres-look-strategy, 30.09.2026)
, а в 10-K за 2025 год отражён шестилетний срок амортизации GPU (https://www.tickerbell.com/research/coreweave-did-the-debt-earn-the-discount, нояб. 2026)
. Для самого CoreWeave Forge является стратегическим способом нарастить высокомаржинальную софтверную выручку и диверсифицировать базу за пределы гиперскейлеров
. Для клиента же оценочный практический вывод таков: использовать Forge как быстрый конвейер для R&D и замены уходящего OpenAI Fine-Tuning рационально при условии жёсткой фиксации бюджетных лимитов на роллауты и ingestion, регулярного экспорта чекпоинтов из Registry и закрепления пост-промо тарифов на Agent Lens и Model Distillation до 1 января 2027 года.   

Sources used in the report
coreweave.com
CoreWeave Forge Connects the Full AI Development Loop
Opens in a new window
investors.coreweave.com
CoreWeave Forge Launches, Turning the AI Loop Production Run
Opens in a new window
lightreading.com
CoreWeave Forge launches - Light Reading
Opens in a new window
coreweave.com
CoreWeave Forge Post-Training Pricing: Serverless SFT and RL
Opens in a new window
coreweave.com
CoreWeave Forge Pricing
Opens in a new window
coreweave.com
CoreWeave Agent Lens: Automate Agent Observability and
Opens in a new window
developersdigest.tech
Fine-tuning APIs compared (2026) - Developers Digest
Opens in a new window
devtoollab.com
Best AI Fine-Tuning Platforms in 2026: Hosted and Open Source
Opens in a new window
beri.net
Your Fine-Tuned Model Can Cost $5840 a Month Before Use
Opens in a new window
coreweave.com
Reinforcement Learning | CoreWeave Solutions
Opens in a new window
simplywall.st
CoreWeave (Nasdaq:CRWV) - Stock Analysis - Simply Wall St
Opens in a new window
futurumgroup.com
CoreWeave Fully Connected 2026: Forge Brings RL to AI Teams
Opens in a new window
coreweave.com
Fine-Tune and Evaluate an AI Agent | CoreWeave Virtual Workshop
Opens in a new window
luma.com
CoreWeave Virtual Workshop: Fine-Tune and Evaluate an AI Agent
Opens in a new window
simonwillison.net
CoreWeave adds Marimo to their 2025 acquisition spree
Opens in a new window
investors.coreweave.com
CoreWeave to Acquire Weights & Biases - Industry Leading AI
Opens in a new window
investors.coreweave.com
CoreWeave Completes Acquisition of Weights & Biases
Opens in a new window
insiderfinance.io
Nvidia Invests in CoreWeave to Build AI Factories - InsiderFinance
Opens in a new window
hokai.io
Hugging Face vs OpenPipe: Which Should You Use in 2026? | Hokai
Opens in a new window
openpipe.ai
Summary-RL - OpenPipe AI
Opens in a new window
layer2c.com
CoreWeave AI Cloud — 4+1 Layer AI Infrastructure Assessment
Opens in a new window
coreweave.com
CoreWeave Forge | Your AI Loop, Connected
Opens in a new window
coreweave.com
CoreWeave Forge: Turn AI Iteration Into Compounding Improvement
Opens in a new window
coreweave.com
CoreWeave Serverless RL | Train and Improve AI Agents
Opens in a new window
note.com
Can you return Agent failures to evaluation and fix them with ... - note
Opens in a new window
coreweave.com
Agentic workflows in production: Mechanisms, costs and trade-offs
Opens in a new window
subconscious.dev
Thinking Machines Review (2026): Pricing, Pros and Cons
Opens in a new window
coreweave.com
CoreWeave Serverless Inference in Forge Demo
Opens in a new window
coreweave.com
Superhuman Scales Grammarly Inference | CoreWeave Case Study
Opens in a new window
latent.space
Agents disprove Polysemanticity; greatly improve Interpretability
Opens in a new window
coreweave.com
Serverless Inference - CoreWeave
Opens in a new window
coreweave.com
CoreWeave Agent Lens | AI Agent Observability
Opens in a new window
wandb.ai
Weights & Biases' customers and case studies - WandB
Opens in a new window
openpipe.ai
Serverless RL: Faster, Cheaper and More Flexible RL Training
Opens in a new window
coreweave.com
CoreWeave Acquires Marimo to Unify the Generative AI Developer
Opens in a new window
coreweave.com
CoreWeave ARENA | Production-Ready AI Cloud
Opens in a new window
coreweave.com
Prove Production Readiness with CoreWeave ARENA
Opens in a new window
thursdai.news
November 2026 AI Releases: ARIA in the W&B MCP ... - ThursdAI
Opens in a new window
coreweave.com
RL Post-Training Nemotron 3.5 Lightning | CoreWeave Blog
Opens in a new window
you.com
Nemotron 3.5 Lightning RL Rollouts Webinar - You.com
Opens in a new window
thursdai.news
CoreWeave AI Releases: RL Rollouts & 26 More - ThursdAI
Opens in a new window
you.com
You.com Author | You.com Team
Opens in a new window
one-shot.aitinkerers.org
Build Better AI Agents with RL & Fine-Tuning (Kyle from OpenPipe)
Opens in a new window
wandb.ai
Multi-domain large language model adaptation using synthetic data
Opens in a new window
coreweave.com
Walden Robotics: Robots on the Line | CoreWeave Case Study
Opens in a new window
usedby.ai
How MasterClass uses CoreWeave - UsedBy.ai
Opens in a new window
coreweave.com
MasterClass Improves Multi-Agent AI | CoreWeave Case Study
Opens in a new window
siliconangle.com
On call AI teaching agents: how MasterClass tackles tutoring costs
Opens in a new window
wandb.ai
Eval-driven LLMops: Lessons from Mercari's GenAI success at scale
Opens in a new window
coreweave.com
Cline Selects CoreWeave to Power Autonomous Engineering
Opens in a new window
coreweave.com
Wayve Trains Its AI Driver on CoreWeave Case Study
Opens in a new window
wandb.ai
How Cohere trains LLMs using Weights & Biases tools - WandB
Opens in a new window
suprmind.ai
Latest AI Hallucination Rates, Benchmarks and Leaderboards 2026
Opens in a new window
d18rn0p25nwr6d.cloudfront.net
COREWEAVE, INC. - Cloudfront.net
Opens in a new window
metarix.io
Fine-Tuning API Pricing Compared: Where to Train Now - Metarix
Opens in a new window
openreview.net
INJECTING RL SKILLS FOR CONTINUAL ADAPTATION
Opens in a new window
aitoolbox.hk
LLM Fine-Tuning Pricing 2026 - AI Tool Lab
Opens in a new window
finance.biggo.com
Most AI Startups Are Scaling Into Bankruptcy | Lin Qiao, CEO of
Opens in a new window
upbusinessco.com
LLM Fine-Tuning Cost 2026: GPU, API and Partner Pricing
Opens in a new window
implicator.ai
OpenAI Veterans Launch $12B Fine-Tuning API Startup - Implicator.ai
Opens in a new window
thinkingmachines.ai
Tinker - Thinking Machines Lab
Opens in a new window
art.openpipe.ai
SFT Training - OpenPipe ART
Opens in a new window
coreweave.com
Boosting Agent Reliability with Serverless RL | CoreWeave Demo
Opens in a new window
eesel.ai
CoreWeave pricing 2026: GPU costs per hour explained - eesel AI
Opens in a new window
exent.ai
Who Are CoreWeave's Customers? Microsoft, Meta, OpenAI and More
Opens in a new window
sec-api.io
CoreWeave (CRWV) Q3 2026 Earnings: $132.5bn Backlog, 4.6 GW
Opens in a new window
constellationr.com
CoreWeave launches CoreWeave Forge: Here's a look at the strategy
Opens in a new window
tickerbell.com
CoreWeave: Did the Debt Earn the Discount? - TickerBell
Opens in a new window
cryptobriefing.com
CoreWeave unveils Forge platform with MasterClass and Canva
Opens in a new window
Sources browsed but not used
nasdaq.com
CoreWeave Forge Launches, Turning the AI Loop Production Run
Opens in a new window
datacenterknowledge.com
CoreWeave Targets Enterprises with Forge Platform
Opens in a new window
ai-360.online
CoreWeave Forge Connects the Full AI Development Loop - AI-360
Opens in a new window
coreweave.com
News and Press Releases | CoreWeave
Opens in a new window
openpipe.ai
Blog - OpenPipe AI
Opens in a new window
speakerdeck.com
W&Bが新しくリリースしたServerless RLの紹介 (W&B 鎌田啓輔)
Opens in a new window
github.com
GitHub - api-evangelist/wandb: Weights and Biases
Opens in a new window
coreweave.com
Weights & Biases is now part of CoreWeave
Opens in a new window
investing.com
CoreWeave to acquire AI development platform Marimo
Opens in a new window
ai-360.online
CoreWeave - AI-360
Opens in a new window
pulse2.com
CoreWeave Buying Marimo To Expand Unified AI Developer Platform
Opens in a new window
thenewstack.io
How to turn AI production feedback into better agents - The New Stack
Opens in a new window
coreweave.com
Case Studies | CoreWeave
Opens in a new window
youtube.com
Post-Training on CoreWeave Forge - YouTube
Opens in a new window
app.begun.com
Expert Call: AI Model Post-Training Landscape - Begun
Opens in a new window
sec.gov
crwv-20260630 - SEC.gov
Opens in a new window
d18rn0p25nwr6d.cloudfront.net
COREWEAVE, INC., 10-Q filed on 8/12/2026 - Cloudfront.net
Opens in a new window
investors.coreweave.com
Financials - Quarterly Results - CoreWeave
Opens in a new window
thecube.net
CoreWeave Fully Connected 2026 | Keynote Analysis - theCUBE
Opens in a new window
s205.q4cdn.com
UNITED STATES SECURITIES AND EXCHANGE COMMISSION
Opens in a new window
perplexity.ai
CoreWeave, Inc. Class A Common Stock - Perplexity
Opens in a new window
donvitocodes.com
Latest AI Announcements, Model Releases & Research
Opens in a new window
canaccordgenuity.com
CG Monthly TMMIS Report September 2026 - Canaccord Genuity
Opens in a new window
softwareequity.com
SEG SaaS Index - Software Equity Group
Opens in a new window
intro-act.com
Metaverse Newsletter - Intro-act
Opens in a new window
sec.gov
coreweave, inc. - SEC.gov
Opens in a new window
youtube.com
CoreWeave Fully Connected 2026: Everything Announced in 10
Opens in a new window
coreweave.com
Watch Fully Connected 2026 On-Demand - CoreWeave
Opens in a new window
youtube.com
CoreWeave - YouTube
Opens in a new window
coreweave.com
CoreWeave Cloud Platform
Opens in a new window
simplywall.st
CoreWeave (NasdaqGS:CRWV) Stock Forecast & Analyst Predictions
Opens in a new window
coreweave.com
CoreWeave Forge Inference, Sandboxes, and ARIA pricing
Opens in a new window
mughu.id
CoreWeave Forge Rilis: Harga Free–Pro & Platform Agen AI
Opens in a new window
coreweave.com
Serverless Inference and RL in ARENA | CoreWeave Video
Opens in a new window
zenn.dev
CoreWeave Forge の Free プランで、Agent の失敗を評価に戻して
Opens in a new window
coreweave.com
CoreWeave Agent Lens Demo
Opens in a new window
coreweave.com
Inside the AI Cloud Shift and Future Infra | CoreWeave Video
Opens in a new window
coreweave.com
CoreWeave ARENA: Serverless and Dedicated Inference
Opens in a new window
prnewswire.com
CoreWeave to Acquire Weights & Biases - Industry Leading AI
Opens in a new window
digg.com
CoreWeave RL Rollouts is said to load new weights about 15x faster
Opens in a new window
coreweave.com
Closing the Inference to Post-Training Loop | CoreWeave Blog
Opens in a new window
garysguide.com
CoreWeave x NVIDIA Dynamo Meetup | SF Tech Events - GarysGuide
Opens in a new window
luma.com
CoreWeave x NVIDIA Dynamo Meetup - Luma
Opens in a new window
welcome.ai
CoreWeave and You.com Drive Efficiency in Model Training
Opens in a new window
coreweave.com
CoreWeave Powers MasterClass AI Teaching Agents with Weave
Opens in a new window
konsulteer.com
CoreWeave Launches Forge to Connect AI Model Development
Opens in a new window
coreweave.com
MasterClass Builds Multi-Agent AI Learners Trust - CoreWeave
Opens in a new window
coreweave.com
Customer Stories: How AI Leaders Scale on CoreWeave
Opens in a new window
labs.scale.com
Enterprise Agent RL via Verifiable Feedback - Scale Labs
Opens in a new window
llm-d.ai
Run 40% more post-training experiments on the same GPUs ... - llm-d
Opens in a new window
hindustantimes.com
PCS, APO exam results: UPPSC files appeals against three HC verdicts quashing exam scores
Opens in a new window
indianexpress.com
‘Reservation for the unreserved’: Why High Court struck down a controversial UPPSC order
Opens in a new window
cognitiverevolution.ai
The RL Fine-Tuning Playbook: CoreWeave's Kyle Corbitt on GRPO
Opens in a new window
tianzhechu.com
SFT Memorizes, RL Generalizes: A Comparative Study of
Opens in a new window
hindustantimes.com
UPPSC challenges HC rulings that quashed 3 exam results over reservation rules
Opens in a new window
arxiv.org
Is Next-Chunk Reasoning RL Really Better than SFT? Revisiting
Opens in a new window
indianexpress.com
'Can't allow judicial uncertainty': Allahabad High Court stays single bench orders scrapping 3 UPPSC exam results
Opens in a new window
hindustantimes.com
HC directs status quo on orders quashing results of APO, PCS exams
Opens in a new window
perplexity.ai
RL Training For Math Reasoning - Perplexity
Opens in a new window
instadeep.com
Breaking the Performance Ceiling in Reinforcement Learning
Opens in a new window
Show thinking
Постановка задачи и планирование
Я изучил цель исследования: проанализировать продуктовую линейку, ценообразование, клиентские кейсы, риски и конкурентное позиционирование CoreWeave и интегрированной экосистемы (Weights & Biases, OpenPipe, marimo) в контексте виртуального воркшопа 8 декабря 2026 года и недавнего запуска Forge. На данном этапе я формирую стратегию для максимально эффективного сбора первичных источников и перекрёстной проверки данных.
Первый этап поиска
Для формирования общей картины я запускаю первую серию целевых запросов. Главный фокус — поиск официальных пресс-релизов, документации по тарификации (включая условия бесплатного доступа до конца 2026 года), программы воркшопа и первичных отчётов о клиентском применении технологий дообучения и оценки ИИ-агентов.
coreweave.com
Fine-Tune and Evaluate an AI Agent | CoreWeave Virtual Workshop
luma.com
CoreWeave Virtual Workshop: Fine-Tune and Evaluate an AI Agent
coreweave.com
CoreWeave Forge Connects the Full AI Development Loop
nasdaq.com
CoreWeave Forge Launches, Turning the AI Loop Production Run
coreweave.com
CoreWeave Forge: Turn AI Iteration Into Compounding Improvement
constellationr.com
CoreWeave launches CoreWeave Forge: Here's a look at the strategy
lightreading.com
CoreWeave Forge launches - Light Reading
datacenterknowledge.com
CoreWeave Targets Enterprises with Forge Platform
ai-360.online
CoreWeave Forge Connects the Full AI Development Loop - AI-360
coreweave.com
News and Press Releases | CoreWeave
coreweave.com
Serverless Inference - CoreWeave
coreweave.com
CoreWeave Forge Pricing
investors.coreweave.com
CoreWeave Forge Launches, Turning the AI Loop Production Run
coreweave.com
CoreWeave Agent Lens | AI Agent Observability
coreweave.com
CoreWeave Agent Lens: Automate Agent Observability and
futurumgroup.com
CoreWeave Fully Connected 2026: Forge Brings RL to AI Teams
layer2c.com
CoreWeave AI Cloud — 4+1 Layer AI Infrastructure Assessment
Ключевые выводы по запуску CoreWeave Forge
Проанализированы данные о запуске платформы CoreWeave Forge от 30 сентября 2026 года. Выяснилось, что она объединяет в единую среду инструменты обучения, инференса и оценки моделей, включая разработки приобретённых Weights & Biases, OpenPipe и marimo. Среди первых подтверждённых клиентов отмечены MasterClass, Canva, Grammarly и Cline, а также зафиксирован выпуск инструментов Serverless RL и Agent Lens.
Выявленные информационные пробелы
На текущем этапе отсутствуют точные тарифы, состав планов Free, Pro и Enterprise, а также конкретные условия бесплатного доступа до конца 2026 года. Кроме того, необходимо собрать детализированную программу вебинара от 8 декабря 2026 года, количественные метрики до и после дообучения по реальным кейсам клиентов, а также сравнение с конкурентами и риски из отчётности SEC.
Дальнейшие шаги исследования
Планируется детально изучить страницу ценообразования CoreWeave Forge и страницу декабрьского вебинара для извлечения точных тарифов и программы. Параллельно будут проведены целевые запросы по хронологии сделок компании, клиентским кейсам с цифрами эффективности, сравнению с альтернативными платформами (Together, Fireworks, Modal, Thinking Machines Tinker, OpenAI RFT) и анализу рисков в документах SEC.
hokai.io
Hugging Face vs OpenPipe: Which Should You Use in 2026? | Hokai
coreweave.com
Reinforcement Learning | CoreWeave Solutions
openpipe.ai
Serverless RL: Faster, Cheaper and More Flexible RL Training
openpipe.ai
Blog - OpenPipe AI
speakerdeck.com
W&Bが新しくリリースしたServerless RLの紹介 (W&B 鎌田啓輔)
coreweave.com
Agentic workflows in production: Mechanisms, costs and trade-offs
github.com
GitHub - api-evangelist/wandb: Weights and Biases
simonwillison.net
CoreWeave adds Marimo to their 2025 acquisition spree
insiderfinance.io
Nvidia Invests in CoreWeave to Build AI Factories - InsiderFinance
coreweave.com
Weights & Biases is now part of CoreWeave
coreweave.com
CoreWeave Acquires Marimo to Unify the Generative AI Developer
investing.com
CoreWeave to acquire AI development platform Marimo
ai-360.online
CoreWeave - AI-360
pulse2.com
CoreWeave Buying Marimo To Expand Unified AI Developer Platform
art.openpipe.ai
SFT Training - OpenPipe ART
thenewstack.io
How to turn AI production feedback into better agents - The New Stack
coreweave.com
Case Studies | CoreWeave
cryptobriefing.com
CoreWeave unveils Forge platform with MasterClass and Canva
youtube.com
Post-Training on CoreWeave Forge - YouTube
coreweave.com
Cline Selects CoreWeave to Power Autonomous Engineering
subconscious.dev
Thinking Machines Review (2026): Pricing, Pros and Cons
latent.space
Agents disprove Polysemanticity; greatly improve Interpretability
implicator.ai
OpenAI Veterans Launch $12B Fine-Tuning API Startup - Implicator.ai
app.begun.com
Expert Call: AI Model Post-Training Landscape - Begun
thursdai.news
November 2026 AI Releases: ARIA in the W&B MCP ... - ThursdAI
finance.biggo.com
Most AI Startups Are Scaling Into Bankruptcy | Lin Qiao, CEO of
thinkingmachines.ai
Tinker - Thinking Machines Lab
sec.gov
crwv-20260630 - SEC.gov
d18rn0p25nwr6d.cloudfront.net
COREWEAVE, INC., 10-Q filed on 8/12/2026 - Cloudfront.net
investors.coreweave.com
Financials - Quarterly Results - CoreWeave
sec-api.io
CoreWeave (CRWV) Q3 2026 Earnings: $132.5bn Backlog, 4.6 GW
exent.ai
Who Are CoreWeave's Customers? Microsoft, Meta, OpenAI and More
thecube.net
CoreWeave Fully Connected 2026 | Keynote Analysis - theCUBE
tickerbell.com
CoreWeave: Did the Debt Earn the Discount? - TickerBell
s205.q4cdn.com
UNITED STATES SECURITIES AND EXCHANGE COMMISSION
perplexity.ai
CoreWeave, Inc. Class A Common Stock - Perplexity
futurumgroup.com
CoreWeave Fully Connected 2026: Forge Brings RL to AI Teams
simplywall.st
CoreWeave (Nasdaq:CRWV) - Stock Analysis - Simply Wall St
donvitocodes.com
Latest AI Announcements, Model Releases & Research
d18rn0p25nwr6d.cloudfront.net
COREWEAVE, INC. - Cloudfront.net
suprmind.ai
Latest AI Hallucination Rates, Benchmarks and Leaderboards 2026
canaccordgenuity.com
CG Monthly TMMIS Report September 2026 - Canaccord Genuity
softwareequity.com
SEG SaaS Index - Software Equity Group
intro-act.com
Metaverse Newsletter - Intro-act
sec.gov
coreweave, inc. - SEC.gov
coreweave.com
CoreWeave Forge | Your AI Loop, Connected
youtube.com
CoreWeave Fully Connected 2026: Everything Announced in 10
coreweave.com
Watch Fully Connected 2026 On-Demand - CoreWeave
youtube.com
CoreWeave - YouTube
coreweave.com
CoreWeave Cloud Platform
simplywall.st
CoreWeave (NasdaqGS:CRWV) Stock Forecast & Analyst Predictions
coreweave.com
coreweave.com
CoreWeave Forge Post-Training Pricing: Serverless SFT and RL
coreweave.com
CoreWeave Forge Pricing
note.com
Can you return Agent failures to evaluation and fix them with ... - note
coreweave.com
CoreWeave Serverless RL | Train and Improve AI Agents
coreweave.com
CoreWeave Serverless Inference in Forge Demo
coreweave.com
CoreWeave Forge Inference, Sandboxes, and ARIA pricing
mughu.id
CoreWeave Forge Rilis: Harga Free–Pro & Platform Agen AI
coreweave.com
Boosting Agent Reliability with Serverless RL | CoreWeave Demo
coreweave.com
Serverless Inference and RL in ARENA | CoreWeave Video
zenn.dev
CoreWeave Forge の Free プランで、Agent の失敗を評価に戻して
coreweave.com
CoreWeave Agent Lens: Automate Agent Observability and
coreweave.com
CoreWeave Agent Lens Demo
coreweave.com
CoreWeave Agent Lens | AI Agent Observability
coreweave.com
CoreWeave Forge Connects the Full AI Development Loop
coreweave.com
CoreWeave ARENA | Production-Ready AI Cloud
coreweave.com
Prove Production Readiness with CoreWeave ARENA
coreweave.com
Inside the AI Cloud Shift and Future Infra | CoreWeave Video
coreweave.com
CoreWeave ARENA: Serverless and Dedicated Inference
investors.coreweave.com
CoreWeave to Acquire Weights & Biases - Industry Leading AI
investors.coreweave.com
CoreWeave Completes Acquisition of Weights & Biases
prnewswire.com
CoreWeave to Acquire Weights & Biases - Industry Leading AI
digg.com
CoreWeave RL Rollouts is said to load new weights about 15x faster
you.com
Nemotron 3.5 Lightning RL Rollouts Webinar - You.com
coreweave.com
RL Post-Training Nemotron 3.5 Lightning | CoreWeave Blog
coreweave.com
Closing the Inference to Post-Training Loop | CoreWeave Blog
thursdai.news
CoreWeave AI Releases: RL Rollouts & 26 More - ThursdAI
garysguide.com
CoreWeave x NVIDIA Dynamo Meetup | SF Tech Events - GarysGuide
luma.com
CoreWeave x NVIDIA Dynamo Meetup - Luma
you.com
You.com Author | You.com Team
welcome.ai
CoreWeave and You.com Drive Efficiency in Model Training
coreweave.com
MasterClass Improves Multi-Agent AI | CoreWeave Case Study
usedby.ai
How MasterClass uses CoreWeave - UsedBy.ai
coreweave.com
CoreWeave Powers MasterClass AI Teaching Agents with Weave
konsulteer.com
CoreWeave Launches Forge to Connect AI Model Development
coreweave.com
MasterClass Builds Multi-Agent AI Learners Trust - CoreWeave
coreweave.com
CoreWeave Forge: Turn AI Iteration Into Compounding Improvement
investors.coreweave.com
CoreWeave Forge Launches, Turning the AI Loop Production Run
siliconangle.com
On call AI teaching agents: how MasterClass tackles tutoring costs
coreweave.com
Customer Stories: How AI Leaders Scale on CoreWeave
one-shot.aitinkerers.org
Build Better AI Agents with RL & Fine-Tuning (Kyle from OpenPipe)
labs.scale.com
Enterprise Agent RL via Verifiable Feedback - Scale Labs
openreview.net
INJECTING RL SKILLS FOR CONTINUAL ADAPTATION
llm-d.ai
Run 40% more post-training experiments on the same GPUs ... - llm-d
hindustantimes.com
PCS, APO exam results: UPPSC files appeals against three HC verdicts quashing exam scores
indianexpress.com
‘Reservation for the unreserved’: Why High Court struck down a controversial UPPSC order
cognitiverevolution.ai
The RL Fine-Tuning Playbook: CoreWeave's Kyle Corbitt on GRPO
tianzhechu.com
SFT Memorizes, RL Generalizes: A Comparative Study of
openpipe.ai
Summary-RL - OpenPipe AI
hindustantimes.com
UPPSC challenges HC rulings that quashed 3 exam results over reservation rules
arxiv.org
Is Next-Chunk Reasoning RL Really Better than SFT? Revisiting
indianexpress.com
'Can't allow judicial uncertainty': Allahabad High Court stays single bench orders scrapping 3 UPPSC exam results
hindustantimes.com
HC directs status quo on orders quashing results of APO, PCS exams
perplexity.ai
RL Training For Math Reasoning - Perplexity
instadeep.com
Breaking the Performance Ceiling in Reinforcement Learning
coreweave.com
Superhuman Scales Grammarly Inference | CoreWeave Case Study
wandb.ai
Multi-domain large language model adaptation using synthetic data
wandb.ai
Weights & Biases' customers and case studies - WandB
coreweave.com
Walden Robotics: Robots on the Line | CoreWeave Case Study
coreweave.com
Wayve Trains Its AI Driver on CoreWeave Case Study
wandb.ai
Eval-driven LLMops: Lessons from Mercari's GenAI success at scale
wandb.ai
How Cohere trains LLMs using Weights & Biases tools - WandB
developersdigest.tech
Fine-tuning APIs compared (2026) - Developers Digest
upbusinessco.com
LLM Fine-Tuning Cost 2026: GPU, API and Partner Pricing
devtoollab.com
Best AI Fine-Tuning Platforms in 2026: Hosted and Open Source
beri.net
Your Fine-Tuned Model Can Cost $5840 a Month Before Use
metarix.io
Fine-Tuning API Pricing Compared: Where to Train Now - Metarix
aitoolbox.hk
LLM Fine-Tuning Pricing 2026 - AI Tool Lab
eesel.ai
CoreWeave pricing 2026: GPU costs per hour explained - eesel AI
Продукты, тарифы и хронология CoreWeave Forge
Я проанализировал программу воркшопа 8 декабря 2026 года и проследил ключевые сделки, включая приобретение Weights & Biases (май 2025), интеграцию OpenPipe и marimo (осень 2025) и запуск Forge (30 сентября 2026). Тарифная сетка включает бесплатный план Free (Weave, Agent Lens, Registry включены, но обучение и инференс идут по факту использования), Pro за $60/мес (для команд до 50 человек) и Enterprise. Serverless SFT и Serverless RL стоят $2.70 за активный GPU-час, а инференс-роллауты, хранение и оценки тарифицируются отдельно; при этом Agent Lens Insights и Model Distillation бесплатны до конца 2026 года.
Систематизация кейсов и проверка метрик
Мне удалось собрать ключевые клиентские внедрения: например, You.com и NVIDIA с Nemotron 3.5 Lightning (рост точности BrowseComp с 37% до 45%, ускорение загрузки в 15 раз), Shell (рост точности на 26% на базе Llama 3.3 405B), а также Walden Robotics и MasterClass. При этом многие яркие заявления — например, о 40% экономии в Serverless RL или десятикратном преимуществе Agent Lens по стоимости — пока остаются неподтверждёнными оценками самого вендора, которые я чётко отделяю от независимых бенчмарков.
Конкурентный анализ, риски и скрытые затраты
Я сопоставил экосистему CoreWeave с Together AI, Fireworks AI, Modal, Thinking Machines Tinker и OpenAI RFT (чей self-serve fine-tuning полностью прекращает работу в январе 2027). Изучение документации и отчётности SEC (10-Q/10-K) выявило основные финансовые и технологические риски: серьёзную долговую нагрузку, концентрацию выручки на Microsoft, скрытые издержки на превышение квот Weave ingestion ($0.10–$0.20/МБ) и объектное хранилище, а также привязку к платформе через закрытый контур автоматизации.
Завершение сбора и переход к отчёту
Весь массив первичных источников, включая пресс-релизы, страницы тарификации, документацию, клиентские кейсы и независимые обзоры, собран и систематизирован. Я завершаю исследовательскую фазу и приступаю к формированию детального структурированного отчёта со всеми ссылками, датами и разграничением фактов и заявлений вендора.
В ходе предварительного исследования было собрано огромное количество информации. Сейчас я тщательно анализирую и структурирую все данные, чтобы отчет получился связным и охватывал все ключевые моменты. Так как это глубокий и детальный анализ, подготовка итогового отчета может занять до 30 минут.
А теперь начинается самая кропотливая работа! Я объединяю всю информацию в подробный отчёт, перепроверяю детали и довожу его до совершенства. Создание столь основательного материала может занять несколько минут, так что можете спокойно отойти по своим делам, пока я всё заканчиваю.

## Источники (a[href])
- https://www.google.pt/intl/en/about/products
- https://www.coreweave.com/news/coreweave-forge-launches-turning-the-ai-loop-production-run-into-a-better-model-and-agent
- https://investors.coreweave.com/news/news-details/2026/CoreWeave-Forge-Launches-Turning-the-AI-Loop-Production-Run-Into-a-Better-Model-and-Agent/default.aspx
- https://www.lightreading.com/ai-machine-learning/coreweave-forge-launches
- https://www.coreweave.com/forge-pricing/post-training
- https://www.coreweave.com/forge-pricing
- https://www.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens
- https://www.developersdigest.tech/models/fine-tuning
- https://devtoollab.com/blog/best-ai-fine-tuning-platforms
- https://www.beri.net/article/fine-tuning-pricing-openai-azure-bedrock-vertex-hosting-fee-monthly-cost-2026
- https://www.coreweave.com/solutions/reinforcement-learning
- https://simplywall.st/stocks/us/software/nasdaq-crwv/coreweave
- https://futurumgroup.com/insights/coreweave-fully-connected-2026-forge-brings-frontier-lab-rl-to-every-ai-team/
- https://www.coreweave.com/events/fine-tune-and-evaluate-an-ai-agent
- https://luma.com/wandb-dpo1
- https://simonwillison.net/2025/Oct/31/coreweave-acquires-marimo/
- https://investors.coreweave.com/news/news-details/2025/CoreWeave-to-Acquire-Weights--Biases---Industry-Leading-AI-Developer-Platform-for-Building-and-Deploying-AI-Applications/default.aspx
- https://investors.coreweave.com/news/news-details/2025/CoreWeave-Completes-Acquisition-of-Weights--Biases/default.aspx
- https://www.insiderfinance.io/news/nvidia-invests-in-coreweave-to-build-ai-factories
- https://hokai.io/guides/hugging-face-vs-openpipe
- https://openpipe.ai/blog/summary-rl
- https://layer2c.com/assessment/coreweave/
- https://www.coreweave.com/products/coreweave-forge
- https://www.coreweave.com/blog/coreweave-forge-turn-ai-iteration-into-compounding-improvement
- https://www.coreweave.com/products/coreweave-forge/serverless-rl
- https://note.com/tfcxzaqwerds/n/n340cbc3e0fb6?hl=en
- https://www.coreweave.com/blog/agentic-workflows-in-production-mechanisms-trade-offs-costs-and-design-patterns
- https://www.subconscious.dev/providers/thinking-machines
- https://www.coreweave.com/resources/videos/coreweave-serverless-inference-start-building-in-coreweave-forge
- https://www.coreweave.com/resources/case-studies/superhuman-scales-grammarlys-model-to-100-000-requests-per-second-with-coreweave
- https://latent.space/p/ainews-agents-disprove-polysemanticity/
- https://www.coreweave.com/products/coreweave-forge/serverless-inference
- https://www.coreweave.com/products/coreweave-forge/agent-lens
- https://wandb.ai/site/customers/
- https://openpipe.ai/blog/serverless-rl
- https://www.coreweave.com/news/coreweave-acquires-marimo-to-unify-the-generative-ai-developer-workflow
- https://www.coreweave.com/coreweave-arena
- https://www.coreweave.com/resources/videos/prove-production-readiness-with-coreweave-arena
- https://thursdai.news/releases/2026-11
- https://www.coreweave.com/blog/post-training-at-the-frontier
- https://you.com/resources/coreweave-webinar-closing-the-loop-inference-post-training
- https://thursdai.news/companies/coreweave
- https://you.com/resources-authors/you-com-team?0300a435_page=25
- https://one-shot.aitinkerers.org/p/build-better-ai-agents-with-rl-fine-tuning-kyle-from-openpipe
- https://wandb.ai/site/customers/shell/
- https://www.coreweave.com/resources/case-studies/how-walden-robotics-puts-general-purpose-robots-to-work
- https://www.usedby.ai/case-studies/masterclass-coreweave
- https://www.coreweave.com/resources/case-studies/how-masterclass-builds-multi-agent-ai-that-learners-can-trust
- https://siliconangle.com/2026/10/06/ai-teaching-agents-masterclass-tackles-tutoring-costs-fullyconnected/
- https://wandb.ai/site/customers/mercari/
- https://www.coreweave.com/news/cline-selects-coreweave-to-power-high-performance-autonomous-engineering
- https://www.coreweave.com/resources/case-studies/wayve-trains-the-ai-driver-on-coreweave-cloud-to-bring-autonomy-to-any-car-anywhere
- https://wandb.ai/site/customers/how-cohere-trains-business-critical-llms-with-the-help-of-wb/
- https://suprmind.ai/hub/ai-hallucination-rates-and-benchmarks/
- https://d18rn0p25nwr6d.cloudfront.net/CIK-0001769628/6aa70dc1-592c-44f2-aeae-a78d51a52fe7.pdf
- https://metarix.io/fine-tuning-api-pricing
- https://openreview.net/pdf?id=D93migx9av
- https://www.aitoolbox.hk/articles/best-llm-fine-tuning-pricing-2026-together-vs-fireworks-vs-vertex-vs-predibase/
- https://finance.biggo.com/podcast/6d70138da8dabb88
- https://upbusinessco.com/blogs/llm-fine-tuning-cost/
- https://www.implicator.ai/mira-muratis-thinking-machines-lab-six-openai-veterans-launch-tinker-with-2b-seed-12b-valuation/
- https://thinkingmachines.ai/tinker/
- https://art.openpipe.ai/fundamentals/sft-training/
- https://www.coreweave.com/resources/videos/how-reinforcement-learning-improves-ai-agent-reliability-in-production
- https://www.eesel.ai/blog/coreweave-pricing
- https://www.exent.ai/resources/who-are-coreweaves-customers
- https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis
- https://www.constellationr.com/insights/news/coreweave-launches-coreweave-forge-heres-look-strategy
- https://www.tickerbell.com/research/coreweave-did-the-debt-earn-the-discount
- https://cryptobriefing.com/coreweave-forge-cloud-product-margins/
- https://www.nasdaq.com/press-release/coreweave-forge-launches-turning-ai-loop-production-run-better-model-and-agent-2026
- https://www.datacenterknowledge.com/ai-data-centers/coreweave-targets-enterprises-with-forge-platform
- https://www.ai-360.online/coreweave-forge-connects-the-full-ai-development-loop/
- https://www.coreweave.com/newsroom
- https://openpipe.ai/blog
- https://speakerdeck.com/olachinkei/w-and-bgaxin-sikuririsusitaserverless-rlnoshao-jie-w-and-b-lian-tian-qi-fu
- https://github.com/api-evangelist/wandb
- https://www.coreweave.com/companies/weights-and-biases
- https://www.investing.com/news/company-news/coreweave-to-acquire-ai-development-platform-marimo-93CH-4320505
- https://www.ai-360.online/coreweave/
- https://pulse2.com/coreweave-buying-marimo-to-expand-unified-ai-developer-platform/
- https://thenewstack.io/ai-agent-evaluation-loop/
- https://www.coreweave.com/event-category/case-study
- https://www.youtube.com/watch?v=Ha7JdvJUtW4&vl=en
- https://app.begun.com/opportunities/expert-call-ai-model-post-training-landscape?ref=o5b2fc5dfy1l
- https://www.sec.gov/Archives/edgar/data/1769628/000176962826000366/crwv-20260630.htm
- https://d18rn0p25nwr6d.cloudfront.net/CIK-0001769628/4cdceb47-e042-4da6-b6d9-f99eeb64de15.html
- https://investors.coreweave.com/financials/quarterly-results/default.aspx
- https://www.thecube.net/events/coreweave/coreweave-fully-connected-2026/content/Videos/a2f7b4e7-f32f-4587-a3d4-3efd2b188138
- https://s205.q4cdn.com/133937190/files/doc_financials/2025/q2/CRWV-Q2-2025-10Q.pdf
- https://www.perplexity.ai/finance/CRWV/earnings?eventId=662772&tab=transcript
- https://www.donvitocodes.com/ai-news
- https://www.canaccordgenuity.com/4a8dc3/globalassets/capital-markets/documents/newsletters/tech/cg-monthly-tmmis-report-september-2026.pdf
- https://softwareequity.com/saas-index
- https://www.intro-act.com/uploads/allnewsletter/2025061302092382500863.pdf
- https://www.sec.gov/Archives/edgar/data/1769628/000114036125036118/ny20053122x6_s4a.htm?ref=wheresyoured.at
- https://www.youtube.com/watch?v=ZdDNT6zOv8w
- https://www.coreweave.com/fully-connected-2026/on-demand
- https://www.youtube.com/@CoreWeave
- https://www.coreweave.com/platform
- https://simplywall.st/stocks/us/software/nasdaq-crwv/coreweave/future
- https://www.coreweave.com/forge-pricing/inference-agents
- https://mughu.id/blog/coreweave-forge-rilis-harga-platform-agen
- https://www.coreweave.com/resources/videos/run-and-improve-your-ai-agent-with-serverless-inference-and-rl
- https://zenn.dev/takuh/articles/7fb730767217f2
- https://www.coreweave.com/resources/videos/coreweave-agent-lens-intelligent-agent-observability-at-enterprise-scale
- https://www.coreweave.com/resources/videos/inside-the-ai-cloud-shift-and-the-future-of-infrastructure
- https://www.coreweave.com/resources/videos/coreweave-arena-serverless-and-dedicated-inference
- https://www.prnewswire.com/news-releases/coreweave-to-acquire-weights--biases---industry-leading-ai-developer-platform-for-building-and-deploying-ai-applications-302392342.html
- https://digg.com/ai/44zd757p
- https://www.coreweave.com/blog/closing-the-loop-between-inference-and-post-training
- https://www.garysguide.com/events/lu9oz5j/CoreWeave-x-NVIDIA-Dynamo-Meetup
- https://luma.com/CWDynOctMeetup
- https://welcome.ai/content/coreweave-and-youcom-drive-efficiency-in-model-training
- https://www.coreweave.com/news/coreweave-ai-cloud-platform-powers-masterclasss-ai-teaching-agents
- https://www.konsulteer.com/article/coreweave-launches-forge-to-connect-ai-model-development-monitoring-and-deployment
- https://www.coreweave.com/resources/videos/how-masterclass-builds-multi-agent-ai-that-learners-can-trust
- https://www.coreweave.com/case-studies
- https://labs.scale.com/blog/scaling-enterprise-agent-performance-with-reinforcement-learning-via-verifiable-feedback-loops
- https://llm-d.ai/blog/increase-researcher-velocity-rl-llm-d-time-slicing
- https://www.hindustantimes.com/cities/others/pcs-apo-exam-results-uppsc-files-appeals-against-three-hc-verdicts-quashing-exam-scores-101796310854289.html
- https://indianexpress.com/article/explained/explained-law/allahabad-high-court-uppsc-reserved-candidates-general-merit-list-recruitment-10990618/
- https://www.cognitiverevolution.ai/the-rl-fine-tuning-playbook-coreweave-s-kyle-corbitt-on-grpo-rubrics-environments-reward-hacking/
- https://tianzhechu.com/SFTvsRL/assets/sftvsrl_paper.pdf
- https://www.hindustantimes.com/india-news/uppsc-challenges-hc-rulings-that-quashed-3-exam-results-over-reservation-rules-101796283346920.html
- https://arxiv.org/html/2608.23256v1
- https://indianexpress.com/article/cities/lucknow/allahabad-high-court-stays-uppsc-exam-result-orders-10995932/
- https://www.hindustantimes.com/cities/others/hc-directs-status-quo-on-orders-quashing-results-of-apo-pcs-exams-101796637917631.html
- https://www.perplexity.ai/en-GB/hub/blog/rl-training-for-math-reasoning
- https://instadeep.com/2025/11/breaking-the-performance-ceiling-in-reinforcement-learning/
