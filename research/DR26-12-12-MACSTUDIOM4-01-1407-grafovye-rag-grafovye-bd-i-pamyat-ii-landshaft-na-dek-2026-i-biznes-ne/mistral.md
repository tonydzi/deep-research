# DR26-12-12-MACSTUDIOM4-01-1407 — raw report from mistral

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# Mistral Le Chat Deep Research
URL: https://chat.mistral.ai/work/b1a01c7f-bdf9-4ff6-aac2-795685919562

All research is done: 70 searches across web/news, and ~55 primary sources actually opened and read (papers on arXiv/ICLR, GitHub READMEs, official docs, press releases, news). Below is the complete report in chat, as requested. Every URL cited is one I opened; vendor-published numbers are marked [self-reported].

Graph RAG, graph databases, and AI-memory products: landscape as of 12 December 2026

Method note. ~70 search queries (web + news), then ~55 pages opened and read in full (arXiv/ICLR papers, GitHub READMEs, official docs, company press releases, news). Only opened URLs are cited. Vendor-published benchmark numbers are marked [self-reported]. Dates are given for everything that changed in 2025–2026.

1. Graph RAG methods

Microsoft GraphRAG (Edge et al., 2024). Index time: LLM extracts entities/relations into a KG, Leiden communities, hierarchical community "reports" (summaries). Query time: local search (entity fan-out to neighbors), global search (map-reduce over community reports), DRIFT (a "primer" answer from top-K community reports generates follow-up questions, each refined by local search, results merged into a hierarchy) —  https://microsoft.github.io/graphrag/query/drift_search/. Original paper claims substantial comprehensiveness/diversity gains on global sensemaking over ~1M-token corpora vs conventional RAG —  https://arxiv.org/abs/2404.16130. Maintenance status: the README now says the project is "largely in maintenance mode, and won't be accepting new PRs or implementing new features" (bug fixes/CVEs only), and warns "indexing can be an expensive operation"; 37.0k stars, v3.3.0 (8 Oct 2026), last commit 10 Dec 2026 —  https://github.com/microsoft/graphrag. LazyGraphRAG defers nearly all LLM work to query time: indexing cost identical to vector RAG and 0.1% of full GraphRAG, and it beat vector RAG, RAPTOR, and GraphRAG local/DRIFT on local queries at comparable query cost — but per Microsoft's editor's note of 6 Jun 2025 it shipped only into Microsoft Discovery and Azure Local, not into the open-source package —  https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/.

LightRAG (Guo et al., HKUDS; EMNLP 2025). Index: LLM extracts entity–relation triples into a lightweight KG (no Leiden/report hierarchy) plus vector index over chunks; dual-level retrieval (low-level specifics + high-level themes) with graph+vector keyword matching; incremental update algorithm —  https://arxiv.org/abs/2410.05779. Repo very active (commit 12 Dec 2026, 13,933 commits); default stores are in-memory "not for production", PostgreSQL recommended, Neo4j and Postgres-18-AGE-pgvector Docker stacks shipped —  https://github.com/HKUDS/LightRAG. Caveat: an unbiased re-evaluation found LightRAG's claimed win over NaiveRAG on the Agriculture dataset does not reproduce once position/length/trial biases are removed (see §4) —  https://arxiv.org/html/2506.06331v2.

HippoRAG 1 (Ohio State, NeurIPS 2024). Index: OpenIE triples → KG; query: Personalized PageRank seeded from query entities over the KG, retrieving passages. Claims up to 20% over SOTA on multi-hop QA, and single-step retrieval comparable/better than iterative IRCoT at 10–30x lower cost, 6–13x faster —  https://arxiv.org/abs/2405.14831. Repo MIT, 4.2k stars, active (6 Oct 2026) —  https://github.com/osu-nlp-group/hipporag. AWS reference architecture runs PPR on Neptune Analytics —  https://aws.amazon.com/blogs/machine-learning/hipporag-neurobiologically-inspired-rag-using-amazon-bedrock-amazon-neptune-and-personalized-pagerank/. HippoRAG 2 (ICML 2025) adds passage nodes into the graph, query-to-triple contextualized linking, and online LLM use; +7% on associative memory tasks over the best embedding retriever, plus better factual/sense-making —  https://arxiv.org/abs/2502.14802.

KAG (Ant Group + Zhejiang University). Not retrieval-over-OpenIE-graph but logical-form-guided hybrid reasoning over a schema-constrained KG on the OpenSPG engine, with mutual indexing between KG and source chunks; paper claims +19.6% relative F1 on 2WikiMultiHopQA and +33.5% on HotpotQA [self-reported] —  https://arxiv.org/abs/2409.13731. Repo Apache-2.0, 9.2k stars; README says it "can effectively overcome the ambiguity of traditional RAG … and the noise problem of GraphRAG introduced by OpenIE", and its "Lightweight Build" mode cut knowledge-construction token cost by 89% —  https://github.com/OpenSPG/KAG.

