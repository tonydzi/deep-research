# DR26-12-04-MACSTUDIOM4-01-0237 — raw report from claudeai

> Unedited output of one model. Our reconciled synthesis is the page one level up.

<!-- DR leg: claudeai (claude.ai Research, 310 sources) · DR26-12-04-MACSTUDIOM4-01-0237 · https://приватный чат · collected 2026-12-04 by Claude@12 via Copy button -->
# Breaker Panels for AI-Written Code: What Others Build and What Measurably Works (Dec 2026)

Your panel's biggest problem is not missing models. A third of runs (36%) never reach quorum, and nobody has measured whether the votes that do arrive are any good. The published evidence says that adding vendor families buys much less independence than you would expect: in Kohli's Apple study (2026), a 9-judge, 7-family panel gave only 2.18 effective independent votes, and the best single judge matched or beat it. So the highest-return work is to (1) make the panel reliably answer, (2) score every judge on planted bugs and clean diffs, and (3) let a NOT_OK block only after a verification step, weighted by each judge's measured accuracy rather than one vote per family.

## TL;DR

- **What others build:** In production, systems that work well rarely use a many-vendor vote. Cursor Bugbot ran 8 parallel passes of one pipeline, kept bugs seen in more than one pass, then ran a validator model. Anthropic's Code Review runs parallel specialised agents and then a verification step. CodeRabbit uses a blend of models plus a "verification agent". Karpathy-style councils do use several vendors, but end in a chairman model, not a quorum gate. What these systems share is "independent passes → dedupe → verify → severity filter", not "N vendors vote".
- **What is measured:** LLM errors are strongly correlated across vendors. Kim et al. (ICML 2025, PMLR v267, 350+ LLMs) found that on HELM, pairs of models agree about 60% of the time when both are wrong, against 1/3 by chance. Kohli (2026) found 9 judges from 7 families gave only 2.18 effective independent votes, and judges 6–9 added just +0.22. Majority voting explains most of the gains attributed to multi-agent debate (Choi et al., NeurIPS 2025). A cross-model code-review study found the reviewer's strength relative to the writer matters more than diversity: GPT-5.5 reviewing Claude Opus 4.7 drafts *cut* pass rate from 91.4% to 82.8%. LLM reviewers also over-flag correct code, and more elaborate "justify and fix" prompts make that worse.
- **What to do:**
  1. Fix rail health and over-dispatch so quorum is met.
  2. Build a seeded-bug + clean-diff calibration harness and compute per-judge TPR/FPR and error correlation.
  3. Require a verifier pass, ideally a failing test or repro, before a NOT_OK blocks.
  4. Replace "3 foreign families" with a calibrated log-odds gate over the 3–5 most accurate, least correlated judges, and escalate only on disagreement.
  5. Neutralise prompt framing.

  Of the parts an open "breaker panel kit" needs, the calibration harness is the one nobody has shipped.

## Key Findings

### 1. Who does multi-model / adversarial review, and how they aggregate

