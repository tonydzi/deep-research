# DR26-12-04-MACSTUDIOM4-01-0237 — raw report from chatgpt

> Unedited output of one model. Our reconciled synthesis is the page one level up.

<!-- DR leg: chatgpt (ChatGPT Deep research) · DR26-12-04-MACSTUDIOM4-01-0237 · collected 2026-12-04 by Claude@12 via select-all copy from the report viewer; citations rendered as an annotated source list without URLs -->

Breaker panels for adversarial AI review: what others build, what is measured, and what is worth copying
Executive findings
The strongest finding is that the useful unit is not “number of models that voted NOT_OK”. Mature systems are converging on a pipeline closer to independent candidate generation → evidence gathering → verification/deduplication → calibrated release decision, with multiple models used where they have measured marginal value. GitHub's newly disclosed Copilot review architecture is the clearest production example: its Lite tier runs four GPT-5.6 Luna reviewers with voting; Balanced runs three GPT-6.1 Sol reviewers plus a GPT-6 Astra aggregator; Max runs eight reviewers across GPT-6.1 Sol, Claude Opus 5.5 and GPT-6 Astra, followed by a GPT-6.1 Sol aggregator. GitHub says these configurations were developed with ReviewBench and online experiments covering 1.4 million PRs for Lite/Balanced plus 30,000 internal reviews for Max. The measured progression was Lite 69% precision/57% recall, Balanced 75%/61%, Max 73%/67%, while median cost rose from $0.19 to $1.18 to $7.90 and median latency from about 4 to 4 to 12 minutes. This is unusually direct evidence that more review compute can buy recall, but with sharply diminishing cost efficiency. 

That result also cuts against a simplistic “vendor diversity is always best” rule. GitHub's Balanced configuration is entirely OpenAI-family and beats Lite; Max adds Anthropic diversity and gains another six points of reported recall, but it also spends about 6.7× Balanced's median cost and uses more than twice as many reviewer calls. Because GitHub did not publish an equal-call or equal-dollar ablation isolating vendor diversity, you cannot attribute the Max gain to cross-vendor diversity alone. The defensible conclusion is narrower: heterogeneous reviewers can be useful, but the thing to optimise is marginal error coverage per unit cost/latency, not family count. 

The academic evidence for heterogeneous judge panels is positive but mostly outside code review. Verga et al.'s 2024 Panel of LLM Evaluators (PoLL) used three independently scoring models from different families—Command R, Claude Haiku and GPT-3.5—and pooled their decisions. Across six general evaluation datasets, the panel correlated better with human judgements than GPT-4 and was reported as more than seven times cheaper; it also reduced same-family judging bias. That is useful evidence for heterogeneous evaluation, but it does not establish that a three-vendor code-review jury beats one modern frontier reviewer under equal token, latency or dollar budgets. 

Your current telemetry already identifies a more basic failure mode: availability is being mixed into epistemic quorum. A rail with 0–2% success contributes essentially no review information, yet consumes a nominal panel seat; a run that gets only three responding families has no redundancy left to estimate disagreement. Likewise, a family returning NOT_OK 53% of the time versus roughly 4% elsewhere is not evidence that it is “better at finding bugs” or “too pessimistic”. It is only a different positive-call propensity until you have labelled true positives and false positives. Published LLM-judge work repeatedly finds judge-specific thresholds, prompt sensitivity and systematic biases, making raw positive-call frequency unsuitable as a weight. 

The highest-value change is therefore not another model. It is a private, continuously refreshed calibration harness containing real historical defects, seeded faults and genuinely clean controls. Until that exists, your 3-family quorum is an availability rule masquerading as an accuracy rule.

What production and open-source systems actually do
The table distinguishes simultaneous independent review from products that merely support multiple models or route different tasks to different models. “Undisclosed” means the source does not provide enough information to infer a council architecture.

