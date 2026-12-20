---
dr_id: DR26-12-12-MACSTUDIOM4-01-1407
title: "Графовые RAG, графовые БД и память ИИ: ландшафт на дек. 2026 и бизнес Neo4j"
date: 2026-12-12
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

# Insight (DR DR26-12-12-MACSTUDIOM4-01-1407): Графовые RAG, графовые БД и память ИИ: ландшафт на дек. 2026 и бизнес Neo4j

> Отчёт отвечает на вопрос, оправдан ли граф во втором мозге (Obsidian-волт) и чем его строить, сопоставляя свежую литературу по GraphRAG, графовые БД, продукты памяти ИИ и данные по Neo4j с замерами стенда graph-rag-bench.

## Ключевые выводы
- Граф помогает на многошаговых (bridge) вопросах и не помогает или слегка вредит на одиночных фактах. Данные Антона (AllHops@5: hybrid 0.436, лёгкое расширение графом 0.493, Neo4j+Cypher 0.562; +0.21 на bridge, −0.03 на single-fact) совпадают с литературой (GraphRAG-Bench, Han et al. arXiv 2502.11371). Прямо сравнивать с опубликованными F1 и accuracy нельзя: метрики и датасеты разные.
- Neo4j hybrid retriever без обхода графа даёт 0.398 против 0.562 у Cypher-расширения. Значит, выигрыш даёт реальное использование топологии, а не наличие графовой БД.
- Прирост поиска не превращается в прирост ответа. В эксперименте на 920 вопросах качество ответов 64.8% против 63.9% (разница меньше 1 п.п.). Независимый бенчмарк 2026: LightRAG context recall 82.5% против 71.0%, но точность 71.3% против 71.2% у hybrid+cross-encoder. При этом ~22 850 входных токенов и 2 вызова LLM против 1 513 токенов и 1 вызова, $17.41 против $1.26 за 1000 вопросов.
- Han et al.: у обычного RAG точность поиска 88.6/86.7% (HotpotQA/NQ), у KG-GraphRAG только на триплетах 39.2/32.18%, с исходным текстом 69.8/61.5%. Часть провала объясняется неполным графом: в KG попало ~65.8% и ~65.5% сущностей-ответов. Позиционные и прочие смещения LLM-судей раздували ранние победы LightRAG (Zeng et al., arXiv 2506.06331).
- Стоимость индексации главный налог. TREX/Microsoft: HotPotQA стоит $389.12 у GraphRAG, $36.51 у RAPTOR/TREX и $0.75 у hybrid. LazyGraphRAG (самоотчёт Microsoft) заявляет 0.1% стоимости индексации полного GraphRAG и >700× дешевле запрос; в open-source библиотеку он не вошёл, только в Microsoft Discovery и Azure Local. Репозиторий Microsoft GraphRAG по README в режиме поддержки (v3.3.0, 8 окт 2026). Вендоры расходятся: claudeai называет проект активным, остальные пишут о maintenance mode.
- HippoRAG 2 лучше всего подтверждён как граф для multi-hop: Recall@5 74.7 (MuSiQue), 90.4 (2Wiki), 96.3 (HotpotQA), а средний F1 59.8 против 57.0, то есть выигрыш по ответам заметно меньше выигрыша по поиску. Метрика AR@5 у HippoRAG концептуально совпадает с AllHops@5 Антона. Запрос 1.2 с против 0.3 с у dense.
- GraphRAG это алгоритмический паттерн, а не обязанность держать графовую БД. Postgres/SQLite с таблицей рёбер, рекурсивными CTE и pgvector конкурентоспособны для личного волта. Basic Memory строит граф из markdown-ссылок в SQLite. MemPalace хранит временной граф в SQLite.
- Рынок графовых БД консолидируется, лицензии ужесточаются. Kuzu архивирован 10 окт 2025 после соглашения Apple о покупке Kùzu Inc., форки LadybugDB (первый релиз 5 ноя 2025), Bighorn и RyuGraph. ArangoDB на BSL 1.1, Memgraph на BSL 1.1, FalkorDB на SSPLv1/AGPLv3. OSS-линия NebulaGraph заморожена на v3.8.0 (май 2024). Postgres 19 вышел без нативного SQL/PGQ (расходится с другими вендорами, одна нога утверждает, что фича откатили).
- Продукты памяти ИИ делают граф опциональным или убирают его. Mem0 убрал внешние графовые хранилища из OSS v3. Letta без графа, её файловый агент на LoCoMo набрал 74.0% против 68.5% у графового варианта Mem0. 96.6% R@5 у MemPalace по сути дефолтные эмбеддинги ChromaDB. Граф обязателен у Zep/Graphiti (bi-temporal, Graphiti 1.0 rc1 в конце ноя/дек 2026) и Cognee (с v1.0 может работать только на Postgres; seed $7.5M, 19 фев 2026). Бенчмарки памяти (LoCoMo, LongMemEval) оспариваются: у Zep на LoCoMo заявлено 84%, у Mem0 65.99% → 75.14% → 58.44%.
- Neo4j: превысил $200M ARR (19 ноя 2024), $50M от Noteus Partners при оценке $2B (TechCrunch: $2.2B), $100M на агентный ИИ (окт 2025), IPO не подан. Одна нога (grok) приводит $300M ARR из пресс-релиза дек 2026, другие ноги этого не подтверждают. Community GPLv3, AuraDB главный источник дохода.