| System | Models/agents | Different vendors? | Aggregation | Published numbers (and status) |
|---|---|---|---|---|
| **Cursor Bugbot (v1)** | 8 parallel bug-finding passes, randomized diff order | No (passes, not vendors) | Bucket similar bugs → majority vote drops bugs found in only one pass → merge → category filter → validator model → dedupe against earlier runs. Later replaced by an agentic loop. | Cursor's "Building a better Bugbot" (Jan 15, 2026): 40 major experiments raised resolution rate from 52% to over 70%; bugs per run 0.4→0.7; resolved bugs per PR roughly 0.2→about 0.5; 2M+ PRs/month. **Vendor-measured** with an AI judge of "fixed at merge". |
| **Anthropic Code Review (Claude Code)** | A "team of agents" in parallel; third parties say 5 | No (Claude only) | Parallel agents → verification step that filters false positives → severity ranking. Never approves PRs. | On large PRs (>1,000 lines), 84% get findings, averaging 7.5 issues; reviews average ~20 min; $15–25 per review. Anthropic's launch statement (Mar 9, 2026) says less than 1% of findings are marked incorrect; a spokesperson told VentureBeat this means an engineer resolved the comment without fixing it. **Vendor-claimed**, internal data. |
| **CodeRabbit** | Blend of models at different stages | Likely (open plus frontier models; no named list) | Context-gathering models → frontier review reasoning → "verification agent that validates each suggestion" | 44% catch rate in Greptile's benchmark; 45.76% in Macroscope's. Both are competitor-run. |
| **Qodo 2.0 / PR-Agent** | Qodo 2.0 (Feb 2026): parallel specialist agents for bugs, security, quality and test coverage. OSS PR-Agent: a single pass. | Not disclosed | Specialist agents → merged review | 60.1% F1 on Qodo's own benchmark (580 injected issues in 100 PRs). **Vendor-run.** |
| **Greptile** | Full-repo index plus reviewer agent | Not disclosed | n/a | 82% catch rate on its own 50-PR benchmark (July 2025). Claims #1 on Martian's online bench (F1 60.8%, precision 76.2%, July 30 2026). But only 23.61% in Macroscope's benchmark, on 72 bugs. **Results conflict across benchmarks.** |
| **Graphite Agent (Diamond)** | Not disclosed | Not disclosed | Tuned for low noise | Claims "<5% negative comment rate" and 3.5% of comments downvoted (**vendor**). Caught 6% in Greptile's benchmark and 18.26% in Macroscope's (**competitor-run**). |
| **Sourcery** | Not disclosed | Not disclosed | Severity threshold via review profiles (Quiet / Balanced / Verbose); thumbs-down feedback filters similar comments | No public precision figures |
| **GitHub Copilot code review** | Single agentic architecture with tool calling | Not disclosed | Stays silent when it has nothing actionable | 60M reviews; 71% surface actionable feedback and 29% stay silent; ~5.1 comments per review; agentic redesign gave +8.1% positive feedback (**vendor-measured**). |
| **karpathy/llm-council** | 4 default council models plus a chairman | Yes (GPT, Gemini, Claude, Grok via OpenRouter) | Anonymised peer ranking → chairman synthesis | No accuracy evaluation. ~27k stars. Author calls it a "Saturday hack". |
| **Multi-agent debate (Du et al., ICML 2024; ChatEval, ICLR 2024)** | 2+ agents, multiple rounds | Usually the same model | Debate, then final answer or vote | Choi et al. (NeurIPS 2025): across 7 benchmarks, majority voting alone accounts for most of the gains; debate is modelled as a martingale that doesn't raise expected correctness. |

**Interpretation.** No commercial leader publishes a cross-vendor quorum gate. Their precision comes from repeated sampling of one strong pipeline, followed by a dedicated verifier. Your design is unusual: veto power for any family, plus a family-count quorum. That design is very sensitive to one miscalibrated vendor, which is exactly the 53% problem.

### 2. LLM-as-judge and panels: what the evidence supports

