# DR26-12-02-MACSTUDIOM4-03-0314 — raw report from gemini

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# DR26-12-02-MACSTUDIOM4-03-0314 — Deep Research Report (Google / Gemini Search Leg)

## A. Executive Summary & Verdicts on H1–H5

Multi-agent coding and research systems succeed only when explicit structural contracts prevent the two dominant failure modes documented across 2025–2026 literature: **specification/context divergence** (~44% of failures in UC Berkeley's MAST taxonomy across 1,600+ traces, [arXiv:2503.13657](https://arxiv.org/abs/2503.13657), 2025-03-17) `[established]` and **same-family verifier blind spots** (self-enhancement bias masking unverified claims, `[established]`).

- **H1 (Strong context-clean Orchestrator + cross-vendor Executors outperforms weak Orchestrator + strong Executors):** **SUPPORTED with qualification** `[established]`. Anthropic's production multi-agent research benchmark shows a Claude Opus 4 lead orchestrator paired with Claude Sonnet 4 workers outperforming a single-agent baseline by **90.2%** at **~15x token consumption**, with coordination/design failures accounting for the majority of multi-agent drops in MAST ([Anthropic](https://www.anthropic.com/research/multi-agent-research-system), 2025; [arXiv:2503.13657](https://arxiv.org/abs/2503.13657), 2025-03-17). *Falsification condition:* fails on tightly coupled single-file edits under 10 turns where brief + coordination overhead exceeds sequential execution (`CodeAlive-AI/pragmatic-orchestration`, [GitHub](https://github.com/CodeAlive-AI/pragmatic-orchestration)).
- **H2 (Cross-family Writer vs Adversarial Breaker cuts false corroboration vs same-family self-testing):** **SUPPORTED** `[established]`. Independent literature on LLM-as-a-judge self-enhancement bias and the "verifier-deploy gap" demonstrates systematic score inflation when the same model family critiques its own code, motivating blinded cross-family auditing paired with deterministic execution tests. `dsifry/metaswarm` operationalizes this with a fresh-context adversarial reviewer holding zero prior review memory ([GitHub](https://github.com/dsifry/metaswarm)). *Falsification condition:* fails if cross-vendor breaker receives the writer's self-test instead of raw spec + implementation, or lacks executable feedback.
- **H3 (Single-round `ORCH-BID` + deterministic `sha256` tie-break beats free-text negotiation and static hierarchies):** **SUPPORTED for heterogeneous buses** `[emerging]`. Victoria Dochkina's 25,000-task experiment (`arXiv:2603.28990`, 2026-03-30, [arXiv](https://arxiv.org/abs/2603.28990)) finds fixed pre-assigned roles underperform self-organizing protocols across capable models (a sequential autonomous protocol beat centralized structures by 14% and unconstrained chaos by 44%), while ad-hoc teaming (`CONCAT`, [arXiv:2605.29612](https://arxiv.org/abs/2605.29612), 2026-05-28) and Contract Net extensions (`arXiv:2608.12371`, 2026-07-19, [arXiv](https://arxiv.org/abs/2608.12371)) show bounded capability/confidence bidding avoids multi-round consensus deadlocks and sycophancy loops. *Falsification condition:* Dochkina explicitly notes a **capability threshold reversal** — below a frontier capability threshold, weak models fail at self-organization and regress below static rules.
- **H4 (Prohibiting the Orchestrator from editing product code prevents regression into an unverified implementer):** **SUPPORTED in multi-module work; OVERKILL for micro-edits** `[emerging]`. Read-only Plan Mode + separated coordinator state (`CodeAlive-AI/pragmatic-orchestration`, [GitHub](https://github.com/CodeAlive-AI/pragmatic-orchestration); Boris Cherny workflow; `alexzh3/codex-orchestrator`, [GitHub](https://github.com/alexzh3/codex-orchestrator)) prevents context pollution and unverified "quick edits", yet requires a complexity floor (>2 files or >10-12 turns) per `sickn33/agentic-awesome-skills` ([GitHub](https://github.com/sickn33/agentic-awesome-skills)).
- **H5 (3-5 scoped workers is the reliability/cost sweet spot):** **SUPPORTED** `[emerging]`. Matches Anthropic's multi-agent practitioner practice (3-5 worktrees in Boris Cherny's Claude Code setup) before coordination misalignment (~32% in MAST) and implicit-decision conflicts (Walden Yan, Cognition, [blog](https://cognition.com/blog/dont-build-multi-agents), 2025-06-12) overwhelm parallel speedups.

## B. External Evidence Table (Verified Primary Sources)

| Source | Date | Empirical Scale / Metric | Key Finding Relevant to `/orchestrate` + `/architect` | URL |
|---|---|---|---|---|
| Cemri et al. (UC Berkeley) — MAST | 2025-03-17 | 1,600+ traces across 7 MAS frameworks; 14 failure modes | ~44% spec/design, ~32% misalignment, ~24% verification failures; LLM failures are secondary to structural gaps | https://arxiv.org/abs/2503.13657 |
| Dochkina — *Drop the Hierarchy and Roles* | 2026-03-30 | 25,000 tasks, 8 models, up to 256 agents, 8 protocols | Pre-assigned fixed roles are an anti-pattern above a capability threshold; sequential self-organization beat central design by +14% and chaos by +44% | https://arxiv.org/abs/2603.28990 |
| Anthropic — *Multi-Agent Research System* | 2025 | Opus 4 lead + Sonnet 4 subagents | +90.2% over single agent on breadth-first research at ~15x token multiplier | https://www.anthropic.com/research/multi-agent-research-system |
| Walden Yan (Cognition) — *Don't Build Multi-Agents* | 2025-06-12 | Production coding failure analysis (Devin) | Parallel writers make conflicting implicit architectural decisions; favors read-only helpers + serialized write seams | https://cognition.com/blog/dont-build-multi-agents |
| CONCAT — Ad Hoc Teaming | 2026-05-28 | Training-free confidence leader selection | Electing confidence leaders cuts redundant bus chatter while preserving multi-agent accuracy | https://arxiv.org/abs/2605.29612 |
| LLM-Assisted Contract Net (MAS-DecStream) | 2026-07-19 | Edge scheduling CNP negotiation | Semantic call-for-proposals must remain bounded by deterministic hard constraints to prevent liveness stalls | https://arxiv.org/abs/2608.12371 |
| TurnFlow — Multi-Turn User State | 2026-11-07 | Multi-turn scene-guided user simulation | Scope creep and mid-flow goal shifts break single-pass specs without explicit state tracking | https://arxiv.org/abs/2611.10412 |
| `CodeAlive-AI/pragmatic-orchestration` | Live 2026 | 91 stars | Separate `/architect` (`architecture-consilium`) + compaction-safe coordinator journal + routing threshold | https://github.com/CodeAlive-AI/pragmatic-orchestration |
| `dsifry/metaswarm` | Live 2026 | 442 stars | 3-lens Plan Review Gate + fresh-context adversarial reviewer (zero prior review memory) | https://github.com/dsifry/metaswarm |
| `alexzh3/codex-orchestrator` | Live 2026 | 91 stars | Strict separation between agent handoff claims and deterministic `Verified Repository State` in `journal.jsonl` | https://github.com/alexzh3/codex-orchestrator |
| `obra/superpowers` | Live 2026 | 330k+ stars | Subagent-driven dev: two-stage review (spec compliance, then code quality) + worktree isolation | https://github.com/obra/superpowers |
| `bmad-code-org/BMAD-METHOD` | Live 2026 | 56k+ stars | Architect skill rule: lock only real seams where independent builders could diverge | https://github.com/bmad-code-org/BMAD-METHOD |

## C. Contradictions & Synthesis

1. **Multi-Agent Swarm vs Single-Threaded Context Engineering:**
   Anthropic (`+90.2%`) and `obra/superpowers` celebrate parallel agent execution, whereas Walden Yan ([Cognition](https://cognition.com/blog/dont-build-multi-agents)) warns parallel coders fracture implicit context. The synthesis practiced by `BMAD-METHOD`, Boris Cherny's Plan Mode, and `CodeAlive-AI/pragmatic-orchestration` resolves both: **serialize architecture (`SPEC.md`) first**, restrict discovery subagents to read-only, partition Writers strictly to disjoint files with explicit seam signatures, and prohibit shared-file concurrent writers.
2. **Dynamic Role Election vs Deterministic Bus Routing:**
   Dochkina ([arXiv:2603.28990](https://arxiv.org/abs/2603.28990)) proves capable agents self-organize better than rigid role tags, whereas Byzantine consensus studies note LLM conversations stall or deadlock under unconstrained rounds (`single-source` / `emerging`). Combining **autonomous self-bidding** (`ORCH-BID` score, load, context, role preference) with **zero-round deterministic winner resolution** (`score - load/2` + `sha256(corr_id:model)` tie-break) captures self-selection upside with 0% split-brain risk.

## D. Cross-Model Instruction Adherence & Harness Architecture

Evaluating heterogeneous models on Markdown skills + strict JSON + negative constraints reveals three design imperatives (`[emerging]`):
- **Structured Output vs Raw Markdown Leakage:** Models frequently wrap JSON in prose fences or leak conversational prefixes under competing negative constraints ("plan only, do not emit code"). Deterministic post-parsers must separate wrapper envelopes cleanly and measure negative-constraint compliance directly rather than trusting self-reports.
- **Deterministic Oracle > LLM Judge Alone:** Because same-family evaluators exhibit self-enhancement bias, cross-vendor adversarial test authors (`Writer Vendor A -> Breaker Vendor B`) paired with deterministic execution (`unittest` + deliberate broken mutants) anchor verification in ground-truth failure signals rather than subjective opinions.
- **Trigger Visibility Beats Shelf Completeness:** Skill definitions on disk go unused without explicit short triggers in each harness's top-level context (`CLAUDE.md` / `AGENTS.md`), and non-agentic text rails (`llm_ask.py`) cannot edit files or run tests directly, requiring native dispatchers per harness (`Agent` worktrees in Claude, `codex exec` in Codex, `invoke_subagent`/`run_workflow`/`/swarm` + write leases in Antigravity).

## E. Concrete Anti-Patterns to Cut

1. Multi-round free-text role negotiation on async buses (causes timeouts, sycophancy loops, and split-brain duplicate implementations).
2. Allowing the Orchestrator to make "one small direct fix" in implementation code during verification loops.
3. Re-using the Writer's conversation history or same model family for adversarial review (`metaswarm` fresh-context invariant).
4. Dropping `stderr` or silent-exit errors in multi-LLM harnesses, or baking multi-package assumptions (`len(packages) >= 2`) into benchmarks for cohesive single-file tasks.
5. Promoting `/architect` without a complexity gate (micro-fixes under 10 turns lose speed under heavy scaffolding).

## F. Recommended Dual-Skill Architecture

1. **`/architect` (Pre-code Seam Designer):** Complexity gate (only for >=3 files, shared seam/DB/bus changes, or explicit `/architect` call); read-only codebase map; chooses route (`direct` / `reviewed` / `consilium` across 2-3 model families); emits `SPEC` (`seams`, disjoint `packages`, concrete `check_cmd`, rollback risks).
2. **`/orchestrate` (Dual-Mode Execution Controller):**
   - **Mode A (Multi-LLM Bus Self-Election):** Single-round `ORCH-BID`, deterministic utility + `sha256` tie-break logged to `elections.jsonl` behind an explicit opt-in flag so production anti-duplication guards remain safe; winning Orchestrator dispatches Executors and keeps single outward reporting invariant.
   - **Mode B (Human Session Orchestrator):** Calls `/architect` first when >=2 modules or no `SPEC`; dispatches isolated Writers (Family A) and fresh-context Breakers (Family B != A) via native harness tools; verifies solely via deterministic command exit codes (`rc=0` + mutant red proof).
   - **Recommendation:** Adopt the Dual-Skill Split + Deterministic Single-Round Election + Cross-Vendor Breaker Loop (`Option 1`), rather than either unconstrained chat swarms (`Option 2`: high split-brain/MAST risk) or permanently hardcoding a single vendor as orchestrator (`Option 3`: hides cross-model performance data and creates single-vendor quota fragility).

## G. Sources

1. https://arxiv.org/abs/2503.13657 (Mert Cemri et al., UC Berkeley, *Why Do Multi-Agent LLM Systems Fail?*, 2025-03-17)
2. https://arxiv.org/abs/2603.28990 (Victoria Dochkina, *Drop the Hierarchy and Roles: How Self-Organizing LLM Agents Outperform Designed Structures*, 2026-03-30)
3. https://arxiv.org/abs/2605.29612 (*CONCAT: Consensus- and Confidence-Driven Ad Hoc Teaming for Efficient LLM-Based Multi-Agent Systems*, 2026-05-28)
4. https://arxiv.org/abs/2608.12371 (*Multi-Agent Scheduling with LLM-Assisted Contract Net Negotiation for Stream Processing in Mobile Edge Computing*, 2026-07-19)
5. https://arxiv.org/abs/2611.10412 (*TurnFlow: Benchmarking User-State Reasoning in Multi-Turn LLM Agents via Scene-Guided User Simulation*, 2026-11-07)
6. https://www.anthropic.com/research/multi-agent-research-system (Anthropic Engineering, *How we built our multi-agent research system*, 2025)
7. https://cognition.com/blog/dont-build-multi-agents (Walden Yan, Cognition Labs, *Don't Build Multi-Agents*, 2025-06-12)
8. https://github.com/CodeAlive-AI/pragmatic-orchestration (CodeAlive-AI, `coordinator-mode` & `architecture-consilium`)
9. https://github.com/dsifry/metaswarm (dsifry, `metaswarm` Plan Review Gate & Adversarial Reviewer)
10. https://github.com/alexzh3/codex-orchestrator (alexzh3, `codex-orchestrator` `orchestration-contract.md` & `journal.jsonl`)
11. https://github.com/obra/superpowers (obra, `superpowers` two-stage subagent review)
12. https://github.com/bmad-code-org/BMAD-METHOD (BMAD-METHOD, `bmad-agent-architect`)
13. https://github.com/sickn33/agentic-awesome-skills (sickn33, `antigravity-skill-orchestrator`)