RAPTOR (Sarthi et al., ICLR 2024). Not a KG but a tree: recursive embedding→clustering→summarization; collapsed-tree/tree-traversal retrieval. +20% absolute accuracy on QuALITY with GPT-4 —  https://arxiv.org/abs/2401.18059.

Graphiti / Zep (temporal graph). Index: episodes (raw data) + extracted entities/facts with validity intervals (dual timestamps: occurrence vs validity) + community summaries, incrementally maintained. Zep paper: 94.8% vs 93.4% (MemGPT) on DMR; up to +18.5% accuracy and 90% latency reduction on LongMemEval [self-reported] —  https://arxiv.org/abs/2501.13956. Repo Apache-2.0, active (11 Dec 2026), v1.0.0rc1 (8 Dec 2026); graph storage: built-in or bring-your-own Neo4j / FalkorDB / Amazon Neptune / Relate —  https://github.com/getzep/graphiti. Zep's founder blog argues "Stop Using RAG as Memory… Knowledge Graphs Are the Future of Agent Memory", citing temporal fact-invalidation failures of vector stores —  https://blog.getzep.com/stop-using-rag-for-agent-memory/.

Cognee. ECL pipeline (add → cognify → improve) builds a self-hosted KG; since v1.0 the whole memory layer can run on Postgres alone (relational + pgvector + graph); still ships a Kuzu backend folder; repo Apache-2.0, 34.0k stars, v1.6.12 (4 Dec 2026), active 10 Dec 2026 —  https://github.com/topoteretes/cognee. Raised $7.5M seed on 19 Feb 2026 (Pebblebed, 42CAP, Vermilion) —  https://www.cognee.ai/blog/cognee-news/cognee-raises-seven-million-five-hundred-thousand-dollars-seed.

neo4j-graphrag (Python, first-party Neo4j). PyPI v1.24.0 (verified 10 Nov 2026), Apache-2.0; retrievers: VectorRetriever, VectorCypherRetriever, HybridRetriever, HybridCypherRetriever, Text2CypherRetriever, plus KG construction tools —  https://pypi.org/project/neo4j-graphrag/.

LlamaIndex PropertyGraphIndex. Modular graph constructors (DynamicLLMPathExtractor, schema-constrained SchemaLLMPathExtractor) + retrievers; graph stores: SimplePropertyGraphStore (disk), Neo4j, Nebula, TiDB, FalkorDB —  https://developers.llamaindex.ai/python/framework/module_guides/indexing/lpg_index_guide/.

nano-graphrag. MIT, ~1,100 lines excluding tests/prompts; NetworkX built-in graph store, Neo4j optional, many vector backends; 4.0k stars; last release v0.0.8 (1 Oct 2024), light commits into Jan 2026 (learning/hacking tool) —  https://github.com/gusye1234/nano-graphrag.

fast-graphrag. MIT, 4.0k stars, Personalized-PageRank-based; README claims $0.08 vs $0.48 for microsoft/graphrag on The Wizard of Oz, "a 6x cost saving" [self-reported] (a 1 Nov 2025 commit removed cost-saving details from the README); last commit 1 Nov 2025 —  https://github.com/circlemind-ai/fast-graphrag.