- **PoLL (Verga et al., Cohere, 2024)** is often quoted as proof that diverse panels win. The panel was Command R, Claude 3 Haiku and GPT-3.5. It had higher Cohen's κ with humans than a GPT-4 judge on KILT QA tasks, and ranked Chatbot Arena systems better (Pearson 0.917 vs 0.817). Per the paper's §4.5, the panel costs $1.25 input / $4.25 output against GPT-4 Turbo's $10 / $30, making the three-model PoLL seven to eight times cheaper than a single GPT-4 judge. Caveat: it compares the panel against a *single large judge* and the *average* judge, not against the best judge, and it is not about code.
- **Correlated errors across vendors are the norm.** Kim et al. (ICML 2025, 350+ LLMs): on HELM, models agree 60% of the time when both are wrong, against a 1/3 random baseline. More accurate models are *more* correlated, even across providers and architectures. Goel et al. ("Great Models Think Alike", ICML 2025): judges score models similar to themselves more highly, and model mistakes converge as capability rises.
- **Diminishing returns from panel size.** Kohli (Apple, arXiv 2605.29800, 2026) tested 9 frontier judges from 7 families on ChaosNLI and RewardBench. The panel gave only 2.18 effective independent voters (1.99 on RewardBench). Panel accuracy fell 8–22 pp short of what independent voting would give. The best single judge matched or beat the panel in every condition. Adding judges 6–9 added only +0.22 effective votes. Dawid-Skene and accuracy-weighted voting closed at most 11% of the gap. One-judge-per-family panels had *lower* n_eff (1.93) than the full panel. **This directly contradicts "more vendor families = more safety".** Caveat: these were classification tasks, not code review.
- **Self-preference bias** (Panickssery, Bowman & Feng, NeurIPS 2024): LLM evaluators recognise their own outputs and favour them. All three models tested exceed 50% accuracy at telling their own outputs apart, and GPT-4 is significantly better at it than the two weaker models; the often-quoted 73.5% figure comes from an alphaXiv summary, not the paper text. Self-recognition and self-preference are linearly correlated. Your "foreign families only" rule is a sound defence against this.
- **Position and verbosity bias** are well documented: Wang et al., "LLMs are not fair evaluators", ACL 2024; Zheng et al., MT-Bench, 2023. They matter less for a single-artifact OK/NOT_OK verdict than for pairwise judging. Diff ordering still matters, which is why Bugbot randomises it.
- **Code-specific: reviewer strength beats diversity.** Xiang et al. (2026, 116 LiveCodeBench hard and medium tasks, static review only):
  - Claude Opus 4.7 reviewing Codex GPT-5.5 drafts raised pass rate from 71.6% to 89.7% (p_BH=.001).
  - GPT-5.5 reviewing Opus drafts dropped it from 91.4% to 82.8% (p_BH=.046), with 13 regressions against 3 fixes.
  - Self-review by Opus changed nothing.
  - A cross-vendor reviewer that is weaker than the writer is actively harmful.
  - Separately, "Bigger Isn't Always Better" (2026) found Haiku 4.5 beat Sonnet 4.6 on Martian's offline set (F1 36.4% vs 27.1%), through higher recall at lower precision. Reviewer "temperament" varies a lot even within one vendor.
- **Calibration and weighting.** The Bayes-optimal weight for a conditionally independent judge is log(a/(1−a)) ("Calibrate, Don't Curate", 2026). That paper also found that post-hoc calibration of the *full* panel usually beats accuracy-ranked pruning. That is in tension with Kohli's "best judge wins". Dependence-aware aggregators (Ising models, Amazon) exist because Dawid-Skene assumes independence, and that assumption fails for LLMs.

### 3. Measuring reviewer recall and false-positive rate with planted bugs

- **Meta ACH (Foster, Harman et al., FSE 2025)**, Meta's mutation-guided LLM test generation, is the best industrial template. Engineers describe a fault class in plain text. Llama 3.1 70B agents generate *few, targeted* mutants and then tests that kill them. An LLM agent detects equivalent mutants. Across 10,795 Android Kotlin classes on 7 platforms, it produced 9,095 mutants and 571 privacy-hardening tests. It builds on TestGen-LLM (FSE 2024). The key principle, "Assured LLM-based SE", is that every output carries checkable guarantees: it builds, it passes, and it kills a mutant no existing test kills.
- **Mutahunter** (codeintegrity-ai/mutahunter): open-source, LLM-generated "context-aware" mutants for many languages via LiteLLM. ~296 stars, AGPL-3.0, last release 1.2.4 (Jan 2025), so activity is low. Its authors cite research that LLM mutants couple better with real faults than PIT/Major mutants (GPT-3.5 at 96.7% vs Major at 91.6% real-bug detectability). That number is **secondhand via a Show HN thread**.
- **Benchmarks you can score a panel against:**
  - **SWR-Bench** (FSE 2026): 1,000 real PRs, split into 500 with review-worthy changes and 500 clean. The clean half is exactly what you need to measure FPR. The best system reached only 19.38% F1. Multi-review aggregation raised F1 by up to 43.67%. 48% of sampled false positives came from missing context.
  - **Martian Code Review Bench**, open source and active (last commits Nov 2026). Offline: 50 PRs from Sentry, Grafana, Cal.com, Discourse and Keycloak, with human-curated golden comments (sources say 136 or 173). Online: 200k+ PRs, where precision means a suggestion matched a later developer fix. Caveat: Martian's authors disclose competing interests.
  - **Qodo PR-Review-Bench**: 580 LLM-injected issues in 100 real PRs. Synthetic, run by the vendor.
  - **Greptile's 50 real bug-fix PRs**: run by the vendor.
