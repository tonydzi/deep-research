# DR26-12-12-MACSTUDIOM4-01-1407 — raw report from claudeai

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# Graph RAG, Graph Databases and AI Memory Products: State of the Field, December 2026

# Graph RAG, Graph Databases and AI-Memory Products: State of the Field, December 2026

**Bottom line: it is not "the time of graph RAG" in general, but it is the time of graph RAG for multi-hop questions.** Controlled 2025–2026 studies agree that graphs reliably help on multi-hop and "bridge" questions, are neutral to slightly harmful on single-fact lookups, and add little to final answer accuracy. Your Obsidian numbers (+0.21 AllHops@5 on bridge questions, −0.03 on single-fact questions, 64.8% vs 63.9% answer quality) fit that pattern almost exactly. Meanwhile the wider market has moved in a different direction: toward agentic search, long context and *optional* graphs. Mem0 removed external graph stores from its open-source SDK, Letta never built one, Kuzu was archived, and the best-publicised memory "wins" turn out to be plain vector search or plain files.

## TL;DR

- **Literature agrees with your data.** The broadest controlled comparison (Han et al., "RAG vs. GraphRAG", arXiv 2502.11371) finds RAG better on single-hop/detail questions and GraphRAG better on multi-hop reasoning. GraphRAG-Bench (ICLR'26) reports that GraphRAG "frequently underperforms vanilla RAG" outside complex reasoning. Answer-level gains are small (HippoRAG 2: mean F1 59.8 vs 57.0). The best-supported design is a router or a graph *expansion* on top of hybrid search, not a graph-first pipeline.
- **Most memory products made the graph optional or dropped it.** Mem0 removed external graph stores (Neo4j, Memgraph, Kuzu, AGE, Neptune) from its v3 open-source SDK; graph memory is now a built-in Platform feature. Letta's filesystem agent scored 74.0% on LoCoMo, against 68.5% for Mem0's graph variant. MemPalace's 96.6% LongMemEval R@5 is essentially ChromaDB's default embeddings. Graph-mandatory systems are Zep/Graphiti and Cognee; Basic Memory derives its graph from Markdown links in SQLite. Every headline memory benchmark (LoCoMo, LongMemEval) is disputed.
- **The graph-database market is consolidating and its licences are tightening.** Kuzu was archived on 10 Oct 2025 after Apple agreed to acquire Kùzu Inc.; forks include LadybugDB, Bighorn and RyuGraph. ArangoDB moved to BSL 1.1, Memgraph is BSL 1.1 and FalkorDB is SSPLv1. Neo4j (Community GPLv3) said on 19 Nov 2024 that it had "surpassed $200 million in annual recurring revenue (ARR)", doubling ARR over three years. In the same release it said a $50M Noteus Partners investment "reaffirms" its $2B valuation (TechCrunch put it at $2.2B). It committed $100M to agentic AI in Oct 2025, but has no IPO filing. For a personal vault, an edge table plus vector index in SQLite/Postgres is a defensible substitute for a graph DB.

## Key Findings

1. **Where graphs win:** multi-hop/bridge questions where the needed passages share an entity but not vocabulary. HippoRAG 2 improves passage Recall@5 by 5.0 points on MuSiQue and 13.9 on 2Wiki over NV-Embed-v2. Han et al. show GraphRAG-local beating RAG on reasoning-heavy MultiHop-RAG categories.
2. **Where graphs lose:** single-hop facts, detail questions and summarization judged without position bias. LinearRAG's authors measured context relevance of 36.86%–54.61% for LightRAG/HippoRAG versus 62.87% for vanilla RAG on GraphRAG-Bench: graph expansion adds recall *and* noise.
3. **Evaluation artefacts inflated early claims.** Zeng et al. (arXiv 2506.06331) showed LightRAG's reported 72% vs 28% win rate over NaiveRAG reverses once position, length and trial biases are removed. When LightRAG was compared *with itself*, win rates differed by over 30% depending on answer order.
4. **Indexing cost is the real tax.** In a Microsoft paper (TREX, arXiv 2503.02922), indexing HotPotQA cost $389.12 with GraphRAG, $36.51 with RAPTOR/TREX and $0.75 with hybrid search (GPT-4o pricing). LazyGraphRAG claims indexing at 0.1% of full GraphRAG (self-reported by Microsoft Research).
5. **Memory benchmarks are not trustworthy as single numbers.** The evidence all points the same way: run your own eval, as you did.
   - The Zep/Mem0 LoCoMo dispute. Zep claimed 84%. Mem0's paper reported Zep at 65.99%, Zep's correction gave 75.14%, and Mem0's re-correction gave 58.44%.
   - The MemPalace audit.
   - Full-context baselines that beat specialised memory: 72.9% on LoCoMo in Zep's chart, 93.83% in HEAMS.

## Details

### Q1. Graph RAG methods

**How to read this section:** "index-time" means what the LLM must do before any question arrives; "query-time" means what happens per question. Benchmark numbers are from the method's own authors unless stated otherwise.

**Microsoft GraphRAG (Edge et al., arXiv 2404.16130, April 2024)**
- *Index:* LLM-based entity and relationship extraction for every chunk, then Leiden community detection and LLM-written community summaries at several hierarchy levels. This is the most expensive pipeline in this report.
- *Query:* **global search** map-reduces over community summaries (corpus-wide "sensemaking" questions). **Local search** starts from entities matched to the query. **DRIFT** combines local search with community context.
- *Wins:* global/thematic questions judged on comprehensiveness and diversity. But Han et al. found community-based global search "generally underperforms" RAG on query-based summarization once position bias is controlled. Community global search also sacrifices query-specific detail on QA.
- *Cost:* $389.12 versus $0.75 for hybrid search to index HotPotQA in Microsoft's own TREX paper. The RAS paper estimates $85k–$500k to index Wikipedia-scale corpora with GraphRAG (an estimate, not a measurement).
- *Maintenance:* active. The v3.x line shipped in 2026: v3.1.1 on 18 Jul 2026 and v3.3.0 on 8 Oct 2026.

**LazyGraphRAG (Microsoft Research blog, 25 Nov 2024)**
- *Index:* no LLM summarization. It extracts noun phrases and builds a co-occurrence concept graph with community detection.
- *Query:* defers LLM work to query time under a "relevance test budget".
- *Claims (self-reported):* indexing cost "identical to vector RAG and 0.1% of the costs of full GraphRAG". Comparable quality to Global Search at "more than 700 times lower query cost". At 4% of Global Search's query cost, it "significantly outperforms all competing methods" on local and global queries.
- *Caveats:* the numbers are Microsoft's own. Secondary sources report that LazyGraphRAG shipped into Microsoft products (Discovery, Azure Local) rather than the open-source library; I could not confirm this from a primary source.

**LightRAG (HKU, arXiv 2410.05779)**
- *Index:* LLM extraction of entities and relations into a graph, plus vector indexes over entities, relations and chunks. Supports incremental inserts.
- *Query:* dual-level (low-level entity, high-level theme) keyword extraction by the LLM, then graph and vector retrieval. "mix" mode adds chunk vectors.
- *Wins:* the original paper reported large LLM-judge win rates over NaiveRAG and GraphRAG. Independent re-evaluations largely erase them. Zeng et al. show the 72% vs 28% win over NaiveRAG flipping to a slight NaiveRAG lead after debiasing. A 2026 Lund University master's thesis concludes reranking matters more, and that LightRAG adds only "modest additional gain over a fully stacked chunk-based pipeline". NodeRAG's authors report MuSiQue accuracy of 36.00% for LightRAG, against 41.71% for GraphRAG and 46.29% for NodeRAG (competitor-reported).
- *Maintenance:* very active (v1.5.8 is the latest release).

**HippoRAG 1 (arXiv 2405.14831, NeurIPS 2024) and HippoRAG 2 (arXiv 2502.14802, "From RAG to Memory", Feb 2025)**
- *Index:* LLM OpenIE extracts triples into a schemaless KG. HippoRAG 2 adds passage nodes and synonym edges.
- *Query:* links the query to graph nodes (v2 links the whole query to triples, with an LLM filter), then runs Personalized PageRank to spread relevance to connected passages. This is single-step multi-hop retrieval.
- *Results:* HippoRAG 1 reports up to 20% higher R@5 on 2WikiMultiHopQA. HippoRAG 2 reports passage Recall@5 of **74.7 (MuSiQue), 90.4 (2Wiki), 96.3 (HotpotQA)**, which is +5.0 and +13.9 points over NV-Embed-v2 on MuSiQue and 2Wiki. Mean F1 is **59.8 vs 57.0** for dense retrieval across seven benchmarks, so answer gains are smaller than retrieval gains. Ablations show the design choices drive the result: query-to-node linking drops average Recall@5 to 59.6, against 87.1 for the full system.
- *Cost:* 1.2 s per query versus 0.3 s for dense retrieval, and 9.9 GB versus 1.7 GB of GPU memory (MuSiQue).
- *Third-party:* with a Qwen3.5-27B reader, HippoRAG 2 reaches EM/F1 of 56.6/67.9 against 51.3/61.2 for NV-Embed-v2 (HyperAddress paper, arXiv 2610.35412). The 2026 Lightfoot paper beats HippoRAG 2 by 4.8 points of MuSiQue R@5. HippoRAG 2 is the strongest-validated "graph for multi-hop retrieval" method, and also the one being overtaken.
- *Relevance to you:* HippoRAG 1 reports an "all-recall" metric (AR@5: all supporting passages in the top 5), which is conceptually identical to your AllHops@5. HippoRAG's AR@5 is 22.4 on MuSiQue and 75.7 on 2Wiki.

**RAPTOR (Sarthi et al., 2024)**
- *Index:* recursively clusters chunks and LLM-summarizes the clusters into a tree.
- *Query:* retrieves across tree levels.
- *Results:* Han et al. treat it as "hierarchical summary-based GraphRAG". Its indexing cost sits between hybrid search and GraphRAG ($36.51 vs $389.12 on HotPotQA in the TREX paper). It wins on long-document questions needing multi-granular context.

**KAG (Ant Group / OpenSPG)**
- *Design:* knowledge-augmented generation combining a schema-constrained KG (OpenSPG), mutual indexing between graph and text chunks, and logical-form-guided hybrid reasoning. Aimed at professional domains (finance, medicine, government).
- *Gaps:* I did not verify its current benchmark numbers or repository status in this research (see Caveats).

**Graphiti / Zep (arXiv 2501.13956, Jan 2025)**
- *Index:* every episode (message or document) triggers LLM extraction of entities and facts into a **bi-temporal** knowledge graph, with event time and ingestion time on each edge. Facts are invalidated rather than deleted.
- *Query:* hybrid of BM25, embeddings and graph BFS, with RRF/MMR/cross-encoder reranking.
- *Results:* the Zep paper reports beating MemGPT on Deep Memory Retrieval and improvements on LongMemEval (self-reported).
- *Cost:* the write path is LLM-heavy, with one extraction pass per chunk.
- *Maintenance:* very active. Graphiti 1.0 rc1 shipped on 24 Nov 2026.

**Cognee**
- *Index:* "ECL" pipeline (extract, cognify, load) building a KG plus vector index plus relational catalog.
- *Query:* graph-completion, vector and hybrid search modes. Details under Q3.

**neo4j-graphrag (Python)**
- *Design:* Neo4j's official package. Builds a KG with LLM extractors, then offers retrievers: vector, hybrid (vector + full-text), and VectorCypher/HybridCypher, where a Cypher query expands from the retrieved nodes.
- *Your results:* this is exactly the split you measured. The plain hybrid retriever scored 0.398 and Cypher expansion scored 0.562.
- *Maintenance:* active, with roughly monthly releases (1.23.0 on 28 Oct 2026).

**LlamaIndex PropertyGraphIndex**
- *Design:* pluggable extractors (implicit/structural, schema-guided LLM, free-form LLM) into a property graph store (Neo4j, FalkorDB, Kuzu, etc.). Retrievers include synonym/keyword, vector-context and text-to-Cypher.
- *Gaps:* no independent benchmark was found.

**nano-graphrag and fast-graphrag**
- *nano-graphrag:* a minimal reimplementation of GraphRAG. Its README now points users to the author's "memobase" project; no recent release date was found, so treat it as low-activity.
- *fast-graphrag (CircleMind):* PageRank-based. Last updated 1 Nov 2025 (v0.0.5). The organisation now presents itself as "smooth" (AI browser automation), so treat the project as dormant. In one 2026 thesis benchmark it trailed LightRAG on most metrics.

**Notable 2025–2026 newcomers**
- NodeRAG (heterogeneous nodes) and PathRAG (relational-path pruning).
- LinearRAG (arXiv 2510.10114). It explicitly targets the noise problem: graph methods' low context relevance.
- HyperAddress (attention-steered hypergraph retrieval). It reports average QA EM/F1 of 60.1/71.4 against 56.6/67.9 for HippoRAG 2.
- Lightfoot (exact document deletion), ISO-RAG, and WildGraphBench (arXiv 2602.02053).
- Almost all report wins via self-run baselines, so treat them as hypotheses.

### Q2. Graph stores beyond Neo4j

| Store | Licence (date of change) | Deployment | Vector support | Typical GraphRAG use |
|---|---|---|---|---|
| **Neo4j** | Community GPLv3; Enterprise closed-source commercial since 3.5 | Self-managed; AuraDB (Free, Professional, Business Critical, Virtual Dedicated Cloud) on AWS/GCP/Azure | Native vector index | Default target of neo4j-graphrag, LlamaIndex, Graphiti, Cognee, (formerly) Mem0 |
| **Kuzu** | MIT; **archived 10 Oct 2025** (final 0.11.3) after Apple agreed to buy Kùzu Inc. The EU's significant-acquisitions list (10 Oct 2025) says Apple "will acquire all shares and hire select employees of Kuzu"; the University of Waterloo confirms | Embedded, in-process | Vector + FTS extensions | Was the default embedded graph for Cognee and an option in Mem0 |
| **Kuzu forks** | MIT: LadybugDB (community successor; Cognee 1.0 default), Bighorn (Kineviz, server mode), RyuGraph, Vela Partners fork (concurrent multi-writer, Nov 2025) | Embedded | Inherited | Agent memory |
| **FalkorDB** | SSPLv1 (source-available) | Redis-module server; managed cloud | Vector index in the same store | Graphiti and Cognee adapters; published Kuzu migration guide (12 Oct 2025) |
| **Memgraph** | Community BSL 1.1; Enterprise under MEL; v3.12.0 (July 2026) | In-memory server; managed | Vector search in platform | Mem0 (former) backend; GraphRAG toolkits |
| **ArangoDB** | Apache 2.0 → **BSL 1.1** source plus Community License binaries (announced Oct 2023, effective 3.12 in 2024; 100 GB cluster cap; CE terms changed again in 3.12.5) | Multi-model server; managed | Vector + search | Multi-model doc+graph RAG |
| **Apache AGE** | Apache 2.0; ASF top-level project since May 2022 | PostgreSQL extension (openCypher inside SQL); Azure Database for PostgreSQL preview from Oct 2024 | Pair with pgvector | Mem0 (former) backend; "Postgres-only" GraphRAG |
| **DuckPGQ** | Community extension of DuckDB | Embedded, analytical | DuckDB's VSS extension | SQL/PGQ (SQL:2023) graph pattern matching and shortest paths over existing tables |
| **Amazon Neptune / Neptune Analytics** | Proprietary managed | AWS managed | Neptune Analytics supports vector search alongside graph | Cognee uses `neptune_analytics` as *both* graph and vector store; Mem0 (former) backend |
| **ArcadeDB** | Apache 2.0 | Server/embedded, multi-model | Vector in the same store | Positions itself as the Kuzu/Neo4j open-source alternative (vendor claims) |
| **NebulaGraph, TigerGraph, SurrealDB** | Not re-verified in this research | Distributed servers / multi-model | Vendor-claimed | Niche in GraphRAG tooling |

Notes on the less obvious rows:
- **Apache AGE** is alive but slow. v1.6.0 was released on 22 Sep 2025, newer images pair AGE 1.8.0 with PostgreSQL 18, and ASF board reports through 2025 describe it as "ongoing, but low activity".
- **DuckPGQ** started as a CWI research prototype (CIDR 2023, VLDB 2023 demo). From DuckDB 2.0 you must opt in to its grammar with `SET active_grammar_extensions = ['duckpgq']`. DuckDB's own blog (22 Oct 2025) uses it for fraud-ring detection.
- **Kuzu's archival hit downstream projects.** GitLab's knowledge-graph team chose to build a graph query engine on ClickHouse rather than fork Kuzu. Cognee switched its default to Ladybug.

**"Graph without a graph DB."** Several products already do this:
- Basic Memory keeps relations derived from wikilinks in SQLite (FTS5 + sqlite-vec) or Postgres. Its `build_context` walks the relation graph 1–3 hops.
- Mem0 Platform's v3 "built-in" graph is entity co-occurrence linking used as a ranking boost, with no external graph DB.
- Cognee supports Postgres as a graph backend.

For a vault of a few thousand notes, a `links(src, dst, type)` table plus a vector index and BM25 supports 1–3-hop expansion with recursive CTEs, at no measurable disadvantage. This is the architecture of your "lightweight graph expansion" (0.493). Your Neo4j Cypher result (0.562) suggests the *expansion logic*, not the engine, is what matters. That is my inference: you could replicate the Cypher traversal in SQL and test it.

### Q3. AI memory / "second brain" products

| Project | Storage | Graph | Reason (quoted or paraphrased) | Source |
|---|---|---|---|---|
| **Mem0** (OSS v3) | Vector store (Qdrant/pgvector/Chroma etc.) + LLM fact extraction | **Absent in OSS** (removed in v3); **built-in, always-on on Platform** | Platform docs: "There is no Neo4j, Memgraph, or other graph store to deploy". The graph now only boosts ranking via shared entities. Mem0's own paper showed the graph variant ~2% better overall, but secondary analyses note it lost on single- and multi-hop questions at higher latency and token cost | Mem0 docs (Graph Memory; OSS v2→v3 and Platform v2→v3 migration guides); arXiv 2504.19413 |
| **Mem0** (pre-v3, 2024–early 2026) | Vector + optional Neo4j/Memgraph/Kuzu/Neptune/Apache AGE | **Optional** (`enable_graph`) | Opt-in layer to "capture complex relational structures" | Mem0 paper; graph-memory docs |
| **Zep** | Graphiti temporal KG on Neo4j (other backends supported by Graphiti) | **Mandatory** | Paper: memory is "a temporally-aware dynamic knowledge graph", built for facts that change over time | arXiv 2501.13956 |
| **Graphiti** | Neo4j / FalkorDB / Kuzu / Neptune (backend set not fully re-verified) | **Mandatory** (it *is* the graph engine) | Bi-temporal edges allow fact invalidation rather than deletion | Zep paper; Graphiti releases |
| **Letta (MemGPT)** | Agent-managed memory blocks + archival memory + files (Postgres/SQLite; not re-verified) | **Absent** | Blog: "agent capabilities matter more than the tools". A filesystem agent scored 74.0% on LoCoMo | Letta blog, 12 Aug 2025 |
| **Cognee** | Relational (SQLite/Postgres) + vector (LanceDB/pgvector/…) + graph (Ladybug default since 1.0; Kuzu, Neo4j, Neptune, Postgres) | **Mandatory** | Combines "meaning (embeddings) and structure (graph relationships)". Docs warn embedded Kuzu's file locking is unsuitable for multi-agent use | Cognee docs (store configurations, deployment) |
| **MemPalace** (Apr 2026) | ChromaDB (default) + SQLite; pluggable backend | **Absent** (the "palace" is metadata fields) | README: "Verbatim storage, pluggable backend", with no LLM deciding what to keep | GitHub README; arXiv 2604.21284 |
| **Basic Memory** | Markdown files + SQLite (FTS5, sqlite-vec) or Postgres; AGPL-3.0 | **Yes, derived** (wikilinks → relations in SQL; no graph DB) | "Just files plus a local SQLite index"; files remain the source of truth | GitHub README |
| **Supermemory** | Hosted memory + RAG API | **Yes** (docs describe a "semantic memory graph and user profiles") | Unifies memory and document retrieval in one context pool (per third-party description) | arXiv 2604.27906 (description of Supermemory docs) |
| **LangMem** | LangGraph long-term store (Postgres / in-memory) | **Absent** (not re-verified) | Memory as namespaced key-value + vector documents | Not re-verified |
| **Khoj** | Postgres + pgvector (not re-verified) | **Absent** (not re-verified) | Self-hostable "AI second brain" over notes | Not re-verified |
| **Obsidian Smart Connections / Copilot** | Local embeddings stored in the vault / local vector index (not re-verified) | **Absent** (Obsidian's own link graph is not used for retrieval) | Local-first semantic search | Not re-verified |

**Pattern:** projects built for *changing facts about entities over time* (Zep/Graphiti) keep a mandatory graph. Projects built for *recall of what was said* (Mem0 OSS, Letta, MemPalace) dropped or never adopted one. Projects built on *human-authored notes* (Basic Memory) get the graph almost for free from links. That is the closest analogue to your vault, and it explains why your graph helps: Obsidian wikilinks are high-precision, human-made edges, unlike LLM-extracted triples.

**Public benchmarks and disputes**
- **Mem0 paper (28 Apr 2025, self-reported).** 26% relative improvement over OpenAI memory on LoCoMo (LLM-as-judge), graph variant "around 2% higher" overall, "91% lower p95 latency" and ">90% token cost" savings versus full context. Scores per Zep's chart: Mem0 66.88, Mem0g 68.44.
- **Zep rebuttal.** Daniel Chalef and Preston Rasmussen published "Lies, Damn Lies, & Statistics: Is Mem0 Really SOTA in Agent Memory?" on Zep's blog, first on 6 May 2025.
  - Zep says Mem0 mis-implemented Zep in three ways: both speakers assigned the user role, timestamps put in message text, sequential searches.
  - With a corrected setup Zep reports "75.14% +/- 0.17 J score", about a 10% relative improvement over Mem0's best configuration (Mem0 Graph, 68.44%). A GPT-4o-mini full-context baseline scored 72.90%.
  - Zep also argues LoCoMo is flawed: transcripts fit in one context window, and one category lacks usable ground truth.
- **The earlier Zep claim.** Mem0's GitHub issue #5, "Revisiting Zep's 84% LoCoMo Claim", argues Zep's 84% excluded the adversarial category from the denominator. The score trail runs 65.99% ± 0.16 (Zep as reported in Mem0's paper), then 75.14% ± 0.17 (Zep's own correction), then 58.44% ± 0.20 (Mem0's re-correction). The 58.44% figure was confirmed only via secondary sources.
- **Letta (12 Aug 2025).** A filesystem-only agent scored 74.0% on LoCoMo with GPT-4o-mini.
- **Independent harnesses.** HEAMS (arXiv 2611.20144) measured LoCoMo accuracy of 93.83% for full in-context, 89.35% for HippoRAG, 81.23% for Mem0 and 74.16% for Letta. In-context used ~97,900 agent tokens per question versus ~1,240 for Mem0, so cost, not accuracy, is the memory systems' advantage. The xmemory paper (arXiv 2604.27906) found Mem0 *without* graph at 87.24% F1 versus 86.07% *with* graph.
- **Mem0's 2026 numbers (self-reported, after its April 2026 algorithm rework).** 92.5 on LoCoMo, 94.4 on LongMemEval, 64.1 on BEAM at 1M tokens and 48.6 at 10M (as summarised by a competitor's blog).
- **MemPalace (April 2026).** It claimed 100% on LongMemEval. An independent audit (GitHub issue, April 2026; analysed in arXiv 2604.21284) found:
  - the 96.6% R@5 is ChromaDB's default all-MiniLM-L6-v2 embeddings over verbatim chunks;
  - the 100% required iterative LLM reranking;
  - the 100% LoCoMo score used top_k=50, i.e. effectively the whole conversation (honest result: 60.3% R@10 raw);
  - the "lossless" AAAK compression drops R@5 to 84.2%.
  The README now leads with the 96.6% raw figure.

### Q4. Hype timeline 2023–2026, and the "time of graph RAG" claim

| When | Event | Signal |
|---|---|---|
| 2023 | Vector-DB/RAG boom | RAG becomes the default enterprise LLM pattern |
| Apr 2024 | Microsoft GraphRAG paper (arXiv 2404.16130); open-sourced mid-2024 | Graph RAG hype begins: "global sensemaking" |
| Oct 2024 | LightRAG | Cheaper graph RAG; large LLM-judge win-rate claims |
| Nov 2024 | LazyGraphRAG; Neo4j passes $200M ARR | Vendors reposition graphs as "GenAI infrastructure" |
| Jan–Apr 2025 | Zep paper; HippoRAG 2; "RAG vs. GraphRAG" (Feb); Mem0 paper (Apr) | Memory products adopt temporal/optional graphs |
| May 2025 | Claude Code's creator says on the Latent Space podcast that agentic search "outperformed everything. By a lot." | "grep is all you need" for code agents |
| Jun 2025 | GraphRAG-Bench; "unbiased evaluation" paper | Academic correction: graph gains are task-specific and partly evaluation bias |
| Aug 2025 | Letta "Is a Filesystem All You Need?" | Memory-tool scepticism |
| Sep–Oct 2025 | Neo4j Infinigraph (Sep) and $100M agentic-AI investment (2 Oct); Kuzu archived (10 Oct) | Incumbent doubles down; embedded challenger disappears |
| Feb 2026 | Boris Cherny: early Claude Code used "RAG + a local vector db", but "agentic search generally works better" | "RAG is dead" claims return |
| Apr 2026 | Mem0 v3 removes OSS graph stores; MemPalace launches and its benchmark is audited | Graph optional; benchmark scepticism peaks |
| 2026 | GraphRAG-Bench at ICLR'26; "RAG vs GraphRAG" revised to v4 (Nov 2026); wave of HippoRAG-successor papers | Graph RAG is mature research, not a default |

**Evidence for "now is the time of graph RAG":**
- Consistent multi-hop retrieval gains: HippoRAG 2 +13.9 R@5 on 2Wiki; GraphRAG-Bench complex reasoning; Han et al. multi-hop.
- On MultiHop-RAG, 13.6% of queries are answered correctly *only* by GraphRAG versus 11.6% only by RAG. The methods are complementary, and a hybrid of the two improved results.
- Enterprise demand signals: Neo4j says 56% of its top 100 customers increased their footprint in 2025, and SiliconANGLE reports six-fold growth in GenAI customers (company-reported).

**Evidence against:**
- GraphRAG-Bench's own framing: GraphRAG "frequently underperforms vanilla RAG on many real-world tasks". On Medical contextual summarization, reranked RAG scored 65.75% against 63.08% for HippoRAG2.
- Context-relevance collapse (36.86–54.61% vs 62.87%).
- Win-rate claims reversing after debiasing.
- Indexing cost of 100–500× hybrid search.
- Long-context and full-context baselines beating memory systems.
- Agentic grep beating vector RAG for code.
- Mem0 removing its graph integration.

**Verdict on the claim:** graph-*augmented* retrieval is now a well-understood tool for one question class. "Graph-first RAG" is not ascendant; the 2026 frontier is routing, agentic multi-step search and cheap graphs (LazyGraphRAG, LinearRAG, link tables).

### Q5. Neo4j, the company

- **Funding and valuation (dated):**
  - Series A $10.6M (2011), B $11M (Nov 2012), C $20M (Jan 2015), D $36M (Nov 2016), E $80M (Nov 2018).
  - **Series F $325M on 17 Jun 2021**, led by Eurazeo with GV, at "more than $2 billion". It was billed as the largest investment in a private database company.
  - A reported $66M Series F-II extension (Nov 2021, CB Insights only, unverified).
  - **$50M from Noteus Partners in Nov 2024**, which "reaffirms" a $2B valuation (TechCrunch said $2.2B).
  - Total raised is around $550M (TechCrunch).
- **Revenue:** surpassed **$200M ARR** (announced 19–21 Nov 2024), "doubling its ARR over the past 3 years", with positive cash flow expected "in the coming quarters" (company-reported). The Oct 2025 release repeats "$200 million in revenue in 2024". No 2025 or 2026 figure has been disclosed.
- **IPO talk:** CEO Emil Eifrem (Nov 2024): "making sure that we're IPO-able". The US is the "logical" venue (Bloomberg via PYMNTS). No filing exists as of Dec 2026.
- **Licensing:**
  - Community Edition is GPLv3.
  - Enterprise Edition has been commercial-only, with closed source components, since 3.5. It was previously AGPLv3 or commercial. Developers can still use Enterprise free through Neo4j Desktop.
  - AuraDB tiers: Free; Professional (~$0.09/GB-hour); Business Critical (~$0.20/GB-hour, 99.95% SLA, added Sep 2024); Virtual Dedicated Cloud (quote; renamed from "AuraDB Enterprise" in Sep 2024). Prices are from third-party copies of the pricing page.
- **Revenue model:** Enterprise subscriptions (self-managed), consumption-priced Aura on AWS/GCP/Azure, and partner channels (AWS, Google Cloud, Azure, Databricks, Snowflake, IBM partner pages). Infinigraph introduced usage-based pricing with independent compute and storage scaling. I found no primary source for specific marketplace listings.
- **2025–2026 product moves:**
  - **Infinigraph** (announced 3–4 Sep 2025): 100TB+ distributed operational and analytical graphs. Sources conflict on whether it launched as GA in Enterprise Edition or as an early-access preview.
  - **$100M board-approved investment in agentic AI** (2 Oct 2025), drawn from the core business, not new funding. It came with Aura Agent (early access) and an MCP server.
  - A reported 2026 acquisition of GraphAware (secondary source only).
- **Customers and use cases (company-reported):**
  - "84% of the Fortune 100"; 1,700 customers and 800 employees (Nov 2024).
  - Named customers: Comcast, NASA, UBS, Volvo Cars, IBM, Walmart, Uber, Klarna, Daimler Truck, BT Group, Adobe, Transport for London (digital twin).
  - Use cases: fraud detection, real-time recommendations, supply chain, knowledge graphs, network/IT ops, and GenAI/GraphRAG.
- **Market share and competitors:** Neo4j's Nov 2024 release cites a 44% share of the graph DBMS category, "based on an analysis by Cupole Consulting Group". Competitors are Memgraph, TigerGraph, FalkorDB, ArangoDB, Amazon Neptune, Azure/Postgres-AGE, Google Spanner Graph, and embedded options (LadybugDB, DuckPGQ). Adjacent competitors include Quantexa (decision intelligence; $2.6B valuation, Series F $175M Mar 2025) and vector databases.

### How the literature compares with your measurements

| Your result | Literature | Agree? |
|---|---|---|
| Graph expansion beats hybrid on AllHops@5 (0.493 / 0.562 vs 0.436; +13% / +29% relative) | HippoRAG 2: +5.0 (MuSiQue) and +13.9 (2Wiki) R@5 points over a strong dense retriever; HippoRAG 1: up to +20% R@5 on 2Wiki | **Agrees.** Your +0.126 absolute is at the high end, plausibly because wikilinks are precise human edges |
| +0.21 on bridge questions, −0.03 on single-fact | Han et al.: RAG better single-hop, GraphRAG better multi-hop; GraphRAG-Bench: wins concentrated in complex reasoning; LinearRAG: graph context relevance 36.86–54.61% vs 62.87% (noise) | **Strongly agrees**, including the small single-fact penalty |
| Neo4j hybrid retriever (0.398) *worse* than your hybrid (0.436); Neo4j+Cypher best (0.562) | Han et al.: "outcomes strongly affected by GraphRAG design choices". HippoRAG 2 ablations: linking strategy swings Recall@5 from 59.6 to 87.1 | **Agrees.** Store choice matters less than fusion, chunking and expansion logic |
| Answer quality flat (64.8% vs 63.9%) on 920 questions | HippoRAG 2 F1 59.8 vs 57.0; Mem0 graph "around 2%" better (self-reported) and lower in an independent test (86.07 vs 87.24 F1); LightRAG's win rate reverses after debiasing | **Agrees.** Retrieval gains shrink at the answer level, especially for fact questions |
| (Implicit) a graph DB is required | Basic Memory, Mem0 Platform and Cognee-on-Postgres use graphs without a graph DB; Kuzu's archival shows platform risk | **Literature and practice suggest it is not required** |

**Where the literature disagrees with, or goes beyond, your data:** global/summary questions, where community-summary graphs claim wins (contested). Temporal "what changed" questions, where Zep's bi-temporal graph is designed to win; you did not test these. Cost: you should expect indexing cost near zero for link-derived graphs, versus 100–500× for LLM-extracted graphs.

## Recommendations

1. **Keep the graph, but route to it.** Use hybrid search by default. Trigger 1–2-hop link expansion when the query looks multi-entity or bridge-like, or when top-k confidence is low. Han et al.'s "Selection" strategy and your +0.21/−0.03 split both justify this, and it should recover the single-fact loss.
2. **Port the Cypher expansion logic to SQL** (a recursive CTE over a wikilink table with sqlite-vec/FTS5) and re-measure. If it matches ~0.56, drop Neo4j as a dependency. If you keep a graph DB, prefer actively maintained, permissively licensed options; avoid newly adopting Kuzu.
3. **Add a cross-encoder reranker after expansion.** It addresses the noise problem the literature identifies and is the cheapest documented lever.
4. **Do not buy LLM-extracted graph RAG (GraphRAG/LightRAG) for a personal vault.** Your human-authored links already provide the precise edges these systems pay hundreds of times more to approximate.
5. **Measure answers on bridge questions separately.** Your flat 64.8/63.9 may hide a bridge-question gain diluted by fact questions. Report answer accuracy per category.
6. **Treat every vendor memory benchmark as marketing.** Test temporal questions if you need memory of changing facts; that is the one place a temporal graph (Graphiti) has a structural argument.

## Verdicts

- **Q1 (methods):** HippoRAG 2-style PPR over a graph is the best-validated multi-hop retrieval method. Microsoft GraphRAG is costly and best reserved for global summaries. LightRAG's headline gains did not survive debiasing. LazyGraphRAG's economics are promising but self-reported. Neo4j-graphrag with Cypher expansion is a solid practical choice, as your data shows.
- **Q2 (stores):** Neo4j remains the default. Licences have tightened elsewhere (BSL/SSPL), and Kuzu's archival makes embedded graph DBs a platform risk. Postgres or SQLite with edge tables is fully adequate at personal scale.
- **Q3 (memory):** The trend is graph-optional. Graphs are mandatory only where temporal entity facts are the product (Zep, Cognee); otherwise vectors, files or link-derived graphs dominate. All headline benchmarks are disputed.
- **Q4 (hype):** "Now is the time of graph RAG" is false as a general claim and true for multi-hop retrieval. The 2025–2026 momentum belongs to agentic search, long context and routing.
- **Q5 (Neo4j):** A healthy ~$200M+ ARR market leader at a ~$2B valuation (flat since 2021), repositioning as the "knowledge layer for agentic systems", with IPO readiness talk but no filing.

## Caveats: claims I could not verify

- KAG (OpenSPG) current benchmark numbers and repository maintenance status.
- nano-graphrag's last commit date.
- The exact backend list of Graphiti in late 2026; Letta, LangMem, Khoj and Obsidian Smart Connections/Copilot storage details (stated from general knowledge, marked "not re-verified").
- NebulaGraph, TigerGraph and SurrealDB licence and vector-support details; the "sqlite-graph" project.
- That LazyGraphRAG never shipped in the open-source graphrag library (secondary sources only).
- Apple's acquisition of Kùzu Inc. The deal itself is confirmed by the EU's significant-acquisitions list (10 Oct 2025) and the University of Waterloo, but I saw no Apple statement.
- Mem0's 58.44% re-correction of Zep's score (from Mem0's GitHub issue #5, seen only via secondary sources; Zep's 75.14% rebuttal was seen first-hand).
- Mem0's 2026 scores (92.5 LoCoMo / 94.4 LongMemEval), seen only via a competitor's summary.
- Neo4j: the Nov 2021 $66M Series F-II; any 2025–2026 ARR update; the GraphAware acquisition; AuraDB prices from the official page (only third-party copies seen); specific cloud-marketplace listings; whether Infinigraph is GA or preview.
- GraphRAG-Bench per-task figures (65.75% vs 63.08%), seen via a paper-summary site rather than the PDF tables.
- Zep paper's exact DMR and LongMemEval figures (not extracted here).

## Sources (md_citations)
- https://github.com/mem0ai/mem0/blob/main/docs/migration/oss-v2-to-v3.mdx
- https://codepointer.substack.com/p/agent-memory-systems-and-knowledge
- https://arxiv.org/html/2502.14802v1
- https://lacuna.tiptreesystems.com/work/rag-vs-graphrag-a-systematic-evaluation-and-key-insights/wrk_a53852bdcc026c8aac63a6bb3982ce7e
- https://arxiv.org/pdf/2510.10114
- https://arxiv.org/html/2506.06331v2
- https://arxiv.org/pdf/2503.02922
- https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/
- https://ar5iv.labs.arxiv.org/html/2502.11371
- https://arxiv.org/pdf/2502.10996
- https://github.com/microsoft/graphrag/releases/tag/v3.3.0
- https://github.com/microsoft/graphrag/tags
- https://it-blue.com/blog/lazygraphrag-economics
- https://techsy.io/en/blog/graphrag-guide
- https://aiwiki.ai/wiki/graphrag
- https://lup.lub.lu.se/luur/download?func=downloadFile&recordOId=9239602&fileOId=9239606
- https://arxiv.org/pdf/2504.11544
- https://github.com/HKUDS/LightRAG/releases
- https://www.alphaxiv.org/abs/2405.14831
- https://www.alphaxiv.org/abs/2502.14802
- https://cdn.jsdelivr.net/gh/LuYF-Lemon-love/paper-is-all-you-need/papers/00072-HippoRAG2.pdf
- https://arxiv.org/pdf/2610.35412
- https://arxiv.org/pdf/2611.11010
- https://arxiv.org/html/2405.14831v2
- https://arxiv.org/pdf/2501.13956
- https://arxiv.org/pdf/2604.27906
- https://www.semanticscholar.org/paper/Zep:-A-Temporal-Knowledge-Graph-Architecture-for-Rasmussen-Paliychuk/12407be490a4e4633da7f25a93af000be573a288
- https://theaiengineer.substack.com/p/cognee-vs-zep-vs-mem0-vs-letta
- https://github.com/getzep/graphiti/releases
- https://www.cognee.ai/how-cognee-builds-ai-memory
- https://github.com/neo4j/neo4j-graphrag-python/releases/tag/1.23.0
- https://pypi.org/project/neo4j-graphrag/1.9.0/
- https://github.com/gusye1234/nano-graphrag/blob/6382ab6a/readme.md
- https://github.com/circlemind-ai
- https://news.ycombinator.com/item?id <tg-id>
- https://arxiv.org/pdf/2502.14902
- https://arxiv.org/pdf/2602.02053
- https://arxiv.org/pdf/2609.00513
- https://neo4j.com/open-core-and-neo4j/
- https://codewithsql.com/sql-tools/neo4j
- https://glama.ai/mcp/servers/@topoteretes/cognee/blob/384af0fff261c3213b1e60e924d80489b6f35135/.env.template
- https://github.com/mlengse/kuzu
- https://gdb-engines.com/db/kuzu/
- https://arcadedb.com/blog/open-source-knowledge-graph-graphrag-databases-compared/
- https://www.falkordb.com/blog/kuzudb-to-falkordb-migration/
- https://memgraph.com/blog/neo4j-alternative-what-are-my-open-source-db-options
- https://arcadedb.com/blog/neo4j-alternatives-in-2026-a-fair-look-at-the-open-source-options/
- https://www.edgewisely.com/top-7-graph-databases-2026/
- https://age.apache.org/release-notes/
- https://zairalabs.ai/guide/tools/apache-age/
- https://techcommunity.microsoft.com/blog/adforpostgresql/introducing-support-for-graph-data-in-azure-database-for-postgresql-preview/4275628/replies/4368565
- https://hysenlabs.com/projects/apache-age
- https://duckdb.org/community_extensions/extensions/duckpgq
- https://duckdb.org/docs/2.0/guides/sql_features/graph_queries
- https://www.vldb.org/pvldb/vol16/p4034-wolde.pdf
- https://github.com/akitaonrails/ai-memory/blob/main/docs/research-cognee.md
- https://arcadedb.com/blog/from-kuzudb-to-arcadedb-migration-guide/
- https://www.apache.org/foundation/board/minutes/AGE.html
- https://hivebook.wiki/wiki/apache-age-opencypher-graph-queries-inside-postgresql
- https://duckdb.org/2025/10/22/duckdb-graph-queries-duckpgq
- https://www.cidrdb.org/cidr2023/papers/p66-wolde.pdf
- https://gitlab.com/gitlab-com/content-sites/handbook/commit/d8a6afc1
- https://github.com/akitaonrails/ai-memory/blob/main/docs/research-basic-memory.md
- https://github.com/mem0ai/mem0/blob/main/docs/platform/features/graph-memory.mdx
- https://docs.mem0.ai/migration/platform-v2-to-v3
- https://github.com/topoteretes/cognee/blob/main/CLAUDE.md
- https://docs.mem0.ai/open-source/features/graph-memory
- https://arxiv.org/abs/2504.19413
- https://deepwiki.com/mem0ai/mem0/4.1-graph-memory-overview
- https://signals.aktagon.com/articles/2026/02/benchmarking-ai-agent-memory-is-a-filesystem-all-you-need/
- https://www.letta.com/blog/benchmarking-ai-agent-memory/
- https://docs.cognee.ai/how-to-guides/cognee-sdk/deployment
- https://github.com/mempalace/mempalace
- https://artificiallyintimidating.com/p/mempalace-ai-memory-review-benchmarks
- https://gist.github.com/roman-rr/0569fc487cc620f54a70c90ab50d32e3
- https://www.mempalace.net/
- https://basicmemory.com/compare/obsidian
- https://mcp.so/ja/server/basic-memory/basicmachines-co?tab=content
- https://github.com/basicmachines-co/basic-memory
- https://www.getzep.com/blog/lies-damn-lies-statistics-is-mem0-really-sota-in-agent-memory/
- https://github.com/newton20/harness-engineering-kb/blob/master/raw/letta-com-blog-benchmarking-ai-agent-memory.md
- https://arxiv.org/pdf/2611.20144
- https://past.dev/blog/mem0-vs-zep
- https://www.mempalace.tech/
- https://mempalace.github.io/mempalace/reference/benchmarks.html
- https://github.com/honeyvig/mempalace
- https://arxiv.org/pdf/2604.21284
- https://inaitoday.com/graph-and-analytics-leader-neo4j-surpasses-200-million-in-revenue/
- https://zerofilter.medium.com/why-claude-code-is-special-for-not-doing-rag-vector-search-agent-search-tool-calling-versus-41b9a6c0f4d9
- https://neo4j.com/press-releases/neo4j-100m-genai-investment/
- https://sdtimes.com/data/neo4j-introduces-new-graph-architecture-that-allows-operational-and-analytics-workloads-to-be-run-together/
- https://whichdb.com/kuzu
- https://note.com/masajiro999/n/n1011d8639d8d?hl=en
- https://note.com/_kihonushi/n/ncbd8498caeaf?hl=en
- https://arxiv.org/abs/2502.11371
- https://github.com/GraphRAG-Bench/GraphRAG-Benchmark
- https://siliconangle.com/2025/10/02/neo4j-launches-agent-builder-mcp-server-startup-program-backed-100m-investment/
- https://www.alphaxiv.org/abs/2506.05690
- https://arxiv.org/abs/2506.05690
- https://en.wikipedia.org/wiki/Neo4j
- https://techcrunch.com/2021/06/17/neo4j-series-f/
- https://www.odbms.org/2021/06/neo4j-announces-325-million-series-f-investment-the-largest-in-database-history/
- https://www.cbinsights.com/company/neo-technology/financials
- https://arcticstartup.com/neo4j-raises-50m/
- https://techcrunch.com/2024/11/19/database-startup-neo4j-embraces-ai-to-supercharge-growth/
- https://oresundstartups.com/neo4j-raises-e47m-and-prepares-for-us-ipo-as-valuation-tops-e2billion/
- https://www.pymnts.com/news/investment-tracker/ipo/2024/data-science-firm-neo4j-reportedly-prepping-ipo/
- https://github.com/neo4j/neo4j
- https://github.com/VolkerL/neo4j
- https://www.usagepricing.com/blueprint/neo4j
- https://community.neo4j.com/t/neo4j-launches-infinigraph-for-100tb-unified-graph-workloads/75361
- https://neo4j.com/blog/graph-database/infinigraph-scalable-architecture/
- https://www.secureitworld.com/news-post/neo4j-launches-infinigraph-the-most-scalable-graph-database/
- https://neo4j.com/press-releases/neo4j-investiert-100-millionen-us-dollar-in-genai-und-startet-neues-agentic-ai-angebot/
- https://www.yahoo.com/news/finance/news/database-startup-neo4j-embraces-ai-135938902.html
- https://vcnewsdaily.com/neo-technology/venture-capital-funding/jgfdncbxym
- https://businessquarter.co.uk/neo4j-launches-infinigraph-for-real-time-graph-scale/
- https://en.wikipedia.org/wiki/Quantexa
- https://arxiv.org/html/2502.11371v3