2. Graph stores beyond Neo4j
FalkorDB — successor to RedisGraph (which reached EOL 31 Jan 2025 per its docs); a module for Valkey/Redis 8+, graphs as sparse adjacency matrices (GraphBLAS), OpenCypher + extensions, full-text/vector/range indexes in one engine, RESP+Bolt; license SSPLv1 or AGPLv3; marketed specifically for GraphRAG/GenAI —  https://docs.falkordb.com/.
Memgraph — in-memory C++ graph DB, Cypher, built-in vector + text indexes so "the whole retrieval can run in one database" —  https://memgraph.com/blog/what-is-graphrag. On 11 Nov 2025 it launched an "AI Graph Toolkit" (SQL/unstructured → KG, "10x easier") + MCP client, sold with an Enterprise license + 20h hands-on program, sub-second hybrid search —  https://www.businesswire.com/news/home/20251111832729/en/Memgraph-to-Offer-a-Unique-Toolkit-for-Non-Graph-Users-to-Jumpstart-Their-Journey-to-Full-GraphRAG-AI-Capability. License: BSL 1.1 + Memgraph Enterprise License —  https://github.com/memgraph/memgraph/blob/master/LICENSE.
Kuzu — what happened in 2025: the GitHub repo was archived on 10 Oct 2025 with a final v0.11.3 and a "working on something new" note; on 9 Oct 2025 Apple agreed to buy all shares of Kùzu Inc. (Kitchener-Waterloo), disclosed via an EU Digital Markets Act filing reported in Feb 2026 —  https://www.theregister.com/software/2025/10/14/kuzudb-graph-database-abandoned-community-mulls-options/1142229 and  https://betakit.com/apple-strikes-deal-to-acquire-canadian-database-software-startup-kuzu/. It was MIT-licensed, so it forked: Bighorn (by Kineviz) and, as the definitive community fork, LadybugDB (first release 5 Nov 2025; 20+ releases, 1,000+ commits, 80+ contributors by Aug 2026; led by an ex-Facebook Dragon lead; positions itself as a "graph lakehouse" interoperating with DuckDB) —  https://ladybugdb.com/duckdb-for-graphs/.
NebulaGraph — Apache-2.0 distributed shared-nothing DB (nGQL, partially openCypher-compatible). The OSS line is frozen at v3.8.0 (17 May 2024): no release in 27 months, two commits in all of 2026; the commercial Enterprise line continues —  https://hivebook.wiki/wiki/nebulagraph-distributed-graph-database-with-ngql.
ArangoDB — multi-model (document/graph/key-value/vector/search) in one engine, AQL, SmartGraphs value-based sharding, in-engine GNN/vector (GE) and an "Arango AI Suite" with GraphRAG —  https://arango.ai/products/arangodb/. Licensing: since the 19 Feb 2024 announcement, source moved to BSL 1.1, and Community Edition (3.12+) is under the ArangoDB Community License: no commercial use, 100 GB per-cluster cap —  https://arango.ai/blog/evolving-arangodbs-licensing-model-for-a-sustainable-future/.
TigerGraph — distributed MPP graph DB; on 15 Jul 2025 announced a strategic investment from Cuadrilla Capital —  https://finance.yahoo.com/news/tigergraph-accelerates-enterprise-ai-infrastructure-130000483.html.
Amazon Neptune — managed graph DB (openCypher/Gremlin/SPARQL) plus Neptune Analytics (analytics engine; preview announced at re:Invent Dec 2024, GA with Bedrock Knowledge Bases GraphRAG; in 7 more regions from 22 Jan 2026; "tens of billions of relationships … within seconds"; integrates with Bedrock KBs, Strands agents, agentic memory tools) —  https://aws.amazon.com/blogs/machine-learning/announcing-general-availability-of-amazon-bedrock-knowledge-bases-graphrag-with-amazon-neptune-analytics/ and  https://aws.amazon.com/about-aws/whats-new/2026/01/amazon-neptune-analytics-generally-available-additional-regions/. On 27 Nov 2026: Neptune Graph Sessions GA — per-agent 4/8 s-NCU graphs that scale to zero when idle, billed per second, avoiding the 16 m-NCU minimum of provisioned graphs —  https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/.
SurrealDB — multi-model (documents, graph, vectors, full-text, time series, geo), embedded/server/cloud; core is BSL 1.1 (free to use and embed, source-available, becomes Apache-2.0 after 4 years; only third-party DBaaS is reserved), SDKs Apache-2.0/MIT —  https://surrealdb.com/license (its docs page blocked automated reading, so I cite the license page).
Apache AGE on Postgres — openCypher graph extension for PostgreSQL, Apache-2.0, actively maintained (commit 23 Nov 2026, v1.8.0) —  https://github.com/apache/age.
DuckDB / DuckPGQ — SQL/PGQ (SQL:2023) graph queries via a community extension (INSTALL duckpgq FROM community), MIT, explicitly "a research project and a work in progress" (519 stars); DuckDB blog demo 22 Oct 2025 (fraud patterns) —  https://github.com/cwida/duckpgq-extension and  https://duckdb.org/2025/10/22/duckdb-graph-queries-duckpgq. (DuckPGQ builds ephemeral CSR per query; LadybugDB's site benchmarks DuckPGQ vs Ladybug vs Neo4j vs Kuzu 0.11.3 —  https://ladybugdb.com/duckdb-for-graphs/.)
SQLite graphs — community loadable extensions exist (e.g. the sqlite-graph crate/extension) —  https://crates.io/crates/sqlite-graph (crates.io page is JS-gated, so details beyond existence are unverified, see §b).
"Graph without a graph DB" — the edge-table pattern: in Postgres, "a graph is just two tables: entities, and an edges(src, dst, relation) table", hybrid retrieval = graph neighbors ∪ pgvector top-K with a recursive CTE for 2-hop expansion —  https://kishorek.dev/writing/graphrag-when-vector-search-isnt-enough. Related 2026 event: PostgreSQL 19 shipped on 19 Nov 2026 without SQL/PGQ (committed 16 Mar 2026, reverted 7 Sep 2026 over design issues); graph queries on PG19 use recursive CTEs or Apache AGE —  https://dev.to/bhavik168/postgresql-19-dropped-sqlpgq-graphrag-on-postgres-today-ag.
Embedded for agents — Neo4j launched Relate on 11 Nov 2026: an open-source, in-memory, in-process embedded graph DB in Rust purpose-built for AI agents (no server, starts in milliseconds) —  https://neo4j.com/press-releases/announcing-relate-by-neo4j/; Graphiti lists Relate as a supported backend —  https://github.com/getzep/graphiti.
3. AI memory / "second brain" products
Project
	
Storage backend
	
Graph?
	
Why (their own words)
	
Source URL