- **Results conflict by benchmark.** Greptile is 82% on its own benchmark but 23.6% on Macroscope's. GitHub's ReviewBench reports precision ~88% and recall ~26%, while SWR-Bench reports precision of 2.8–15.4%. The difference comes from how each benchmark defines a false positive (secondary summary). Treat any single vendor number as unreliable and build your own set.

**How to measure your panel (recommended protocol):**
1. Build a calibration set from three sources:
   - (a) LLM mutants of your own recent diffs, ACH/Mutahunter style, with planted line ranges recorded;
   - (b) known real bugs from SWR-Bench or Martian offline PRs;
   - (c) an equal number of **clean** diffs, including already-fixed versions of the bugs.
2. Score each judge on each item:
   - TP = NOT_OK with file:line within ±k lines of the planted site;
   - "lucky NOT_OK" = NOT_OK with wrong evidence, counted as an FP for gating;
   - FP = NOT_OK on a clean diff;
   - FN = OK on a mutant.
3. Report per-judge TPR and FPR with Wilson intervals, and the same for the whole panel under your current rule.
4. Compute pairwise error correlation (φ or CAPA) and the panel's n_eff.
5. Weighting: a NOT_OK vote adds log(TPR/FPR) and an OK vote adds log((1−TPR)/(1−FPR)). Block when the posterior log-odds exceed a threshold chosen for your target FPR. With 200–300 items, this gives usable per-judge estimates.
6. **For the 53%-NOT_OK vendor:** a 53% base rate against 4% for others means one of two things. Either it catches bugs others miss, which shows as high TPR at acceptable FPR, or it over-flags, which shows as high FPR on clean diffs. The Jin & Chen overcorrection results make the second more likely a priori. The clean-diff half of the harness settles it. Either way, the log-odds weighting automatically shrinks its vote if its FPR is high.

### 4. Prompt patterns: what has measured support

- **Separate verifier/filter pass (strong support).** Used by Bugbot (validator model), Anthropic (verification step), CodeRabbit (verification agent) and the open-source rcl ("verified-consensus"). Bugbot's improvements came alongside it. No vendor publishes an ablation, so this is supported by convergent practice rather than a controlled study.
- **Require a failing test or repro (strong in principle).** ACH's assured approach only ships tests that demonstrably kill a mutant. Bugbot's roadmap lists "run code to verify its own bug reports". Static review without execution is where overcorrection lives.
- **Assume-a-bug vs neutral framing (measured, and it cuts both ways).**
  - Jin & Chen (2025–2026): prompts that ask the model to judge, justify *and* propose a fix make LLMs reject correct code more often. On QuixBugs, the false-rejection rate reached 52.5–87.5%.
  - Their "Two-Phase Reflective" and "Behavioral Comparison" prompts reduced misjudgments.
  - In security review ("Measuring and Exploiting Contextual Bias", 2026), apparent FPR on patched code was ≥88% for most models even under neutral framing (Claude 3.5 Haiku: 68.4%). "Bug-free" framing in PR text suppressed detection; under strong bug-free framing GPT-4o-mini found 8 of 247 vulnerabilities. That is an attack surface: commit messages can talk a reviewer out of a NOT_OK.
  - Sycophancy prompts in code-smell detection drove false alignment above 90% (2026).
- **"Decide whether to intervene first".** The cross-model study's regressions came from reviewers rewriting working code. The authors recommend an explicit intervene/don't-intervene decision. This is a suggestion, not tested.
- **Role-specialised lenses.** Used by Qodo 2.0 (bugs, security, quality, tests) and Anthropic (agents per error type). No public ablation isolates the lens effect. **Treat as plausible but unmeasured.**
- **Debate rounds and devil's advocate.** Choi et al. found debate adds little over voting and can corrupt correct initial answers. No code-review-specific evidence favours debate. **Skip.**
- **Repeated sampling with aggregation (measured).** SWR-Bench Multi-Review raised F1 by up to 43.67%, testing both self-aggregation and cross-model aggregation. Bugbot used 8 passes with shuffled diffs.

### 5. Cost, latency and adaptive panels

- **Price points:**
  - PoLL: $1.25 input / $4.25 output against GPT-4 Turbo's $10 / $30, so seven to eight times cheaper than a single GPT-4 judge (Verga et al., §4.5).
  - Anthropic Code Review: $15–25 and ~20 min per review.
  - Cross-model review in Xiang et al.: +$0.25/task and +74 s for Opus reviewing GPT-5.5, about $1.40 per net fix. Self-review by GPT-5.5 cost about $0.95 per net fix.
  - An open-source council tool reports about $0.25 per review (Show HN, anecdotal).
