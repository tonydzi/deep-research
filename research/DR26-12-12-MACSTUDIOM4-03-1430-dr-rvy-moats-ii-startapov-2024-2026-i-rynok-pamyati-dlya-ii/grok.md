# DR26-12-12-MACSTUDIOM4-03-1430 — raw report from grok

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# MOAT (ров) ИИ-стартапов 2026 — Deep Research Report

**Research questions:** Какие типы рвов реально работали у AI-стартапов 2024–2026; состояние рынка памяти для агентов; похожие на open-schema + neutrality + eval-steward + memory-firewall стартапы; сильнейшие рвы для маленькой команды без капитала на вычисления.  
**Scope / Date:** English-primary sources, 2024–Dec 2026, 15–25+ primary/high-quality sources opened and cited. Focus on agent/memory layer and application-layer AI.  
**Overall confidence:** Medium-High on macro dynamics and open-source traction; Medium on private revenue/retention (most undisclosed); High on the observation that pure model/tech is not a durable moat.  

## Executive Summary
- Model quality and pure technical features are largely commoditized. Durable advantages for startups come from workflow depth, compounding user-specific context/data loops, multiplayer/agent network effects, earned switching costs, and community/distribution. When OpenAI/Anthropic/Google ship overlapping features, horizontal pure-memory layers weaken fastest. (High)  
- In the AI/agent memory market (Mem0, Zep/Graphiti, Letta, Cognee, Supermemory and many MCP servers), most protection is open-source adoption + integrations rather than hard technical lock-in. Labs’ native memory is siloed; MCP commoditizes the interface. Temporal graphs and agent-managed memory have modest differentiation; pure fact-extraction layers do not. (Medium-High)  
- Closest analogs to open schema + neutrality + public eval/benchmark stewardship + memory firewall/zero-trust exist mostly as early OSS projects or small seed-stage companies. Their current moats score low-to-moderate (mostly 15–45/100) because the category is still forming and labs/hyperscalers can copy core retrieval. (Medium)  
- Strongest paths for a capital-light small team: open-source community + protocol neutrality (Hugging Face / LangChain / Supabase style), public evaluation stewardship that becomes the reference standard, local/zero-trust trust moat, and rapid iteration on real usage signals. Speed alone is temporary. (Medium-High)  

## Detailed Findings

### 1. Types of moats that worked for AI startups 2024–2026
Investor analyses (Mighty Capital on 576 B2B AI companies that raised $50M+ since 2025; 1752.vc; McKinsey; Morningstar; Euclid VC) converge that the model itself is not the moat. What survives a lab releasing the same capability is what a better model cannot easily copy: deep multi-party workflows, permissioned compounding context, multiplayer/agent networks, and earned switching costs.  

**Fact (with numbers where available):**  
- Network Economies appear in only ~5% of the Mighty Capital sample but command ~4.2x median enterprise value per dollar raised — the most capital-efficient premium. Switching Costs are most common (~37%) at ~4x. Counter-Positioning ~5% at 5.3x. Cornered Resources (often “proprietary data”) are common (~44%) but lowest multiple (~2.6x) because foundation models and synthetic data erode them. Scale Economies are dominated by the labs.  
- Menlo Ventures (via 1752.vc) reported $37B enterprise generative AI spend in 2025 (up from $11.5B in 2024), with the application layer taking the majority.  
- Vertical AI with workflow ownership has shown higher NRR (~115–130%) and higher multiples (20–35x) than horizontal tools (~8–15x).  

**What happens when labs ship the same:** Horizontal features get erased or commoditized quickly. Vertical system-of-record / workflow embedding, multiplayer networks, and compounding firm-specific context survive better. Labs themselves build data-network effects and structural cost advantages (Morningstar, Nilay Patel commentary). Pure “we have a better memory algorithm” does not.  

