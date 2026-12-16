---
dr_id: DR26-12-08-HUB-04-1910
title: "Графовая БД Neo4j против RAG: GraphRAG, text2cypher, заменяет ли граф RAG"
date: 2026-12-08
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

# Insight (DR DR26-12-08-HUB-04-1910): Графовая БД Neo4j против RAG: GraphRAG, text2cypher, заменяет ли граф RAG

> Можно ли с графовой БД (Neo4j) отказаться от RAG: что правда, что маркетинг, и какой слой памяти выбрать (вектор, граф или гибрид).

## Ключевые выводы
- Neo4j и RAG лежат на разных уровнях: Neo4j это хранилище и язык запросов Cypher, RAG это паттерн «достать контекст, отдать в LLM». Ответ по графу через Cypher, text2cypher или MCP всё равно остаётся RAG, просто без опоры только на векторный поиск. Фраза «выбросить RAG» у вендора обычно значит «выбросить vector-only RAG».
- RAG строится на самом Neo4j: есть встроенный векторный индекс (HNSW, приближённый поиск ближайших соседей) и пакет neo4j-graphrag с ретриверами VectorRetriever, VectorCypherRetriever, HybridRetriever, HybridCypherRetriever, Text2CypherRetriever, ToolsRetriever. Отдельная векторная БД может стать не нужна.
- Граф выигрывает на структурных вопросах (подсчёты, агрегации, многошаговые связи, временная валидность фактов) и на «глобальных» вопросах по всему корпусу. На простых фактоидных вопросах по неструктурированному тексту векторный RAG равен или лучше: Natural Questions F1 64,78 у RAG против 54,48 у GraphRAG global; GraphRAG-Bench на поиске фактов 58,8 против 49,3.
- Microsoft GraphRAG (From Local to Global) выигрывал у векторного RAG по полноте в 72–83% сравнений на глобальных вопросах. Индексация дорогая: у Han et al. на MultiHop-RAG индекс строился 135 с у RAG против 5 560 с у Community-GraphRAG и 7 702 с у KG-GraphRAG. Microsoft оценивает ~75% стоимости индекса в извлечении графа. LazyGraphRAG заявляет индексацию ~0,1% стоимости полного GraphRAG (самоотчёт вендора).
- Text2Cypher ненадёжен: на CypherBench лучшая модель claude3.5-sonnet даёт верный результат в 61,58% случаев, gpt-4o 60,18%, модели меньше 10B не выше 20%. Neo4j сам предупреждает, что сгенерированный Cypher не гарантированно корректен. Самые надёжные варианты это вектор плюс заранее написанный человеком Cypher (VectorCypher, HybridCypher).
- «GraphRAG» это не один алгоритм, а семейство: Microsoft GraphRAG (Leiden-сообщества, global map-reduce и local search), neo4j-graphrag (конструктор ретриверов), Graphiti/Zep (би-темпоральный граф памяти агентов, старый факт закрывается датой), LightRAG (двухуровневые ключевые слова, один вызов LLM на запросе), HippoRAG 2 (Personalized PageRank, ~+7 пунктов на ассоциативных задачах).
- Graphiti/Zep: на DMR 94,8% против 93,4% у MemGPT; на LongMemEval +18,5% точности и −90% задержки против полного контекста (GPT-4o), но на вопросах в рамках одной сессии хуже на 17,7%. Это прямо относится к выбору слоя памяти второго мозга.
- Новые типы ошибок у графа: ошибки извлечения сущностей (многошаговый обход их усиливает), дрейф схемы, устаревший граф, галлюцинации Cypher, более высокая задержка глобального поиска. Чистый граф без контроля качества часто хуже хорошо настроенного векторного RAG с реранкингом.
- Итоговый вердикт панели: «с графовой БД можно полностью отказаться от RAG» это маркетинговое упрощение; практичный выбор это гибрид вектор + граф с маршрутизатором вопросов. Полностью без векторов можно только на хорошо структурированных данных с предсказуемыми запросами.

## Рекомендации / решения
- Не отказываться от RAG в пользу графа; выбрать для второго мозга гибрид «вектор + граф» (relate-vault-memory) с маршрутизатором вопросов.
- Для структурных вопросов (счёт, агрегации, цепочки связей) использовать детерминированный Cypher, для размытых смысловых запросов по текстам оставить векторный и полнотекстовый поиск.
- Предпочитать VectorCypher/HybridCypher с заранее написанным Cypher вместо свободного text2cypher; text2cypher держать под контролем и проверкой.
- Перед построением графа из всего корпуса собрать свой тестовый набор вопросов и замерить качество и стоимость (A/B: RAG, граф, гибрид; фиксированный n=100, парный bootstrap CI, без подглядывания).
- Начинать с малого корпуса, учитывая стоимость LLM-индексации; рассмотреть LazyGraphRAG или LightRAG как дешёвые варианты, а их заявленные цифры проверять на своих данных.
- Для памяти, где факты меняются во времени, рассмотреть Graphiti/Zep (би-темпоральность), но помнить о просадке на вопросах внутри одной сессии.