- **Dropping redundant judges.** Kohli's scaling curve flattens after about 5 judges. Leave-one-out analysis shows which judges carry information. Counterpoint: "Calibrate, Don't Curate" finds calibrating everyone beats pruning *when the votes are free*. Your votes are not free: dead rails cost slots and latency.
- **Cascades and escalation.** Trust-or-Escalate (Jung et al., 2025) uses calibrated confidence to decide when to escalate. A 2026 paper, "Sequential Sampling for Binary Classification: Two LLMs are (Almost) All You Need", applies sequential testing in the Wald tradition to LLM ensembles. Its title states its thesis; it was not checked in detail here. Kohli warns that cross-model *disagreement* is itself an unreliable escalation signal when errors are correlated.
- **Health checks and circuit breakers.** We found no published LLM-panel study; this is standard SRE practice. Xiang et al.'s harness is a usable pattern: retry once with a doubled timeout, cap attempts, and log every failure.

### 6. Is there a niche for an open "breaker panel" kit?

| Repo | Traction | What it has | What it lacks vs. kit |
|---|---|---|---|
| karpathy/llm-council | ~27k stars (up from ~23.3k in July 2026); effectively unmaintained | Cross-vendor fan-out, anonymised peer ranking, chairman | Code focus, gate, calibration |
| The-PR-Agent/pr-agent (ex-Qodo) | 16.9k stars on GitHub page (other 2026 sources say 11–12.5k); community-maintained since Apr 2026 | Mature PR integration | Single-pass; no panel, gate or calibration |
| allocator-one/rcl ("review-council") | Stars not retrieved | Anthropic/OpenAI/Google council; `verified-consensus` with `minModels: 2` plus a cheap verification pass | Seeded-bug recall/FPR calibration |
| AltimateAI/claude-consensus | Stars not retrieved | Claude Code `/code-review` with a ~10-vendor panel (incl. Kimi, MiniMax, GLM, Qwen, DeepSeek) | Calibration, measured FPR |
| antonbabenko/deliberation; klitchevo/code-council; aliasocracy/CouncilRouter; scifi-signals/council-of-alignment | Not retrieved | Verdicts and arbiter loops, agreement reports, devil's-advocate presets | Calibration harness; most have no blocking gate |
| haizelabs/verdict | ~350 stars; dormant since ~Nov 2025 | Judge ensembles, debate, verification and pooling primitives (PoLL-capable) | Code review, gate, dataset |
| withmartian/code-review-benchmark | Active (Nov 2026) | Real-bug offline set, online precision/recall, LLM matcher | Reviewer prompt, gate, planted bugs |
| codeintegrity-ai/mutahunter | ~296 stars; last release Jan 2025 | LLM mutant generation | Reviewer scoring, panel |

**Verdict:** The fan-out-and-vote part of the niche is crowded and cheap to copy. A dozen council repos exist, and rcl and claude-consensus already cover your vendor list. What nobody has shipped is the **calibration loop**: mutant generation, clean controls, per-judge TPR/FPR, error-correlation and n_eff reporting, and a log-odds gate fitted to a target FPR. That part is open. It works best as a small, honest tool ("measure your panel before you trust it") that plugs into existing councils and Martian's benchmark, not as yet another council. Expect modest traction: the evaluation-heavy repos (verdict, Mutahunter) sit in the hundreds of stars, while the chat-style council demo reached tens of thousands.

## Findings Table