**Examples by type (3+ each, facts only):**  
- **Data / flywheel:** Tempus AI (diagnostics + data licensing; Q3 2026 revenue $411.5M, data/apps $108.1M). Amazon advertising ($68B in 2025) from commerce data. Labs (OpenAI/Anthropic/Google) via usage improving models. When labs ship better base models, non-compounding datasets lose relative value.  
- **Process embedding / vertical system-of-record:** Vertical AI companies with deep workflows (higher NRR cited above). Exodigo example (AI mapping + acquired licensed engineering firm). Granola-style note-takers where leaving means losing your own memory.  
- **Distribution / GTM / community:** Hugging Face Hub (millions of models/datasets; community as default). LangChain (20k+ stars and 10k Discord members within ~6 months of launch; later 90M monthly downloads). Supabase (“open-source Firebase alternative” tagline + HN launch).  
- **Standard / protocol:** MCP has become the de-facto interface for memory servers (many implementations). Not yet a single-company moat; it lowers switching costs.  
- **Compliance / trust:** Enterprise controls, SOC 2, audit, zero-trust memory boundaries. Glean-style permissioned search. Emerging memory-poisoning defenses (OWASP Agent Memory Guard).  
- **Network / community:** Hugging Face, early LangChain, Weights & Biases (500k+ practitioners, used by OpenAI etc.).  
- **Speed:** Useful early (many memory startups shipped in months) but erodes as soon as a lab or well-funded peer copies the feature.  

**Hypothesis:** Multiplayer agent-to-agent networks and public eval stewardship are under-exploited relative to pure data claims and may prove more durable for small teams.

### 2. Memory market for AI/agents (Mem0, Zep, Letta, Cognee, Supermemory, LangMem, native lab memory, MCP servers)
**Facts:**  
- **Mem0:** $24M total ($3.9M seed Kindred + $20M Series A Basis Set; YC, Peak XV, GitHub Fund, angels from Datadog/Supabase/PostHog/W&B). ~41k GitHub stars and 13–14M downloads by late 2025; later reports 60k–69k stars. API calls 35M (Q1 2025) → 186M (Q3 2025). Exclusive memory provider for AWS Agent SDK. Model-agnostic, open-source + hosted. Founder quote: labs treat memory as a moat and lack incentive for portability. No public revenue.  
- **Zep / Graphiti:** YC W24. Graphiti (Apache-2.0 temporal/bi-temporal knowledge graph) 30k+ stars. Hosted pricing free tier then Flex ~$125/mo. Community Edition discontinued; Graphiti remains open. Focus on facts that change over time. Funding ~$2.3M disclosed in some profiles. Claims sub-200ms retrieval.  
- **Letta (ex-MemGPT):** $10M seed Sept 2024 led by Felicis at $70M post-money. Berkeley origin. Agent runtime where the agent manages its own memory (OS-inspired). Apache-2.0. Later reports ~$1.4M revenue with ~13-person team (GetLatka). Lock-in is to the harness rather than a drop-in layer.  
- **Cognee:** $7.5M seed Feb 2026 (Pebblebed). Graph + vector, easy self-host (Apache-2.0). Claims live in 70+ companies.  
- **Supermemory:** $2.6M seed Oct 2025 (Susa et al., angels including Jeff Dean). MIT, local mode available. Claims strong self-reported benchmarks.  
- **LangMem:** LangChain’s library approach.  
- **Native lab memory:** ChatGPT, Claude, Gemini all have memory features that are siloed inside their products. None are portable across providers by default. MCP is the current escape hatch.  
- **MCP memory servers:** Dozens (official Knowledge Graph Memory Server, Basic Memory markdown, Mem0 MCP, Graphiti MCP, Supermemory MCP, claude-mem, etc.). Interface is commoditizing.  

**Protection / moats observed:** Primarily open-source adoption + framework integrations + one hyperscaler partnership (Mem0/AWS). Temporal modeling (Zep) and agent-managed memory (Letta) are real differentiators but narrow. Self-hosting and local modes are table stakes. Benchmark scores are contested (independent runs sometimes far below vendor-reported numbers).  

**What already died or weakened:** Pure Community Editions in some cases (Zep), pure “better retrieval algorithm” without adoption or unique temporal/agent semantics. Many small memory projects remain pure OSS with low commercial traction.  

