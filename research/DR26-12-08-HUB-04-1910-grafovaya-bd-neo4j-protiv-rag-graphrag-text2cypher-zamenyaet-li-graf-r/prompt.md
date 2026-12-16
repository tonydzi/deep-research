# DR26-12-08-HUB-04-1910 — the exact prompt sent to every model

# DR26-12-08-HUB-04-1910 — Графовая БД Neo4j против RAG: GraphRAG, text2cypher, правда ли что граф заменяет RAG

Deep research request (answer in Russian, plain language for a non-engineer founder, but technically precise; cite every number with a full https:// URL you actually opened; at least 25 web searches; deliver the complete report as Markdown text directly in this chat, no files).

Context: at a Neo4j meetup a speaker claimed that "with a graph database you can drop RAG entirely". We want to know what is true, what is marketing, and what depends on the task.

Questions:
1. Graph database (Neo4j) vs RAG: are they even the same kind of thing? Explain that a database is a storage/query layer and RAG (retrieval-augmented generation) is a pattern for feeding retrieved context to an LLM. Can RAG be built on a graph DB? (Neo4j vector index + graph traversal in one store.)
2. What is GraphRAG? Compare concretely: Microsoft GraphRAG (community summaries, global vs local search), Neo4j GraphRAG Python package (neo4j-graphrag: VectorRetriever, VectorCypherRetriever, HybridRetriever, Text2CypherRetriever), Graphiti / Zep (temporal knowledge graph, bi-temporal edges), LightRAG, HippoRAG 2. What each one actually does at query time.
3. When does a graph with Cypher queries, text2cypher, or MCP tools (e.g. mcp-neo4j-cypher) REALLY replace vector RAG (structured questions: counts, aggregations, multi-hop relations, "who reports to whom", time validity), and when does it NOT (unstructured text, fuzzy semantic questions, documents without extracted entities)? What does "drop RAG" usually mean in vendor talks (they often mean "drop vector-only RAG" while still doing retrieval)?
4. Honest benchmark numbers: text2cypher accuracy (Neo4j text2cypher datasets/papers), GraphRAG vs vector RAG results (Microsoft GraphRAG paper comprehensiveness/diversity win rates, LightRAG, HippoRAG 2 multi-hop recall, GraphRAG-Bench or similar independent benchmarks, any papers showing GraphRAG losing to plain RAG), indexing cost of building the graph with an LLM.
5. Costs and failure modes: entity extraction errors, graph build cost, schema drift, Cypher hallucination, latency.
6. Verdict table: claim "graph DB lets you drop RAG" -> true / marketing / depends, with the conditions.

Output: executive summary (5 lines), sections per question, a verdict table, and a full source list with URLs.