| Practice | Who | Evidence | Applicable to us? |
|---|---|---|---|
| Repeated passes + majority vote over findings | Cursor Bugbot v1; SWR-Bench Multi-Review | Vendor-measured resolution 52%→70%+; SWR-Bench F1 up to +43.67% (peer-reviewed) | Yes. Run your best 1–2 judges several times with shuffled diffs instead of adding weak vendors. |
| Dedicated verifier pass before posting/blocking | Anthropic, Bugbot, CodeRabbit, rcl | Vendor-claimed (<1% incorrect at Anthropic); no public ablation | Yes. Make "proven NOT_OK" mean "verifier confirmed file:line", ideally with a failing test. |
| Cross-vendor panel (PoLL) | Verga et al. 2024; llm-council; claude-consensus | PoLL beats one large judge on QA; Kohli: n_eff ≈2, best judge ≥ panel | Partly. Keep foreign-family judging against self-preference, but stop treating family count as independence. |
| Accuracy-weighted / log-odds aggregation | Calibrate-Don't-Curate 2026; Dawid-Skene | Bayes-optimal under independence; gains capped by correlation (≤11% of gap) | Yes, after the seeded-bug harness exists. |
| Seeded-bug / mutant calibration | Meta ACH; Mutahunter; Qodo bench | ACH: 9,095 mutants / 571 tests in production | Yes. This is your biggest blind spot. |
| Clean-diff controls for FPR | SWR-Bench (500 clean PRs) | Peer-reviewed benchmark design | Yes. Needed to diagnose the 53% vendor. |
| Neutral framing; strip PR self-description | Contextual-bias paper 2026; Jin & Chen | Measured framing effects on FPR and FNR | Yes. Cheap. |
| Multi-round debate | Du et al.; ChatEval | Choi et al.: vote explains most of the gain | No. |
| Severity thresholds / quiet modes | Sourcery profiles; Graphite; Copilot (silent in 29% of reviews) | Vendor-reported | Yes, for non-blocking comments. |
| Escalation cascades | Trust-or-Escalate; sequential-sampling work | Academic; not code-specific | Yes. Call the expensive judge only on disagreement. |

## Recommendations: Top 5 Improvements, Ranked by Expected Gain

1. **Make the panel answer: fix liveness first (largest immediate gain).** With 36% of runs below quorum, the gate is not working a third of the time.
   - Evict any rail under ~50% success over a rolling window (your 2% and 0% rails) using a circuit breaker, with half-open probes every N hours.
   - Keep 2+ healthy endpoints per family (subscription plus OpenRouter) and fail over within a family before giving up.
   - Over-dispatch: send to quorum + 2 healthy judges and stop when enough valid verdicts arrive.
   - Count only verdicts with parseable file:line evidence toward quorum.
   - Expected effect: below-quorum runs should fall from 36% to low single digits. This is our engineering estimate, not a published figure.
2. **Build the seeded-bug + clean-diff harness and run it weekly.** Use the Section 3 protocol: around 150 LLM mutants of your own diffs, about 50 real bugs from SWR-Bench or Martian offline, and about 150 clean diffs.
   - Output: per-judge TPR/FPR with CIs, panel recall/FPR under the current rule, pairwise error φ and n_eff.
   - This turns every other decision (who to drop, how to weight, the 53% vendor) from opinion into measurement.
   - Re-run whenever a vendor ships a new model, as CodeRabbit says it does before onboarding a new model.
3. **Raise the bar for a blocking NOT_OK.** A NOT_OK should block only after a verifier confirms the cited file:line and the defect. Prefer an executable repro: a failing test, in ACH's "assured" style.
   - Until calibrated, the 53%-NOT_OK vendor should be **advisory**: its NOT_OK blocks only if verified or corroborated by another family.
   - Strip PR titles and commit messages from the judge context, or mark them as untrusted. Use a two-phase prompt: first decide whether there is a defect, then give evidence. This counters measured overcorrection and framing attacks.
4. **Replace "3 foreign families" with a calibrated gate over a smaller, better panel.** After step 2:
   - Keep the 3–5 judges with the best log-odds contribution and the lowest mutual error correlation. Kohli's curve shows little value beyond about 5.
   - Weight votes by log(TPR/FPR), and block when posterior log-odds pass a threshold chosen for your target FPR.
   - Keep a "no self-family" rule against self-preference.
   - Use a cascade: two strong, cheap, uncorrelated judges first, escalating to more judges only when they disagree or confidence is marginal.
   - Watch the writer-strength effect: don't let a judge that is weaker than the code author veto alone (Xiang et al.: GPT-5.5 reviewing Opus regressed 13 of 106 passing tasks).
5. **Add repeated sampling and diff shuffling on your best judges, not more vendors.** Run 2–3 shuffled-order passes of the top judge and keep findings seen in at least 2 passes, as Bugbot and SWR-Bench Multi-Review do.
   - Drop debate rounds and devil's-advocate personas unless your harness shows a gain.
   - Treat role lenses (security, concurrency, tests) as separate verifier-checked passes, and A/B them on the harness, because no public ablation exists.

