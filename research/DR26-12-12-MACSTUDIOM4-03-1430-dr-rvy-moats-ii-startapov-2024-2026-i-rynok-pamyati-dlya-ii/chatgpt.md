# DR26-12-12-MACSTUDIOM4-03-1430 — raw report from chatgpt

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# MOAT ИИ-стартапов в 2026: что реально выдерживает давление лабораторий и как это применить к Palo Alto AI Research Lab

## Выводы

**Срез: 12 декабря 2026 года.** Главный вывод из 2024–2026: в прикладном AI почти не осталось устойчивого рва в форме «у нас лучше prompt/RAG/retrieval/agent loop». Frontier-lab достаточно выпустить API-фичу или включить аналогичную функцию в ChatGPT/Claude/Gemini, чтобы такая дифференциация резко подешевела. Более устойчивыми оказались рвы, которые находятся **вне модели**: глубокая встроенность в рабочий процесс, контроль над enterprise context/state, дистрибуция, community/ecosystem, стандарт или протокол, compliance/governance, собственный system-of-record и накопленный production feedback/eval corpus. Это видно на Cursor, Glean, Harvey, Sierra, Hugging Face, LangChain, Supabase и ElevenLabs. citeturn240674view10turn240674view11turn240674view12turn240674view13turn296927search0turn240674view14turn240674view16turn240674view15

Особенно показательна история Cursor. Anthropic выпустила Claude Code 24 февраля 2025 года, OpenAI — Codex 16 мая 2025-го, Google — Jules в мае 2025-го. Тем не менее Cursor вырос со «свыше $100M recurring revenue» в январе 2025-го до **>$1B annualised revenue** в ноябре 2025-го; Bloomberg, пересказанный TechCrunch, сообщал о **>$2B annualised revenue** в марте 2026-го. То есть прямое появление продукта у трёх frontier labs не уничтожило компанию. Вероятное объяснение — не «лучшая модель», а ownership интерфейса программиста, история проекта, codebase context, UX, enterprise contracts и способность быстро маршрутизировать модели. Это уже моя причинная гипотеза, а не доказанный компанией causal claim. citeturn296927search2turn484441search1turn484441search0turn484441search2turn240674view10turn484441search5

Для вашей категории памяти вывод ещё жёстче: **«memory API» сам по себе в 2026 уже не moat**. OpenAI имеет многоуровневую память и background «dreaming»; Anthropic исследует agent memory, persistent files и dreaming; Gemini позволяет использовать прошлые чаты и импортировать память/историю из других ассистентов; официальный MCP memory server предоставляет примитив локального графа памяти. Следовательно, Palo Alto AI Research Lab не стоит конкурировать на тезисе «мы даём LLM долгосрочную память». Конкурировать нужно на тезисе **«мы являемся нейтральной, проверяемой, переносимой и политически контролируемой системой записи AI-memory, не принадлежащей модели»**. citeturn240674view7turn240674view8turn240674view9turn240674view6

Моя оценка наиболее защищаемого набора для маленькой команды без бюджета на foundation-model compute:

**open memory schema + portability → benchmark/eval stewardship → policy/firewall → immutable provenance/audit → model neutrality → local/BYOC → developer ecosystem.**

Это ближе к сочетанию **Hugging Face + LangChain + Supabase + W&B**, чем к ещё одной vector DB.

## Какие рвы действительно работали в 2024–2026

Ниже «выручка» означает именно то, что сообщил источник. Я не приравниваю ARR, recurring revenue и annualised run-rate к GAAP revenue. Если retention публично не раскрыт, это помечено как **NR**, а не реконструируется из косвенных данных.

| Тип рва | Компании и наблюдаемые данные | Что произошло после появления близкой функции у lab | Оценка силы |
|---|---|---|---|
| **Данные / production-feedback flywheel** | **Cursor:** >$100M recurring revenue 16.01.2025; >$1B annualised revenue 13.11.2025; Series D $2.3B @ $29.3B post-money. **ElevenLabs:** >$500M ARR к маю 2026; Series D $500M @ $11B; >$330–350M ARR на конец 2025. **Glean:** $300M ARR 28.05.2026, с $100M за 15 месяцев. Retention: NR для всех трёх. citeturn296927search2turn240674view10turn240674view15turn201785search2turn240674view11 | Claude Code/Codex/Jules не обнулили Cursor; generic enterprise copilots не остановили Glean; model vendors предлагают speech models, но ElevenLabs продолжила ускоряться. **Гипотеза:** ценность возникает из production traces + workflow feedback, а не просто train set. | **85/100** |
| **Встроенность в workflow** | **Cursor:** IDE/editor itself; >$1B annualised revenue. **Harvey:** $550M round @ $15.5B 09.09.2026; 80% Am Law 100 по заявлению компании. **Sierra:** >$150M ARR 06.02.2026; позже компания сообщала >$400M ARR к октябрю 2026. Retention: публично NR. citeturn240674view10turn240674view12turn240674view13 | Labs умеют coding/legal/customer-service reasoning, но workflow owner остаётся посредником между моделью, enterprise data и action layer. Cursor — наиболее чистый natural experiment. | **93/100** |
| **Дистрибуция** | **Hugging Face:** 13M users в 2025; >3M public models и >1M datasets осенью 2026. **Supabase:** почти 10M developers к июню 2026; DB launches +600% YoY. **Perplexity:** независимые сообщения — >$750M annualised revenue к августу 2026 после запуска ChatGPT Search и Google AI Mode. citeturn296927search1turn296927search0turn240674view16turn484441search6turn484441search7turn484441search9 | ChatGPT Search появился 31.10.2024, Google AI Mode — 2025; Perplexity продолжила расти. Supabase прямо пишет, что Claude Code и Codex **ускорили**, а не разрушили её рост. citeturn484441search7turn484441search9turn240674view16 | **88/100** |
| **Стандарт / протокол / developer primitive** | **LangChain:** >1M developers ecosystem к 2025; Series B $125M @ $1.25B, затем Series C $300M @ $3B в ноябре 2026; >7,000 orgs use LangSmith. **Hugging Face:** фактически центральный registry open models/datasets. **Supabase/Postgres:** почти 10M developers. citeturn296927search3turn240674view14turn296927search0turn240674view16 | Labs постоянно выпускают собственные SDK/agent frameworks. Но neutral abstraction survives, если она остаётся cross-model и превращается в coordination surface. MCP — пример того, что protocol layer может стать стратегичнее отдельной реализации. | **92/100** |
| **Compliance / trust / governance** | **Glean:** $300M ARR; enterprise context с permissions. **Harvey:** 80% Am Law 100; $15.5B valuation. **Patronus:** $50M Series B 2026; компания заявляет >15× revenue growth за год, абсолютный revenue не опубликован. citeturn240674view11turn240674view12turn240674view19 | Labs улучшают enterprise controls, но regulated buyers всё равно покупают независимые policy/eval/security layers. Security vendors также активно приобретаются incumbents: Lakera была куплена Check Point. citeturn240674view18 | **91/100** |
| **Сеть / community** | **Hugging Face:** >3M models, >1M datasets, 1.5M Spaces; 3.8B all-time dataset downloads к 2026. **LangChain:** уже в апреле 2023 имел 20k GitHub stars, 10k Discord members и >350 contributors; к 2025 ecosystem >1M developers. **Chroma:** перед сделкой с Replit — ~6M OSS downloads/month и ~30k GitHub stars. citeturn296927search0turn296927search4turn296927search3turn240674view17 | Lab SDK может копировать функцию, но не мгновенно копирует contributors, integrations, package dependency graph и accumulated tutorials. Chroma, однако, показывает предел: community может дать стратегическую ценность, но не гарантирует самостоятельную долгосрочную компанию. | **86/100** |
| **Vertical system-of-record / state** | **Harvey:** legal workflows, 80% Am Law 100. **Sierra:** customer-agent relationships + action workflows, >$150M ARR Feb-2026. **Glean:** enterprise knowledge/context layer, $300M ARR May-2026. citeturn240674view12turn240674view13turn240674view11 | Если startup хранит не только prompt, а **authoritative state, permissions, history, approvals и outcomes**, lab становится interchangeable inference supplier. Это наиболее релевантная аналогия для user-owned memory. | **95/100** |
| **Скорость исполнения** | **Cursor:** $100M recurring → >$1B annualised менее чем за год. **ElevenLabs:** $350M ARR конец-2025 → >$500M за первые четыре месяца 2026. **Supabase:** developer base >2× за восемь месяцев и DB launches +600% YoY. citeturn296927search2turn240674view10turn240674view15turn240674view16 | Скорость помогает пережить feature-copying, но **сама по себе не является долговременным moat**. Она ценна только как механизм быстрее занять distribution/workflow/standard. | **55/100 как moat; 95/100 как meta-capability** |