Practice / system	Who and architecture	Evidence	Applicable to your panel?
Independent reviewers + voting or aggregator	GitHub Copilot code review. Lite: 4× GPT-5.6 Luna + voting. Balanced: 3× GPT-6.1 Sol + GPT-6 Astra aggregator. Max: 4× Sol + 2× Claude Opus 5.5 + 2× Astra, then Sol aggregation. This is verified simultaneous review, not merely model support.	GitHub reports online P/R/F1 of 69/57/62, 75/61/67, 73/67/69 for Lite/Balanced/Max; median cost $0.19/$1.18/$7.90, median latency 3.8/3.9/12.4 min. Its own example explicitly shows that increasing a vote threshold can remove an FP but also lose a TP. Primary vendor production evidence, though recall estimation partly depends on other agents/humans rather than complete ground truth. 
Very high. Closest large-scale analogue. Copy the tiered effort model and measured aggregation, not a fixed 6–10-seat council on every change.
Role-specialised parallel agents	Anthropic Claude Code code-review plugin. Four parallel agents: two policy/CLAUDE.md reviewers, one bug reviewer, one git-history reviewer; issues scored 0–100 and below 80 confidence are suppressed. Same provider/family rather than a vendor-diverse jury.	Public plugin source verifies four agents and confidence filtering. No public precision/recall ablation proving that four agents beat one equal-budget Claude reviewer. 
High. Strong architectural pattern: diversify search lenses, not merely model logos.
Multi-stage routing and verification	CodeRabbit. Uses different models for context collection, reasoning and verification. An OpenAI case study describes repo cloning, history/linters/code graph/issues/conversation enrichment and multi-model analysis. This is pipeline routing; public evidence does not show N independent cross-family verdicts voting on every PR.	CodeRabbit says candidate models are tested on real OSS PRs for coverage, precision/signal-to-noise and latency before deployment; each suggestion passes a verification stage. Vendor claims; no public raw benchmark sufficient to isolate model-panel effects. 
High. Particularly relevant to separating “generate suspicions” from “prove findings”.
Specialists followed by judge/verifier	Qodo 2.0. Public material describes specialist agents for logical errors, best practices, edge cases and cross-file dependencies, merged through verification/deduplication. Number and model families are not publicly specified.	Qodo's own 2026 benchmark used 100 real PRs with 580 injected issues and reports F1 60.1%, recall 56.7%. Useful benchmark design, but vendor-created and vendor-scored, so product-ranking claims need caution. 
High for architecture; moderate for benchmark conclusions.
Multiple models supported, but not a panel	PR-Agent / legacy Qodo PR-Agent. Supports different providers, but its documented design uses roughly one LLM call per /review, /improve, /ask operation.	Public README explicitly distinguishes this low-cost single-call design. 
Useful negative control. “Supports GPT/Claude/Gemini” must not be counted as evidence of multi-model review.
Cross-author-family routing	Greptile model inversion. Greptile generally routes review to a frontier OpenAI or Anthropic model; its experimental inversion feature detects whether Claude or Codex authored a PR and routes review to the other family.	On two sets of 500 PRs each, roughly 1,500 verified high-severity bug comments, reviewed three times by both systems, Greptile reports both reviewers had higher recall on the other model's code: the displayed high-severity recalls span 50.5–62.0%. Ground truth and matching involved vendor-designed heuristics and an LLM judge, so this is interesting vendor evidence rather than independent proof. 
High. Track author-family and test whether “reviewer ≠ author family” improves your held-out recall.
Swarm of narrow hypotheses	Greptile v5. Parallel narrowly scoped agents, each investigating one potential-bug hypothesis.	Greptile reports production A/B median review time falling 5:04 → 2:25 and comments addressed rising 52% → 66% after v5. Attribution to the swarm alone is unclear because this is a product-version A/B rather than a clean architecture ablation. 
High. Supports parallel narrow searches plus central verification rather than 10 identical global prompts.
Three heterogeneous judges for benchmark scoring	IronBee code-review-benchmarks / Martian Code Review Bench. Raw reviewer outputs are scored by the first three judges outside the reviewed model's own family; 2-of-3 establishes a golden match or FP.	21 raw models, 7,980 reviews, 50 real PRs and 173 human-checked golden comments; three repeats. Repo also publishes judge calibration, neutral-prompt controls, FP audits, calls, tokens and cost. Public goldens create leakage risk and incomplete goldens make apparent precision a lower bound. 
Extremely high. This is probably the closest public benchmark implementation to your “foreign-family quorum”, but importantly it uses the quorum to judge benchmark matches, not as proof that a bug exists.
General heterogeneous jury	PoLL, Verga et al. 2024. Three independent disjoint-family judges, pooled by max vote for binary QA and average pooling for preference/ranking settings.	Better human agreement than GPT-4 in the studied datasets, lower family bias, >7× cheaper. General evaluation, not code review; older models; no modern equal-budget code-review baseline. 
Moderate. Supports diversity as a hypothesis worth testing; does not justify a fixed family quorum.
Council + anonymous peer review + chair	Karpathy's llm-council. Default examples include OpenAI, Google, Anthropic and xAI; models answer independently, anonymously review/rank peers, then a chairman synthesises.	Architecture is public and widely visible as an OSS council pattern. It has no code-review-specific seeded-bug calibration or release-gate semantics in the base project. 
Moderate. Useful deliberation UX, weak template for a hard CI gate unless grounded by execution.
Adversarial Optimiser/Sceptic + optional cross-vendor lane	ng/adversarial-review. Mechanical checks run first; Optimiser and Sceptic challenge findings; optional Codex runs as a cross-vendor sidecar, with cross-vendor agreement weighted more strongly.	Public OSS architecture; no sizeable published recall/precision calibration found. 
High conceptually. Especially relevant to “prove or refute each candidate”, but its weights are design choices rather than validated probabilities.
Six-provider adversarial panel	XinyuQu/llm-review. Claude, Cursor, DeepSeek, Gemini, Kimi and MiniMax can run in parallel in panel mode to form a consensus verdict.	Public implementation verifies actual panel mode. I found no published seeded-bug benchmark or credible accuracy calibration for its consensus rule. 
Very close to your current design. Its existence confirms the niche, not that consensus is accurate.
Cross-family refutation per finding	deployhq/review-council. Candidate findings are sent to isolated reviewers from a different family that see the finding and source code, not other agents' opinions; verdicts are UPHELD / REFUTED / INCONCLUSIVE.	Public OSS design explicitly treats lack of proof as inconclusive rather than refutation and keeps dissent. No large public effectiveness benchmark found. 
Very high. Architecturally closer to a defensible blocker than majority voting.
Consensus followed by falsification	mesh-review. Groups similar findings and then asks registered model CLIs to argue against each finding.	Public implementation; no strong public calibration dataset found. 
High. Refute-first verification is more useful than adding another identical “find bugs” vote.

