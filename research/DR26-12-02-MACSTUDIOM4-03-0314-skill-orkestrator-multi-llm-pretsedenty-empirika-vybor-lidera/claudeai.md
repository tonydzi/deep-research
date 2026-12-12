# DR26-12-02-MACSTUDIOM4-03-0314 — raw report from claudeai

> Unedited output of one model. Our reconciled synthesis is the page one level up.

Антон, исследование готово, но **ни один файл не записан**: на запись не было разрешения. Не сохранились отчёт (`projects/orchestrator-architect-dr-20261202/REPORT.md`) и журнал RECALL (`.shared/recall/ef16dfee-….jsonl`), поэтому правило о журнале RECALL пока не выполнено. Если разрешишь запись, сохраню оба. Ниже полный отчёт, по-английски, как в запросе.

Как проверял: 26 поисковых запросов и 7 прочтений страниц-первоисточников, все загрузились. Плюс наш замер `projects/cross-review-eval-20261201/REPORT.md`. Остальные источники памяти (сессии, волт, почта, браузер, YouTube) пропустил: ты дал свою выжимку и просил не искать заново.

---

# DR26-12-02-MACSTUDIOM4-03-0314: /orchestrate + /architect

## A. Executive summary and verdicts

The evidence favours **one strong agent that owns decisions, with writes either serialized or strictly split by file**. Extra models are worth paying for in **fresh-context review and deterministic test execution**, not in negotiation.

H3 is the weakest hypothesis. No bid formula prevents split-brain on a bus that only syncs eventually. Two things do: one place where the decision is written atomically, and fencing tokens (a number that only grows) checked on every side effect.

**H1: a strong, clean-context Orchestrator beats a weak Orchestrator with strong Executors.** Directionally corroborated; the stated mechanism is unproven `[emerging]`.

