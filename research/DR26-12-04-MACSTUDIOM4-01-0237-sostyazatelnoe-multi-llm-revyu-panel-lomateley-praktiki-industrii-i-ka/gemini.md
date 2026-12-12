# DR26-12-04-MACSTUDIOM4-01-0237 — raw report from gemini

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# DR leg: gemini (Gemini Deep Research) · DR26-12-04-MACSTUDIOM4-01-0237
Collected 2026-12-04 by Claude@12 via Chrome page-text read. ВЫДЕРЖКА: полный отчёт ~67 КБ; здесь дословно резюме, ключевые числа, топ-5 и список источников с URL. Аккаунт с кнопкой Upgrade, лимит Deep Research после этого прогона исчерпан до 04.12 4:36 AM.

# Adversarial Multi-LLM Code Review: Architectures, Empirical Evidence, and Calibration

Production AI code reviewers and 2024–2026 multi-judge research confirm that cross-vendor panels outperform single-model review, but uncalibrated parallel voting, dead slots, and unverified blocking rules break both throughput and trust. Your 30-day node telemetry points to an uncalibrated synchronous fan-out rather than a flaw in the multi-vendor premise. Across commercial systems (GitHub Copilot Code Review, CodeRabbit, Qodo 2.0, Greptile) and adversarial research pipelines (PoLL, VulTrial, Refute-or-Promote), measurable precision and reliability come from five practices: independent parallel candidate generation, deterministic pre-checks and execution proofs before blocking, a single-round defense or refutation pass on contested findings, provider health circuit breakers with hedged routing, and continuous calibration against planted bugs.

Two evidence boundaries: tool-level precision/recall figures mostly trace to vendor posts or Martian benchmark summaries where "valid review comment" is broader than a build-blocking defect; and no widely adopted OSS project yet packages a complete CI "breaker panel" (multi-vendor routing + deterministic proof gate + seeded-bug calibration harness + health-aware quorum gate).

## Key numbers reported (to verify before quoting)
- GitHub Copilot Code Review (Nov 2026 blog): Lite 4× GPT-5.6 Luna with dedup vote; Balanced 3× GPT-6.1 Sol + Astra aggregator; Max 4× Sol + 2× Claude Opus 5.5 + 2× Astra. ReviewBench: Sol + Opus 5.5 raised critical bug detection 61.3% -> 66.2% (+4.9 pp) at ~$3/PR. Vote threshold example: 1 vote = 2 real bugs + 1 FP; threshold 2 = FP removed, both bugs kept; threshold 3 dropped a real bug.
- Graphite Diamond: tuned for 82% fix rate, ~6% catch rate; missed all 4 seeded defects in an independent TypeScript test.
- VulTrial (ICSE 2026): removing the Defender role nearly doubled false positives 154 -> 277; debate rounds 1->2->3 dropped correct findings 96->87->81 and raised FPs 154->173->194.
- Refute-or-Promote (arXiv 2604.19049): adversarial filtering killed ~79% (retrospective) / 83% (prospective, n=30) of false-positive candidates; ten LLM reviewers unanimously endorsed a non-existent OpenSSL bug that one executed test disproved.
- PoLL (Verga 2024): 3-model jury beat a single GPT-4 judge across 6 datasets, >7× cheaper.
- arXiv 2609.12002: unsupervised Dawid-Skene weighting tracked an oracle within 0.5 pp; capability-dependent leniency and agreeableness bias.
- Google Tricorder disabled analyzers above 10% "not useful"; Coverity users ignored alerts above 30% FP.
- Greptile abandoned LLM self-scored confidence as "nearly random"; UncertaiNLP 2026: 18/18 model-strategy pairs overconfident.
- SWR-Bench: missing context caused 48% of sampled false positives. MSR 2026 (3,109 PRs): agent-only reviewed PRs merged 45.2% vs 68.4% human-only.
- Meta ACH: 9,095 mutants, 571 tests, 73% engineer acceptance. Mutahunter 305 stars.
- Assume-a-bug framing boosts recall and drives false positives up; must be paired with a kill filter, not wired directly to a merge gate.