Two absences are important. I found no verified public architecture showing CodeRabbit, Greptile, Graphite or Sourcery simply firing 6–10 unrelated vendor models at every PR and requiring a fixed family quorum. CodeRabbit publicly describes staged multi-model routing and verification; Greptile describes routing/swarm behaviour; Qodo describes specialists plus a judge; Copilot's disclosed large panel is tiered and centrally aggregated. For Graphite and Sourcery, I did not find enough primary architectural disclosure to claim simultaneous independent multi-model review, so they should be treated as architecture unavailable, not silently placed in the “panel” category. 

What the judge and panel evidence actually supports
Diversity helps sometimes; independence matters more than labels
PoLL is the best-known evidence favouring a heterogeneous panel. Its key result is real: three smaller models from different families produced better agreement with human labels than the single GPT-4 judge used as baseline, and reduced same-family scoring bias. But several caveats matter for your application. The tasks were QA and conversational-preference evaluation rather than defect discovery; the models are 2024-era; aggregation was simple pooling; and the paper did not establish that diversity beats a frontier model allocated the same dollar or inference budget. 

The most directly relevant code evidence comes from Greptile's 2026 model-inversion study: GPT reviewed Claude-authored PRs better than Opus did, while Opus reviewed Codex-authored PRs better than GPT did. That gives a plausible mechanism for true complementary errors—models may reproduce the same blind spots in generation and review. However, this is a vendor study, authorship was inferred from repository metadata, bug ground truth was assembled using sentiment/upvotes/git archaeology, and matching used an LLM judge. Treat it as a strong reason to measure cross-family complementarity, not as a universal coefficient you can hard-code. 

Correlation is the central danger. Ten judges are not ten independent measurements when several are descendants of similar training recipes, consume the same diff summary, respond to the same “assume a bug” prompt, or all miss the same requirement because it is absent from context. The empirical question is therefore not “How many families answered?” but “How much additional labelled error does this reviewer uniquely cover after the others have run?” GitHub's production design explicitly calls reviewers “independent, complementary” and tunes concrete configurations rather than assigning equal status to every available provider. 

LLM judges are not neutral sensors
Position bias is well established. A 2025 ACL study ran 15 judge models across MTBench and DevBench, 22 tasks, roughly 40 candidate models and more than 150,000 evaluations; position preference varied by judge and task and was not explainable as random noise. A 2026 rubric-specific study likewise found model-specific preferences for different rubric-option positions and criterion order, with small numbers of order permutations reducing error for strongly biased judges. 

Prompt framing can materially move a judge. PoLL's experiments found GPT-4 judgement agreement changed substantially under small prompt variants; this alone is enough to make a 53%-NOT_OK family versus a 4%-NOT_OK family uninterpretable without labelled calibration. Other ACL work reports leniency and sensitivity to prompt complexity, while 2024 work found superficial features such as fluency and verbosity can affect evaluation and explored calibration/debiasing methods. 