- **Weak primary fails.** Cognition's "smart friend" setup did not work with a weaker primary model: "SWE 1.5 was not good enough at being the primary model" ([Cognition, 2026-04-22](https://cognition.com/blog/multi-agents-working)) `[single-source]`.
- **Structure helps weak models.** "Strong models self-organize effectively, while models below a capability threshold still benefit from rigid structure" ([arXiv 2603.28990, 2026-03-30](https://arxiv.org/abs/2603.28990)) `[single-source, preprint]`.
- **A central orchestrator contains errors.** Independent agents amplified errors 17.2×; with a central orchestrator the figure was 4.4× ([Google Research, 2026-01-28](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)).
- **Anthropic's +90.2% used a stronger lead.** Opus 4 led weaker Sonnet 4 subagents ([Anthropic, 2025-06-13](https://www.anthropic.com/engineering/multi-agent-research-system)).
- **Weak point: the "68%" figure.** It is our own sum of MAST failure modes. The paper text I read gives per-mode rates (system-design modes add up to about 44%) but no category totals ([MAST v3](https://arxiv.org/html/2503.13657v3); I read about 40k of 160k characters).
- **Better prompts are not the fix.** In MAST, better role specs alone gave only +9.4% for ChatDev.
- **Falsification:** run a 2×2 test (strong or weak orchestrator × strong or weak executor) at equal token budget. H1 is false if weak-orchestrator/strong-executor matches or beats strong-orchestrator/weak-executor on hidden tests across at least 3 seeds.

**H2: Writer and Breaker from different families reduce false-corroboration bugs.** Partially corroborated `[emerging]`. A fresh context does most of the work; switching family helps only at the panel level and is mixed up with reviewer strength.

- *For — family bias.* GPT-4o and Claude 3.5 Sonnet rate their own outputs and their own family's outputs higher ([arXiv 2508.06709](https://arxiv.org/abs/2508.06709)). A same-family lift of 3.4–8.4 pp was measured across four open model families ([arXiv 2609.17857](https://arxiv.org/abs/2609.17857)).
- *For — models miss their own errors.* Across 14 models, a 64.5% "blind spot": they fix errors from outside but not the same errors in their own output ([arXiv 2507.02778](https://arxiv.org/abs/2507.02778)).
- *For — coverage.* In one case study, 56.5% of 154 defects were found by exactly one model. Adding a second provider raised coverage from 33.6% to 57.1% ([Zenodo, 2026-06-03](https://zenodo.org/records/20519585)) `[single-source, low-authority]`.
- *Against — top-tier reviewers.* A top-tier reviewer from another model was **not significantly different** in F1 from the same model reviewing in a fresh session. One fresh review plus one cross-model review beat two fresh same-model reviews (56.7% vs 42.7% of errors found), but the author says "model difference and reviewer capability are not separated" ([arXiv 2610.01471](https://arxiv.org/abs/2610.01471)).
- *Against — our own eval.*
  - All reviewers caught 10/10 wrong fixes, same family or not.
  - Codex raised false alarms on 6/10 of Claude's correct fixes; Claude raised 0/20.
  - The tasks were too easy to separate reviewers, and there was one run.
- **Falsification:** on multi-file tasks with planted defects, H2 is false if a same-family fresh-context reviewer matches cross-family recall at the same number of calls, with no more false positives.

**H3: single-round ORCH-BID eliminates split-brain and deadlock.** Half right. It beats free-text negotiation `[emerging]`, but "eliminates split-brain" is **false** `[established]`.

- **Why it fails on our bus.** On a Syncthing-style bus, two agents can close the timeout window holding *different* sets of bids, and each computes itself as the winner. The sha256 tie-break only works when everyone sees the same set.
- **The standard fix.** A lease that issues fencing tokens, and a resource that rejects requests carrying an older token. Locks without fencing are only good for avoiding duplicate work, not for correctness ([Kleppmann, 2016](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)) `[search-snippet only]`.
- **Cursor's experience with equal agents** ([Cursor, 2026-01-14](https://cursor.com/blog/scaling-agents)):
  - Agents "would hold locks for too long, or forget to release them entirely".
  - Twenty agents slowed to "the effective throughput of two or three".
  - Optimistic concurrency was "simpler and more robust", but without a hierarchy agents "became risk-averse".
- **Claude Code's agent teams** lock task claims with a file lock, and the lead "cannot be transferred" ([docs](https://code.claude.com/docs/en/agent-teams)).
- **Free-text negotiation is worse.**
  - In debate, agents "shift from correct to incorrect answers in response to peer reasoning" ([arXiv 2509.05396](https://arxiv.org/abs/2509.05396)).
  - Teams compromise between expert and non-expert views and lose up to 41.1% against their best member ([arXiv 2602.01011, ICML 2026](https://arxiv.org/abs/2602.01011)).
- **The self-reported `score` is a weak input.** An LLM scoring itself in the bid is uncalibrated and easy to game `[speculative; no source found]`.
- **Falsification:** a chaos test with 0–30 s bus delay and dropped messages, over at least 200 rounds. H3 holds only if no round accepts side effects from two orchestrators. My prediction: the bid design fails; lease plus fencing passes.

**H4: hard ban on the Orchestrator editing code.** Corroborated, with one change `[emerging]`.

- **Separate author and checker.**
  - This follows from the blind-spot result above.
  - Cursor's workers "don't coordinate with other workers or worry about the big picture".
  - Cognition's coding and review agents work best when they "do not share any context beforehand".
- **Counterpoint.** In Cognition's working pattern the *main* agent writes and the helpers only read and review. Forcing delegation of a three-line fix adds a whole brief-and-review cycle.
- **The change.** Keep the ban, but give the session a legal exit: small sequential work (under about 10–12 turns) leaves orchestrator mode and becomes single-writer mode with one fresh-context Breaker.
- **Enforce by tool permissions, not prose.**
  - Naming the forbidden action can prime it: "Naming a forbidden word can prime the model to produce it".
  - Violations rose from 5% to 44% under pressure ([arXiv 2601.08070](https://arxiv.org/abs/2601.08070); tested on Qwen2.5-7B only).
- **Falsification:** if a permission-locked read-only orchestrator does not let fewer defects escape than one allowed "quick fixes", drop the ban.

**H5: 3–5 workers is the sweet spot.** A sensible default for coding, wrong as a law `[emerging]`.

- **Supporting:**
  - Claude Code's docs say "Start with 3-5 teammates" and warn that "Two teammates editing the same file leads to overwrites".
  - Anthropic notes that "most coding tasks involve fewer truly parallelizable tasks than research".
  - Every multi-agent variant made sequential planning 39–70% worse (Google).
  - Compromise "increases with team size" (2602.01011).
- **Counter-evidence:**
  - Cursor ran hundreds of workers under layered planners.
  - The self-organization study saw no quality loss up to 256 agents (p=0.61, non-coding tasks).
- **The real variable** is how many shared interfaces ("seams") the modules have, not the head count.
- **Falsification:** sweep 1, 2, 3, 5 and 8 writers on tasks with measured seams.

## B. Evidence table

| Source | Date | Numbers | Failure modes |
|---|---|---|---|
| [MAST 2503.13657](https://arxiv.org/abs/2503.13657) | 2025-03 / v3 2025-10, NeurIPS | 1,642 traces, 7 frameworks, 41–86.7% failure, κ=0.88, +9.4% from role specs | isolated fixes are not enough |
| [Anthropic multi-agent](https://www.anthropic.com/engineering/multi-agent-research-system) | 2025-06-13 | +90.2%, about 15× tokens, tokens explain 80% of variance | "spawning 50 subagents for simple queries", duplicated work |
| [Cognition, Don't Build](https://cognition.com/blog/dont-build-multi-agents) | 2025-06-12 | qualitative | "Actions carry implicit decisions" |
| [Cognition, What's Working](https://cognition.com/blog/multi-agents-working) | 2026-04-22 | about 2 bugs per PR, about 58% severe | only one agent writes; reviewer without shared context |
| [Cursor scaling-agents](https://cursor.com/blog/scaling-agents) | 2026-01-14 | 20 agents → speed of 2–3 | stuck locks, risk aversion; integrator role removed |
| [Google/MIT 2512.08296](https://arxiv.org/abs/2512.08296) | 2025-12 / v3 2026-04 | 17.2× vs 4.4×; −39…−70% sequential; +80.8% on decomposable tasks; 87% prediction | extra cost on tool-heavy tasks |
| [Drop the Hierarchy 2603.28990](https://arxiv.org/abs/2603.28990) | 2026-03-30 | +14% over centralized; 44% spread between protocols | works only for strong models |
| [Teams Hold Experts Back 2602.01011](https://arxiv.org/abs/2602.01011) | ICML 2026 | losses up to 41.1% | compromise with weaker members |
| [Cross-Context Review 2603.12123](https://arxiv.org/abs/2603.12123) | 2026-03 / v2 2026-10 | F1 28.6 vs 27.1 vs 23.8 | v2 withdrew significance against two baselines |
| [More Rounds, More Noise 2603.16244](https://arxiv.org/abs/2603.16244) | 2026-03-17 | one round F1 0.376 vs multi-round 0.303; +62% false positives | reviewers drift to critiquing the conversation |
| [Second model 2610.01471](https://arxiv.org/abs/2610.01471) | 2026-10-01 | 900 review sessions, error-set overlap 41.2%, 56.7% vs 42.7% | family and strength confounded |
| [Self-Correction Bench 2507.02778](https://arxiv.org/abs/2507.02778) | COLM 2026 | 64.5% blind spot; "Wait" cuts it by 89.3% | — |
| [Meta ACH 2501.12862](https://arxiv.org/abs/2501.12862) | 2025-01 | 73% of 191 tests accepted | mutants show which tests matter |
| [Vercel AGENTS.md vs skills](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) | 2026-01-27 | skill not invoked in 56%; pass rates 53 / 79 / 100% | sensitive to wording |
| [SkillsBench 2602.12670](https://arxiv.org/abs/2602.12670) | v4 2026-06 | +16.6 pp; skills with ≤3 modules work better | — |
| [Agents Break Rules 2608.12323](https://arxiv.org/abs/2608.12323) | v2 2026-08 | 43.5–89.5% compliance across 12 models | rules stated as advice are dropped |
| [Not Many at Once 2608.12426](https://arxiv.org/abs/2608.12426) | 2026-08-12 | breaks down above 5–6 simultaneous constraints | — |
| [Claude agent teams](https://code.claude.com/docs/en/agent-teams) | live docs | 3–5 teammates; file lock on task claims | lead cannot be transferred |

## C. Contradictions

1. **Anthropic / Superpowers vs Cognition.**
   - Mostly a difference in task type: Anthropic's gains come from wide reading tasks, and it admits coding parallelizes less.
   - Cognition (2026) accepts helpers that read, review or are called for help, as long as only one agent writes.
   - The real disagreement is parallel *Writers*. Cursor shipped hundreds of them, but only because planners split the work and workers could not see each other. Cognition says its concerns "still hold today for parallel-writer swarms".
   - **Resolution:** parallel Writers are allowed only after the Architect has frozen the seams.
2. **Self-organization vs hierarchy.**
   - The winning "Sequential" protocol in the self-organization study is a fixed turn order with free choice of role. That is fixed ordering, not negotiation, and it helps strong models only.
   - Cursor (flat teams became cautious) and Pappu (consensus dilutes the expert) point the same way: **fixed ordering yes, discussion no.**
3. **Cross-family vs fresh context.**
   - Family bias is measured.
   - At equal reviewer strength, a fresh same-model session is statistically no worse.
   - In our eval, the reviewer from the other family added false alarms, not catches.
   - The benefit appears only when you combine reviewers and filter their findings by actually running the code.
4. **Hard ban vs "do it yourself under 10–12 turns".** These fit together once the orchestrator has an explicit exit from the role.

## D. Instruction adherence by vendor

No source compares all six vendors (Claude, GPT, Gemini, Grok, GLM, Mistral) on one coding-skill task `[no source found]`.

- **GPT / Codex.**
  - Each AGENTS.md is injected as a user message, and "the model has been trained to closely adhere to these instructions" ([Codex guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide)).
  - OpenAI warns GPT-5 handles vague or conflicting instructions poorly, and that prompts pushing for thoroughness can backfire ([cheatsheet](https://cdn.openai.com/API/docs/gpt-5-for-coding-cheatsheet.pdf), search snippet only).
  - Cursor found GPT-5.2 the best model for long autonomous work and the best planner.
- **Claude.**
  - Cursor: "Opus 4.5 tends to stop earlier and take shortcuts" `[single-source]`.
  - In our eval Claude was the quiet reviewer (0/20 false alarms) and Codex the strict one (9/20).
  - Claude 4 Sonnet scored below 50% on new kinds of constraints in IFBench ([2507.02833](https://arxiv.org/abs/2507.02833)).
- **Rule phrasing (2608.12323, Table 3, compliance %).** Columns: rule as a command / command with a small fine / rule as information / rule as optional with a large fine.

| Model | Command | + small fine | Information | Optional + large fine |
|---|---:|---:|---:|---:|
| Qwen 3.5 Flash | 100 | 100 | 100 | 100 |
| GPT-OSS-120B | 100 | 100 | 96 | 100 |
| Kimi K2.5 | 100 | 93 | 93 | 71 |
| Mistral Small 3.2 | 96 | 84 | 72 | 100 |
| DeepSeek V3.2 | 100 | 88 | 71 | 79 |
| Grok 4.1 Fast | 100 | 100 | 60 | 68 |
| Gemini 3 Flash | 100 | 34 | 40 | 18 |
| GLM 4.7 Flash | 83 | 62 | 19 | 27 |

  - These are small "Flash"-class models in a purchasing scenario, not coding, and Claude was not tested.
  - **Takeaway:** write hard rules as commands ("MUST", "requires") and never attach a penalty. In the paper's words, "specifying a fine converts a prohibition into a cost-benefit calculation".
- **Gemini.** Keep temperature at 1.0; lowering it can cause looping ([Gemini 3 guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/start/gemini-3-prompting-guide)).
- **Rule budget.** Reliability breaks down above 5–6 simultaneous constraints, so a role card should carry at most 5 hard rules. Everything else goes into tool permissions and output schemas.
- **Skill triggering.**
  - Vercel's skill was not invoked in 56% of cases, which matches our 0/3.
  - The SKILL.md format is shared across 70+ platforms ([Anthropic AAIF post](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)), but each tool looks for skills in different folders.

## E. Recommendations

**Adopt:**
1. **A lease on the hub instead of a bid.**
   - `orch.lease` is written only on the hub, atomically ("create if absent"), and carries an epoch number, a TTL and heartbeats.
   - The candidate order is a deterministic hash over the live agents, filtered by a capability table built from *our evals*, not from LLM self-scores.
   - A new election happens only when the lease expires.
2. **One outbound gateway with fencing.**
   - Every outward action (Telegram/WA send, push, publish) passes through it.
   - It rejects a stale epoch and dedups on `task_id + action_hash`.
   - This is what actually stops double outbound messages, even if split-brain does happen.
3. **The Architect freezes seams before dispatch.**
   - `SPEC.md` holds interfaces, shared types, style decisions and a file-ownership map.
   - Writers get the full spec plus the decision log, never a summary.
   - Parallel Writers only when no file has two owners; otherwise one Writer plus read-only helpers.
4. **One review round in a fresh context, at most two reviewers.**
   - One strong reviewer from the same vendor and one from another family.
   - A finding counts only if it reproduces as a failing test or kills a mutant.
   - No multi-round review loops.
5. **A deterministic Tester as the final judge.** The `red_proof.py` mutant gate, with tests accepted on mutation evidence in the spirit of Meta's ACH.
6. **Restrict the Orchestrator by tools.**
   - Use read-only sandbox / plan mode.
   - The role card says once, positively: "you plan, dispatch and verify; Writers hold write access."
7. **Don't orchestrate small jobs.** Sequential tasks under about 10–12 turns are done by a single writer.
8. **Keep an append-only `journal.jsonl`** that separates `claim` from `verified_state` and records the epoch of each role claim.
9. **A 3-line trigger in AGENTS.md**, worded "explore the project first, then invoke /architect or /orchestrate when …". Skills have at most 3 modules and 5 hard rules.

**Cut:**
- "Agree among yourselves" in multi-round free text.
- LLM self-scores in the bid.
- An integrator agent (Cursor removed theirs).
- Persona bloat.
- Same-session self-review.
- Exit code as proof of delivery.
- Weak models as orchestrator; they can be executors.

## F. Action plan

| Phase | What | Acceptance |
|---|---|---|
| 0 | `orch_lease.py` + outbound gateway with fencing and dedup | Chaos test, 200 rounds: 0 accepted duplicate side effects. Tests written by another vendor and shown to fail on a mutant |
| 1 | `/architect`: SPEC with seams and owners; plan review on feasibility, completeness and scope | No overlapping file owners; injected spec gaps are caught |
| 2 | `/orchestrate` Mode B: read-only orchestrator, worktrees, one fresh-review pair, mutant gate | 2×2 test for H1 and writer-count sweep for H5 on the 25-module bench plus 3 multi-file repos |
| 3 | Mode A: join the bus → try the lease → hash order → log the role claim | Replay of the 001 incident: one implementation, one outbound message |
| 4 | Vendor adapters for Codex, Antigravity, Cursor, GLM, Mistral, Grok, DeepSeek, Qwen, Kimi | Orchestrator write attempts are blocked; skill invoked at least 9/10 times |

**Options:**
- **(1) Leaderless ORCH-BID as designed.** Cheapest, but unsafe when the bus lags.
- **(2) Hub lease + hash order + fencing gateway.** Little code, and correct under bus delay. The hub is a single point; when the lease expires, the next agent in the hash order takes over.
- **(3) Fixed hardcoded leader (like VOICE001_SIX).** Simple, but fails silently when the leader is dead.

**Recommendation: option 2, starting with Phase 0 before writing any skill text.** The duplicate-message failure happens where actions leave the system, not in the prompt.

## G. Sources

All URLs above were found in this session, and the key pages were read directly. The OpenAI cheatsheet and the Kleppmann post are known from search snippets only.

Additional sources:
- [MAST HTML v3](https://arxiv.org/html/2503.13657v3)
- [IFBench 2507.02833](https://arxiv.org/abs/2507.02833)
- [LLM-X Contract-Net-style exchange 2605.11376](https://arxiv.org/abs/2605.11376)
- [Meta ACH blog](https://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/)
- [Byzantine-robust LLM coordination 2507.14928](https://arxiv.org/abs/2507.14928)
- [Agent Contracts 2601.08815](https://arxiv.org/abs/2601.08815)

**Not done:**
- MAST and 2608.12323 were read only partly; the per-category MAST totals are my own sums.
- SkillBuffBench results were not retrieved.
- No study was found of Raft-style leader election among LLM coding agents `[no source found]`.