**Hypothesis:** Labs will continue to improve native memory; the durable niche for independents is portable, user-controlled, neutral, auditable memory with public reliability benchmarks and zero-trust controls.

### 3. Startups / projects similar to open schema + neutrality + eval/benchmark steward + memory firewall / zero-trust
List of 20+ (stage mostly early/seed/OSS; moat rating 0–100 is an evidence-based hypothesis, not a fact — higher = more durable against labs + commoditization). URLs are the primary public presence.  

1. Mem0 — https://mem0.ai / https://github.com/mem0ai/mem0 — Series A — 45  
2. Zep / Graphiti — https://www.getzep.com / https://github.com/getzep/graphiti — YC W24 — 40 (temporal)  
3. Letta — https://www.letta.com — Seed $10M — 35  
4. Cognee — https://www.cognee.ai — Seed $7.5M — 30  
5. Supermemory — https://supermemory.ai — Seed $2.6M — 25  
6. Maximem Synap — https://www.maximem.ai — early / claims SOTA — 30  
7. Hindsight — https://github.com/hindsightai/hindsight — OSS — 20  
8. Basic Memory — markdown-first MCP — OSS — 25 (local/human-readable)  
9. OWASP Agent Memory Guard — https://github.com/OWASP/www-project-agent-memory-guard — OSS security — 35  
10. xmemory — https://xmemory.ai — early (schema-as-programming) — 30  
11. Memory Atlas — https://www.memoryatlas.dev — catalog/benchmark neutral — 15  
12. MemPalace — high-star OSS local — ~25  
13. OpenViking — OSS filesystem-style — 20  
14. EverOS — portable Markdown — 20  
15. ClickHouse Loom — code-linked memory — early — 30  
16. NeptuneMemory (AWS) — OSS graph — 25  
17. claude-mem — session capture — OSS — 25  
18. Retconary — local memory firewall / stale-check — OSS — 20  
19. LangMem (LangChain) — library — 20  
20. Official MCP Knowledge Graph Memory Server — OSS — 15  
21. Mnemosyne / similar private or early layers — various — 15–25  
22. Simplemem / other hosted MCP memory — early — 20  

Most score low-moderate because core extract-retrieve is replicable and MCP lowers switching costs. Higher scores go to those with real adoption scale, unique temporal or agent-managed semantics, or early security/trust positioning.  

### 4. Strongest moats for a small team without compute capital + first 30 days
**Strongest for capital-light teams (evidence from history + current analyses):**  
- Community / open-source distribution and protocol neutrality (Hugging Face Transformers → Hub; LangChain side-project to 20k stars in months then $10M seed; Supabase open-source Firebase alternative + HN; Chroma OSS vector DB explosion then acquisition by Replit).  
- Public evaluation / benchmark stewardship (becoming the reference harness or leaderboard).  
- Local / zero-trust / user-controlled trust (harder for pure cloud labs to match perfectly).  
- Speed of iteration on real usage + earned switching costs from configuration.  

**Historical first-30-days style moves:**  
- Hugging Face: open the useful library (Transformers) before monetizing the Hub.  
- LangChain: ship abstractions people were already reinventing; community exploded.  
- Supabase: clear positioning tagline + community launch.  
- Chroma / W&B: free useful tool + integrations that create usage data.  

**Concrete first 30 days steps (hypothesis grounded in the above patterns):**  
1. Ship a minimal open-source MCP server with an open, documented schema (local SQLite/Postgres + optional graph).  
2. Publish a public, reproducible benchmark harness against LoCoMo / LongMemEval (and a simple reliability/poisoning suite) with clear methodology.  
3. Integrate out-of-the-box with Claude Code, Cursor, and one other popular agent.  
4. Document local-only / zero-trust / memory-firewall mode and exportability.  
5. Open a Discord/GitHub Discussions, recruit 10–20 design partners, and instrument the first real usage → eval flywheel.  
6. Write the “why portable + user-controlled” positioning clearly (neutrality as the counter to lab silos).  