Multi-agent discussion does not automatically remove those biases. A 2025 EMNLP study comparing multi-agent debate with a meta-judge architecture found that debate could amplify position, verbosity, chain-of-thought and bandwagon biases after the first debate round, whereas the meta-judge design was more resistant. That is particularly relevant to breaker panels: letting reviewers read one another's conclusions before they form independent hypotheses can create false consensus rather than independent evidence. 

This aligns with broader multi-agent-debate evidence. The ICML 2024 paper Should we be going MAD? found multi-agent debate did not reliably beat simpler baselines such as self-consistency unless the debate strategy was tuned. The practical implication is to preserve blind first-pass independence, and use a subsequent critic/verifier for specific disputed findings rather than creating several rounds of free-form persuasion. 

A vote and a verified defect are different objects
GitHub's own didactic voting example is unusually useful. With three reviewers, a one-vote threshold found both true bugs but retained one false positive; two votes retained both true bugs and removed the FP; three votes lost one true bug. GitHub therefore supports both voting and a more expensive agentic aggregator capable of inspecting additional code and resolving the disputed claim. The lesson is not that “2-of-3 is optimal”; it is that vote threshold is a precision–recall operating point and must be calibrated empirically. 

For a release gate, the more defensible split is:

Verified defect means the finding has positive evidence sufficient to stand independently of model agreement—for example, a new test that fails on the candidate and passes on the baseline, a deterministic analyser result, a reproducible exception/path, a demonstrably violated schema/contract, or source evidence that establishes a contradiction. This can reasonably block even when only one reviewer discovered it.

Unverified suspicion means a model asserts a plausible defect but cannot demonstrate it. Votes, confidence and family diversity can determine whether to escalate that suspicion to another verifier or a human; they should not transform an unproven claim into proof merely by repetition. This is a proposed policy rather than a published standard, but it matches the verification layers used by CodeRabbit, Qodo and several OSS adversarial-review tools. 

That distinction would directly neutralise your anomalous 53%-NOT_OK vendor: a high-negative-propensity reviewer can remain useful as a high-recall hypothesis generator if its findings survive an independent verifier. There is no reason to let its raw binary verdict carry the same blocking semantics as a reproduced failing test.

How to calibrate a breaker panel
Mutation testing is the right ingredient, but synthetic mutants alone are not enough. Meta's Automated Compliance Hardening system is instructive because it generates targeted, currently undetected mutants rather than indiscriminately mutating syntax. In deployment across 10,795 Android Kotlin classes on seven Meta platforms, ACH generated 9,095 mutants and 571 hardening tests. Its equivalent-mutant detector initially achieved 0.79 precision/0.47 recall, rising to 0.95/0.96 after relatively simple preprocessing; engineers accepted 73% of generated tests in Messenger/WhatsApp test-a-thons. The key transferable idea is: construct faults representing an actual concern, verify that the existing system fails to detect them, then ask whether the new reviewer/test kills them. 

Synthetic-only benchmarks can overstate practical review ability. SWE-PRBench, released in March 2026, uses 350 real PRs with human review feedback across six languages; eight frontier models found only 15–31% of human-flagged issues in the diff-only setting. Surprisingly, every model degraded as progressively more context was added, and a structured ~2,000-token diff-plus-summary representation beat a larger ~2,500-token enriched full-context representation across all eight models. That is strong evidence that “give every judge the whole repo” is not automatically better; context selection itself needs an ablation. 

Public code-review benchmarks are also contaminated by incomplete ground truth. Martian's methodology explicitly notes that a tool can find a valid issue that is absent from the golden set; it therefore discusses human filtering, behaviour-based calibration, held-out production bugs and adversarial validation of apparent false positives. IronBee's implementation similarly warns that public PRs may have appeared in model training and that its golden set cannot contain every real defect. 

A practical internal benchmark should therefore have three code strata, not one:

Stratum	Construction	What it measures	Main failure to control
Historical real defects	Reconstruct the introducing revision before the production bug/revert/hotfix/security fix; preserve the original surrounding repository state.	Ecological recall on defects engineers actually produced and missed.	Public or well-documented bugs may be memorised; use private internal history where possible.
Targeted seeded defects	Inject one verified semantic change into otherwise realistic PRs: wrong boundary, missing auth check, stale cache, incorrect unit, concurrency race, schema mismatch, changed error path, incomplete test oracle, etc. Confirm it changes behaviour.	Controlled recall by category and severity; permits exact denominator.	Unrealistically obvious mutants inflate performance. Exclude compile failures and mutants a linter trivially kills unless that is the category being tested.
Clean controls	Realistic PRs whose relevant behaviours are verified correct, including code intentionally written in suspicious-looking but valid ways.	False-positive and false-block rate.	Assuming “no known bug” equals clean. Controls need independent confirmation or executable invariants.