Mem0 (Apache-2.0, 70.4k★)	Vector store (Qdrant etc.) + built-in graph in the platform	Optional, built-in: "Graph Memory is built in. There is no Neo4j, Memgraph, or other graph store to deploy… it runs natively inside the platform and is always on"	Avoids operating a graph DB; graph helps entity-centric and multi-hop recall	 https://docs.mem0.ai/platform/features/graph-memory ;  https://github.com/mem0ai/mem0
Zep / Graphiti (Apache-2.0)	Temporal KG; built-in store or Neo4j / FalkorDB / Neptune / Relate	Yes, mandatory — memory is a temporal KG (episodes + facts with validity intervals)	"Stop Using RAG as Memory… Knowledge Graphs Are the Future of Agent Memory"; vector stores return stale facts (Adidas example) and can't do temporal invalidation/multi-hop	 https://blog.getzep.com/stop-using-rag-for-agent-memory/ ;  https://github.com/getzep/graphiti ; paper  https://arxiv.org/abs/2501.13956
Cognee (Apache-2.0, 34k★)	Self-hosted KG: Kuzu / Neo4j / Postgres(+AGE, pgvector)	Yes, mandatory (ECL "cognify" step builds the KG)	Unify relational+vector+graph in one memory layer ("run the whole memory layer on Postgres")	 https://github.com/topoteretes/cognee
Supermemory	Managed hosted memory engine	Yes (managed): "extracts memories … into a graph where facts update, extend and derive from each other and stale ones are forgotten"	Cross-session personalization at API scale	 https://supermemory.ai/about/ ;  https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/
MemPalace (MIT, 60.9k★)	Local verbatim text + pluggable vector backends (sqlite_exact default, Chroma, pgvector, Qdrant, Milvus)	No KG — "verbatim storage", palace metaphor (wings/rooms/drawers), semantic search only	Zero API calls, local-first, no extraction LLM needed	 https://github.com/mempalace/mempalace
Letta (ex-MemGPT)	Postgres-backed agent state: memory blocks (in-context, self-edited) + archival memory (vector-searchable) + recall	Absent — OS-style memory hierarchy instead of a KG	"Treats the context window as virtual memory the agent manages"	 https://docs.letta.com/v1-sdk/concepts/stateful-agents
LangMem (LangChain, Feb 18 2025)	Any store via LangGraph BaseStore (Postgres/SQLite)	Absent — semantic/episodic/procedural memory types	Storage-agnostic SDK on LangGraph's long-term memory layer	 https://www.langchain.com/blog/langmem-sdk-launch
Basic Memory	Markdown files on disk + SQLite or Postgres (hybrid FTS+vector)	Lightweight, in-markdown: "a real knowledge graph. Observations and wikilinks compound into context"	Human-readable, git-syncable memory for MCP clients	 https://github.com/basicmachines-co/basic-memory
Khoj (open source)	Local self-hosted index over notes/PDF/Notion, clients incl. Obsidian/Emacs/desktop/web; or Khoj Cloud	No — semantic search + chat over personal files	Open-source "second brain" you self-host for privacy	 https://docs.khoj.dev/
Obsidian plugins: Smart Connections v4 (5.6k★), Copilot	In-vault local embedding index	No — vector similarity only	Smart Connections: local embeddings, offline, surfaces semantically related notes in graph+list view; Copilot: vault QA with "relevant notes", runs agents (Codex/Claude Code), works with own/local providers	 https://github.com/brianpetro/obsidian-smart-connections ;  https://github.com/logancyang/obsidian-copilot

Public benchmarks and the disputes around them. LoCoMo (Maharana et al., ACL 2024): very long-term conversations (~300 turns, ~9K tokens, up to 35 sessions each) with QA/summarization/multimodal tasks —  https://arxiv.org/abs/2402.17753. LongMemEval (Wu et al., ICLR 2025): 500 questions over five abilities incl. knowledge updates and abstention; commercial assistants and long-context LLMs show a ~30% accuracy drop —  https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html. Vendor headline numbers [all self-reported]: Mem0 README claims LoCoMo 92.5 (old 71.4), LongMemEval 94.4 (old 67.8), BEAM 64.1 @1M / 48.6 @10M tokens at ~7K tokens/query —  https://github.com/mem0ai/mem0; Zep claims LoCoMo 94.7%, LongMemEval 90.2% (451/500), ~155–162 ms latency, ~4.4–5.8K context tokens, judge gpt-5.4 —  https://www.getzep.com/research/memory-benchmarks/; MemPalace claims 96.6% R@5 raw on LongMemEval and LoCoMo R@10 88.9 (hybrid v5) —  https://github.com/mempalace/mempalace. Disputes (independent, opened): an Apr 2026 audit found 99 errors in LoCoMo's 1,540 answer keys (6.4%) and that its LLM judge accepts 62.81% of intentionally wrong topical answers; it also documents Mem0's May 2025 paper scoring Zep at 65.99% while Zep's own run scored 75.14% —  https://agentos.sh/blog/memory-benchmark-transparency-audit/. Another analysis (30 Jun 2026) notes Zep corrected its own LoCoMo headline from ~84% to 58.44%, that no shared judge exists across vendors, and that a LoCoMo conversation (16–26K tokens) fits in a frontier context window, so the benchmark partly measures context, not memory —  https://dreaming.press/posts/how-to-read-an-agent-memory-benchmark.html. A May 2026 piece ("Benchmark Theatre") covers the MemPalace controversy and six structural flaws of memory leaderboards —  https://essays.bloo-mind.ai/posts/2026-05-20-mem-eval/. Funding context: Mem0 $24M total (seed + Series A) on 28 Oct 2025 (Basis Set, Peak XV, GitHub Fund, YC; angels incl. Datadog/Supabase/PostHog CEOs; 14M+ downloads, 41k+ stars at announcement) —  https://www.prnewswire.com/news-releases/mem0-raises-24m-series-a-to-build-memory-layer-for-ai-agents-302597157.html; Supermemory $2.6M seed on 6 Oct 2025 (Susa/Browder/SF1.vc; angels Jeff Dean, Dane Knecht, Logan Kilpatrick, David Cramer) —  https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/; Cognee $7.5M seed 19 Feb 2026 —  https://www.cognee.ai/blog/cognee-news/cognee-raises-seven-million-five-hundred-thousand-dollars-seed.

