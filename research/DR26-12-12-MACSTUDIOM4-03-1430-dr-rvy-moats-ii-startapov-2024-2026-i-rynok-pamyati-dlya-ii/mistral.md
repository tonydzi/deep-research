# DR26-12-12-MACSTUDIOM4-03-1430 — raw report from mistral

> Unedited output of one model. Our reconciled synthesis is the page one level up.

Рвы (moats) ИИ-стартапов 2026: что реально работало, рынок памяти для ИИ-агентов, и что делать команде без денег на compute

Дата отчёта: 12 декабря 2026. Заказчик: Palo Alto AI Research Lab (память ИИ под контролем пользователя: открытая схема памяти, оркестратор сменных LLM, локальное хранилище, memory firewall, публичный реестр тестов, бенчмарк надёжности памяти). Язык источников: преимущественно EN, все ссылки — полные https:// URL. Факты помечены ссылками; subjective оценки помечены как (оценка автора / гипотеза).

1. Вопрос (интерпретация задачи)

Какие типы конкурентных рвов реально работали у ИИ-стартапов в 2024–2026 и что происходило, когда frontier-лаборатория (OpenAI/Anthropic/Google) выпускала то же самое; кто и чем защищается на рынке памяти для ИИ-агентов; кто похож на наш стартап (open schema + LLM-нейтральность + steward бенчмарков + memory firewall/zero-trust); какие рвы доступны маленькой команде без капитала на compute и что делать в первые 30 дней.

2. Краткие выводы (ranked)

«Обёртки» умерли массово, но не все. По оценкам CB Insights/Gartner, ~80% AI-wrapper-стартапов умрут к концу 2026; по одному из анализов, 81% закрытых в 2025 году американских ИИ-стартапов были «тонкими обёртками» (York IE, Zack Liscio). OpenAI «съел» 200+ профинансированных GPT-wrapper в одном 2024 году (Value Add VC). Из 14 000+ ИИ-стартапов, запущенных с 2022, 3 800 закрылись в 2025 (Grey Journal). Факт-иллюстрация «Sherlocking’а»: в ноябре 2023 OpenAI добавил загрузку файлов в ChatGPT, и десятки «ChatGPT для PDF»-стартапов с реальной выручкой потеряли смысл за одну ночь (York IE).

Работали рвы, которые «срастаются» с использованием, а не копируются релизом: data flywheel на проприетарных данных, глубокая встроенность в workflow/system-of-record, дистрибуция, стандарт/протокол под нейтральным управлением, комплаенс/доверие, сеть/сообщество. Лидеры: Harvey ($300M ARR к маю 2026, оценка $11B, большинство AmLaw 100) (Value Add VC, Sourcery), Abridge ($5.3B, 1.5M приёмов у врачей) (Grey Journal), Cursor ($2B ARR к марту 2026, 60% выручки — enterprise) (Digital Applied), Supabase (~$170M ARR, оценка Sacra, май 2026; $10.5B после $500M раунда в июне 2026) (Sacra).

Рынок памяти для агентов в 2026 — перегрет по финансированию и пуст по выручке. Все платформы (OpenAI с апреля 2024, Anthropic с осени 2025, Google с 2025) встроили cross-session memory в consumer-продукты, а весной 2026 все трое одновременно добавили импорт/экспорт памяти друг у друга (Tech-Insider, ReGild). По данным TechCrunch (через AIBase), ни одна memory-компания не раскрывает годовые продажи; у Zep по S&P 451 Research (апрель 2026) annualized revenue — single-digit миллионов, у Mem0 ($24M Series A, октябрь 2025) выручка не раскрывается (AIBase, Tom Rochette). «Большая tech использует память как lock-in, стартапы пока не могут её продавать» (AIBase). Гипотеза автора: выживут не «хранилища памяти», а слои governance/portability/security вокруг памяти.

