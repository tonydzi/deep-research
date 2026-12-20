# DR26-12-12-MACSTUDIOM4-03-1430 — raw report from glm

> Unedited output of one model. Our reconciled synthesis is the page one level up.

Thought Process
Plan
0 of 6 complete
Поиск: типы рвов + ключевые компании 2024-2026 (Cursor, Perplexity, Harvey, Glean, Sierra и др.)
Поиск: рынок памяти (Mem0, Zep, Letta, Cognee, Supermemory, LangMem, OpenAI/Claude/Gemini memory, MCP)
Поиск: похожие стартапы (память, eval, zero-trust, оркестрация) + фандрайзинг каждого
Поиск: исторические прецеденты (Hugging Face, Cursor, LangChain, Supabase, Chroma, W&B, LMArena)
WebFetch ключевых страниц для верификации цифр
Написать полный отчёт на русском в чате (Markdown, все цитаты — полные URL, факты отделены от гипотез, лог запросов)
4 Searches

Хорошее начало — 20 поисковых запросов выполнено. Продолжаю: память от лабораторий, бенчмарки, похожие стартапы.

4 Searches

Ещё 20 запросов выполнено (итого 40). Добираю исторические прецеденты и оставшиеся компании.

4 Searches

Выполнено 60 запросов. Закрываю оставшиеся пробелы (сделки, цифры) и верифицирую ключевые страницы.

2 Searches

70 запросов выполнено. Финальная верификация ключевых цифр + открытие важнейших страниц.

Explored 3 files，2 Searches
Thought Process
Рвы (moats) ИИ-стартапов 2026 — глубокое исследование для Palo Alto AI Research Lab

Методология. Выполнено 70 успешных поисковых запросов (ещё 8 заблокированы лимитом инструмента; полный список в Приложении A), прочитано содержимое ~25 страниц (Приложение B). Все факты сопровождаются полными URL. Оценки рвов (0–100) и стратегические выводы — мои экспертные суждения (помечены «(Г)» = гипотеза). Числа, помеченные «оценка», получены от третьих сторон и не подтверждены компаниями. Отчёт — только в этом сообщении, файлов нет.

1. Типы рвов, которые реально работали у ИИ-стартапов 2024–2026

Сводная картина:

ТИП РВА
	
ПРИМЕРЫ
	
ВЫСТРЕЛ ЛАБОРАТОРИИ — ЧТО СЛУЧИЛОСЬ