The clean controls are essential. A benchmark containing only seeded defects rewards the most paranoid judge: a reviewer that says NOT_OK on every PR gets perfect defect recall. Your current 53%-NOT_OK rail could look excellent under such a benchmark even if it destroys CI usability. A balanced benchmark must estimate both sides of the operating curve.

For each finding, store at least: reviewer family/model/version; prompt version; author model if known; availability and failure reason; latency; tokens and cost; OK/NOT_OK; category; severity; file/line; claimed causal mechanism; evidence type; whether a reproduction/test was attempted; whether it succeeded; final human or deterministic adjudication; and whether another reviewer had already found the same issue. This lets you derive operational metrics separately from correctness metrics.

Operational reporting should contain response success rate, quorum attainment, p50/p95 latency, cancellation/timeout rate and cost per completed review. Correctness reporting should contain finding-level precision, defect-level recall, clean-PR false-positive rate, false-block rate, severity-weighted recall and, if reviewers emit probabilities, calibration/Brier or reliability curves. NOT_OK propensity should be shown as a descriptive column but never treated as accuracy.

For ensemble design, calculate each family's marginal contribution rather than only standalone F1. If panel (S) catches 61% of held-out defects and adding Qwen raises it to 62%, Qwen's relevant contribution is the paired +1-point marginal recall on that set—not Qwen's standalone recall. Also calculate pairwise overlap or error correlation by category. A judge with mediocre standalone performance can be valuable if it uniquely finds a class the stronger models miss; a superficially strong judge may be redundant if its misses are almost perfectly correlated with the core reviewer.

Run every benchmark case blind and freeze the candidate artefact, system prompt, context-packing logic and model revision. Repeats are useful because LLM review is stochastic: IronBee runs each review three times and exposes repeat-level data. Use a calibration split for choosing prompt/threshold/weights and a final untouched test split for reporting. Refresh the test set with new private historical bugs and newly generated mutants so repeated prompt engineering does not turn the benchmark into a training set. 

Tests need a different ground truth
For reviewing tests, “did the LLM complain about this test?” is a weak endpoint. Use mutations as executable ground truth. Start with a passing production implementation and test suite; insert a behaviourally meaningful mutant that survives the existing tests; ask the reviewer to identify the coverage/oracle defect and, where possible, propose a test. The strongest success criterion is the proposed test passes on the original implementation and fails on the mutant. Report mutant kill rate, equivalent-mutant rate, false-positive rate on already adequate tests and severity/category. Meta's ACH work is a direct production-scale precedent for this mutation-guided hardening loop. 

This also makes “require a failing test or repro” operationally precise. It should not be mandatory for every architectural or security finding—some defects are impractical to reproduce cheaply—but whenever execution is possible, executable evidence should outrank model consensus.

Business claims need claim-level calibration, not code-review metrics
There is much less direct public evidence for multi-LLM “business claim” breaker panels, so this part should be treated as a proposed extension rather than a demonstrated code-review practice. Create private claim cards with an evidence packet and predetermined truth status: supported, contradicted, insufficient evidence or quantitatively wrong. Include clean true claims, subtle numerical errors, causality-overstated claims, outdated claims, citation mismatches and claims whose truth depends on a missing qualifier.

Require each reviewer to produce the atomic claim, verdict, source/evidence span, calculation where applicable, confidence and a falsification condition. Score factual verdict accuracy, evidence/citation correctness, unsupported-claim recall, clean-claim false-alarm rate and calibration separately. For numeric claims, recompute with deterministic code where possible. For evaluative or strategic claims without an objective truth condition, do not pretend that a 3-family vote creates ground truth; classify them as judgement calls and use the panel for dissent discovery rather than blocking.

This distinction is reinforced by LLM-as-judge research showing systematic position, framing and prior-belief effects. A claim-review panel should therefore randomise irrelevant ordering, keep first-pass reviewers blind to each other, and use explicit evidence rubrics rather than asking a judge which prose “sounds more convincing”. 

Prompting, aggregation and cost: what seems to work
Role specialisation has better support than cloning one generic “find anything wrong” prompt across ten models. Anthropic's public plugin separates repository-rule compliance, obvious bugs and historical context; Qodo describes category specialists; Greptile v5 narrows each agent to a particular hypothesis. These architectures reduce competition between unrelated search objectives inside one context window, although none of the public sources gives a clean equal-budget RCT proving a universal gain from role prompts alone. 

