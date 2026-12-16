# DR26-12-08-HUB-04-1910 — raw report from chatgpt

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# Графовая БД вместо RAG: где правда, где маркетинг, а где просто смена retriever’а

## Executive summary

- **Neo4j и RAG — не конкурирующие сущности:** Neo4j — слой хранения и запросов, RAG — архитектурный паттерн «найти внешние данные → передать их модели → сгенерировать ответ». citeturn793832view0turn430249view1
- **Графовая БД действительно может убрать отдельную vector DB и иногда — сам vector search**, но если LLM всё ещё получает найденные данные из Neo4j перед ответом, retrieval никуда не исчез: это по-прежнему retrieval-augmented generation в широком смысле. citeturn901402view1turn901402view2
- **Граф выигрывает там, где вопрос структурный:** связи, цепочки отношений, агрегации, точные ограничения, организационная и временная структура; vector RAG чаще лучше для fuzzy semantic search по неструктурированным документам. Независимый GraphRAG-Bench показывает именно такую неоднородную картину. citeturn185634view1
- **“GraphRAG” — не один алгоритм:** Microsoft GraphRAG, Neo4j GraphRAG package, Graphiti/Zep, LightRAG и HippoRAG используют графы совершенно по-разному и даже на query-time выполняют разные операции. citeturn805381view2turn430249view2turn430249view3
- **Фраза “с графовой БД можно выбросить RAG” без уточнения задачи — маркетинговая.** Более точная формулировка: «для части запросов можно заменить vector-only retrieval детерминированным графовым запросом, а для остальных — объединить векторный поиск и графовую навигацию».

## Neo4j и RAG находятся на разных уровнях архитектуры

Самое важное различие — категориальное.

**Graph database** отвечает на вопрос: *как хранить и извлекать данные?* В property graph вроде Neo4j есть узлы, связи, свойства, индексы и язык запросов Cypher. Кроме обычных графовых индексов Neo4j поддерживает vector indexes, то есть может сам искать объекты по близости embedding-векторов. Официальная документация Neo4j прямо описывает similarity search через vector index. citeturn793832view1  
https://neo4j.com/docs/cypher-manual/current/indexes/search-indexes/vector-indexes/

**RAG** отвечает на другой вопрос: *как дать генеративной модели внешнее знание во время inference?* В исходной работе Retrieval-Augmented Generation модель сочетала parametric memory самой языковой модели с non-parametric memory, извлекаемой во время запроса. Это архитектурный паттерн, а не тип базы данных. citeturn793832view0  
https://arxiv.org/abs/2005.11401

Поэтому утверждение:

> «Neo4j вместо RAG»

примерно такого же типа, как «PostgreSQL вместо API». Иногда за ним скрывается разумная архитектурная идея, но сами категории не взаимоисключающие.

### RAG прекрасно строится поверх Neo4j

Это не теоретическая возможность, а официально поддерживаемый сценарий Neo4j. В `neo4j-graphrag` доступны разные retriever’ы, включая:

| Retriever | Что делает на запросе | Это RAG? |
|---|---|---|
| `VectorRetriever` | Ищет ближайшие объекты в Neo4j vector index | Да |
| `VectorCypherRetriever` | Сначала semantic vector search, затем Cypher расширяет найденные узлы соседями/связями | Да |
| `HybridRetriever` | Совмещает vector и full-text search | Да |
| `HybridCypherRetriever` | Hybrid search, затем graph traversal через Cypher | Да |
| `Text2CypherRetriever` | LLM переводит вопрос в Cypher, БД выполняет запрос, записи возвращаются в контекст LLM | Да, если затем LLM формирует ответ |
| `ToolsRetriever` | LLM выбирает подходящий retriever/tool, например vector search или Cypher | Да, когда результат используется для генерации |

Официальная документация описывает `VectorCypherRetriever` именно как vector similarity search с последующим retrieval query для получения дополнительного графового контекста; `HybridRetriever` использует одновременно vector и full-text indexes. citeturn901402view0turn901402view1  
https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_rag.html

Особенно показателен `Text2CypherRetriever`: Neo4j пишет, что сначала LLM генерирует Cypher, затем запрос выполняется, а полученные записи добавляются в контекст другой LLM, которая формирует ответ. То есть Neo4j сам называет это **retriever** внутри GraphRAG pipeline. citeturn901402view2  
https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_rag.html

Это буквально RAG, только retrieval не обязательно vector-based.

### Когда это уже не RAG

Есть важная граница.

Если пользователь спрашивает:

> «Сколько активных клиентов из Германии имеют просроченные счета?»

и система просто выполняет заранее проверенный Cypher:

```cypher
MATCH (c:Customer)-[:HAS_INVOICE]->(i:Invoice)
WHERE c.country = 'DE'
  AND c.active = true
  AND i.status = 'OVERDUE'
RETURN count(DISTINCT c)
```

а затем показывает число без LLM — это **обычный database query**, не RAG и не generation.

Если LLM только выбирает функцию вроде:

```text
count_overdue_customers(country="DE")
```

а функция выполняет детерминированный Cypher, это разумнее называть **tool-augmented generation** или agent/tool use.

Если же результат Cypher добавляется в prompt модели, после чего модель формирует естественно-языковой ответ, логически это снова схема:

**retrieve → augment context → generate**.

Поэтому «мы перестали использовать embeddings» и «мы перестали использовать RAG» — совершенно разные утверждения.

### MCP ничего принципиально не меняет