## Synthesis and Implications
For Palo Alto AI Research Lab’s open-schema, user-controlled, swappable-LLM, local-storage, memory-firewall, public-test-registry, reliability-benchmark product, the highest-probability durable path is not “better algorithm than Mem0” but “the neutral, auditable, local-first reference standard that labs cannot fully own.” Community + public evals + trust/firewall + protocol neutrality match the capital-light historical winners. Pure data or pure speed will not hold once labs improve native memory.  

## Limitations and Open Questions
- Almost no public revenue, retention, or NRR numbers for the memory startups themselves.  
- Benchmark scores are vendor-contested; independent replications often lower.  
- MCP evolution and lab native-memory roadmaps are moving targets.  
- What new evidence would change conclusions: independent multi-vendor reliability benchmarks that show clear separation, or a memory project that reaches LangChain/HF-scale community while staying neutral.  

## Source Catalog (key opened URLs)
- https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps/  
- https://www.ycombinator.com/companies/zep-ai  
- https://techcrunch.com/2024/09/23/letta-one-of-uc-berkeleys-most-anticipated-ai-startups-has-just-come-out-of-stealth/  
- https://mighty.capital/what-576-ai-companies-tell-us-about-moats/  
- https://www.1752.vc/learn/ai-startup-moats  
- https://www.mckinsey.com/capabilities/quantumblack/our-insights/from-ai-table-stakes-to-ai-advantage-building-competitive-moats  
- https://news.crunchbase.com/ai/moats-that-actually-work-moatti-mighty-capital/  
- Multiple comparison posts (lowob.com, nomadx.ae, mnemoverse.com, contextely.com, agentscamp.com)  
- Hugging Face / LangChain / Supabase historical pieces (startupriders.com, langchain.com blogs, supabase.com, felicis.com)  

## Appendix: Search queries performed and primary URLs opened
**Queries (representative):** “AI startup moats 2024 2025 2026 data flywheel…”, “Mem0 AI memory startup funding…”, “Zep AI memory… Letta Cognee Supermemory…”, “OpenAI Claude Gemini memory features MCP…”, “AI memory startups open schema OR memory firewall…”, “Hugging Face Cursor LangChain Supabase Chroma… early moat”, “AI memory startups list 2026…”, plus X keyword/semantic searches on moats and memory startups.  

**Actually opened / deeply extracted:** TechCrunch Mem0 and Letta pieces, YC Zep page, Mighty Capital and 1752.vc moat analyses, multiple 2026 memory comparison articles, Hugging Face / LangChain / Supabase strategy posts, OWASP Agent Memory Guard, Maximem, xmemory, and others listed in the catalog above. Citations above are only from sources whose content was retrieved.  

Facts above are directly extracted; ratings, “strongest for small team,” and first-30-days recommendations are labeled hypotheses.