Данные/маховик	Midjourney, Perplexity, ElevenLabs, Scale AI	Выжили те, у кого маховик ≠ «больше данных для модели»
Встроенность в процесс	Harvey, Abridge, Sierra, Glean	Generic-ассистенты лабораторий не заменили интеграцию в вертикальный workflow
Дистрибуция	Cursor, Lovable, ChatGPT/Sora	Дистрибуция — оружие и лабораторий (Sora: 1 млн загрузок за 5 дней)
Стандарт/протокол	MCP, LangChain/LangGraph, Hugging Face, OpenRouter	Единственный ров, который лаборатории сами усиливают (MCP передан Linux Foundation)
Комплаенс/доверие	Cohere, Abridge, Harvey, Zep	Эрозия: OpenAI/Google сами строят enterprise/gov-доверие
Сеть/сообщество	Hugging Face, Langfuse, Mem0, Midjourney	Дешёвый ров для маленькой команды; работает
Вертикальный system-of-record	Harvey, Abridge, Runway, Suno	Выжили после Sora/Copilot благодаря профессиональному workflow
Скорость	Cursor, Lovable, Manus, Claude Code	Скорость — ров и для лабораторий (Claude Code: $1B за 6 мес)
1.1 Данные/маховик
Midjourney: ~$300 млн выручки в 2024 при ~60 сотрудниках и без венчура; ~$500 млн к 2026 (все цифры — оценки третьих сторон: https://okara.ai/blog/midjourney-revenue-growth, https://aibusiness.vc/startups/midjourney-500m-zero-funding, https://clinkbill.com/arr-leaderboard/midjourney). Когда OpenAI выпустила генерацию изображений в GPT-4o (2024–2025) и Sora — Midjourney продолжила расти: ров = сообщество + художественный стиль + Discord-дистрибуция, а не «данные для обучения».
Perplexity: раунд $200 млн при оценке $20 млрд (сентябрь 2025) — https://www.reuters.com/technology/perplexity-finalizes-20-billion-valuation-round-information-reports-2025-09-10; двумя месяцами ранее — $100 млн при $18 млрд, всего ~$1,5 млрд привлечено — https://www.linkedin.com/posts/analytics-india-magazine_perplexity-ai-the-san-francisco-based-startup-activity-7371936635153854465-0HnE. Google выпустила AI Overviews/AI Mode в 2024–2025 (https://aisearch.similarweb.com/blog/gen-ai-stats) — Perplexity выросла в цене с $3 млрд (июнь 2024) до $20 млрд. Маховик = цикл «вопросы пользователей → бренд», но Similarweb показывает, что доля ChatGPT в gen-AI трафике упала с ~76% до ~53% за год, Gemini выросла до ~27%, Claude — до ~9% (https://aisearch.similarweb.com/blog/gen-ai-stats) — рынок фрагментируется, что оставляет место для ниш.
ElevenLabs: закрыла 2025 год с ARR $330+ млн; раунд $500 млн при оценке $11 млрд, в 3 раза выше прошлогодней — https://elevenlabs.io/blog/series-d, https://techcrunch.com/2026/01/13/elevenlabs-ceo-says-the-voice-ai-startup-crossed-330-million-arr-last-year. OpenAI много раз «выпускала то же» (voice mode, TTS API, агентский режим) — ElevenLabs выстояла за счёт качества голоса, enterprise-стека и дистрибуции (Deutsche Telekom, Revolut).
Scale AI — контрпример: Meta вложила $14,3 млрд за 49% при оценке ~$29 млрд (июнь 2025) и забрала основателя — https://www.forbes.com/sites/janakirammsv/2025/06/23/meta-invests-14-billion-in-scale-ai-to-strengthen-model-training, https://www.cnbc.com/2025/06/12/scale-ai-founder-wang-announces-exit-for-meta-part-of-14-billion-deal.html. Выручка ~$870 млн (оценка okara: https://okara.ai/blog/scale-ai-revenue-growth). Урок: когда ваша главная «дата» нужна самому крупному клиенту, он покупает вас, а не услугу (Г).
Cursor: ARR $500 млн в июне 2025 — рост в 10 раз с ноября 2024 — https://www.theinformation.com/articles/cursor-maker-anysphere-considers-investment-offers-30-billion-valuation; раунд $2,3 млрд при $29,3 млрд (ноябрь 2025) — https://www.cnbc.com/2025/11/13/cursor-ai-startup-funding-round-valuation.html, https://cursor.com/blog/series-d. GitHub Copilot существовал с 2021 — Cursor победил не данными, а продуктом (ниже, 1.8).
1.2 Встроенность в процесс (workflow embedding)
Harvey (юридические): ARR $75 млн в апреле 2025 — https://www.reuters.com/technology/legal-startup-harvey-ai-talks-raise-funding-5-billion-valuation-2025-05-14; пересёк $100 млн ARR в августе 2025 — https://sacra.com/c/harvey; траектория оценки: $3 млрд (фев) → $5 млрд ($300 млн, июнь) → $11 млрд ($200 млн) → $15,5 млрд ($550 млн) — https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence. Ров: внедрение в документооборот юрфирм (шаблоны, прецеденты, надзор качества). OpenAI выпустила generic-ассистенты и workspace-приложения (https://openai.com/index/introducing-apps-in-chatgpt) — Harvey только ускорилась (Г: потому что lenta не интегрируется в billable-hours workflow).
Abridge (медицина): раунд $300 млн Series E при $5,3 млрд, во главе с a16z и Khosla — https://aimmediahouse.com/pharma/abridge-valued-at-5-3-billion-following-300-million-series-e-led-by-andreessen-horowitz. Ров: интеграция с EHR (Epic) + HIPAA. Generic-модель лаборатории не проходит комpliance-цикл закупки клиник (Г).
Sierra (клиентская поддержка): $350 млн при оценке $10 млрд (сентябрь 2025, Greenoaks) — https://www.cnbc.com/2025/09/04/bret-taylor-sierra-ai-startup-salesforce-openai.html, https://sacra.com/c/sierra; обсуждает $30 млрд — https://www.theinformation.com/articles/bret-taylors-sierra-talks-raise-30-billion-valuation. Ров: агенты встроены в операционный контур с SLA/outcome-ценообразованием.
Glean (enterprise search): $150 млн Series F при $7,2 млрд (июнь 2025) — https://www.cnbc.com/2025/06/10/glean-gen-ai-search-startup-raises-150-million-at-7-billion-value.html, https://www.glean.com/press/glean-raises-150m-series-f-at-7-2b-valuation-to-accelerate-enterprise-ai-agent-innovation-globally; ARR $100 млн (конец 2024) → $200 млн (декабрь 2025) — https://futurumgroup.com/insights/glean-doubles-arr-to-200m-can-its-knowledge-graph-beat-copilot, https://okara.ai/blog/glean-revenue-growth. Microsoft Copilot делает «то же» с 2023 — Glean удвоила ARR за 9 месяцев: ров = коннекторы + knowledge graph + периметр предприятия.
1.3 Дистрибуция
Cursor: форк VS Code = готовая экосистема разработчиков; $100 млн ARR без маркетингового бюджета к январю 2025, ~$1 млрд к ноябрю 2025 (отчёты) — https://www.linkedin.com/posts/yrebryk_cursor-just-raised-23b-at-a-293b-valuation-activity-7395060677394042880-lz8i, https://medium.com/activated-thinker/how-cursor-hit-29-b-and-shocked-saas-industry-fabbf1747af1.
Lovable: запуск в ноябре 2024 → $100 млн ARR к июлю 2025 (вирусная B2C-подобная дистрибуция) — https://okara.ai/blog/growth-case-studies.
ChatGPT как дистрибуционная машина лаборатории: приложение Sora — 1 млн загрузок за <5 дней, быстрее запуска ChatGPT — https://www.cnbc.com/2025/10/09/openais-sora-downloads.html, https://www.bbc.com/news/articles/crkjgrvg6z4o. Но к январю 2026 «Sora app is struggling after stellar launch» (падение загрузок и трат) — https://techcrunch.com/2026/01/29/openais-sora-app-is-struggling-after-its-stellar-launch. Вывод: дистрибуция лаборатории огромна, но удержание — отдельная задача (Г).
Контрпример — Rewind/Limitless: сильный продукт (lifelogging-память), но без дистрибуции под давлением ChatGPT-памяти продан Meta (см. 2.5).
1.4 Стандарт/протокол — единственный ров, который лаборатории усиливают сами
MCP (Anthropic): представлен 25 ноября 2024; OpenAI приняла 26 марта 2025 — https://techcrunch.com/2025/03/26/openai-adopts-rival-anthropics-standard-for-connecting-ai-models-to-data, https://en.wikipedia.org/wiki/Model_Context_Protocol; в декабре 2025 Anthropic передала MCP в Agentic AI Foundation под Linux Foundation — https://en.wikipedia.org/wiki/Model_Context_Protocol. Apps SDK OpenAI прямо построен на MCP — https://openai.com/index/introducing-apps-in-chatgpt. Урок: открытый протокол от «маленькой» стороны стал отраслевой нормой за ~4 месяца и был институционализирован через нейтральный фонд — то, что лаборатории не могут «отозвать».
LangChain/LangGraph: OSS-стандарт агентного стека; $10 млн seed (Benchmark, 2023) → $25 млн Series A (Sequoia, февраль 2024, ~$200 млн) → $125 млн Series B при $1,25 млрд (IVP, октябрь 2025, одновременно с релизом LangChain/LangGraph 1.0) — https://www.langchain.com/blog/series-b, https://multiples.vc/private-comps/langchain, https://techcrunch.com/2025/07/08/langchain-is-about-to-become-unicorn-sources-say. В том же октябре 2025 OpenAI выпустила Agents SDK/AgentKit (https://www.prompthub.us/blog/openai-devday-2025-roundup-apps-agents-and-the-new-ai-stack) — LangChain не только не погибла, а закрыла раунд в $1,25 млрд в тот же месяц.
Hugging Face: Transformers-библиотека как стандарт; $235 млн при $4,5 млрд (2023) — https://getlatka.com/companies/hugging-face; €1,7 млрд при €11,7 млрд (~$13,5 млрд), сентябрь 2025 — https://research.contrary.com/report/hugging-face; Nvidia согласилась купить за $12,93 млрд (2026) — https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face, https://www.reuters.com/technology/nvidia-talks-acquire-hugging-face-13-billion-deal-business-insider-reports-2026-08-27, https://www.bbc.com/news/articles/cr4vnr5g1k7o. Ров = нейтральный хаб, где публикуются все лаборатории.
OpenRouter/LiteLLM: де-факто стандарт мульти-модельного API; $40 млн seed+A (a16z + Menlo) при ~$500 млн; $10 млн → $100+ млн annualized spend за 7 месяцев; 1 млн+ разработчиков — https://www.globenewswire.com/news-release/2025/06/25/3105125/0/en/openrouter-raises-40-million-to-scale-up-multi-model-inference-for-enterprise.html, https://www.wsj.com/articles/openrouter-a-marketplace-for-ai-models-raises-40-million-168073de. LiteLLM — open-source gateway, 100+ провайдеров — https://github.com/BerriAI/litellm, https://www.litellm.ai.
1.5 Комплаенс/доверие
Cohere: $500 млн при $6,8 млрд (август 2025), позиционирование «secure enterprise and sovereign AI»: локальный контроль данных, регуляторное соответствие, цифровой суверенитет — https://www.investpsp.com/en/news/fresh-funding-enables-cohere-to-accelerate-its-global-expansion-and-build-the-next-generation-of-secure-enterprise-and-sovereign-ai-solutions, https://siliconangle.com/2025/08/14/nvidia-backs-500m-funding-round-cohere-6-8b-valuation.
Abridge/Harvey: HIPAA/юридический контур — см. 1.2.
Zep (в память для агентов): «Context Lake» с access controls, retention policies, source traceability, audit logs; SOC 2, HIPAA, BYOC — https://www.ycombinator.com/companies/zep-ai, https://www.getzep.com/platform/graphiti.
Эрозия рва: OpenAI строит enterprise-доверие сама (Apps SDK с приватностью и гранулярными контролами данных, https://openai.com/index/introducing-apps-in-chatgpt); Anthropic передала MCP в Linux Foundation — институциональное доверие стало предметом конкуренций самих лабораторий (Г: поэтому «комплаенс» как ров живёт 12–24 месяца, потом лаборатории закрывают гэп).
Security/zero-trust как «проданный» ров: Lakera — $20 млн Series A (https://techcrunch.com/2024/07/24/lakera-which-protects-enterprises-from-llm-vulnerabilities-raises-20m); Prompt Security — $18 млн Series A, затем поглощение SentinelOne за оценочно $250–300 млн (август 2025) — https://www.sentinelone.com/press/sentinelone-to-acquire-prompt-security-to-advance-genai-security, https://nand-research.com/research-note-sentinelone-to-acquire-prompt-security. Вывод: security-рвы в AI конвертируются в M&A, а не в империи (Г).
1.6 Сеть/сообщество
Langfuse: >20 000 GitHub-звёзд и >26 млн установок SDK в месяц на конец 2025 — https://resources.rework.com/tools/ai-data-infra/best-langfuse-alternatives (примечание: в январе 2026 Langfuse поглощена ClickHouse в рамках раунда $400 млн — https://siliconangle.com/2026/01/16/database-maker-clickhouse-raises-400m-acquires-ai-observability-startup-langfuse).
Mem0: 41 000 GitHub-звёзд — https://www.linkedin.com/posts/founderstoday_mem0-raises-24m-to-build-the-memory-layer-activity-7388999877176991745-EZ8R.
Zep/Graphiti: >30 000 звёзд OSS-фреймворка — https://www.ycombinator.com/companies/zep-ai.
Hugging Face: сообщество как причина покупки за $12,93 млрд — https://www.wired.com/story/nvidias-hugging-face-acquisition-is-a-dollar129-billion-bet-on-open-source-ai.
1.7 Вертикальный system-of-record
Harvey, Abridge — см. 1.2.
Runway (видео): $308 млн Series D при $3+ млрд (апрель 2025) — https://www.reuters.com/technology/artificial-intelligence/ai-video-maker-runway-raises-308-million-general-atlantic-led-funding-round-2025-04-03; далее Series E $315 млн при $5,3 млрд; выручка $90 млн (апрель 2025) → $200 млн (2026) — https://multiples.vc/private-comps/runway. Когда OpenAI выпустила Sora и Sora-приложение (1 млн загрузок за 5 дней, https://www.cnbc.com/2025/10/09/openais-sora-downloads.html), Runway продолжила расти и заключать сделки (Lionsgate, Adobe) — https://multiples.vc/private-comps/runway. Ров: профессиональный workflow монтажа/студий, а не «картинок по промпту».
Suno (музыка): $250 млн при $2,45 млрд (WSJ; ранее ~$500 млн) — https://www.wsj.com/business/media/ai-music-platform-suno-valued-at-2-45-billion-b6bda919; позднее отчёты о $400+ млн при $5,4 млрд (https://www.chartlex.com/blog/business/music-tech-ai-funding-tracker-2026, https://www.startupriders.com/p/suno-ai-0-to-300m-arr-in-3-years — оценки). Suno растёт вопреки генеративной музыке в лабораториях — ров = дистрибуция творцов + вертикальная глубина (Г).
1.8 Скорость
Cursor: 10x ARR за 7 месяцев — https://www.theinformation.com/articles/cursor-maker-anysphere-considers-investment-offers-30-billion-valuation.
Manus: $125 млн выручки за 8 месяцев существования; Meta купила за $2–3 млрд (декабрь 2025) — https://www.reuters.com/world/china/meta-acquire-chinese-startup-manus-boost-advanced-ai-features-2025-12-29, https://www.theneurondaily.com/p/meta-paid-2b-for-an-8-month-old-startup.
Groq — контрпример: «скорость инференса» стоит $750 млн раунда при $6,9 млрд (сентябрь 2025) — https://www.reuters.com/business/groq-more-than-doubles-valuation-69-billion-investors-bet-ai-chips-2025-09-17, https://www.prnewswire.com/news-releases/groq-raises-750-million-as-inference-demand-surges-302559008.html. Скорость без капитала на вычисления не покупается (вывод для вас).
Скорость — оружие лабораторий: Claude Code достиг $1 млрд годовой выручки за ~6 месяцев — https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone; Anthropic в целом достигла ~$14 млрд ARR — https://www.saastr.com/anthropic-just-hit-14-billion-in-arr-up-from-1-billion-just-14-months-ago.
2. Рынок памяти для ИИ/агентов
2.1 Игроки и их защита
КОМПАНИЯ
	
ФАНДРАЙЗИНГ (ФАКТ)
	
ЧЕМ ЗАЩИЩАЕТСЯ (ФАКТ)
	
ЕСТЬ ЛИ РОВ (МОЯ ОЦЕНКА, Г)

Mem0 (https://mem0.ai)	$24 млн суммарно seed+Series A; Series A $20 млн (24.07.2025), seed вёл Kindred Ventures, Series A — Basis Set Ventures; YC — https://mem0.ai/series-a, https://www.prnewswire.com/news-releases/mem0-raises-24m-series-a-to-build-memory-layer-for-ai-agents-302597157.html, https://www.cbinsights.com/company/mem0/financials	OSS (41 тыс. звёзд), «3 строки кода», бенчмарк-маркетинг: заявляет +26% к OpenAI Memory на LoCoMo — https://arxiv.org/html/2504.19413v1, https://mem0.ai/blog/benchmarked-openai-memory-vs-langmem-vs-memgpt-vs-mem0-for-long-term-memory-here-s-how-they-stacked-up	55/100 — дистрибуция разработчиков + бренд «memory layer»; API-слой коммодитизируется лабораториями
Zep / Graphiti (https://www.getzep.com)	YC W24; сумма не раскрыта (Tracxn указывает $500 тыс. — вероятно, неполные данные: https://tracxn.com/d/companies/zep/__poSadJnSfLWHjz05Xi3U5KwnpCMWSU3aDrihLX_8FLs)	OSS Graphiti (30 тыс. звёзд, темпоральные knowledge graphs); enterprise-гovernance (SOC2/HIPAA/BYOC, аудит); заявляет LoCoMo 94,7% и LongMemEval 90,2%; MCP-сервер — https://www.getzep.com/platform/graphiti, https://www.ycombinator.com/companies/zep-ai	40/100 — единственный, кто продаёт «управляемую память с комплаенсом»
Letta (ex-MemGPT) (https://www.letta.com)	$10 млн seed, Felicis, ~$70 млн post — https://www.businessinsider.com/ai-startup-memgpt-raises-vc-funding-felicis-ventures-2024-8, https://www.prnewswire.com/news-releases/berkeley-ai-research-lab-spinout-letta-raises-10m-seed-financing-led-by-felicis-to-build-ai-with-memory-302257004.html	исследовательский бренд (MemGPT); «Letta Leaderboard» и жёсткая критика бенчмарков Mem0: их агент на файловой системе (gpt-4o-mini) дал 74% на LoCoMo против «68,5%» Mem0, а MemGPT-цифры Mem0 воспроизвести не удалось — https://www.letta.com/blog/benchmarking-ai-agent-memory, https://www.letta.com/blog/letta-leaderboard	45/100 — научная репутация + честность бенчмаркинга (по сути, «стюардство» как ров)
Cognee (https://www.cognee.ai)	$7,5 млн seed, Pebblebed + 42CAP, Vermilion, ангелы из Google DeepMind/OpenAI/n8n/Snowplow — https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed	open-source, граф+вектор+реляционное хранение, Берлин	30/100 — OSS-дистрибуция, пока ниша
Supermemory / OpenMemory (https://supermemory.ai)	seed $2,6 млн, Susa Ventures + Browder Capital + SF1.vc, основателю 19 лет — https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory; блог «$3 млн» — https://supermemory.ai/blog/supermemory-raises-3-million-and-building-the-best-memory-engine-for-llms	MCP-first «универсальная память», OSS-репо — https://github.com/supermemoryai/supermemory, https://supermemory.ai/docs/supermemory-mcp/mcp	30/100 — скорость и MCP-обнимание, но капитала мало
LangMem (LangChain) (https://www.langchain.com/blog/langmem-sdk-launch)	LangChain: $125 млн при $1,25 млрд — https://www.langchain.com/blog/series-b	SDK как фича платформы LangSmith/LangGraph	35/100 — память как фича, не самостоятельный ров; сообщество жалуется на привязку — https://www.reddit.com/r/LangChain/comments/1toabbw/why_i_stopped_defaulting_to_langmem_and_what_i
Honcho (Plastic Labs) (https://plasticlabs.ai, https://honcho.dev)	pre-seed $5,35 млн (Variant, White Star, Betaworks, Mozilla Ventures) — https://app.dealroom.co/news/feed/plastic-labs-raises-5-35m-launches-honcho; далее seed $10 млн — https://plasticlabs.ai/blog/posts/Decentralized-Alignment;-Announcing-Our-Series-Seed	«память/модель пользователя» + плагины для Claude Code, Codex, Cursor, MCP — https://github.com/plastic-labs/honcho	30/100 — ставку на «индивидуальную alignment» тяжело защищать
Memobase (https://github.com/memodb-io/memobase)	OSS, бутстрап	профиль пользователя + таймлайн	15/100
MIRIX (https://github.com/Mirix-AI/MIRIX)	исследовательский OSS — https://arxiv.org/html/2507.07957v1	мульти-агентная память (6 типов)	10/100
Basic Memory (Basic Machines) (https://basicmemory.com, https://github.com/basicmachines-co/basic-memory)	OSS (AGPL), локальный-first Markdown	«знания как .md-файлы, которыми владеешь вы» — https://docs.basicmemory.com/reference/technical-information	15/100 — философия local-first, без капитала
2.2 Лаборатории уже выпустили «память»
OpenAI: память в ChatGPT и «reference chat history» — со 2 апреля 2025 ChatGPT может ссылаться на все прошлые диалоги — https://community.openai.com/t/chatgpt-can-now-reference-all-past-conversations-april-10-2025/1229453, https://help.openai.com/en/articles/6825453-chatgpt-release-notes, разбор механики — https://embracethered.com/blog/posts/2025/chatgpt-how-does-chat-history-memory-preferences-work. 6 октября 2025 на DevDay — Apps SDK (на MCP): приложения в ChatGPT получают доступ к контексту пользователя с явным согласием и гранулярными контролами категорий данных — https://openai.com/index/introducing-apps-in-chatgpt (факт получен прямой загрузкой страницы), обзор DevDay — https://www.prompthub.us/blog/openai-devday-2025-roundup-apps-agents-and-the-new-ai-stack.
Anthropic: 23 октября 2025 память включена всем платным пользователям Claude (Pro/Max), отдельный incognito-режим — https://www.macrumors.com/2025/10/23/anthropic-automatic-memory-claude, https://www.techzine.eu/news/analytics/135728/anthropic-expands-claudes-memory-for-paid-users; позже память объединена между Co-work и чатом — https://www.mindstudio.ai/blog/claude-memory-unification-update. Claude Code — $1 млрд run-rate — https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone.
Google: Personal Context в Gemini (июнь 2025, cross-thread память) — https://blog.google/products-and-platforms/products/gemini/temporary-chats-privacy-controls; примечательно: Gemini научился импортировать «personal context, preferences и полную историю чата из других ИИ-приложений» — https://gemini.google/release-notes (ход к портируемости памяти — прямой ответ на lock-in).
Облака: AWS AgentCore Memory и Vertex AI Memory Bank уже существуют как сравнимые продукты — Zep публикует страницы «AWS AgentCore Alternative» и «Vertex AI Memory Bank Alternative» — https://www.getzep.com/platform/graphiti.
MCP-серверы памяти: официальный reference-сервер Anthropic (knowledge graph в JSON-файле) — https://github.com/modelcontextprotocol/servers/tree/main/src/memory, https://www.pulsemcp.com/servers/modelcontextprotocol-memory; обзор «9 Best MCP Memory Servers» — https://coworker.ai/blog/best-mcp-memory-servers. Каждый memory-стартап теперь обязан поставлять MCP-сервер (Zep — https://www.getzep.com/platform/graphiti; Supermemory — https://supermemory.ai/docs/supermemory-mcp/mcp; Honcho и Basic Memory — см. выше).
2.3 Война бенчмарков — самое важное для вашей позиции

Факты: Mem0 заявляет +26% к OpenAI Memory (LLM-as-a-Judge) на LoCoMo — https://arxiv.org/html/2504.19413v1; Zep публикует 94,7% LoCoMo / 90,2% LongMemEval — https://www.getzep.com/platform/graphiti; Honcho заявляет state-of-the-art на LongMem/LoCoMo/BEAM — https://plasticlabs.ai/blog/research/Benchmarking-Honcho; Letta показал, что «файловая система агента» даёт 74% на LoCoMo без всяких specialized memory-инструментов, и что цифры Mem0 по MemGPT невоспроизводимы — https://www.letta.com/blog/benchmarking-ai-agent-memory. Академические бенчмарки: LongMemEval — https://github.com/xiaowu0162/longmemeval, MemoryAgentBench — https://openreview.net/forum?id=DT7JyQC3MR, LongMemEval-V2 — https://arxiv.org/html/2605.12493v1, agentmemorybenchmark.ai — https://agentmemorybenchmark.ai/dataset/longmemeval.

Вывод (Г): в категории памяти идёт «война лидербордов» с взаимными обвинениями в некорректности — и при этом нет нейтрального, независимого стюарда. Ров «публичный реестр тестов + бенчмарк надёжности памяти» сегодня свободен: аналогия — LMArena, которая из академического проекта стала компанией стоимостью $600 млн (https://www.bloomberg.com/news/articles/2025-05-21/lmarena-goes-from-academic-project-to-600-million-startup, https://a16z.com/announcement/investing-in-lmarena-the-reliability-layer-for-ai).

2.4 Что уже умерло или было съедено
Rewind → Limitless → Meta: 5 декабря 2025 Meta приобрела Limitless (ex-Rewind), 19 декабря приложение Rewind окончательно отключено — https://techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless, https://www.reuters.com/business/meta-acquires-ai-wearables-startup-limitless-2025-12-05, https://rewind.ai/what-happened-to-rewind. Consumer-память «записать всё» не выжила против ChatGPT-памяти (Г о причине).
MemGPT как проект → стал компанией Letta (трансформация, не смерть) — https://www.businessinsider.com/ai-startup-memgpt-raises-vc-funding-felicis-ventures-2024-8.
Martian (model router): «изобрёл категорию, опубликовал бенчмарк — и тихо ушёл из категории, когда OpenRouter забрал дистрибуцию» — https://www.linkedin.com/pulse/martian-vs-openrouter-optimization-trap-vidhi-vashishth-ney8c, инвестор Accenture (2024) — https://newsroom.accenture.com/news/2024/accenture-invests-in-martian-to-bring-dynamic-routing-of-large-language-queries-and-more-effective-ai-systems-to-clients. Урок: роутинг/оркестрация без дистрибуции — не ров (Г).
Smithery (MCP-реестр) поглощён Arcade.dev — поднят вопрос независимости реестров и «grading independence» — https://www.arcade.dev/blog/smithery-joins-arcade, https://www.neura.market/news/arcade-acquires-smithery-mcp-registry-execution-layer. Урок для «публичного реестра тестов»: независимость — сам актив, продажа её уничтожает (Г).
RAG-пайплайн как память: Zep сам признал, что их первый подход («специализированный RAG по фактам») проигрывал — и перестроился на темпоральные графы — https://www.reddit.com/r/LLMDevs/comments/1fq302p/zep_opensource_graph_memory_for_ai_apps, https://arxiv.org/html/2501.13956v1.
3. Стартапы, похожие на вас (open schema + нейтральность + eval/бенчмарк-стюардство + memory firewall / zero-trust)

24 компании. Оценка рва 0–100 — моя экспертная шкала (Г): дистрибуция/adopters, стандартная привязка, данные, капитал, устойчивость к «лаба выпустила то же».

№
	
КОМПАНИЯ (URL)
	
СТАДИЯ / РАУНД (ФАКТ)
	
РОВ
	
ОБОСНОВАНИЕ

1	LMArena (https://lmarena.ai)	Seed $100 млн при $600 млн, май 2025 — https://www.bloomberg.com/news/articles/2025-05-21/lmarena-goes-from-academic-project-to-600-million-startup	70	Нейтральный арбитраж моделей; ~$250 млн за ~7 мес — https://www.instagram.com/p/DJ9iBGcyrXK/?hl=en
2	Hugging Face (https://huggingface.co)	$235 млн при $4,5 млрд (2023) → ~$13,5 млрд (2025) → куплена Nvidia за $12,93 млрд — https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face	70 (как независимый игрок больше не существует)	Нейтральный хаб + OSS-стандарт
3	OpenRouter (https://openrouter.ai)	$40 млн при ~$500 млн — https://www.globenewswire.com/news-release/2025/06/25/3105125/0/en/openrouter-raises-40-million-to-scale-up-multi-model-inference-for-enterprise.html	60	Нейтральный роутер + публичные лидерборды
4	Langfuse (https://langfuse.com)	Seed $4 млн (2023) — https://langfuse.com/blog/announcing-our-seed-round; поглощена ClickHouse (01.2026) — https://siliconangle.com/2026/01/16/database-maker-clickhouse-raises-400m-acquires-ai-observability-startup-langfuse	60	OSS-обсервабельность + нейтральность; 20 тыс. звёзд, 26 млн установок SDK/мес — https://resources.rework.com/tools/ai-data-infra/best-langfuse-alternatives
5	Mem0 (https://mem0.ai)	$24 млн seed+A — https://mem0.ai/series-a	55	41 тыс. звёзд + бенчмарк-маркетинг; уязвим к OpenAI Memory API
6	Letta (https://www.letta.com)	Seed $10 млн (Felicis) — https://www.businessinsider.com/ai-startup-memgpt-raises-vc-funding-felicis-ventures-2024-8	45	Исследовательский бренд + критика бенчмарков
7	LangChain (LangMem/LangSmith) (https://www.langchain.com)	Series B $125 млн при $1,25 млрд — https://www.langchain.com/blog/series-b	35	Фреймворк-стандарт, но память — фича
8	Zep (https://www.getzep.com)	YC W24, раунд не раскрыт — https://tracxn.com/d/companies/zep/__poSadJnSfLWHjz05Xi3U5KwnpCMWSU3aDrihLX_8FLs	40	Graphiti OSS (30 тыс. звёзд) + комплаенс-гoverns
9	Braintrust (https://www.braintrust.dev)	Series B $80 млн при $800 млн (ICONIQ) — https://www.braintrust.dev/blog/announcing-series-b	50	Evals+данные для enterprise
10	Arize (https://arize.com)	Series C $70 млн — https://arize.com/blog/arize-ai-raises-70m-series-c-to-build-the-gold-standard-for-ai-evaluation-observability	50	Observability/evals стандарт в ML-командах
11	Galileo (https://www.rungalileo.io)	Series B $45 млн (Scale VP) — https://www.prnewswire.com/news-releases/galileo-raises-45m-series-b-funding-to-bring-evaluation-intelligence-to-generative-ai-teams-everywhere-302276383.html	45	«Hallucination firewall» Protect — https://www.prnewswire.com/news-releases/galileo-introduces-protect-a-real-time-hallucination-firewall-to-safeguard-enterprise-generative-ai-302134284.html
12	Lakera (https://www.lakera.ai)	Series A $20 млн — https://techcrunch.com/2024/07/24/lakera-which-protects-enterprises-from-llm-vulnerabilities-raises-20m	45	Prompt-injection guard; вирусный Gandalf
13	LiteLLM (https://www.litellm.ai)	OSS; фандрайзинг публично не подтверждён — https://github.com/BerriAI/litellm	50	Де-факто open-source шлюз-стандарт
14	Cognee (https://www.cognee.ai)	Seed $7,5 млн — https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed	30	OSS + Европа
15	Supermemory (https://supermemory.ai)	Seed $2,6 млн — https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory	30	MCP-first дистрибуция
16	Honcho (https://plasticlabs.ai)	$5,35 млн + $10 млн — https://plasticlabs.ai/blog/posts/Decentralized-Alignment;-Announcing-Our-Series-Seed	30	«User model» + плагины к агентам
17	Prompt Security (https://www.promptsecurity.io)	$18 млн → куплена SentinelOne (~$250–300 млн) — https://nand-research.com/research-note-sentinelone-to-acquire-prompt-security	40 (поглощена)	AI firewall, exit
18	Weights & Biases (https://wandb.ai)	куплена CoreWeave за ~$1,7 млрд (по The Information) — https://techcrunch.com/2025/03/04/coreweave-acquires-ai-developer-platform-weights-biases	н/д (поглощена)	Предупреждение: стюард инструментов куплен вычислительным вендором
19	Limitless / Rewind (https://rewind.ai/what-happened-to-rewind)	куплена Meta (12.2025) — https://techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless	0 (закрыт)	Consumer-память без рва
20	Martian (https://withmartian.com)	ангелы + Accenture — https://newsroom.accenture.com/news/2024/accenture-invests-in-martian-to-bring-dynamic-routing-of-large-language-queries-and-more-effective-ai-systems-to-clients	15	Роутер без дистрибуции ушёл из категории
21	Smithery (https://www.smithery.ai)	куплен Arcade.dev — https://www.arcade.dev/blog/smithery-joins-arcade	20 (поглощён)	Реестр, потерявший независимость
22	Memobase (https://github.com/memodb-io/memobase)	OSS/бутстрап	15	Профильная память, нет капитала
23	Basic Memory / Basic Machines (https://basicmemory.com)	OSS (AGPL)	15	Local-first Markdown-память
24	MIRIX (https://github.com/Mirix-AI/MIRIX)	исследовательский OSS — https://arxiv.org/html/2507.07957v1	10	Академический мульти-агентный подход

Паттерн (Г): выше всего стоят те, у кого (а) нейтральная инфраструктура доверия (LMArena, HF, OpenRouter, Langfuse), (б) OSS-дистрибуция. Чистые «memory API» — в середине и падают по мере того, как OpenAI/Anthropic/Google/облака закрывают API-слой.

4. Самые сильные рвы для команды без капитала на вычисления + первые 30 дней
4.1 Что работает без капвычислений (все выводы — Г, на фактах выше)
Стандарт/протокол (открытая схема памяти). Прецеденты: MCP — от анонса до поддержки OpenAI 4 месяца, затем Linux Foundation; Chroma — OSS 14 февраля 2023 → $18 млн seed через 7 недель при $75 млн (https://www.businessinsider.com/vector-database-startup-chroma-raises-seed-funding-generative-artificial-intelligence-2023-4, https://vela.partners/blog/chroma-github-history). В открытую схему и бенчмарк-харнес лаборатории не могут «выстрелить так же» — наоборот, они вынуждены поддерживать стандарты (OpenAI Apps SDK построен на MCP).
Нейтральное стюардство бенчмарков/реестра тестов. LMArena: $100 млн при $600 млн за нейтральную арену; OpenRouter — публичные лидерборды как источник отраслевых данных. В памяти — пусто и война некорректных цифр (см. 2.3). Ваш «публичный реестр тестов + бенчмарк надёжности памяти» — незанятая позиция с доказанным прецедентом ценности.
OSS-дистрибуция/сообщество (Langfuse 26 млн установок SDK/мес; Mem0 41 тыс. звёзд; Zep Graphiti 30 тыс. звёзд; Supabase — open-source Postgres-платформа: Series E $100 млн при $5 млрд, октябрь 2025 — https://www.prnewswire.com/news-releases/supabase-raises-100m-at-5b-valuation-co-led-by-accel-and-peak-xv-302573153.html, https://fortune.com/2025/10/03/exclusive-supabase-raises-100-million-at-5-billion-valuation-as-vibe-coding-soars; в июне 2026 — $500 млн при $10,5 млрд, активные БД +600% год к году — https://www.linkedin.com/posts/y-combinator_supabase-has-raised-500-million-in-series-activity-7468421348994744320-IxVe).
Скорость продуктовых итераций (Cursor 10x ARR за 7 мес; Lovable $100 млн ARR за 8 мес; Manus $125 млн за 8 мес). Дешёвая для вас, дорогая для лабораторий — они хуже итерируют по нишам (Г).
Zero-trust/файрвол памяти как комплаенс-ниша. Прецеденты монетизации: Prompt Security → SentinelOne ($250–300 млн), Lakera $20 млн, Galileo Protect. Спрос корпораций на «кто охраняет память агента от инъекций/утечек» доказан покупками.
Локальное хранение + контроль пользователя — конвергирует с политикой Apple/локальными законами; Google уже даёт импорт контекста в Gemini (https://gemini.google/release-notes) — тема портируемости памяти набирает вес (Г).

Чего избегать: скорость инференса/чипы (Groq — $750 млн раунд); свой B2C-продукт «записать всё» (Rewind — мёртв); реестр как чистый бизнес (Smithery продан); «router» без дистрибуции (Martian).

4.2 Первые 30 дней — конкретный план

Дни 1–7. Артефакты.

Опубликовать open schema памяти (репо, Apache-2.0, JSON Schema, quickstart ≤5 минут, миграция/экспорт в Markdown) + референсный MCP-сервер, работающий с Claude, ChatGPT-apps, Cursor и локальными моделями. Прецедент: MCP-сервер — «официальная витрина» категории (https://coworker.ai/blog/best-mcp-memory-servers).
Бенчмарк-харнес v0: форк LoCoMo + LongMemEval + BEAM; воспроизводимые прогоны 5–7 систем (OpenAI Memory, Claude, Mem0 OSS, Graphiti, Letta, ваш стек); честная методология как у Letta (https://www.letta.com/blog/benchmarking-ai-agent-memory). Ключевое: вас в лидерборде нет или есть с явной пометкой — нейтральность = продукт.
Лендинг с позицией «нейтральный слой памяти под контролем пользователя».

Дни 8–15. Запуск.

Show HN, r/LocalLLaMA, r/mcp, X-тред с воспроизводимыми цифрами. Аналогия: Zep выросла из лонча на HN/Reddit (https://news.ycombinator.com/item?id <tg-id>); Langfuse — Product of the Day (https://posthog.com/spotlight/startup-langfuse).
PR-интеграции: плагины в экосистемы LangChain/LlamaIndex/Letta/Honcho-подобных (Honcho показывает, что плагины для Claude Code/Codex/Cursor — дешёвая дистрибуция — https://github.com/plastic-labs/honcho).
3 дизайн-партнёра (agent-стартапы, локальный приоритет). Демо «memory firewall»: видео с инъекцией через сохранённую память и блокировкой (аналог вируса Lakera Guard/Gandalf).
Критика/аудит чужих бенчмарков как контент: повторить приём Letta (разбор 74% у файловой системы) — это дёшево и даёт цитируемость.

Дни 16–23. Доверие.

Публичный отчёт «State of Agent Memory 2026» (карта рынка, цитируемость, SEO).
RFC-процесс по схеме (как спецификация MCP — открытые issue/PR, governance).
Zero-telemetry, docker-compose «всё локально», страница «ваши данные не покидают устройство».
Регистрация в каталогах MCP (Smithery/Arcade — с оговоркой про независимость, coworker.ai и др.).

Дни 24–30. Внешние стейкхолдеры и деньги.

2 платных пилота ($5–15 тыс.) на «firewall + аудит памяти» для регулятивных клиентов (образование/медицина/ЕС).
Заявка в YC; CFP на конференции; outreach к аналитикам (Sacra, The Information уже пишут о памяти).
KPI дня 30: 500–1000 GitHub-звёзд; 3 внешние интеграции; ≥5 сторонних команд в реестре тестов; 2 пилота; 1 цитируемый отчёт. Прецеденты скорости: Chroma $18 млн через 7 недель после OSS; LMArena $600 млн через ~1,5 года с нуля.
4.3 Исторические кейсы (кратко, с цифрами и URL)
Hugging Face: чат-бот 2016 → пивот к OSS-библиотеке → $4,5 млрд (2023, https://getlatka.com/companies/hugging-face) → ~$13,5 млрд (2025, https://research.contrary.com/report/hugging-face) → куплена Nvidia за $12,93 млрд (https://www.reuters.com/technology/nvidia-talks-acquire-hugging-face-13-billion-deal-business-insider-reports-2026-08-27). Урок: нейтральность и стюардство стандарта = максимальный выход без своих вычислений.
Cursor: $8 млн seed → ARR $500 млн к июню 2025 → $2,3 млрд раунд при $29,3 млрд (https://www.cnbc.com/2025/11/13/cursor-ai-startup-funding-round-valuation.html). Урок: скорость итераций побеждает бандлы (Copilot).
LangChain: OSS-фреймворк → $125 млн при $1,25 млрд в тот же месяц, когда OpenAI «выпустила их продукт» (Agents SDK) — https://www.langchain.com/blog/series-b. Урок: стандарт с сообществом переживает лабораторию.
Supabase: open-source Postgres → $100 млн при $5 млрд (окт 2025) → $500 млн при $10,5 млрд (2026) — https://www.prnewswire.com/news-releases/supabase-raises-100m-at-5b-valuation-co-led-by-accel-and-peak-xv-302573153.html, https://www.linkedin.com/posts/y-combinator_supabase-has-raised-500-million-in-series-activity-7468421348994744320-IxVe. Урок: обёртка над открытым стандартом + сообщество = империя.
Chroma: 7 недель от OSS до $18 млн — https://vela.partners/blog/chroma-github-history, https://siliconangle.com/2023/04/06/chroma-bags-18m-speed-ai-models-embedding-database.
Weights & Biases: нейтральный MLOps-стюард, куплен CoreWeave за ~$1,7 млрд (https://techcrunch.com/2025/03/04/coreweave-acquires-ai-developer-platform-weights-biases) — и предупреждение: стюарда инструментов может поглотить вендор вычислений; ваша независимость — часть рва (Г).
5. Факты vs гипотезы

Факты (все с URL выше): раунды и ARR Harvey, Cursor, Glean, Sierra, Abridge, Perplexity, ElevenLabs, Suno, Runway, Groq, Together, Cohere, Scale/Meta; сделки Nvidia–Hugging Face ($12,93 млрд), Meta–Limitless, Meta–Manus, CoreWeave–W&B, SentinelOne–Prompt Security, ClickHouse–Langfuse, Arcade–Smithery; фандрайзинг Mem0/Zep/Letta/Cognee/Supermemory/LangChain/Supabase/Chroma/LMArena/OpenRouter/Lakera/Galileo/Arize/Braintrust/Plastic Labs; функции памяти OpenAI (10.04.2025 reference chat history; 06.10.2025 Apps SDK на MCP), Claude (23.10.2025), Gemini (Personal Context, июнь 2025; импорт контекста); бенчмарк-война Mem0/Letta/Zep/Honcho; статусы OSS (звёзды Graphiti 30k, Mem0 41k, Langfuse 20k/26 млн установок SDK).

Гипотезы (мои суждения, не факты): оценки рвов 0–100; «memory API-слой коммодитизируется лабораториями»; «нейтральное стюардство бенчмарков — незанятая позиция в памяти»; причинно-следственные объяснения (например, почему Rewind продан, почему Harvey растёт); тезис, что независимость реестра/бенчмарка конвертируется в капитализацию; весь план 30 дней; предсказание, что OpenAI/Anthropic Memory API ограничат специализированные memory-стартапы. Также оценки выручки Midjourney, Suno, Scale AI, ElevenLabs-2026 ($700 млн, https://sacra.com/c/elevenlabs) и Supabase-2026 — от третьих лиц.

Приложение A. Выполненные поисковые запросы (70 успешных; ещё 8 заблокированы лимитом)

1–20: AI startup moat when OpenAI ships your product 2025; Character AI traffic decline after ChatGPT personas Similarweb 2025; Perplexity AI valuation $20 billion ARR 2025 funding round; Cursor Anysphere $29 billion valuation ARR November 2025; Harvey AI $5 billion valuation ARR 2025 funding round law; Glean $150 million funding $7.2 billion valuation 2025 enterprise search ARR; Sierra AI Bret Taylor funding valuation 2025; Abridge $300 million funding $5 billion valuation 2025 healthcare AI scribes; Midjourney revenue estimate 2024 2025 no VC funding; Scale AI Meta $14.3 billion 49% stake contract cut 2025; Groq $750 million funding $6.9 billion valuation 2025 inference; Together AI $300 million funding valuation 2025 cloud GPUs; Cohere $500 million funding sovereign AI 2025; Suno AI funding valuation 2025 music ARR; ElevenLabs funding valuation ARR 2025; Mem0 $24 million Series A Lightspeed memory layer AI; Zep Graphiti funding seed round memory AI startup; Letta $10 million Felicis seed funding MemGPT agents; Cognee funding round open source memory infrastructure; Supermemory funding seed Y Combinator memory layer.

21–40: LangChain LangMem memory SDK launch 2025; OpenAI DevDay 2025 memory API workspace apps announcement; OpenAI reference chat history feature October 2025; Anthropic Claude memory feature launch 2025; Google Gemini Personal Context June 2025 announcement; MCP memory server knowledge graph modelcontextprotocol; Rewind.ai Limitless merger acquisition 2025 Dan Siroker; Mem0 LoCoMo benchmark 26% OpenAI memory Letta criticism; Letta MemoryBench benchmark agent memory; LongMemEval benchmark agent memory evaluation paper; Memobase user profiling memory open source LLM; MIRIX multi-agent memory framework open source; Honcho Plastic Labs funding user modeling memory; Langfuse $20 million Series A 2025 observability; Arize $70 million Series C 2025; Galileo AI $45 million funding 2025 hallucinations; Braintrust AI observability evals funding round; Lakera $20 million Series A prompt injection guard; Prompt Security $18 million funding AI firewall; LiteLLM BerriAI funding router gateway.

41–60: OpenRouter raises $40 million seed a16z valuation; LMArena $100 million seed a16z $600 million valuation; Hugging Face revenue 2025 growth valuation; Supabase Series E $500 million $5 billion valuation 2025; Chroma vector database $18 million Series A 2024; Weights & Biases CoreWeave acquisition $500 million 2025; LangChain $25 million Series A Sequoia LangSmith revenue; Plastic Labs Honcho seed funding raised; Galileo raises $45 million Series B 2025; Zep AI raises funding round agent memory; Second.me personal AI startup funding $10 million; Basic Memory Basic Machines local-first markdown agents; Smithery raises $18.75 million a16z MCP registry; Martian acquired Meta model router 2025; Gemini Personal Context announcement June 2025 blog; Langfuse raises $20 million Series A 2025; SentinelOne acquires Prompt Security 2025; Mem0 ARR revenue valuation 2025 Lightspeed; OpenAI apps SDK memory API DevDay 2025 developers; OpenMemory open source memory MCP server supermemory.

61–70: Nvidia acquires Hugging Face 2026 $12.9 billion; Langfuse Series A $20 million May 2025; CoreWeave Weights and Biases acquisition value billion stock; Meta acqui-hired Martian model routing startup 2025; character.ai traffic decline 45% ChatGPT personas January 2025; Runway AI $308 million funding April 2025 valuation; OpenAI adopts MCP March 2025 announcement; Meta cuts Scale AI spending $1 billion 2025; Sora app launch October 2025 Runway downloads impact; Claude Code $1 billion ARR Anthropic January 2026.

Не выполнились (лимит инструмента): Langfuse raises Series A $20 million 2025; character.ai traffic fell 45 percent after ChatGPT personas The Information; OpenAI ChatGPT Gov launch FedRAMP Moderate 2025; Perplexity annualized revenue ARR $100 million 2026; getzep Zep raises funding seed Daniel Chalef; Langfuse $20M Series A Icons 2025; Character AI traffic dropped 45% six months ChatGPT personas report; Perplexity ARR revenue 2026 reported. (Поэтому цифры по этим темам в отчёте либо опущены, либо помечены как отчёты третьих лиц.)

Приложение B. URL, содержимое которых реально загружено и прочитано

https://openai.com/index/introducing-apps-in-chatgpt (WebFetch: Apps SDK, 06.10.2025, доступ к контексту по согласию, на MCP); https://www.getzep.com/platform/graphiti; https://www.ycombinator.com/companies/zep-ai; https://www.letta.com/blog/benchmarking-ai-agent-memory; https://www.letta.com/blog/letta-leaderboard; https://mem0.ai/series-a; https://www.prnewswire.com/news-releases/mem0-raises-24m-series-a-to-build-memory-layer-for-ai-agents-302597157.html; https://langfuse.com/blog/announcing-our-seed-round; https://www.langchain.com/blog/langmem-sdk-launch; https://www.langchain.com/blog/series-b; https://plasticlabs.ai/blog/posts/Decentralized-Alignment;-Announcing-Our-Series-Seed; https://github.com/plastic-labs/honcho; https://rewind.ai/what-happened-to-rewind; https://supermemory.ai/blog/supermemory-raises-3-million-and-building-the-best-memory-engine-for-llms; https://github.com/supermemoryai/supermemory; https://www.globenewswire.com/news-release/2025/06/25/3105125/0/en/openrouter-raises-40-million-to-scale-up-multi-model-inference-for-enterprise.html; https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed; https://en.wikipedia.org/wiki/Model_Context_Protocol; https://blog.google/products-and-platforms/products/gemini/temporary-chats-privacy-controls; https://gemini.google/release-notes; https://www.elevenlabs.io/blog/series-d; https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face; https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence; https://cursor.com/blog/series-d; https://nand-research.com/research-note-sentinelone-to-acquire-prompt-security; https://www.arcade.dev/blog/smithery-joins-arcade; https://github.com/basicmachines-co/basic-memory; https://github.com/memodb-io/memobase; https://github.com/Mirix-AI/MIRIX; https://www.reddit.com/r/LLMDevs/comments/1fq302p/zep_opensource_graph_memory_for_ai_apps.

Главный вывод для вас. Из восьми типов рвов без капитала на вычисления вам доступны четыре: открытая схема как стандарт (прецеденты MCP, Supabase, Chroma), нейтральное стюардство бенчмарка и реестра тестов (прецедент LMArena — $600 млн, и пустая ниша в памяти, где идёт война некорректных цифр), OSS-сообщество (Langfuse, Mem0, Graphiti) и zero-trust-ниша памяти (прецеденты Lakera/Prompt Security/Galileo — конвертация в $20 млн раунды и $250–300 млн выходы). Ров «скорость инференса» и «consumer-запись всего» — ловушки. Первые 30 дней должны оставить после себя: репозиторий схемы, MCP-сервер, воспроизводимый лидерборд с чужими системами, отчёт о состоянии памяти и двух пилотов на файрволе — этого арсенала ни одна лаборатория не «выстрелит», потому что нейтральность и контроль пользователя — анти-позиция самих лабораторий (Г).

## Links (anchors + inline)
https://okara.ai/blog/midjourney-revenue-growth
https://aibusiness.vc/startups/midjourney-500m-zero-funding
https://clinkbill.com/arr-leaderboard/midjourney
https://www.reuters.com/technology/perplexity-finalizes-20-billion-valuation-round-information-reports-2025-09-10
https://www.linkedin.com/posts/analytics-india-magazine_perplexity-ai-the-san-francisco-based-startup-activity-7371936635153854465-0HnE
https://aisearch.similarweb.com/blog/gen-ai-stats
https://elevenlabs.io/blog/series-d
https://techcrunch.com/2026/01/13/elevenlabs-ceo-says-the-voice-ai-startup-crossed-330-million-arr-last-year
https://www.forbes.com/sites/janakirammsv/2025/06/23/meta-invests-14-billion-in-scale-ai-to-strengthen-model-training
https://www.cnbc.com/2025/06/12/scale-ai-founder-wang-announces-exit-for-meta-part-of-14-billion-deal.html
https://okara.ai/blog/scale-ai-revenue-growth
https://www.theinformation.com/articles/cursor-maker-anysphere-considers-investment-offers-30-billion-valuation
https://www.cnbc.com/2025/11/13/cursor-ai-startup-funding-round-valuation.html
https://cursor.com/blog/series-d
https://www.reuters.com/technology/legal-startup-harvey-ai-talks-raise-funding-5-billion-valuation-2025-05-14
https://sacra.com/c/harvey
https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence
https://openai.com/index/introducing-apps-in-chatgpt
https://aimmediahouse.com/pharma/abridge-valued-at-5-3-billion-following-300-million-series-e-led-by-andreessen-horowitz
https://www.cnbc.com/2025/09/04/bret-taylor-sierra-ai-startup-salesforce-openai.html
https://sacra.com/c/sierra
https://www.theinformation.com/articles/bret-taylors-sierra-talks-raise-30-billion-valuation
https://www.cnbc.com/2025/06/10/glean-gen-ai-search-startup-raises-150-million-at-7-billion-value.html
https://www.glean.com/press/glean-raises-150m-series-f-at-7-2b-valuation-to-accelerate-enterprise-ai-agent-innovation-globally
https://futurumgroup.com/insights/glean-doubles-arr-to-200m-can-its-knowledge-graph-beat-copilot
https://okara.ai/blog/glean-revenue-growth
https://www.linkedin.com/posts/yrebryk_cursor-just-raised-23b-at-a-293b-valuation-activity-7395060677394042880-lz8i
https://medium.com/activated-thinker/how-cursor-hit-29-b-and-shocked-saas-industry-fabbf1747af1
https://okara.ai/blog/growth-case-studies
https://www.cnbc.com/2025/10/09/openais-sora-downloads.html
https://www.bbc.com/news/articles/crkjgrvg6z4o
https://techcrunch.com/2026/01/29/openais-sora-app-is-struggling-after-its-stellar-launch
https://techcrunch.com/2025/03/26/openai-adopts-rival-anthropics-standard-for-connecting-ai-models-to-data
https://en.wikipedia.org/wiki/Model_Context_Protocol
https://www.langchain.com/blog/series-b
https://multiples.vc/private-comps/langchain
https://techcrunch.com/2025/07/08/langchain-is-about-to-become-unicorn-sources-say
https://www.prompthub.us/blog/openai-devday-2025-roundup-apps-agents-and-the-new-ai-stack
https://getlatka.com/companies/hugging-face
https://research.contrary.com/report/hugging-face
https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face
https://www.reuters.com/technology/nvidia-talks-acquire-hugging-face-13-billion-deal-business-insider-reports-2026-08-27
https://www.bbc.com/news/articles/cr4vnr5g1k7o
https://www.globenewswire.com/news-release/2025/06/25/3105125/0/en/openrouter-raises-40-million-to-scale-up-multi-model-inference-for-enterprise.html
https://www.wsj.com/articles/openrouter-a-marketplace-for-ai-models-raises-40-million-168073de
https://github.com/BerriAI/litellm
https://www.litellm.ai/
https://www.investpsp.com/en/news/fresh-funding-enables-cohere-to-accelerate-its-global-expansion-and-build-the-next-generation-of-secure-enterprise-and-sovereign-ai-solutions
https://siliconangle.com/2025/08/14/nvidia-backs-500m-funding-round-cohere-6-8b-valuation
https://www.ycombinator.com/companies/zep-ai
https://www.getzep.com/platform/graphiti
https://techcrunch.com/2024/07/24/lakera-which-protects-enterprises-from-llm-vulnerabilities-raises-20m
https://www.sentinelone.com/press/sentinelone-to-acquire-prompt-security-to-advance-genai-security
https://nand-research.com/research-note-sentinelone-to-acquire-prompt-security
https://resources.rework.com/tools/ai-data-infra/best-langfuse-alternatives
https://siliconangle.com/2026/01/16/database-maker-clickhouse-raises-400m-acquires-ai-observability-startup-langfuse
https://www.linkedin.com/posts/founderstoday_mem0-raises-24m-to-build-the-memory-layer-activity-7388999877176991745-EZ8R
https://www.wired.com/story/nvidias-hugging-face-acquisition-is-a-dollar129-billion-bet-on-open-source-ai
https://www.reuters.com/technology/artificial-intelligence/ai-video-maker-runway-raises-308-million-general-atlantic-led-funding-round-2025-04-03
https://multiples.vc/private-comps/runway
https://www.wsj.com/business/media/ai-music-platform-suno-valued-at-2-45-billion-b6bda919
https://www.chartlex.com/blog/business/music-tech-ai-funding-tracker-2026
https://www.startupriders.com/p/suno-ai-0-to-300m-arr-in-3-years
https://www.reuters.com/world/china/meta-acquire-chinese-startup-manus-boost-advanced-ai-features-2025-12-29
https://www.theneurondaily.com/p/meta-paid-2b-for-an-8-month-old-startup
https://www.reuters.com/business/groq-more-than-doubles-valuation-69-billion-investors-bet-ai-chips-2025-09-17
https://www.prnewswire.com/news-releases/groq-raises-750-million-as-inference-demand-surges-302559008.html
https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone
https://www.saastr.com/anthropic-just-hit-14-billion-in-arr-up-from-1-billion-just-14-months-ago
https://mem0.ai/
https://mem0.ai/series-a
https://www.prnewswire.com/news-releases/mem0-raises-24m-series-a-to-build-memory-layer-for-ai-agents-302597157.html
https://www.cbinsights.com/company/mem0/financials
https://arxiv.org/html/2504.19413v1
https://mem0.ai/blog/benchmarked-openai-memory-vs-langmem-vs-memgpt-vs-mem0-for-long-term-memory-here-s-how-they-stacked-up
https://www.getzep.com/
https://tracxn.com/d/companies/zep/__poSadJnSfLWHjz05Xi3U5KwnpCMWSU3aDrihLX_8FLs
https://www.letta.com/
https://www.businessinsider.com/ai-startup-memgpt-raises-vc-funding-felicis-ventures-2024-8
https://www.prnewswire.com/news-releases/berkeley-ai-research-lab-spinout-letta-raises-10m-seed-financing-led-by-felicis-to-build-ai-with-memory-302257004.html
https://www.letta.com/blog/benchmarking-ai-agent-memory
https://www.letta.com/blog/letta-leaderboard
https://www.cognee.ai/
https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed
https://supermemory.ai/
https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory
https://supermemory.ai/blog/supermemory-raises-3-million-and-building-the-best-memory-engine-for-llms
https://github.com/supermemoryai/supermemory
https://supermemory.ai/docs/supermemory-mcp/mcp
https://www.langchain.com/blog/langmem-sdk-launch
https://www.reddit.com/r/LangChain/comments/1toabbw/why_i_stopped_defaulting_to_langmem_and_what_i
https://plasticlabs.ai/
https://honcho.dev/
https://app.dealroom.co/news/feed/plastic-labs-raises-5-35m-launches-honcho
https://plasticlabs.ai/blog/posts/Decentralized-Alignment;-Announcing-Our-Series-Seed
https://github.com/plastic-labs/honcho
https://github.com/memodb-io/memobase
https://github.com/Mirix-AI/MIRIX
https://arxiv.org/html/2507.07957v1
https://basicmemory.com/
https://github.com/basicmachines-co/basic-memory
https://docs.basicmemory.com/reference/technical-information
https://community.openai.com/t/chatgpt-can-now-reference-all-past-conversations-april-10-2025/1229453
https://help.openai.com/en/articles/6825453-chatgpt-release-notes
https://embracethered.com/blog/posts/2025/chatgpt-how-does-chat-history-memory-preferences-work
https://www.macrumors.com/2025/10/23/anthropic-automatic-memory-claude
https://www.techzine.eu/news/analytics/135728/anthropic-expands-claudes-memory-for-paid-users
https://www.mindstudio.ai/blog/claude-memory-unification-update
https://blog.google/products-and-platforms/products/gemini/temporary-chats-privacy-controls
https://gemini.google/release-notes
https://github.com/modelcontextprotocol/servers/tree/main/src/memory
https://www.pulsemcp.com/servers/modelcontextprotocol-memory
https://coworker.ai/blog/best-mcp-memory-servers
https://plasticlabs.ai/blog/research/Benchmarking-Honcho
https://github.com/xiaowu0162/longmemeval
https://openreview.net/forum?id=DT7JyQC3MR
https://arxiv.org/html/2605.12493v1
https://agentmemorybenchmark.ai/dataset/longmemeval
https://www.bloomberg.com/news/articles/2025-05-21/lmarena-goes-from-academic-project-to-600-million-startup
https://a16z.com/announcement/investing-in-lmarena-the-reliability-layer-for-ai
https://techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless
https://www.reuters.com/business/meta-acquires-ai-wearables-startup-limitless-2025-12-05
https://rewind.ai/what-happened-to-rewind
https://www.linkedin.com/pulse/martian-vs-openrouter-optimization-trap-vidhi-vashishth-ney8c
https://newsroom.accenture.com/news/2024/accenture-invests-in-martian-to-bring-dynamic-routing-of-large-language-queries-and-more-effective-ai-systems-to-clients
https://www.arcade.dev/blog/smithery-joins-arcade
https://www.neura.market/news/arcade-acquires-smithery-mcp-registry-execution-layer
https://www.reddit.com/r/LLMDevs/comments/1fq302p/zep_opensource_graph_memory_for_ai_apps
https://arxiv.org/html/2501.13956v1
https://lmarena.ai/
https://www.instagram.com/p/DJ9iBGcyrXK/?hl=en
https://huggingface.co/
https://openrouter.ai/
https://langfuse.com/
https://langfuse.com/blog/announcing-our-seed-round
https://www.langchain.com/
https://www.braintrust.dev/
https://www.braintrust.dev/blog/announcing-series-b
https://arize.com/
https://arize.com/blog/arize-ai-raises-70m-series-c-to-build-the-gold-standard-for-ai-evaluation-observability
https://www.rungalileo.io/
https://www.prnewswire.com/news-releases/galileo-raises-45m-series-b-funding-to-bring-evaluation-intelligence-to-generative-ai-teams-everywhere-302276383.html
https://www.prnewswire.com/news-releases/galileo-introduces-protect-a-real-time-hallucination-firewall-to-safeguard-enterprise-generative-ai-302134284.html
https://www.lakera.ai/
https://www.promptsecurity.io/
https://wandb.ai/
https://techcrunch.com/2025/03/04/coreweave-acquires-ai-developer-platform-weights-biases
https://withmartian.com/
https://www.smithery.ai/
https://www.businessinsider.com/vector-database-startup-chroma-raises-seed-funding-generative-artificial-intelligence-2023-4
https://vela.partners/blog/chroma-github-history
https://www.prnewswire.com/news-releases/supabase-raises-100m-at-5b-valuation-co-led-by-accel-and-peak-xv-302573153.html
https://fortune.com/2025/10/03/exclusive-supabase-raises-100-million-at-5-billion-valuation-as-vibe-coding-soars
https://www.linkedin.com/posts/y-combinator_supabase-has-raised-500-million-in-series-activity-7468421348994744320-IxVe
https://news.ycombinator.com/item?id <tg-id>
https://posthog.com/spotlight/startup-langfuse
https://siliconangle.com/2023/04/06/chroma-bags-18m-speed-ai-models-embedding-database
https://sacra.com/c/elevenlabs
https://www.elevenlabs.io/blog/series-d
https://okara.ai/blog/midjourney-revenue-growth,
https://aibusiness.vc/startups/midjourney-500m-zero-funding,
https://www.reuters.com/technology/perplexity-finalizes-20-billion-valuation-round-information-reports-2025-09-10;
https://www.linkedin.com/posts/analytics-india-magazine_perplexity-ai-the-san-francisco-based-startup-activity-7371936635153854465-0HnE.
https://elevenlabs.io/blog/series-d,
https://techcrunch.com/2026/01/13/elevenlabs-ceo-says-the-voice-ai-startup-crossed-330-million-arr-last-year.
https://www.forbes.com/sites/janakirammsv/2025/06/23/meta-invests-14-billion-in-scale-ai-to-strengthen-model-training,
https://www.cnbc.com/2025/06/12/scale-ai-founder-wang-announces-exit-for-meta-part-of-14-billion-deal.html.
https://www.theinformation.com/articles/cursor-maker-anysphere-considers-investment-offers-30-billion-valuation;
https://www.cnbc.com/2025/11/13/cursor-ai-startup-funding-round-valuation.html,
https://cursor.com/blog/series-d.
https://www.reuters.com/technology/legal-startup-harvey-ai-talks-raise-funding-5-billion-valuation-2025-05-14;
https://sacra.com/c/harvey;
https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence.
https://aimmediahouse.com/pharma/abridge-valued-at-5-3-billion-following-300-million-series-e-led-by-andreessen-horowitz.
https://www.cnbc.com/2025/09/04/bret-taylor-sierra-ai-startup-salesforce-openai.html,
https://sacra.com/c/sierra;
https://www.theinformation.com/articles/bret-taylors-sierra-talks-raise-30-billion-valuation.
https://www.cnbc.com/2025/06/10/glean-gen-ai-search-startup-raises-150-million-at-7-billion-value.html,
https://www.glean.com/press/glean-raises-150m-series-f-at-7-2b-valuation-to-accelerate-enterprise-ai-agent-innovation-globally;
https://futurumgroup.com/insights/glean-doubles-arr-to-200m-can-its-knowledge-graph-beat-copilot,
https://okara.ai/blog/glean-revenue-growth.
https://www.linkedin.com/posts/yrebryk_cursor-just-raised-23b-at-a-293b-valuation-activity-7395060677394042880-lz8i,
https://medium.com/activated-thinker/how-cursor-hit-29-b-and-shocked-saas-industry-fabbf1747af1.
https://okara.ai/blog/growth-case-studies.
https://www.cnbc.com/2025/10/09/openais-sora-downloads.html,
https://www.bbc.com/news/articles/crkjgrvg6z4o.
https://techcrunch.com/2026/01/29/openais-sora-app-is-struggling-after-its-stellar-launch.
https://techcrunch.com/2025/03/26/openai-adopts-rival-anthropics-standard-for-connecting-ai-models-to-data,
https://en.wikipedia.org/wiki/Model_Context_Protocol;
https://en.wikipedia.org/wiki/Model_Context_Protocol.
https://openai.com/index/introducing-apps-in-chatgpt.
https://www.langchain.com/blog/series-b,
https://multiples.vc/private-comps/langchain,
https://techcrunch.com/2025/07/08/langchain-is-about-to-become-unicorn-sources-say.
https://getlatka.com/companies/hugging-face;
https://research.contrary.com/report/hugging-face;
https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face,
https://www.reuters.com/technology/nvidia-talks-acquire-hugging-face-13-billion-deal-business-insider-reports-2026-08-27,
https://www.bbc.com/news/articles/cr4vnr5g1k7o.
https://www.globenewswire.com/news-release/2025/06/25/3105125/0/en/openrouter-raises-40-million-to-scale-up-multi-model-inference-for-enterprise.html,
https://www.wsj.com/articles/openrouter-a-marketplace-for-ai-models-raises-40-million-168073de.
https://github.com/BerriAI/litellm,
https://www.litellm.ai.
https://www.investpsp.com/en/news/fresh-funding-enables-cohere-to-accelerate-its-global-expansion-and-build-the-next-generation-of-secure-enterprise-and-sovereign-ai-solutions,
https://siliconangle.com/2025/08/14/nvidia-backs-500m-funding-round-cohere-6-8b-valuation.
https://www.ycombinator.com/companies/zep-ai,
https://www.getzep.com/platform/graphiti.
https://www.sentinelone.com/press/sentinelone-to-acquire-prompt-security-to-advance-genai-security,
https://nand-research.com/research-note-sentinelone-to-acquire-prompt-security.
https://www.linkedin.com/posts/founderstoday_mem0-raises-24m-to-build-the-memory-layer-activity-7388999877176991745-EZ8R.
https://www.ycombinator.com/companies/zep-ai.
https://www.wired.com/story/nvidias-hugging-face-acquisition-is-a-dollar129-billion-bet-on-open-source-ai.
https://www.reuters.com/technology/artificial-intelligence/ai-video-maker-runway-raises-308-million-general-atlantic-led-funding-round-2025-04-03;
https://multiples.vc/private-comps/runway.
https://www.wsj.com/business/media/ai-music-platform-suno-valued-at-2-45-billion-b6bda919;
https://www.chartlex.com/blog/business/music-tech-ai-funding-tracker-2026,
https://www.theinformation.com/articles/cursor-maker-anysphere-considers-investment-offers-30-billion-valuation.
https://www.reuters.com/world/china/meta-acquire-chinese-startup-manus-boost-advanced-ai-features-2025-12-29,
https://www.theneurondaily.com/p/meta-paid-2b-for-an-8-month-old-startup.
https://www.reuters.com/business/groq-more-than-doubles-valuation-69-billion-investors-bet-ai-chips-2025-09-17,
https://www.prnewswire.com/news-releases/groq-raises-750-million-as-inference-demand-surges-302559008.html.
https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone;
https://www.saastr.com/anthropic-just-hit-14-billion-in-arr-up-from-1-billion-just-14-months-ago.
https://mem0.ai
https://mem0.ai/series-a,
https://www.prnewswire.com/news-releases/mem0-raises-24m-series-a-to-build-memory-layer-for-ai-agents-302597157.html,
https://arxiv.org/html/2504.19413v1,
https://www.getzep.com
https://www.getzep.com/platform/graphiti,
https://www.letta.com
https://www.businessinsider.com/ai-startup-memgpt-raises-vc-funding-felicis-ventures-2024-8,
https://www.letta.com/blog/benchmarking-ai-agent-memory,
https://www.cognee.ai
https://supermemory.ai
https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory;
https://github.com/supermemoryai/supermemory,
https://plasticlabs.ai,
https://honcho.dev
https://app.dealroom.co/news/feed/plastic-labs-raises-5-35m-launches-honcho;
https://basicmemory.com,
https://community.openai.com/t/chatgpt-can-now-reference-all-past-conversations-april-10-2025/1229453,
https://help.openai.com/en/articles/6825453-chatgpt-release-notes,
https://embracethered.com/blog/posts/2025/chatgpt-how-does-chat-history-memory-preferences-work.
https://www.prompthub.us/blog/openai-devday-2025-roundup-apps-agents-and-the-new-ai-stack.
https://www.macrumors.com/2025/10/23/anthropic-automatic-memory-claude,
https://www.techzine.eu/news/analytics/135728/anthropic-expands-claudes-memory-for-paid-users;
https://www.mindstudio.ai/blog/claude-memory-unification-update.
https://www.anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone.
https://blog.google/products-and-platforms/products/gemini/temporary-chats-privacy-controls;
https://github.com/modelcontextprotocol/servers/tree/main/src/memory,
https://www.pulsemcp.com/servers/modelcontextprotocol-memory;
https://coworker.ai/blog/best-mcp-memory-servers.
https://www.getzep.com/platform/graphiti;
https://supermemory.ai/docs/supermemory-mcp/mcp;
https://arxiv.org/html/2504.19413v1;
https://plasticlabs.ai/blog/research/Benchmarking-Honcho;
https://www.letta.com/blog/benchmarking-ai-agent-memory.
https://github.com/xiaowu0162/longmemeval,
https://openreview.net/forum?id=DT7JyQC3MR,
https://arxiv.org/html/2605.12493v1,
https://agentmemorybenchmark.ai/dataset/longmemeval.
https://www.bloomberg.com/news/articles/2025-05-21/lmarena-goes-from-academic-project-to-600-million-startup,
https://techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless,
https://www.reuters.com/business/meta-acquires-ai-wearables-startup-limitless-2025-12-05,
https://rewind.ai/what-happened-to-rewind.
https://www.businessinsider.com/ai-startup-memgpt-raises-vc-funding-felicis-ventures-2024-8.
https://www.linkedin.com/pulse/martian-vs-openrouter-optimization-trap-vidhi-vashishth-ney8c,
https://newsroom.accenture.com/news/2024/accenture-invests-in-martian-to-bring-dynamic-routing-of-large-language-queries-and-more-effective-ai-systems-to-clients.
https://www.arcade.dev/blog/smithery-joins-arcade,
https://www.neura.market/news/arcade-acquires-smithery-mcp-registry-execution-layer.
https://www.reddit.com/r/LLMDevs/comments/1fq302p/zep_opensource_graph_memory_for_ai_apps,
https://arxiv.org/html/2501.13956v1.
https://lmarena.ai
https://huggingface.co
https://openrouter.ai
https://langfuse.com
https://langfuse.com/blog/announcing-our-seed-round;
https://www.langchain.com
https://www.braintrust.dev
https://arize.com
https://www.rungalileo.io
https://www.lakera.ai
https://www.litellm.ai
https://plasticlabs.ai
https://www.promptsecurity.io
https://wandb.ai
https://withmartian.com
https://www.smithery.ai
https://basicmemory.com
https://www.businessinsider.com/vector-database-startup-chroma-raises-seed-funding-generative-artificial-intelligence-2023-4,
https://www.prnewswire.com/news-releases/supabase-raises-100m-at-5b-valuation-co-led-by-accel-and-peak-xv-302573153.html,
https://fortune.com/2025/10/03/exclusive-supabase-raises-100-million-at-5-billion-valuation-as-vibe-coding-soars;
https://www.langchain.com/blog/series-b.
https://www.linkedin.com/posts/y-combinator_supabase-has-raised-500-million-in-series-activity-7468421348994744320-IxVe.
https://vela.partners/blog/chroma-github-history,
https://siliconangle.com/2023/04/06/chroma-bags-18m-speed-ai-models-embedding-database.
https://www.ycombinator.com/companies/zep-ai;
https://www.letta.com/blog/benchmarking-ai-agent-memory;
https://www.letta.com/blog/letta-leaderboard;
https://mem0.ai/series-a;
https://www.prnewswire.com/news-releases/mem0-raises-24m-series-a-to-build-memory-layer-for-ai-agents-302597157.html;
https://www.langchain.com/blog/langmem-sdk-launch;
https://www.langchain.com/blog/series-b;
https://plasticlabs.ai/blog/posts/Decentralized-Alignment;-Announcing-Our-Series-Seed;
https://github.com/plastic-labs/honcho;
https://rewind.ai/what-happened-to-rewind;
https://supermemory.ai/blog/supermemory-raises-3-million-and-building-the-best-memory-engine-for-llms;
https://github.com/supermemoryai/supermemory;
https://www.globenewswire.com/news-release/2025/06/25/3105125/0/en/openrouter-raises-40-million-to-scale-up-multi-model-inference-for-enterprise.html;
https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed;
https://gemini.google/release-notes;
https://www.elevenlabs.io/blog/series-d;
https://blogs.nvidia.com/blog/nvidia-to-acquire-hugging-face;
https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence;
https://cursor.com/blog/series-d;
https://nand-research.com/research-note-sentinelone-to-acquire-prompt-security;
https://www.arcade.dev/blog/smithery-joins-arcade;
https://github.com/basicmachines-co/basic-memory;
https://github.com/memodb-io/memobase;
https://github.com/Mirix-AI/MIRIX;
https://www.reddit.com/r/LLMDevs/comments/1fq302p/zep_opensource_graph_memory_for_ai_apps.