Evidence-seeking prompts are also better supported than pure accusation prompts. Greptile's trace analysis describes GPT's stronger tendency to investigate and gather evidence before reporting, contrasting it with Opus's broader, more speculative review style. CodeRabbit and Qodo both explicitly place verification after candidate generation. Public OSS projects such as Review Council go further by asking a different-family reviewer to produce positive supporting or refuting evidence. These sources support a generate broadly, verify narrowly architecture; they do not provide a universal measured effect size for wording such as “you must provide a failing test”. 

“Assume there is a bug” deserves explicit calibration rather than faith. IronBee's public harness includes a separate neutral-prompt control precisely so framing can be tested under otherwise identical conditions, but I did not find a published aggregate effect from that control that would justify asserting which framing wins. Given the broader evidence that prompt wording can move judge behaviour substantially, run both neutral and adversarial formulations on your own clean+defect benchmark and select the precision–recall operating point you actually want. 

Structured output is operationally useful—file/line, issue category, causal claim, confidence and evidence are far easier to deduplicate and mechanically validate than prose—but public evidence is stronger for reliability and scoring reproducibility than for a direct precision lift. IronBee's benchmark, ReviewBench and Qodo's benchmark all rely on atomic, localised findings precisely because they make matching and adjudication tractable. 

Free-form devil's-advocate debate is the least convincing pattern. Multi-agent debate can amplify bias, and ICML 2024 work found that debate does not reliably beat simpler reasoning ensembles without careful tuning. A narrower refutation pass per candidate is better motivated: the verifier gets the candidate finding plus actual artefact, and its task is to uphold, refute or return inconclusive based on evidence. 

Cost-adaptive review is now a production pattern rather than just a paper idea. GitHub exposes Lite, Balanced, Max and Adaptive review effort; the current production figures show a small F1 gain from Balanced to Max at a large cost/latency increase. That is almost exactly the argument for replacing your constant 6–10-seat panel with risk- and disagreement-triggered escalation. 

Top five changes, ranked by expected gain
First — build the calibration harness before changing quorum. Expected gain: highest, because it converts an unmeasured safety ritual into an optimisable detector. Start with roughly equal conceptual weight across private historical bugs, verified targeted mutations and clean controls; stratify by category/severity and author family. Track per-family precision, recall, false-block rate, availability and marginal ensemble recall. Keep a final hold-out set that prompt/model-selection work cannot touch. This recommendation is strongly supported by the benchmark methodologies now used by GitHub, Meta, Martian/IronBee and Qodo, although no source supplies an effect size for your exact environment. 

Second — remove dead rails from the active panel and make quorum an availability SLO, not a correctness rule. Expected gain: very high operationally and essentially immediate. A 0% or 2% responding seat cannot improve recall on runs where it does not answer. Maintain separate rolling health state per route/model—success rate, p95 latency, malformed-output rate—and select only healthy calibrated reviewers. “Three foreign families answered” may remain an observability target, but whether a finding blocks should depend on evidence and measured accuracy. Commercial systems explicitly route by capability/cost rather than treating every supported model as an equal mandatory seat. 

Third — split detection from blocking: one reviewer may discover, another verifier proves or refutes. Expected gain: very high for precision and false-block reduction. Preserve broad reviewers, including the 53%-NOT_OK one, as candidate generators; then deduplicate candidate findings and send each to an isolated verifier from a different family or to an executable checker. A reproduced failure or deterministic contradiction can block without a vote; an unsupported suspicion should require corroboration/escalation rather than becoming true through quorum. This closely follows the verification architecture disclosed by GitHub, CodeRabbit, Qodo and OSS Review Council. 

Fourth — replace generic duplicate reviewers with complementary lenses and measure each lens's marginal yield. Expected gain: medium-to-high, especially on heterogeneous failures. A practical initial set is: behavioural correctness/contracts; tests/oracles; security/trust boundaries; concurrency/state/cache; and requirements/business-rule consistency. Do not permanently bind one vendor to one role until calibration shows that pairing is superior. Keep initial reviews independent; after candidates exist, use a verifier rather than multi-round persuasion. Anthropic, Qodo and Greptile all use specialised parallel work, and Greptile's author-family results make complementary blind spots plausible. 

Fifth — introduce adaptive escalation and early stopping. Expected gain: high cost/latency efficiency after sufficient calibration, but dangerous to deploy before the first four changes. A routine low-risk diff might start with two or three calibrated complementary reviewers; escalate when they disagree, find a high-severity candidate, encounter an unfamiliar component, cannot produce evidence, or when the change was generated by the same family as a core reviewer. High-risk release/security paths can jump directly to the expensive tier. Stop calling additional models when the held-out calibration data says their expected marginal defect yield no longer justifies the cost. GitHub's current production tiers provide unusually concrete evidence for this trade-off: Max buys higher reported recall, but at roughly $7.90 median cost and 12.4 minutes median latency versus Balanced's $1.18 and 3.9 minutes. 