## Top 5 Concrete Improvements (verbatim headings, condensed bodies)
1. **Add provider circuit breakers, evict dead rails, hedge quorum dispatch.** Remove 0%/2% rails; rolling health breaker on 429/5xx/timeouts; hard per-reviewer timeout + soft run budget (deployhq/review-council); dispatch 4–5 healthy families, hedge a backup at half-timeout if <3 responses.
2. **Gate blocking NOT_OK on executed repros or a 1-round Author refutation.** Structured schema + deterministic checks (file:line exists, symbol resolves, linter/tests); a blocking NOT_OK needs a failing test/repro or must survive one defense pass by another family; cap debate at one round; target <5% delivered FP.
3. **Build a 50-case seeded-bug + clean-PR calibration harness.** 25 planted defects (AST mutators or out-of-panel model) + 25 size-matched clean PRs incl. "adversarial negatives"; per-vendor recall, delivered FP, error correlation; re-run monthly and on prompt/model change (FDPR).
4. **Replace equal-weight/unilateral blocking with Dawid-Skene weighting and redundancy pruning.** Estimate each vendor's FP/FN from disagreement; down-weight the 53% vendor; prune slots with >95% agreement with a cheaper sibling.
5. **Tier dispatch by change risk and short-circuit early on clean quorum.** Deterministic checks first; 1–2 models for low-risk diffs; full panel + refutation for auth/payments/concurrency/migrations/business claims; pass immediately when 3 calibrated families return clean OK.

## The Open-Source Niche for a Breaker Panel Kit (verbatim, condensed)
A clear gap exists in late 2026 for an open-source "breaker panel" kit uniting cross-vendor routing, a structured proof/refutation gate, a seeded-bug calibration harness, and a CI quorum gate. General reasoning councils like karpathy/llm-council (27.3k stars, 4.6k forks) popularized the 3-stage parallel-opinion -> anonymized-peer-review -> chairman pattern over OpenRouter, but they target open-ended Q&A without code-diff grounding, deterministic repro gates, or planted-bug calibration. Agentic IDE review skills (deployhq/review-council, ngmeyer/council-review, wan-huiyan/agent-review-panel, the adversarial-review GitHub Action) mostly target interactive Claude Code or Codex sessions rather than automated multi-vendor CI gates. qodo-ai/pr-agent handles PR reviews, Mutahunter handles mutation testing, Martian provides evaluation datasets; only small niche skills hint at unifying adversarial review with executable fault calibration. Packaging a lightweight, model-agnostic CI kit that connects health routing, one-round author refutation, deterministic repro gating, and automated AST-mutated calibration would fill a gap no major repo currently owns.

## Sources (URLs as listed in the report)
https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/
https://imasters.com/news/github-copilot-code-review-now-runs-multiple-ai-agents-in-parallel
https://f4n6.co.uk/security-feed/github-copilot-code-review-adopts-multi-model-agent-strategy/
https://github.blog/changelog/2026-11-17-copilot-code-review-adaptive-effort-secret-detection-and-more/
https://www.coderabbit.ai/blog/pipeline-ai-vs-agentic-ai-for-code-reviews-let-the-model-reason-within-reason
https://www.coderabbit.ai/blog/code-review-needs-independence
https://www.qodo.ai/academy/ai-code-review-tools-comparison-and-benchmarks/
https://www.qodo.ai/blog/qodo-vs-coderabbit/
https://github.com/withmartian/code-review-benchmark
https://composio.dev/content/best-ai-powered-code-review-tools-in-2026
https://www.morphllm.com/comparisons/coderabbit-vs-copilot
https://coderbuds.com/blog/ai-code-review-tools-comparison-2026
https://szkonter.dev/ai-code-review-agents-the-landscape-the-patterns-and-where-it-is-heading/
https://levelop.dev/blog/best-ai-code-review-tools-2026-coderabbit-greptile-qodo-compared
https://blog.logrocket.com/ai-code-review-tools-2026/
https://arxiv.org/abs/2404.18796
https://orq.ai/blog/llm-juries-in-practice
https://arxiv.org/html/2609.12002v1
https://neurips.cc/virtual/2026/178218
https://arxiv.org/abs/2604.19049
https://github.com/martinffx/atelier/blob/main/docs/research/multi-agent-debate.md
https://arxiv.org/html/2606.29270v1
https://arxiv.org/html/2610.35930v1
https://arxiv.org/html/2502.19130
https://neurips.cc/virtual/2025/poster/117644
https://arxiv.org/abs/2509.01494
https://arxiv.org/html/2610.08405v1
https://uncertainlp.github.io/2026/accepted-papers
https://arxiv.org/abs/2501.12862
https://github.com/codeintegrity-ai/mutahunter
https://ssvlab.github.io/lucasccordeiro/talks/fattw2026_slides.pdf
https://www.stingrai.io/blog/acceptable-false-positive-rate-autonomous-pentest-2026
https://www.augmentcode.com/guides/ai-code-review-accuracy
https://futureagi.com/blog/llm-as-judge-best-practices-2026/
https://github.com/karpathy/llm-council
https://github.com/deployhq/review-council
https://github.com/ngmeyer/council-review
https://github.com/wan-huiyan/agent-review-panel
https://github.com/marketplace/actions/adversarial-code-review
