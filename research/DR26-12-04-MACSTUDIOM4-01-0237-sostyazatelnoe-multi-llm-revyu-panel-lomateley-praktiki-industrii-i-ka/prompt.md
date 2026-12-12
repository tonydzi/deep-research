# DR26-12-04-MACSTUDIOM4-01-0237 — the exact prompt sent to every model

# DR26-12-04-MACSTUDIOM4-01-0237 — Панель ломателей: как другие строят состязательное мульти-LLM ревью и как его калибровать

Deep Research: how do others build "breaker panels" (adversarial multi-LLM review of AI-written code, tests and business claims), and what measurably works?

Context (our system): every build/retro runs a panel of 6-10 LLMs from different vendors (Codex/GPT, GLM, Claude, Gemini, Grok, Mistral, DeepSeek, Qwen, MiniMax, Kimi) via subscriptions or OpenRouter. Each returns VERDICT OK/NOT_OK + file:line evidence; a proven NOT_OK blocks; quorum = 3 foreign families. Our 30-day measurement on one node: 428 panel runs, median 3 families answered, 36% of runs below quorum; one vendor says NOT_OK 53% of the time, another 4%; dead rails (Grok 2%, Muse 0% success) still occupy slots; nobody measured whether the panel actually catches planted bugs.

Research questions (cite sources, prefer 2024-2026, papers + public engineering repos/blogs):
1. Who does multi-model or adversarial code review in production or OSS (e.g. CodeRabbit, Qodo/PR-Agent, Greptile, Graphite Diamond, Sourcery, Copilot review, Anthropic/OpenAI internal red-teaming, SWE-agent reviewers, "LLM council", Karpathy's llm-council, multi-agent debate papers)? How many models, how are verdicts aggregated?
2. Evidence on LLM-as-judge / panel-of-judges (PoLL, Verga et al. 2024), self-preference bias, position/verbosity bias, calibration; does diversity of vendors beat one strong model?
3. Mutation testing / seeded-bug benchmarks to MEASURE a reviewer's recall and false-positive rate (Meta's mutation-guided LLM test generation, Mutahunter, etc.). How do people calibrate a reviewer panel?
4. Prompt patterns that raise reviewer precision: role-specialised lenses (security/concurrency/test-strength), "produce a failing test or repro", "assume a bug exists" vs neutral framing, structured outputs, devil's advocate, debate rounds.
5. Cost/latency: how to drop dead or redundant judges; adaptive panels (stop early on agreement), weighting judges by measured accuracy.
6. Open-sourcing: is there a public niche for an open "breaker panel" kit (prompt + seeded-bug calibration harness + quorum gate)? Similar repos and their traction.
Output: findings table (practice | who | evidence | applicable to us?), top 5 concrete improvements ranked by expected gain, and sources list.