### Что здесь является фактом, а что выводом

**Факт:** Cursor не был убит Claude Code/Codex/Jules и продолжил резко увеличивать annualised revenue после их запуска. citeturn484441search1turn484441search0turn484441search2turn484441search5

**Гипотеза:** причина — workflow ownership, UX, enterprise switching costs и model neutrality. Ни Cursor, ни независимый источник не публиковали counterfactual «без этих факторов нас бы убили».

**Факт:** Supabase прямо сообщила, что её рост ускоряется по мере распространения Claude Code и Codex; >60% новых БД создаются каким-либо AI tool. citeturn240674view16

**Вывод:** хороший infrastructure moat может быть **комплементом** к frontier models: улучшение labs увеличивает его TAM.

**Факт:** Chroma в октябре 2026 подписала соглашение о присоединении к Replit; OSS Chroma продолжила существовать. citeturn240674view17

**Вывод:** vector retrieval как самостоятельный слой оказался заметно менее защищаемым, чем context ownership выше по стеку. Сделка сама по себе не доказывает, что vector DB category «умерла», но это серьёзный сигнал commoditisation.

## Рынок памяти AI/agents

### Карта основных игроков

| Игрок | Факты на 12.12.2026 | Чем защищается | Моё мнение о moat |
|---|---|---|---|
| **Mem0** — https://mem0.ai | $24M совокупно Seed + Series A, объявлено 28.10.2025; 41k GitHub stars, 14M Python downloads; API calls 35M Q1 → 186M Q3 2025; AWS выбрала Mem0 memory provider для своего Agent SDK, по заявлению Mem0. citeturn240674view0 | OSS distribution, SDK integrations, AWS channel, benchmark marketing, production usage. | **70/100.** Сильный distribution moat; слабее как fundamental technical moat. Basic memory extraction/retrieval легко копируется. |
| **Zep / Graphiti** — https://www.getzep.com | Graphiti — OSS temporal knowledge graph; Zep заявляет 94.7% LoCoMo / 90.2% LongMemEval, sub-200ms retrieval, SOC2/HIPAA/BYOC. YC W24; достоверная величина финансирования публично неоднозначна: YC указывает компанию, агрегаторы расходятся от $500k до ~$2.3M. citeturn240674view1turn512853search0turn512853search3 | Temporal graph schema, provenance, enterprise governance, Graphiti community. | **76/100.** Лучше защищён, если Context Graph становится enterprise state layer, а не только retrieval library. |
| **Letta / бывший MemGPT** — https://www.letta.com | $10M seed, сентябрь 2024; Berkeley spinout. MemGPT был переименован/интегрирован в Letta как broader stateful-agent framework. Model-agnostic. citeturn240674view2turn418065search7 | Academic provenance, self-editing memory architecture, stateful agent runtime, research leadership. | **74/100.** Сильная intellectual/community position; риск — agent runtime становится crowded. |
| **Cognee** — https://www.cognee.ai | $7.5M seed 19.02.2026; 34k GitHub stars на момент просмотренной страницы; компания заявляет рост pipeline runs ~2k → >1M в 2025. citeturn240674view3 | OSS, knowledge graph + relational/vector unification, local/edge roadmap, connectors. | **67/100.** Хороший OSS flywheel, но architecture partially replicable. |
| **Supermemory** — https://supermemory.ai | $3M funding в октябре 2025; компания заявляет >100k организаций, tens of millions end users и >1T tokens/month. Consumer «second brain» продукт был закрыт; engine/API стал основным продуктом. citeturn240674view4 | API + plugins + MCP, cross-model memory, compliance, distribution through end-user tools. | **68/100.** Usage is impressive if claims hold; moat зависит от portability/network effects, а не recall algorithm. |
| **LangMem / LangChain** — https://www.langchain.com/langmem | LangMem SDK выпущен 18.02.2025; storage-agnostic и framework-agnostic core, native LangGraph integration. LangChain Series C $300M @ $3B, 13.11.2026; >7k orgs use LangSmith. citeturn240674view5turn240674view14 | Existing LangChain/LangGraph distribution, observability + eval + runtime bundle. | **82/100 как ecosystem moat; ~45/100 у LangMem отдельно.** |
| **Hindsight** — https://hindsight.ai | Vectorize переименована в Hindsight 01.12.2026; OSS memory project заявляет >60k GitHub stars; собственные benchmark pages сообщают >90% на LongMemEval и лидерство на нескольких memory benchmark datasets. citeturn578295search27turn578295search5 | OSS velocity, benchmarks, explicit retain/recall/reflect abstraction, self-host. | **75/100**, но benchmark numbers — vendor-reported; независимая устойчивость ещё не доказана. |
| **Honcho / Plastic Labs** — https://honcho.dev | Portable cross-tool user memory / theory-of-mind positioning; публичный сайт активен. Достоверную сумму текущего раунда из первичного источника в этом исследовании подтвердить не удалось. citeturn578295search13turn578295search47 | Portable identity/user model across assistants. | **66/100.** Стратегически очень близко к вашей portability thesis. |
| **MemMachine / MemVerge** — https://memmachine.ai | Open-source, model-agnostic memory layer; сочетает vector/graph и private/on-prem deployment. citeturn578295search30 | Enterprise/private deployment, model neutrality. | **62/100.** Хорошее enterprise positioning, но пока мало evidence сетевого эффекта. |
| **Memobase** — https://memobase.ai | Portable private memory vault; интеграция с Claude/MCP; публичного подтверждённого venture funding в найденных данных нет. citeturn578295search21turn578295search25 | User-owned vault / portability. | **57/100.** Концептуально близко, но moat пока скорее thesis, чем доказанный distribution. |
| **OpenAI Memory** — https://openai.com/index/chatgpt-memory-dreaming/ | Saved memory с 2024; использование chat history расширено в 2025; в июне 2026 OpenAI описала новую compute-efficient dreaming architecture. citeturn240674view7 | Hundreds of millions of users, first-party transcripts, model integration. | **95/100 внутри ChatGPT; низкая нейтральность.** |
| **Claude memory / auto-memory** — https://www.anthropic.com/research/components-of-agent-memory | Anthropic описывает hierarchical agent memory, persistent notes, transcript-backed dreaming и auto-memory; Claude Code загружает ограниченный индекс MEMORY.md. citeturn240674view8 | Native model/harness integration. | **90/100 внутри Anthropic ecosystem; слабый portable moat.** |
| **Gemini Memory / Personal Intelligence** — https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/ | В 2026 Google разрешила импортировать memories и full chat history из других AI apps; Gemini также использует personal context из собственных сервисов. citeturn240674view9turn699199search5 | Google account + Gmail/Photos/Search distribution. | **96/100 consumer distribution; низкая vendor neutrality.** |
| **MCP official memory server** — https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md | Reference memory server использует persistent graph/file и может работать локально/HTTP; это primitive/reference implementation, не полноценная enterprise memory system. citeturn240674view6 | Protocol ubiquity. | **Не компания.** Очень важная commoditisation force для basic memory storage. |

### Что уже «умерло» или было абсорбировано

**MemGPT как отдельный продуктовый бренд** фактически закончился: Letta в сентябре 2024 объяснила, что MemGPT остаётся названием исходной architectural pattern, а framework/company product становится Letta. Это не failure технологии; это consolidation/renaming. citeturn418065search7

**Supermemory consumer second-brain app** был закрыт; компания прямо пишет, что consumer app retired, а memory engine стал продуктом. Это полезный сигнал: consumer personal-memory UX без сильной distribution loop оказался менее привлекательным, чем infrastructure API. citeturn240674view4

**Chroma как независимая компания** перестаёт существовать независимо после соглашения о присоединении к Replit в октябре 2026 года; OSS остаётся. Это скорее стратегическая консолидация context stack, чем смерть технологии. citeturn240674view17

**Lakera как независимый AI-security startup** была приобретена Check Point в 2025 году. Это положительный сигнал для memory-firewall thesis: security/policy layer оказался настолько стратегическим, что его купил security incumbent. citeturn240674view18turn578295search0

Для Mem0, Zep, Letta, Cognee, LangMem, Hindsight, Honcho и MemMachine я **не нашёл подтверждений прекращения деятельности** на дату среза.

### Самый важный structural threat

Labs уже наступают не только на storage, но и на **memory-management intelligence**. OpenAI использует background synthesis/dreaming; Anthropic отдельно исследует consolidation, correction и promotion memories; Gemini переносит память между ассистентами. Поэтому extraction, summarisation, temporal ranking и «what to remember» постепенно становятся model capability. citeturn240674view7turn240674view8turn240674view9