A reasonable first decision rule after calibration would therefore look conceptually like this: mechanical proof > independent verification > calibrated corroboration > raw vote count. Do not start with sophisticated learned weighting; collect labels first. Once you have enough held-out cases, compare flat 3-of-N voting against per-family weighted aggregation and routing using paired bootstrap confidence intervals and category-level error matrices. Only retain weights that generalise to the untouched test split.

Is there an open “breaker panel” niche?
Yes, but the niche is narrower than “another LLM council”. Generic councils are already common. Karpathy's llm-council fans a query across several frontier families, anonymises peer review and lets a chairman synthesise. Several 2026 code-specific projects now implement more directly relevant patterns: llm-review exposes six-provider panel review; ng/adversarial-review adds Optimiser/Sceptic roles and an optional cross-vendor Codex lane; review-council independently refutes findings with a different family; mesh-review performs consensus clustering followed by adversarial falsification; and other recent repositories expose cross-model PR councils or deterministic verdict logic. 

What I did not find in the searched public projects is a prominent kit that cleanly combines all of the following: vendor-neutral independent reviewers; robust route-health/quorum telemetry; private seeded-bug and clean-control calibration; historical-bug replay; per-family precision/recall and marginal ensemble contribution; cross-family verifier isolation; executable proof as a first-class verdict type; and a CI gate whose threshold is generated from those calibration results rather than chosen heuristically. That is a meaningful differentiation, but it is an observation about the surveyed public landscape, not evidence of unmet commercial demand.

There is also a useful adjacent precedent in IronBee's benchmark repository. It publishes model calls, prompts, three-family judge voting, costs, repeats, neutral-prompt controls, judge calibration and FP auditing. It is essentially a measurement harness, not a CI breaker. Combining that methodological transparency with the operational workflow of the adversarial-review repositories would make a more defensible open project than simply packaging a 3-of-6 NOT_OK script. 

The strongest open-source positioning would therefore be something like “calibrated adversarial review gate”, with four separable components: a provider adapter layer; a labelled breaker-bench generator/replayer; a verifier that distinguishes reproduced/verified/inconclusive findings; and a policy engine that produces an auditable gate from measured reviewer performance. The key output should not be “six AIs agree”. It should be “this release policy had X recall and Y clean-change false-block rate on the untouched calibration set, these reviewers supplied unique coverage, and this particular blocker has this reproducible evidence.”

That is also where your current 30-day dataset becomes useful. It already provides the operational half of a publishable baseline—428 runs, route availability, quorum attainment and extreme NOT_OK-propensity variation. Add labelled seeded/historical/clean cases, and you can answer the question nearly every public council project currently leaves open: does adding another judge actually catch additional real defects, or merely add votes, cost and latency?

Primary sources and evidence quality
Verga et al., “Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models”, 29 April 2024. Primary research/preprint. Three-family PoLL; higher human correlation than GPT-4 and reported >7× lower cost across the studied general-evaluation settings. Not code-review-specific. 

Shi et al., “Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge”, IJCNLP-AACL 2025. Peer-reviewed ACL publication. Fifteen judges, >150,000 evaluation instances; establishes judge/task-specific position bias. 

Ma et al., “Judging with Many Minds…”, Findings of EMNLP 2025. Peer-reviewed ACL publication. Finds multi-agent debate can amplify several judge biases; meta-judge architecture is more resistant. 

Xu et al., “Am I More Pointwise or Pairwise? Revealing Position Bias in Rubric-Based LLM-as-a-Judge”, Findings of EMNLP 2026. Peer-reviewed ACL publication. Demonstrates model-specific rubric/criterion-order effects and mitigation by limited order permutation. 

GitHub, “More agents, fewer blind spots: Inside GitHub Copilot code review”, late 2026. Primary vendor production disclosure. Publishes reviewer counts/models, aggregation designs, large online experiment population, P/R/F1, cost and latency. Strongest current production evidence here, but metrics and experiments are GitHub's own. 

GitHub ReviewBench, 2026. Public benchmark methodology/repository. Real-world PR corpus with human-reviewed golden findings and explicit TP/FP definitions. Ground-truth completeness remains a general limitation of review benchmarks. 

Kumar, “SWE-PRBench: Benchmarking AI Code Review Quality Against Pull Request Feedback”, 27 March 2026. Research preprint. 350 PRs; eight frontier models found 15–31% of human review issues in diff-only configuration; additional context degraded all eight in reported experiments. 