Neo4j MCP предоставляет tools для просмотра schema и исполнения Cypher. Сам MCP — интерфейс между моделью/клиентом и БД, а не алгоритм retrieval. Официальная документация Neo4j перечисляет tools вроде schema inspection и read/write Cypher; MCP может использоваться и без AI как протокол доступа. citeturn793832view16turn793832view17  
https://neo4j.com/docs/mcp/current/  
https://neo4j.com/docs/mcp/current/tools/

Архитектурно:

```text
LLM
 ↓ tool call
MCP server
 ↓
Neo4j / Cypher
 ↓
records
 ↓
LLM answer
```

— это всё ещё внешний retrieval для модели, даже если слова RAG в слайде нет.

## Что на самом деле называется GraphRAG

Термин **GraphRAG** стал зонтичным. Он не означает «RAG с Neo4j» и даже не означает один общий retrieval algorithm.

### Microsoft GraphRAG

Microsoft GraphRAG исходно ориентирован не столько на классические lookup-вопросы, сколько на **global sensemaking** по большому корпусу.

Во время indexing стандартный pipeline:

- разбивает исходные тексты;
- LLM извлекает entities;
- LLM извлекает relationships;
- объединяет описания сущностей и связей;
- кластеризует graph communities;
- LLM заранее пишет summaries для communities. citeturn805381view0turn805381view2

Это дорогой preprocessing. Microsoft прямо пишет, что standard GraphRAG использует LLM для entity extraction, relationship extraction, entity/relationship summarisation и community-report generation. citeturn805381view0  
https://github.com/microsoft/graphrag/blob/main/docs/index/methods.md

На query-time есть принципиально разные режимы.

**Global Search** берёт precomputed community reports, прогоняет вопрос по группам summaries и затем делает reduce/aggregation. По сути это map-reduce над иерархическими обзорами корпуса. citeturn805381view2turn793832view4  
https://www.microsoft.com/en-us/research/blog/graphrag-new-tool-for-complex-data-discovery-now-on-github/  
https://github.com/microsoft/graphrag/blob/main/docs/query/overview.md

Он хорош для вопросов вроде:

> Какие основные темы, риски и противоречия проходят через весь набор документов?

**Local Search** начинается с конкретных entities и собирает вокруг них графовый контекст плюс исходный текст. Microsoft прямо описывает local search как сочетание structured KG information и unstructured source text. citeturn793832view5  
https://github.com/microsoft/graphrag/blob/main/docs/query/local_search.md?utm_source=chatgpt.com

То есть даже flagship GraphRAG Microsoft **не отказался от исходного текста**.