## Рекомендации / решения
- Граф в втором мозге оставить, но как выборочное расширение поверх hybrid-поиска (BM25+dense+реранк) с маршрутизацией запросов: граф включать для bridge/multi-hop, для одиночных фактов оставлять hybrid.
- Не покупать графовую БД ради самого факта графа. Для личного волта достаточно таблицы рёбер и вики-ссылок в SQLite/Postgres с pgvector. Neo4j+Cypher оправдан только при реальном обходе топологии, проверенном на стенде.
- Не строить полный Microsoft-стиль индекс (LLM-извлечение и community-сводки): дорого (до $389 против $0.75 на HotPotQA) и нужно только при частых глобальных тематических вопросах. Для multi-hop брать лёгкие подходы (HippoRAG 2 / PPR, LightRAG, lazy-идеи).
- Мерить на нашем стенде не только AllHops@5, но и качество итогового ответа, токены и вызовы LLM на вопрос. Публичные бенчмарки памяти не считать надёжными одиночными числами.
- Учесть риск зависимости от проектов с нестабильной судьбой: Kuzu заархивирован (ориентир LadybugDB), Microsoft GraphRAG в режиме поддержки, лицензии BSL/SSPL ограничивают встраивание.
- Для статьи по graph-rag-bench использовать совпадение собственных цифр с Han et al. и GraphRAG-Bench и честно подчеркнуть, что с опубликованными F1/accuracy числа несопоставимы. Цифры вендоров помечать как самоотчёт.

## Сущности
- **Люди:** Edge, Han, Zeng, Sarthi, Guo, Gutiérrez
- **Компании:** Microsoft, Neo4j, Zep, Mem0, Letta, Cognee, Apple, Kùzu Inc., FalkorDB, Memgraph, ArangoDB, NebulaGraph, TigerGraph, Amazon (Neptune), SurrealDB, Ant Group, HKUDS (HKU), OSU NLP Group, Noteus Partners, Kineviz, CircleMind
- **Продукты/инструменты:** Microsoft GraphRAG, LazyGraphRAG, GraphRAG Zero, DRIFT Search, LightRAG, HippoRAG, HippoRAG 2, KAG / OpenSPG, RAPTOR, Graphiti / Zep, Cognee, neo4j-graphrag, LlamaIndex PropertyGraphIndex, nano-graphrag, fast-graphrag, NodeRAG, LinearRAG, TREX, GraphRAG-Bench, LoCoMo, LongMemEval, MemPalace, Basic Memory, Supermemory, Neo4j AuraDB, Kuzu, LadybugDB, Bighorn, RyuGraph, DuckPGQ, Apache AGE, Amazon Neptune Analytics, pgvector, SQLite, Postgres, ChromaDB, Smart Connections, Obsidian, Smart Copilot, Memgraph AI Graph Toolkit

