# DR26-12-12-MACSTUDIOM4-01-1407 — raw report from grok

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# Graph RAG, Graph Databases, and AI-Memory Products — Deep Research Report (December 2026)

**Research questions:** Landscape of Graph RAG methods, alternative graph stores, AI-memory products, hype timeline, and Neo4j status as of December 2026, with comparison to private Obsidian-vault benchmarks.  
**Scope / Date:** English-language primary sources (arXiv, official blogs/docs/GitHub, company releases) through mid-December 2026. Depth: deep (30+ searches + full-page extracts on key papers).  
**Overall confidence:** Medium-High on method descriptions and systematic benchmarks; Medium on vendor self-reported metrics and commercial numbers.

## Executive Summary

- GraphRAG (especially Microsoft’s original and Lazy variants) and related methods (LightRAG, HippoRAG 2, KAG) improve multi-hop / global / sense-making questions relative to pure vector RAG, with reported gains of several points in F1 or 70%+ win rates on comprehensiveness, but often underperform or match on pure single-hop factual retrieval. Indexing cost remains the dominant practical constraint for full LLM-based pipelines. (High confidence)  
- Systematic evaluations (e.g., Han et al. 2025/2026) confirm complementary strengths: plain RAG better on single-hop detail, GraphRAG better on multi-hop/reasoning. Hybrid routing or evidence fusion is recommended. This aligns with the user’s Obsidian numbers (graph expansion +0.21 on multi-hop bridges, slight regression on single-fact, answer quality nearly identical ~64–65%). (High)  
- Lightweight and deferred-cost variants (LazyGraphRAG, LightRAG, HippoRAG 2, embedding-only GraphRAG Zero) have reduced the indexing tax. Microsoft GraphRAG repo is in maintenance mode (no new features). (High)  
- Kuzu was archived October 2025 (team acquisition by Apple); LadybugDB is the active community fork. FalkorDB and Memgraph actively target GraphRAG with native vectors. “Graph without a graph DB” (adjacency tables + vectors in Postgres/SQLite) is viable for many workloads. (High)  
- AI-memory products differ sharply: Mem0 is vector-first with optional graph (graph removed from recent OSS); Zep/Graphiti is bi-temporal graph-first; Cognee is graph+vector; Letta is agent-edited text blocks / files with no mandatory graph. Public LongMemEval-style numbers vary and are often self-reported or community. (Medium-High)  
- Neo4j reported $300M ARR (December 2026 company release), 84 of Fortune 100, $100M GenAI investment (2025), last major valuation ~$2B+ (2021 Series F). AuraDB is the main revenue driver. Competitors include FalkorDB, Memgraph, and open embedded options. (Medium; company-reported)  

User’s lightweight graph expansion (0.493 AllHops@5) and Cypher expansion (0.562) beating plain hybrid (0.436) on multi-hop, with near-parity on fact answers, is consistent with the literature.

## Detailed Findings

### 1. Graph RAG Methods

