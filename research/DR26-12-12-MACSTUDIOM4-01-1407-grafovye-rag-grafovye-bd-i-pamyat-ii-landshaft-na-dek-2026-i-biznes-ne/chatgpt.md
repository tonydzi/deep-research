# DR26-12-12-MACSTUDIOM4-01-1407 — raw report from chatgpt

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# Graph RAG, Graph Databases and AI Memory: Landscape as of 12 December 2026

## Executive synthesis and comparison with the Obsidian-vault benchmark

The strongest conclusion from the 2024–2026 literature is narrower than the slogan **“now is the time of GraphRAG”**. Graph structure is useful when the retrieval problem is genuinely relational: multi-hop joins, bridge entities, temporal relationships, corpus-level synthesis, entity-centric exploration, or queries whose evidence is distributed across passages. It is much less consistently useful for ordinary fact lookup, where a strong hybrid BM25+dense retriever plus reranking is difficult to beat on quality/cost. The best 2026 evaluations increasingly converge on a **query-routing** view rather than “GraphRAG everywhere”: use lexical/vector retrieval for local facts and invoke graph traversal, community summaries or agentic multi-step search when the query topology warrants it. GraphRAG-Bench’s authors explicitly observe that basic RAG can match GraphRAG on simple fact retrieval, while graph methods become more useful as structural reasoning requirements increase. (Source: https://arxiv.org/abs/2506.05690) citeturn687769view0

That pattern is unusually consistent with your Obsidian experiment. Your AllHops@5 rises from **0.436 for plain hybrid** to **0.493 for lightweight graph expansion** and **0.562 for Neo4j + Cypher expansion**, while the Neo4j hybrid retriever without useful traversal is only **0.398**. The important variable therefore appears not to be “using Neo4j” but **actually exploiting topology**. Your +0.21 graph advantage on bridge questions and −0.03 on single-fact retrieval is directionally almost exactly what the systematic 2025/2026 evaluations predict. Those values should not be numerically compared with published accuracy/F1 figures because the datasets and metrics differ.

A particularly useful systematic evaluation, *RAG vs. GraphRAG: A Systematic Evaluation and Key Insights*, reports retrieval accuracy on HotpotQA/Natural Questions of **88.60/86.70% for ordinary RAG**, versus **39.20/32.18% for KG-GraphRAG using triples alone**, **69.80/61.50% with triples plus source text**, and **88.60/83.30% for community-based global retrieval**. The paper attributes a substantial fraction of graph underperformance to incomplete graph construction: only roughly **65.8% of HotpotQA answer entities and 65.5% of NQ answer entities** were represented in the constructed KGs. Its QA results likewise show ordinary RAG at **64.78 F1 on NQ and 60.04 on HotpotQA**, RAPTOR at **60.04/61.31**, KG triples at **34.28/25.02**, KG triples+text at **50.27/42.60**, and community-local GraphRAG at **63.01/61.66**. The authors’ overall conclusion is that RAG is strong on detailed/single-hop questions while graph methods are more attractive for multi-hop or globally structured tasks. (Source: https://arxiv.org/abs/2502.11371) citeturn687769view1

That distinction also explains why your retrieval gain did not cleanly become an answer-quality gain in the separate 920-question experiment. Better **AllHops@5** tells us the evidence set is more often complete; it does not guarantee that a generator will use that evidence better, especially on already-easy fact questions. The two fact-answer figures you supplied, **64.8% and 63.9%**, are separated by less than one percentage point; because the mapping of each score to graph versus non-graph is not explicit enough to infer safely from the notation alone, I treat them only as evidence that **there was no material fact-answer improvement**, not as evidence for a particular directional effect. Published work similarly finds that retrieval gains, context recall and final answer accuracy can move differently. A 2026 independent/community benchmark, for example, found LightRAG context recall of **82.5%** on three multi-hop datasets while its answer accuracy average (**71.3%**) was statistically indistinguishable from a much cheaper hybrid+cross-encoder baseline (**71.2%**, with dataset-level 95% CIs around ±6–7 percentage points). (Source: https://github.com/michalwojdylak/rag-2026-benchmark) citeturn687769view5

Another important conclusion is infrastructural: **GraphRAG is an algorithmic pattern, not a requirement to buy or run a graph database.** Microsoft GraphRAG can materialise its index in files plus a vector store; RAPTOR is a tree; MemPalace stores a temporal graph in ordinary SQLite tables; PostgreSQL implementations use edge tables plus recursive CTEs and pgvector; Obsidian-oriented systems can expand wikilinks without any property-graph engine. Conversely, having a Neo4j/FalkorDB/Memgraph database does not make a retrieval system GraphRAG unless query-time graph structure is actually used.

I ran well over the requested 30 web searches and prioritised primary papers, official repositories and vendor documentation. Vendor benchmark figures below are explicitly labelled **vendor-reported/self-reported**; “unknown/not disclosed” means exactly that rather than zero.

## Graph RAG methods

### Microsoft GraphRAG: Global, Local, DRIFT and LazyGraphRAG

Microsoft’s original GraphRAG pipeline constructs a knowledge graph from chunks using LLM extraction of entities, relations and optionally claims; performs hierarchical community detection; generates summaries for entities/relations and communities; and embeds selected artefacts into a vector store. The standard index therefore spends considerable LLM budget before the first query. Microsoft’s current documentation describes the default outputs as tables—Parquet by default—plus the configured vector store; a Neo4j server is not intrinsic to the method. (Sources: https://microsoft.github.io/graphrag//index/overview/ ; https://github.com/microsoft/graphrag) citeturn868630search3turn868630search0

At query time, **Local Search** starts from semantically relevant entities and assembles neighbouring entities, relationships, community reports and raw text; it is aimed at entity-specific and fact-oriented questions. **Global Search** performs a map/reduce-style operation over hierarchical community reports and was designed for corpus-wide questions such as dominant themes or high-level implications. **DRIFT Search** combines local grounding with higher-level community context and iteratively generates follow-up questions, attempting to bridge the local/global divide. Microsoft also keeps a basic vector-search mode as a baseline. (Source: https://github.com/microsoft/graphrag/blob/main/docs/query/overview.md) citeturn868630search1

The cost problem led directly to **LazyGraphRAG**. Rather than LLM-extracting and LLM-summarising the graph during indexing, LazyGraphRAG extracts noun phrases/co-occurrence concepts with NLP, detects communities, and defers LLM relevance testing and query refinement until query time. Microsoft’s own November 2024 evaluation claims indexing cost identical to vector RAG and **0.1% of full GraphRAG indexing cost**; at vector-RAG-like query cost it reportedly beat all tested local methods, while a configuration comparable in quality to GraphRAG Global reportedly used **>700× lower query cost**. At **4% of Global Search query cost**, Microsoft reports that LazyGraphRAG outperformed all tested local and global methods. These are **Microsoft self-reported figures**, not independent replication. On 6 June 2025 Microsoft added an editor’s note saying LazyGraphRAG had been integrated into Microsoft Discovery and Azure Local public preview. (Source: https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/?trk=article-ssr-frontend-pulse_little-text-block) citeturn687769view4

Maintenance status matters in December 2026: the official Microsoft GraphRAG repository now describes the project as **largely in maintenance mode**, with emphasis on bug fixes and security rather than substantial new features. The repository also continues to warn that indexing can be expensive. The first public release was in July 2024. (Source: https://github.com/microsoft/graphrag) citeturn868630search0

**Fit:** Global Search remains conceptually strong for whole-corpus synthesis; Local/DRIFT are more appropriate where identifiable entities anchor the query. For an Obsidian vault, full community summarisation is hard to justify unless global thematic questions are common. Your bridge-question result argues for selective traversal, not necessarily full Microsoft-style indexing.

### LightRAG

LightRAG builds an entity-relation graph from chunks using LLM extraction, stores entity and relation representations along with source text, and maintains vector indexes for graph/text retrieval. Its distinctive query mechanism uses two levels: **low-level retrieval** around specific entities and relationships and **high-level retrieval** around broader concepts, combining graph structure with vector similarity. It was designed from the start to support incremental updates rather than requiring complete rebuilding. (Sources: https://arxiv.org/abs/2410.05779 ; https://github.com/HKUDS/LightRAG) citeturn763485view5turn868630search5

The repository remained active through 2025–2026, adding storage integrations such as PostgreSQL and MongoDB, richer chunking/heading handling and other operational features; Neo4j storage support had already appeared in late 2024. This distinguishes LightRAG from the now mostly maintenance-mode Microsoft repo. (Source: https://github.com/HKUDS/LightRAG) citeturn868630search5

Independent evidence is less spectacular than the headline claims around LightRAG. In the 2026 community benchmark using identical OpenSearch, embeddings and generator across methods, LightRAG scored **57.5 MuSiQue, 86.0 HotpotQA and 70.5 2Wiki**, giving a **71.3% multi-hop average**; hybrid+cross-encoder reranking scored **58.0, 87.0 and 68.5**, or **71.2% average**. LightRAG did have higher average context recall (**82.5% vs 71.0%**) but required approximately **22,850 input tokens and two LLM calls per question**, versus **1,513 tokens and one LLM call** for the reranked hybrid baseline; estimated query cost was **$17.41 vs $1.26 per 1,000 questions** under that benchmark’s model/pricing assumptions. The benchmark’s LightRAG build used thousands of LLM calls per dataset—for example **9,732 calls / ~$5.99 estimated** on its 1,354-chunk MuSiQue corpus. One MuSiQue LightRAG build was missing 64 of 1,354 chunks after an interrupted insertion, so those results should not be treated as definitive. (Source: https://github.com/michalwojdylak/rag-2026-benchmark) citeturn687769view5

**Fit:** LightRAG is a credible “graph + text + vectors” architecture, but the 2026 independent result does **not** show an across-the-board answer-quality advantage over a well-tuned hybrid baseline. It does show the same pattern as your vault: better evidence recall can coexist with very small answer-accuracy gains.

### HippoRAG and HippoRAG 2

HippoRAG was motivated by human long-term associative memory. Its key retrieval operation is graph propagation—principally personalised PageRank—over an extracted knowledge graph, allowing query concepts to activate connected evidence rather than relying only on nearest-neighbour similarity. HippoRAG 2 expands passage integration, improves graph construction/retrieval and uses online LLM assistance to address cases where earlier graph pipelines lost factual detail. (Sources: https://github.com/WeijianQ/HippoRAG2Official ; https://arxiv.org/abs/2502.14802) citeturn868630search6turn763485view2

The HippoRAG 2 paper reports a **7% improvement on associative-memory tasks over the strongest embedding baseline** and claims gains across factual, associative and sense-making queries. These are **author-reported paper results** and should not be conflated with the user’s AllHops@5 metric. The official implementation remained available in 2026; its roadmap still listed some infrastructure work such as broader vector-database integration. (Sources: https://arxiv.org/abs/2502.14802 ; https://github.com/WeijianQ/HippoRAG2Official) citeturn763485view2turn868630search6

GraphRAG-Bench is informative because it compares architectures rather than only author-specific benchmarks. It reports that HippoRAG 2 constructs much denser graphs than several competitors: average degree **8.75 on the Novel corpus and 13.31 on Medical**, versus Microsoft GraphRAG **1.48/1.82**, LightRAG **2.10/2.58**, Fast-GraphRAG **3.19/5.50**, and HippoRAG **1.73/2.06**. The paper argues that useful graph density can help retrieval/reasoning, but also explicitly finds that ordinary RAG remains competitive on simple factual retrieval. (Source: https://arxiv.org/abs/2506.05690) citeturn687769view0

Indexing cost is workload-dependent: graph extraction and embedding are upfront costs, while PageRank itself is computational rather than an LLM call. No single portable “tokens per document” figure exists in the official HippoRAG 2 sources I opened; therefore the correct value is **not disclosed as a universal constant**, not zero.

**Fit:** This is one of the methods most directly aligned with your bridge-query improvement: associative propagation is exactly the mechanism that should help when two otherwise weakly similar notes are joined by an intermediate concept.

### KAG from Ant Group/OpenSPG

KAG—Knowledge Augmented Generation—goes beyond a simple graph retriever. Its architecture combines an LLM-friendly knowledge representation, mutual indexing between chunks and the KG, a **logical-form-guided hybrid solver**, semantic reasoning/knowledge alignment and model-side enhancement. At query time it decomposes a request into structured reasoning operations and alternates graph reasoning with textual retrieval. (Sources: https://arxiv.org/abs/2409.13731 ; https://github.com/OpenSPG/kag) citeturn687769view3turn868630search7

The KAG paper reports **relative F1 improvements of 19.6% on 2WikiMultiHopQA and 33.5% on HotpotQA** over the selected RAG baselines. These are **author-reported results**, and because “relative improvement” is not the same metric as an absolute percentage-point gain, they should not be compared directly with your +0.21 AllHops@5 bridge delta. (Source: https://arxiv.org/abs/2409.13731) citeturn687769view3

OpenSPG’s repository is Apache-2.0 and remained active into 2026. A 17 April 2025 KAG v0.7 release introduced a “Lightweight Build”; the project reports an **89% reduction in construction token cost**, again a **vendor/author self-reported** relative figure rather than a universal absolute cost. (Source: https://github.com/OpenSPG/kag) citeturn868630search7

**Fit:** KAG is more compelling for enterprise/professional domains with explicit schemas and executable reasoning than for a loosely structured personal vault. It trades simplicity for controllable decomposition.

### RAPTOR

RAPTOR is often grouped with GraphRAG, although technically it is a **hierarchical tree RAG**, not a knowledge graph and not a graph-database architecture. It recursively embeds chunks, clusters related chunks, asks an LLM to summarise each cluster, then recursively clusters/summarises those summaries. Query-time retrieval can traverse the tree or retrieve from a “collapsed” set containing nodes from multiple levels; the paper found collapsed-tree retrieval generally stronger. (Source: https://arxiv.org/abs/2401.18059) citeturn687769view2

The original paper reports RAPTOR with GPT-4 at **55.7 F1 on QASPER**, +2.7 over DPR and +5.5 over BM25 in its comparison; on a controlled QuALITY experiment it reports **62.4**, +2.0 over DPR and +5.1 over BM25. A less controlled state-of-the-art comparison reported **82.6 on QuALITY vs a previous 62.3**, but that result includes model/system differences and is therefore less useful as a pure retrieval ablation. Around **4% of sampled summaries** were judged to contain minor hallucinations. The paper states indexing token use and build time scale approximately linearly with document length, because summaries are generated recursively. (Source: https://arxiv.org/abs/2401.18059) citeturn687769view2

The important 2026 counterpoint is that hierarchical organisation does not imply LLM summaries are necessary. A later “Tree Navigation Without LLM Summaries” study reports a cost-matched tree-navigation method outperforming the published RAPTOR variant at every tested multi-chunk retrieval budget while eliminating LLM summarisation at index time. That reinforces the broader trend toward **cheap structural indexes + selective expensive reasoning**, rather than heavy precomputation. (Source: https://arxiv.org/abs/2610.06902) citeturn685880academia56

### Graphiti and Zep

Graphiti constructs a **temporal knowledge graph** in which extracted facts retain provenance and temporal validity rather than being treated as timeless triples. It is designed for continuously changing agent/user memory: new episodes are extracted, entities resolved, facts added or invalidated, and query-time retrieval combines semantic, lexical and graph signals. (Sources: https://github.com/getzep/graphiti ; https://help.getzep.com/graphiti/getting-started/overview) citeturn685880search13turn685880search16

The Zep paper formalises this as a temporal KG memory system, explicitly addressing cases where relationships change over time and historical facts remain important. Zep’s commercial service uses Graphiti concepts with its own graph infrastructure; Zep describes a proprietary graph service called **Konig** in its platform material, whereas the open Graphiti framework requires the operator to provide the graph infrastructure/retrieval service. (Sources: https://arxiv.org/abs/2501.13956 ; https://www.getzep.com/platform/graphiti/) citeturn685880academia53turn685880search12

No universal indexing-call figure exists because extraction cost depends on episodes, ontology and model configuration. The graph is not a one-time document index: maintenance work is part of every memory update. That makes Graphiti qualitatively different from static-corpus GraphRAG.

### Cognee

Cognee’s `cognify` pipeline turns ingested material into entities, relationships and searchable chunks, combining graph structure with embedding-based retrieval and agent-memory abstractions. Its repository and 2026 changelog show continued active development, including multi-user PostgreSQL work and a “Global Context Index.” Cognee also explored graph-modified embeddings that can encode structural information into vectors so that not every query requires live graph traversal. (Sources: https://github.com/topoteretes/cognee/ ; https://www.cognee.ai/changelog) citeturn685880search20turn685880search19

That is an important architectural direction: **graph at indexing/training time, vector at query time**. It can preserve some topology while avoiding the operational latency of graph traversal. Cognee’s indexing cost is configuration-dependent; its examples include LLM-based extraction and lighter entity extraction paths, so there is no honest fixed call/token number. (Source: https://github.com/topoteretes/cognee/blob/main/examples/README.md) citeturn685880search34

### neo4j-graphrag, LlamaIndex PropertyGraphIndex, nano-graphrag and fast-graphrag

**neo4j-graphrag-python** is best understood as an integration/retrieval library rather than a novel retrieval paper. It provides Neo4j-backed vector, hybrid and graph-aware retrievers plus knowledge-graph construction utilities. If a graph already exists, retrieval itself does not require LLM-based indexing; if its KG-builder is used, extraction cost depends on the chosen model/schema. The package remained actively released in 2026—PyPI showed version 1.24.0 on 10 November 2026. I found no credible standard benchmark demonstrating that the library itself beats comparable retrievers; performance depends on which retriever/Cypher expansion is configured. (Sources: https://github.com/neo4j/neo4j-graphrag-python ; https://neo4j.com/docs/neo4j-graphrag-python/current/ ; https://pypi.org/project/neo4j-graphrag/) citeturn685880search0turn685880search2turn685880search8

That distinction is directly relevant to your result: **Neo4j hybrid 0.398 versus Neo4j + Cypher expansion 0.562** demonstrates that the database product is not the causal ingredient. The query plan is.

**LlamaIndex PropertyGraphIndex** is similarly an orchestration layer. It can run configurable graph extractors, store a property graph in pluggable backends, and combine graph-oriented retrievers such as synonym/entity expansion or text-to-Cypher with vector retrieval. There is no fixed indexing cost because extractors and stores are user-selectable, and I found no apples-to-apples public benchmark for PropertyGraphIndex as an algorithm. (Sources: https://developers.llamaindex.ai/python/framework/module_guides/indexing/lpg_index_guide/?h=texttocypher ; https://developers.llamaindex.ai/python/framework-api-reference/indices/property_graph/ ; https://github.com/run-llama/llama_index/blob/main/llama-index-core/llama_index/core/indices/property_graph/base.py) citeturn959021search18turn959021search17turn959021search15

**nano-graphrag** is a deliberately compact reimplementation/simplification of the Microsoft-style GraphRAG pipeline. Its documentation explicitly separates a stronger and cheaper LLM role, reflecting the cost sensitivity of graph extraction and summarisation. It is useful as hackable reference code, but I did not find a robust independent benchmark or enough primary evidence to classify it as a leading maintained production stack in December 2026. (Sources: https://github.com/MaoXianXin/nano-graphrag ; https://github.com/gusye1234/nano-graphrag/releases) citeturn959021search19turn959021search31

**fast-graphrag** builds a graph and uses personalised-PageRank-style exploration rather than attempting to send an entire graph context to the LLM. Its authors report a **$0.08 vs $0.48** graph-indexing cost on their Wizard of Oz example—about **6× cheaper than Microsoft GraphRAG** under their setup. This is a **vendor/author self-reported toy-corpus comparison**, not a general cost ratio. GraphRAG-Bench gives it more meaningful third-party evidence: on the Novel corpus with Qwen2.5-14B it obtained **60.08 fact-retrieval accuracy and 41.31 ROUGE-L**, while different methods won other task/metric combinations. (Sources: https://github.com/circlemind-ai/fast-graphrag ; https://arxiv.org/abs/2506.05690) citeturn959021search2turn687769view0

Notable 2025–2026 research directions include **LinearRAG**, hypergraph-based approaches, **Graph-R1**, RAGU, Postgres-only GraphRAG, and summary-free hierarchical retrieval. Their collective significance is not that one new graph architecture has won; it is that the field is fragmenting into **graph construction, graph propagation, hypergraphs, hierarchy/tree retrieval, agentic search and adaptive routing** rather than converging on Microsoft’s 2024 recipe. RAGU, for example, explicitly questions some reported multi-hop advantages and reports stronger evidence recall on GraphRAG-Bench Medical, while the 2026 community benchmark shows Graph-R1 failing badly without its intended trained policy. (Sources: https://arxiv.org/abs/2607.11683 ; https://github.com/michalwojdylak/rag-2026-benchmark) citeturn959021academia55turn687769view5

A compact method comparison follows. “Index cost” means *extra cost attributable to structural construction*, not embeddings common to all RAG systems.

| Method | Index-time structure | Query-time mechanism | Where evidence says it helps | Indexing cost / status |
|---|---|---|---|---|
| Microsoft GraphRAG | LLM entities/relations/claims → communities → LLM summaries | Local entity neighbourhood; Global map/reduce; DRIFT iterative local+community | Global/corpus synthesis; some relational queries | High LLM preprocessing; repo largely maintenance-mode by Dec 2026. https://github.com/microsoft/graphrag |
| LazyGraphRAG | NLP concepts/co-occurrence + communities, no LLM summaries | Iterative deepening, LLM relevance tests/query refinement | Microsoft reports local and global quality/cost gains | Vendor reports 0.1% of full GraphRAG indexing cost. https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/ |
| LightRAG | LLM entity/relation graph + vector/text indexes | Low-level entity + high-level concept retrieval | Strong context recall; multi-hop competitive | Independent 2026 run: thousands of build calls; query cost ~14× reranked hybrid. https://github.com/michalwojdylak/rag-2026-benchmark |
| HippoRAG 1/2 | Extracted KG tightly linked to passages | Personalised PageRank / associative spreading | Multi-hop/associative memory | Exact universal token cost not disclosed. https://arxiv.org/abs/2502.14802 |
| KAG | Schema/KG + chunk mutual indexing | Logical-form solver + graph/text reasoning | Professional-domain multi-hop reasoning | Vendor reports 89% lower build tokens in “Lightweight Build”. https://github.com/OpenSPG/kag |
| RAPTOR | Recursive clusters + LLM summaries in tree | Tree traversal or collapsed retrieval | Long-document synthesis/multi-chunk questions | Repeated LLM summaries; linear growth with corpus size. https://arxiv.org/abs/2401.18059 |
| Graphiti/Zep | Temporal entity/relation graph with provenance | Hybrid semantic/keyword + graph/time traversal | Dynamic agent/user memory, changing facts | Continuous extraction/update cost; no universal absolute. https://github.com/getzep/graphiti |
| Cognee | Entities/relations + searchable chunks, optionally structure-informed embeddings | Graph/vector retrieval or graph-informed vector path | Agent memory/heterogeneous corpora | Configuration-dependent; active in 2026. https://github.com/topoteretes/cognee/ |
| neo4j-graphrag | Optional LLM KG construction into Neo4j | Vector/hybrid/Cypher graph retrievers | Best when explicit graph traversal matches domain | No fixed cost or standalone benchmark. https://github.com/neo4j/neo4j-graphrag-python |
| LlamaIndex PropertyGraphIndex | Configurable triplet/property extractors | Vector + graph retriever composition/Text2Cypher | Framework integration | Extractor-dependent; no single benchmark. https://developers.llamaindex.ai/python/framework/module_guides/indexing/lpg_index_guide/ |
| nano-graphrag | Compact Microsoft-like extraction/summarisation | Graph/community retrieval | Prototyping/reference implementation | Cost model similar in kind to MS GraphRAG; maintenance depth less clear. https://github.com/gusye1234/nano-graphrag/releases |
| fast-graphrag | Extracted graph + compact graph/vector indexes | PPR-style graph exploration | Competitive on some GraphRAG-Bench tasks | Author example $0.08 vs $0.48 MS GraphRAG; self-reported. https://github.com/circlemind-ai/fast-graphrag |

## Graph stores beyond Neo4j

A graph database should be selected independently from the retrieval algorithm. The most important operational questions for GraphRAG are usually: can the system perform bounded neighbourhood/path expansion cheaply; can it combine vector/lexical retrieval with traversal; how painful are ingestion and schema changes; and does deployment/licensing match the application? A dedicated graph server is not automatically superior to an edge table for a 10,000-note personal corpus.

| Store | Licence / deployment | Vector/search support | GraphRAG relevance |
|---|---|---|---|
| **FalkorDB** | Dual **SSPLv1 or AGPLv3**; Redis/Valkey-style server deployment. https://github.com/Falkordb/FalkorDB | GraphRAG SDK combines graph traversal and embedding-oriented retrieval. https://github.com/FalkorDB/GraphRAG-SDK | Especially targeted at GraphRAG; sparse adjacency/GraphBLAS architecture is attractive for traversal-heavy workloads. |
| **Memgraph** | Community is **Business Source License**, Enterprise commercial; self-hosted/cloud. https://memgraph.com/legal | Native vector and text indexes; Cypher can combine ANN and graph traversal. https://memgraph.com/docs/ai-ecosystem/graph-rag | Good fit for “atomic” retrieval where vector seed + traversal happen in one query. |
| **Kuzu** | Embedded property graph; original repo archived **10 Oct 2025**; MIT-era project. https://github.com/kuzudb/kuzu | Built-in vector + FTS, Cypher. | Excellent conceptual fit for local GraphRAG, but upstream is frozen. |
| **Bighorn (Kuzu fork)** | Community fork of Kuzu by Kineviz. https://github.com/Kineviz/bighorn | Retains vector/FTS/Cypher heritage. | Potential successor for embedded use; maturity below old Kuzu ecosystem. |
| **NebulaGraph** | Apache-2.0 distributed graph engine. https://github.com/vesoft-inc/nebula | Native `CREATE VECTOR INDEX`/ANN over vector properties in current docs. https://dev-docs.nebula-graph.io/v5.3.2/database-gql-reference/ddl/index/create-vector/ | Better for large distributed graphs than a personal vault. |
| **ArangoDB** | Current commercial/Enterprise platform; historical Community Edition is Apache-2.0, but I did not re-verify a current 2026 Community licence statement from a primary current page. | Graph + document + search + vector in one engine. https://docs.arango.ai/arangodb/ | AutoGraph can build either VectorRAG or GraphRAG indexes. https://docs.arango.ai/contextual-data-platform/autograph/importer/ |
| **TigerGraph** | Community Edition under TigerGraph’s free proprietary licence; Enterprise commercial. Licence agreement updated **5 Mar 2026**. https://www.tigergraph.com/license-agreement/ | Native graph+vector hybrid search in GSQL; CE capacity up to 300 GB combined graph/vector under current terms. https://www.tigergraph.com/community-edition/ | Strong enterprise graph analytics; official GraphRAG SDK still active, v2.0.4 released 21 Oct 2026. https://github.com/tigergraph/graphrag |
| **Amazon Neptune Database / Analytics** | Proprietary fully managed AWS services. | Neptune Analytics integrates vector search inside graph workflows. https://docs.aws.amazon.com/neptune-analytics/latest/userguide/what-is-neptune-analytics.html | AWS’s GraphRAG toolkit and Bedrock KB GraphRAG make it a first-party managed GraphRAG stack. |
| **SurrealDB** | Core **BSL 1.1**; company says each version converts to Apache-2.0 no later than four years. https://surrealdb.com/license | HNSW vector, FTS and graph traversal in one query/data model. https://surrealdb.com/surrealdb/graph | Interesting all-in-one option for embedded/server apps; SurrealDB 4 launched 3 Nov 2026. https://surrealdb.com/blog/see-what-you-can-build-with-surrealdb-4 |
| **Apache AGE** | Apache-2.0 PostgreSQL extension; supports current PostgreSQL versions. https://github.com/apache/age | AGE itself is graph/Cypher; vectors normally come from PostgreSQL/pgvector rather than AGE. | Attractive when the rest of the application already lives in Postgres. |
| **DuckPGQ** | DuckDB community extension rather than a separate DB server. https://duckdb.org/community_extensions/extensions/duckpgq | SQL/PGQ graph matching + algorithms; vector capability comes from the wider DuckDB stack, not DuckPGQ itself. | Good for embedded analytical graph work and experiments. |
| **SQLite graph approaches** | Small extensions/projects; embedded single-file deployment. | Recursive CTEs, FTS5 and, in some projects, vector fusion. https://github.com/shwetarkadam/sqlite-graph ; https://github.com/agentflare-ai/sqlite-graph | Very attractive for personal memory where deployment simplicity dominates horizontal scaling. |
| **Plain PostgreSQL edge tables** | Standard PostgreSQL plus pgvector/FTS. | Recursive CTE + `edges(src,dst,type,…)` + vector seed search. | Often enough for 1–3 hop GraphRAG; no dedicated graph database necessary. https://github.com/crajah/post-graph-rag |

### What happened to Kuzu

Kuzu is the clearest 2025 infrastructure cautionary tale. The official `kuzudb/kuzu` repository was **archived by its owner on 10 October 2025**, becoming read-only. Its final line remained attractive for local AI applications: an embedded property graph with Cypher, vector search and full-text search. (Source: https://github.com/kuzudb/kuzu) citeturn463052search0

The ecosystem subsequently forked. **Kineviz/Bighorn** is directly verifiable as a fork of Kuzu and advertises built-in vector search/full-text search and Cypher. A separate Vela-maintained fork also exists and describes itself as focused on AI-agent memory/concurrent writers. (Sources: https://github.com/Kineviz/bighorn ; https://github.com/josephgranata/kuzu-graph-vela-fork) citeturn773931search9turn773931search8

Secondary reporting says Apple acquired the Kuzu team/company in October 2025, with terms undisclosed, but I did **not** find a primary Apple announcement or sufficiently specific European Commission merger record in the sources I opened. Therefore I treat “Kuzu was acquired by Apple” as **plausible secondary reporting but not fully verified here**, rather than elevating it to a primary-source fact. (Secondary source opened: https://www.turkiyetoday.com/business/apple-acquires-turkish-founded-database-startup-kuzu-3214520) citeturn463052search2

### FalkorDB, Memgraph and the graph-native middle ground

FalkorDB is unusually explicit about GraphRAG as a target workload. The engine uses sparse matrices/GraphBLAS-oriented graph representation and is dual-licensed under **SSPLv1 or AGPLv3 at the user’s option**. Its separate GraphRAG SDK is Apache-2.0 and exposes graph retrieval patterns rather than forcing users to write everything from scratch. (Sources: https://github.com/Falkordb/FalkorDB ; https://github.com/FalkorDB/GraphRAG-SDK) citeturn463052search3turn463052search4

Memgraph’s documentation gives perhaps the clearest simple GraphRAG recipe: vector search finds seed entities, then Cypher expands relationships; both stages can be expressed in one graph query. Memgraph calls this style “Atomic GraphRAG” and describes local/global/Text2Cypher patterns. The licensing caveat is material: Community Edition is source-available under Business Source License, not OSI-open-source; Enterprise remains proprietary. (Sources: https://memgraph.com/docs/ai-ecosystem/graph-rag ; https://memgraph.com/legal) citeturn463052search6turn463052search7

### Neptune, TigerGraph, ArangoDB and distributed enterprise stores

AWS made GraphRAG a first-party Neptune use case in 2025. On **January 2025**, AWS announced an open-source GraphRAG toolkit supporting both Neptune Database and Neptune Analytics as graph stores together with OpenSearch Serverless vector search. In **August 2025**, AWS announced bring-your-own-knowledge-graph support. Bedrock Knowledge Bases’ GraphRAG flow uses semantic retrieval to seed relevant chunks and then traverses connected graph neighbourhoods. (Sources: https://aws.amazon.com/about-aws/whats-new/2025/01/amazon-neptune-open-source-graphrag-toolkit/ ; https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-neptune-supports-byokg-rag-toolkit/?trk= ; https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-graphs.html) citeturn625373search17turn625373search27turn625373search15

TigerGraph’s current stack similarly combines native vector operations and graph traversal. Its official GraphRAG repository was still being released in October 2026, while the core Community Edition licence remained a vendor licence rather than an open-source one. The GraphRAG SDK itself changed licensing to AGPL-3.0 after earlier Apache-2.0 releases, so “TigerGraph is free” and “TigerGraph is open source” must not be used interchangeably. (Sources: https://github.com/tigergraph/graphrag ; https://github.com/tigergraph/graphrag/blob/main/CHANGELOG.md ; https://www.tigergraph.com/license-agreement/) citeturn625373search4turn625373search41turn625373search6

ArangoDB’s architectural advantage is multimodality: documents, graph edges, search and vector indexes coexist behind one query engine. Its AutoGraph importer explicitly supports both VectorRAG and fuller GraphRAG ingestion modes, including document chunking, entity extraction, communities and vector indexes. (Sources: https://docs.arango.ai/arangodb/ ; https://docs.arango.ai/contextual-data-platform/autograph/importer/) citeturn625373search1turn625373search44

### SQLite, DuckDB and “graph without a graph DB”

For an Obsidian-scale corpus, dedicated graph-server overhead is often unnecessary. A relation table such as

`edges(source_note, target_note, relation_type, weight, valid_from, valid_to)`

plus a note/chunk table and a vector/FTS index supports a very large fraction of practical GraphRAG:

1. retrieve top-k seed notes using BM25+dense;
2. expand one or two hops with a recursive CTE or ordinary joins;
3. score neighbours using edge weights, path length and seed score;
4. fuse original and expanded results;
5. rerank only the final candidate set.

This architecture is not theoretical. `post-graph-rag` implements GraphRAG-like entity/relation/community structures entirely in PostgreSQL with pgvector and full-text search, while its associated 2026 paper describes a canonical graph, vector retrieval and community summaries in one PostgreSQL database. (Sources: https://github.com/crajah/post-graph-rag ; https://arxiv.org/abs/2608.24921) citeturn793648search25turn793648academia53

DuckPGQ brings SQL/PGQ graph queries and graph algorithms into embedded DuckDB rather than running a graph service. (Sources: https://duckdb.org/community_extensions/extensions/duckpgq ; https://duckdb.org/docs/current/guides/sql_features/graph_queries ; https://github.com/cwida/duckpgq-extension) citeturn793648search2turn793648search4turn793648search11

Several younger SQLite projects demonstrate the same design space: recursive CTE traversal, Cypher-like layers, FTS and—in some cases—vector fusion inside a single-file database. Their existence is evidence that the architecture is feasible; it is **not** evidence that those small projects have Neo4j-level durability or ecosystem maturity. (Sources: https://github.com/shwetarkadam/sqlite-graph ; https://github.com/colliery-io/graphqlite ; https://github.com/agentflare-ai/sqlite-graph ; https://docs.rs/crate/sqlite-graph/latest) citeturn793648search34turn793648search36turn793648search40turn793648search42

For your measured workload, this is probably the most consequential infrastructure conclusion: **a useful graph-expansion algorithm can be implemented cheaply on top of SQLite/Postgres without Neo4j**, and your own 0.493 lightweight expansion versus 0.436 hybrid baseline already demonstrates that the value can exist independently of graph-database sophistication.

## AI memory and “second brain” systems

The AI-memory market illustrates why “graph memory” needs careful definition. Some products genuinely require a temporal KG; some use a graph only as an optional enhancement; some store ordinary Markdown or vector records and expose links that merely *look* graph-like. The table below separates those cases.

| Project | Storage | Graph | Why / architectural rationale | Primary source |
|---|---|---|---|---|
| **Mem0 OSS** | Configurable vector store, e.g. Qdrant; history DB; optional graph store such as Neo4j | **Optional** | Core retrieval works without graph; graph adds entity relationships. `graph_store` is explicitly optional in config. | https://github.com/mem0ai/mem0/blob/main/LLM.md |
| **Mem0 managed v3** | Proprietary managed memory stack with semantic/BM25/entity retrieval | **Built-in graph/entity layer** | 2026 algorithm adds entity linking and relation-aware recall; managed optimisations are not all in OSS. | https://github.com/mem0ai/mem0 |
| **Zep** | Managed context-graph service; Zep describes proprietary Konig graph infrastructure | **Yes** | Temporal relations, provenance, contradictions and historical facts are first-class. | https://www.getzep.com/platform/graphiti/ ; https://arxiv.org/abs/2501.13956 |
| **Graphiti** | User-operated temporal graph infrastructure | **Yes** | Designed specifically as a temporal KG construction/retrieval framework for changing facts. | https://github.com/getzep/graphiti |
| **MemPalace** | ChromaDB default; pluggable SQLite-exact, Milvus, Qdrant, pgvector; separate temporal graph in SQLite | **Optional but first-class** | Verbatim memories remain in vector store; structured temporal triples are a separate local SQLite graph. | https://github.com/MemPalace/mempalace/blob/develop/README.md |
| **Letta / MemGPT** | Stateful memory blocks plus archival/file memory; SQLite/Postgres configuration available | **No core graph requirement** | Memory is model-visible state plus tool-queryable archival context, not KG traversal. | https://docs.letta.com/v1-sdk/memory/memory-blocks ; https://docs.letta.com/v1-sdk/memory/archival-memory |
| **Cognee** | Multi-store graph + searchable chunks/vector components; PostgreSQL work in 2026 | **Generally yes in `cognify`, but query-time graph can be bypassed** | Graph structures entities/relations; newer work can fold structural signal into embeddings. | https://github.com/topoteretes/cognee/ |
| **Supermemory** | Embedded “Supermemory graph engine” in local/open tooling; managed service uses proprietary infrastructure | **Yes in current architecture** | Facts are modelled as evolving/derived relationships rather than isolated vector memories. | https://github.com/supermemoryai/supermemory ; https://supermemory.ai/about/ |
| **LangMem** | LangGraph Store abstraction; InMemoryStore for development, PostgresStore for production | **No** | Storage-agnostic memory primitives; agent decides what to store/search. | https://github.com/langchain-ai/langmem/blob/main/README.md |
| **Basic Memory** | Markdown source of truth; SQLite or Postgres hybrid index | **Logical wiki-link graph, no dedicated graph DB** | Human-readable local files are authoritative; wikilinks/backlinks supply topology and Obsidian interoperability. | https://github.com/basicmachines-co/basic-memory/blob/main/README.md |
| **Khoj** | PostgreSQL + pgvector | **No core graph** | Semantic/vector document recall is the primary second-brain mechanism. | https://github.com/khoj-ai/khoj ; https://docs.khoj.dev/contributing/development/ |
| **Smart Connections** | Local embeddings/cache over Obsidian notes | **No graph DB** | Finds semantically related notes locally; graph structure is not required for retrieval. | https://community.obsidian.md/plugins/smart-connections |
| **Obsidian Copilot** | Current search uses ordinary file tools, Obsidian CLI/index and optional Miyo semantic search; old internal vector index retired | **Optional vault-link signal, no graph DB** | Uses links/backlinks/properties/tags when the question requires Obsidian structure. | https://github.com/logancyang/obsidian-copilot/blob/master/docs/vault-search-and-indexing.md |
| **Vault Operator** | Local vector index + lexical search + local reranker | **Optional lightweight graph expansion** | Expands wikilinks/backlinks after semantic/keyword seeds, then fuses/reranks. | https://community.obsidian.md/plugins/vault-operator |
| **Open Connections** | SQLite-backed local embeddings | **No** | Simple local semantic relationship discovery rather than explicit KG construction. | https://github.com/GoBeromsu/obsidian-open-connections |

### Mem0

Mem0 is particularly useful for understanding how marketing numbers can become incomparable. In April 2026 its repository announced a new managed memory algorithm and reports **LoCoMo 92.5**, **LongMemEval 94.4**, **BEAM 1M 64.1** and **BEAM 10M 48.6**, with roughly **6.7–7.0k tokens** retrieved and approximately **0.88–1.09 s p50 latency**. Mem0 explicitly says these results are for its **managed platform**, include proprietary optimisations unavailable in the open-source SDK, use a **top-200 retrieval budget**, and should not be expected to reproduce identically from OSS. These are therefore **vendor-reported managed-service results**. (Source: https://github.com/mem0ai/mem0) citeturn732418view5

The OSS architecture does **not require a graph**. Its documented `MemoryConfig` separately configures a vector store and an explicitly optional `graph_store`; an example uses Qdrant plus optional Neo4j. (Source: https://github.com/mem0ai/mem0/blob/main/LLM.md) citeturn732418view6

This is a useful counterexample to “memory means graph”: Mem0 obtained substantial adoption around vector/event memory first, then made graph/entity reasoning more important in later managed versions.

### Zep/Graphiti

Zep takes the opposite stance: graph temporality is central rather than optional. Its paper and Graphiti framework represent facts as temporal relationships with provenance, allowing the system to distinguish “current fact,” “previous fact” and “fact true during interval X.” (Sources: https://arxiv.org/abs/2501.13956 ; https://github.com/getzep/graphiti) citeturn685880academia53turn685880search13

This is one of the cases where a graph is not mainly about solving HotpotQA-style hops. It is about **state evolution**, e.g. “Anton used X supplement last month, stopped it on date Y, then resumed at another dose.” Flat vector stores can retrieve contradictory snapshots; temporal edges can explicitly encode validity.

### MemPalace

MemPalace is architecturally interesting because it disproves the assumption that a temporal memory graph requires Neo4j. Its current README says **ChromaDB is the default vector backend**, with pluggable SQLite-exact, Rust-exact, Milvus, Qdrant and PostgreSQL/pgvector backends. Separately, it implements a temporal entity-relationship graph with `valid_from`/`valid_to` windows in a **local SQLite database**. (Source: https://github.com/MemPalace/mempalace/blob/develop/README.md) citeturn773931search0

The package architecture explicitly separates verbatim content in the “palace” from structured relations in `knowledge_graph.py`; the graph’s SQLite schema has entity and triple tables and temporal validity indexes. (Sources: https://github.com/MemPalace/mempalace/blob/develop/mempalace/README.md ; https://github.com/MemPalace/mempalace/blob/develop/mempalace/knowledge_graph.py) citeturn773931search1turn773931search12

This is almost exactly the “graph without graph DB” architecture relevant to a personal vault.

### Letta, LangMem, Basic Memory and Khoj

Letta’s current memory abstraction remains closer to the original MemGPT idea: **core memory blocks** stay visible in the agent context and can be edited, while archival/file memory is queried when needed. The current docs recommend MemFS for file-based archival memory; a graph is not required by the architecture. (Sources: https://docs.letta.com/v1-sdk/memory/memory-blocks ; https://docs.letta.com/v1-sdk/memory/archival-memory ; https://docs.letta.com/v1-sdk/memory/context-hierarchy) citeturn478934search36turn478934search38turn478934search39

LangMem is similarly graph-agnostic. Its memory primitives operate against a store interface, with an in-memory implementation for development and Postgres-backed LangGraph Store patterns for production; “memory” is a semantic/application concept, not a KG mandate. (Source: https://github.com/langchain-ai/langmem/blob/main/README.md) citeturn779555search3

Basic Memory makes the inverse trade-off: **Markdown is the source of truth**, and SQLite/Postgres are indexing/search layers. Wikilinks and frontmatter remain directly visible in Obsidian; current versions add hybrid full-text + vector ranking. Thus it has graph semantics without a graph database. (Source: https://github.com/basicmachines-co/basic-memory/blob/main/README.md) citeturn732418view9

Khoj is still fundamentally a semantic-search second brain. It is self-hostable, supports local/cloud models and multiple document types, and uses PostgreSQL/pgvector for embedding storage. (Sources: https://github.com/khoj-ai/khoj ; https://docs.khoj.dev/contributing/development/) citeturn732418view10turn478934search13

### Obsidian-specific systems

Obsidian is a particularly favourable environment for **cheap graph signals** because users have already authored links. An LLM does not need to infer every edge from raw text.

Smart Connections remains primarily embedding-based semantic retrieval rather than GraphRAG. (Source: https://community.obsidian.md/plugins/smart-connections) citeturn947821search4

Copilot’s architecture changed materially by 2026. Its documentation states that semantic search from Copilot V3 moved to Miyo and that Copilot **no longer exposes its old in-plugin index**. Exact file search now needs no index; Obsidian-aware queries can use Obsidian CLI data such as **links, backlinks, properties, tags, tasks and the currently open note**. That is a good example of using the native vault graph as one retrieval feature without maintaining a separate graph database. (Source: https://github.com/logancyang/obsidian-copilot/blob/master/docs/vault-search-and-indexing.md) citeturn732418view11

Vault Operator goes even closer to your experiment: its plugin description combines **local vector retrieval, full-text retrieval, wikilink graph expansion and a local cross-encoder**, fused into final results. (Source: https://community.obsidian.md/plugins/vault-operator) citeturn947821search12

That design is probably more relevant to personal knowledge bases than copying enterprise GraphRAG wholesale: links are high-precision human-created edges, so the graph extraction cost is effectively already paid by the user.

### Memory benchmarks and why vendor rankings are unstable

Public memory benchmarks are currently contaminated by protocol differences: retrieval depth, answer model, judge model, whether distractor sessions are included, ingestion granularity, date-normalisation prompts and even which benchmark subset is used all change scores.

Supermemory’s November 2026 page reports **93.0% on LoCoMo** using Claude Sonnet 5.5 and **94.0% on LongMemEval-S**, while the same table lists Mem0 v3 at **91.6/93.4**, Honcho at **89.9/90.4**, Zep at **66.0 LoCoMo / 71.2 LongMemEval-S**, and older Mem0 graph at **68.4 LoCoMo**. These are **Supermemory’s own cross-system compilation**, and crucially the answer models/protocols differ across rows; the page itself shows, for example, GPT-4o-mini for older Mem0/Zep LoCoMo runs versus Claude Sonnet 5.5 for Supermemory. They therefore do not constitute a controlled league table. (Source: https://supermemory.ai/research/) citeturn732418view7

Omi/BasedHardware’s reproducible benchmark repository explicitly warns about this problem. It notes that Mem0’s **92.5%** headline is a closed managed platform at top_k=200 whereas an earlier reproducible Mem0 paper result was **66.9%**; it also documents that its own LongMemEval figure is from an oracle/evidence-session subset and should be treated as an upper-bound-style measurement rather than directly compared with the full distractor benchmark. (Source: https://github.com/BasedHardware/omi-memory-benchmarks) citeturn732418view8

The correct conclusion is therefore **not** “system X has solved memory at 94%.” It is that memory systems improved rapidly, but there is not yet a universally controlled benchmark in which all stores, readers, judges, retrieval budgets and corpora are held constant.

## Hype cycle and whether “now is the time of GraphRAG”

### The 2023–2026 trajectory

**2023:** RAG became the default response to limited model knowledge and context windows: chunk, embed, retrieve, answer. Vector databases rode this adoption wave. Graph approaches existed, but the mainstream abstraction was still “semantic nearest neighbours.”

**2024:** Two developments pulled in opposite directions. Long-context models made “just put more corpus in the prompt” increasingly plausible for moderate datasets, while Microsoft GraphRAG popularised the idea that retrieval should represent **relationships and corpus-wide structure** rather than only chunks. Microsoft’s project’s first release was July 2024; RAPTOR and HippoRAG offered alternative hierarchical/associative formulations. (Sources: https://github.com/microsoft/graphrag ; https://arxiv.org/abs/2401.18059) citeturn868630search0turn687769view2

**Late 2024–2025:** The cost of heavy graph precomputation became obvious. Microsoft responded with LazyGraphRAG, explicitly removing LLM summarisation from indexing. LightRAG stressed incremental graphs. KAG focused on formal reasoning. Memory products such as Zep/Graphiti shifted “graph” from static document QA toward temporal agent memory. Microsoft integrated LazyGraphRAG into Discovery and Azure Local preview by June 2025. (Sources: https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/ ; https://arxiv.org/abs/2501.13956) citeturn687769view4turn685880academia53

**2025–2026:** “Agentic retrieval” became at least as important as graph construction. Coding agents demonstrated that repeated lexical search, grep, file reading and tool use can outperform elaborate static indexes because the model can decide its next retrieval step. The 2026 paper *Is Grep All You Need?* explicitly studies grep/vector retrieval across LongMemEval-like tasks and coding-agent harnesses, while CodeGrep reports that better precision in repository retrieval improves end-task software-engineering outcomes rather than merely retrieval metrics. (Sources: https://arxiv.org/abs/2605.15184 ; https://aclanthology.org/2026.realm-1.80/) citeturn187379academia10turn187379search1

CodeGrep is instructive: on SWE-Bench Verified, its retrieval improvement reportedly moved downstream resolve rate from **25.8% to 27.0%**, while reducing rounds by **15% and tokens on solved instances by 19%**. It also found a precision threshold phenomenon: low-quality retrieval can hurt the agent, while sufficiently precise retrieved context helps. (Source: https://aclanthology.org/2026.realm-1.80/) citeturn187379search1

By 2026 the debate therefore is no longer “RAG versus no RAG.” It is **which search operation should happen when**: lexical, vector, reranker, graph neighbourhood, SQL/Cypher, tree navigation, web search, or iterative agent tools.

### Evidence that supports GraphRAG

The strongest support is **task-conditional**.

GraphRAG-Bench organises questions into factual retrieval, complex reasoning, contextual summarisation and creative generation, precisely because “GraphRAG quality” is not one scalar. It finds that graph systems win particular complex or contextual tasks, while basic RAG can match them on straightforward fact retrieval. With Qwen2.5-14B, for example, Fast-GraphRAG reached **60.08 fact-retrieval accuracy / 41.31 ROUGE-L on Novel**; LightRAG reached **69.37 accuracy on Medical contextual summarisation** and **70.84 on a creative-generation score**; HippoRAG 2 led some ROUGE-L comparisons, including **33.92 for fact retrieval and 33.02 for complex reasoning**. No single graph system dominated every task. (Source: https://arxiv.org/abs/2506.05690) citeturn687769view0

The systematic RAG-vs-GraphRAG paper similarly finds complementarity. On its MultiHop-RAG analysis there were questions answered only by GraphRAG and others answered only by ordinary RAG; the authors report approximately **13.6% GraphRAG-only versus 11.6% RAG-only**, supporting routing/fusion rather than universal replacement. (Source: https://arxiv.org/abs/2502.11371) citeturn687769view1

HippoRAG 2’s associative-memory results and KAG’s multi-hop results are additional evidence that **structured propagation is useful when the answer depends on traversing relationships**, although both sets of headline gains are author-reported. (Sources: https://arxiv.org/abs/2502.14802 ; https://arxiv.org/abs/2409.13731) citeturn763485view2turn687769view3

Your +0.21 bridge-question result belongs squarely in this supportive evidence bucket.

### Evidence against a broad “GraphRAG wins” claim

The strongest refutation is simple-fact performance. GraphRAG-Bench’s explicit observation is effectively **“basic RAG matches GraphRAG in simple fact retrieval”**, with graph processing sometimes injecting irrelevant or redundant material. (Source: https://arxiv.org/abs/2506.05690) citeturn687769view0

The systematic evaluation is even harsher for poorly constructed KGs: on HotpotQA/NQ, triple-only KG retrieval fell to **39.2/32.18%** versus ordinary RAG’s **88.6/86.7%**. Adding source text closed part of the gap but did not eliminate it. The authors show that roughly a third of answer entities were absent from the KG, exposing a central GraphRAG failure mode: **if extraction drops the decisive fact/entity/relation, later graph reasoning cannot recover it**. (Source: https://arxiv.org/abs/2502.11371) citeturn687769view1

The 2026 LightRAG head-to-head is perhaps the cleanest practical counterexample. Under one shared stack, LightRAG’s multi-hop answer accuracy was **71.3% versus 71.2% for hybrid+reranker**, despite substantially higher context recall and roughly **14× query cost** in that setup. The benchmark’s authors also found that changing the generator from no explicit reasoning to medium reasoning had a larger effect than switching many retrieval architectures: naive RAG jumped **56→78%** on its paired 200-question reasoning experiment, while agentic systems rose into the mid-80s. (Source: https://github.com/michalwojdylak/rag-2026-benchmark) citeturn687769view5

Graph-R1 in the same benchmark illustrates another danger: reproducing a paper’s data structure without its trained policy can fail badly. The prompted Graph-R1 implementation scored **42.7% multi-hop average**, below naive RAG at **67.2%**; using the same hypergraph with an ordinary function-calling agent improved it to **59.7%**, still below the simple baseline. The repository notes that unreleased/intended policy behaviour was a key confounder, so this is not a definitive rejection of Graph-R1—but it shows why “graph” alone is not the winning ingredient. (Source: https://github.com/michalwojdylak/rag-2026-benchmark) citeturn687769view5

### Long context does not kill retrieval either

The strongest long-context models reduce the necessity for retrieval when the whole relevant corpus fits comfortably in context and questions are simple. But retrieval still matters for cost, latency, privacy, evidence selection and large/continually changing corpora.

A reproducible but non-peer-reviewed long-context experiment found perfect single-fact lookup through roughly 110k tokens in its synthetic setting, while exhaustive synthesis accuracy degraded substantially as context grew—illustrating the familiar difference between “needle lookup” and “integrate many relevant pieces.” This is useful supporting evidence but should not be treated as a general model law. (Source: https://dancenitra.github.io/agora/public/posts/does-long-context-kill-rag.html) citeturn187379search2

Thus “RAG is dead” is no more defensible than “GraphRAG wins.” The 2026 architecture is increasingly **hybrid retrieval + adaptive search + long-context synthesis**.

### What the evidence says about your vault

Your numbers are more informative than many public benchmarks because they isolate a real personal corpus and evaluate **all-hop evidence coverage** rather than only final LLM answers.

The literature agrees with four aspects:

- **Graph helps bridge/multi-hop retrieval.** This matches HippoRAG/KAG and the multi-hop portions of the systematic evaluation. (Sources: https://arxiv.org/abs/2502.14802 ; https://arxiv.org/abs/2502.11371) citeturn763485view2turn687769view1
- **Graph can hurt single-fact retrieval.** This matches GraphRAG-Bench and the systematic RAG-vs-GraphRAG results. (Sources: https://arxiv.org/abs/2506.05690 ; https://arxiv.org/abs/2502.11371) citeturn687769view0turn687769view1
- **Graph retrieval gains need not translate to fact-answer gains.** The 2026 LightRAG benchmark shows much stronger context recall without a meaningful answer-accuracy lead over reranked hybrid. (Source: https://github.com/michalwojdylak/rag-2026-benchmark) citeturn687769view5
- **The graph database itself is not the advantage.** Published systems implement useful topology in PPR, SQL, trees or ordinary edge tables; your Neo4j hybrid-vs-Cypher contrast is therefore entirely plausible. (Sources: https://github.com/crajah/post-graph-rag ; https://arxiv.org/abs/2401.18059) citeturn793648search25turn687769view2

Where your result is stronger than the literature is **ecological validity for personal knowledge management**. Most public datasets are Wikipedia QA, novels, medical QA or synthetic conversations. Obsidian has human-authored wikilinks, idiosyncratic naming, long-term temporal evolution and note granularity unlike benchmark passages. The exact +0.21 bridge gain therefore should not be expected to reproduce on HotpotQA, but neither should HotpotQA be assumed to predict your vault.

The best architecture implied by both sets of evidence is an adaptive one:

> **hybrid search → classify query topology → graph-expand only probable relational/multi-hop queries → rerank all candidates → answer from raw notes, not graph summaries alone.**

That avoids the two biggest documented graph failure modes: dropping facts during KG extraction and polluting simple fact queries with unnecessary neighbours.

## Neo4j as a company and infrastructure vendor

### Product and licensing model

Neo4j remains an **open-core company**. Community Edition is GPLv3; Enterprise Edition has been commercial-only since the Neo4j 3.5 transition. Neo4j’s own licensing FAQ explicitly distinguishes the GPLv3 Community core from commercial Enterprise, while drivers and several ecosystem components use permissive licences such as Apache-2.0. (Source: https://neo4j.com/open-core-and-neo4j/) citeturn732418view3

The revenue model is therefore a combination of **commercial self-managed Enterprise subscriptions/licences**, **Aura managed cloud consumption/subscriptions**, enterprise services/support and cloud-marketplace distribution. AuraDB offers free and paid tiers, and Neo4j sells through major cloud marketplaces. Exact product-line revenue mix is **not publicly disclosed**, because Neo4j is private. The pricing page documents the paid cloud/self-hosted offers but does not expose audited revenue segmentation. (Source: https://neo4j.com/pricing/) citeturn732418view4

It is important to distinguish **ARR from revenue**. Neo4j’s November 2024 press release was titled “Surpasses $200M in Revenue,” but the body specifies **more than $200 million in annual recurring revenue (ARR)**, not audited annual recognised revenue. It also said ARR had doubled in three years and cloud portfolio business had increased fivefold over that period. (Source: https://neo4j.com/press-releases/neo4j-revenue-milestone-2024/) citeturn732418view1

On **9 December 2026**, Neo4j announced **$300 million ARR** and said it was used by **84 of the Fortune 100 and more than half of the Fortune 500**. These figures are **company self-reported**. (Source: https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/) citeturn732418view0

### Funding and valuation

Neo4j announced a **$325 million Series F on 17 June 2021**, led by Eurazeo with GV participation, at a valuation **above $2 billion**. The company described it at the time as the largest investment in a private database company. (Source: https://neo4j.com/press-releases/neo4j-announces-seriesf-funding/) citeturn732418view2

On **19 November 2024**, Neo4j said it had received an additional **$50 million in capital from Noteus Partners**, and stated that this transaction reaffirmed a **$2 billion valuation**. The same announcement said the company expected to become cash-flow positive in coming quarters; that was a company projection, not a public audited result. (Source: https://neo4j.com/press-releases/neo4j-revenue-milestone-2024/) citeturn732418view1

I found no official 2026 funding announcement establishing a valuation higher than $2 billion. Therefore claims that Neo4j is currently worth substantially more should not be inferred from ARR growth alone.

### Acquisitions and 2025–2026 investment

Neo4j announced an agreement to acquire GraphAware on **3 June 2026** and later said the transaction closed on **5 August 2026**. The strategic rationale was to strengthen graph/AI capabilities and open-standard expertise. (Sources: https://neo4j.com/press-releases/neo4j-acquires-graphaware/ ; https://neo4j.com/blog/news/neo4j-graphaware-open-standards/) citeturn980054search1turn980054search0

Neo4j’s GraphAware acquisition announcement also references a **$100 million investment in GenAI announced in October 2025**. This is company-reported strategic spending/commitment, not a funding round. (Source: https://neo4j.com/press-releases/neo4j-acquires-graphaware/) citeturn980054search1

### Real-world use cases

Neo4j’s strongest established use cases predate generative AI:

**Fraud and financial crime.** Graph traversal is useful where suspicious behaviour emerges from relationships among accounts, devices, identities, transactions and counterparties rather than from one record. Neo4j’s BNP Paribas Personal Finance case study says the institution used graph analysis to expose connected fraud patterns that were difficult to identify in conventional relational workflows; the company’s case-study index claims a roughly 20% fraud-related improvement metric, which should be treated as a **vendor customer-case claim**, not an independent trial. (Sources: https://neo4j.com/customer-stories/bnp-paribas-personal-finance/ ; https://neo4j.com/customer-stories/) citeturn980054search32turn980054search30

**Recommendations and personalisation.** Neo4j has long marketed graph-based recommendation use cases, including Walmart examples where relationships among customers, products and behaviours provide neighbourhood signals. These are vendor case studies rather than controlled comparisons with modern recommender stacks. (Source: https://neo4j.com/blog/graph-database/walmart-neo4j-competitive-advantage/) citeturn980054search5

**Supply chain and impact analysis.** Neo4j’s current customer-story catalogue includes Airbus supply-chain risk analysis and a 2026 AstraZeneca graph case, while the general use-case catalogue covers routing/logistics and dependency/impact analysis. (Sources: https://neo4j.com/customer-stories/ ; https://neo4j.com/customer-stories/astrazeneca-graphsummit-2026/ ; https://neo4j.com/company/) citeturn980054search30turn980054search41turn980054search4

**Knowledge graphs and GenAI.** By December 2026 Neo4j named Adobe, Booking.com, Daimler Truck, Gilead Sciences, Pfizer, Uber and Walmart among organisations deploying AI workloads with its technology. This customer list and the statement that Neo4j supports more than 1,250 startups through its AI Startup Program are **company self-reported**. (Source: https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/) citeturn732418view0

**Network/IT operations and identity.** Dependency graphs, IAM, master-data management and network/impact analysis remain standard use cases in Neo4j’s product catalogue. (Source: https://neo4j.com/company/) citeturn980054search4

These uses are more defensible than the claim “Neo4j improves all RAG.” Fraud rings and dependency analysis are inherently graph-shaped data; document fact retrieval often is not.

### Competitive position

Neo4j competes on several different fronts rather than against one homogeneous market:

- **Dedicated graph databases:** TigerGraph, Memgraph, FalkorDB, NebulaGraph.
- **Multimodel databases:** ArangoDB, SurrealDB.
- **Cloud-native managed graph:** Amazon Neptune.
- **Postgres-native graph:** Apache AGE and ordinary edge-table designs.
- **Embedded/local graph:** surviving Kuzu forks, DuckPGQ, SQLite graph extensions.
- **Vector-first RAG stacks:** pgvector, OpenSearch and vector databases that can simulate limited relationship expansion in application code.

Neo4j’s main competitive advantages remain ecosystem maturity, Cypher familiarity, graph tooling and enterprise adoption. Its disadvantages for smaller AI-memory applications are server/operational overhead, Enterprise licensing cost, and the fact that many GraphRAG workloads need only shallow expansion rather than a sophisticated graph engine.

Neo4j’s own 2024 release cited a third-party consultancy estimate of a **44% graph-DBMS market share**, but because this figure appears in a Neo4j press release based on a commissioned/third-party market analysis rather than audited industry data, it should be treated cautiously. (Source: https://neo4j.com/press-releases/neo4j-revenue-milestone-2024/) citeturn732418view1

### IPO status

I found **no official Neo4j S-1/F-1 filing, announced IPO date or publicly committed IPO timetable** in the primary sources reviewed through 12 December 2026. A secondary private-market tracker likewise stated in early December 2026 that no public IPO plans had been announced, but that is weaker evidence than an official filing. (Secondary source: https://www.caplight.com/company/neo4j) citeturn980054search26

The correct description is therefore **“private company with substantial ARR and recurring IPO speculation, but no verified announced IPO timetable”**, not “Neo4j is preparing to IPO in year X.”

## Verdicts and claims not verified

### Short verdict by question

**Graph RAG methods:** The evidence supports **selective GraphRAG**, not universal GraphRAG. HippoRAG-style propagation, Cypher/neighbour expansion, KAG logical reasoning and GraphRAG community summaries solve different problems. The consistent win condition is **distributed/relational evidence**, especially bridge and multi-hop questions. Simple fact retrieval frequently favours or matches strong hybrid RAG. Heavy LLM-based graph construction is increasingly being replaced by lazy, incremental, summary-free or cheap structural indexes. Your +0.21 bridge gain and −0.03 single-fact effect are strongly directionally consistent with this literature. (Sources: https://arxiv.org/abs/2506.05690 ; https://arxiv.org/abs/2502.11371) citeturn687769view0turn687769view1

**Graph databases beyond Neo4j:** There is no technical requirement that GraphRAG use Neo4j—or any graph DB. FalkorDB and Memgraph are strong graph-native GraphRAG options; Neptune/TigerGraph/Arango suit enterprise-scale environments; Apache AGE is attractive when Postgres is already central; Kuzu’s October 2025 archive makes the original project unsuitable as a forward-maintained dependency, though forks exist; SQLite/Postgres edge tables are entirely credible for shallow-hop personal-memory retrieval. For an Obsidian-sized system, storage simplicity is likely more valuable than distributed graph machinery. (Sources: https://github.com/kuzudb/kuzu ; https://github.com/crajah/post-graph-rag ; https://memgraph.com/docs/ai-ecosystem/graph-rag) citeturn463052search0turn793648search25turn463052search6

**AI memory / second brains:** The market does **not** converge on mandatory graphs. Zep/Graphiti makes a temporal KG fundamental; Mem0 makes graph support optional in OSS and more integrated in managed v3; Letta, LangMem and Khoj remain non-graph-centric; Basic Memory and Obsidian systems exploit human-authored links without a graph server; MemPalace demonstrates temporal graph memory directly on SQLite. Benchmark leaderboards are presently too protocol-sensitive to support a clean ranking. (Sources: https://github.com/mem0ai/mem0/blob/main/LLM.md ; https://github.com/getzep/graphiti ; https://github.com/MemPalace/mempalace/blob/develop/README.md ; https://github.com/BasedHardware/omi-memory-benchmarks) citeturn732418view6turn685880search13turn773931search0turn732418view8

**“Now is the time of GraphRAG”:** Partly true in the sense that graphs have become a mature **tool in the retrieval toolbox** and temporal/entity memory is genuinely useful. False if interpreted as “graphs have superseded vector/BM25 RAG.” The best 2026 evidence favours **adaptive retrieval**, with hybrid search/reranking for local facts and graph or agentic expansion for structurally difficult queries. LightRAG’s 71.3% versus reranked hybrid’s 71.2% multi-hop answer accuracy in a controlled community benchmark is a useful warning against architecture hype, even though LightRAG’s context recall was substantially higher. (Source: https://github.com/michalwojdylak/rag-2026-benchmark) citeturn687769view5

**Neo4j:** Neo4j is financially and commercially significant, reporting **$300M ARR as of 9 December 2026**, up from **>$200M ARR in November 2024**, with large-enterprise adoption and a credible graph/GenAI business. Those are **company-reported ARR figures, not audited revenue**. Its technical relevance is strongest when relationship traversal is intrinsic to the workload; it is neither necessary nor sufficient for good GraphRAG. Community remains GPLv3, Enterprise commercial, and Aura provides the managed-cloud revenue leg. No official IPO timetable was verified. (Sources: https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/ ; https://neo4j.com/press-releases/neo4j-revenue-milestone-2024/ ; https://neo4j.com/open-core-and-neo4j/) citeturn732418view0turn732418view1turn732418view3

### Claims I could not verify to the requested standard

- I could not verify from a **primary Apple or regulator source** that Apple acquired Kuzu in October 2025. The original Kuzu repository being archived on **10 October 2025** is verified; an Apple acquisition is supported only by secondary reporting among the sources I opened. Primary archive source: https://github.com/kuzudb/kuzu ; secondary acquisition report: https://www.turkiyetoday.com/business/apple-acquires-turkish-founded-database-startup-kuzu-3214520. citeturn463052search0turn463052search2
- I could not establish a current December 2026 **ArangoDB Community Edition licence** from a current primary licensing page with the same confidence as the other stores. Older primary Arango material states Apache-2.0 Community Edition, while current commercial documentation emphasises licensed Enterprise/platform features. I therefore did not silently assume the historical licence remained unchanged. Current feature/licensing source opened: https://docs.arango.ai/contextual-data-platform/features-and-licensing/ ; historical primary material: https://arangodb.com/wp-content/uploads/2022/05/ArangoDB_Developer_Overview_v4_FINAL_5.12.22.pdf#page=1. citeturn625373search13turn773931search52
- I could not find credible, standardised **indexing-token/call/time figures** for every GraphRAG implementation. For HippoRAG 2, Graphiti, Cognee, neo4j-graphrag, LlamaIndex PropertyGraphIndex and nano-graphrag the cost is configuration/corpus/model dependent; absence of a published universal figure is **unknown/not disclosed**, not zero.
- I could not find a credible independent benchmark showing that **neo4j-graphrag-python itself** improves QA compared with equivalent retrieval implemented outside Neo4j. It is an orchestration/retrieval package; benchmark outcomes depend on the retriever/query plan. Source: https://github.com/neo4j/neo4j-graphrag-python. citeturn685880search0
- I could not find a rigorous independent benchmark establishing **nano-graphrag** as superior to Microsoft GraphRAG, LightRAG or a hybrid baseline. Source: https://github.com/gusye1234/nano-graphrag/releases. citeturn959021search31
- I did not find an audited public breakdown of **Neo4j recognised revenue by Enterprise subscriptions, Aura, marketplaces or services**. Public figures are ARR/company disclosures; product pricing confirms the monetisation channels but not their respective revenue contribution. Sources: https://neo4j.com/pricing/ ; https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/. citeturn732418view4turn732418view0
- I could not verify a Neo4j **IPO filing, IPO date or officially announced timetable** through 12 December 2026. Secondary trackers mentioning IPO speculation are insufficient to establish one.
- I could not treat Mem0’s **92.5 LoCoMo / 94.4 LongMemEval**, Supermemory’s **93.0/94.0**, or similar vendor numbers as mutually comparable because retrieval depth, reader model, judge model and benchmark protocol differ. The vendors themselves disclose material differences, and independent/community benchmark authors explicitly warn about them. Sources: https://github.com/mem0ai/mem0 ; https://supermemory.ai/research/ ; https://github.com/BasedHardware/omi-memory-benchmarks. citeturn732418view5turn732418view7turn732418view8
- I could not verify that a dedicated graph database is required for any general class of GraphRAG problem. To the contrary, primary/open implementations demonstrate PostgreSQL edge tables, SQLite temporal triples, trees and file/link graphs as viable alternatives. Sources: https://github.com/crajah/post-graph-rag ; https://github.com/MemPalace/mempalace/blob/develop/website/concepts/knowledge-graph.md ; https://arxiv.org/abs/2401.18059. citeturn793648search25turn773931search2turn687769view2

## Sources (safe_urls/citations)
- https://aclanthology.org/2026.realm-1.80/
- https://arangodb.com/wp-content/uploads/2022/05/ArangoDB_Developer_Overview_v4_FINAL_5.12.22.pdf#page=1
- https://arxiv.org/abs/2401.18059
- https://arxiv.org/abs/2409.13731
- https://arxiv.org/abs/2410.05779
- https://arxiv.org/abs/2501.13956
- https://arxiv.org/abs/2502.11371
- https://arxiv.org/abs/2502.14802
- https://arxiv.org/abs/2506.05690
- https://arxiv.org/abs/2605.15184
- https://arxiv.org/abs/2607.11683
- https://arxiv.org/abs/2608.24921
- https://arxiv.org/abs/2610.06902
- https://aws.amazon.com/about-aws/whats-new/2025/01/amazon-neptune-open-source-graphrag-toolkit/
- https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-neptune-supports-byokg-rag-toolkit/?trk=article-ssr-frontend-pulse_little-text-block
- https://community.obsidian.md/plugins/smart-connections
- https://community.obsidian.md/plugins/vault-operator
- https://dancenitra.github.io/agora/public/posts/does-long-context-kill-rag.html
- https://developers.llamaindex.ai/python/framework-api-reference/indices/property_graph/
- https://developers.llamaindex.ai/python/framework/module_guides/indexing/lpg_index_guide/?h=texttocypher
- https://docs.arango.ai/arangodb/
- https://docs.arango.ai/contextual-data-platform/autograph/importer/
- https://docs.arango.ai/contextual-data-platform/features-and-licensing/
- https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-graphs.html
- https://docs.khoj.dev/contributing/development/
- https://docs.letta.com/v1-sdk/memory/archival-memory
- https://docs.letta.com/v1-sdk/memory/context-hierarchy
- https://docs.letta.com/v1-sdk/memory/memory-blocks
- https://docs.rs/crate/sqlite-graph/latest
- https://duckdb.org/community_extensions/extensions/duckpgq
- https://duckdb.org/docs/current/guides/sql_features/graph_queries
- https://github.com/BasedHardware/omi-memory-benchmarks
- https://github.com/FalkorDB/GraphRAG-SDK
- https://github.com/Falkordb/FalkorDB
- https://github.com/HKUDS/LightRAG
- https://github.com/Kineviz/bighorn
- https://github.com/MaoXianXin/nano-graphrag
- https://github.com/MemPalace/mempalace/blob/develop/README.md
- https://github.com/MemPalace/mempalace/blob/develop/mempalace/README.md
- https://github.com/MemPalace/mempalace/blob/develop/mempalace/knowledge_graph.py
- https://github.com/MemPalace/mempalace/blob/develop/website/concepts/knowledge-graph.md
- https://github.com/OpenSPG/kag
- https://github.com/WeijianQ/HippoRAG2Official
- https://github.com/agentflare-ai/sqlite-graph/blob/main/README.md
- https://github.com/basicmachines-co/basic-memory/blob/main/README.md
- https://github.com/circlemind-ai/fast-graphrag
- https://github.com/colliery-io/graphqlite
- https://github.com/crajah/post-graph-rag
- https://github.com/cwida/duckpgq-extension
- https://github.com/getzep/graphiti
- https://github.com/gusye1234/nano-graphrag/releases
- https://github.com/josephgranata/kuzu-graph-vela-fork
- https://github.com/khoj-ai/khoj
- https://github.com/kuzudb/kuzu
- https://github.com/langchain-ai/langmem/blob/main/README.md
- https://github.com/logancyang/obsidian-copilot/blob/master/docs/vault-search-and-indexing.md
- https://github.com/mem0ai/mem0
- https://github.com/mem0ai/mem0/blob/main/LLM.md
- https://github.com/michalwojdylak/rag-2026-benchmark
- https://github.com/microsoft/graphrag/blob/main/docs/query/overview.md
- https://github.com/microsoft/graphrag?spm=a2c6h.13046898.publish-article.49.4bfa6ffa22E2xM
- https://github.com/neo4j/neo4j-graphrag-python
- https://github.com/run-llama/llama_index/blob/main/llama-index-core/llama_index/core/indices/property_graph/base.py
- https://github.com/shwetarkadam/sqlite-graph
- https://github.com/tigergraph/graphrag
- https://github.com/tigergraph/graphrag/blob/main/CHANGELOG.md
- https://github.com/topoteretes/cognee/
- https://github.com/topoteretes/cognee/blob/main/examples/README.md
- https://help.getzep.com/graphiti/getting-started/overview
- https://memgraph.com/docs/ai-ecosystem/graph-rag
- https://memgraph.com/legal
- https://microsoft.github.io/graphrag//index/overview/
- https://neo4j.com/blog/graph-database/walmart-neo4j-competitive-advantage/
- https://neo4j.com/blog/news/neo4j-graphaware-open-standards/
- https://neo4j.com/company/
- https://neo4j.com/customer-stories/
- https://neo4j.com/customer-stories/astrazeneca-graphsummit-2026/
- https://neo4j.com/customer-stories/bnp-paribas-personal-finance/
- https://neo4j.com/docs/neo4j-graphrag-python/current/
- https://neo4j.com/open-core-and-neo4j/
- https://neo4j.com/press-releases/neo4j-acquires-graphaware/
- https://neo4j.com/press-releases/neo4j-announces-seriesf-funding/
- https://neo4j.com/press-releases/neo4j-revenue-milestone-2024/
- https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/
- https://neo4j.com/pricing/
- https://pypi.org/project/neo4j-graphrag/
- https://supermemory.ai/research/
- https://www.caplight.com/company/neo4j
- https://www.cognee.ai/changelog
- https://www.getzep.com/platform/graphiti/
- https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/?trk=article-ssr-frontend-pulse_little-text-block
- https://www.tigergraph.com/license-agreement/
- https://www.turkiyetoday.com/business/apple-acquires-turkish-founded-database-startup-kuzu-3214520