## Сущности
- **Люди:** Kevin Scott (ведущий подкаста Behind the Tech, упомянут как источник корпуса), Edge et al., Han et al.
- **Компании:** Neo4j, Microsoft, Microsoft Research, Megagon Labs, Zep, Anthropic, OpenAI, AWS (awslabs), IDC, Pinecone, Qdrant, Weaviate
- **Продукты/инструменты:** Neo4j, Cypher, neo4j-graphrag, VectorRetriever, VectorCypherRetriever, HybridRetriever, HybridCypherRetriever, Text2CypherRetriever, ToolsRetriever, Neo4j MCP (mcp-neo4j-cypher), Microsoft GraphRAG, LazyGraphRAG, GraphRAG Zero, DRIFT Search, Graphiti, Zep, LightRAG, HippoRAG 2, GraphRAG-Bench, CypherBench, MultiHop-RAG, LongMemEval, DMR, MemGPT, apoc.ml.rag, relate-vault-memory

## Открытые вопросы
- Что именно и в каком контексте сказал докладчик на митапе Neo4j: запись встречи (Plaud) ещё не найдена, цитата не подтверждена.
- Цифра «281 минута индексации» из Microsoft GraphRAG не найдена в arXiv 2404.16130v1 при перепроверке, у части вендоров она осталась; считать непроверенной.
- Какая доля вопросов к нашему второму мозгу структурная, а какая семантическая: нужен собственный замер на тестовом наборе.
- Независимой проверки заявлений вендоров не хватает: LazyGraphRAG 0,1% стоимости и «700x» дешевле глобальные запросы, цифры NICD (65,3% против 28,9%) и IDC (−44% галлюцинаций, спонсор Neo4j).
- Данные о версиях Neo4j 2026.x (SEARCH-синтаксис, квантизация) взяты из вторичных источников, нужна сверка с официальной документацией.
- Вердикт панели проверки остался ⚠️: несколько чужих моделей подтвердили, но у одной осталось несогласие WARN_UNPROVEN, а часть проверяющих (gemini, agy, muse) была недоступна.
- Ноги ChatGPT и Mistral не были получены (кворум 4/6 собран без них).

## Источник
- DR-ID `DR26-12-08-HUB-04-1910` · реестр _DR-Registry
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»

## Связано
- GraphRAG
- text2cypher / Cypher
- векторный поиск и HNSW
- гибридный поиск (вектор + полнотекст + граф)
- би-темпоральный граф знаний
- память ИИ-агентов
- relate-vault-memory
- второй мозг / Obsidian vault

## 🤔 Факт-линт (dr_fact_lint)
<!-- авто-секция dr_fact_lint.py: перезаписывается при каждом прогоне, при разборе вырезается -->
Проверено 2026-12-09 через gh: 0 ссылок · ✅ 0 · ⚠️ 0 · ❓ 0 · ⚪ 0 · 🤷 0.


## Check it yourself: prompt, sources, raw reports

- Prompt: [DR26-12-08-HUB-04-1910-grafovaya-bd-neo4j-protiv-rag-graphrag-text2cypher-zamenyaet-li-graf-r/prompt.md](DR26-12-08-HUB-04-1910-grafovaya-bd-neo4j-protiv-rag-graphrag-text2cypher-zamenyaet-li-graf-r/prompt.md)
- All sources (201 links): [DR26-12-08-HUB-04-1910-grafovaya-bd-neo4j-protiv-rag-graphrag-text2cypher-zamenyaet-li-graf-r/sources.md](DR26-12-08-HUB-04-1910-grafovaya-bd-neo4j-protiv-rag-graphrag-text2cypher-zamenyaet-li-graf-r/sources.md)

## Raw model reports

5 reports delivered, synthesis used 5 of 6. [DR26-12-08-HUB-04-1910-grafovaya-bd-neo4j-protiv-rag-graphrag-text2cypher-zamenyaet-li-graf-r/](DR26-12-08-HUB-04-1910-grafovaya-bd-neo4j-protiv-rag-graphrag-text2cypher-zamenyaet-li-graf-r/README.md)
