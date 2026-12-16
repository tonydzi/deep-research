# DR26-12-08-HUB-04-1910 — raw report from gemini

> Unedited output of one model. Our reconciled synthesis is the page one level up.

<!-- DR26-12-08-HUB-04-1910 · leg gemini · https://приватный чат · Deep research, 590983a@ · collected 2026-12-08 -->


# Можно ли отказаться от RAG с помощью графовой базы данных: разбор маркетинга, архитектуры и бенчмарков

- Тезис «с графовой БД можно полностью отказаться от RAG» — маркетинговое упрощение: графовая база данных (например, Neo4j) является слоем хранения и запросов, а RAG — паттерном передачи найденного контекста в LLM, поэтому ответы на базе графа всё равно остаются формой RAG.
- На практике докладчики почти всегда имеют в виду отказ от **наивного векторного RAG** (поиска похожих фрагментов текста), который проигрывает на подсчётах, цепочках связей и проверке актуальности фактов во времени.
- Neo4j начиная с версии 5.11+ (https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval) объединяет векторный индекс, полнотекстовый поиск и обход графа в одном движке, позволяя строить гибридный RAG без отдельной векторной базы данных.
- Независимые замеры показывают пределы графового подхода: в бенчмарке Text2Cypher даже GPT-4o даёт лишь 60,18% точности выполнения (https://arxiv.org/html/2412.18702v1), а в GraphRAG-Bench на поиске фактов графовые методы уступили векторному RAG со счётом 49,3 против 58,8 (https://github.com/awslabs/unified-kg-rag-on-aws/blob/main/docs/design/retrieval-hipporag-raptor.md).
- Практический выбор для бизнеса — гибрид: быстрый векторный поиск за 200–800 мс (инженерная оценка из https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval) для простых вопросов и граф (или GraphRAG) для сложных связей и аналитики при задержке 800 мс–3 с.


## 1. Графовая база данных и RAG: это вообще вещи одного порядка?

Сравнивать графовую базу данных вроде Neo4j и RAG — всё равно что сравнивать «холодильник» и «рецепт ужина». **Графовая база данных** — это инфраструктурный слой хранения и выполнения запросов, где информация представлена не таблицами со строками, а узлами (объектами вроде людей, компаний, сервисов) и направленными связями между ними. **RAG (Retrieval-Augmented Generation)** — это не конкретный продукт и не тип базы данных, а прикладной архитектурный паттерн: перед тем как попросить языковую модель (LLM) сгенерировать ответ, система извлекает релевантный внешний контекст, подставляет его в промпт и тем самым снижает число галлюцинаций модели.   

Когда ваше приложение выполняет точный запрос на языке Cypher в Neo4j и отдаёт полученные записи в LLM для формулировки ответа пользователю, вы всё равно используете RAG — просто в качестве механизма извлечения (Retrieval) выступает графовый запрос, а не поиск по векторам. Более того, сам Neo4j не противопоставляет себя RAG, а позиционирует себя как единую платформу для его построения.   

Начиная с версии Neo4j 5.11+ (https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval) в базу встроен нативный векторный индекс: в одном хранилище лежат узлы графа, связи, полнотекстовый индекс и числовые векторы-эмбеддинги размерностью от 1 до 4096 (https://lucaberton.com/blog/neo4j-vector-index-graphrag/). В релизах 2026 года эта часть активно развивалась: с версии 2026.01 (https://neo4j.com/docs/cypher-manual/current/indexes/search-indexes/vector-indexes/) появился штатный синтаксис SEARCH и фильтрация внутри индекса (включая мульти-лейбл индексы), в 2026.06 добавлена квантизация (сжатие векторов для ускорения поиска), а в 2026.07 — высокоточный квантованный поиск HFQ. Прежние процедуры db.index.vector.* объявлены устаревшими начиная с версии 2026.04 (https://neo4j.com/docs/cypher-manual/current/indexes/search-indexes/vector-indexes/).   

Для команды разработки это означает, что RAG можно реализовать целиком внутри Neo4j тремя способами без отдельной векторной БД (вроде Pinecone или Qdrant):   

- Использовать Neo4j как классическое векторное хранилище (VectorRetriever), находя похожие фрагменты текста по косинусному сходству, которое в Neo4j приводится к шкале от 0 до 1 по формуле (1 + cos) / 2 (https://lucaberton.com/blog/neo4j-vector-index-graphrag/).
- Совмещать векторный старт с графовым обходом в одном Cypher-запросе (VectorCypherRetriever или связка SEARCH с последующим MATCH, где внешний MATCH вокруг SEARCH по правилам синтаксиса привязывает только 1 переменную и не превышает 1 шага, а дальнейший обход выносится в следующие блоки MATCH, согласно https://lucaberton.com/blog/neo4j-vector-index-graphrag/).
- Запускать генерацию ответа с контекстом из путей графа или векторного индекса прямо из базы через процедуру apoc.ml.rag.


## 2. Что такое GraphRAG и как на самом деле работают пять главных подходов

**GraphRAG** — это семейство RAG-архитектур, в которых поверх неструктурированных документов (или вместе с ними) строится граф знаний из сущностей и связей, чтобы на этапе ответа находить не просто похожие по словам абзацы, а связанные факты и сквозные темы всего корпуса. Однако под общим названием «GraphRAG» скрываются пять сильно отличающихся по механике, цене и задачам систем.   

| Система / Фреймворк | Что хранит в индексе | Что делает в момент запроса | Главная сильная сторона | Ключевое ограничение |
| Microsoft GraphRAG | Граф сущностей и связей + иерархия сообществ (Leiden) + LLM-отчёты по сообществам | В Global Search запускает map-reduce по отчётам сообществ; в Local Search берёт соседей сущности и текст; в DRIFT строит подвопросы от отчётов к локальному поиску | Ответы «с высоты птичьего полёта» по всему корпусу текстов | Дорогая индексация (~75% цены — извлечение графа по оценке Microsoft из https://www.getgalaxy.io/articles/knowledge-graphs-enterprise-ai-graphrag) и тяжёлый Global Search |
| Neo4j GraphRAG Python (neo4j-graphrag) | Узлы, связи, текстовые фрагменты, векторные и полнотекстовые индексы в Neo4j | Даёт набор ретриверов: векторный (VectorRetriever), вектор + Cypher (VectorCypherRetriever), гибридный (HybridRetriever) и генератор запросов (Text2CypherRetriever) | Единая продакшн-БД, гибкая маршрутизация под тип вопроса | Качество упирается в чистоту схемы и точность Text2Cypher; нет встроенной глобальной суммаризации корпуса |
| Graphiti / Zep | Инкрементальный би-темпоральный граф памяти (события и факты с временными метками) | Ищет по графу с учётом актуальности во времени и истории изменений, отсекая устаревшие связи | Долговременная память ИИ-агентов при меняющихся фактах | Заточен под память агентов и поток событий, а не под аналитику статичных документов |
| LightRAG | Облегчённый граф сущностей и связей + векторные индексы (без отчётов Leiden) | Извлекает из вопроса ключевые слова двух уровней (сущности и общие темы) и за 1 вызов API (https://www.digitalsense.ai/blog/graphrag-beyond-chunk-retrieval) ищет по векторам графа | На порядки дешевле и быстрее Microsoft GraphRAG на этапе индексации и запроса | Уступает Microsoft GraphRAG на вопросах, требующих глубокого пересказа длинных текстов |
| HippoRAG 2 | Граф знаний, в котором сами текстовые пассажи встроены как узлы графа | Находит стартовые узлы плотным векторным поиском и запускает Personalized PageRank (PPR) по многошаговым связям | Высокая точность на сложных многошаговых цепочках рассуждений | Сложнее в настройке и не заменяет строгую табличную или счётную аналитику |
   **Microsoft GraphRAG** создан для глобального осмысления больших массивов текста, на которых обычный поиск фрагментов не видит общей картины. На этапе индексации документы делятся на фрагменты (TextUnits, по умолчанию 1200 токенов согласно https://www.datastudios.org/post/microsoft-graphrag-indexing-community-summaries-global-search-and-token-costs) и прогоняются через LLM для извлечения сущностей и связей, обычно с дополнительным повторным проходом («gleaning» — по умолчанию 1 дополнительный проход для добора пропущенного согласно https://www.getgalaxy.io/articles/knowledge-graphs-enterprise-ai-graphrag). Далее алгоритм Лейдена (Leiden) разбивает граф на иерархические сообщества, а LLM заранее пишет отчёты по каждому сообществу снизу вверх. В момент вопроса режим **Global Search** перемешивает отчёты выбранного уровня, параллельно генерирует частичные ответы и объединяет самые полезные в итоговую сводку. **Local Search** стартует от конкретной сущности и подтягивает её соседей, отчёты и исходный текст. Позднее Microsoft представила **DRIFT Search** (Dynamic Reasoning and Inference with Flexible Traversal): сначала вопрос сравнивается с топ-K отчётами сообществ (фаза Primer), затем система формирует уточняющие подвопросы и отрабатывает их через варианты Local Search, сочетая ширину глобального индекса и точность локального поиска. Чтобы радикально снизить цену, в исследовательском направлении был предложен **LazyGraphRAG**, который при индексации извлекает именные группы без вызовов LLM и переносит работу модели на этап запроса: по заявлениям самого Microsoft Research, это снижает стоимость индексации примерно до 0,1% от полного GraphRAG, а стоимость глобальных запросов — более чем в 700 раз (https://www.datastudios.org/post/microsoft-graphrag-indexing-community-summaries-global-search-and-token-costs, https://www.getgalaxy.io/articles/knowledge-graphs-enterprise-ai-graphrag), однако это собственные заявления авторов подхода, требующие независимой проверки на ваших данных.   

**Пакет neo4j-graphrag (Python)** — это практическая библиотека ретриверов поверх Neo4j, а не единый алгоритм суммаризации. В её основе лежат четыре главных ретривера и маршрутизатор. VectorRetriever преобразует вопрос в вектор (через OpenAI, SentenceTransformers, Ollama и другие провайдеры), ищет ближайшие узлы в векторном индексе Neo4j и возвращает выбранные свойства (return_properties) с фильтрацией по метаданным. VectorCypherRetriever делает такой же векторный поиск для нахождения стартовых узлов, но сразу выполняет заданный разработчиком Cypher-шаблон (retrieval_query), чтобы подтянуть связанные узлы, договоры, инциденты или соседние фрагменты текста. HybridRetriever объединяет векторный и полнотекстовый (лексический) индексы Neo4j, что критично при поиске артикулов, кодов ошибок и редких имён. Наконец, Text2CypherRetriever передаёт схему графа в LLM, просит её написать Cypher-запрос, исполняет его в Neo4j и возвращает результат в промпт, а ToolsRetriever позволяет языковой модели самой выбрать нужный ретривер под конкретный тип вопроса.   

**Graphiti и Zep** решают задачу устаревания памяти ИИ-агентов (arXiv:2501.13956). Обычный векторный поиск или статичный граф не отличают актуальный факт от устаревшего: если клиент сменил адрес или статус заказа, векторная база найдёт оба упоминания как равнозначно похожие. Открытый движок Graphiti (лицензия Apache-2.0; в независимых обзорах 2025–2026 годов отмечается около 24 000–28 500 звёзд на GitHub: https://mnemoverse.com/docs/library/knowledge-graph-memory-for-agents, https://medium.com/@alanayalag/your-ai-has-amnesia-heres-every-system-built-to-fix-it-ad7dee117a75) строит **би-темпоральный граф знаний**, который лежит в основе коммерческого сервиса Zep. Его двухвременная модель учитывает время актуальности факта в реальности (valid time) и хронологию поступления и обновления сведений в системе. При появлении новой информации Graphiti инкрементально обновляет граф и помечает противоречащие старые связи как утратившие силу без удаления истории, благодаря чему при запросе в LLM попадает только актуальный подграф.   

**LightRAG** (arXiv:2410.05779) создавался как лёгкая альтернатива Microsoft GraphRAG без тяжёлых иерархических отчётов сообществ. При индексации он строит граф сущностей и связей с векторным индексом, а при вопросе применяет **двухуровневый поиск по ключевым словам** (dual-level keyword retrieval): LLM выделяет из запроса как низкоуровневые ключи (конкретные объекты), так и высокоуровневые темы, сопоставляя их с векторами узлов и связей. По отчётам авторов, такой подход укладывается в один вызов API и менее 100 токенов на графовый запрос (https://huggingface.co/datasets/John6666/forum2/raw/main/rag_10m_docs_1.md, https://www.digitalsense.ai/blog/graphrag-beyond-chunk-retrieval), хотя на задачах обобщения целых книг LightRAG уступает Microsoft GraphRAG.   

**HippoRAG 2** (arXiv:2502.14802) вдохновлён ассоциативной памятью гиппокампа и исправляет частую слабость графов знаний — потерю живого контекста при пересказе текста в сухие тройки фактов. В отличие от классических графов, HippoRAG 2 хранит в графе **сами текстовые пассажи как полноправные узлы** наравне с извлечёнными сущностями. В момент вопроса система находит входные узлы плотным семантическим поиском, а затем запускает алгоритм **Personalized PageRank (PPR)** — случайное блуждание по графу с возвратом в стартовые узлы, которое распределяет релевантность через несколько шагов связей и возвращает наиболее обоснованные фрагменты текста.   


## 3. Когда Cypher, Text2Cypher и MCP заменяют векторный RAG, а когда нет

Прямые запросы на языке Cypher (в том числе через Text2CypherRetriever или MCP-сервер mcp-neo4j-cypher) действительно делают векторный поиск лишним в задачах, где данные строго структурированы и ответы требуют точной логики, а не приблизительного сходства текстов.   

Официальный сервер mcp-neo4j-cypher предоставляет ИИ-агенту инструменты вроде get_neo4j_schema для чтения типов узлов, связей и свойств, а также интерфейс для выполнения сгенерированных Cypher-запросов на чтение или запись. Векторный RAG здесь бесполезен или ошибается в трёх типах сценариев. Во-первых, это **подсчёты и агрегации по всей базе** («Сколько клиентов категории Enterprise пользовались модулем X за квартал?»): векторный поиск вытаскивает лишь несколько похожих кусков текста и не умеет считать итоги по всему массиву, тогда как Cypher точно вычисляет COUNT, SUM и группировки. Во-вторых, это **многошаговые связи и иерархии** («Кто руководит командой, владеющей платёжным сервисом, который упал в инциденте от 15 марта?» или «Кто кому подчиняется через несколько уровней?»): здесь нужен точный проход по направленным рёбрам графа. В-третьих, это **проверка актуальности во времени**, где векторное сходство путает старую и новую версии документа, а графовый запрос фильтрует связи по датам или би-темпоральным меткам.   

Однако **Cypher и MCP не заменяют векторный RAG**, когда бизнес работает с неструктурированным текстом или расплывчатыми вопросами. Если корпус состоит из развёрнутых FAQ без общих сущностей, клиентских отзывов или длинных регламентов в свободной прозе, принудительная перегонка в узлы и рёбра теряет нюансы формулировок. При нечётких смысловых вопросах вроде «Почему падает доверие пользователей к новой подписке?» человек не называет точные имена узлов из схемы базы; сгенерированный Cypher вернёт пустой результат, тогда как векторный поиск сразу поднимет нужные обсуждения и жалобы. Наконец, для простых одношаговых справок («Каков срок возврата товара?») плоский векторный поиск отрабатывает заметно быстрее (200–800 мс по оценке https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval) и без риска ошибки в генерации запроса.   

Именно поэтому фраза спикеров «с графом вы откажетесь от RAG» почти всегда является фигурой речи и означает **отказ от наивного, только-векторного RAG по нарезанным кускам текста**. В зрелой продакшн-архитектуре LLM вообще не исполняет сырой сгенерированный Cypher напрямую: модель формирует структурированный план поиска (или выбирает инструмент через ToolsRetriever), слой API проверяет и параметризует Cypher либо запускает VectorCypherRetriever, а результаты графового запроса передаются в LLM для синтеза ответа. Это всё тот же RAG, но с более точным механизмом извлечения.   


## 4. Честные цифры бенчмарков и реальная цена индексации

Академические и независимые бенчмарки 2024–2026 годов показывают гораздо более сдержанную картину, чем презентации поставщиков графовых БД. Ни одна архитектура не доминирует во всех сценариях, а первоначальные громкие цифры ряда статей заметно снизились после устранения методологических перекосов.

| Область оценки | Бенчмарк / Исследование | Ключевой измеренный результат | Критический нюанс / Ограничение |
| Text2Cypher (живые БД Neo4j) | 10 000+ примеров, 12 графовых паттернов (https://arxiv.org/html/2412.18702v1) | Точность выполнения (EX): Claude 3.5 Sonnet — 61,58%, GPT-4o — 60,18%, Qwen2.5-72B — 41,87%, Llama3.1-8B — 18,82% | Даже при синтаксической исполнимости 94,93%–96,34% топовые модели ошибаются по смыслу почти в 40% случаев |
| Text2Cypher (сложность агрегаций) | «Mind the Query», 27 529 пар, 11 реальных графов Neo4j (https://aclanthology.org/2025.emnlp-industry.133.pdf) | При переходе от простых агрегаций к сложным (CA) точность zero-shot падает в среднем на ~37% | На реальных доменных графах сложные группировки по подграфам остаются главным узким местом |
| Text2Cypher (дообучение) | Neo4j Text2Cypher, 44 387 примеров (https://arxiv.org/html/2412.10064v1) | Дообучение даёт прирост Google-BLEU от ~0,13 до ~0,34 и Exact Match от ~0,01 (GPT-4o) до ~0,11 (Llama3.1-8B-it) | В статье EMNLP 2025 отмечено, что большинство пар здесь синтетические и без приложенных баз данных |
| MS GraphRAG против Naive RAG | Статья MS GraphRAG, корпуса ~1M и ~1,7M токенов (https://www.alphaxiv.org/abs/2404.16130) | Победа по полноте: 71,92% (подкасты) и 71,76% (новости); по разнообразию: 76,56% и 62,08% | Оценка LLM-судьи на широких вопросах, а не проверка фактологии; по прямоте ответа побеждал обычный RAG |
| LightRAG против Naive RAG | Оригинальная статья против аудита без смещения (https://arxiv.org/html/2506.06331v2) | Заявленные 66,70% побед на Agriculture после устранения предвзятости судьи упали до 39,06% (при >20% ничьих) | Аудит выявил сильную предвзятость LLM-судей к порядку вариантов и более длинным ответам |
| GraphRAG-Bench (ICLR 2026) | Поиск фактов и суммаризация на поднаборе художественных текстов (https://arxiv.org/html/2506.05690v3, https://github.com/awslabs/unified-kg-rag-on-aws/blob/main/docs/design/retrieval-hipporag-raptor.md, https://www.preprints.org/manuscript/202611.2078) | Поиск фактов: граф 49,3 против векторного RAG 58,8; суммаризация: MS GraphRAG 64,40 против векторного RAG 51,30 | Граф проигрывает простому поиску на точных фактах и выигрывает на сложном обобщении |
| HippoRAG 2 (многошаговый поиск) | MuSiQue, 2Wiki, HotpotQA (https://arxiv.org/html/2502.14802v2, https://www.chapterpal.com/s/p2s3vtao/from-rag-to-memory-non-parametric-continual-learning-for-large-language-models, https://arxiv.org/html/2607.11683v1) | Passage Recall@5: 74,7% (MuSiQue), 90,4% (2Wiki), 96,3% (HotpotQA), среднее 87,1% | В последующем независимом сравнении (arXiv:2607.11683v1) преимущество сохранилось в основном на самом сложном MuSiQue (54,4 против 40,1) |
   В тестах **Text2Cypher** скрыт главный практический ограничитель: даже когда модель почти не делает синтаксических ошибок, она часто пишет логически неверный запрос. В независимом бенчмарке на 10 000+ примерах поверх живых графов Neo4j (https://arxiv.org/html/2412.18702v1) Claude 3.5 Sonnet выдавал исполняемый Cypher в 96,34% случаев, а GPT-4o — в 94,93%, но правильный результат (EX) возвращали только 61,58% и 60,18% запросов соответственно. Модели среднего уровня показали ещё более низкую точность выполнения: Qwen2.5-72B — 41,87%, Gemini-1.5-Pro — 39,95%, Llama3.1-70B — 38,84%, GPT-4o-mini — 31,43%, а ни одна открытая модель до 10 млрд параметров (Llama3.1-8B — 18,82%, Gemma2-9B — 18,61%, Llama3.2-3B — 11,20%) не преодолела отметку в 20% (https://arxiv.org/html/2412.18702v1). Схожую сложность масштабирования фиксирует и мульти-стандартный бенчмарк Text2GraphQuery-Bench на 22 273 примерах в 34 базах данных (https://arxiv.org/html/2602.11745), где даже автоматический конвейер генерации и проверки валидности запросов снижает долю прохождения с 96,3% на простых запросах до 89,6% на сверхсложных многошаговых (Extra Hard). Для клиентского сервиса 60% точности без жёстких шаблонов и валидации — слишком высокий уровень отказов.   

Не менее важна проблема оценки качества самого GraphRAG. Авторы **Microsoft GraphRAG** зафиксировали 71,92%–71,76% побед по полноте и 76,56%–62,08% по разнообразию (p < 0,001 и p = 0,003) на 125 вопросах по подкастам и новостям (https://www.alphaxiv.org/abs/2404.16130), но прямо указали, что это предпочтения LLM-судьи, а не проверка фактологической точности, и что по прямоте ответа (Directness) лидировал обычный RAG. В более поздней публикации самой Microsoft Research режим DRIFT Search обыграл Local Search в 78% случаев по полноте и в 81% по разнообразию (https://www.microsoft.com/en-us/research/blog/introducing-drift-search-combining-global-and-local-search-methods-to-improve-quality-and-efficiency/).   

Масштаб смещения оценок вскрыл независимый аудит An Unbiased Evaluation Framework for GraphRAG (https://arxiv.org/html/2506.06331v2): как только исследователи убрали позиционное смещение и предпочтение LLM-судьи к длинным ответам, заявленный процент побед LightRAG на датасете Agriculture упал с 66,70% до 39,06% против NaiveRAG и с 56,38% до 32,33% против Microsoft GraphRAG (MGRAG) при доле ничьих более 20%. Наиболее взвешенный ориентир даёт **GraphRAG-Bench** (ICLR 2026, https://arxiv.org/html/2506.05690v3): на поднаборе художественных текстов (novel set) в задаче поиска фактов графовые методы уступили векторному RAG (49,3 против 58,8 по сводке AWS Labs в https://github.com/awslabs/unified-kg-rag-on-aws/blob/main/docs/design/retrieval-hipporag-raptor.md), тогда как в задаче суммаризации MS GraphRAG опередил векторный RAG со счётом 64,40 против 51,30 (https://www.preprints.org/manuscript/202611.2078). При этом сторонние вендорские замеры — например, заявление FalkorDB об общем счёте 71,48 у их SDK против 55,39 у векторного RAG на GraphRAG-Bench (https://www.falkordb.com/reference/graphrag-vs-vector-rag-accuracy-gap/) — нужно воспринимать именно как рекламно-референтную оценку конкретного вендора. Что касается **Zep / Graphiti** (https://arxiv.org/abs/2501.13956), авторы заявляют о существенном превосходстве над MemGPT по точности и задержке на бенчмарках DMR и LongMemEval, однако полные числовые таблицы этих тестов в открытых фрагментах недоступны, поэтому опираться на конкретные проценты без собственного пилотного теста нельзя.   

Наконец, **стоимость индексации и запросов** при построении графа через LLM на порядки выше векторного подхода. По оценке Microsoft, около 75% расходов при индексации в MS GraphRAG приходится именно на LLM-извлечение сущностей и связей (https://www.getgalaxy.io/articles/knowledge-graphs-enterprise-ai-graphrag). По подсчётам индустриального руководства Galaxy (https://www.getgalaxy.io/articles/knowledge-graphs-enterprise-ai-graphrag), при стандартном сдвиге нарезки в 1100 новых токенов корпус в 10 млн токенов разбивается примерно на 9100 фрагментов, что с одним обязательным добором (gleaning) даёт около 18 200 вызовов LLM ещё до пересказа описаний и генерации отчётов по сообществам. При выполнении запросов в сравнении LightRAG и Microsoft GraphRAG на юридическом датасете полномасштабный Global Search потреблял более 610 000 токенов и сотни вызовов API на один вопрос против менее 100 токенов и 1 вызова у LightRAG (https://huggingface.co/datasets/John6666/forum2/raw/main/rag_10m_docs_1.md, https://www.mdpi.com/2076-3263/15/10/382). Внедрение динамического отбора сообществ в MS GraphRAG, по заявлению Microsoft Research, снижает расход токенов на глобальный запрос на 77% (https://www.datastudios.org/post/microsoft-graphrag-indexing-community-summaries-global-search-and-token-costs).   


## 5. Скрытые расходы и типовые сбои в продакшене

На демонстрационном стенде граф всегда выглядит убедительно, но в реальной эксплуатации стартап сталкивается с пятью инженерными проблемами, которые не показывают со сцены.

**Ошибки извлечения и слияния сущностей (Entity Resolution).** Правило «мусор на входе — мусор на выходе» для графа знаний действует вдвойне жёстко (https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval). Если LLM извлекла из одного документа компанию под именем «Ромашка», а из другого — как «ООО Ромашка Тех», или перепутала направление связи, в графе возникают разорванные дубликаты, и многошаговый обход не находит нужный путь. Качественная дедупликация сущностей требует дополнительных прогонов LLM, словарей синонимов или ручного контроля.   

**Дорогая сборка и обновление графа.** В векторном RAG добавление нового документа стоит доли цента на эмбеддинг. В графовом конвейере извлечение сущностей добавляет 200–500 мс на каждый фрагмент текста при загрузке (инженерная оценка из https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval), а в подходах с кластеризацией сообществ новые связи способны менять границы старых кластеров, требуя дорогого пересчёта сводных отчётов (https://www.getgalaxy.io/articles/knowledge-graphs-enterprise-ai-graphrag).   

**Дрейф схемы (Schema Drift).** Если документы загружаются в граф без строгой зафиксированной онтологии, LLM со временем порождает синонимичные типы узлов и связей (WORKS_AT, EMPLOYED_BY, PART_OF). Постепенно схема расползается, заранее написанные шаблоны Cypher перестают охватывать свежие данные, а точность Text2Cypher резко деградирует.   

**Галлюцинации Cypher и контроль доступа.** Даже синтаксически корректный Cypher часто содержит выдуманные имена свойств, неверное направление стрелки или ошибки фильтрации, а в агрегациях со сложными подграфами точность zero-shot падает в среднем на ~37% (https://aclanthology.org/2025.emnlp-industry.133.pdf). Кроме того, подключение LLM к базе через MCP-сервер с правами записи без жёсткой изоляции создаёт риск порчи данных: в продакшене необходимы режим только для чтения, параметризация запросов и валидация до исполнения. Отдельная сложность — разграничение прав пользователей: при обходе графа на несколько шагов система может незаметно подтянуть закрытый узел через открытую связь, если права доступа не проверяются на каждом шаге расширения контекста (https://lucaberton.com/blog/neo4j-vector-index-graphrag/, https://www.efalia.com/en/post/what-is-graphrag).   

**Задержка ответа (Latency).** По инженерным оценкам из практики продакшн-внедрений (https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval), плоский векторный RAG укладывается в 200–800 мс от вопроса до ответа. В гибридном GraphRAG векторный вход добавляет ~100 мс, обход графа — ещё 50–200 мс, и с учётом генерации итоговая задержка вырастает до 800 мс–3 с, что делает графовый обход неподходящим, если продукту жёстко нужен отклик быстрее 500 мс.   


## 6. Таблица вердиктов

| Тезис спикера / утверждение | Вердикт | Когда это правда и при каких условиях |
| «С графовой БД можно полностью отказаться от RAG» | **Маркетинг** | Буквально неверно: Neo4j — это хранилище, а передача результатов Cypher-запроса в промпт LLM всё равно остаётся паттерном RAG, просто без отдельной векторной базы. |
| «Граф + Cypher/MCP заменяет векторный RAG» | **Зависит от задачи** | **Правда** для точных вопросов по структурированным данным (подсчёты, иерархии, оргструктура, проверка актуальности во времени) при чистой схеме. **Неверно** для расплывчатых смысловых вопросов и неструктурированных текстов (FAQ, статьи, переписки). |
| «Text2Cypher или mcp-neo4j-cypher достаточно, чтобы LLM сама ходила в любую базу» | **Маркетинг (опасно без ограничений)** | Даже Claude 3.5 Sonnet (61,58%) и GPT-4o (60,18%) ошибаются почти в 40% запросов (https://arxiv.org/html/2412.18702v1). В продакшене нужны узкая схема, предзаданные шаблоны, валидация и параметризация. |
| «GraphRAG во всём лучше обычного векторного RAG» | **Зависит от задачи** | GraphRAG выигрывает в глобальном синтезе по всему корпусу (71,92% по полноте в https://www.alphaxiv.org/abs/2404.16130; 64,40 против 51,30 в суммаризации на GraphRAG-Bench в https://www.preprints.org/manuscript/202611.2078) и многошаговых цепочках (HippoRAG 2 на MuSiQue), но **уступает** векторному RAG на поиске фактов (49,3 против 58,8 в https://github.com/awslabs/unified-kg-rag-on-aws/blob/main/docs/design/retrieval-hipporag-raptor.md). |
| «Одна графовая БД (Neo4j) заменяет связку из векторной БД и графа» | **Правда** | Начиная с Neo4j 5.11+ (https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval) и в линейке 2026.x (https://neo4j.com/docs/cypher-manual/current/indexes/search-indexes/vector-indexes/) векторный индекс, полнотекст и графовый обход работают в одном движке (VectorCypherRetriever, HybridRetriever). |
   
## Полный список источников

- Документация пакета neo4j-graphrag (User Guide: RAG — VectorRetriever, VectorCypherRetriever, Text2CypherRetriever): https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_rag.html
- Исходный код VectorRetriever и VectorCypherRetriever в neo4j-graphrag: https://neo4j.com/docs/neo4j-graphrag-python/current/_modules/neo4j_graphrag/retrievers/vector.html
- Справочник API neo4j-graphrag (ToolsRetriever и др.): https://neo4j.com/docs/neo4j-graphrag-python/current/api.html
- Видеообзор neo4j-graphrag (HybridRetriever и др.): https://neo4j.com/videos/road-to-nodes-mastering-retrieval-augmented-generation-with-the-graphrag-python-package/
- Блог разработчиков Neo4j о HybridRetriever: https://neo4j.com/blog/developer/hybrid-retrieval-graphrag-python-package/
- Документация Neo4j Cypher Manual по векторным индексам (2025.10–2026.07, SEARCH, квантизация): https://neo4j.com/docs/cypher-manual/current/indexes/search-indexes/vector-indexes/
- Документация APOC apoc.ml.rag: https://neo4j.com/labs/apoc/5/ml/rag/
- Курс Neo4j GraphAcademy по RAG и векторным индексам: https://graphacademy.neo4j.com/courses/genai-fundamentals/2-rag
- Практическое руководство по векторному индексу Neo4j 2026.01, формуле (1 + cos) / 2 и правилам SEARCH + MATCH: https://lucaberton.com/blog/neo4j-vector-index-graphrag/
- Инженерный разбор архитектуры Neo4j GraphRAG, задержек и режимов отказа: https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval
- Документация Neo4j по Model Context Protocol (MCP): https://neo4j.com/developer/genai-ecosystem/model-context-protocol-mcp/
- Репозиторий mcp-neo4j (mcp-neo4j-cypher): https://github.com/neo4j-contrib/mcp-neo4j
- Страница пакета mcp-neo4j-cypher на PyPI: https://pypi.org/project/mcp-neo4j-cypher/
- Обзор работы mcp-neo4j-cypher: https://mcpplaygroundonline.com/mcp-servers/neo4j
- Оригинальная статья Microsoft Research «From Local to Global» (arXiv:2404.16130): https://arxiv.org/html/2404.16130v1
- Подробный разбор метрик и результатов arXiv:2404.16130 на alphaXiv: https://www.alphaxiv.org/abs/2404.16130
- Методологический разбор arXiv:2404.16130 на Emergent Mind: https://www.emergentmind.com/papers/2404.16130
- Блог Microsoft Research о DRIFT Search: https://www.microsoft.com/en-us/research/blog/introducing-drift-search-combining-global-and-local-search-methods-to-improve-quality-and-efficiency/
- Официальная документация Microsoft GraphRAG по DRIFT Search: https://microsoft.github.io/graphrag/query/drift_search/
- Разбор стадий индексации и рычагов снижения цены Microsoft GraphRAG (включая LazyGraphRAG): https://www.datastudios.org/post/microsoft-graphrag-indexing-community-summaries-global-search-and-token-costs
- Калькуляция стоимости индексации GraphRAG, gleanings и сравнение подходов: https://www.getgalaxy.io/articles/knowledge-graphs-enterprise-ai-graphrag
- Сравнение GraphRAG и традиционного RAG (Efalia): https://www.efalia.com/en/post/what-is-graphrag
- Совместная статья Weaviate и Neo4j о RAG и GraphRAG: https://weaviate.io/blog/graph-rag
- Статья Zep / Graphiti «Zep: A Temporal Knowledge Graph Architecture for Agent Memory» (arXiv:2501.13956): https://arxiv.org/abs/2501.13956 и https://arxiv.org/html/2501.13956v1
- Описание Graphiti и би-темпорального графа памяти: https://www.getzep.com/ai-agents/temporal-knowledge-graph/
- Обзор би-темпоральной модели памяти агентов: https://brainbyteslab.org/articles/agent-memory-2026/
- Сравнительная сводка по Graphiti (GitHub-метрики и лицензия): https://mnemoverse.com/docs/library/knowledge-graph-memory-for-agents и https://medium.com/@alanayalag/your-ai-has-amnesia-heres-every-system-built-to-fix-it-ad7dee117a75
- Статья LightRAG (arXiv:2410.05779): https://arxiv.org/html/2410.05779v1
- Блог AWS Open Source о сравнении GraphRAG и LightRAG: https://aws.amazon.com/blogs/opensource/unified-knowledge-graph-rag-on-aws-graphrag-and-lightrag-on-one-stack/
- Сравнение расхода токенов LightRAG (<100) и GraphRAG (>610 000): https://huggingface.co/datasets/John6666/forum2/raw/main/rag_10m_docs_1.md и https://www.mdpi.com/2076-3263/15/10/382
- Разбор компромиссов LightRAG и GraphRAG: https://www.digitalsense.ai/blog/graphrag-beyond-chunk-retrieval
- Независимый аудит без смещения LLM-судьи «An Unbiased Evaluation Framework for GraphRAG» (arXiv:2506.06331v2): https://arxiv.org/html/2506.06331v2
- Резюме выводов аудита 2506.06331 на Beancount Labs: https://beancount.io/bean-labs/research-logs/2026/06/04/graphrag-local-to-global-query-focused-summarization
- Бенчмарк GraphRAG-Bench (ICLR 2026, arXiv:2506.05690v3): https://arxiv.org/html/2506.05690v3
- Документация AWS Labs с цифрами поиска фактов в GraphRAG-Bench (49,3 против 58,8): https://github.com/awslabs/unified-kg-rag-on-aws/blob/main/docs/design/retrieval-hipporag-raptor.md
- Препринт с результатами GraphRAG-Bench по суммаризации (64,40 против 51,30): https://www.preprints.org/manuscript/202611.2078
- Вендорская оценка FalkorDB на GraphRAG-Bench: https://www.falkordb.com/reference/graphrag-vs-vector-rag-accuracy-gap/
- Критика стоимости и проигрыша графов в GraphRAG-Bench (SurrealDB и Conceptualise): https://surrealdb.com/blog/graph-rag-vs-vector-rag-is-the-token-cost-worth-it и https://www.conceptualise.de/en/blog/graphrag-vs-vector-rag-vs-agentic-retrieval
- Статья HippoRAG 2 (arXiv:2502.14802v2): https://arxiv.org/html/2502.14802v2
- Таблица Recall@5 для HippoRAG 2 (MuSiQue, 2Wiki, HotpotQA): https://www.chapterpal.com/s/p2s3vtao/from-rag-to-memory-non-parametric-continual-learning-for-large-language-models и https://www.scribd.com/document/908670409/From-RAGtoMemory-Non-Parametric-Continual-Learning-for-Large-Language-Models
- Сравнительная оценка HippoRAG 2 на MuSiQue в последующем исследовании (arXiv:2607.11683v1): https://arxiv.org/html/2607.11683v1
- Статья и датасет Neo4j Text2Cypher (44 387 примеров, arXiv:2412.10064v1): https://arxiv.org/html/2412.10064v1
- Бенчмарк выполнения Text2Cypher на живых БД Neo4j (10 000+ запросов, arXiv:2412.18702v1): https://arxiv.org/html/2412.18702v1
- Статья «Mind the Query: A Benchmark Dataset towards Text2Cypher Task» (EMNLP 2025 Industry): https://aclanthology.org/2025.emnlp-industry.133.pdf
- Бенчмарк Text2GraphQuery-Bench (arXiv:2602.11745): https://arxiv.org/html/2602.11745
- Исследование ошибок entity resolution и смежных техник для Text2Cypher: https://huggingface.co/papers?q=relational%20schema
- Разборы дискуссии «RAG is dead» vs «naive RAG is dead»: https://neo4j.com/blog/developer/replacing-rag-chatbot-with-agents/, https://dev.to/young_gao/rag-is-not-dead-advanced-retrieval-patterns-that-actually-work-in-2026-2gbo, https://arnol.in/blog/i-stopped-using-basic-rag-heres-what-replaced-it/, https://blacklight.sh/blog/rag-is-about-retrieval и https://www.sentra.app/articles/best-rag-alternatives-for-ai-agents



## Источники (ссылки из панели Gemini)

1. https://neo4j.com/labs/apoc/5/ml/rag/
2. https://hinterbuild.com/blog/graph-rag-neo4j-llm-retrieval
3. https://graphacademy.neo4j.com/courses/genai-fundamentals/2-rag
4. https://www.efalia.com/en/post/what-is-graphrag
5. https://dev.to/young_gao/rag-is-not-dead-advanced-retrieval-patterns-that-actually-work-in-2026-2gbo
6. https://arnol.in/blog/i-stopped-using-basic-rag-heres-what-replaced-it/
7. https://www.sentra.app/articles/best-rag-alternatives-for-ai-agents
8. https://neo4j.com/docs/cypher-manual/current/indexes/search-indexes/vector-indexes/
9. https://lucaberton.com/blog/neo4j-vector-index-graphrag/
10. https://arxiv.org/html/2412.18702v1
11. https://github.com/awslabs/unified-kg-rag-on-aws/blob/main/docs/design/retrieval-hipporag-raptor.md
12. https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_rag.html
13. https://blacklight.sh/blog/rag-is-about-retrieval
14. https://www.youtube.com/watch?v=R2pid4A5zts
15. https://neo4j.com/docs/neo4j-graphrag-python/current/_modules/neo4j_graphrag/retrievers/vector.html
16. https://www.getgalaxy.io/articles/knowledge-graphs-enterprise-ai-graphrag
17. https://www.alphaxiv.org/abs/2404.16130
18. https://www.microsoft.com/en-us/research/blog/introducing-drift-search-combining-global-and-local-search-methods-to-improve-quality-and-efficiency/
19. https://www.datastudios.org/post/microsoft-graphrag-indexing-community-summaries-global-search-and-token-costs
20. https://microsoft.github.io/graphrag/query/drift_search/
21. https://www.mdpi.com/2076-3263/15/10/382
22. https://neo4j.com/videos/road-to-nodes-mastering-retrieval-augmented-generation-with-the-graphrag-python-package/
23. https://neo4j.com/blog/developer/hybrid-retrieval-graphrag-python-package/
24. https://www.getzep.com/ai-agents/temporal-knowledge-graph/
25. https://brainbyteslab.org/articles/agent-memory-2026/
26. https://mnemoverse.com/docs/library/knowledge-graph-memory-for-agents
27. https://arxiv.org/html/2501.13956v1
28. https://aws.amazon.com/blogs/opensource/unified-knowledge-graph-rag-on-aws-graphrag-and-lightrag-on-one-stack/
29. https://lup.lub.lu.se/luur/download?func=downloadFile&recordOId=9239602&fileOId=9239606
30. https://arxiv.org/html/2410.05779v1
31. https://www.digitalsense.ai/blog/graphrag-beyond-chunk-retrieval
32. https://huggingface.co/datasets/John6666/forum2/raw/main/rag_10m_docs_1.md
33. https://arxiv.org/html/2502.14802v2
34. https://arxiv.org/html/2603.28886v3
35. https://www.emergentmind.com/topics/hipporag-2
36. https://dev.to/tallybexro/hipporag-2-passages-as-graph-nodes-and-the-retrieval-walk-my-agents-memory-cant-do-yet-994
37. https://arxiv.org/html/2607.11683v1
38. https://www.chapterpal.com/s/p2s3vtao/from-rag-to-memory-non-parametric-continual-learning-for-large-language-models
39. https://www.emergentmind.com/papers/2404.16130
40. https://weaviate.io/blog/graph-rag
41. https://synapcores.com/blog/graphrag-vs-neo4j
42. https://neo4j.com/docs/neo4j-graphrag-python/current/api.html
43. https://arxiv.org/abs/2501.13956
44. https://medium.com/@alanayalag/your-ai-has-amnesia-heres-every-system-built-to-fix-it-ad7dee117a75
45. https://arxiv.org/pdf/2501.13956
46. https://arxiv.org/html/2608.13006v1
47. https://aclanthology.org/2026.findings-aacl.90.pdf
48. https://aclanthology.org/2025.emnlp-industry.133.pdf
49. https://neo4j.com/developer/genai-ecosystem/model-context-protocol-mcp/
50. https://mcpplaygroundonline.com/mcp-servers/neo4j
51. https://github.com/neo4j-contrib/mcp-neo4j
52. https://pypi.org/project/mcp-neo4j-cypher/
53. https://neo4j.com/blog/developer/replacing-rag-chatbot-with-agents/
54. https://www.youtube.com/watch?v=UM6sFg_jdlE
55. https://arxiv.org/html/2412.10064v1
56. https://arxiv.org/html/2506.06331v2
57. https://beancount.io/bean-labs/research-logs/2026/06/04/graphrag-local-to-global-query-focused-summarization
58. https://www.preprints.org/manuscript/202611.2078
59. https://arxiv.org/html/2506.05690v3
60. https://surrealdb.com/blog/graph-rag-vs-vector-rag-is-the-token-cost-worth-it
61. https://www.scribd.com/document/908670409/From-RAGtoMemory-Non-Parametric-Continual-Learning-for-Large-Language-Models
62. https://arxiv.org/html/2602.11745
63. https://www.falkordb.com/reference/graphrag-vs-vector-rag-accuracy-gap/
64. https://huggingface.co/papers/2501.13956
65. https://huggingface.co/papers?q=relational%20schema
66. https://www.alphaxiv.org/abs/2412.10064
67. https://arxiv.org/html/2404.16130v1
68. https://www.conceptualise.de/en/blog/graphrag-vs-vector-rag-vs-agentic-retrieval
69. https://context7.com/websites/neo4j_neo4j-graphrag-python
70. https://www.getzep.com/research/
71. https://arxiv.org/abs/2506.02404
72. https://medium.com/@visrow/vector-rag-vs-graph-rag-where-each-one-wins-measured-in-the-browser-happy-holidays-ea6ce3739eb4
73. https://github.com/GraphRAG-Bench/GraphRAG-Benchmark
74. https://aloknecessary.in/blogs/graph-rag-vs-rag/
75. https://arxiv.org/html/2609.36987v1
76. https://www.researchgate.net/publication/397419493_Mind_the_Query_A_Benchmark_Dataset_towards_Text2Cypher_Task
77. https://openreview.net/pdf?id=YTIozcvpXz
78. https://arxiv.org/abs/2404.16130
79. https://huggingface.co/papers/2404.16130
80. https://aisecurity-portal.org/en/literature-database/from-local-to-global-a-graph-rag-approach-to-query-focused-summarization/
81. https://www.microsoft.com/en-us/research/publication/from-local-to-global-a-graph-rag-approach-to-query-focused-summarization/
82. https://www.scribd.com/document/1057022735/2404-16130v2
83. https://medium.com/@EleventhHourEnthusiast/paper-review-graph-rag-90257aa62464
84. https://aisecurity-portal.org/literature-database/from-local-to-global-a-graph-rag-approach-to-query-focused-summarization/
85. https://github.com/nano-step/nano-brain/issues/10
86. https://www.alphaxiv.org/abs/2504.07103
87. https://kmail.at/blog/graphrag-knowledge-graphs-ai
88. https://www.academicedgepress.co.uk/publicresources/documents/JEER/JEER.3.2/GraphRAG%20LightRAG%20and%20Linear%20RAG%20A%20Reproducible%20Benchmark%20for%20Multi-Hop%20Question%20Answering.pdf
89. https://arxiv.org/html/2610.35412
90. https://arxiv.org/html/2602.01965v1
91. https://www.freecodecamp.org/news/how-to-build-a-graphrag-system-with-python-neo4j-and-servicenow/
92. https://neo4j.com/docs/neo4j-graphrag-python/current/genindex.html
93. https://neo4j.com/docs/neo4j-graphrag-python/current/gentree.html
94. https://neo4j.com/blog/developer/enhancing-hybrid-retrieval-graphrag-python-package/
95. https://graphacademy.neo4j.com/courses/genai-mcp-neo4j-tools
96. https://neo4j.com/labs/genai-ecosystem/agent-skills/coding-skills/
97. https://www.wearedevelopers.com/magazine/604-everything-a-developer-needs-to-know-about-mcp-with-neo4j
98. https://medium.com/neo4j/implementing-neo4j-graphrag-retrievers-as-mcp-server-77162e1d2b40
99. https://mcp.so/servers/mcp-neo4j
100. https://hub.docker.com/mcp/server/neo4j-cypher
101. https://volcanicminds.com/en/insights/graphrag-vs-hybrid-rag
102. https://arxiv.org/abs/2506.05690
103. https://arxiv.org/html/2506.05690v1
104. https://huggingface.co/datasets/GraphRAG-Bench/GraphRAG-Bench
105. https://www.researchgate.net/publication/392514752_When_to_use_Graphs_in_RAG_A_Comprehensive_Analysis_for_Graph_Retrieval-Augmented_Generation
106. https://arxiv.org/html/2506.06331v1
107. https://note.com/tbs_noguchi/n/n61abdec99373?hl=en
108. https://www.researchgate.net/publication/392530089_How_Significant_Are_the_Real_Performance_Gains_An_Unbiased_Evaluation_Framework_for_GraphRAG
109. https://www.researchgate.net/publication/418512171_MARO_Multi-Agent_Retrieval-Augmented_Question_Answering_over_Korean_Policy_Reports_and_Its_Protocol-Sensitive_Evaluation
110. https://arxiv.org/abs/2506.06331
111. https://www.alphaxiv.org/abs/2504.18070
112. https://vldb.org/2026/Workshops/VLDB-Workshops-2026/Agents+Graphs/AgentGraph26-2.pdf
113. https://openreview.net/pdf?id=2Vgdn8RN2k
114. https://arxiv.org/html/2502.14802v1
115. https://github.com/osu-nlp-group/hipporag
116. https://raw.githubusercontent.com/zhaoyang97/Paper-Notes-en/refs/heads/main/docs/ICML2025/graph_learning/from_rag_to_memory_non-parametric_continual_learning_for_large_language_models.md
117. https://github.com/AviAvni/database-learning-path/blob/master/topics/38-graphrag-agent-memory/reading-zep-graphiti.md
118. https://www.marktechpost.com/2025/11/10/comparing-memory-systems-for-llm-agents-vector-graph-and-event-logs/
119. https://music.youtube.com/podcast/2V-zMRF7lL0
120. https://www.researchgate.net/publication/388402077_Zep_A_Temporal_Knowledge_Graph_Architecture_for_Agent_Memory
121. https://www.reddit.com/r/machinelearningnews/comments/1ihobxz/zep_ai_introduces_a_smarter_memory_layer_for_ai/
122. https://lightrag.github.io/
123. https://aclanthology.org/2025.findings-emnlp.321.pdf
124. https://github.com/hkuds/lightrag
125. https://www.reddit.com/r/Rag/comments/1qwdkek/so_is_rag_dead_now_that_claude_cowork_exists_or/
126. https://medium.com/@visrow/rag-is-not-dead-it-split-into-five-jobs-and-i-accidentally-built-all-of-them-27ac14e78971
127. https://www.turingpost.com/p/amr
