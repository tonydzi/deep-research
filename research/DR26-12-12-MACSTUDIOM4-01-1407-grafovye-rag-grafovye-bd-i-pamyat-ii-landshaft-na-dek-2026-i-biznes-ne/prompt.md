# DR26-12-12-MACSTUDIOM4-01-1407 — the exact prompt sent to every model

# DR26-12-12-MACSTUDIOM4-01-1407 — Ландшафт графовых RAG, графовых БД и продуктов памяти ИИ + бизнес Neo4j (расширение DR26-12-08-HUB-04-1910)

Deep Research: landscape of Graph RAG, graph databases and AI-memory products (Dec 2026)

Search the web extensively (at least 30 searches). Cite ONLY URLs you actually opened, every source as a full https:// URL next to the claim it supports. Prefer primary sources (papers on arXiv/ACL, official docs, GitHub READMEs, company filings/press releases). Mark self-reported vendor numbers as such. Where facts changed in 2025-2026 (acquisitions, archived repos, licence changes, funding), give the date. IMPORTANT: deliver the complete report as Markdown text directly in this chat (no PDF, no files). Write in English or Russian.

Context (our own measurement, aggregate numbers only): we benchmarked retrieval on a real personal Obsidian vault, 912 auto-generated questions with gold notes, metric AllHops@5 (all needed notes in top-5). Plain hybrid search (vector+BM25) 0.436; our own lightweight graph expansion 0.493; Neo4j hybrid retriever 0.398; Neo4j graph with Cypher expansion 0.562. On multi-hop "bridge" questions the graph beats plain search by +0.21; on single-fact questions the graph is slightly worse (-0.03). In a separate 920-question answer-quality test, graph did not improve fact answers (64.8% vs 63.9%). Compare your findings with these numbers and say where literature agrees or disagrees.

Questions:
1. Graph RAG methods: Microsoft GraphRAG (global/local/DRIFT search, community summaries, LazyGraphRAG), LightRAG, HippoRAG 1 and 2, KAG (Ant Group), RAPTOR, Graphiti/Zep (temporal graph), Cognee, neo4j-graphrag (Python), LlamaIndex PropertyGraphIndex, nano-graphrag, fast-graphrag, others notable in 2025-2026. For each: how it works at index and query time, when it wins (question types, benchmarks with numbers), indexing cost (LLM calls/tokens/time), maintenance status.
2. Graph stores beyond Neo4j: FalkorDB, Memgraph, Kuzu (what happened to it in 2025 and after, forks), NebulaGraph, ArangoDB, TigerGraph, Amazon Neptune (incl. Neptune Analytics), SurrealDB, Apache AGE on Postgres, graphs on SQLite/DuckDB (e.g. DuckPGQ, sqlite-graph), and "graph without a graph DB" (edge table + vector index in Postgres/SQLite). Licence, deployment model, vector support, typical GraphRAG use.
3. AI memory / "second brain" products: Mem0, Zep, MemPalace, Letta (MemGPT), Cognee, Supermemory, LangMem, Graphiti, Basic Memory, Khoj, Obsidian plugins (Smart Connections, Copilot etc.) and other notable ones. For each: storage backend (graph / vector / SQLite / Postgres / Neo4j optional), is the graph mandatory/optional/absent, and WHY they chose so (quote their docs/blog/issues if possible). Produce a table: project | storage | graph yes/no/optional | reason | source URL. Include public benchmarks (LoCoMo, LongMemEval etc.) and disputes about them.
4. Hype timeline 2023-2026: RAG boom, Microsoft GraphRAG (2024), long-context models, agentic search / "grep is all you need" coding agents, "RAG is dead" claims, memory products. Test the claim "now is the time of graph RAG": what recent benchmarks and papers (e.g. GraphRAG-Bench, "RAG vs GraphRAG" systematic evaluations, LightRAG re-evaluations) confirm it and what refutes it. Give numbers.
5. Neo4j the company: real-world use cases (fraud, recommendations, supply chain, knowledge graphs, network/IT ops, GenAI), licensing (Community GPLv3 vs Enterprise, AuraDB tiers), revenue model (Enterprise subscriptions, Aura, cloud marketplaces), public revenue/ARR, funding and valuation figures with dates, notable customers, IPO talk, competitors.

End with: (a) a short verdict per question, (b) a list of claims you could not verify.

## notes: оператор
- 2026-12-12T22:08:13Z MacStudioM4, S36201 (Claude Opus 5.5): проба Codex-оператора `codex exec --skip-git-repo-check` (Browser Use → https://chatgpt.com, ничего не вводить). Результат: «Browser use could not acquire authority… origin approval gate did not grant access for https://chatgpt.com. The approval request was cancelled.» Безголовому Codex браузерная дверь закрыта (некому одобрить origin). Передача Claude: веер ведёт Claude в Chrome (Claude-in-Chrome), тот же DR-ID и промпт.

## notes: ноги (старт 2026-12-12T22:14:31Z, Chrome «Browser 1» MacStudioM4, Claude-in-Chrome)
- chatgpt: started · Deep research, Extra High · https://приватный чат (заголовок вкладки «Research started»)
- claudeai: started · Research, Fable 5.2 Extra, аккаунт «A Dzi · Ultra» · https://приватный чат («Starting research»)
- gemini: started · a@ (почтовый ящик), Deep research, план принят автостартом · https://приватный чат
- grok: started · Expert + Skills→deep-research (Heavy = пейвол Ultra $200, не покупаем) · https://приватный чат («Searching the web»)
- glm: started · GLM-5.3 Max, Pro Plan, Task-вёрстка · https://приватный чат («Thinking», arXiv-поиски видны)
- mistral: started · Vibe Work, skill deep-research, Mistral Large 4 High · https://chat.mistral.ai/work/b1a01c7f-bdf9-4ff6-aac2-795685919562