Отсюда гипотеза: **defensible memory company должна владеть policy + identity + provenance + portability, а не только retrieval.**

## Ближайшие аналоги Palo Alto AI Research Lab

### Методика оценки moat 0–100

Это не valuation score и не вероятность успеха. Балл состоит из пяти равновесных компонент по 20 пунктов:

**Portability/neutrality** — работает ли слой независимо от OpenAI/Anthropic/Google; **state/data gravity** — накапливает ли уникальное состояние, перенос которого болезнен; **standard/ecosystem power** — integrations, OSS/community/protocol adoption; **trust/governance** — local/BYOC, provenance, security, policy, audit; **benchmark/learning flywheel** — public evals, production traces и способность превращать usage в улучшение.

Неопределённость типично **±7–12 пунктов** для private startups, потому что revenue, retention и enterprise deployments редко аудированы публично.

| Компания / проект | URL | Стадия на срез | Почему похож | Moat |
|---|---|---|---|---:|
| **Mem0** | https://mem0.ai | Series A / $24M Seed+A disclosed | neutral memory API + OSS + SDK ecosystem | **70 ±8** |
| **Zep / Graphiti** | https://www.getzep.com | YC-backed private; размер funding неоднозначен | temporal schema, provenance, graph, BYOC | **76 ±9** |
| **Letta** | https://www.letta.com | Seed $10M disclosed | model-neutral stateful agents + research | **74 ±9** |
| **Cognee** | https://www.cognee.ai | Seed $7.5M | OSS memory graph, edge/local roadmap | **67 ±10** |
| **Supermemory** | https://supermemory.ai | Seed ~$3M disclosed | portable memory, MCP, model-neutral | **68 ±10** |
| **Hindsight** | https://hindsight.ai | private / OSS; exact latest funding not verified here | open memory system + benchmark stewardship | **75 ±11** |
| **Honcho** | https://honcho.dev | early-stage private; latest round not primary-verified | portable user model across AIs | **66 ±12** |
| **MemMachine** | https://memmachine.ai | product incubated by MemVerge | model-neutral, on-prem/private memory | **62 ±10** |
| **Memobase** | https://memobase.ai | bootstrapped/undisclosed based on public data found | private portable user-memory vault | **57 ±12** |
| **LangChain / LangMem** | https://www.langchain.com | Series C $300M @ $3B | neutral framework + memory + eval/runtime | **88 ±6** |
| **Chroma** | https://www.trychroma.com | acquired/joining Replit, Oct-2026 | open context store + huge developer distribution | **71 ±6 pre-acquisition** |
| **Pinecone** | https://www.pinecone.io | Series B $100M disclosed historically | model-neutral persistent retrieval/context | **64 ±8** |
| **Hugging Face** | https://huggingface.co | late-stage/private; acquisition reports existed in 2026 | neutral registry/standard/community steward | **94 ±5** |
| **Supabase** | https://supabase.com | Series F $500M @ $10B pre-money | open schema + local/self-host + neutral infra | **91 ±5** |
| **Weights & Biases** | https://wandb.ai | acquired by CoreWeave in 2025 | independent eval/observability system of record | **86 ±6 pre-acquisition** |
| **Patronus AI** | https://www.patronus.ai | Series B $50M 2026 | benchmark/evals/reliability steward | **79 ±8** |
| **Galileo** | https://galileo.ai | Series B $45M disclosed | independent evaluation/observability | **73 ±9** |
| **Braintrust** | https://www.braintrust.dev | venture-backed private | eval datasets + traces + model neutrality | **77 ±9** |
| **Lakera** | https://www.lakera.ai | acquired by Check Point | AI firewall/runtime enforcement | **82 ±6 pre-acquisition** |
| **MCP memory server** | https://github.com/modelcontextprotocol/servers/tree/main/src/memory | open protocol reference, not startup | open interoperable memory primitive | **90 protocol influence / 20 product moat** |
| **LangGraph** | https://www.langchain.com/langgraph | LangChain product | persistent state + model-neutral orchestration | **84 ±7** |
| **Graphiti** | https://github.com/getzep/graphiti | OSS project under Zep | open temporal memory schema | **81 ecosystem / 45 monetisation moat** |
| **OpenAI memory** | https://openai.com/index/chatgpt-memory-dreaming/ | first-party lab product | user memory + synthesis + provenance UI | **95 captive / 25 neutral** |
| **Anthropic agent memory** | https://www.anthropic.com/research/components-of-agent-memory | first-party lab capability | hierarchical/dreaming memory | **92 captive / 25 neutral** |
| **Gemini memory** | https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/ | first-party lab product | portable import + Google personal context | **96 captive / 30 neutral** |

Фактические стадии и disclosed rounds для Mem0, Letta, Cognee, Supermemory, LangChain, Patronus, Galileo, Supabase, Pinecone и acquisitions Chroma/Lakera подтверждаются источниками, приведёнными выше. Для ранних компаний без primary funding announcement я сознательно не создаю фиктивные суммы. citeturn240674view0turn240674view2turn240674view3turn240674view4turn240674view14turn240674view19turn578295search4turn240674view16turn201785search5turn240674view17turn240674view18

### Где ваша потенциальная позиция действительно отличается

У большинства memory vendors продуктовая единица — **«memory retrieval service»**. У вашей описанной архитектуры есть возможность выбрать другую единицу: **«user-governed memory authority»**.

Если сделать это последовательно, ваша система отвечает не на вопрос «что агент помнит?», а на шесть более ценных вопросов:

1. **Кто имеет право записать это в память?**
2. **На основании какого первичного события память появилась?**
3. **Какую версию памяти видел конкретный агент при конкретном решении?**
4. **Какая модель/агент имеет право прочитать конкретное поле?**
5. **Как память переносится между OpenAI, Claude, Gemini и local model без потери semantics?**
6. **Можем ли мы публично измерить corruption, stale-memory, poisoning, over-retention и cross-agent leakage?**

Это уже гораздо ближе к **identity/IAM + database schema + firewall + test authority**, чем к RAG.

## Что строить маленькой команде без капитала на compute

### Исторические паттерны

**Hugging Face** сначала захватил coordination surface открытого ML: registry, libraries, models, datasets, Spaces. Осенью 2026 Hub содержал >3M public models, >1M datasets и ~1.5M Spaces. Скопировать inference API можно; скопировать глобальный graph artefacts, contributors и ссылки из миллионов репозиториев намного сложнее. citeturn296927search0

**LangChain** начинался как маленький OSS package без компании. К апрелю 2023 он уже имел >20k GitHub stars, 10k Discord members и >350 contributors; затем monetisation сместилась выше в стек — LangSmith/evals/runtime/governance. В 2026 компания подняла $300M Series C при $3B valuation и сообщила о >7k организаций на LangSmith. Правильный урок — не «делайте framework», а **отдайте commodity primitive бесплатно, монетизируйте operational control plane**. citeturn296927search4turn240674view14

**Supabase** использовал Postgres как существующий открытый стандарт, вместо попытки создать proprietary database semantics. К июню 2026 почти 10M developers использовали платформу, а AI coding tools стали фактически бесплатным acquisition channel. citeturn240674view16

**Chroma** очень быстро стала дефолтным embedding/vector primitive: уже через первые недели 2023 сообщала о 35k Python downloads/month, позже OSS достиг миллионов загрузок в месяц. Но к 2026 Chroma вошла в Replit. Урок: **developer adoption без ownership более высокого-level state/workflow может создать ценность, но не обязательно независимый moat**. citeturn296927search7turn240674view17

**Weights & Biases** закрепилась непосредственно в ML workflow — experiment history. В 2023 компания сообщала о >700k users, интеграции в 20k repositories и почти 300M tracked ML experiment hours; OpenAI называла себя первым клиентом. Затем W&B была приобретена CoreWeave в 2025. Это хороший прецедент для идеи, что **history + observability + reproducibility** ценнее очередного model wrapper. citeturn296927search10turn899453search7

**Cursor** показывает другой путь: не строить foundation model, а владеть рабочей поверхностью и быстро выбирать/комбинировать лучшие доступные модели. Labs стали прямыми конкурентами, но компания всё равно продолжила расти. citeturn484441search1turn484441search0turn240674view10

### Приоритет рвов для Palo Alto AI Research Lab

Моя рекомендуемая последовательность:

**Первый ров — открытый стандарт памяти.** Не «наш JSON формат», а versioned canonical schema с explicit provenance, validity interval, confidence, source pointers, retention policy, read/write ACL, conflict semantics и cryptographic content IDs. Лицензия должна позволять конкурентам использовать схему без вашего сервера. Парадоксально, именно это увеличивает шанс стать стандартом.