Позднейшие варианты Microsoft дополнительно смещаются в сторону более дешёвого retrieval. Например LazyGraphRAG переносит generative reasoning с index-time на query-time; Microsoft сообщает, что в их собственной оценке стоимость индексации снизилась до **0,1%** стоимости full GraphRAG. Это vendor-reported relative cost, а не универсальная цена. (https://www.microsoft.com/en-us/research/story/the-evolution-of-graphrag-advancing-systems-and-evaluation-together/) citeturn805381view1

Новейшая линия Microsoft GraphRAG Zero идёт ещё дальше: Microsoft заявляет, что она устраняет LLM calls при indexing и может конфигурироваться без LLM calls даже для retrieval. Это полезно как иллюстрация: GraphRAG — уже семейство retrieval architectures, а не конкретный «knowledge graph + Cypher». citeturn805381view1  
https://www.microsoft.com/en-us/research/story/the-evolution-of-graphrag-advancing-systems-and-evaluation-together/

### Neo4j GraphRAG Python package

Neo4j `neo4j-graphrag` значительно более общий по смыслу. Это toolkit, внутри которого можно собрать несколько retrieval-паттернов.

На query-time:

**`VectorRetriever`**

```text
question
→ embedding
→ Neo4j vector index
→ nearest nodes
→ LLM
```

**`VectorCypherRetriever`**

```text
question
→ embedding
→ nearest seed nodes
→ Cypher traversal from seeds
→ richer context
→ LLM
```

Это один из наиболее практичных гибридов: semantic search решает проблему «с чего начать», а graph traversal — «что связанное с найденным объектом нужно подтянуть». Neo4j документирует именно такую последовательность. citeturn901402view0  
https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_rag.html

**`HybridRetriever`**

```text
vector search
      +
full-text search
      ↓
 merged result
      ↓
     LLM
```

Это всё ещё почти классический hybrid RAG. citeturn901402view1

**`Text2CypherRetriever`**

```text
question
→ LLM generates Cypher
→ execute against graph
→ records
→ answer LLM
```

Neo4j отдельно предупреждает, что LLM-generated Cypher **не гарантированно синтаксически корректен**. citeturn901402view2  
https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_rag.html

Именно здесь часто появляется meetup-формулировка «больше не нужен RAG»: vector retrieval действительно может отсутствовать, но retrieval из базы остаётся.

### Graphiti и Zep

Graphiti решает несколько другую задачу: **динамическую память и temporal knowledge graph** для агентов.

Его модель содержит:

- entities;
- facts/relationships;
- source episodes для provenance;
- temporal validity;
- обновление графа по мере поступления новых событий. citeturn430249view2  
https://github.com/getzep/graphiti/blob/main/README.md

Ключевая особенность — **bi-temporal representation**. Graphiti различает время, когда факт был действителен в реальном мире, и историю его появления/изменения в системе; старые факты могут инвалидироваться, оставаясь доступными для исторических запросов. Официальный README прямо называет это explicit bi-temporal tracking. citeturn901402view3  
https://github.com/getzep/graphiti/blob/main/README.md

Поэтому запрос вроде:

> Кто был менеджером Alice на момент подписания контракта?

естественно ложится на temporal graph, если соответствующий факт был извлечён правильно.

На query-time Graphiti комбинирует **semantic search + keyword search + graph traversal**, то есть это опять не противопоставление graph vs retrieval, а hybrid retrieval. citeturn430249view2

Zep — коммерческий context layer вокруг той же идеи; Graphiti является open-source graph construction framework внутри экосистемы Zep. citeturn430249view2

### LightRAG

LightRAG строит knowledge graph из текста и использует несколько retrieval modes.

В актуальном проекте есть:

- `local` — entity-focused retrieval;
- `global` — broader relationship/theme retrieval;
- `hybrid` — объединяет local и global;
- `naive` — обычный vector/chunk RAG;
- `mix` — смешивает graph retrieval и naive vector retrieval. citeturn793832view9  
https://github.com/hkuds/lightrag

То есть собственная архитектура LightRAG не доказывает тезис «vector RAG больше не нужен»: один из рекомендуемых режимов **намеренно смешивает графовый и обычный chunk retrieval**. citeturn793832view9

### HippoRAG 2

HippoRAG 2 принципиально отличается и от Microsoft GraphRAG, и от обычного text2cypher.

Во время indexing LLM извлекает triples из passages, после чего строится open knowledge graph. На query-time:

```text
question
   ↓
embedding similarity to passages + triples
   ↓
candidate seed nodes
   ↓
LLM-based recognition-memory filtering
   ↓
Personalized PageRank over KG
   ↓
ranked passages
   ↓
answer generation
```

Это описание буквально соответствует архитектуре paper: embeddings выбирают seed passages/triples, LLM фильтрует triples, Personalized PageRank распространяет relevance по graph, а конечным retrieval result снова становятся **passages**. citeturn430249view3  
https://arxiv.org/abs/2502.14802

Поэтому HippoRAG — хороший контрпример против тезиса «graph replaces RAG». Граф здесь **улучшает retrieval для RAG**.

### Сводка: что происходит именно на query-time

| Система | Основной query-time mechanism | Что получает LLM |
|---|---|---|
| Microsoft GraphRAG Global | Map-reduce по community reports | summaries/claims |
| Microsoft GraphRAG Local | Entity-centric graph context + source text | graph facts + chunks |
| Neo4j VectorRetriever | vector nearest-neighbour search | найденные records |
| Neo4j VectorCypher | vector seeds → Cypher expansion | расширенный graph context |
| Neo4j Text2Cypher | NL → generated Cypher → execution | DB records |
| Graphiti/Zep | temporal + semantic + keyword + graph retrieval | temporally relevant facts/context |
| LightRAG | local/global graph retrieval, часто hybrid/mix | entities, relations, text |
| HippoRAG 2 | embeddings → triple filtering → PPR | ranked passages |

Это ключевой вывод: **“GraphRAG” описывает класс систем, а не единый алгоритм.**

## Когда граф действительно заменяет vector RAG

Графовая модель особенно сильна, когда семантика вопроса уже совпадает со структурой данных.

### Точные отношения

Если в графе есть:

```text
Alice -[:REPORTS_TO]-> Bob
Bob   -[:REPORTS_TO]-> Carol
```

вопрос:

> «Кому в итоге подчиняется Alice?»

можно решить traversal’ом. Semantic similarity здесь почти ничего полезного не добавляет.

Аналогично:

- кто владеет компанией;
- какие suppliers зависят от конкретной component;
- какие services downstream от failed service;
- какие препараты связаны с target;
- какой customer связан с contract и invoice;
- какие сотрудники входят в цепочку reporting.

Это graph-native questions. citeturn901402view0turn185634view1

### Aggregation и counts

Вопрос:

> «Сколько клиентов купили продукт X после события Y?»

лучше выражается Cypher predicate + aggregation, чем top-k vector retrieval.

Vector search по определению возвращает **похожую выборку**, а не гарантированно полный set satisfying predicate. Если бизнес-вопрос требует `COUNT`, `SUM`, `MIN`, `MAX`, distinct set или exhaustive filtering, sampling через embeddings может быть концептуально неправильным.

При хорошо смоделированных данных SQL/Cypher должен быть source of truth, а LLM — лишь интерфейсом.

### Multi-hop relations

Для:

> person → company → subsidiary → supplier → sanctioned owner

граф явно представляет path constraints. Vector embeddings могут найти тексты, где отдельные части цепочки похожи на вопрос, но не гарантируют совместное восстановление всей relation path.

Именно на задачах complex reasoning независимый GraphRAG-Bench показывает ситуации, где graph systems обходят plain RAG, хотя результат сильно зависит от конкретного GraphRAG. Например на его Novel Dataset accuracy для complex reasoning была **42,93** у reranked RAG и **50,93** у Microsoft GraphRAG Local; это абсолютные benchmark scores, не проценты продуктовой точности. (https://arxiv.org/abs/2506.05690) citeturn185634view1

### Temporal validity

Граф особенно полезен, когда отношения имеют:

```text
valid_from
valid_to
recorded_at
invalidated_at
```

Тогда вопрос:

> «Кто был CEO компании, когда договор вступил в силу?»

может быть сформулирован как relation traversal плюс temporal predicate.

Graphiti специально поддерживает validity windows и bi-temporal history. citeturn430249view2turn901402view3

Здесь обычный vector search имеет фундаментальную проблему: similarity между вопросом и chunk почти ничего не говорит о том, **был ли факт истинным на нужную дату**.

### Когда можно убрать LLM из answer path вообще

Если вопрос можно надёжно свести к parameterised query:

```text
get_reporting_chain(employee_id)
count_overdue_invoices(country, date)
get_owner_at(company_id, date)
```

лучший production design часто:

```text
NL question
→ intent classifier/tool selection
→ typed parameters
→ validated Cypher template
→ deterministic result
```

или даже обычный UI без LLM.

В этом случае граф действительно помогает «убрать RAG», но потому что задача **вообще не нуждается в генеративном retrieval pipeline**.

Это значительно сильнее с точки зрения correctness, чем свободный Text2Cypher.

### Когда graph НЕ заменяет vector/text RAG

#### Неструктурированные документы

Представьте сотни:

- contracts;
- PDFs;
- support tickets;
- research reports;
- emails;
- meeting transcripts.

Пользователь спрашивает:

> «Где клиенты неформально жалуются, что onboarding кажется сложным?»

Если «perceived onboarding friction» никогда не было извлечено в graph entity/property, Cypher искать просто нечего.

Vector search при этом может находить paraphrases:

- «setup was confusing»;
- «too many steps»;
- «we got lost during configuration»;
- «activation process took forever».

Graph database не создаёт семантическое содержание автоматически.

#### Fuzzy semantic questions

> «Какие документы по смыслу похожи на эту стратегию?»

> «Где автор выражает сомнение, не используя слово “сомнение”?»

> «Найди обсуждения с похожей проблемой, даже если термины разные».

Это естественная область dense retrieval, rerankers и lexical+dense hybrid search.

Именно поэтому Neo4j сам предоставляет vector indexes, `VectorRetriever`, `HybridRetriever` и `VectorCypherRetriever`. citeturn793832view1turn901402view1

#### Информация не попала в граф

Knowledge graph — **lossy representation**, если он извлечён из текста.

Исходник:

> Alice hesitated to approve the deal because the regulatory position remained unclear, although she thought the commercial case was strong.

Extractor может сохранить:

```text
Alice — APPROVED? → Deal
Deal — HAS_RISK → Regulation
```

и потерять:

- hesitation;
- causal nuance;
- strength of belief;
- contrast between regulatory and commercial opinion.

После этого никакой graph traversal не восстановит потерянную деталь.

Microsoft сама отмечает, что LazyGraphRAG сохраняет original source text до query-time именно потому, что детали могут теряться при repeated summarisation. citeturn805381view1

### Что обычно означает “drop RAG” на vendor meetup

На практике я бы переводил такую фразу так:

> **«Для части запросов нам больше не нужен top-k vector search по chunks».**

Это может быть совершенно верно.

Но она часто превращается на слайде в:

> **«Нам больше не нужен retrieval-augmented generation».**

А это уже семантическая подмена, если система продолжает:

```text
user question
→ retrieve records/subgraph
→ put records in LLM context
→ generate answer
```

Retrieval изменился. RAG как архитектурный принцип — нет.

## Что показывают бенчмарки без vendor gloss

Здесь особенно важно не смешивать разные метрики. `Recall@k`, execution accuracy Text2Cypher, answer accuracy, LLM-judge win rate, comprehensiveness и token F1 отвечают на разные вопросы.

### Microsoft GraphRAG: сильная победа, но на специально подходящей задаче

В первоначальной оценке Microsoft сравнивала GraphRAG с naive vector RAG на **global sensemaking questions**.

Microsoft сообщает, что GraphRAG выигрывал у naive RAG по comprehensiveness и diversity примерно в **70–80%** pairwise comparisons. Это LLM-as-a-judge win rate, а не factual-answer accuracy. (https://www.microsoft.com/en-us/research/blog/graphrag-new-tool-for-complex-data-discovery-now-on-github/) citeturn805381view2

Та же работа сообщает, что intermediate/low-level community summaries использовали примерно **20–70%** token budget сравнительного hierarchical source-text summarisation, а top-level summaries — примерно **2–3%**; эти цифры относятся к конкретному experimental setup Microsoft. (https://www.microsoft.com/en-us/research/blog/graphrag-new-tool-for-complex-data-discovery-now-on-github/) citeturn805381view2

Но benchmark questions создавались именно для whole-dataset sensemaking, где naive top-k vector RAG архитектурно слаб. Microsoft сама позже показала более сбалансированную картину: vector retrieval лучше на local questions, GraphRAG Global Search — на global questions. В их следующей evaluation использовалось **200 вопросов** по корпусу почти из **1 400 news articles**. (https://www.microsoft.com/en-us/research/story/the-evolution-of-graphrag-advancing-systems-and-evaluation-together/) citeturn805381view1

Это важнее headline win rate: **победитель меняется вместе с типом вопроса**.

### GraphRAG-Bench: независимая картина гораздо менее однозначна

GraphRAG-Bench специально сравнивает plain RAG и несколько graph-based методов на fact retrieval, complex reasoning, contextual summarisation и creative generation. citeturn185634view1  
https://arxiv.org/abs/2506.05690

На Novel Dataset:

| Задача | RAG + rerank | MS GraphRAG Local | MS GraphRAG Global | HippoRAG 2 |
|---|---:|---:|---:|---:|
| Fact retrieval accuracy | **60,92** | 49,29 | 36,92 | 60,14 |
| Complex reasoning accuracy | 42,93 | 50,93 | 43,17 | **53,38** |
| Contextual summarisation accuracy | 51,30 | **64,40** | 56,87 | 64,10 |
| Creative generation accuracy | 38,26 | 39,10 | 41,11 | **48,28** |

Все числа в этой таблице взяты из одного benchmark setup: https://arxiv.org/abs/2506.05690 citeturn185634view1

Это почти идеальный ответ на meetup claim:

- для **fact retrieval** plain RAG здесь лучше Microsoft GraphRAG;
- для **complex reasoning** граф помогает;
- для **contextual summarisation** Microsoft Local заметно лучше;
- конкретная graph architecture имеет огромное значение.

На Medical Dataset картина ещё жёстче: fact-retrieval accuracy у reranked RAG была **64,73**, у MS GraphRAG Local **38,63**, у Global **16,42**, а у HippoRAG 2 **66,28**. (https://arxiv.org/abs/2506.05690) citeturn430249view4

То есть даже фраза «GraphRAG лучше RAG» слишком грубая: **один GraphRAG может проигрывать vanilla baseline там, где другой graph retriever выигрывает**.

Ещё интереснее retrieval metrics. В complex-reasoning части Novel Dataset MS GraphRAG Global имел высокий recall **86,68**, но relevance всего **14,36**; reranked RAG — recall **64,47** и relevance **82,08**. (https://arxiv.org/abs/2506.05690) citeturn185634view1

Это характерный GraphRAG trade-off:

> граф может принести **больше потенциально связанного материала**, но одновременно засорить prompt огромным количеством нерелевантного контекста.

### LightRAG: хорошие author-reported результаты, но не без поражений

В опубликованной работе LightRAG авторы делают pairwise LLM-judge comparison с GraphRAG.

По общей оценке LightRAG выигрывал у GraphRAG на трёх наборах с частотой **54,8%**, **52,0%** и **52,8%**, но на Mix dataset результат был **49,6%** для LightRAG против **50,4%** для GraphRAG. (https://aclanthology.org/2025.findings-emnlp.568.pdf#page=6) citeturn697039view0

То есть даже собственная таблица LightRAG не показывает универсального dominance.

Против naive RAG в той же author evaluation LightRAG выглядел существенно сильнее: overall win rates **67,6%**, **61,2%**, **84,8%** и **60,0%** на четырёх корпусах. Это снова LLM-as-a-judge pairwise metric, а не exact-answer accuracy. (https://aclanthology.org/2025.findings-emnlp.568.pdf#page=6) citeturn697039view0

### HippoRAG 2: multi-hop retrieval действительно сильнее dense baseline

Авторы HippoRAG 2 сравнивают систему с сильным dense retriever NV-Embed-v2. Они сообщают прирост `Recall@5` на **5,0 процентного пункта** на MuSiQue и **13,9 процентного пункта** на 2WikiMultiHopQA. (https://arxiv.org/abs/2502.14802) citeturn430249view3

Это логично согласуется с архитектурой: Personalized PageRank может распространять relevance по нескольким связанным nodes, вместо того чтобы ранжировать каждый passage независимо.

Но сам error analysis HippoRAG 2 показывает, насколько graph construction хрупок. В разобранной авторами выборке из **100 неудачных случаев**: в **26%** после triple filtering не оставалось supporting phrase, ещё в **18%** не оставалось ни одного supporting triple; примерно в **50%** случаев graph search всё равно не находил правильную поддержку, хотя значительная часть нужных phrases была связана с evidence. (https://arxiv.org/abs/2502.14802) citeturn793832view10

То есть multi-hop retrieval улучшается только при условии, что нужная структура была корректно извлечена.

### Более поздние reproduction-style результаты уменьшают уверенность в headline numbers

В более поздней large-scale evaluation HippoRAG 2 получил `Recall@5` **50,2** на MuSiQue, **70,4** на 2Wiki и **65,7** на HotpotQA; это нельзя напрямую сравнивать с оригинальной таблицей как «репликацию один к одному», потому что отличаются experimental setup и corpus scale, но результат хорошо показывает, что absolute scores сильно зависят от implementation/evaluation conditions. (https://aclanthology.org/2026.findings-aacl.90.pdf#page=7) citeturn697039view2

Именно поэтому vendor slide с одной цифрой «+X%» почти всегда недостаточен.

### Есть и прямые отрицательные scaling results

Контролируемая scaling study, опубликованная в **2026** (https://arxiv.org/abs/2607.26497), сравнивает lexical, dense/standard retrieval, graph-based и agentic paradigms при увеличении corpus size в одном evaluation harness. Год — часть библиографического контекста источника. citeturn185634view0

Авторы построили ladder из **28** corpus tiers — от примерно **1 000** до **512 000** документов. (https://arxiv.org/abs/2607.26497) citeturn185634view0

В этом setup BM25 оказался low-cost Pareto frontier на каждом измеренном масштабе и с середины scale лидировал по accuracy; тяжёлые graph builders потребляли до **24,6 generative LLM tokens на каждый indexed corpus token**, но некоторые не смогли пройти даже первые **2%** полного corpus. (https://arxiv.org/abs/2607.26497) citeturn185634view0

Это не означает «BM25 всегда лучше GraphRAG». Dataset и workload могут быть благоприятны для lexical evidence lookup. Но работа очень полезна как противоядие от тезиса «структурно более сложный retriever автоматически лучше».

### Text2Cypher пока нельзя считать надёжным semantic compiler

Для founder’а это, вероятно, самое важное engineering ограничение.

CypherGuard приводит результаты CypherBench, где zero-shot execution accuracy составляла **60,2%** для GPT-4o и **61,6%** для Claude 3.5 Sonnet. (https://arxiv.org/abs/2610.41755) citeturn185634view2

Даже более сильная система, которую авторы называют strong model, plateaued at **71,76%** в их анализе. (https://arxiv.org/abs/2610.41755) citeturn185634view2

CypherGuard, который не просто один раз просит модель сгенерировать Cypher, а проверяет структуру, выполняет query и делает database-grounded repair, достигает **88,50% execution accuracy**, что на **25,08 процентного пункта** выше zero-shot baseline того же backbone в их setup. (https://arxiv.org/abs/2610.41755) citeturn185634view2

Это показывает две вещи одновременно:

**Хорошая новость:** execution-feedback и structural validation резко помогают.

**Плохая новость:** «LLM сам напишет правильный Cypher» недостаточно надёжно даже на специализированном benchmark.

Причём синтаксис — не главная проблема. CypherGuard показывает пример, где query:

- валиден;
- соответствует schema;
- успешно выполняется;
- возвращает rows;

но из-за неверного направления/семантики relationship **дважды считает объекты**. citeturn185634view2

То есть `query executed successfully` ≠ `answer is correct`.

### Multi-turn Text2Cypher ещё слабее

CypherTurn проверяет не одиночные красивые prompts, а диалоговые analytics sessions. Benchmark содержит **721 session**, **5 927 turns**, **7 knowledge graphs** и **13 conversational phenomena**. (https://aclanthology.org/2026.emnlp-main.1186/) citeturn185634view3

Лучший evaluated model достиг только **64,7% execution accuracy**, а доля полностью корректных sessions осталась ниже **5%**. (https://aclanthology.org/2026.emnlp-main.1186/) citeturn185634view3

Для production это означает: text2cypher удобно использовать как **proposal generator**, но опасно считать его database oracle.

Для финансовых, compliance, medical, operational и других high-stakes aggregation запросов я бы предпочёл:

```text
LLM intent detection
        ↓
typed tool parameters
        ↓
allow-listed query/template
        ↓
database
```

вместо:

```text
arbitrary NL
   ↓
arbitrary generated Cypher
   ↓
production DB
```

## Стоимость, latency и failure modes

### Graph extraction — отдельная expensive ETL pipeline

Если исходные данные уже структурированы, граф может быть относительно дешёвым: relations создаются из существующих foreign keys/events/master data.

Но если graph строится **из текста с помощью LLM**, появляются дополнительные этапы:

```text
documents
→ chunking
→ entity extraction
→ entity resolution
→ relation extraction
→ deduplication
→ graph updates
→ optional community detection
→ optional summaries
```

Microsoft Standard GraphRAG использует LLM для entity extraction, relationship extraction, summarisation и community reports. Microsoft оценивает именно **graph extraction примерно в 75% indexing cost** standard pipeline. Это vendor estimate, не универсальная константа. (https://github.com/microsoft/graphrag/blob/main/docs/index/methods.md) citeturn805381view0

Microsoft отдельно показывает, насколько дешевле обычные embeddings в одном маленьком illustrative experiment: embedding всего текста *The Wizard of Oz* стоил **$0,0056** по использованным тогда ценам. Авторы подчёркивают, что это не полноценный benchmark и цены меняются. (https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/graphrag-costs-explained-what-you-need-to-know/4207978) citeturn430249view0

Важно не переносить эту сумму на production corpus — ценен здесь **порядок сложности pipeline**, а не абсолютная цена.

### Entity extraction errors

Типичные ошибки:

```text
"Apple"
```

может означать компанию, продуктовый бренд или фрукт;

```text
"OpenAI", "Open AI", "the company"
```

могут превратиться в разные entities;

```text
Alice became VP after Bob left
```

может быть извлечено без temporal ordering.

Ошибки на ingestion являются особенно неприятными, потому что graph traversal затем выглядит **детерминированно и убедительно**, хотя ходит по неверно построенной структуре.

HippoRAG 2 error analysis подтверждает этот класс проблемы: значимая часть ошибок появляется ещё до graph traversal из-за filtering/linking of supporting triples. citeturn793832view10  
https://arxiv.org/abs/2502.14802

### Entity resolution

Это отдельная проблема от extraction:

```text
IBM
International Business Machines
IBM Corp.
the company
```

Нужно решить, один это node или несколько.

False merge разрушает граф одним способом; missed merge — другим.

В vector RAG эти ошибки тоже существуют на retrieval level, но они не «затвердевают» в persistent knowledge structure так сильно.

### Relation extraction errors

Из предложения:

> Acme considered acquiring Beta but later abandoned the transaction.

плохой extractor может записать:

```text
Acme -[:ACQUIRED]-> Beta
```

После этого Cypher честно вернёт ложь.

Это фундаментальная причина, почему source provenance должен храниться рядом с graph facts.

Graphiti именно поэтому сохраняет raw episodes и связывает derived facts с provenance. citeturn430249view2

### Schema drift

Schema эволюционирует:

```text
WORKS_FOR
```

становится:

```text
EMPLOYED_BY
CONTRACTED_BY
SECONDMENT_TO
```

или relationship превращается из простого edge в entity с собственными properties.

Prompts, few-shot examples и generated Cypher, обученные на старой schema, начинают ошибаться.

Neo4j Text2Cypher принимает schema как explicit context, что уменьшает проблему, но не устраняет semantic drift. citeturn901402view2

MCP `get-schema` тоже помогает модели увидеть актуальную структуру, однако знание labels/relationship types не гарантирует понимания их бизнес-семантики. citeturn793832view17

### Cypher hallucination

Можно выделить несколько классов:

- несуществующий label;
- несуществующее property;
- неверное направление edge;
- неправильный join/path;
- fan-out, который размножает rows;
- двойной `count`;
- неверный temporal predicate;
- случайный `LIMIT`;
- неправильный aggregation scope;
- query, который успешно выполняется, но отвечает не на тот вопрос.

CypherGuard показывает, что структурные ошибки могут проходить syntax и schema checks и всё равно давать неверный numeric answer. citeturn185634view2

Поэтому `EXPLAIN`, schema validation и execution retry полезны, но не являются proof of correctness.

### Latency

GraphRAG latency складывается не столько из «графовая БД медленная», сколько из числа этапов:

```text
LLM query interpretation
→ embedding or entity linking
→ graph lookup/traversal
→ optional reranking
→ optional secondary LLM
→ final generation
```

В одном Microsoft GraphRAG experiment local/global queries занимали примерно **20–24 секунды**, причём initial retrieval занимал около **10–15 секунд** до начала streaming. Это конкретный старый implementation experiment и не должно восприниматься как современная latency Neo4j или всех GraphRAG systems. (https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/graphrag-costs-explained-what-you-need-to-know/4207978) citeturn430249view0

Graphiti, наоборот, проектируется под incremental temporal retrieval и заявляет значительно более лёгкую query path, но его собственные latency claims являются vendor/project claims и зависят от backend, corpus и search configuration. citeturn901402view3

### Prompt explosion

Graph traversal может найти **слишком много** связанного материала.

GraphRAG-Bench особенно полезен здесь. Его таблица prompt statistics сообщает для Novel dataset средний prompt size:

- vector RAG: **879 tokens**;
- MS GraphRAG Local: **38 707 tokens**;
- HippoRAG 2: **1 008 tokens**;
- LightRAG: **100 832 tokens**.  
(https://arxiv.org/abs/2506.05690) citeturn430249view4

Но с Microsoft GraphRAG Global в самой paper есть внутренняя несогласованность: таблица показывает **331 375 tokens**, тогда как соседний текст говорит о maximum примерно **4×10⁴ tokens**. (https://arxiv.org/abs/2506.05690) citeturn430249view4

Я бы **не использовал GraphRAG-Bench Global token number для budget planning**, пока не выяснено, что именно измерялось в таблице и тексте. Это хороший пример того, почему даже peer-reviewed-looking benchmark tables надо проверять на внутреннюю согласованность.

### Community summaries могут потерять detail

GraphRAG часто преобразует:

```text
source documents
→ extracted facts
→ community
→ generated summary
```

Каждый abstractive layer может удалить редкий, но важный detail.

Microsoft сама отмечает, что LazyGraphRAG сохраняет source text до query-time и тем самым удерживает детали, которые могут теряться из-за repeated summarisation. citeturn805381view1

### Сложность обновления

Для vector RAG обновление документа часто означает:

```text
rechunk
→ re-embed affected chunks
→ replace vectors
```

Для generated KG изменение текста потенциально требует:

```text
re-extract entities
→ reconcile identities
→ reconcile relationships
→ invalidate old facts
→ recompute communities
→ potentially regenerate summaries
```

Temporal architectures вроде Graphiti специально создавались, чтобы делать это incremental и сохранять историю, а не перестраивать весь graph. citeturn430249view2

## Вердикт: что означает «graph DB позволяет выбросить RAG»

| Утверждение | Вердикт | При каких условиях |
|---|---|---|
| **«Neo4j заменяет RAG»** | **Маркетинг / категориальная ошибка** | Neo4j — data/query layer; RAG — application pattern |
| **«Neo4j позволяет отказаться от отдельной vector DB»** | **Часто правда** | Если возможности Neo4j vector index подходят по scale, latency и filtering requirements |
| **«Neo4j позволяет отказаться от embeddings»** | **Зависит** | Да для exact graph-native queries; нет для fuzzy semantic discovery |
| **«Cypher заменяет vector retrieval»** | **Да, для части вопросов** | Когда entities, relations и predicates уже представлены в schema |
| **«Cypher лучше для counts и aggregations»** | **Обычно да** | При полном и корректном graph data; vector top-k не является exhaustive query engine |
| **«Graph traversal лучше для multi-hop»** | **Часто, но не автоматически** | Если нужные edges были корректно извлечены и entity resolution работает |
| **«Temporal KG лучше для вопросов “что было истинно тогда?”»** | **Да, если temporal semantics моделируются явно** | Нужны validity intervals/provenance; Graphiti — пример такой архитектуры |
| **«Text2Cypher превращает natural language в надёжный DB interface»** | **Пока нет** | Benchmark execution accuracy и multi-turn results показывают существенный error rate citeturn185634view2turn185634view3 |
| **«GraphRAG всегда лучше vector RAG»** | **Неверно** | GraphRAG-Bench показывает победы и поражения в зависимости от task и implementation citeturn185634view1 |
| **«Microsoft GraphRAG доказал superiority GraphRAG вообще»** | **Нет** | Первоначальная сильная победа относится прежде всего к global sensemaking и LLM-judge metrics citeturn805381view2 |
| **«GraphRAG не нужен для local factual lookup»** | **Часто верно** | Microsoft сама отмечает преимущество vector retrieval на local questions citeturn805381view1 |
| **«Graph + vector в одном Neo4j — разумная архитектура»** | **Да, часто наиболее практичный вариант** | Semantic retrieval находит seed, Cypher достаёт structurally related context citeturn901402view0 |
| **«Если LLM получает records из Cypher и затем отвечает, RAG исчез»** | **Нет** | Retrieval изменился с vector на structured retrieval; augmentation остаётся |
| **«Если Cypher напрямую возвращает окончательный ответ, RAG можно убрать»** | **Да** | При детерминированном DB answer generation вообще может быть ненужна |
| **«MCP отменяет RAG»** | **Нет** | MCP лишь предоставляет LLM/tooling доступ к data/query functions citeturn793832view16turn793832view17 |

Для практической архитектуры я бы разделял запросы не по лозунгу «graph или RAG», а по **семантике вопроса**:

```text
                         User question
                              │
                    query/intention router
                              │
          ┌───────────────────┼────────────────────┐
          │                   │                    │
   exact structured       fuzzy semantic      mixed / multi-hop
          │                   │                    │
   Cypher / typed tool   vector + lexical    vector seeds
          │                   │               + graph expansion
          └───────────────────┼────────────────────┘
                              │
                    source-grounded answer
```

Это также соответствует направлению самих Neo4j tools: `ToolsRetriever` умеет выбирать между vector retrieval и Text2Cypher, а не заставляет все вопросы проходить через один retrieval mechanism. citeturn901402view2

Если сформулировать meetup claim максимально точно:

> **Графовая БД может позволить отказаться от vector-only RAG для вопросов, ответ на которые уже представлен в виде точной структуры graph. Она не устраняет необходимость retrieval для LLM и не заменяет semantic retrieval по неструктурированному тексту. В реальных knowledge systems наиболее устойчивой архитектурой чаще оказывается routing/hybrid: deterministic Cypher для structured questions, vector/full-text retrieval для fuzzy text questions и graph-augmented retrieval для multi-hop/contextual questions.**

Это не компромисс ради компромисса. Независимые benchmark results показывают именно task-dependent frontier: plain retrieval может выигрывать fact lookup и масштабирование; graph methods выигрывают некоторые relational, multi-hop и corpus-level synthesis tasks; конкретные GraphRAG implementations заметно отличаются друг от друга. citeturn185634view1turn185634view0

## Ограничения исследования и источники

Главное ограничение всех сравнений — **нет единого “GraphRAG benchmark” с одинаковыми corpus, embeddings, reader LLM, context budget, indexing budget и judge**. Поэтому числа Microsoft GraphRAG, LightRAG, HippoRAG и независимых benchmark papers нельзя складывать в одну leaderboard. Их полезно читать как evidence о *режимах, где архитектуры сильны или слабы*, а не как абсолютную оценку продукта.

LLM-as-a-judge метрики вроде comprehensiveness/diversity особенно чувствительны к стилю и длине ответа; exact execution accuracy Text2Cypher измеряет совсем другое. В этом отчёте я поэтому не трактовал Microsoft pairwise win rates как factual QA accuracy. citeturn805381view2

Часть данных — author/vendor-reported: в частности первоначальные результаты Microsoft GraphRAG, Graphiti claims и HippoRAG/LightRAG primary papers. Для баланса я использовал GraphRAG-Bench, later large-scale comparisons и CypherTurn, где результаты существенно менее рекламные. citeturn185634view1turn185634view0turn185634view3

У GraphRAG-Bench обнаружена внутренняя несогласованность между table и prose по размеру prompt Microsoft Global; поэтому эту конкретную величину я не считаю надёжной для capacity planning. citeturn430249view4

**Открытые первичные и официальные источники:**

1. Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*  
   https://arxiv.org/abs/2005.11401

2. Neo4j Cypher Manual — Vector indexes  
   https://neo4j.com/docs/cypher-manual/current/indexes/search-indexes/vector-indexes/

3. Neo4j GraphRAG Python — RAG user guide  
   https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_rag.html

4. Microsoft, *From Local to Global: A Graph RAG Approach to Query-Focused Summarization*  
   https://arxiv.org/abs/2404.16130

5. Microsoft GraphRAG — Query overview  
   https://github.com/microsoft/graphrag/blob/main/docs/query/overview.md

6. Microsoft GraphRAG — Local search  
   https://github.com/microsoft/graphrag/blob/main/docs/query/local_search.md?utm_source=chatgpt.com

7. Microsoft GraphRAG — Indexing methods  
   https://github.com/microsoft/graphrag/blob/main/docs/index/methods.md

8. Microsoft Research — GraphRAG introduction and original evaluation  
   https://www.microsoft.com/en-us/research/blog/graphrag-new-tool-for-complex-data-discovery-now-on-github/

9. Microsoft Research — evolution, LazyGraphRAG and GraphRAG Zero  
   https://www.microsoft.com/en-us/research/story/the-evolution-of-graphrag-advancing-systems-and-evaluation-together/

10. Microsoft — GraphRAG cost analysis  
    https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/graphrag-costs-explained-what-you-need-to-know/4207978

11. Graphiti official repository  
    https://github.com/getzep/graphiti/blob/main/README.md

12. Zep / Graphiti paper  
    https://arxiv.org/abs/2501.13956

13. LightRAG paper, ACL Anthology  
    https://aclanthology.org/2025.findings-emnlp.568/

14. LightRAG benchmark table  
    https://aclanthology.org/2025.findings-emnlp.568.pdf#page=6

15. LightRAG official repository  
    https://github.com/hkuds/lightrag

16. HippoRAG 2, *From RAG to Memory*  
    https://arxiv.org/abs/2502.14802

17. Later large-scale HippoRAG comparison  
    https://aclanthology.org/2026.findings-aacl.90.pdf#page=7

18. GraphRAG-Bench, *When to use Graphs in RAG*  
    https://arxiv.org/abs/2506.05690

19. Large-scale controlled RAG paradigm study  
    https://arxiv.org/abs/2607.26497

20. Neo4j — Text2Cypher benchmark discussion  
    https://neo4j.com/blog/developer/benchmarking-neo4j-text2cypher-dataset/

21. CypherBench, ACL Anthology  
    https://aclanthology.org/2025.acl-long.438/

22. CypherGuard — database-grounded Text2Cypher correction  
    https://arxiv.org/abs/2610.41755

23. CypherTurn — multi-turn Text2Cypher benchmark  
    https://aclanthology.org/2026.emnlp-main.1186/

24. Neo4j MCP documentation  
    https://neo4j.com/docs/mcp/current/

25. Neo4j MCP tools documentation  
    https://neo4j.com/docs/mcp/current/tools/