Бенчмарки памяти — кризис доверия. LoCoMo/LongMemEval/BEAM соревнуются, но вендорские цифры не воспроизводятся: Maximem в 2026 перемерял вендоров на открытом harness, ранний 2026 пользователь не смог воспроизвести LoCoMo-результат Mem0 на её же платформе (~20% вместо заявленного) (Maximem, Agent Systems). По оценке The Deep Feed, на agent-бенчмарках относительная ошибка до 100%, 27 приватных вариантов «играют» лидерборды (The Deep Feed). Вывод для нас: нейтральный steward с подписанными/воспроизводимыми результатами (паттерн Bench'd) — это реальный, пока незанятый ров.

Самый недооценённый ров для нашей ниши — «memory firewall / zero-trust для памяти». Input-guardrails commoditизировались и скуплены стратегами ($2B+ M&A в 2025–2026: Protect AI→Palo Alto Networks, Prompt Security→SentinelOne, CalypsoAI→F5, Promptfoo→OpenAI, Lakera→Check Point) (1kx), а вот memory poisoning (отравление долговременной памяти через indirect prompt injection) — атака, против которой существующие защиты не работают (arXiv 2606.04329, K2). За abril–сентябрь 2026 в agent security/governance влили $435M (12 раундов), включая AIR Security ($50M seed), Cymphony ($25M Series A), HiddenLayer ($100M Series B) (TechSignal). 68% организаций не отличают действия агентов от людей в логах (CSA/Aembit, через Zentera).

Стандарты памяти уже формируются — и это наш шанс. В первом полугодии 2026 появилось как минимум 3 независимых proposal (MIF, memorywire, community-driven Open Memory Protocol) (Stan Tyan). В сентябре 2026 Mozilla + IBM + AI Disclosures Project запустили Open Memory Protocol (OMP) с 35+ организациями-участниками (GitHub OMP, Asimov Addendum); W3C открыл Community Group по memory interoperability с charter v1.1 (принят 23.11.2026), включающим ML-DSA-65 подписи и криптографическое удаление по GDPR Art. 17 (W3C CG); Engram spec (Apache-2.0) с двумя reference-реализациями (OpenClaw, Hermes) — SSRN. Урок MCP: протокол выигрывает, когда его отдают под нейтральное управление — Anthropic передал MCP в Agentic AI Foundation при Linux Foundation 9 декабря 2025 (Linux Foundation, Wikipedia MCP).

Для команды без compute сильнейшие рвы: (а) open-source + community как дистрибуция, (б) стандарт/протокол под нейтральным steward’ством, (в) комплаенс/доверие (EU AI Act действует с 2.08.2026, GDPR Art. 17/20 для памяти агентов, ISO 42001 — чекбокс в RFP), (г) публичный реестр тестов/бенчмарк, (д) встроенность в workflow через MCP-серверы и IDE, (е) local-first + portability как защита от lock-in. «Первые 30 дней» — см. §6: один painful workflow, 10–20 интервью до кода, открытый артефакт в первую неделю, ранний публичный бенчмарк, вступление в существующий стандарт (OMP/W3C), а не изобретение своего, SOC 2/EU AI Act как enterprise-wedge, один собственный канал дистрибуции.

3. Методология

Угол поиска: (1) типы рвов и «смерть от релиза лабы» (Sherlocking, kill-lists, выжившие); (2) рынок памяти для агентов: вендоры, финансирование, бенчмарки, платформенная память, MCP memory servers, атаки на память; (3) компании, похожие на Palo Alto AI Research Lab (open schema, нейтральность, eval-steward, memory firewall/zero-trust, agent identity); (4) рвы без compute + «первые 30 дней» + истории HF/Cursor/LangChain/Supabase/Chroma/W&B.

Типы источников: первичные (company blogs, Linux Foundation, W3C, EC, arXiv, GitHub), tier-1 медиа (TechCrunch, VentureBeat, Bloomberg-цитаты, AFP), VC-аналитика (a16z, 1kx, Sacra, Activant), агрегаторы/блоги (помечены меньшей надёжностью). Ограничения: выручка memory-стартапов mostly undisclosed; многие «цифры» — оценки третьих лиц (Sacra и др.) и помечены как оценки; часть страниц (Forbes, AIBase, arXiv abs, EU-Startups, MacPaw) не открылась напрямую — для них использованы сниппеты поисковой выдачи и указана сниженная надёжность; benchmark-цифры вендоров оспорены и приведены с оговорками. Все выполненные запросы и реально открытые URL — в Приложении.

4. Результаты
4.1. Какие типы рвов реально работали в 2024–2026, и что случилось, когда лаба выпустила то же

A. Data flywheel / проприетарные данные — работает в вертикалях, проваливается в горизонталях. Harvey: $195M ARR конец 2025 → $300M ARR май 2026, оценка $11B (март 2026, GIC+Sequoia), большинство AmLaw 100, 100k+ юристов в 1 300 организациях (Value Add VC, Sourcery); ров = проприетарный юридический корпус + workflow + репутация у BigLaw (per-seat поверх кастомных fine-tune и интеграций). Abridge: $300M при $5.3B (июнь 2025), 1.5M encounters, burnout врачей 51.9%→38% (Grey Journal). EvenUp: $2B оценка, 10 000 дел/неделю; Sierra: $150M+ ARR в поддержке; Filevine $250M ARR (BuildMVPFast, SaaS Mag, Contrary). Обратная сторона: Jasper упал с ~$120M (2023) до ~$55M (2024), AI-search-обёртки обрушились после масштабирования Google AI Overviews до ~2B MAU (Maketocreate). Юридический разбор, почему data moat работают именно в регулируемых вертикалях: Stanford Law PDF.

B. Встроенность в workflow / вертикальный system-of-record — сильнейший «продуктовый» ров. Cursor: $100M ARR (янв 2025) → $500M (июнь) → $1B ARR + Series D $2.3B при $29.3B (ноябрь 2025) → $2B ARR (2 марта 2026, Bloomberg/TechCrunch); 50 000+ команд, ~70% Fortune 1000, ~60% выручки — enterprise к началу 2026 (Digital Applied, Awesome Agents, Baeseokjae). Выжил при этом Claude Code ($500M+ run-rate) и Copilot, потому что IDE = system of record (a16z). Windsurf (Codeium): $40M→$100M ARR за 4 месяца, но $3B-сделка с OpenAI сорвалась 11.07.2025, Google заплатил $2.4B за основателей+лицензию, Cognition купил бизнес ($82M ARR) в июле 2025 (Postbeam, AI Founder Atlas, PromptQuorum) — урок: workflow-ров держит до M&A, но не гарантирует независимость. Salesforce Agentforce: $800M ARR к началу 2026 (Signal/ReadSignal). Тем временем standalone vector DB теряют долю: hybrid retrieval intent вырос с 10.3% до 33.3% за Q1 2026, а Weaviate/Milvus/Pinecone/Qdrant уступают share custom-стекам и provider-native retrieval; pgvector «съел» нижний сегмент (VentureBeat, Datarekha, The AI Engineer).

C. Дистрибуция — «последний устойчивый ров» (GTMfund через TechCrunch 2026; Forbes, август 2026: «остались только data и distribution») (Rare Founders, Forbes). Lovable: $100M ARR за 8 месяцев (июль 2025), 10M+ сгенерированных проектов — каждый опубликованный проект = бесплатная дистрибуция; $400M ARR/$6.6B (дек 2025), $500M annualized к маю 2026 (Lognorm, OnePC, Sacra). Supabase конвертировала «конкурентов» Bolt и Lovable в клиентов через white-label «Supabase for Platforms» (Sacra). Инкумбенты: Meta AI ~1B MAU (Q1 2025) (Rework), OpenAI 900M+ WAU (фев 2026) (Lognorm), Salesforce AppExchange: 175k+ клиентов, 91% используют (Kingy).

D. Стандарт/протокол — ров, если отдать под нейтральное управление. MCP: запущен Anthropic в ноябре 2024, к марту 2026 — 97M downloads и поддержка у Claude, GPT-5.4, Gemini, Copilot, AWS Bedrock; интеграции Microsoft (июль 2025, 45M) и AWS (ноябрь 2025, 68M); 9 декабря 2025 передан в Agentic AI Foundation при Linux Foundation (platinum: AWS, Google, Microsoft, Anthropic, OpenAI, Block, Bloomberg, Cloudflare) (Medium, Linux Foundation, Wikipedia). A2A (Google, апрель 2025) — под Linux Foundation с июня 2025, 150+ организаций, v1.0 с JWS-подписанными Agent Cards (IDSync, Wikipedia A2A). В пространстве памяти стандартов пока нет (по состоянию на середину 2026 — «no RFC-level standard»), но появились OMP (Mozilla/IBM/AI Disclosures Project, сент 2026, 35+ orgs, runtime-proposal смержен 7.12.2026), W3C AI Agent Memory Interop CG (charter v1.1, 23.11.2026; scope: зашифрованные memory cells, ML-DSA-65/NIST FIPS-204, cryptographic erasure по GDPR Art. 17, crosswalks к NIST AI RMF / ISO 42001 / EU AI Act), Engram spec (Apache-2.0, engramspec.org, две независимые reference-реализации — OpenClaw и Hermes) (GitHub OMP, W3C, SSRN Engram, PLUR, Stan Tyan). Гипотеза автора: здесь формируется «MCP для памяти», и окно для steward-позиции — ближайшие 6–12 месяцев.

E. Комплаенс/доверие — ров, который лабы не хотят трогать (liability). EU AI Act (Regulation (EU) 2024/1689): enforcement powers у AI Office и национальных регуляторов — с 2 августа 2026 (EC, EU-Startups). Уже в начале 2026 procurement и legal в банках/страховых/телекомах включают AI Act compliance в вендорские опросники — «compliance стал критерием покупки» (Lexic, Tech-Insider). ISO 42001 превращается в чекбокс RFP (Compliance AI Scout). GDPR для памяти агентов: право на удаление должно «докапываться» до графов/векторов/кешей (Astraea, Cognee GDPR). Vanta: $100M ARR (фев 2025), 7 000+ клиентов (Tech-Insider). SecurityPal называет своим рвом датасет из 2M аннотированных security questionnaires за 5 лет (TheStreet). Zep продаёт SOC 2 Type II + HIPAA BAA как часть memory-платформы (Tom Rochette).

F. Сеть/сообщество. Replit: community стал ровом (builders showcase projects), $525M annualized (апр 2026) при оценке $9B (Taskade, Sacra). Hugging Face Hub: 3M+ моделей/датасетов — network effect (FourWeekMBA); 18M+ пользователей по заявлению Nvidia (Value Add VC).

G. Скорость — единственный ров «в день 0», но он быстро тает. YC Lightcone (цитата Varun Mohan/Windsurf): «в начале единственный ров стартапа — скорость»; Cursor в 2023–2024 работал однодневными спринтами (Tech Team Strategy). a16z после сделки Cursor+SpaceX ($60B, 14.08.2026): «побеждает самая быстро итерирующая команда» (a16z, Value Add VC).

H. Что умерло, когда лаба выпустила «то же». Kill-list’ы: TechCrunch graveyard (14.11.2026: Character.AI — Chapter 11 в октябре 2026; Ollie — shutdown; S&P: 42% ИИ-инициатив внутри корпораций забрасываются; OpenAI закрыл Atlas < чем за год и Operator, влив фичи в ChatGPT), KilledByAI (186 продуктов; $19.8B, привлечённых 39 умершими ИИ-компаниями — funding-страница), IdeaProof (363+ провала 2023–2026), Venture Curator (14 релизов лаб против стартапов в их пути: 4 механизма смерти и 3 позиции, которые выжили всегда). Конкретика: Sora закрыта 26.04.2026 (downloads −67% от пика ноября 2025; $1B-сделка Disney сорвалась), но рынок видео не схлопнулся — Kling +4% WAU до 2.6M, рост у Runway/Pika/Vidu; при этом Pika — $7.6M revenue на $80M raised, Runway −$155M EBITDA, Kling ~$240M ARR (Digital Applied, Morphed, Cinevva, Substack). Yupp (платформа сравнения 800+ моделей) закрылась в марте 2026 — «недостаточный PMF»; Huxe — май 2026; Humane AI Pin — февраль 2025, активы куплены HP за ~$116M (TechCrunch, Jacksonville News24). Rewind AI закрылся после покупки материнской компании Meta; альтернатива — on-device LUCI/Screenpipe/TwinMind (LUCI). MIT NANDA 2025: из $30–40B корпоративных трат на GenAI 95% пилотов дали нулевой измеримый эффект (Brainpool).

4.2. Рынок памяти для ИИ/агентов: кто чем защищается, деньги, что умерло

Размер рынка (оценки аналитиков, не факты компаний): agentic AI $7.84B (2025) → $52.6B (2030, CAGR 46.3%, MarketsandMarkets через DEV.to); agentic stack $6.76B (2025) → $46B (2030) (New Market Pitch); memory/context TAM $12–18B (2025) → $60–90B (2030) по IDC/Gartner/Forrester (SparkCo); vector DB $3.2B (2025) → $8.95B (2030) (SyncSoft); Gartner: 40% enterprise-приложений встроят task-specific агентов к 2026 (SyncSoft).

Вендоры и их «защита»:

Mem0 (mem0.ai) — extraction-based memory layer, Apache 2.0, 58k+ GitHub stars, 150k+ developers (авг 2026), 186M API-вызовов за Q3 2025, заявлен как exclusive memory provider для AWS Agent SDK; $3.9M seed + $24M Series A (октябрь 2025, Basis Set Ventures, Peak XV, GitHub Fund, YC); бенчмарки (self-reported): LoCoMo 92.5%, LongMemEval 94.4%, BEAM-1M 64.1% / BEAM-10M 48.6%; DolphinBench (сент 2026) — проверка действий в симулируемых приложениях (Ry Walker, SparkCo, Cloudspress, AgenticWire, Mem0 benchmarks, Value Add VC). Ров: developer distribution + OSS + benchmark-narrative. Слабость: воспроизводимость (см. ниже), выручка не раскрыта.

Zep — temporal knowledge graph (Graphiti, Apache 2.0, 25–30k stars); bi-temporal invalidation фактов, provenance к эпизодам; Cloud / BYO-keys / BYO-cloud, SOC 2 Type II, HIPAA BAA; клиенты Samsung, Zscaler, Quorum, HoneyBook; финансирование не объявлено (bootstrapped/undisclosed), ~$7.4M по оценке AIBase; S&P 451 Research (апр 2026): annualized revenue — single-digit $M; Community Edition (self-host) закрыт в апреле 2025; LongMemEval 63.8% vs Mem0 49.0% (по AIBase) — но чужие графики оспаривают цифры (Tom Rochette, Systemaic, AIBase). Ров: enterprise compliance + временная семантика; слабость: низкая выручка.

Letta (ex-MemGPT, Berkeley) — stateful agent runtime, память как часть агента; $10M seed (сент 2024, Felicis, $70M post-money) + $30M Series A (апр 2026); февраль 2026 — перестройка вокруг «context repositories»; LoCoMo 74.0% (file-search агент на GPT-4o mini) (Felicis, Cloudspress, Axisterian, Agent Systems). Ров: OSS + stateful-архитектура; слабость: конкуренция с платформенной памятью.

Cognee — knowledge-graph memory (ECOG/KG), €7.5M seed (фев 2026), 70+ компаний в проде, Bayer; 1M pipeline runs в 2025 (Cognee blog, TrendingTopics).

Supermemory — context engine + profile memory; $2.6–3M seed (окт 2025, Susa Ventures и др., angels: Jeff Dean, Dane Knecht), основатель 19 лет; 26.8k stars; self-hosted local binary (бесплатно до 10k документов, полностью offline с локальной моделью; v3/v4 API закрываются 31.12.2026); headline «97%» — это Recall@20, не accuracy (StartupWired, Ry Walker, Supermemory docs, Maximem). Ров: local-first/privacy — ровно наша ниша.

Graphon Labs — graphon-математика для persistent memory; stealth 14.05.2026 ($8.3M seed) → $35M Series A (10.11.2026, RRE Ventures + HP, Energy Impact Partners, Hitachi Ventures, Gaia VC), всего $43.3M; клиенты 49ers, Hitachi, HP (Unite.AI, Dealroom).

Прочие: Memories.ai (visual/video memory): $16M seed (22.06.2026) + $8M extension (Dealroom, Signalbase); Hyperspell (YC F25, connectors Slack/Gmail/Notion/Drive) (Startup Intros); memU, Kinic, Memobase, EverMind, Sentra, Maximem Synap (заявляет #1 LongMemEval 95.6%, 28.10.2026), LangMem (LangChain), Memori (open-source) (Mnemoverse landscape, Maximem evals).

Платформенная память (главный «Sherlock»): OpenAI memory в ChatGPT с апреля 2024; «Dreaming» (фоновая курация памяти) — 4.06.2026; удвоение capacity для Plus/Pro — сент 2026. Anthropic: on-demand recall авг 2025, auto memory сент 2025 (сначала Team/Enterprise), Pro/Max окт 2025, free tier 2.03.2026, редактируемые записи 10.07.2026, memory-store primitive для Managed Agents — апрель 2026. Google: manual memory фев 2025, auto Personal Context авг 2025, переименование в Gemini Personal Intelligence янв 2026, импорт памяти из ChatGPT и Claude — март 2026. Март 2026: все трое одновременно ввели импорт/экспорт памяти (Tech-Insider, MemoryLake, Remynd, ReGild, AIBase). Следствие: consumer memory = table stakes и lock-in лаб; точка ценности сместилась к enterprise agents, portability и governance.

MCP memory servers: 20+ серверов на Glama (ноябрь 2026): reference Knowledge Graph Memory Server (Anthropic), Basic Memory, Zep Context MCP, doobidoo/mcp-memory-service, MemPalace, hippo (repo-local память для coding-агентов) и др. (Glama, Mnemoverse library, MemBase, Coworker). Атаки на MCP-память: NSA выпустил CSI по безопасности MCP (май 2026) (NSA PDF); tool poisoning / rug pulls (Invariant Labs, апр 2025; первый вредоносный MCP-сервер в wild — Koi Security, сент 2025, npm-пакет под Postmark); 40+ CVE в 2026, CVE-2025-6514 (mcp-remote, CVSS 9.6); WhatsApp MCP exfiltration chain (CSA Labs, Checkmarx, Ransomnews). Memory poisoning как класс: систематическое исследование arXiv 2606.04329 — «existing prompt injection defenses fail to cover memory poisoning attacks» (arXiv); «Poison Once, Exploit Forever» (web agents, arXiv 2604.02623) (arXiv); MemHarmBench (нояб 2026) — реальные coding-агенты, двухсессионные атаки (AI Agent Memory); Unit 42: indirect injection может тихо отравлять persistent state (Zylos). Это и есть ниша «memory firewall».

Бенчмарки и кризис доверия: LoCoMo (Snap Research, ACL), LongMemEval, BEAM (1M/10M), STATE-Bench, MemoryAgentBench (arXiv 2507.05257), MEME (KAIST, май 2026 — Cascade/Absence, где 6 систем в среднем 3%/1%), DolphinBench (Mem0) (Mem0, Mnemoverse field guide, Bench'd, Aterna). Цифры 2026 (self-reported, методологии различаются): Mem0 LoCoMo 92.5% / LongMemEval 94.4%; Zep LoCoMo 94.7% / LongMemEval 90.2%; Letta LoCoMo 74.0%; Cognee стандартных бенчмарков не публикует (Open Source AI Review). Maximem перемерял на открытом harness: Synap #1 LongMemEval 95.6% (28.10.2026); ранний 2026 кейс: LoCoMo Mem0 не воспроизвёлся (~20%), Supermemory-chart показывает Zep 71.2% против собственных январских цифр Zep (Maximem, Agent Systems). Eval-рынок: Braintrust $80M при $800M, LMArena $100M + $150M при $1.7B, Patronus $50M Series B (25.06.2026) — и одновременно «benchmark nobody trusts»: до 100% relative error, 27 приватных вариантов лидербордов (The Deep Feed).

Что уже умерло/затихло в нише памяти: Zep Community Edition (апр 2025); репозитории Memobase (no push с 11.01.2026), Microsoft Kernel Memory (с 08.06.2026), MemoryOS (с 07.07.2026) — тихо заброшены; MemPalace — retraitions бенчмарков и notice об impostor-домене; Rewind AI — shutdown после покупки Meta; потребительские «AI companion memory» (Character.AI — банкротство, Ollie — shutdown) (AI Agent Memory OSS, Mnemoverse, LUCI, TechCrunch). Факт: по TechCrunch (через AIBase), ни одна memory-компания не раскрывает годовые продажи; Zep — single-digit $M ARR по S&P (AIBase). Гипотеза автора: «память как фича» умерла в consumer (её съели платформы), «память как инфраструктура» живёт в enterprise, но monetization ещё не нашли — отсюда свободная ниша governance/security/portability.

4.3. Стартапы, похожие на Palo Alto AI Research Lab (open schema + LLM-нейтральность + eval/benchmark steward + memory firewall/zero-trust)

Оценки рва 0–100 — (субъективная оценка автора по публичным данным, декабрь 2026). Если сайт компании не был проверен напрямую, в колонке «Ссылка» — проверенный источник о компании.

#

	

Компания / проект

	

Ссылка

	

Чем занимается

	

Стадия / финансирование

	

Ров 0–100 (оценка автора)




1

	

Open Memory Protocol (OMPI) — AI Disclosures Project + Mozilla + IBM

	

GitHub

	

Открытый протокол портативной/общей памяти агентов; 35+ orgs; runtime v0.1 смержен 07.12.2026

	

инициатива, сент 2026

	

70 — first mover ровно в нашей нише; риск: большие организации двигаются медленно




2

	

W3C AI Agent Memory Interoperability CG

	

W3C

	

Протокол memory: зашифрованные cells, ML-DSA-65, crypto-erasure по GDPR Art. 17, crosswalks к EU AI Act/ISO 42001

	

charter v1.1 принят 23.11.2026

	

75 — регуляторный «gold standard» scope совпадает с нашей firewall-идеей




3

	

Engram spec (PLUR)

	

SSRN, PLUR

	

Apache-2.0 формат «engram» (YAML, provenance, confidence), 7-endpoint API, Ed25519; ref impls OpenClaw + Hermes

	

proposal, июнь 2026

	

55 — single-vendor push, но 2 независимые реализации уже есть




4

	

MacPaw «Memory Belongs to the User»

	

MacPaw Research

	

Open standard proposal кросс-вендорной памяти

	

preprint, июль 2026

	

45 — сильный бренд, только бумага




5

	

Portable Agent Memory (arXiv 2605.11032)

	

arXiv

	

Протокол provenance-verified transfer памяти между агентами; TCS 0.83–0.92 в пилоте

	

research, 2026

	

40 — research




6

	

Memory Grain / OMS

	

Runany

	

Открытый spec (OMS/CAL/SML), криптографическая целостность

	

indie, 2026

	

35




7

	

OpenRouter

	

New Market Pitch

	

LLM-neutral routing/агрегатор моделей

	

$113M Series B, май 2026

	

65 — нейтральность + реальная выручка; но commoditization risk




8

	

LiteLLM

	

LangChain ecosystem refs

	

OSS gateway ко всем LLM

	

OSS, YC

	

55




9

	

Portkey

	

Glama MCP

	

AI gateway/cache/fallbacks

	

Series A+

	

50




10

	

LMArena / Chatbot Arena

	

The Deep Feed

	

Нейтральный лидерборд моделей

	

$100M + $150M при $1.7B

	

80 — de facto стандарт; но gaming documented




11

	

Braintrust

	

Braintrust

	

Evals/observability

	

$80M при $800M

	

75




12

	

Patronus AI

	

The Deep Feed

	

Evals + симуляции для агентов

	

$50M Series B, 25.06.2026

	

70




13

	

Bench'd

	

Bench'd

	

Подписанные, воспроизводимые результаты бенчмарков

	

pre-seed

	

60 — ниша «verifiable results» свободна




14

	

AIR Security

	

TechSignal

	

Pre-runtime «AI agent firewall»

	

$50M seed (апр–сен 2026; Sequoia $10M + Greenoaks $40M)

	

70




15

	

Cymphony

	

TechSignal

	

Agent identity & access management, zero-trust для агентов

	

$25M Series A

	

65




16

	

HiddenLayer

	

TechSignal

	

Model/AI supply-chain protection

	

$100M Series B, 02.09.2026

	

65




17

	

Rein Security

	

Security Arsenal

	

Runtime protection агентов

	

$25M

	

60




18

	

Zenity

	

New Market Pitch

	

Agentic AI security platform

	

$125M Series C, авг 2026 (всего ~$185M)

	

70




19

	

Onyx Security

	

New Market Pitch

	

Non-human identity / agent security

	

$113M Series B, июль 2026

	

65




20

	

Oasis Security

	

New Market Pitch

	

NHI security

	

$160M; куплена Cyera, июль 2026

	

55 — proof of exit




21

	

Vouched → KYA-OS (ex MCP-I)

	

IDEN

	

Верифицируемые credentials агентов (DID + VC), donated в DIF, март 2026

	

стандартная инициатива

	

60




22

	

A2A (Linux Foundation)

	

IDSync, Wikipedia

	

Протокол agent-to-agent, signed Agent Cards

	

стандарт, 150+ orgs

	

70 (как стандарт, не как бизнес)




23

	

Mem0

	

mem0.ai

	

Memory layer (см. §4.2)

	

$24M Series A, окт 2025

	

60 — distribution сильный, revenue/benchmark-доверие слабые




24

	

Zep

	

Tom Rochette

	

Temporal graph memory + compliance

	

~$7.4M (undisclosed), ARR single-digit $M

	

65




25

	

Letta

	

Felicis

	

Stateful agents runtime

	

$10M seed + $30M Series A (апр 2026)

	

60




26

	

Cognee

	

Cognee blog

	

KG memory

	

€7.5M seed, фев 2026

	

55




27

	

Supermemory

	

supermemory.ai

	

Context engine + local-first self-host

	

$2.6–3M seed, окт 2025

	

55 — local-first пересекается с нашей thesis




28

	

Graphon Labs

	

Unite.AI

	

Persistent memory (graphons)

	

$43.3M всего, ноя 2026

	

50




29

	

LangMem (LangChain)

	

LangChain blog

	

Memory в LangGraph; LangChain $125M при $1.25B (окт 2025), $300M при $3B (13.11.2026)

	

Series C

	

55 — экосистемный ров

Сконсолидировавшиеся guardrail-игроки (урок: input-guardrails стали фичей, memory-layer security — ещё нет): Lakera→Check Point, Prompt Security→SentinelOne, CalypsoAI→F5, Protect AI→Palo Alto Networks, Promptfoo→OpenAI; $2B+ M&A в 2025–2026; всего в agent security $6.6B от 48 вендоров (1kx, Security Boulevard, Softwarestrategies). Вenterprise buyerland уже выделяют отдельную бюджетную линию «agent runtime security» на 2027 (TechSignal); BAG Ventures (ex-Google VP Bonita Stewart) прямо говорит о «zero-trust architecture для agentic systems» как о «massive gap» (TechCrunch).

4.4. Сильнейшие рвы для маленькой команды без денег на compute + «первые 30 дней» + уроки из истории

Ранжирование рвов по доступности малой команде (оценка автора на фактах выше):

Open-source + community как дистрибуция (cheap, compounding): HF, Supabase, LangChain, Chroma — все выросли из одного OSS-артефакта.

Стандарт/протокол под нейтральным steward’ством (MCP→AAIF; OMP/W3C CG сейчас): вы не изобретаете стандарт в одиночку, а становитесь его ранним steward/contributor — defensibility без маркетинга.

Комплаенс/доверие (EU AI Act с 02.08.2026, GDPR Art. 17/20 для памяти, ISO 42001, SOC 2): это дорого для лаб (liability), дёшево для стартапа как wedge, и критерий закупок уже включился.

Публичный реестр тестов / нейтральный бенчмарк с подписанными результатами: кризис доверия к вендорским цифрам задокументирован (Maximem, The Deep Feed) — ниша свободна.

Memory firewall / zero-trust для памяти агентов: атаки memory poisoning не покрываются существующими guardrails (arXiv 2606.04329), рынок только разогревается ($435M за полгода 2026) (TechSignal).

Встроенность в workflow через MCP/IDE (memory MCP server в Claude Code/Cursor/ChatGPT — 20+ серверов уже на Glama, низкий порог входа) (Glama).

Local-first + portability данных пользователя (Supermemory local pattern; GDPR portability; March 2026 импорт/экспорт у всех трёх лаб — portability становится нормой, но «владение копией» — всё ещё наш козырь) (Supermemory docs, ReGild, Activant). Zapier 2026 survey (542 executives): 81% обеспокоены vendor lock-in, лишь 6% могут сменить вендора без disruption (Stan Tyan). Activant: BYODB memory layer «переносит» главный switching cost из приложения в инфраструктуру клиента (Activant).

Скорость — только как стартовый ров, не как стратегия (YC Lightcone quote) (Tech Team Strategy).

Истории-ориентиры (факты):

Hugging Face: 2016 — чат-бот для подростков; 2018 — pivot на open-source Transformers после BERT; «GitHub of AI»; ~$150M ARR (авг 2026); Nvidia договорилась о покупке за $12.93B (03.09.2026, закрытие ожидается H1 2027) (Founder Nation, WeAreFounders, Value Add VC).

Cursor/Anysphere: 2022 — четыре основателя из MIT; март 2023 — первый Cursor (VS Code fork); $11M seed (a16z + OpenAI Startup Fund); $100M ARR за 20 месяцев; $1B ARR + $2.3B Series D при $29.3B (13.11.2025); $2B ARR (02.03.2026); продана SpaceX за $60B (14.08.2026) (DigiPalms, FirstMRR, Digital Applied, SoftwareSeni, a16z).

LangChain: октябрь 2022 — side project Harrison Chase, ~800 строк Python, выложен на HN через 6 недель после ChatGPT; через 6 месяцев — Benchmark + Sequoia; $125M Series B при $1.25B (20.10.2025, IVP), $300M Series C при $3B (13.11.2026, CapitalG), 7 000+ orgs на LangSmith; ARR оценочно $12–16M в середине 2025 (Three years of LangChain, Vela, Series B blog, i10X).

Supabase: май 2020 — «Launch HN: open source Firebase alternative» (2-е место за всю историю HN), трафик лёг на DigitalOcean и заставил экстренно迁移 на AWS; Launch Week (5 фич за 5 дней, 3 раза в год) — рост баз 47% в месяц 18 месяцев подряд; $200M Series D (апр 2025), $100M при $5B (окт 2025), $500M при $10.5B (июнь 2026, GIC); ARR ~$70M (сен 2025) → ~$101M (конец 2025) → ~$170M (май 2026, оценка Sacra); 10M devs, 250k+ paying; 60–70% новых баз создают ИИ-агенты (Claude Code, Codex) (GrowthHunt, W2D1, OriginNotes, Felicis, Sacra, RevenueMemo).

Chroma: 14.02.2023 — «Valentine’s Day» запуск open-source vector DB; $18M seed через 7 недель (апр 2023); сейчас под давлением pgvector/pgvectorscale (Vela, Wikipedia, HN, Datarekha).

Weights & Biases: 2017 — начинали в каратэ-студии в SF; 1B training runs milestone; куплена CoreWeave за ~$1.7B (закрыто 05.05.2025), с 30.09.2026 — часть CoreWeave Forge; контр-пример: Neptune.ai закрыла SaaS в марте 2026 (CoreWeave, PitchBook, W&B blog).

«Первые 30 дней» (рекомендация на основе паттернов выше; смесь фактов-историй и нашей интерпретации): (1) выбрать один painful workflow одной конкретной роли (не «память для всех»); (2) 10–20 интервью с пользователями до кода — «recruit users manually» (PG/YC) (ScrumLaunch, RizeVault YC guide); (3) неделя 1: публичный OSS-артефакт (схема памяти v0 + reference-импортёр) на GitHub + один пост на HN — паттерн LangChain/Chroma/Supabase; (4) неделя 2: вступить contributor’ом в OMP и/или W3C AI Agent Memory Interop CG и опубликовать crosswalk нашей схемы к их spec — вместо собственного «стандарта»; (5) неделя 2–3: публичный реестр тестов надёжности памяти (open harness, подписанные прогоны — паттерн Bench’d) с первыми 3 adversarial-кейсами memory poisoning (arXiv 2606.04329); (6) неделя 3: MCP memory server (это канал дистрибуции в Claude Code/Cursor/ChatGPT) + local-first режим (Supermemory local pattern); (7) неделя 4: memory firewall v0 (политики доступа агента к памяти: кто пишет/читает/удаляет; crypto-erasure по GDPR Art. 17 — как в W3C charter) + SOC 2 Type II roadmap и EU AI Act self-assessment как enterprise-wedge; (8) постоянно: один собственный канал (HN/GitHub/Launch-Week cadence) и метрика retention первых когорт (top-decile solo founders держат ~30% first-month customers vs 8% у середины — Stripe 2026, через Startupa). Избегать: compute-тяжёлых фич, «своего протокола вместо стандарта», платного маркетинга до PMF.

5. Source Notes (источники)

Источник

	

Надёжность

	

Последнее обновление




TechCrunch — The AI graveyard (running list)

	

5/5

	

2026-11-14




York IE — The New Moats: Five Advantages AI Can’t Compress

	

4/5

	

2026-09-09




Value Add VC — Why 80% of wrappers die

	

3/5

	

-




KilledByAI — graveyard и funding

	

3/5

	

-




IdeaProof — 363+ failed AI startups

	

3/5

	

-




Venture Curator — which startups die after a model release

	

3/5

	

2026-09-22




Maketocreate — AI SaaS moat drying up (Jasper, AI Overviews)

	

3/5

	

-




Grey Journal — What is a wrapper startup

	

3/5

	

-




Zack Liscio — Bitter lesson of moats (81% stat)

	

3/5

	

-




VentureBeat — retrieval rebuild Q1 2026

	

4/5

	

2026-04-29




Linux Foundation — AAIF formation (MCP donation)

	

5/5

	

2025-12-09




Wikipedia — Model Context Protocol

	

4/5

	

2026-11-23




Medium — MCP at 97 million downloads

	

3/5

	

2026-04




Wikipedia — Agent2Agent

	

4/5

	

-




IDSync — State of AI Agent Identity 2026

	

3/5

	

-




European Commission — AI Act

	

5/5

	

-




EU-Startups — 10 European compliance startups (enforcement from 2 Aug 2026)

	

4/5

	

2026-08




Lexic — EU AI Act compliance for AI agents

	

3/5

	

-




Compliance AI Scout — 111 trust centers analyzed (ISO 42001 as RFP checkbox)

	

3/5

	

-




Tech-Insider — Vanta vs Drata vs Secureframe 2026 (Vanta $100M ARR Feb 2025)

	

3/5

	

2026




TheStreet — SecurityPal 2M questionnaires dataset moat

	

3/5

	

-




Stanford Law — Defensible Moats for Vertical AI

	

4/5

	

2026-06




Value Add VC — Harvey $300M ARR / $11B

	

3/5

	

2026-05




Sourcery — Harvey $300M ARR, 2/3 AmLaw 100

	

4/5

	

2026




BuildMVPFast — Vertical AI eating horizontal SaaS

	

3/5

	

2026




SaaS Mag — Harvey $300M ARR, Sierra $150M, Abridge $5.3B

	

3/5

	

2026




Grey Journal — vertical AI unicorns (Abridge 1.5M encounters, EvenUp 10k cases/week)

	

3/5

	

2026




Digital Applied — Cursor $2B ARR (Bloomberg via TechCrunch, 2 Mar 2026)

	

4/5

	

2026-03-02




Awesome Agents — Cursor $2B ARR at what cost

	

3/5

	

2026-03-03




Baeseokjae — Cursor $2B ARR analysis (enterprise 45%→60%)

	

3/5

	

2026




a16z — Cursor + SpaceXAI: fastest iterating team wins ($60B, 14.08.2026)

	

5/5

	

2026-08-14




Value Add VC — Cursor $60B SpaceX acquisition timeline

	

3/5

	

2026




Postbeam — Windsurf $12M→$100M ARR, $2.4B Google / Cognition split

	

3/5

	

-




AI Founder Atlas — Windsurf $82M ARR sale details

	

3/5

	

-




PromptQuorum — Windsurf = Devin Desktop 2026

	

3/5

	

2026




Tech Team Strategy — YC Lightcone 7 moats (speed quote)

	

3/5

	

-




Forbes — only moats left are data and distribution

	

4/5

	

2026-08-07 (страница не открылась напрямую; по сниппету)




Lognorm — distribution is the new moat (Lovable $100M ARR/8mo, 900M+ WAU OpenAI)

	

3/5

	

2026




Rework — distribution as the real moat (Meta AI ~1B MAU)

	

3/5

	

-




Sacra — Supabase $170M ARR May 2026 (оценка), $10.5B, Bolt/Lovable white-label

	

4/5

	

2026




RevenueMemo — Supabase funding rounds ($500M June 2026 at $10.5B)

	

4/5

	

2026




W2D1 — Supabase Launch Week, 47% MoM growth

	

3/5

	

-




GrowthHunt — Supabase Launch HN May 2020

	

3/5

	

-




Felicis — Supabase tagline story

	

3/5

	

-




Mnemoverse — AI Agent Memory: The 2026 Landscape

	

3/5

	

2026-06-10




Mnemoverse — AI memory market 2025 update

	

3/5

	

2025




Value Add VC — Mem0/Letta/Zep compared (186M API calls Q3 2025, $24.5M)

	

3/5

	

2026-07-22




AIBase — The AI Memory Race (Zep ARR single-digit $M; platform memory timeline; no disclosed revenue)

	

3/5

	

2026 (прямое открытиеタイм-аут; по сниппету)




Ry Walker — Mem0 profile ($24M Oct 2025, 58.4k stars, benchmarks)

	

3/5

	

2026-06




SparkCo — Mem0 Series A details (Basis Set, Peak XV, GitHub Fund, YC)

	

3/5

	

-




Cloudspress — Mem0 $24M announcement

	

3/5

	

2025-10




AgenticWire — Mem0 exclusive memory for AWS Agent SDK claim

	

3/5

	

2026




Tom Rochette — Zep verified profile (Graphiti 30.8k stars, SOC 2/HIPAA, Community Edition discontinued Apr 2025, no announced funding)

	

4/5

	

2026-09-13




Systemaic — Zep teardown (Graphiti 20k stars Nov 2025)

	

3/5

	

2026




Felicis — Letta $10M seed Sep 2024 at $70M post

	

4/5

	

2024-09




Cloudspress — Letta from stealth

	

3/5

	

2024




Axisterian — Letta $30M Series A

	

3/5

	

2026-04-23




Cognee — €7.5M seed blog (70+ companies, Bayer, 1M runs)

	

4/5

	

2026-02




TrendingTopics — Cognee €7.5M

	

3/5

	

2026-02-19




StartupWired — Supermemory $3M seed, Dhravya Shah

	

3/5

	

2026-09-29




Ry Walker — Supermemory (26.8k stars, angels Jeff Dean/Dane Knecht)

	

3/5

	

2026




Supermemory docs — self-hosting local (free ≤10k docs, offline, v3/v4 shutdown 31.12.2026)

	

5/5

	

-




Unite.AI — Graphon Labs $35M Series A (10.11.2026, RRE; total $43.3M)

	

4/5

	

2026-11-10




Dealroom — Graphon $35M note

	

4/5

	

2026-11




Dealroom — Memories.ai $8M seed extension

	

4/5

	

2026




Startup Intros — Hyperspell (YC F25)

	

3/5

	

2026




Mem0 — AI memory benchmarks 2026 (LoCoMo 92.5%, LongMemEval 94.4%, BEAM)

	

3/5 (vendor)

	

2026-09-22




Maximem — state of AI memory 2026: claimed vs observed (reproduction gaps, Synap 95.6%)

	

3/5 (vendor, but audit-style)

	

2026-05-27, update 2026-10-28




Open Source AI Review — published benchmark coverage by vendor

	

3/5

	

2026-08




Agent Systems — benchmark non-comparability (Mem0 repro ~20% case)

	

3/5

	

2026




The Deep Feed — agent eval startups: up to 100% relative error, 27 private variants

	

3/5

	

2026-06-25




Bench'd — signed verifiable benchmark results

	

3/5

	

2026




Tech-Insider — ChatGPT vs Claude vs Gemini memory 2026 timeline

	

3/5

	

2026




MemoryLake — AI memory compared 2026 (Dreaming 04.06.2026)

	

3/5

	

2026




ReGild — March 2026 memory import/export wave

	

3/5

	

2026




Glama — 20+ memory MCP servers (Nov 2026)

	

4/5

	

2026-11




Mnemoverse — 13 memory MCP servers compared (MemPalace retractions, impostor domain)

	

3/5

	

2026




AI Agent Memory OSS — quiet repos: Memobase, Kernel Memory, MemoryOS

	

3/5

	

2026




NSA — MCP security CSI (May 2026)

	

5/5

	

2026-05




CSA Labs — MCP tool poisoning note

	

4/5

	

2026-07




Checkmarx — MCP security incidents 2026 (WhatsApp exfiltration chain)

	

3/5

	

2026




Ransomnews — MCP attack surface 2026 (40+ CVEs, CVE-2025-6514 CVSS 9.6)

	

3/5

	

2026




arXiv 2606.04329 — memory poisoning: existing defenses fail

	

5/5

	

2026 (abs; стр. не открылась, по abstract)




arXiv 2604.02623 — Poison Once, Exploit Forever (web agents)

	

5/5

	

2026




AI Agent Memory — MemHarmBench Nov 2026, memory injection

	

3/5

	

2026-11




K2 — memory poisoning & prompt injection 2026

	

3/5

	

2026




Zylos — agentic AI security defense stack 2026 (Unit 42 memory poisoning)

	

3/5

	

2026-05-16




1kx — Security and trust: bottleneck of agentic AI ($2B+ M&A, 26% of 31k skills vulnerable)

	

4/5

	

2026-06




TechSignal — $435M in 12 agent-security rounds Apr–Sep 2026 (AIR $50M, Cymphony $25M, HiddenLayer $100M)

	

3/5

	

2026-09-17




Security Boulevard — $6.6B in AI agent security funding

	

3/5

	

2026-11




TechCrunch — BAG Ventures: zero-trust for agentic systems is a massive gap

	

5/5

	

2026-09-30




Zentera — zero trust for agentic AI (Gravitee: 47.1% agents monitored; CSA/Aembit: 68% can’t distinguish agent vs human in logs)

	

3/5

	

2026




GitHub — Open Memory Protocol (OMPI, Mozilla+IBM, runtime merged 07.12.2026)

	

5/5

	

2026-12-11




Asimov Addendum — OMPI launch Sep 2026, 35+ companies

	

3/5

	

2026




W3C — AI Agent Memory Interoperability CG (charter v1.1, ML-DSA-65, GDPR Art. 17 crypto-erasure)

	

5/5

	

2026-11-23




SSRN — Engram: open protocol for portable, governed AI memory (ref impls OpenClaw + Hermes)

	

4/5

	

2026-06-08




PLUR — Engram spec Apache-2.0

	

3/5

	

2026




Stan Tyan — portable AI memory or lock-in (3 interchange proposals H1 2026; Zapier survey 81%/6%)

	

3/5

	

2026-07-14




Activant — The last AI switching cost? BYODB memory layer

	

4/5

	

2026




IDEN — MCP-I/KYA-OS donated to DIF, Mar 2026

	

3/5

	

2026




Eco — agent identity verification 2026 (Mastercard Agent Pay, Visa TAP, Google AP2)

	

3/5

	

2026




DEV.to — AI agents market $7.84B 2025 → $52.6B 2030 (MarketsandMarkets)

	

3/5

	

2026-05




New Market Pitch — agentic AI market size ($6.76B→$46B)

	

3/5

	

-




SparkCo — memory TAM $12–18B 2025 → $60–90B 2030 (IDC/Gartner/Forrester)

	

3/5

	

2025-10-15




SyncSoft — vector DB $3.2B 2025 → $8.95B 2030; Gartner 40% apps with agents by 2026

	

3/5

	

2026




Digital Applied — AI video after Sora (downloads −67%, Disney $1B deal collapsed)

	

3/5

	

2026




Morphed — Sora statistics (shutdown 26.04.2026)

	

3/5

	

2026




Cinevva — Sora $1M/day shutdown economics; Kling WAU +4% to 2.6M

	

3/5

	

2026-04-26




Substack — Pika $7.6M revenue on $80M raised; Runway −$155M EBITDA; Kling ~$240M ARR

	

2/5

	

-




LUCI — Rewind AI shutdown, Meta acquired parent

	

3/5

	

2026-10




Jacksonville News24 — graveyard mirror (Yupp Mar 2026, Huxe May 2026, Humane Pin Feb 2025 → HP $116M)

	

3/5

	

2026-11-14




Brainpool — MIT NANDA 2025: 95% of pilots zero ROI on $30–40B spend

	

3/5

	

2026




LangChain — Three years of LangChain (800-line side project, Oct 2022)

	

5/5

	

2025




Vela — LangChain GitHub history (funded 6 months after launch)

	

3/5

	

-




LangChain — Series B $125M at $1.25B (IVP, 20.10.2025)

	

5/5

	

2025-10-20




i10X — LangChain $300M at $3B (CapitalG, 13.11.2026)

	

4/5

	

2026-11-13




Founder Nation — Hugging Face case study (2016 chatbot → 2018 Transformers pivot)

	

3/5

	

-




WeAreFounders — HF: open-sourcing Transformers built a standard

	

3/5

	

-




Value Add VC — HF ~$150M ARR Aug 2026; Nvidia $12.93B deal

	

3/5

	

2026-10-21




CoreWeave — W&B acquisition completed (05.05.2025)

	

5/5

	

2025-05-05




PitchBook — CoreWeave–W&B ~$1.7B

	

4/5

	

2025-03




W&B (CoreWeave) — one billion runs milestone

	

4/5

	

-




Vela — Chroma GitHub history (14.02.2023 launch, $18M seed in 7 weeks)

	

3/5

	

-




Wikipedia — ChromaDB

	

4/5

	

-




HN — Show HN: Chroma Cloud

	

4/5

	

2025




Datarekha — vector DB shakeout 2026 (pgvector ate the low end)

	

3/5

	

2026




The AI Engineer — Pinecone moat erosion (pgvectorscale 471 QPS @99% recall, 50M vectors)

	

3/5

	

-




ScrumLaunch — first customers (PG «recruit users manually», Stripe example)

	

3/5

	

2026




Startupa — micro-SaaS 2026 (Stripe: top-decile 30% vs 8% retention)

	

3/5

	

2026




Moatt — how to build a moat 2026 (distribution fastest compounding)

	

2/5

	

2026




Rare Founders — TechCrunch 2026 investor survey: distribution is the last sustainable moat

	

3/5

	

2026




Startups.com — AI Moat lexicon (five real moats)

	

3/5

	

-




Astraea — AI agent memory and the right to delete (GDPR Art. 17 gap)

	

4/5

	

2026-11-01




Cognee — GDPR-compliant AI memory platforms 2026

	

3/5

	

2026

Конфликты и оговорки (после таблицы): (1) Многие «цифры» выручки — оценки третьих лиц (Sacra и др.), а не заявления компаний; memory-стартапы выручку вообще не раскрывают. (2) Бенчмарк-цифры вендоров (Mem0/Zep/Letta/Supermemory/Maximem) несопоставимы по методологиям и частично невоспроизводимы — см. §4.2. (3) Forbes, AIBase, arXiv abs, EU-Startups, MacPaw не открылись напрямую; утверждения из них взяты на уровне поисковых сниппетов и помечены сниженной надёжностью. (4) В пространстве «open memory protocol» замечены одноимённые initiatives (официальный OMPI в The-AI-Disclosures-Project vs openmemoryprotocol.com от SMJAI) и impostor-домены вокруг MemPalace — осторожно с брендом «OMP». (5) Рыночные TAM-оценки (IDC/Gartner/MarketsandMarkets) различаются в разы — воспринимать как порядок величины.

6. Открытые вопросы

Сойдутся ли OMP, W3C CG и Engram в один стандарт до конца 2027, или рынок фрагментируется (как минимум 3 proposal уже в H1 2026)? Кто будет steward’ом — и можно ли нам занять эту позицию?

Не «шерлокнут» ли memory firewall сами лабы (у Anthropic уже есть memory-store primitive для Managed Agents, апр 2026; AWS Bedrock Guardrails; Microsoft Power Apps MCP + human approval, апр 2026)? Что останется нашим: именно память как attack surface (arXiv 2606.04329), а не input.

Импорт/экспорт памяти у всех трёх лаб (март 2026) снижает lock-in и может commoditизировать «portability layer» — успеем ли мы закрепить «user-owned local store» раньше, чем это станет фичей платформ?

Monetization memory-рынка неясна: кто первый покажет $10M+ ARR именно на памяти (а не на observability/security вокруг неё)? Возможно, ров вообще в adjacent layers.

Enforcement EU AI Act (с 02.08.2026) только начался; насколько быстро он станет обязательным критерием закупок вне EU (US/APAC)? NIST AI RMF и ISO 42001 — конкурентные рамки.

Benchmark steward — бизнес или общественное благо? LMArena/Braintrust зарабатывают на eval-платформах, но доверие к лидербордам падает; модель «signed verifiable results» (Bench’d) ещё не доказана деньгами.

7. Рекомендации / следующие шаги для Palo Alto AI Research Lab

Занять позицию steward’а в существующем стандарте, а не изобретать свой: contributor в OMP + W3C AI Agent Memory Interop CG; опубликовать crosswalk «наша схема ↔ OMP/W3C» в первую очередь. (Факт: W3C charter уже включает crypto-erasure по GDPR Art. 17 и ML-DSA-65 — это ровно наш «memory firewall + user control» на уровне стандарта.) (W3C, GitHub OMP)

Сделать «публичный реестр тестов надёжности памяти» визитной карточкой до запуска продукта: open harness + подписанные прогоны + adversarial memory-poisoning кейсы (по taxonomie arXiv 2606.04329 и MemHarmBench). Это одновременно и ров, и marketing. (Bench’d, arXiv, Maximem audit)

Memory firewall v0 как продукт, а не фича: политики «кто может писать/читать/удалять память агента», crypto-erasure (DEK destruction), аудит-лог; цель — enterprise procurement 2027, где уже выделяют бюджет на agent runtime security. (TechSignal, TechCrunch BAG)

LLM-нейтральность как default-архитектура: оркестратор сменных «кирпичей» + MCP server (канал в Claude Code/Cursor/ChatGPT) + local-first store (Supermemory local pattern) + экспорт в OMP-формат. (Glama MCP memory, Supermemory docs)

Комплаенс как wedge: GDPR Art. 17/20 для памяти (erasure, который «докапывается» до векторов/графов), EU AI Act readiness, SOC 2 Type II roadmap, ISO 42001 — продавать не «память», а «доказуемо управляемую память». (EC AI Act, Astraea GDPR, Tom Rochette Zep SOC2/HIPAA)

Дистрибуция по чужим урокам: один OSS-артефакт в неделю 1 + HN/GitHub + Launch-Week cadence; метрика — retention первой когорты (цель: top-decile ~30% month-1 retention по Stripe 2026). (ScrumLaunch, Startupa, W2D1 Launch Week)

Не ввязываться в compute-гонку и в «битву хранилищ» с Mem0/Zep/Letta: их рвы (stars, benchmarks) уже заняты; наша дифференциация — governance/portability/security + stewardship, где рынок пуст (таблица §4.3, строки 1–6, 10–22).

8. Приложение: выполненные поисковые запросы и реально открытые URL

Выполненные поисковые запросы (unified_search, корпуса web+news, в скобках — top_k/давность): (1) «AI startup moats 2025 2026 what actually worked data flywheel workflow embed distribution protocol compliance network effects vertical system of record vs OpenAI Anthropic Google shipping same feature»; (2) «AI wrapper startups failed 2025 2026 when OpenAI Anthropic Google launched competing features examples revenue decline shutdown list»; (3) «Mem0 funding valuation revenue 2025 2026 memory layer AI agents Series B ARR customers»; (4) «Zep Graphiti funding 2025 2026 AI agent memory valuation revenue customers»; (5) «Letta MemGPT funding 2025 2026 valuation stateful agents memory»; (6) «Cognee Supermemory LangMem funding 2025 2026 AI memory startup valuation»; (7) «OpenAI ChatGPT memory feature 2025 2026 Claude memory Anthropic Gemini memory Google what shipped and impact on memory startups»; (8) «MCP memory servers 2026 list Model Context Protocol memory tools startups»; (9) «Cursor ARR revenue 2025 2026 moat vs GitHub Copilot Windsurf how survived frontier labs»; (10) «vertical AI system of record startups 2025 2026 Harvey Abridge EvenUp Sierra revenue retention moat legal healthcare»; (11) «LangChain LangSmith funding valuation revenue 2025 2026 moat observability agents what happened after OpenAI Agents SDK»; (12) «Supabase ARR revenue 2025 2026 funding moat vs Firebase AWS Amplify Postgres»; (13) «Hugging Face revenue business model 2025 2026 enterprise inference endpoints moat open models vs labs»; (14) «Chroma vector database funding 2025 2026 moat pgvector Pinecone Weaviate competition»; (15) «Weights and Biases W&B moat 2025 2026 MLOps observability evals vs MLflow LangSmith»; (16) «AI agent memory market size forecast 2026 2030 billion TAM Gartner»; (17) «AI compliance trust moat startups 2025 2026 Vanta Drata SOC2 GDPR AI Act compliance as moat enterprises»; (18) «protocol standard moat AI 2025 2026 MCP Anthropic Model Context Protocol adoption agents standard wars»; (19) «community network moat AI startups 2025 2026 Replit Lovable Bolt v0 Lovable ARR community templates marketplace»; (20) «retrieval RAG vector database moat dead 2026 long context windows 1M tokens models impact startups»; (21) «startup moat without compute capital small team 2026 advice distribution vertical data community first 30 days»; (22) «open memory schema for AI agents LLM neutral interoperable standard startup 2025 2026»; (23) «AI memory benchmark eval reliability tests public leaderboard startup 2026 memory eval benchmark steward»; (24) «memory firewall zero trust AI agents security startup 2025 2026 prompt injection data exfiltration guardrails funding»; (25) «personal AI memory user controlled open source startup 2026 Memobase supermemory privacy local-first»; (26) «agent memory benchmarks LongMemEval LOCOMO 2026 results Mem0 Zep Letta scores accuracy comparison»; (27) «AI startups that survived frontier lab feature launch 2025 2026 examples moat data network regulation»; (28) «Sora launch impact on video AI startups Pika Runway ElevenLabs Suno Kling revenue 2024 2025 what happened shutdown»; (29) «GPT-5 launch 2025 impact on AI agent startups wrapper startups revenue retention what survived what died»; (30) «AI memory companion startups that shut down or pivoted 2026 failed list Rewind Friend Limitless Humane»; (31) «AI agent security guardrails startups 2026 funding list Lakera Promptfoo NeuralTrust Pillar TrojAI Arcee runtime protection»; (32) «prompt injection defense AI agent memory poisoning attacks 2026 startups funding»; (33) «AI observability eval benchmark steward neutral third party LLM eval startup 2026 Arthur Braintrust Patronus Galileo funding»; (34) «open protocol steward foundation nonprofit AI standard governance 2026 Agentic AI Foundation Linux Foundation MCP donated»; (35) «Chroma funding total raised valuation 2026 vector database Series B history»; (36) «Weights Biases CoreWeave acquisition 2025 1.7 billion W&B revenue ARR 2026»; (37) «Pinecone revenue ARR 2026 valuation funding moat serverless vector database»; (38) «Windsurf Codeium Google acquisition 2025 2.4 billion ARR moat what happened after»; (39) «Cognition Devin funding valuation 2026 ARR 48 billion Windsurf acquisition»; (40) «Harvey AI ARR 2026 300 million legal moat proprietary data contracts AmLaw 100 retention»; (41) «YC advice first 30 days startup talk to customers before building 2025 2026 Paul Graham startup school»; (42) «Supabase first customers growth tactics open source developer community 2020 2021 launch Hacker News Show HN strategy»; (43) «Hugging Face growth open source community 2016 2018 transformers library network effects developers»; (44) «LangChain first 30 days 2022 Harrison Chase open source launch GitHub stars growth strategy»; (45) «Chroma first version 2022 2023 launch strategy vector database open source»; (46) «Weights Biases origin 2017 Kaggle competition experiment tracking community growth»; (47) «Cursor Anysphere first product 2022 2023 Copilot alternative launch strategy one day sprints»; (48) «distributed data flywheel AI product examples 2025 2026 each user improves product retention numbers»; (49) «switching costs lock-in moat AI startups 2026 export data portability GDPR as defense»; (50) «open core business model moat 2026 open source AI infrastructure monetization enterprise self-hosted examples Elastic Supabase HashiCorp»; (51) «memory portability export import ChatGPT Claude Gemini March 2026 data portability regulation DMA interoperability AI memory»; (52) «GDPR data portability AI memory user data export right to erasure AI agents 2026»; (53) «Supermemory AI funding October 2026 Series A context engine revenue ARR»; (54) «memU Memories.ai Kinic Hyperspell funding 2026 AI memory startups list»; (55) «Graphon Labs memory startup November 2026 35M Series A ex-NASA persistent memory»; (56) «Open Memory Protocol OMP Mozilla IBM September 2026 launch spec companies participating 35 organizations»; (57) «Engram specification portable governed AI memory engramspec.org 2026»; (58) «MCP memory server security risks 2026 tool poisoning memory exfiltration attacks examples»; (59) «AI agent memory poisoning attacks 2026 research indirect prompt injection memory injection benchmark»; (60) «enterprise buyers memory vendor lock-in concerns 2026 surveys CIO interviews memory portability requirement»; (61) «AI memory startup funding December 2026 January 2026 Series A seed memory agents»; (62) «Mem0 2026 news funding round valuation 2026»; (63) «new AI memory protocol standard 2026 open memory consortium»; (64) «AI agent identity trust registry 2026 startups verifiable credentials agents»; (65) «zero trust architecture AI agents enterprise 2026 startups funding»; (66) «data moat proprietary dataset AI startups 2025 2026 examples legal healthcare finance vertical data»; (67) «embedding workflow deep integration moat SaaS AI 2025 2026 system of record examples Notion Slack Salesforce»; (68) «distribution moat AI startups 2025 2026 app store marketplace partnerships OEM deals examples»; (69) «speed execution moat AI startup 2025 2026 ship weekly vs labs examples»; (70) «regulatory moat AI compliance 2026 EU AI Act compliance startup advantage enterprises procurement».

Реально открытые URL (web_search.open_url): успешно — https://techcrunch.com/2026/11/14/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/ ; https://mnemoverse.com/docs/research/ai-memory-landscape-2026 ; https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol ; https://venturebeat.com/data/the-retrieval-rebuild-why-hybrid-retrieval-intent-tripled-as-enterprise-rag-programs-hit-the-scale-wall ; https://york.ie/blog/new-moats-ai-advantages/ ; https://1kx.capital/writing/agentic-security ; https://www.langchain.com/blog/series-b ; https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation ; https://valueaddvc.com/blog/the-ai-memory-problem-how-startups-are-solving-for-persistent-context ; https://activantcapital.com/research/the-memory-moat ; https://sacra.com/research/supabase-170m-year-growing-221-yoy/ ; https://www.unite.ai/graphon-labs-raises-35m-series-a-to-scale-persistent-ai-memory/ ; https://mem0.ai/blog/ai-memory-benchmarks-in-2026 ; https://www.maximem.ai/blog/state-of-ai-memory-2026-claimed-vs-observed ; https://www.w3.org/community/ai-agent-memory-interop/ ; https://a16z.com/cursor-spacexai-the-fastest-iterating-team-wins/ ; https://techsignal.news/enterprise-ai/enterprise-ai-security-funding-hits-435m-as-agent-deployments-force-new-risk-con ; https://www.venturecurator.com/p/ai-startups-model-release-risk ; https://tomrochette.com/agents/zep/ ; https://www.digitalapplied.com/blog/cursor-ai-2b-revenue-enterprise-coding-market-leader ; https://www.coreweave.com/blog/coreweave-completes-acquisition-of-weights-biases ; https://supermemory.ai/docs/self-hosting/overview ; https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6878038 ; https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai ; https://en.wikipedia.org/wiki/Model_Context_Protocol ; https://www.startups.com/lexicon/ai-moat . Не удалось открыть (работа велась по сниппетам выдачи): https://news.aibase.com/flash/651612032129314659 (тайм-аут), https://arxiv.org/abs/2606.04329 (network error), https://research.macpaw.com/publications/portable-memory (cookie wall), https://www.eu-startups.com/2026/02/german-ai-infrastructure-startup-cognee-lands-e7-5-million-to-scale-enterprise-grade-memory-technology/ (блокировка ботов), https://www.forbes.com/sites/boazsobrado/2026/08/07/the-only-startup-moats-left-in-the-ai-era-are-data-and-distribution/ (блокировка), https://www.readsignal.io/article/ai-memory-wars-persistent-memory-new-moat (cookie wall).

## Links in canvas
https://york.ie/blog/new-moats-ai-advantages/
https://www.zackliscio.com/posts/the-bitter-lesson-of-moats/
https://valueaddvc.com/blog/how-to-build-a-startup-in-a-market-where-ai-will-eventually-do-what-you-do
https://greyjournal.net/hustle/what-is-a-wrapper-startup/
https://valueaddvc.com/blog/how-does-harvey-ai-make-money-per-seat-pricing-enterprise-contracts-and-the-11b-legal-ai-business-model-breakdown
https://www.sourcery.vc/p/breaking-11b-harvey-hits-300m-arr
https://greyjournal.net/hustle/work-tech/vertical-ai-startups-rebuilding-industries-2026/
https://www.digitalapplied.com/blog/cursor-ai-2b-revenue-enterprise-coding-market-leader
https://sacra.com/research/supabase-170m-year-growing-221-yoy/
https://tech-insider.org/chatgpt-vs-claude-vs-gemini-memory-2026/
https://www.regild.ai/ai-memory-comparison-2026
https://news.aibase.com/flash/651612032129314659
https://tomrochette.com/agents/zep/
https://www.maximem.ai/blog/state-of-ai-memory-2026-claimed-vs-observed
https://agentsystems.blog/agent-memory-benchmark
https://www.thedeepfeed.ai/posts/2026-06-25-agent-eval-startups-metric-nobody-trusts/
https://benchd.ai/benchmarks
https://1kx.capital/writing/agentic-security
https://arxiv.org/abs/2606.04329
https://www.k2s.co/insights/ai-agent-memory-poisoning-prompt-injection
https://techsignal.news/enterprise-ai/enterprise-ai-security-funding-hits-435m-as-agent-deployments-force-new-risk-con
https://www.zentera.net/blog/zero-trust-architecture-for-agentic-ai
https://stantyan.com/blog/portable-ai-memory-or-permanent-lock-in/
https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol
https://asimovaddendum.substack.com/p/where-in-the-protocol-world-are
https://www.w3.org/community/ai-agent-memory-interop/
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6878038
https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation
https://en.wikipedia.org/wiki/Model_Context_Protocol
https://www.buildmvpfast.com/blog/vertical-ai-eating-horizontal-saas-2026
https://www.saasmag.com/vertical-ai-agents-eating-horizontal-saas/
https://research.contrary.com/report/the-path-forward-for-legal-ai
https://maketocreate.com/the-ai-saas-moat-is-drying-up-why-most-ai-startups-will-die/
https://law.stanford.edu/wp-content/uploads/2026/06/Defensible-Moats-for-Vertical-AI-Application-Companies-in-a-New-Competitive-Landscape.pdf
https://awesomeagents.ai/news/cursor-2b-arr-fastest-saas/
https://baeseokjae.github.io/posts/cursor-2b-revenue-analysis-2026/
https://a16z.com/cursor-spacexai-the-fastest-iterating-team-wins/
https://www.postbeam.ai/blog/how-windsurf-grows
https://ai-founder-atlas.pages.dev/cases/windsurf/
https://www.promptquorum.com/power-local-llm/windsurf-review
https://www.readsignal.io/article/enterprise-ai-protocol-war-mcp-counter-coalition-2026
https://venturebeat.com/data/the-retrieval-rebuild-why-hybrid-retrieval-intent-tripled-as-enterprise-rag-programs-hit-the-scale-wall
https://datarekha.com/blog/vector-db-shakeout-2026
https://theaiengineer.substack.com/p/what-does-pinecone-actually-do
https://startups.rarefounders.com/p/the-only-moat-ai-can-t-copy
https://www.forbes.com/sites/boazsobrado/2026/08/07/the-only-startup-moats-left-in-the-ai-era-are-data-and-distribution/
https://lognorm.com/blog/distribution-is-the-new-moat
https://onepc.org/en/track/vibe-coding-nl-app-builders
https://resources.rework.com/libraries/ai-startup-growth/ai-distribution-moat
https://kingy.ai/news/distribution-channels-for-generative-ai-apps-from-apis-to-influencers/
https://medium.com/@AdithyaGiridharan/mcp-at-97-million-anthropics-protocol-bet-has-already-won-the-standard-for-agentic-ai-8601151b3f46
https://www.idsync.com/reports/state-of-ai-agent-identity-2026
https://en.wikipedia.org/wiki/Agent2Agent
https://www.plur.ai/blog/open-standard-ai-agent-memory/
https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai
https://www.eu-startups.com/2026/08/10-european-compliance-startups-to-watch-as-ai-act-enforcement-kicks-in/
https://lexic.ai/the-signal/eu-ai-act-compliance-ai-agents-2026
https://www.tech-insider.org/why-european-tech-startups-are-outpacing-silicon-valley-in-ai-regulation-compliance/
https://www.complianceaiscout.com/resources/we-analyzed-111-startup-trust-centers
https://astraea.law/insights/ai-agent-memory-tool-privacy-compliance
https://www.cognee.ai/gdpr-compliant-ai-memory-platform
https://tech-insider.org/vanta-vs-drata-vs-secureframe-2026/
https://www.thestreet.com/crypto/newsroom/ai-startups-are-taking-clients-the-big-four-didnt-see-coming
https://www.taskade.com/blog/replit-ai-history
https://fourweekmba.com/hugging-faces-4-5b-business-model-the-github-of-ai-monetizing-the-ml-infrastructure-layer/
https://valueaddvc.com/blog/how-does-hugging-face-make-money-hub-hosting-enterprise-and-the-4-5b-valuation-breakdown
https://tech-team-strategy.com/blog/yc-lightcone-seven-powers-moats-ai-startups
https://valueaddvc.com/blog/cursor-ai-valuation-how-a-code-editor-became-a-9b-company
https://techcrunch.com/2026/11/14/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/
https://killedbyai.net/
https://killedbyai.net/funding/
https://ideaproof.io/failures/ai-startups
https://www.venturecurator.com/p/ai-startups-model-release-risk
https://www.digitalapplied.com/blog/ai-video-market-after-sora-runway-kling-veo-2026
https://morphed.app/stats/sora-statistics
https://app.cinevva.com/news/2026-04-26-sora-shutdown
https://aedelon777.substack.com/p/i-did-the-math-on-sora-ai-video-is
https://jacksonvillenews24.com/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it
https://luci.memories.ai/blog/rewind-ai-shut-down-on-device-replacement
https://brainpool.ai/blog/the-next-chat-wrapper-why-agent-ai-startups-are-destined-for-the-same-graveyard
https://dev.to/vektor_memory_43f51a32376/the-state-of-ai-agent-memory-in-2026-what-the-research-actually-shows-3aja
https://newmarketpitch.com/blogs/news/agentic-ai-market-size
https://sparkco.ai/blog/ai-agent-memory-tools-gpt-51
https://www.syncsoft.ai/en/blog/ai-agent-memory-production-stack-2026
https://mem0.ai/
https://rywalker.com/research/mem0
https://sparkco.ai/blog/mem0
https://www.cloudspress.com/mem0-raises-24-million-to-build-a-cross-model-memory-layer-for-ai-apps/
https://www.agenticwire.news/article/mem0-zep-letta-agent-memory
https://mem0.ai/blog/ai-memory-benchmarks-in-2026
https://valueaddvc.com/blog/the-ai-memory-problem-how-startups-are-solving-for-persistent-context
https://www.systemaic.com/teardowns/zep-ai
https://www.felicis.com/blog/letta
https://www.cloudspress.com/letta-the-berkeley-ai-startup-behind-memgpt-emerged-from-stealth-with-10-million/
https://ai.axisterian.com/news/letta-memgpt-agent-memory-platform
https://www.cognee.ai/blog/cognee-news/cognee-raises-seven-million-five-hundred-thousand-dollars-seed
https://www.trendingtopics.eu/cognee-berlin-startup-raises-7-5-million-builds-long-term-memory-for-ai-agents/
https://startupwired.com/2026/09/29/dhravya-shahs-supermemory-raises-3m-to-build-ai-memory/
https://rywalker.com/research/supermemory
https://supermemory.ai/docs/self-hosting/overview
https://www.unite.ai/graphon-labs-raises-35m-series-a-to-scale-persistent-ai-memory/
https://app.dealroom.co/news/note/graphon-labs-raises-35m-to-give-ai-agents-lasting-memory
https://dealroom.co/news/135651-memories-ai-raises-8m-seed-extension-for-visual-memory-ai/
https://www.trysignalbase.com/news/funding/memoriesai-raises-16
https://startupintros.com/orgs/hyperspell
https://mnemoverse.com/docs/research/market-landscape
https://www.maximem.ai/evals
https://www.memorylake.ai/en/blogs/ai-memory-compared-2026
https://remyndai.com/blog/ai-memory-chatgpt-claude-gemini-compared/
https://glama.ai/mcp/best/memory
https://mnemoverse.com/docs/library/memory-mcp-servers-compared
https://membase.com/blog/best-mcp-memory-servers
https://coworker.ai/blog/best-mcp-memory-servers
https://media.defense.gov/2026/Jun/02/2003943289/-1/-1/0/CSI_MCP_SECURITY.PDF
https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-tool-poisoning-auto-execution-20260701/
https://checkmarx.com/learn/mcp-security-risks-real-world-incidents-and-security-controls-2026/
https://ransomnews.com/mcp-security-attack-surface-2026/
https://arxiv.org/html/2604.02623v2
https://aiagentmemory.org/articles/ai-memory-injection/
https://zylos.ai/research/2026-05-16-agentic-ai-security-prompt-injection-defense-stack/
https://mnemoverse.com/docs/research/evaluation/ai-memory-benchmarks-field-guide
https://www.aterna.ai/bench
https://opensourceaireview.com/blog/which-ai-memory-layer-has-the-best-published-benchmarks-in-2026
https://aiagentmemory.org/articles/open-source-memory-systems-compared/
https://research.macpaw.com/publications/portable-memory
https://arxiv.org/html/2605.11032v1
https://runany.dev/blog/memory-grain-open-memory-specification/
https://newmarketpitch.com/blogs/news/ai-agent-infrastructure-list-deals
https://www.langchain.com/blog/series-b
https://www.braintrust.dev/articles/best-ai-agent-memory-tools-2026
https://securityarsenal.com/blog/rein-security-raises-dollar25m-for-ai-agent-runtime-protection-a-defenders-guide-to-securing-agentic-ai-in-production
https://newmarketpitch.com/blogs/news/ai-safety-funding-analysis
https://newmarketpitch.com/blogs/news/ai-agent-infrastructure-top-startups-fundraising
https://www.idenhq.com/en/blog/ai-agent-identity-management-2026
https://securityboulevard.com/2026/11/where-6-6b-in-ai-agent-security-funding-went/
https://softwarestrategiesblog.com/2026/03/28/agentic-ai-security-startups-funding-mna-rsac-2026/
https://techcrunch.com/2026/09/30/bag-ventures-sets-its-eyes-deeper-into-the-ai-stack/
https://activantcapital.com/research/the-memory-moat
https://www.thefoundernation.com/hugging-face-github-of-ai-strategy-case-study/
https://www.wearefounders.uk/from-open-source-to-billion-dollar-valuation-the-hugging-face-founders/
https://thedigipalms.com/blog/2026/03/18/founder-case-study-cursor/
https://first-mrr.com/study/cursor
https://www.softwareseni.com/how-cursor-reached-a-29-billion-valuation-and-fastest-ever-1-billion-arr-in-24-months/
https://www.langchain.com/blog/three-years-langchain
https://vela.partners/blog/langchain-github-history
https://i10x.ai/news/langchain-300m-funding-capitalg-valuation
https://www.growthhunt.ai/growth-story/supabase
https://w2d1.media/content-machine/supabase/
https://originnotes.substack.com/p/supabase-gtm-playbook
https://felicisnewsletter.substack.com/p/how-supabase-memed-its-way-to-a-10b
https://www.revenuememo.com/p/supabase-funding
https://vela.partners/blog/chroma-github-history
https://en.wikipedia.org/wiki/ChromaDB
https://news.ycombinator.com/item?id <tg-id>
https://www.coreweave.com/blog/coreweave-completes-acquisition-of-weights-biases
https://pitchbook.com/news/articles/coreweave-acquires-ai-developer-platform-weights-biases
https://wf.coreweave.com/blog/celebrating-the-one-billion-runs-milestone-on-weights-biases
https://www.scrumlaunch.com/blog/how-to-find-first-customers-2026
https://rizevault.razorpay.com/y-combinator-prep-faq-bank-2026-guide
https://startupa.ge/blog/micro-saas-ideas-2026
https://mnemoverse.com/docs/research/ai-memory-landscape-2026
https://eco.com/support/en/articles/15192005-agent-identity-verification-how-ai-agents-authenticate-purchases-in-2026
https://moatt.com/blog/how-to-build-a-moat
https://www.startups.com/lexicon/ai-moat
https://www.eu-startups.com/2026/02/german-ai-infrastructure-startup-cognee-lands-e7-5-million-to-scale-enterprise-grade-memory-technology/
https://www.readsignal.io/article/ai-memory-wars-persistent-memory-new-moat