**Второй ров — benchmark authority.** Не оптимизировать один LoCoMo score. Letta уже показала, что простой filesystem может набрать 74% на LoCoMo, ставя под вопрос полезность retrieval-only benchmarks; vendors публикуют несовместимые результаты. citeturn396090search5turn396090search2turn396090search6 Ваш шанс — benchmark **failure modes**, а не просто QA recall:

- stale-memory use;
- contradicting-memory resolution;
- malicious memory injection;
- source deletion propagation;
- cross-user leakage;
- policy override;
- portability fidelity;
- model-switch consistency;
- false remembering;
- right-to-forget correctness;
- audit reproducibility;
- poisoned MCP/tool output persistence.

**Третий ров — memory firewall.** Read/write policy engine перед memory store. Каждая write операция получает principal, source, model, trust class и requested TTL; каждая read — purpose, agent identity, scope и policy decision. Это трудно для lab встроить нейтрально, потому что neutral firewall должен контролировать **саму lab**.

**Четвёртый ров — immutable provenance/event log.** Не хранить только current memory object. Хранить event sourcing: assertion → update → contradiction → revoke → derived memory. Тогда память становится system-of-record.

**Пятый ров — portability.** Одной командой экспортировать user state из ChatGPT/Gemini/Claude/Letta/Mem0 в canonical schema, показать semantic diff и обратно сформировать provider-specific representation. Google уже сделала memory import из конкурентов, что подтверждает наличие пользовательской потребности, но её реализация остаётся Gemini-centric. citeturn240674view9

### Первые тридцать дней

| Период | Что выпустить | Почему это создаёт moat |
|---|---|---|
| **Дни 1–3** | `OpenMemorySchema v0.1`: JSON Schema + protobuf/TypeScript/Python types. Поля: subject, predicate, object/value, valid_from/to, observed_at, source, writer, confidence, sensitivity, retention, ACL, supersedes, signature/hash. | Создаёт semantic coordination point до продукта. |
| **Дни 4–7** | Apache-2/MIT reference implementation: SQLite/local filesystem, deterministic import/export, append-only event log. | Local-first и no-cloud dependency отделяют вас от hosted memory APIs. |
| **Дни 8–10** | Importers: ChatGPT export, Claude memory/MEMORY.md, Gemini export/import representation, Mem0, Zep/Graphiti, plain MCP memory. | Portability wedge; каждый импортёр одновременно является acquisition channel. |
| **Дни 11–14** | `memory-firewall`: allow/deny/redact/quarantine rules; policy-as-code; separate read/write principals. | Security/control plane значительно труднее commoditise, чем retrieval. |
| **Дни 15–18** | Public benchmark repo **Memory Reliability Benchmark (MRB)** с 100–200 adversarial cases и fully reproducible harness. | Начинаете владеть определением «хорошей памяти». |
| **Дни 19–21** | Запустить публичный leaderboard для Mem0, Zep, Letta, Cognee, Supermemory, Hindsight, LangMem, raw MCP/file baseline и full-context baseline. | Vendor-neutral benchmark = distribution + data flywheel. |
| **Дни 22–24** | MCP server + Claude Code plugin + Cursor extension + OpenAI-compatible API. | Встраивает вас в существующие workflow вместо создания собственного ассистента. |
| **Дни 25–27** | Signed provenance: каждый memory object получает origin chain; UI показывает «почему агент это знает». | Trust moat + future compliance primitive. |
| **Дни 28–30** | Публичный `memorybench.org`/registry: версии схемы, conformance tests, CVE-подобный реестр memory failures, badges `OMS-compatible`, `MRB-tested`. | Превращает компанию из vendor в steward экосистемы. |

Критический продуктовый выбор: **не делать свой proprietary memory database обязательным**. Дайте пользователю хранить данные в SQLite/Postgres/S3/local filesystem/Graphiti и монетизируйте sync, policy, fleet governance, compliance evidence, enterprise connectors и hosted benchmark/control plane. Это повторяет лучшие стороны Supabase/LangChain/W&B: открытый primitive + коммерческий operational layer. citeturn296927search3turn240674view16turn296927search10

Гипотеза с высокой уверенностью: если Palo Alto AI Research Lab получит репутацию **нейтрального арбитра качества памяти**, lab products будут не только конкурентами, но и объектами вашего benchmark. Это более сильная позиция, чем пытаться на несколько процентов обыграть Mem0/Zep на очередном recall benchmark.

## Журнал исследования

Ниже перечислены **только запросы, реально отправленные через web search в ходе этого исследования**. Формулировки сохранены по существу.

Поисковые запросы:

- `site:openai.com memory ChatGPT saved memories 2026 OpenAI memory agents`
- `site:anthropic.com memory Claude 2026 memory agents MCP memory`
- `site:blog.google Gemini memory personalization 2026 AI memory`
- `AI startup ARR 2025 Cursor Harvey Glean Sierra Decagon funding retention`
- `Mem0 funding Series A 2025 official blog memory AI agents`
- `Zep funding Series A 2025 official memory agents Graphiti`
- `Letta funding 2024 2025 official blog MemGPT`
- `Cognee funding official 2025 AI memory`
- `Supermemory funding official 2025 AI memory`
- `LangMem LangChain memory agents official`
- `MCP memory server official model context protocol memory server`
- `site:github.com modelcontextprotocol servers memory official`
- `"Zep" funding Root Ventures Y Combinator memory AI 2024 2025`
- `site:getzep.com raised funding Zep`
- `site:techcrunch.com Zep AI memory funding`
- `site:crunchbase.com Zep AI funding memory`
- `Mem0 benchmark LoCoMo official 2025`
- `Letta benchmark memory official 2025 2026 LoCoMo`
- `Supermemory benchmark memory agents 2026`
- `Cognee benchmark memory agents 2026`
- `site:cursor.com blog Series D $900M ARR 2025 2026 Cursor revenue`
- `site:glean.com press release ARR funding 2026 $300 million`
- `site:harvey.ai funding ARR 2026 legal AI official`
- `site:sierra.ai funding ARR 2026 official`
- `site:perplexity.ai funding revenue 2026 official blog`
- `site:langchain.com funding 2025 valuation official`
- `site:wandb.ai funding revenue 2025 Weights Biases official`
- `site:huggingface.co blog funding revenue 2025 2026`
- `OpenAI Codex launched May 2025 official coding agent`
- `Anthropic Claude Code launch February 2025 official`
- `Google Jules coding agent launch 2025 official`
- `Cursor ARR after Claude Code Codex 2026 $2 billion Bloomberg`
- `Perplexity revenue ARR 2026 funding 2025 2026 Reuters`
- `OpenAI ChatGPT search launch official 2024`
- `Google AI Mode launch 2025 official`
- `Replit ARR 2026 funding official blog revenue`
- `ElevenLabs ARR 2026 funding official blog`
- `Abridge ARR 2026 funding official`
- `OpenEvidence funding 2026 revenue official`
- `Pinecone funding revenue 2025 2026 official blog`
- `Chroma funding 2025 2026 official blog`
- `Supabase funding ARR 2025 2026 official blog`
- `Hugging Face funding 2026 revenue Reuters`
- `agent memory startup Hindsight AI funding 2026`
- `Honcho AI memory funding 2026`
- `MemMachine AI memory funding 2026`
- `Memobase AI memory funding 2026`
- `Patronus AI funding 2025 evals`
- `Braintrust AI funding 2025 eval platform`
- `Galileo AI evaluation funding 2025`
- `Lakera AI acquired 2025 2026 security`
- `site:huggingface.co blog community 1 million models datasets developers 2025 2026`
- `site:cursor.com blog 100m recurring revenue January 2025 series B`
- `site:langchain.com blog github stars community 2023 2024 2025 funding`
- `site:supabase.com blog growth developers series A B C D E F`
- `site:trychroma.com blog funding Series A 2023 2024 ChromaDB stars downloads`
- `site:wandb.ai blog funding $50M $200M valuation users teams 2021 2022`

Реально открытые страницы через `open()`:

- https://mem0.ai/series-a
- https://www.getzep.com/platform/graphiti/
- https://www.prnewswire.com/news-releases/berkeley-ai-research-lab-spinout-letta-raises-10m-seed-financing-led-by-felicis-to-build-ai-with-memory-302257004.html
- https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed
- https://supermemory.ai/about/
- https://www.langchain.com/blog/langmem-sdk-launch
- https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md
- https://openai.com/index/chatgpt-memory-dreaming/
- https://www.anthropic.com/research/components-of-agent-memory
- https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/
- https://cursor.com/blog/series-d
- https://www.glean.com/press/glean-surpasses-300m-arr-unrivaled-enterprise-context-fuels-ai-adoption
- https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence
- https://sierra.ai/blog/corporate
- https://www.langchain.com/blog/series-c
- https://elevenlabs.io/blog/500m-arr-and-new-investors
- https://supabase.com/blog/series-f
- https://www.trychroma.com/blog/chroma-joins-replit/
- https://www.checkpoint.com/press-releases/check-point-acquires-lakera-to-deliver-end-to-end-ai-security-for-enterprises/
- https://www.prnewswire.com/news-releases/patronus-ai-raises-50-million-series-b-and-unveils-first-digital-world-models-for-ai-agent-training-and-simulation-302811248.html