## Caveats

- **Strength of evidence.** Most commercial numbers are self-reported: Bugbot resolution rate, Anthropic <1%, Graphite <5%, Qodo 60.1% F1, Greptile 82%. Benchmarks run by competitors flip the rankings. Martian is the most independent, but its authors disclose competing interests.
- **Transfer.** The strongest evidence on correlated errors (Kohli; Kim et al.) comes from classification and QA, not code review. The only controlled cross-model code-review study (Xiang et al.) covers one model pair, 116 self-contained tasks, and static review only.
- **Data gaps.** Star counts and last-activity dates were not retrieved for rcl, claude-consensus, deliberation, code-council and the Qodo benchmark org. PR-Agent star counts differ across sources (11k–16.9k). Graphite's and Sourcery's model architectures are not publicly disclosed. Anthropic's "<1% marked incorrect" figure is from its own launch statement (Mar 9, 2026), but the "5 agents" figure comes only from secondary coverage.
- **Diversity is not worthless.** Foreign-family judging still guards against self-preference, and PoLL beat a single large judge. The point is narrower: vendor count is a poor proxy for independence, and a weak or miscalibrated vendor with veto power can lower accuracy.
- **Several key papers are 2026 arXiv preprints and not yet peer-reviewed:** Kohli; Xiang et al.; "Calibrate, Don't Curate"; the contextual-bias study.

## Source URLs (inline citation links extracted from the claude.ai Research artifact, host+path; 63 unique, 40 listed)
https://www.coderabbit.ai/blog/behind-the-curtain-what-it-really-takes-to-bring-a-new-model-online-at-coderabbit
https://aicodereview.cc/tool/pr-agent/
https://macroscope.com/content/ai-code-review-benchmark-best-models
https://www.aicodereviews.io/blog/martians-code-review-bench-the-1-claim-rots-in-months/
https://particula.tech/blog/greptile-vs-coderabbit-vs-qodo-ai-code-review-2026
https://docs.sourcery.ai/Code-Review/Configuration/
https://docs.sourcery.ai/Code-Review/Teaching-Sourcery/
https://daily.dev/posts/60-million-copilot-code-reviews-and-counting-bcqbkzloc
https://www.erol.ca/github-copilot-code-review/
https://github.com/karpathy/llm-council
https://osscharts.com/owner/karpathy/
https://www.semanticscholar.org/paper/Debate-or-Vote:-Which-Yields-Better-Decisions-in-Choi-Zhu/c56be4f1ee454f491470976c3f1dc859e0c668e8
https://arxiv.org/abs/2508.17536
https://www.themoonlight.io/en/review/correlated-errors-in-large-language-models
https://arxiv.org/pdf/2506.07962
https://proceedings.mlr.press/v267/kim25e.html
https://icml.cc/virtual/2025/poster/46528
https://proceedings.mlr.press/v267/goel25b.html
https://arxiv.org/pdf/2607.21656
https://arxiv.org/pdf/2606.15689
https://arxiv.org/html/2605.09702v1
https://arxiv.org/pdf/2605.09702
https://arxiv.org/html/2601.22336
https://www.alphaxiv.org/abs/2501.12862
https://github.com/codeintegrity-ai/mutahunter/releases
https://openresearch.sh/abs/2509.01494
https://github.com/withmartian/code-review-benchmark
https://www.qodo.ai/glossary/what-is-ai-code-review-benchmarks/
https://huggingface.co/datasets/Qodo/PR-Review-Bench/blame/main/README.md
https://www.nihardaily.com/posts/which-ai-code-review-tool-should-you-trust-with-your-prs
https://etelej.com/lab/ai-code-review/evidence/
https://agentpatterns.ai/patterns/anti-patterns/llm-review-overcorrection/
https://github.com/allocator-one/rcl
https://arxiv.org/pdf/2504.16472
https://cursor.com/blog/building-bugbot
https://arxiv.org/pdf/2603.00539v1
https://arxiv.org/pdf/2508.12358
https://arxiv.org/html/2603.18740v4
https://arxiv.org/pdf/2607.10411