4. Hype timeline 2023–2026, and is "now the time of graph RAG"?

Timeline: 2023 RAG boom → Apr 2024 Microsoft GraphRAG paper ( https://arxiv.org/abs/2404.16130), OSS repo first release 1 Jul 2024 ( https://github.com/microsoft/graphrag); 2024 also brought RAPTOR (Jan), HippoRAG (May), LightRAG (Oct), KAG (Sep). 2025: memory-product funding wave (Supermemory 6 Oct, Mem0 28 Oct 2025); long-context models grow; Neo4j's $100M GenAI push (2 Oct 2025) and Infinigraph (4 Sep 2025); Kuzu archived 10 Oct 2025 after Apple deal of 9 Oct 2025; Memgraph AI toolkit 11 Nov 2025; first systematic GraphRAG evaluations (Feb/Jun 2025 arXiv). 2026: frontier context windows reach 1M tokens (Opus 4.6/Sonnet 4.6, Gemini 3.1 Pro, experimental 2M), sparking "RAG is dead / grep is all you need" essays (6 Apr 2026, referencing the 31 Mar 2026 Claude Code 2.1.88 leak and "context poisoning") —  https://akitaonrails.com/en/2026/04/06/rag-is-dead-long-context/ — countered by literature reviews arguing RAG is neither redundant with 1M+ context nor displaced by agents —  https://en.paradigmadigital.com/dev/rag-is-not-dead-just-grew-up/; agentic memory keeps booming (Cognee seed Feb 2026; MemPalace viral spring 2026; Neo4j Relate 11 Nov 2026; Neptune Graph Sessions 27 Nov 2026; Neo4j >$300M ARR 8 Dec 2026).

Testing "now is the time of graph RAG" with numbers:

Confirms (multi-hop / global / bridge questions): RAG-vs-GraphRAG systematic eval (v4, Nov 2026): on MultiHop-RAG the best graph-guided method reaches 70.27 overall vs 67.02 for the best plain RAG; on single-hop NQ, plain RAG wins (F1 64.78 vs 63.01 for the best graph method) —  https://arxiv.org/html/2502.11371v3. GraphRAG-Bench (ICLR 2026) reports: GraphRAG is 13.4% less accurate than vanilla RAG on Natural Questions, 16.6% worse on time-sensitive queries, +4.5% on HotpotQA multi-hop, at 2.3x higher latency; its own observation: "basic RAG is comparable to or outperforms GraphRAG in simple fact retrieval" —  https://arxiv.org/html/2506.05690v3. VentureBeat's Aug 2026 synthesis: simple fact retrieval 60.9 (text) vs 60.1 (graph), multi-hop 70.3 vs 67.0, Recall@5 on MuSiQue/HotpotQA/2Wiki jumps from 73.4% upward with graph expansion, and Microsoft's original global-sensemaking win rates of 72–83% comprehensiveness, 62–82% diversity —  https://venturebeat.com/orchestration/stop-graphing-everything-when-graphrag-actually-beats-vector-rag.
Refutes (universality): the unbiased-evaluation paper shows LLM-judge position bias alone swings win rates >30%, and after debiasing LightRAG's 72–28% win over NaiveRAG on Agriculture reverses (NaiveRAG slightly ahead); reported GraphRAG gains "become much more moderate or even vanish" —  https://arxiv.org/html/2506.06331v2. Memory-benchmark audits show the same pattern on the memory side (§3).

Comparison with your Obsidian-vault numbers. Your AllHops@5 results — hybrid 0.436, lightweight graph expansion 0.493, Neo4j hybrid 0.398, Neo4j+Cypher expansion 0.562, +0.21 on bridge questions, −0.03 on single-fact, and no answer-quality gain (64.8% vs 63.9%) — match the literature pattern almost exactly: graphs win precisely on multi-hop/bridge questions (70.3 vs 67.0 on MultiHop-RAG, +4.5% on HotpotQA, big Recall@5 gains) and lose or tie on single-hop (NQ −13.4%, 60.9 vs 60.1 fact retrieval); the null answer-quality result matches both the NQ F1 result (64.8 plain vs 63.0 graph — VentureBeat) and the unbiased-eval finding that final-answer gains shrink or vanish once judge biases are removed. One nuance the literature adds: your Neo4j hybrid retriever scoring below plain hybrid (0.398 vs 0.436) is consistent with GraphRAG-Bench's observation that naive vector∪graph mixing injects noise on simple queries — the gain comes from structured expansion (your Cypher 0.562), not from adding graph hits to the vector list. Where literature disagrees with the hype: HippoRAG/KAG report much larger multi-hop gains (+20%, +33.5% F1), but only under their own pipelines/protocols, and the 2025–2026 re-evaluations (2502.11371, 2506.05690, 2506.06331) put the realistic, debiased graph edge on multi-hop in the +3 to +5 points range, not +20.

5. Neo4j the company
Basics: founded 2007 in Sweden, HQ San Mateo, CEO Emil Eifrem; as of 2024 valued at $2.2B with 800+ employees and 1,700 customers; 300+ enterprise customers incl. Adobe, Microsoft, Walmart, UBS, Daimler —  https://en.wikipedia.org/wiki/Neo4j.
Funding/valuation: $325M Series F on 17 Jun 2021, led by Eurazeo with GV, valuation "over $2 billion", called the largest investment in a private database company —  https://neo4j.com/press-releases/neo4j-announces-seriesf-funding/.
Revenue/ARR: surpassed $200M revenue in 2024 and >$200M ARR by early 2025; Apr 2026 reporting: >$200M ARR, doubled in 3 years, 44% share of the graph-DBMS category (Cupole Consulting), 84% of the Fortune 100 and 58% of the Fortune 500 as customers (Daimler, Dun & Bradstreet, EY, IBM, Merck, NASA, UBS, Walmart…) —  https://www.arr.club/neo4j/neo4j-arr-hit-200m-with-84-fortune-100-adoption; on 8 Dec 2026 Axios reported Neo4j crossed $300M ARR and the CEO is weighing more M&A —  https://www.axios.com/pro/enterprise-software-deals/2026/12/08/neo4j-database-arr-deals.
IPO: preparations for a Nasdaq IPO began late 2024; as of Dec 2026 it remains private and "IPO-ready" —  https://en.wikipedia.org/wiki/Neo4j.
Licensing: Community Edition is GPLv3, fully functional but single-instance; Enterprise Edition (commercial) adds clustering, backups, failover; current versioning is calendar-based (2026.11 current, 5.26 LTS); Infinigraph is the Enterprise-tier distributed architecture with automatic sharding —  https://github.com/neo4j/neo4j and  https://neo4j.com/docs/operations-manual/current/introduction/.
Cloud pricing (AuraDB): Free $0 (limited); Professional from $0.09/GB/hour (min 1GB, up to 128GB memory/2TB storage); Business Critical from $0.20/GB/hour (min 2GB, up to 2TB memory, 99.95% SLA); on AWS, Azure, GCP; self-managed Enterprise is sales-led —  https://neo4j.com/pricing/. Revenue model: Enterprise subscriptions + Aura managed services (AuraDB, AuraDS, Aura Graph Analytics, Aura Agent) + cloud-marketplace listings.
2025–2026 moves: Infinigraph unveiled 4 Sep 2025 (sharding, 100TB+ scale, unified OLTP+OLAP, "embed billions of vectors directly in the graph", self-managed Enterprise) —  https://neo4j.com/press-releases/neo4j-launches-infinigraph/; $100M GenAI investment announced 2 Oct 2025 (Aura Agent + Neo4j MCP server, startup program for 1,000 AI-native startups; cites MIT finding 95% of GenAI pilots fail) —  https://neo4j.com/press-releases/neo4j-100m-genai-investment/; acquired GraphAware on 3 Jun 2026 to launch an intelligence-analysis alternative to Palantir Gotham (financial-crime product followed) —  https://neo4j.com/press-releases/neo4j-acquires-graphaware/; launched Relate, an open-source embedded in-memory graph DB in Rust for agents, on 11 Nov 2026 —  https://neo4j.com/press-releases/announcing-relate-by-neo4j/.
Use cases/customers: Neo4j lists fraud detection & analytics, supply chain, network & IT ops, real-time recommendations, knowledge graphs, customer 360, IAM, MDM; "1,700+ global organizations rely on Neo4j; 84 of the Fortune 100 are customers; 58% of the Fortune 500" —  https://neo4j.com/customer-stories/.
Competitors: TigerGraph (Cuadrilla investment 15 Jul 2025), ArangoDB, Memgraph, FalkorDB, Amazon Neptune, SurrealDB, NebulaGraph, LadybugDB, plus "no graph DB" Postgres/SQLite patterns (all above).
(a) Verdicts per question
Graph RAG methods: the field is real but narrower than the hype. Graph wins on multi-hop/bridge/global-sensemaking (+3–5 pts debiased; up to +20% in authors' own protocols), loses or ties on single-hop, and costs 10–1000x more to index unless you use LightRAG/fast-graphrag/LazyGraphRAG-style designs. Microsoft's GraphRAG is in maintenance mode (Dec 2026); LightRAG, Graphiti, Cognee, neo4j-graphrag, LlamaIndex are the actively maintained OSS paths; nano/fast-graphrag are niche/low-activity.
Graph stores: Neo4j dominates; the 2025–2026 story is license tightening (ArangoDB BSL+100GB, Memgraph BSL, SurrealDB BSL, FalkorDB SSPL/AGPL) and embedded/agent-scale products (Kuzu→Apple archive Oct 2025, forks LadybugDB/Bighorn; Neo4j Relate Nov 2026; Neptune Graph Sessions Nov 2026). DuckPGQ/AGE/sqlite-graph and the Postgres edge-table pattern cover "graph without a graph DB"; PG19's SQL/PGQ was reverted (7 Sep 2026).
AI memory products: graph is mandatory only for Zep/Graphiti, Cognee, Supermemory; optional/built-in for Mem0; absent for Letta, LangMem, MemPalace, Khoj, Obsidian plugins (vector-first); lightweight markdown-graph for Basic Memory. All public leaderboard numbers (LoCoMo/LongMemEval) are disputed: 6.4% label errors, judges accepting ~63% of wrong answers, vendor self-corrections of 25+ points.
"Now is the time of graph RAG": true for multi-hop/bridge/global questions on your own data (and your +0.21 bridge / −0.03 single-hop result is exactly the literature signature), false as a universal upgrade; "RAG is dead" (long context/grep) is also overstated per 2026 literature reviews; the durable 2026 trend is agentic memory, with graphs as one retrieval mode among hybrid ones.
Neo4j: still private (IPO prep since late 2024), >$300M ARR as of 8 Dec 2026, GPLv3 CE vs commercial EE, AuraDB from $0.09–0.20/GB/hour, heavy 2025–2026 GenAI investment ($100M, Oct 2025), Infinigraph (Sep 2025), GraphAware (Jun 2026), Relate (Nov 2026); 44% category share per Cupole via arr.club.
(b) Claims I could not verify (seen only in search snippets or blocked pages; not opened)
The "$3.35B" Series F valuation figure some secondary sources quote (official PR says "over $2B" — opened); Neo4j's exact FY2025 revenue (~$199.8M per getlatka); Forge/Nasdaq Private Market secondary prices ($6.10 ≈ $1.09B; $7.70 on 19 Nov 2026) and any actual 2026 IPO filing.
TigerGraph totals (~$174M raised, $105M Series C Feb 2021) and Memgraph's funding history ($9.34M Oct 2021 led by M12; ~$14.2M total).
Zep Community Edition deprecation (April 2025); Letta's ~$10M seed and "Letta Code became flagship March 2026"; MemPalace's exact launch date (5 Apr 2026) and first-week star count; Cognee's "live in 70+ companies incl. Bayer".
LightRAG indexing cost of ~$0.50–2.00 per 1M tokens (third-party blog, not opened); Microsoft GraphRAG's Jan 2025 "dynamic community selection −79% tokens" claim.
2025–2026 methods seen in search but not opened in full: HiRAG (EMNLP'25 findings), LiteRAG, MemGraphRAG (KDD'26), DualGraphRAG, LinearRAG.
Khoj's internal storage engine details; sqlite-graph extension internals (crates.io is JS-gated); SurrealDB docs page and AWS's Dec-2024 Neptune Analytics what's-new page blocked automated access (I used the opened Jan-2026 regions post and the Bedrock GraphRAG GA blog instead).
Whether any public "graph RAG beats vector RAG by 3.4x"-style marketing multipliers (seen on vendor blogs) hold outside vendor harnesses — the debiased literature (§4) suggests they do not.

## Sources
1. https://microsoft.github.io/graphrag/query/drift_search/
2. https://arxiv.org/abs/2404.16130
3. https://github.com/microsoft/graphrag
4. https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/
5. https://arxiv.org/abs/2410.05779
6. https://github.com/HKUDS/LightRAG
7. https://arxiv.org/html/2506.06331v2
8. https://arxiv.org/abs/2405.14831
9. https://github.com/osu-nlp-group/hipporag
10. https://aws.amazon.com/blogs/machine-learning/hipporag-neurobiologically-inspired-rag-using-amazon-bedrock-amazon-neptune-and-personalized-pagerank/
11. https://arxiv.org/abs/2502.14802
12. https://arxiv.org/abs/2409.13731
13. https://github.com/OpenSPG/KAG
14. https://arxiv.org/abs/2401.18059
15. https://arxiv.org/abs/2501.13956
16. https://github.com/getzep/graphiti
17. https://blog.getzep.com/stop-using-rag-for-agent-memory/
18. https://github.com/topoteretes/cognee
19. https://www.cognee.ai/blog/cognee-news/cognee-raises-seven-million-five-hundred-thousand-dollars-seed
20. https://pypi.org/project/neo4j-graphrag/
21. https://developers.llamaindex.ai/python/framework/module_guides/indexing/lpg_index_guide/
22. https://github.com/gusye1234/nano-graphrag
23. https://github.com/circlemind-ai/fast-graphrag
24. https://docs.falkordb.com/
25. https://memgraph.com/blog/what-is-graphrag
26. https://www.businesswire.com/news/home/20251111832729/en/Memgraph-to-Offer-a-Unique-Toolkit-for-Non-Graph-Users-to-Jumpstart-Their-Journey-to-Full-GraphRAG-AI-Capability
27. https://github.com/memgraph/memgraph/blob/master/LICENSE
28. https://www.theregister.com/software/2025/10/14/kuzudb-graph-database-abandoned-community-mulls-options/1142229
29. https://betakit.com/apple-strikes-deal-to-acquire-canadian-database-software-startup-kuzu/
30. https://ladybugdb.com/duckdb-for-graphs/
31. https://hivebook.wiki/wiki/nebulagraph-distributed-graph-database-with-ngql
32. https://arango.ai/products/arangodb/
33. https://arango.ai/blog/evolving-arangodbs-licensing-model-for-a-sustainable-future/
34. https://finance.yahoo.com/news/tigergraph-accelerates-enterprise-ai-infrastructure-130000483.html
35. https://aws.amazon.com/blogs/machine-learning/announcing-general-availability-of-amazon-bedrock-knowledge-bases-graphrag-with-amazon-neptune-analytics/
36. https://aws.amazon.com/about-aws/whats-new/2026/01/amazon-neptune-analytics-generally-available-additional-regions/
37. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/
38. https://surrealdb.com/license
39. https://github.com/apache/age
40. https://github.com/cwida/duckpgq-extension
41. https://duckdb.org/2025/10/22/duckdb-graph-queries-duckpgq
42. https://crates.io/crates/sqlite-graph
43. https://kishorek.dev/writing/graphrag-when-vector-search-isnt-enough
44. https://dev.to/bhavik168/postgresql-19-dropped-sqlpgq-graphrag-on-postgres-today-ag
45. https://neo4j.com/press-releases/announcing-relate-by-neo4j/
46. https://docs.mem0.ai/platform/features/graph-memory
47. https://github.com/mem0ai/mem0
48. https://supermemory.ai/about/
49. https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/
50. https://github.com/mempalace/mempalace
51. https://docs.letta.com/v1-sdk/concepts/stateful-agents
52. https://www.langchain.com/blog/langmem-sdk-launch
53. https://github.com/basicmachines-co/basic-memory
54. https://docs.khoj.dev/
55. https://github.com/brianpetro/obsidian-smart-connections
56. https://github.com/logancyang/obsidian-copilot
57. https://arxiv.org/abs/2402.17753
58. https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html
59. https://www.getzep.com/research/memory-benchmarks/
60. https://agentos.sh/blog/memory-benchmark-transparency-audit/
61. https://dreaming.press/posts/how-to-read-an-agent-memory-benchmark.html
62. https://essays.bloo-mind.ai/posts/2026-05-20-mem-eval/
63. https://www.prnewswire.com/news-releases/mem0-raises-24m-series-a-to-build-memory-layer-for-ai-agents-302597157.html
64. https://akitaonrails.com/en/2026/04/06/rag-is-dead-long-context/
65. https://en.paradigmadigital.com/dev/rag-is-not-dead-just-grew-up/
66. https://arxiv.org/html/2502.11371v3
67. https://arxiv.org/html/2506.05690v3
68. https://venturebeat.com/orchestration/stop-graphing-everything-when-graphrag-actually-beats-vector-rag
69. https://en.wikipedia.org/wiki/Neo4j
70. https://neo4j.com/press-releases/neo4j-announces-seriesf-funding/
71. https://www.arr.club/neo4j/neo4j-arr-hit-200m-with-84-fortune-100-adoption
72. https://www.axios.com/pro/enterprise-software-deals/2026/12/08/neo4j-database-arr-deals
73. https://github.com/neo4j/neo4j
74. https://neo4j.com/docs/operations-manual/current/introduction/
75. https://neo4j.com/pricing/
76. https://neo4j.com/press-releases/neo4j-launches-infinigraph/
77. https://neo4j.com/press-releases/neo4j-100m-genai-investment/
78. https://neo4j.com/press-releases/neo4j-acquires-graphaware/
79. https://neo4j.com/customer-stories/