Meta/UCL, “Mutation-Guided LLM-based Test Generation at Meta”, FSE 2025. Industry research paper. 10,795 Kotlin classes, 9,095 mutants, 571 generated tests; demonstrates targeted mutation-guided hardening at production scale. 

Martian Code Review Bench methodology, 2026. Public benchmark methodology. Explicitly discusses incomplete gold sets, behavioural/human filtering, held-out production bugs and adversarial validation. 

IronBee code-review-benchmarks, 2026. Public reproducible OSS benchmark. 21 models, 7,980 reviews, 50 PRs, 173 human-checked goldens, three outside-family judges, three repeats, prompt controls and FP audits. Strong methodological analogue; public-data leakage and incomplete goldens are acknowledged limitations. 

Greptile, “Models are worse at reviewing their own code”, 21 July 2026. Vendor research. Two 500-PR datasets, roughly 1,500 high-severity bug comments, three review repeats; reports cross-author-family recall advantage. Valuable but not independently replicated. 

Greptile v5 changelog, July 2026. Vendor production A/B claim: narrower parallel agents accompanied by median latency 5:04→2:25 and addressed-comment rate 52%→66%. Architecture and product changes are not fully isolated experimentally. 

Anthropic claude-code code-review plugin, 2026. Primary OSS source. Four role-specialised parallel agents with confidence filtering at 80. Architecture is verifiable; comparative accuracy effect is not published. 

CodeRabbit, “What It Takes to Bring a New Model Online”, 5 December 2025, plus OpenAI CodeRabbit case study. Primary/vendor sources. Verify staged multi-model routing, model evaluation on review metrics and suggestion verification; do not disclose a fixed cross-vendor jury or sufficient raw data for independent accuracy claims. 

Qodo Code Review Benchmark / Qodo 2.0, 2026. Vendor benchmark: 100 real PR bases with 580 injected issues; reported F1 60.1% and recall 56.7%; specialist-agent architecture with verification/deduplication. Useful design reference, but product-comparison results are vendor-generated. 

Qodo PR-Agent public repository. Primary OSS evidence that provider breadth is not the same as simultaneous panel use; its core review operation is deliberately a low-call design. 

Karpathy llm-council, 2025–2026. Primary OSS reference for heterogeneous independent answers, anonymous peer review and chairman synthesis; not calibrated as a code-release gate. 

ng/adversarial-review, XinyuQu/llm-review, deployhq/review-council, mesh-review, 2026. Primary OSS examples of cross-vendor adversarial review, parallel consensus, isolated refutation and falsification gates respectively. They establish that the design niche exists; I found no large validated defect-recall/false-block studies for these repositories. 

## Source URLs (listed by ChatGPT on request in the same chat, 04.12 04:08 local; query strings stripped)
https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/
https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review
https://arxiv.org/abs/2404.18796
https://aclanthology.org/2025.ijcnlp-long.18/
https://aclanthology.org/2025.gem-1.33/
https://github.com/anthropics/claude-code/blob/main/plugins/code-review/README.md
https://openai.com/index/coderabbit/
https://www.coderabbit.ai/blog/behind-the-curtain-what-it-really-takes-to-bring-a-new-model-online-at-coderabbit
https://www.qodo.ai/blog/how-we-built-a-real-world-benchmark-for-ai-code-review/
https://www.qodo.ai/blog/qodo-outperforms-claude-in-code-review-benchmark/
https://github.com/The-PR-Agent/pr-agent/blob/main/README.md
https://www.greptile.com/blog/model-inversion
https://www.greptile.com/changelog
https://github.com/ironbee-ai/code-review-benchmarks
https://github.com/karpathy/llm-council
https://github.com/ng/adversarial-review
https://github.com/XinyuQu/llm-review
https://github.com/deployhq/review-council
https://github.com/M00C1FER/mesh-review
https://www.qodo.ai/glossary/what-is-agentic-code-review/
https://aclanthology.org/2026.findings-emnlp.1444/
https://aclanthology.org/2024.ccl-1.101/
https://aclanthology.org/2025.findings-emnlp.941/
https://proceedings.mlr.press/v235/smit24a.html
https://discovery.ucl.ac.uk/id/eprint/10218052/
https://arxiv.org/abs/2603.26130
https://github.com/withmartian/code-review-benchmark/blob/main/methodology/full.md
https://aclanthology.org/2026.findings-acl.2087/
https://github.com/review-bench/ReviewBench
https://www.qodo.ai/blog/Introducing-qodo-2.0-agentic-code-review/