## webSearchResults URLs
https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps/
https://zerogtalent.com/blog/mem0-raises-24m-and-expands-san-francisco-team-to-build-ai-agent-memory
https://www.prnewswire.com/news-releases/mem0-raises-24m-series-a-to-build-memory-layer-for-ai-agents-302597157.html
https://dealroom.co/companies/mem0/
https://sacra.com/c/mem0/
https://pitchbook.com/profiles/company/601565-32
https://builtin.com/articles/mem0-raises-24m-AI-memory-infrastructure-20251103
https://theoutpost.ai/news-story/mem0-raises-24-m-to-build-the-memory-layer-for-ai-applications-21257/
https://www.cbinsights.com/company/mem0/financials
https://m.economictimes.com/tech/funding/mem0-raises-24-million-from-basis-set-ventures-peak-xv-ventures-others/articleshow/124896884.cms
https://www.maximem.ai/
https://vuink.com/go/github.com/OWASP/www-project-agent-memory-guard
https://mnemoverse.com/docs/research/ai-memory-landscape-2026
https://github.com/TeleAI-UAGI/Awesome-Agent-Memory
https://xmemory.ai/
https://www.maximem.ai/blog/best-ai-agent-memory-platforms-2026
https://www.apolo.us/blog-posts/memory-for-llm-agents-milla-jovovich-and-20-20-hindsight
https://supermemory.ai/
https://www.memoryatlas.dev/
https://dev.to/kitfunso/memory-for-claude-code-codex-and-cursor-7-tools-compared-november-2026-50d4
https://devhunt.org/mcp/ai-and-memory
https://brain-tube.com/compare/which-ai-has-the-best-memory
https://huggingface.co/blog/edward-izgorodin/cross-tool-agent-memory-mcp
https://coworker.ai/blog/best-mcp-memory-servers
https://simplemem.com/guides/best-memory-mcp-servers
https://contextcloud.pro/blog/best-mcp-memory-servers-for-teams/
https://tryglen.com/best-memory-for/chatgpt
https://konshus.ai/ai-memory-comparison-2026
https://nimbalyst.com/blog/ai-agent-memory-tools-compared/
https://lowob.com/research/the-5-agent-memory-layers-worth-testing-and-how-to-test-them/
https://www.contextely.com/blog/llm-memory-database-comparison-2026
https://nomadx.ae/blog/mem0-vs-zep-vs-letta-vs-cognee-2026/
https://mnemosyne-os.io/blog/agent-memory-tools-compared
https://mnemoverse.com/docs/library/ai-memory-solutions-2026-q3
https://theaiengineer.substack.com/p/cognee-vs-zep-vs-mem0-vs-letta
https://niteagent.com/blog/ai-agent-memory-comparison-2026/
https://agentscamp.com/guides/comparisons/mem0-vs-zep-vs-letta
https://pulse.strategic-innovations.ai/compare
https://appstackbuilder.com/blog/best-ai-agent-memory-2026
https://www.tikr.com/blog/opinion-openai-anthropic-and-google-have-a-data-network-effect-per-nilay-patel-alphabets-lead-gets-harder-to-catch
https://www.calcalistech.com/ctechnews/article/hu2rb2ad9
https://www.mckinsey.com/capabilities/quantumblack/our-insights/from-ai-table-stakes-to-ai-advantage-building-competitive-moats
https://www.morningstar.com/business/insights/research/moats-and-monetization-ai
https://insights.euclid.vc/p/dude-who-moved-my-moat
https://www.1752.vc/learn/ai-startup-moats
https://mighty.capital/what-576-ai-companies-tell-us-about-moats/
https://valueaddvc.com/blog/what-actually-differentiates-ai-companies-in-2026
https://shattered.io/ai-technology-no-longer-enough-noa-asher-ntt-israel-six-moat-tests-dec-5/
https://ganeshraju.hashnode.dev/the-loop-is-the-moat
https://news.crunchbase.com/ai/moats-that-actually-work-moatti-mighty-capital/
https://digitalentrepreneur.eu/ai-moats-for-digital-businesses-10-threats-8-defenses-and-how-to-score-yours/
https://gapminder.vc/building-is-easy-defending-is-hard-moats-in-the-age-of-ai/
https://www.healthcare.digital/single-post/nelson-advisors-multi-layered-moats-are-the-key-in-healthtech-medtech-digital-health-and-health-a
https://foundationcapital.com/ideas/ai%E2%80%99s-winner-take-all-era-is-over
https://variant.fund/articles/the-api-war/
https://welcome.ai/content/state-of-open-source-on-hugging-face-fall-2026
https://github.com/orgs/supabase-community/repositories
https://www.the-ai-corner.com/p/where-ai-moats-live-now
https://www.notoriousplg.ai/p/does-cursor-have-a-defensible-moat
https://www.taskade.com/blog/langchain-history
https://frontierai.substack.com/p/data-is-your-only-moat-884
https://hugobowne.substack.com/p/the-rise-of-agentic-search
https://alphasignal.ai/repo/langchain-s-open-swe-turns-stripe-ramp-and-coinbase-s-shared-blueprint-into
https://www.linkedin.com/pulse/six-dead-moats-everything-guarded-you-now-floats-vijayaraghavan-kom1f
https://www.ycombinator.com/companies/zep-ai
https://www.caplight.com/company/getzep
https://memoryatlas.dev/frameworks/zep
https://www.cbinsights.com/company/zep-2
https://yespress.io/zep-ai
https://skilldirectory.dev/blog/best-github-repos-ai-agent-memory
https://incube.club/blog/top-github-repos-ai-agent-memory
https://aws-news.com/article/2026-12-10-amazon-neptune-announces-neptunememory-open-source-persistent-memory-for-ai-agents
https://aitoolly.com/ai-news/article/2026-12-10-hindsight-the-open-source-agent-memory-system-that-learns-over-time
https://www.itechguides.com/best/ai-agent-memory-tools/
https://zlareb1.hashnode.dev/memory-tools-for-coding-agents-compared
https://www.gate.com/news/detail/amazon-neptune-releases-neptunememory-open-source-ai-agent-memory-26209769
https://x.com/EternitiesAI/status/2131420874838573082
https://www.harper.fast/ai/agent-memory
https://www.startuphub.ai/ai-news/ai-research/2026/keep-agent-memory-as-a-raw-event-log-not-a-summary
https://www.roborhythms.com/how-to-prevent-ai-agent-memory-poisoning/
https://www.npmjs.com/package/@qmilab/lodestar-memory-firewall?activeTab=dependents
https://alphasignal.ai/deep_dive/the-blind-spot-in-ai-agent-memory-benchmarks-and-how-to-fix-it
https://github.com/xFurti/Retconary
https://www.reddit.com/r/AI_Agents/comments/1sjz6gy/built_a_memory_firewall_for_langgraph_agents/
https://arxiv.org/abs/2601.07004
https://www.alphaxiv.org/abs/2611.41580
https://www.wrightymedia.com/blog/zero-trust-memory-boundaries-as-enterprise-llm-perimeter-defence
https://getlatka.com/companies/letta.com/vs/seekify
https://www.letta.com/blog/memgpt-and-letta/
https://www.cbinsights.com/company/letta
https://https//getlatka.com/companies/letta.com
https://yespress.io/letta
https://dealroom.co/companies/memgpt/
https://techcrunch.com/2024/09/23/letta-one-of-uc-berkeleys-most-anticipated-ai-startups-has-just-come-out-of-stealth/
https://www.startuphub.ai/startups/memgpt
https://www.caplight.com/company/letta
https://www.promptquorum.com/power-local-llm/letta-review
https://www.decodingdiscontinuity.com/p/nvidia-hugging-face-china-open-models
https://www.thefoundernation.com/hugging-face-github-of-ai-strategy-case-study/
https://www.startupriders.com/p/hugging-face-growth-playbook
https://juejin.cn/post/7544553715936739362
https://decrypt.co/295625/emerge-2024-project-year-hugging-face
https://github.com/wandb/wandb
https://github.com/orgs/wandb/repositories
https://www.positioniseverything.net/tools/weights-biases/
https://faun.dev/toolbox/weights-biases/
https://research.contrary.com/report/weights--biases
https://trychroma.com/blog/chroma-joins-replit
https://www.cbinsights.com/company/chroma-6
https://themarketscafe.com/vector-database-chroma-scored-18-million-in-seed-funding-at-a-75-million-valuation-heres-why-its-technology-is-key-to-helping-generative-ai-startups/
https://www.businessinsider.com/vector-database-startup-chroma-raises-seed-funding-generative-artificial-intelligence-2023-4
https://www.youtube.com/watch?v=tec6K0EJ8pE
https://www.langchain.com/blog/announcing-our-10m-seed-round-led-by-benchmark
https://www.langchain.com/blog/three-years-langchain
https://vela.partners/blog/langchain-github-history
https://sequoiacap.com/article/langchain-from-agent-0-to-1-to-agentic-engineering
https://www.blog.langchain.com/series-b/
https://www.ainvest.com/news/supabase-5b-valuation-strategy-proves-vertical-ai-integration-saas-moat-2511/
https://supabase.com/blog/should-i-open-source-my-company
https://www.youtube.com/watch?v=sG5aB79TE44
https://finance.biggo.com/news/dbcfb4eee5c2fe31
https://www.felicis.com/blog/supabase-paul-copplestone-ant-wilson