**Microsoft GraphRAG** (Edge et al., arXiv:2404.16130; https://arxiv.org/html/2404.16130). Index: LLM entity/relation extraction → Leiden communities → hierarchical community summaries. Query: Local (entity-centric), Global (map-reduce over community summaries), DRIFT (hybrid). Strong on global sensemaking: 72–83% win rate vs vector RAG on comprehensiveness/diversity for ~1M-token corpora. Indexing expensive (e.g., hours for 1M tokens on GPT-4-class). Repo (https://github.com/microsoft/graphrag) is in maintenance mode as of late 2026 (bugfixes only, no new features; latest release v3.3.0 Oct 2026).  

**LazyGraphRAG** (Microsoft Research blog, 25 Nov 2024; later integrated into Microsoft Discovery / Azure Local). Defers almost all generative work to query time; co-occurrence graph via conventional NLP. Self-reported: indexing cost identical to vector RAG (0.1% of full GraphRAG); competitive or better quality at far lower query cost on both local and global. Not fully present in the open-source library. GraphRAG Zero (embedding-geometry graph, no LLM at index time; Microsoft Research story Nov 2026) further reduces cost and latency.  

**LightRAG** (Guo et al., arXiv:2410.05779, EMNLP 2025 Findings; https://arxiv.org/html/2410.05779, https://github.com/HKUDS/LightRAG). Dual-level (low-level entities + high-level themes) graph + vector indexing with incremental updates. Wins on comprehensiveness/diversity vs NaiveRAG and often GraphRAG on UltraDomain-style benchmarks; lower token/API cost at retrieval than full GraphRAG. Actively maintained (~41k stars late 2026).  

**HippoRAG 2** (Gutiérrez et al., arXiv:2502.14802, ICML 2025; https://arxiv.org/html/2502.14802, https://github.com/OSU-NLP-Group/HippoRAG). Personalized PageRank over an OpenIE knowledge graph that includes passage nodes + recognition-memory filtering. Improves associative/multi-hop (e.g., +points on MuSiQue/2Wiki recall@5 and F1) while matching or slightly beating strong embedding RAG on factual (NQ ~63 F1) and sense-making. Far lower indexing tokens than GraphRAG/LightRAG.  

**KAG** (Liang et al. / Ant Group, arXiv:2409.13731; https://arxiv.org/abs/2409.13731, OpenSPG/KAG). Logical-form-guided hybrid reasoning over KG + vector with mutual indexing and knowledge alignment. Relative F1 gains of ~20–33% on multi-hop sets (2Wiki, HotpotQA) vs prior RAG; deployed internally for e-government/e-health. Later KAG-Thinker adds interactive multi-turn reasoning.  

**RAPTOR** (Sarthi et al., arXiv:2401.18059, ICLR 2024; https://arxiv.org/abs/2401.18059). Recursive clustering + summarization tree. +20 absolute accuracy on QuALITY with GPT-4. Used as a hierarchical baseline in later GraphRAG papers.  

**Others:** neo4j-graphrag (official Python package, successor to neo4j-genai; https://neo4j.com/docs/neo4j-graphrag-python/). LlamaIndex PropertyGraphIndex (schema-constrained extraction + multiple graph stores including Neo4j). nano-graphrag and fast-graphrag: lighter, hackable implementations (fast-graphrag claims ~6× lower cost on example).  

**When they win:** Multi-hop, global, comparison, temporal, or sense-making questions. Indexing cost (LLM calls) is high for full pipelines; Lazy/Light/Hippo variants mitigate this. Maintenance: Microsoft GraphRAG maintenance-only; LightRAG and HippoRAG actively developed.

### 2. Graph Stores Beyond Neo4j

- **FalkorDB**: RedisGraph successor (forked 2023), OpenCypher + native vector/full-text/range indexes. GraphRAG-SDK (Apache-2.0) with ontology discovery; claims #1 on some GraphRAG-Bench slices (self-reported). License SSPLv1 or AGPLv3 (source-available, not pure OSI). Actively used for low-latency GraphRAG.  
- **Memgraph**: In-memory C++ Cypher DB. Native USearch vectors (single-store in 3.8, Feb 2026, reducing memory). Atomic GraphRAG (entire pipeline as one Cypher query). Strong real-time / concurrent-write focus.  
- **Kuzu / LadybugDB**: Kuzu (embedded columnar Cypher, MIT) archived 10 Oct 2025 after team acquisition by Apple. LadybugDB is the active community fork (same architecture, continued releases, vector/full-text, interoperability).  
- **DuckPGQ**: Community extension for DuckDB implementing SQL/PGQ (SQL:2023). Research/prototype status; graph algorithms available.  
- **Apache AGE** (Postgres extension): Cypher inside Postgres; used in some GraphRAG Docker samples. Postgres 19 (Nov 2026) shipped without native SQL/PGQ (feature reverted).  
- **Others:** Amazon Neptune / Neptune Analytics (managed, GraphRAG toolkits), SurrealDB, NebulaGraph, ArangoDB, TigerGraph.  
- **“Graph without a graph DB”**: Adjacency/edge tables + recursive CTEs + pgvector/BM25 in Postgres or SQLite (examples in 2026 blogs and small libraries). Competitive on multi-hop when links are explicit; simpler ops.

**Typical GraphRAG use:** Hybrid vector entry-point + multi-hop expansion. Embedded (Ladybug, SQLite) or in-memory (Memgraph, Falkor) preferred for local/agent workloads; managed for production scale.

### 3. AI Memory / “Second Brain” Products

| Project          | Storage                          | Graph yes/no/optional          | Reason (from docs/blogs)                          | Source URL |
|------------------|----------------------------------|--------------------------------|---------------------------------------------------|------------|
| Mem0            | Vector (Qdrant/pgvector/etc.) + relational | Optional (removed from recent OSS v3; still on hosted) | Vector-first fact extraction for simplicity/drop-in | https://thegenios.com/blog/open-source-memory-layers-2026 and related comparisons |
| Zep / Graphiti  | Graph DB (Neo4j/FalkorDB/Neptune) | Mandatory (bi-temporal)       | Facts change over time; validity windows + provenance | https://help.getzep.com/graphiti/getting-started/overview |
| Cognee          | Embedded (Ladybug/Kuzu + LanceDB + SQLite) or Neo4j/etc. | Core (graph-first)            | Structured memory from documents with ontology    | Product docs and 2026 comparisons |
| Letta (MemGPT)  | Agent-edited memory blocks/files + vector archive | Absent                        | OS-style tiered memory the agent itself manages   | Letta docs and architecture posts |
| Supermemory     | Embedded / custom                | Present (facts + profile)     | Automatic extraction + MCP-first                  | GitHub/READMEs and comparisons |
| Others (LangMem, Basic Memory, Khoj, MemPalace) | Varies (files/SQLite/vector) | Often optional or absent     | Simplicity or local-first                         | 2026 comparison posts |

**Benchmarks:** LongMemEval and similar; numbers vary widely (Mem0 ~49–93% depending on version/setup, Zep/Graphiti ~64%, Letta community ~83%, Supermemory ~71–77%). Disputes exist around self-reporting, exact splits, and token efficiency. Obsidian plugins (Smart Connections: local embeddings for related notes; Copilot: chat/agents) are semantic-search or agent-oriented, not full GraphRAG.

### 4. Hype Timeline and “Is Now the Time of Graph RAG?”

2023–early 2024: RAG boom. Mid-2024: Microsoft GraphRAG paper (global questions). Late 2024–2025: LazyGraphRAG, LightRAG, HippoRAG 2, KAG, GraphRAG-Bench (domain-specific reasoning). 2025–2026: Long-context models, agentic search, “grep is all you need” (coding agents abandoning embeddings for ripgrep/tree-sitter), repeated “RAG is dead” claims, yet continued GraphRAG variants and memory products.  

**Confirms GraphRAG value:** GraphRAG-Bench and systematic papers show gains on complex reasoning, multi-hop, global/summarization (e.g., 70%+ win rates, +points on MultiHop-RAG). User’s +0.21 AllHops@5 on bridge questions matches.  
**Refutes universal superiority:** Han et al. (arXiv:2502.11371, updated Nov 2026; https://arxiv.org/html/2502.11371) and GraphRAG-Bench show plain RAG superior or equal on single-hop factual (e.g., NQ F1 ~64.8 RAG vs lower for some GraphRAG variants); graph can hurt or add noise on pure fact lookup (user’s –0.03). Answer quality often similar when retrieval already covers the fact.  

Consensus: Hybrid (vector/BM25 entry + selective graph expansion) or query routing is the practical sweet spot. Full GraphRAG pays off for global/multi-hop workloads; not for every personal vault.

### 5. Neo4j the Company

Real-world: Fraud, recommendations, supply chain, knowledge graphs, network/IT ops, GenAI/GraphRAG (Adobe, Booking, Daimler, Pfizer, Uber, Walmart, etc.). Licensing: Community GPLv3, Enterprise proprietary; AuraDB managed tiers. Revenue model: Enterprise subscriptions + AuraDB consumption + cloud marketplaces.  

Public figures (company-reported unless noted): Surpassed $200M ARR Nov 2024; $300M ARR as of Dec 2026 press release (https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/). 84 of Fortune 100, >half of Fortune 500. $100M GenAI investment announced Oct 2025. Funding: ~$580M+ total; 2021 Series F valued >$2B. Secondary marks vary (~$1.4–2B range in late 2026). IPO talk in late 2024; status remains private as of Dec 2026. Competitors: FalkorDB, Memgraph, open embedded (Ladybug), cloud graph services, and pure vector + relational hybrids.

## Synthesis and Implications

The user’s Obsidian results (lightweight graph 0.493, Cypher 0.562 vs hybrid 0.436 AllHops@5; multi-hop gain +0.21; single-fact slight loss; answer quality 64.8% vs 63.9%) closely track the systematic literature: graph expansion helps when notes must be bridged, adds little or slight noise on isolated facts, and does not automatically improve final answer quality if the gold notes are already retrieved.  

For a competitive Obsidian-like AI memory:  
- Start with strong hybrid (vector + BM25) retrieval.  
- Add lightweight, controllable graph expansion (entity links or explicit note relations) only for multi-hop/bridge queries.  
- Prefer incremental/lazy or embedding-first graph construction to control cost.  
- Temporal validity (Graphiti-style) is useful if facts change; pure vector or file-based (Letta/Basic Memory style) is simpler for static personal knowledge.  
- Avoid mandatory heavy LLM indexing for personal vaults unless global sensemaking is the primary use case.

## Limitations and Open Questions

Many benchmark numbers are self-reported or use LLM-as-judge (position bias noted). Exact token/cost figures for production vary with model pricing. Long-term maintenance of forks (Ladybug) and SSPL licensing nuances need ongoing monitoring. Direct head-to-heads of the user’s exact AllHops@5 metric against published GraphRAG systems are absent.

## Source Catalog (selected primary)

- https://arxiv.org/html/2404.16130 (GraphRAG)  
- https://arxiv.org/html/2410.05779 (LightRAG)  
- https://arxiv.org/html/2502.14802 (HippoRAG 2)  
- https://arxiv.org/html/2502.11371 (RAG vs GraphRAG systematic)  
- https://arxiv.org/abs/2409.13731 (KAG)  
- https://arxiv.org/abs/2401.18059 (RAPTOR)  
- https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/  
- https://github.com/microsoft/graphrag  
- https://github.com/HKUDS/LightRAG  
- https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/  
- https://help.getzep.com/graphiti/getting-started/overview  
- LadybugDB / Kuzu archive posts (Oct 2025) and FalkorDB/Memgraph docs  

## Appendix: Short Verdicts and Unverified Claims

**(a) Verdicts**  
1. GraphRAG methods: Useful for multi-hop/global; cost mitigated by Lazy/Light/Hippo variants; Microsoft core in maintenance.  
2. Graph stores: Many viable options; embedded and Postgres-native sufficient for most personal/agent use; Kuzu → Ladybug.  
3. AI-memory: Choose by need (temporal graph vs simple vector vs agent-edited files); graph is not mandatory.  
4. Hype: GraphRAG is not universally superior; hybrid is the evidence-based default.  
5. Neo4j: Leading commercial player with strong ARR growth and GenAI focus; open alternatives competitive on cost/latency for many workloads.  

**(b) Claims that could not be fully verified**  
- Exact independent replications of all self-reported LazyGraphRAG and FalkorDB GraphRAG-Bench numbers.  
- Precise current secondary valuation and IPO timeline for Neo4j.  
- Head-to-head AllHops@5 numbers on personal Obsidian-scale vaults from the published papers.  
- Long-term security-patch status of all LadybugDB deployments.  

All major numerical claims above are tied to the cited primary sources or explicitly marked as self-reported.

## Web search results (Grok)
- https://github.com/ianliuwd/HippoRAG2/blob/main/README.md
- https://github.com/osu-nlp-group/hipporag
- https://huggingface.co/papers/2502.14802
- https://ar5iv.labs.arxiv.org/html/2609.22880
- https://www.marktechpost.com/2025/03/03/hipporag-2-advancing-long-term-memory-and-contextual-retrieval-in-large-language-models/
- https://www.emergentmind.com/papers/2502.14802
- https://www.emergentmind.com/topics/hipporag-2
- https://arxiv.org/abs/2405.14831
- https://cdn.jsdelivr.net/gh/LuYF-Lemon-love/paper-is-all-you-need/papers/00072-HippoRAG2.pdf
- https://huggingface.co/datasets/SlowGuess/Arxiv_2025_OCR/resolve/61935d54e690b6ffbef886596d72f452b1e75a3a/2502.14xxx/2502.14802/full.md?download=true
- https://arxiv.org/abs/2410.05779
- https://huggingface.co/papers/2410.05779
- https://releasealert.dev/github/HKUDS/LightRAG
- https://archestack.com/best-of-ai/projects/lightrag/
- https://github.com/HKUDS/LightRAG
- https://aclanthology.org/2025.findings-emnlp.568/
- https://arxiv.org/html/2410.05779v1
- https://ai.miraheze.org/wiki/RAG-Anything
- https://www.alphaxiv.org/abs/2410.05779
- https://github.com/VectorSpaceLab/LightRAG
- https://github.com/microsoft/graphrag/blob/main/docs/index.md
- https://www.microsoft.com/en-us/research/blog/graphrag-new-tool-for-complex-data-discovery-now-on-github/
- https://www.microsoft.com/en-us/research/publication/from-local-to-global-a-graph-rag-approach-to-query-focused-summarization/
- https://www.microsoft.com/en-us/research/blog/moving-to-graphrag-1-0-streamlining-ergonomics-for-developers-and-users/
- https://microsoft.github.io/graphrag/index/methods/
- https://www.microsoft.com/en-us/research/story/the-evolution-of-graphrag-advancing-systems-and-evaluation-together/
- https://github.com/microsoft/graphrag/blob/main/README.md
- https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data/
- https://github.com/microsoft/graphrag/blob/main/docs/get_started.md
- https://www.microsoft.com/en-us/research/project/graphrag/
- https://arxiv.org/html/arXiv:2404.16130
- https://www.ideasthesia.org/microsoft-graphrag-architecture-and-lessons-learned/
- https://microsoft.github.io/graphrag/index/overview/
- https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/
- https://aiwiki.ai/wiki/graphrag/raw
- https://www.getzep.com/platform/graphiti/
- https://help.getzep.com/graphiti/getting-started/overview
- https://memoryatlas.dev/articles/zep-deep-dive
- https://www.sentra.app/articles/graphiti-explained
- https://arxiv.org/abs/2501.13956
- https://www.getzep.com/blog/graphiti-knowledge-graphs-for-agents/
- https://www.getzep.com/ai-agents/temporal-knowledge-graph/
- https://www.getzep.com/product/open-source/
- https://memoryatlas.dev/frameworks/zep
- https://memu.pro/blog/zep-temporal-knowledge-graph-agent-memory
- https://huggingface.co/papers/2409.13731
- https://arxiv.org/html/2409.13731v3
- https://dl.acm.org/doi/epdf/10.1145/3701716.3715240
- https://arxiv.org/html/2506.17728v3
- https://dx.doi.org/10.1145/3701716.3715240
- https://www.emergentmind.com/papers/2409.13731
- https://github.com/OpenSPG/KAG/blob/master/README.md
- https://explore.openaire.eu/search/publication?pid=10.48550%2Farxiv.2409.13731
- https://www.semanticscholar.org/paper/KAG%3A-Boosting-LLMs-in-Professional-Domains-via-Liang-Sun/0113964c1dc23c494b5ff6d9cba0ccff927d4a03
- https://www.alphaxiv.org/zh/abs/2409.13731
- https://arxiv.org/abs/2401.18059
- https://www.alphaxiv.org/abs/2401.18059
- https://arxiv.org/html/2401.18059v1
- https://proceedings.iclr.cc/paper_files/paper/2024/hash/8a2acd174940dbca361a6398a4f9df91-Abstract-Conference.html
- https://huggingface.co/papers/2401.18059
- https://github.com/neo4j/neo4j-graphrag-python
- https://neo4j.com/blog/developer/get-started-graphrag-python-package/
- https://neo4j.ac.cn/docs/neo4j-graphrag-python/current/
- https://pypi.org/project/neo4j-graphrag/1.0.0a1/
- https://neo4j.com/developer/genai-ecosystem/graphrag-python/
- https://developers.llamaindex.ai/python/framework/module_guides/indexing/lpg_index_guide
- https://www.llamaindex.ai/blog/introducing-the-property-graph-index-a-powerful-new-way-to-build-knowledge-graphs-with-llms
- https://developers.llamaindex.ai/python/examples/property_graph/property_graph_basic/
- https://github.com/run-llama/llama_index/tree/main/llama-index-core/llama_index/core/indices/property_graph
- https://www.pelayoarbues.com/literature-notes/Articles/Introducing-the-Property-Graph-Index-A-Powerful-New-Way-to-Build-Knowledge-Graphs-With-LLMs
- https://www.github.com/circlemind-ai/fast-graphrag
- https://github.com/gusye1234/nano-graphrag
- https://faun.dev/toolbox/nano-graphrag/
- https://www.fincatch.io/blog/brief-breakdown-of-nano-graphrag-a-lightweight-alternative-to-graphrag
- https://www.usecarly.com/blog/cognee/
- https://docs.cognee.ai/getting-started/introduction
- https://aidemos.com/tools/cognee
- https://korely.ai/blog/cognee-vs-mem0/
- https://www.cognee.ai/blog/fundamentals/how-cognee-builds-ai-memory
- https://theaiagentindex.com/agents/cognee
- https://docs.cognee.ai/core-concepts/overview
- https://docs.cognee.ai/cognee-cloud/core-concepts
- https://www.cognee.ai/new-cognee-experience
- https://www.cognee.ai/inside-cognee-1-0
- https://docs.letta.com/guides/agents/architectures/memgpt/
- https://docs.letta.com/letta-memgpt/
- https://docs.letta.com/guides/legacy/memgpt-agents-legacy
- https://docs.letta.com/concepts/memory-management/
- https://docs.letta.com/guides/agents/memory
- https://docs.falkordb.com/cypher/indexing/vector-index
- https://docs.falkordb.com/graphrag
- https://memgraph.com/memgraph-vs-falkordb
- https://docs.falkordb.com/
- https://docs.falkordb.com/graphrag/providers
- https://docs.falkordb.com/genai-tools/graphrag-toolkit
- https://docs.falkordb.com/graphrag/api-reference
- https://www.falkordb.com/blog/knowledge-graph-rag-app/
- https://www.kuazhi.com/post/716525535.html
- https://docs.falkordb.com/graphrag/getting-started
- https://www.theregister.com/2025/10/14/kuzudb_abandoned/
- https://dev.to/asiaostrich/our-graph-database-was-abandoned-upstream-heres-the-6-line-migration-engramgraph-030-5h1p
- https://vela.partners/blog/kuzudb-ai-agent-memory-graph-database
- https://vuink.com/go/github.com/LadybugDB/ladybug
- https://gdotv.com/blog/kuzu-legacy-embedded-graph-database-landscape/
- https://arcadedb.com/blog/from-kuzudb-to-arcadedb-migration-guide/
- https://x.com/TheYotg/status/1980160554648940933
- https://www.puppygraph.com/blog/what-is-kuzudb
- https://www.linkedin.com/posts/vasilije-markovic-13302471_kuzu-is-no-more-the-project-was-archived-activity-7382811705396985857-dGSq
- https://www.linkedin.com/posts/guykorland_kuzudb-has-been-archived-and-is-no-longer-activity-7382861109881618432-ZjYh
- https://arxiv.org/html/2502.11371v4
- https://arxiv.org/html/2502.11371v2
- https://dl.acm.org/doi/10.1145/3770855.3817575
- https://www.alphaxiv.org/abs/2502.11371
- https://arxiv.org/html/2506.05690v3
- https://arxiv.org/abs/2604.09666
- https://www.semanticscholar.org/paper/RAG-vs.-GraphRAG%3A-A-Systematic-Evaluation-and-Key-Han-Shomer/1a454582d3b3aaa6c6cd5b2be075958d13423f78
- https://www.scitepress.org/PublicationsDetail.aspx?ID=W4W9NlC0gBQ=&t=1
- https://openreview.net/pdf?id=i9q9xDMjG7
- https://arxiv.org/html/2506.02404v3
- https://docs.mem0.ai/platform/features/graph-memory
- https://docs.mem0.ai/cookbooks/essentials/choosing-memory-architecture-vector-vs-graph
- https://docs.mem0.ai/core-concepts/how-it-works
- https://docs.mem0.ai/open-source/features/graph-memory
- https://deepwiki.com/mem0ai/mem0/5-vector-stores
- https://sacra.com/c/neo4j/
- https://www.ainvest.com/news/neo4j-1-250-ai-startups-300m-arr-one-flat-valuation-2612/
- https://sacra.com/research/neo4j-revenue-growth-valuation/
- https://defillama.com/pre-ipo/neo4j
- https://www.arr.club/neo4j
- https://www.premieralts.com/companies/neo4j/valuation
- https://stockanalysis.com/private/neo4j/
- https://www.premieralts.com/companies/neo4j/funding-rounds
- https://www.arr.club/compare/mercor-vs-neo4j
- https://x.com/legoboku/status/2131330741598671233
- https://graphindex.io/blog/pgvector-age-graphrag-stack
- https://duckpgq.org/documentation/sql_pgq/
- https://duckpgq.org/
- https://www.github.com/microsoft/graphrag
- https://duckdb.org/docs/current/guides/sql_features/graph_queries.html
- https://supermemory.ai/about/
- https://supermemory.ai/docs/concepts/graph-memory
- https://supermemory.ai/research/
- https://vectorize.io/articles/supermemory-review
- https://supermemory.ai/docs/integrations/memory-graph
- https://www.microsoft.com/en-us/research/blog/introducing-drift-search-combining-global-and-local-search-methods-to-improve-quality-and-efficiency/
- https://microsoft.github.io/graphrag/query/drift_search/
- https://ragexplainedbetter.com/architectures/graphrag-microsoft/
- https://www.mintlify.com/microsoft/graphrag/query/drift-search
- https://www.mintlify.com/microsoft/graphrag/examples/notebooks/drift-search
- https://www.sohu.com/a/839855114_121616897
- https://www.turingpost.com/p/graphrag
- https://www.learninternetgrow.com/graph-vs-vector-rag-debate/
- https://www.persistent.com/blogs/when-does-graphrag-outperform-traditional-rag/
- https://www.foundational.io/blog/research-graph-rag-local-to-global
- https://www.ontologyrepository.com/blog/news-graphwise-graphdb-12-graphrag-launch
- https://volcanicminds.com/en/insights/graphrag-vs-hybrid-rag
- https://dagentic.de/blog/graphrag-vs-rag-product-catalog/
- https://www.conceptualise.de/en/blog/graphrag-vs-vector-rag-vs-agentic-retrieval
- https://vfuturemedia.com/ai/graph-rag-vs-traditional-rag/
- https://github.com/microsoft/graphrag
- https://arxiv.org/html/2404.16130
- https://xerj.org/compare/graphrag-alternatives-2026
- https://qiita.com/hisaho/items/bfe37d70c291380f8d67
- https://www.querynow.com/ai-agents/knowledge/knowledge-graphs-and-graphrag
- https://patentlyze.com/patent/microsoft-resource-efficient-graphrag-explained/
- https://nowucca.com/research/
- https://ar5iv.labs.arxiv.org/html/2404.16130
- https://www.360digitaltransformation.com/blogs/guides/what-is-graphrag-in-2026-how-knowledge-graph-retrieval-works-real-indexing-costs-and-when-it-beats-vector-rag
- https://nowucca.com/research/graphrag-zero/
- https://primo.ai/w/index.php?title=Graph&diff=cur&oldid=53702
- https://www.alphaxiv.org/abs/2502.14802
- https://bit.ly/43crNEQ
- https://arxiv.org/html/2502.14802v2
- https://openreview.net/forum?id=LWH8yn4HS2
- https://raw.githubusercontent.com/OSU-NLP-Group/HippoRAG/main/README.md
- https://dl.acm.org/doi/10.5555/3780338.3781176
- https://www.alphaxiv.org/overview/2405.14831
- https://huggingface.co/datasets/SlowGuess/Arxiv_2025_OCR/blob/61935d54e690b6ffbef886596d72f452b1e75a3a/2502.14xxx/2502.14802/b67db098-9811-4286-bdf2-7da515a60e9e_content_list.json
- https://github-com.translate.goog/lightrag/lightrag.github.io?_x_tr_sl=en&_x_tr_tl=id&_x_tr_hl=id&_x_tr_pto=tc
- https://arxiv.org/html/2410.05779v2
- https://openreview.net/forum?id=bbVH40jy7f
- https://arxiv.org/abs/2409.13731
- https://www.alphaxiv.org/abs/2409.13731
- https://arxiv.org/html/2409.13731
- https://www.alphaxiv.org/abs/2506.17728
- https://raw.githubusercontent.com/OpenSPG/KAG/master/README.md
- https://arxiv.org/abs/2506.02404
- https://arxiv.org/html/2506.05690v2
- https://graphrag-bench.github.io/
- https://huggingface.co/datasets/GraphRAG-Bench/GraphRAG-Bench/blob/main/README.md
- https://huggingface.co/papers/2506.05690
- https://arxiv.org/abs/2502.11371v1
- https://huggingface.co/datasets/GraphRAG-Bench/GraphRAG-Bench/tree/main/Evaluation
- https://arxiv.org/html/2502.11371v3
- https://github.com/parthsarthi03/raptor.git
- https://x.com/JeremyCMorgan/status/2117996206974505057
- https://www.falkordb.com/blog/kuzudb-to-falkordb-migration/
- https://blog.ladybugdb.com/post/ladybug-spreading-its-wings/
- https://www.helix-db.com/content/guides/kuzu-migration-guide-moving-an-archived-kuzu-graph-to-helixdb
- https://faun.dev/toolbox/falkordb-vs-kuzu/
- https://ladybugdb.com/what-is-kuzudb
- https://thedataquarry.com/blog/celebrating-one-year-of-ladybug
- https://dbdb.io/db/ladybugdb
- https://www.helix-db.com/content/alternatives/kuzu-alternatives-in-2026-embedded-graph-databases
- https://www.falkordb.com/graphrag/
- https://atlan.com/know/ai-agent/knowledge-graph/falkordb-graph-database-for-graphrag/
- https://github.com/FalkorDB/graphRAG-SDK
- https://www.falkordb.com/graph-database/
- https://memgraph.com/blog/memgraph-3-8-release-atomic-graphrag-vector-single-store-parallel-runtime
- https://memgraph.com/docs/deployment/workloads/memgraph-in-graphrag
- https://memgraph.com/graphrag
- https://memgraph.com/docs/ai-ecosystem/graph-rag
- https://memgraph.com/blog/what-is-graphrag
- https://memgraph.com/blog/single-store-vector-index
- https://github.com/memgraph/memgraph
- https://memgraph.com/blog/scaling-graphrag-embeddings
- https://duckdb.org/2025/10/22/duckdb-graph-queries-duckpgq
- https://github.com/cwida/duckpgq-extension
- https://duckpgq.org/documentation/graph_functions/
- https://thegenios.com/blog/open-source-memory-layers-2026
- https://theaiengineer.substack.com/p/cognee-vs-zep-vs-mem0-vs-letta
- https://www.hubwiz.com/blog/4-popular-agent-memory-systems-compared/
- https://mnemoverse.com/docs/library/ai-memory-solutions-2026-q3
- https://xerj.org/compare/xerj-vs-agent-memory-tools
- https://codepointer.dev/p/agent-memory-systems-and-knowledge
- https://adityaarsharma.com/best-ai-memory-layer-for-agents/
- https://www.contextely.com/blog/llm-memory-database-comparison-2026
- https://www.cognee.ai/ai-memory-tools-vs-databases
- https://www.llms.blog/posts/agent-memory-frameworks-in-production-comparing-mem0-letta-zep-graphiti-and-cognee-architecture-entity-extraction-temporal-graph-indexing-and-serving-economics
- https://adityaarsharma.com/ai-memory-platform-comparison/
- https://quidproquo.cc/posts/ai/2026-09-19-open-source-agent-memory-framework-selection/
- https://www.contextely.com/blog/best-agent-memory-frameworks-2026
- https://dev.to/agdex_ai/letta-vs-zepgraphiti-vs-mem0-choosing-an-ai-agent-memory-architecture-155a
- https://membase.https//membase.com/blog/best-ai-agent-memory-tools-2026
- https://www.arr.club/signal/neo4j-arr-hit-200m-with-84-fortune-100-adoption
- https://www.arr.club/compare/neo4j-vs-scale-ai
- https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/
- https://www.businesswire.com/news/home/20251002109386/en/Neo4j-Invests-%24100M-in-GenAI-Launches-New-Agentic-AI-Offerings
- https://en.wikipedia.org/wiki/Neo4j
- https://neo4j.com/docs/neo4j-graphrag-python/
- https://developers.llamaindex.ai/python/examples/cookbooks/graphrag_v2
- https://arxiv.org/html/2410.05779
- https://arxiv.org/html/2502.14802
- https://arxiv.org/html/2502.11371
- https://github.com/danilo-aguiar-br/sqlite-graphrag
- https://dev.to/kapilanspec/best-microsoft-graphrag-alternatives-in-2026-7-options-compared-cmm
- https://yonk.dev/blog/graphrag-part2-postgres-age-pgvector/
- https://yonk.dev/blog/pg-raggraph-intro-postgres-native-graphrag/
- https://github.com/Azure-Samples/PostgreSQL-graphRAG-docker/
- https://bhavikmehta.dev/blog/postgres-19-sql-pgq-reverted-graphrag
- https://www.barside.space/content/obsidian-copilot-vs-smart-connections
- https://github.com/brianpetro/obsidian-smart-connections
- https://kunavo.com/guides/obsidian-copilot-vs-smart-connections
- https://www.asianefficiency.com/technology/obsidian-ai-plugins-setup/
- https://effortlessacademic.com/adding-ai-to-your-obsidian-notes-with-smartconnections-and-copilot
- https://help.getzep.com/graph-overview
- https://github.com/getzep/graphiti
- https://help.getzep.com/graphiti/getting-started/quick-start
- https://qiita.com/kikuziro/items/580da6efb303b01d9ec0
- https://docsaid.org/en/blog/article/llm-rag-rise-and-decline