## Открытые вопросы
- Подтвердить ли $300M ARR у Neo4j в дек 2026: только одна нога (grok) называет это пресс-релизом, остальные дают лишь $200M от ноя 2024.
- Кто прав по статусу репозитория Microsoft GraphRAG: maintenance mode (README) или активная разработка (v3.x, GraphRAG Zero)?
- Какая именно из цифр 64.8% и 63.9% относится к графу, а какая к не-графу в 920-вопросном эксперименте: в отчёте это не установлено, вывод только об отсутствии заметного улучшения.
- Правда ли, что Postgres 19 вышел без нативного SQL/PGQ (заявлено одной ногой, не подтверждено).
- Не проверены актуальные бенчмарки и статус KAG, а также независимые замеры LlamaIndex PropertyGraphIndex и стоимость индексации HippoRAG 2.
- Есть ли независимое подтверждение самоотчётов LazyGraphRAG (0.1% индексации, 700× по запросу) и Zep (LoCoMo/LongMemEval)?
- Отчёты обрезаны (срезы 12 000 знаков из 31–83 тыс.), поэтому разделы про Neo4j-бизнес, разбор споров и хронологию хайпа прочитаны не полностью.

## Источник
- DR-ID `DR26-12-12-MACSTUDIOM4-01-1407` · реестр _DR-Registry
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»

## Связано
- Маршрутизация запросов (query routing) для RAG
- Hybrid retrieval BM25+dense+rerank
- Multi-hop и bridge-вопросы
- AllHops@5 / all-recall метрика
- Стоимость индексации LLM-графа
- Graph without a graph DB (Postgres/SQLite)
- Bi-temporal память агентов
- Оспариваемые бенчмарки памяти (LoCoMo, LongMemEval)

## 🤔 Факт-линт (dr_fact_lint)
<!-- авто-секция dr_fact_lint.py: перезаписывается при каждом прогоне, при разборе вырезается -->
Проверено 2026-12-13 через gh: 0 ссылок · ✅ 0 · ⚠️ 0 · ❓ 0 · ⚪ 0 · 🤷 0.


## Check it yourself: prompt, sources, raw reports

- Prompt: [DR26-12-12-MACSTUDIOM4-01-1407-grafovye-rag-grafovye-bd-i-pamyat-ii-landshaft-na-dek-2026-i-biznes-ne/prompt.md](DR26-12-12-MACSTUDIOM4-01-1407-grafovye-rag-grafovye-bd-i-pamyat-ii-landshaft-na-dek-2026-i-biznes-ne/prompt.md)
- All sources (642 links): [DR26-12-12-MACSTUDIOM4-01-1407-grafovye-rag-grafovye-bd-i-pamyat-ii-landshaft-na-dek-2026-i-biznes-ne/sources.md](DR26-12-12-MACSTUDIOM4-01-1407-grafovye-rag-grafovye-bd-i-pamyat-ii-landshaft-na-dek-2026-i-biznes-ne/sources.md)

## Raw model reports

5 reports delivered, synthesis used 5 of 6. [DR26-12-12-MACSTUDIOM4-01-1407-grafovye-rag-grafovye-bd-i-pamyat-ii-landshaft-na-dek-2026-i-biznes-ne/](DR26-12-12-MACSTUDIOM4-01-1407-grafovye-rag-grafovye-bd-i-pamyat-ii-landshaft-na-dek-2026-i-biznes-ne/README.md)