Дополнительные поисковые результаты, использованные как источники без отдельного `open()` шага, включали официальные страницы Cursor Series B, Hugging Face State of Open Source 2026, Supabase Series B, Chroma Seed, W&B funding announcement, OpenAI Codex, Anthropic Claude Code, Google Jules, Letta/Chroma/Supermemory research pages и несколько вторичных источников для данных, которых компании публично не раскрывали. В тексте такие случаи либо явно названы вторичными, либо показатель не используется как подтверждённый.

## URLs found in widget_state
https://mem0.ai
https://www.getzep.com
https://www.letta.com
https://www.cognee.ai
https://supermemory.ai
https://www.langchain.com/langmem
https://hindsight.ai
https://honcho.dev
https://memmachine.ai
https://memobase.ai
https://openai.com/index/chatgpt-memory-dreaming/
https://www.anthropic.com/research/components-of-agent-memory
https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/
https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md
https://www.langchain.com
https://www.trychroma.com
https://www.pinecone.io
https://huggingface.co
https://supabase.com
https://wandb.ai
https://www.patronus.ai
https://galileo.ai
https://www.braintrust.dev
https://www.lakera.ai
https://github.com/modelcontextprotocol/servers/tree/main/src/memory
https://www.langchain.com/langgraph
https://github.com/getzep/graphiti
https://mem0.ai/series-a
https://www.getzep.com/platform/graphiti/
https://www.prnewswire.com/news-releases/berkeley-ai-research-lab-spinout-letta-raises-10m-seed-financing-led-by-felicis-to-build-ai-with-memory-302257004.html
https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed
https://supermemory.ai/about/
https://www.langchain.com/blog/langmem-sdk-launch
https://cursor.com/blog/series-d
https://www.glean.com/press/glean-surpasses-300m-arr-unrivaled-enterprise-context-fuels-ai-adoption
https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence
https://sierra.ai/blog/corporate
https://www.langchain.com/blog/series-c
https://elevenlabs.io/blog/500m-arr-and-new-investors
https://supabase.com/blog/series-f
https://www.trychroma.com/blog/chroma-joins-replit/
https://www.checkpoint.com/press-releases/check-point-acquires-lakera-to-deliver-end-to-end-ai-security-for-enterprises/
https://www.prnewswire.com/news-releases/patronus-ai-raises-50-million-series-b-and-unveils-first-digital-world-models-for-ai-agent-training-and-simulation-302811248.html
https://cursor.com/blog/series-d?trk=public_profile__reactions-text
https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026
https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026?utm_source=chatgpt.com
https://www.glean.com/press/glean-surpasses-300m-arr-unrivaled-enterprise-context-fuels-ai-adoption?trk=article-ssr-frontend-pulse_little-text-block
https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence?trk=public_post_comment-text
https://www.langchain.com/blog/series-c?trk=public_post_comment-text
https://cursor.com/blog/series-d?trk=public_profile__reactions-text))
https://images.openai.com/static-rsc-1/-x9WrDHiUuVui6drBYjuE94p6Q8uE2zafpYrtWDhb8WcAC1bJV6kobp4TjFMucdUz5EVEBVEkm89B9u3FnzeDleY-dUTK7oyYEAzeoBhSo0DfuEa0PT4xok_7BepJhIBUCHZEiGt-P85x52UKo2vjg
https://images.openai.com/static-rsc-1/M7o-lYADr4j5h2FKnEPgz-ae71HgY7zzhJlwybC35XUx0mdLCHoX3JxB3JUL1BzpynGSGvgxB49lLSRXEMXerKCneiJzJOipwSHdS8EvTa7RxYqLJDOh-1vYh_rRJxLc28ee4Db1InMx0HyTY-5OaFAlTCqrncv0i4c5djBtNJdep-KrmXe7Ha_bg3ryvz_O
https://images.openai.com/static-rsc-1/Cy2Sk5uYV9vO1jwDJkWhm5Hx3cnu1nAZHhUWMd43TapqcVwCrdjwCb_FXPeEuRIqTL_3LA3UYWj1oOrR2LHVKyMsnRcn_DJNo1JMHBB1hkspDcokgXqO3Wnw98DojU5Nz7eWalvQgx5ebTCFfJw9L4dewdk6wMeJV4JePa9Iz9cDZeIBdycnuCCuqdkIpUK0-hfHgrSueBcKpeF6TiXYDw
https://images.openai.com/static-rsc-1/bC9KibKF9N2ewo22r6n7QgVkf4XKaHrqd9mTcRHVY06ByCt8bavuo67FqM7SwhkGMaT0Xeoln9-QKMAr39nOz1fJGtniHDqjrLcDZsaL3C14O4nTiqIMoSDt2F41QK-QWUvd7BGIUbCDc3gk7fs_ZV3qaB-BRyehT0RuoifFauE
https://images.openai.com/static-rsc-1/ChWU0-JXuMIfE-7epIkfKSKOv6M_VPL2ew8hgP0L1luy9_0CbWxFen3Gbbu-nG_XTWPyrepKPytGKHXyD7pN2K2KWcWa4d_3B6xqbhuak1w
https://images.openai.com/static-rsc-1/uy1Y2fOBK3j_XXUeayV4hLpXvRSn7vSm6epMZLNeEp6JdyTTNJoKVWQ6XR0AMWl7WCQr0Ee_slJPtCIO_dljLkOD_0xW5ESUYXrPR6Fkj3hC1CZ-Tdn2-EZm7M318hI4
https://cursor.com/blog/series-b
https://cursor.com/blog/series-b?utm_source=chatgpt.com
https://jules.google/docs/changelog/2025-05-19
https://jules.google/docs/changelog/2025-05-19?utm_source=chatgpt.com
https://openai.com/index/introducing-codex/
https://openai.com/index/introducing-codex/?utm_source=chatgpt.com
https://techcrunch.com/2026/03/02/cursor-has-reportedly-surpassed-2b-in-annualized-revenue/
https://techcrunch.com/2026/03/02/cursor-has-reportedly-surpassed-2b-in-annualized-revenue/?utm_source=chatgpt.com
https://www.anthropic.com/news/claude-3-7-sonnet
https://www.anthropic.com/news/claude-3-7-sonnet?utm_source=chatgpt.com
https://cursor.com/blog/series-b?utm_source=chatgpt.com))
https://openai.com/index/chatgpt-memory-dreaming/))
https://images.openai.com/static-rsc-1/MmWwICbFG3o1Cu9rCWBcKcS4z9QqyFtw92yRK0rkSBB2r_CQ_vXcN2DicBYdOknQemUy5F9vBnOpJiKp0k2PxRFNNh-7d0w0IpmqKK4MEXI1x-VFu8B9ZeKnzEbAR3b_q1Lyzx4cXLU78hd3SscZJI02UsjOdYBVLP0pH4L2nh3_HCZm4-Kn5Zjm7Ibezvg5wIZ5O6NSziwwqdszK-yccA
https://images.openai.com/static-rsc-1/yF48ibK5zjXOLDG3EZCl6ZobgfqJXOYMB2ICrZsxwJoHJuMuZy845FiU1UsOh2qGBIxK2x8q8lHUeIQyH-ucrXT0ysy2Ra1H59My7cF4K7p2HAs1uf8Jzace9lsHvfxs
https://images.openai.com/static-rsc-1/naDRBRUnLQ08Ya9ehJ5cntULNCHn4gZWJ-HIcmQufge-kLZqWzgidlTpDk5-f1YM79TCffoDZHY_7b62URadJwUY0-d-6tfiJJsvAiw_Ll2_QvBJ1dsoQn51gc7X5Qnr7C2IuCPfCcgAczVkZVN2QzNU-H7-QxDGB21K4GiuqpVBPrvohRCB_lwqgkCB8fkI
https://images.openai.com/static-rsc-1/K8nojnPYFcTsCj77EpUuiq1mMmSEdbgSEQOihP6ivxCtpphv5oQu4VMvU-03fWO8MkayUCEgd1X-g9eYo9-1rmpV31jKK-4beBg4kSGjB5fPu3u_plLHg0vCrHcsON8XWDto3LfJJKRdqpx7FRfwejANCQUgqA6LNll1pqwz7QChyUsQJK-cMLTBF5HxFhPYlQ2CXfQs0lx5XQUztUaEIw
https://elevenlabs.io/blog/series-d
https://elevenlabs.io/blog/series-d?utm_source=chatgpt.com
https://blog.google/products-and-platforms/products/search/google-search-ai-mode-update/
https://blog.google/products-and-platforms/products/search/google-search-ai-mode-update/?utm_source=chatgpt.com
https://huggingface.co/blog/huggingface/state-of-os-hf-spring-2026?trk=article-ssr-frontend-pulse_publishing-image-block
https://huggingface.co/blog/huggingface/state-of-os-hf-spring-2026?trk=article-ssr-frontend-pulse_publishing-image-block&utm_source=chatgpt.com
https://openai.com/index/introducing-chatgpt-search/?trk=public_post_comment-text
https://openai.com/index/introducing-chatgpt-search/?trk=public_post_comment-text&utm_source=chatgpt.com
https://www.investing.com/news/stock-market-news/nvidia-discusses-perplexity-investment-at-30-billionplus-valuation-the-information-reports-4872594?ampMode=1
https://www.investing.com/news/stock-market-news/nvidia-discusses-perplexity-investment-at-30-billionplus-valuation-the-information-reports-4872594?ampMode=1&utm_source=chatgpt.com
https://huggingface.co/blog/huggingface/state-of-os-hf-spring-2026?trk=article-ssr-frontend-pulse_publishing-image-block&utm_source=chatgpt.com))
https://openai.com/index/introducing-chatgpt-search/?trk=public_post_comment-text&utm_source=chatgpt.com))
https://www.langchain.com/blog/three-years-langchain
https://www.langchain.com/blog/three-years-langchain?utm_source=chatgpt.com
https://www.langchain.com/blog/three-years-langchain?utm_source=chatgpt.com))
https://www.glean.com/press/glean-surpasses-300m-arr-unrivaled-enterprise-context-fuels-ai-adoption?trk=article-ssr-frontend-pulse_little-text-block))
https://www.checkpoint.com/press-releases/check-point-acquires-lakera-to-deliver-end-to-end-ai-security-for-enterprises/))
https://images.openai.com/static-rsc-1/0J40oP3wfoOscAh46kaGsWRfmVqU3c_zdbGXNPT1_TmOw2cih7hCtjVczXVJcn_vb3m-BOEvh7w5QDKUr1tTI4yDdcItE8wbeGL8N3Pti4NOjsDtaFxJoKObbSdqvjqc5PIrT06L2aolx8kEOiIicA
https://www.langchain.com/blog/announcing-our-10m-seed-round-led-by-benchmark
https://www.langchain.com/blog/announcing-our-10m-seed-round-led-by-benchmark?utm_source=chatgpt.com
https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026?utm_source=chatgpt.com))
https://images.openai.com/static-rsc-1/xtmTXV_f7JBApUlXqedfLbYBn16gZffyA1Mx0hxb9AIounaIhD7AcDdVVSzThPD-XOUCPI0hj1U0fBYgBEkLWe91ClrBdkFd7eO1yFJ9aPQ
https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence?trk=public_post_comment-text))
https://www.anthropic.com/news/claude-3-7-sonnet?utm_source=chatgpt.com))
https://supabase.com/blog/series-f))
https://www.trychroma.com/blog/chroma-joins-replit/))
https://mem0.ai/series-a))
https://images.openai.com/static-rsc-1/SF954ODNYkVuIvrUDL5xmMzdg34svDmElnuVi-Ny_pNtPFE_AxZvl6m5FFWzsNZOtqODTrGSPfWOAsQdkWtk_CCpMj3-jpKYNz6IDkpXphjQc69RuElo3fiU5-Carr6W
https://crunchy.m-mooga.com/company/zep.html
https://crunchy.m-mooga.com/company/zep.html?utm_source=chatgpt.com
https://www.ycombinator.com/companies/zep-ai
https://www.ycombinator.com/companies/zep-ai?utm_source=chatgpt.com
https://www.getzep.com/platform/graphiti/))
https://images.openai.com/static-rsc-1/-m-QsZrYMAguaXBS8FDH4zOj4XzazyPJmDpMaC3FVD8M7fAcX5QMifV6_4brOt_3B8HzU4zNBinxid0FV23GyA
https://www.letta.com/blog/memgpt-and-letta/
https://www.letta.com/blog/memgpt-and-letta/?utm_source=chatgpt.com
https://www.prnewswire.com/news-releases/berkeley-ai-research-lab-spinout-letta-raises-10m-seed-financing-led-by-felicis-to-build-ai-with-memory-302257004.html))
https://images.openai.com/static-rsc-1/dYFga_XsintbiNxADE3iVPZSlFSvyQ7Dtd5wIFr-AgA8LQx6fwAts73X1wewQSNkIEiGOZFJ5YlYHvjVM5ruMLOssXc-5eXblBR-aBG3EsrDZdMzl_tD0F0GYRUM-YoH
https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed))
https://images.openai.com/static-rsc-1/rybmNGIfCxlbWAkRVNrURvZVVKR_F1_axEntCHH3nD0vbrF9I4T10mUnj83y_ZTY1XAJ-lYq_AuYmCZHYXSxVBzbMJA5Ivt2WQChg7klV2EXDywkTazdUpcc5bBdRJynlMZET7wKupPtAFKsEhTcBmbXMKPuWflWlWRHAorB2BU
https://supermemory.ai/about/))
https://images.openai.com/static-rsc-1/2aP-J5EYQe4AYwLhGbYZi0FN4ZthMe6zZyJKMe7Q73C6NGpWezOhheHVqQeqwkcejNAuCETR3UYe3tYJk7D1gg
https://www.langchain.com/blog/langmem-sdk-launch))
https://images.openai.com/static-rsc-1/DjKofSjlvMwqpCKngxDfX3TWi9wyAn3zgLntSfJ9Oh2SgQB88uW2aLjVS32bfh2vOr5dTq2yG-fGcRmvUWW7p6XY9dJf7Kq2GfZomck0MeNtQAQZWgakwNkWRpXrmqSnBP0B61bsclSa58aN6x5UpPCtWrBCLcmPmJfiPf7ntAY
https://hindsight.ai/blog/vectorize-is-now-hindsight-ai
https://hindsight.ai/blog/vectorize-is-now-hindsight-ai?utm_source=chatgpt.com
https://hindsight.ai/oss/blog/2026/10/13/memlake
https://hindsight.ai/oss/blog/2026/10/13/memlake?utm_source=chatgpt.com
https://hindsight.ai/blog/vectorize-is-now-hindsight-ai?utm_source=chatgpt.com))
https://honcho.dev/
https://honcho.dev/?utm_source=chatgpt.com
https://honcho.dev/ai-memory
https://honcho.dev/ai-memory?utm_source=chatgpt.com
https://honcho.dev/ai-memory?utm_source=chatgpt.com))
https://memmachine.ai/
https://memmachine.ai/?utm_source=chatgpt.com
https://memmachine.ai/?utm_source=chatgpt.com))
https://app.dealroom.co/companies/memobase
https://app.dealroom.co/companies/memobase?utm_source=chatgpt.com
https://memobase.ai/
https://memobase.ai/?utm_source=chatgpt.com
https://memobase.ai/?utm_source=chatgpt.com))
https://www.anthropic.com/research/components-of-agent-memory))
https://blog.google/intl/en-ca/feed/use-past-chats-to-get-more-personalized-responses/
https://blog.google/intl/en-ca/feed/use-past-chats-to-get-more-personalized-responses/?utm_source=chatgpt.com
https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/))
https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md))
https://www.letta.com/blog/memgpt-and-letta/?utm_source=chatgpt.com))
https://www.sec.gov/Archives/edgar/data/1015922/000117891326001932/R11.htm
https://www.sec.gov/Archives/edgar/data/1015922/000117891326001932/R11.htm?utm_source=chatgpt.com
https://www.pinecone.io/newsroom/pinecone-raises-usd100m-in-series-b-funding-to-provide-long-term-memory-for-ai/
https://www.pinecone.io/newsroom/pinecone-raises-usd100m-in-series-b-funding-to-provide-long-term-memory-for-ai/?utm_source=chatgpt.com
https://www.prnewswire.com/news-releases/galileo-raises-45m-series-b-funding-to-bring-evaluation-intelligence-to-generative-ai-teams-everywhere-302276383.html
https://www.prnewswire.com/news-releases/galileo-raises-45m-series-b-funding-to-bring-evaluation-intelligence-to-generative-ai-teams-everywhere-302276383.html?utm_source=chatgpt.com
https://www.langchain.com/blog/announcing-our-10m-seed-round-led-by-benchmark?utm_source=chatgpt.com))
https://www.trychroma.com/blog/seed
https://www.trychroma.com/blog/seed?utm_source=chatgpt.com
https://www.trychroma.com/blog/seed?utm_source=chatgpt.com))
https://wandb.ai/site/company/about-us/
https://wandb.ai/site/company/about-us/?utm_source=chatgpt.com
https://wandb.ai/site/press-release/weights-biases-raises-50-million-round-led-by-daniel-gross-and-nat-friedman-announces-wb-prompts/?q=public+
https://wandb.ai/site/press-release/weights-biases-raises-50-million-round-led-by-daniel-gross-and-nat-friedman-announces-wb-prompts/?q=public+&utm_source=chatgpt.com
https://wandb.ai/site/press-release/weights-biases-raises-50-million-round-led-by-daniel-gross-and-nat-friedman-announces-wb-prompts/?q=public+&utm_source=chatgpt.com))
https://dev.clauneck.workers.dev/topuzas/five-https-www.letta.com/blog/benchmarking-ai-agent-memory/
https://dev.clauneck.workers.dev/topuzas/five-https-www.letta.com/blog/benchmarking-ai-agent-memory/?utm_source=chatgpt.com
https://mem0.ai/research
https://mem0.ai/research?utm_source=chatgpt.com
https://supermemory.ai/research/longmembench/
https://supermemory.ai/research/longmembench/?utm_source=chatgpt.com
https://dev.clauneck.workers.dev/topuzas/five-https-www.letta.com/blog/benchmarking-ai-agent-memory/?utm_source=chatgpt.com))
https://openai.com/index/chatgpt-memory-dreaming/?utm_source=chatgpt.com
https://help.openai.com/en/articles/8590148-memory-in-chatgpt?utm_source=chatgpt.com
https://help.openai.com/en/articles/6825453-chatgpt-release-notes%2525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252523.webm?utm_source=chatgpt.com
https://mem0.ai/series-a?utm_source=chatgpt.com
https://www.getzep.com/platform/graphiti/?utm_source=chatgpt.com
https://www.getzep.com/blog/zep-a-temporal-knowledge-graph-architecture-for-agent-memory/?utm_source=chatgpt.com
https://www.getzep.com/about/?utm_source=chatgpt.com
https://cursor.com/blog/series-d?trk=public_profile__reactions-text&utm_source=chatgpt.com
https://cursor.com/blog/topic/press?utm_source=chatgpt.com
https://replit.com/blog/replit-raises-400-million-dollars?utm_source=chatgpt.com
https://www.sec.gov/Archives/edgar/data/1015922/000117891325003986/R22.htm?utm_source=chatgpt.com
https://www.glean.com/press/glean-surpasses-300m-arr-unrivaled-enterprise-context-fuels-ai-adoption?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com
https://elevenlabs.io/blog/500m-arr-and-new-investors?utm_source=chatgpt.com
https://galileo.ai/blog/announcing-our-series-b?utm_source=chatgpt.com
https://www.crunchbase.com/organization/zep-ai/financial_details?utm_source=chatgpt.com
https://www.crunchbase.com/organization/zep-ai?utm_source=chatgpt.com
https://www.prnewswire.com/news-releases/berkeley-ai-research-lab-spinout-letta-raises-10m-seed-financing-led-by-felicis-to-build-ai-with-memory-302257004.html?utm_source=chatgpt.com
https://www.prnewswire.com/news-releases/patronus-ai-raises-50-million-series-b-and-unveils-first-digital-world-models-for-ai-agent-training-and-simulation-302811248.html?utm_source=chatgpt.com
https://www.prnewswire.com/news-releases/memverge-expands-memmachine-ecosystem-and-ai-memory-system-capabilities-302642918.html?utm_source=chatgpt.com
https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence?trk=public_post_comment-text&utm_source=chatgpt.com
https://www.harvey.ai/blog/harvey-raises-at-dollar11-billion-valuation-to-scale-agents-across-law-firms-and-enterprises?utm_source=chatgpt.com
https://www.checkpoint.com/press-releases/check-point-acquires-lakera-to-deliver-end-to-end-ai-security-for-enterprises/?utm_source=chatgpt.com
https://blog.checkpoint.com/security/check-point-to-acquire-lakera-redefining-security-for-the-ai-era?utm_source=chatgpt.com
https://root.vc/?mod=article_inlineimages%2Fsuperconductive.jpgimages%2Fwildtype.jpgimages%2Foma_fertility.jpgimages%2Fcreator.jpgimages%2Fshaper.jpgimages%2Fprivacy_dynamics.jpgimages%2Fsupertokens.jpgimages%2Fchargelab.jpgimages%2Fiasql.jpgimages%2Fkayhan.jpgimages%2Fdusty.jpgimages%2Finstrumental.jpgimages%2Ftrucklabs.jpgimages%2Fstellar.jpgimages%2Fadept.jpgimages%2Fsuperconductive.jpgimages%2Frighthook.jpgimages%2Fdaily.jpgimages%2Ftrucklabs.jpgimages%2Foma_fertility.jpgimages%2Fnordsense.jpgimages%2Fstellar.jpgimages%2Fcape.jpgimages%2Fthruwave.jpgimages%2Fyasyf.pngimages%2Fdusty.jpgimages%2Fseismic.jpgimages%2Faperture.jpgimages%2Fcady.jpgimages%2Fseam.jpgimages%2Fhash.jpgimages%2Fchargelab.jpgimages%2Ftopologic.jpgimages%2Fsublayer.jpgimages%2Fdeterminate.jpgimages%2Flaelah.pngimages%2Faperture.jpgimages%2Fmeroxa.jpgimages%2Frootvc-square.pngimages%2Fdeterminate.jpgimages%2Fdeterminate.jpg&utm_source=chatgpt.com
https://www.anthropic.com/research/components-of-agent-memory?utm_source=chatgpt.com
https://www.anthropic.com/research/components-of-agent-memory?_bhlid=fcccad41bf4b21d9fd9bec87519dca257fc48a36&utm_source=chatgpt.com
https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed?utm_source=chatgpt.com
https://www.cognee.ai/knowledge-graph-memory-benchmarks?utm_source=chatgpt.com
https://www.cognee.ai/agent-memory-evaluation-datasets-benchmarks?utm_source=chatgpt.com
https://github.com/modelcontextprotocol/servers/blob/main/src/memory/README.md?utm_source=chatgpt.com
https://github.com/mem0ai/mem0/blob/main/docs/core-concepts/memory-evaluation.mdx?utm_source=chatgpt.com
https://github.com/datapace-ai/agent-memory-benchmark/blob/main/results/README.md?utm_source=chatgpt.com
https://github.com/MemTensor/OmniMemEval/blob/main/docs/user_memory/benchmark_results/locomo.md?utm_source=chatgpt.com
https://github.com/collabs-inc/research-notes/blob/main/agent-memory/Honcho.md?utm_source=chatgpt.com
https://github.com/hindsightai/hindsight?utm_source=chatgpt.com
https://github.com/MemMachine/MemMachine?utm_source=chatgpt.com
https://github.com/memodb-io/memobase?utm_source=chatgpt.com
https://sierra.ai/blog/corporate?utm_source=chatgpt.com
https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/?utm_source=chatgpt.com
https://blog.google/innovation-and-ai/models-and-research/google-labs/jules-now-available/?utm_source=chatgpt.com
https://blog.google/innovation-and-ai/models-and-research/google-labs/jules/?utm_source=chatgpt.com
https://blog.google/products-and-platforms/products/search/ai-mode-development/?utm_source=chatgpt.com
https://supabase.com/blog/series-f?utm_source=chatgpt.com
https://supabase.com/blog/supabase-series-f?from_theconsensus=1&utm_source=chatgpt.com
https://supabase.com/blog/supabase-series-b?utm_source=chatgpt.com
https://crunchy.m-mooga.com/company/galileo.html?utm_source=chatgpt.com
https://supermemory.ai/about/?utm_source=chatgpt.com
https://www.letta.com/research/?utm_source=chatgpt.com
https://sacra.com/c/openevidence/?utm_source=chatgpt.com
https://yespress.io/zep-ai?utm_source=chatgpt.com
https://www.langchain.com/blog/langmem-sdk-launch?utm_source=chatgpt.com
https://www.langchain.com/blog/series-b?utm_source=chatgpt.com
https://www.langchain.com/blog/series-c?trk=public_post_comment-text&utm_source=chatgpt.com
https://www.pinecone.io/blog/series-b/?utm_source=chatgpt.com
https://benchmarks.hindsight.ai/benchmarks?utm_source=chatgpt.com
https://hindsight.ai/?utm_source=chatgpt.com
https://hindsight.ai/about?utm_source=chatgpt.com
https://hindsight.ai/oss/blog/2026/06/09/fastest-growing-oss-ai-memory?utm_source=chatgpt.com
https://hindsight.ai/blog/introducing-hindsight-agent-memory-that-works-like-human-memory?utm_source=chatgpt.com
https://hindsight.ai/oss/blog/tags/memory?utm_source=chatgpt.com
https://hindsight.ai/oss/blog/2026/04/22/hindsight-10k-stars?utm_source=chatgpt.com
https://hindsight.ai/pricing?utm_source=chatgpt.com
https://hindsight.ai/blog?utm_source=chatgpt.com
https://talira.ai/orgs/zep?utm_source=chatgpt.com
https://www.trychroma.com/blog/chroma-joins-replit/?utm_source=chatgpt.com
https://www.trychroma.com/?from=20421&utm_source=chatgpt.com
https://millionrounds.com/company/zep-ai?utm_source=chatgpt.com
https://www.aicapitalindex.com/revenue?utm_source=chatgpt.com
https://www.theinformation.com/briefings/exclusive-hugging-face-annualized-revenue-jumps-50-150-million?utm_source=chatgpt.com
https://www.altis.vc/research/company/patronus-ai?utm_source=chatgpt.com
https://vcinfo.io/companies/getzep.com?utm_source=chatgpt.com
https://clinkbill.com/arr-leaderboard/abridge?utm_source=chatgpt.com
https://svtr.ai/en/orgs/patronus-ai?utm_source=chatgpt.com
https://svtr.ai/en/orgs/braintrust?utm_source=chatgpt.com
https://svtr.ai/orgs/patronus-ai?lang=en&utm_source=chatgpt.com
https://www.venturelab.swiss/Lakera?utm_source=chatgpt.com
https://startups.prompt.security/?company=lakera&utm_source=chatgpt.com
https://www.patronus.ai/blog/announcing-our-17-million-series-a?utm_source=chatgpt.com
https://patronus.ai/announcements/patronus-ai-raises-17-million-to-detect-llm-mistakes-at-scale?utm_source=chatgpt.com
https://docs.patronus.ai/docs?utm_source=chatgpt.com
https://trust.lakera.ai/?utm_source=chatgpt.com
https://pitchbook.com/profiles/company/467900-56?utm_source=chatgpt.com
https://www.kuppingercole.com/vendors/lakera?utm_source=chatgpt.com
https://checkableai.com/stack-check/platforms/lakera/?utm_source=chatgpt.com
https://www.tinytechfund.com/company/memverge-inc?utm_source=chatgpt.com
https://dealroom.co/api/marketmap-render?slug=a16z-agent-economy-infra-2026&theme=light&utm_source=chatgpt.com
https://aisecurityinterviews.com/tools/ai-security-vendors?utm_source=chatgpt.com
https://www.linkedin.com/company/lakera-checkpoint?utm_source=chatgpt.com
https://www.linkedin.com/company/memobase-io?utm_source=chatgpt.com
https://vcmaps.com/company/memmachine.ai?utm_source=chatgpt.com
https://www.globenewswire.com/news-release/2026/12/01/3413350/0/en/vectorize-ai-inc-becomes-hindsight-ai-bringing-its-agent-memory-platform-under-a-new-name.html?utm_source=chatgpt.com
https://agentmarketmaps.com/company/patronus-ai?utm_source=chatgpt.com
https://vqv.me/s/lMXM4/?utm_source=chatgpt.com
https://www.scalevp.com/press/galileo-raises-45m-series-b-funding-to-bring-evaluation-intelligence-to-generative-ai-teams-everywhere?utm_source=chatgpt.com
https://vcmarketcap.com/company/patronus-ai?utm_source=chatgpt.com
https://www.braintrust.dev/pricing?utm_source=chatgpt.com
https://www.braintrust.dev/pricing?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com
https://www.trueup.io/co/patronus-ai?utm_source=chatgpt.com
https://honcho.dev/blog/archive/?utm_source=chatgpt.com
https://honcho.dev/agent-memory?utm_source=chatgpt.com
https://www.citi.com/ventures/perspectives/pressrelease/investing-in-galileo.html?utm_source=chatgpt.com
https://autodiscover.tomrochette.com/agents/memory/memmachine/?utm_source=chatgpt.com
https://presentofai.com/spotlight/braintrust.dev?utm_source=chatgpt.com
https://plasticlabs.ai/blog/posts/?utm_source=chatgpt.com
https://plasticlabs.ai/blog/all-posts?utm_source=chatgpt.com
https://www.inven.ai/data/companies/galileo-ai?utm_source=chatgpt.com
https://research.contrary.com/company/braintrust?utm_source=chatgpt.com
https://research.contrary.com/report/braintrust?utm_source=chatgpt.com
https://ebs.publicnow.com/view/899FB937BE78FD023C5C4FF06B351948B7A5E00B?utm_source=chatgpt.com
https://em360tech.com/solution-providers/galileo?utm_source=chatgpt.com
https://autonomousobserver.com/story/memverge-ai-memory-raise?utm_source=chatgpt.com
https://www.ai-360.online/braintrust/?utm_source=chatgpt.com
https://mrpeppersdev.github.io/agent-infrastructure-landscape/systems/patronus-ai--patronus-ai?utm_source=chatgpt.com
https://www.patronus.ai/
https://enterprisedna.co/resources/ai-map/company/patronus/?utm_source=chatgpt.com
https://enterprisedna.co/resources/ai-map/company/galileo/?utm_source=chatgpt.com
https://github.cnmirror.site/akitaonrails/ai-memory/blob/main/docs/research-2026-landscape.md?utm_source=chatgpt.com
https://www.ozercemkelahmet.com/tools/braintrust?utm_source=chatgpt.com
https://www.forbes.com/sites/alexkonrad/2024/10/08/braintrust-ai-evals-raises-36-million-a16z/?utm_source=chatgpt.com
https://earlylaunch.co/startup/memmachine/?utm_source=chatgpt.com
https://venturebeat.com/ai/galileo-launches-agentic-evaluations-to-fix-ai-agent-errors-before-they-cost-you?utm_source=chatgpt.com
https://www.anchorterminal.com/tools/memmachine?utm_source=chatgpt.com
https://atlan.com/know/ai-agent/ai-agent-evals/what-is-braintrust/?utm_source=chatgpt.com
https://aiagentmemory.org/articles/hermes-memory-provider-statistics/?utm_source=chatgpt.com
https://aiagentmemory.org/articles/agent-memory-research-statistics/?utm_source=chatgpt.com
https://venturecapitaltracker.com/startup/galileo-ai?utm_source=chatgpt.com
https://montclareai.com/company/braintrust?utm_source=chatgpt.com
https://www.hpcwire.com/aiwire/2024/10/15/galileo-raises-45m-series-b-to-support-rapid-enterprise-adoption-of-genai/?utm_source=chatgpt.com
https://memobase.ai/docs?utm_source=chatgpt.com
https://memobase.ai/terms/?utm_source=chatgpt.com
https://indexagentica.com/entries/memmachine/?utm_source=chatgpt.com
https://agentstowatch.com/companies/braintrust?utm_source=chatgpt.com
https://memmachine.ai/MemMachine/?utm_source=chatgpt.com
https://raw.githubusercontent.com/MemMachine/MemMachine/main/assets/img/MemMachine_Hero_Banner.png)
https://memmachine.ai/contact/?utm_source=chatgpt.com
https://startuphistory.org/c/galileo.ai?utm_source=chatgpt.com
https://startup-seeker.com/company/memobase~io?utm_source=chatgpt.com
https://www.mnemoverse.com/docs/research/market-landscape?utm_source=chatgpt.com
https://mnemoverse.com/docs/research/market-landscape?utm_source=chatgpt.com
https://www.harness-hub.org/projects/memobase?utm_source=chatgpt.com
https://saasoutpost.com/p/memobase-ai?utm_source=chatgpt.com
https://www.researchgate.net/publication/398720289_Hindsight_is_2020_Building_Agent_Memory_that_Retains_Recalls_and_Reflects?utm_source=chatgpt.com
https://www.biorxiv.org/content/10.64898/2026.06.10.731360v1.full.pdf?utm_source=chatgpt.com#page=3
https://www.biorxiv.org/content/10.64898/2026.08.16.745122v1.full.pdf?utm_source=chatgpt.com#page=13
https://doi.org/10.64898/2026.08.16.745122;
https://link.springer.com/article/10.1007/s40812-026-00401-7?utm_source=chatgpt.com