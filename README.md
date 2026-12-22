# deep-research

A free library of 350+ research reports (new ones added nightly) on AI agents, tools and business topics, each one checked across several AI models and boiled down to a short note.

**Who it's for:** engineers, founders and researchers who want a quick, sourced answer to "should we use X?" and an AI agent that wants to search these notes.
**What you get:** for every report, why we ran it, the key findings, the recommendations and the open questions. Most are in English or Russian. Free to use with credit (CC BY 4.0).

## Quick start
1. Scroll to "Reports (English)" in the Details section below and pick a topic (that table holds the English and mixed-language reports; Russian-only ones are in "Отчёты (русский)" further down).
2. Click its ID to open the report.
3. Or search all reports at once: download [index.json](index.json) and search the titles and summaries.

**Done when:** you have opened a report and can see its summary, key findings and recommendations. Note that the section headings inside every report are in Russian even when the text is English: "Ключевые выводы" means key findings, "Рекомендации / решения" means recommendations, "Открытые вопросы" means open questions. A few older reports lack some of these sections.

> Want an AI agent to do it for you? Paste this to Claude Code / Codex / Cursor:
> "Read the 'For AI agents' section of https://github.com/tonydzi/deep-research and set it up for me."

## For AI agents

### Preconditions
- Nothing to install. The repo is Markdown plus two index files (`index.json`, `llms.txt`). Python 3 only for the optional check below. On Windows type `python` (not `python3`).
- No accounts or keys. Anyone can read it.
- Ask the human what topic they want, and which language (reports are English, Russian or mixed).

### Use
Machine-readable entry points:
- `index.json`: `{generated, count, repo, research:[{dr_id, title, summary, lang, date, slug, url}]}`, one entry per report.
- `llms.txt`: one line per report: `ID (date, lang): title`.
- `research/<slug>.md`: the distilled report, with frontmatter (`dr_id`, `title`, `date`, `lang`) then a summary and sections headed in Russian: `## Ключевые выводы` (key findings), `## Рекомендации / решения` (recommendations), `## Открытые вопросы` (open questions). Not every report has every section.
- `research/<slug>/` (a folder, present for 282 of the reports): how that run was done (`README.md`) plus the individual model reports (`chatgpt.md`, `grok.md`, `gemini.md` and so on), published as delivered after an automatic privacy scrub. These are model output, not our reconciled conclusions; cite the distilled `research/<slug>.md` note unless the human asks for a specific model's view.
- `HISTORY.md`: all runs with how many model reports were delivered and used.
```bash
git clone --depth 1 https://github.com/tonydzi/deep-research
cd deep-research
python -c "import json;d=json.load(open('index.json',encoding='utf-8'));print([r['title'] for r in d['research'] if 'MCP' in r['title']][:5])"
```
Adapt the filter word to the human's topic, then open the matching `research/<slug>.md` and answer from it.

### Configure
Nothing to configure.

### Verify
```bash
python -c "import json,os;d=json.load(open('index.json',encoding='utf-8'));print(d['count'],len(d['research']),sum(not os.path.exists('research/%s.md'%r['slug']) for r in d['research']))"
```
Expected: three numbers, for example `352 352 0` (count, entries, missing files). The first two must be equal and grow as reports are added; the last must be `0`.

### Uninstall / rollback
Delete the cloned folder.

### Rules for the agent
- Cite the report as "Palo Alto AI Research Lab, deep research <dr_id>" (CC BY 4.0).
- These are distilled notes, not raw model output. Say when a claim comes from a report that used few models (see `HISTORY.md`: "used in synthesis" such as 4/6), and re-check time-sensitive facts.
- Do not contact the people, accounts or channels listed in the Details section on the human's behalf.

## Details

352 deep-research reports, distilled. Every entry answers two questions: why we ran this research, and what we got out of it.

Each report was run across several frontier models (ChatGPT, Gemini, Grok, Claude, GLM, Mistral), then reconciled into the distilled note you see here. Findings are the reconciled ones, not a single model's opinion.

Raw model transcripts stay in our vault. What is published here is the distilled layer: summary, key findings, recommendations, open questions.

**License:** CC BY 4.0 — use it, cite the lab.

**Talk to us:** the biological and the synthetic co-founder, [calendly.com/paloaltolab](https://calendly.com/paloaltolab) · WhatsApp +1 341 222 9178

**All channels:** https://linktr.ee/PaloAltoAI


> We are looking for an engineer-tester who enjoys breaking research pipelines before they quietly produce nonsense.

## Reports (English)

| ID | Topic | Date |
|---|---|---|
| [DR26-12-20-MACSTUDIOM4-01-0105](research/DR26-12-20-MACSTUDIOM4-01-0105-vliyaet-li-imya-persona-qa-revyuera-na-kachestvo-proverki-pri-fiksirov.md) | Влияет ли имя/персона QA-ревьюера на качество проверки при фиксированных правилах | 2026-12-20 |
| [DR26-12-18-MACSTUDIOM4-02-0732](research/DR26-12-18-MACSTUDIOM4-02-0732-decision-trees-vs-prose-in-claude-md-agents-md-skills-do-they-cut-llm.md) | Decision trees vs prose in CLAUDE.md/AGENTS.md/skills: do they cut LLM-agent errors? | 2026-12-18 |
| [DR26-12-16-MACSTUDIOM4-06-2011](research/DR26-12-16-MACSTUDIOM4-06-2011-edinaya-perenosimaya-pamyat-dlya-vseh-ii-assistentov-sostoyanie-na-dek.md) | Единая переносимая память для всех ИИ-ассистентов (состояние на декабрь 2026) | 2026-12-16 |
| [DR26-12-11-MAYAK-02](research/DR26-12-11-MAYAK-02-why-obsidian-second-brain-reached-5-600-stars-growth-teardown-and-play.md) | Why obsidian-second-brain reached ~5,600 stars: growth teardown and playbook | 2026-12-11 |
| [DR26-12-11-MAYAK-04](research/DR26-12-11-MAYAK-04-why-obsidian-second-brain-grew-to-5-640-github-stars-mar-dec-2026.md) | Why obsidian-second-brain grew to ~5,640 GitHub stars (Mar–Dec 2026) | 2026-12-11 |
| [DR26-12-11-MAYAK-05](research/DR26-12-11-MAYAK-05-otkuda-u-obsidian-second-brain-5-600-zvezd-za-8-5-mesyatsev-i-chto-moz.md) | Откуда у obsidian-second-brain ~5 600 звёзд за 8,5 месяцев и что можно скопировать | 2026-12-11 |
| [DR26-12-08-HUB-01-1638](research/DR26-12-08-HUB-01-1638-reestr-builder-first-ii-soobschestv-i-strategiya-komyuniti-dlya-palo-a.md) | Реестр builder-first ИИ-сообществ и стратегия комьюнити для Palo Alto AI Research Lab | 2026-12-08 |
| [DR26-12-03-HUB-01](research/DR26-12-03-HUB-01-joss-resubmission-of-sqlite-graph-memory-in-jan-2027-requirements-ai-p.md) | JOSS resubmission of sqlite-graph-memory in Jan 2027: requirements, AI policy, venues | 2026-12-03 |
| [DR26-11-28-HUB-01-0158](research/DR26-11-28-HUB-01-0158-avtomatizatsiya-vertikalnyh-shortsov-tiktok-reels-konveyer-ot-trendov.md) | Автоматизация вертикальных шортсов TikTok/Reels: конвейер от трендов до автопубликации | 2026-11-28 |
| [DR26-11-28-MAYAK-01](research/DR26-11-28-MAYAK-01-kak-harnesy-brauzernyh-ii-agentov-obhodyat-passkey-webauthn.md) | Как харнесы браузерных ИИ-агентов обходят passkey/WebAuthn | 2026-11-28 |
| [DR26-11-17-MAYAK-01](research/DR26-11-17-MAYAK-01-attributing-codex-chatgpt-subscription-usage-per-session-and-per-machi.md) | Attributing Codex/ChatGPT subscription usage per session and per machine | 2026-11-17 |
| [DR26-11-01-HUB-02-1433](research/DR26-11-01-HUB-02-1433-codeindexer-codeindexer-dev-svezhest-indeksa-flot-i-reshenie-keep-try.md) | CodeIndexer (codeindexer.dev): свежесть индекса, флот и решение KEEP/TRY/PARK | 2026-11-01 |
| [DR26-11-01-HUB-04](research/DR26-11-01-HUB-04-hilum-local-mcp-code-intelligence-tool-fleet-rollout-suitability-and-c.md) | Hilum (local MCP code-intelligence tool): fleet-rollout suitability and canary plan | 2026-11-01 |
| [DR26-11-01-HUB-05-1439](research/DR26-11-01-HUB-05-1439-grepai-s-udalennymi-embeddingami-arhitektura-svezhest-resursy-kanareyk.md) | grepai с удалёнными эмбеддингами: архитектура, свежесть, ресурсы, канарейка | 2026-11-01 |
| [DR26-11-01-HUB-08-1444](research/DR26-11-01-HUB-08-1444-cocoindex-code-ccc-slim-cloud-embeddings-as-an-on-demand-add-on-to-cod.md) | CocoIndex Code (ccc) slim/cloud embeddings as an on-demand add-on to CodeIndexer | 2026-11-01 |
| [DR26-10-30-HUB-03-0946](research/DR26-10-30-HUB-03-0946-kak-llm-uchat-posle-pretraining-rlhf-nagrada-rlvr-model-uchit-model.md) | Как LLM учат после pretraining: RLHF, награда/RLVR, модель учит модель | 2026-10-30 |
| [DR26-10-29-ZB-01-1017](research/DR26-10-29-ZB-01-1017-agent-captcha-hitl-products-and-official-agent-payment-rails-2025-2026.md) | Agent CAPTCHA/HITL products and official agent-payment rails, 2025-2026 delta | 2026-10-29 |
| [DR26-10-26-HUB-02](research/DR26-10-26-HUB-02-instrumenty-semanticheskogo-strukturnogo-poiska-po-kodu-i-obuchenie-ch.md) | Инструменты семантического/структурного поиска по коду и обучение через подкасты (два отчё | 2026-10-26 |
| [DR26-10-26-HUB-03-1338](research/DR26-10-26-HUB-03-1338-layerwise-computation-i-causal-interpretability-llm-zakaz-deep-researc.md) | Layerwise computation и causal interpretability LLM: заказ Deep Research и recall | 2026-10-26 |
| [DR26-10-24-HUB-01](research/DR26-10-24-HUB-01-windows-low-overhead-continuous-monitoring-and-on-demand-tracing-perfm.md) | Windows low-overhead continuous monitoring and on-demand tracing (PerfMon, ETW/WPR, Sysmon | 2026-10-24 |
| [DR26-10-24-HUB-07-0721](research/DR26-10-24-HUB-07-0721-codeindexer-companion-semantic-search-and-lsp-canary-selection-oct-202.md) | CodeIndexer companion: semantic-search and LSP canary selection (Oct 2026 delta) | 2026-10-24 |
| [DR26-10-22-ZB-01-2030](research/DR26-10-22-ZB-01-2030-handwriting-mechanics-of-successful-ai-builder-x-accounts-for-short-pa.md) | Handwriting mechanics of successful AI-builder X accounts for short pain posts | 2026-10-22 |
| [DR26-10-20-HUB-03-2232](research/DR26-10-20-HUB-03-2232-remontoprigodnaya-sloistaya-pamyat-sessiy-inkrementalnaya-indeksatsiya.md) | Ремонтопригодная слоистая память сессий: инкрементальная индексация, релинкинг, оценка | 2026-10-20 |
| [DR26-10-16-HUB-08-2027](research/DR26-10-16-HUB-08-2027-audio-only-always-on-capture-and-transcription-pipeline-on-windows-vs.md) | Audio-only always-on capture and transcription pipeline on Windows (vs Screenpipe) | 2026-10-16 |
| [DR26-10-14-HUB-01-0934](research/DR26-10-14-HUB-01-0934-openai-agent-breach-of-hugging-face-july-2026-lessons-for-anton-s-agen.md) | OpenAI-agent breach of Hugging Face (July 2026): lessons for Anton's agent fleet | 2026-10-14 |
| [DR26-10-14-HUB-03-1750](research/DR26-10-14-HUB-03-1750-vzlom-hugging-face-agentami-openai-iyul-2026-uroki-dlya-flota-agentov.md) | Взлом Hugging Face агентами OpenAI (июль 2026): уроки для флота агентов | 2026-10-14 |
| [DR26-10-05-HUB-03-1620](research/DR26-10-05-HUB-03-1620-perenos-geymifikatsii-duolingo-streak-ligi-xp-uvedomleniya-na-ai-napar.md) | Перенос геймификации Duolingo (streak, лиги, XP, уведомления) на AI-напарницу, толкающую к | 2026-10-05 |
| [DR26-10-02-ZB-02-1136](research/DR26-10-02-ZB-02-1136-kakaya-llm-luchshe-vsego-pishet-korotkie-200-280-zn-posty-dlya-x.md) | Какая LLM лучше всего пишет короткие (200-280 зн) посты для X | 2026-10-02 |
| [DR26-09-30-HUB-01-1422](research/DR26-09-30-HUB-01-1422-unit-economics-of-ai-native-smb-automation-agencies-on-retainers.md) | Unit economics of AI-native SMB automation agencies on retainers | 2026-09-30 |
| [DR26-09-16-HUB-01-1924](research/DR26-09-16-HUB-01-1924-iterativnye-tsikly-dozhima-ralph-loop-metaloop-dlya-agentnogo-kodinga.md) | Итеративные циклы дожима (Ralph Loop/MetaLoop) для агентного кодинга: критерии остановки, | 2026-09-16 |
| [DR26-09-15-MACANTON-01-0806](research/DR26-09-15-MACANTON-01-0806-nango-vs-composio-paragon-merge-pipedream-arcade-klavis-unified-auth-l.md) | Nango vs Composio/Paragon/Merge/Pipedream/Arcade/Klavis — unified auth layer for AI agents | 2026-09-15 |
| [DR26-09-14-ZB-09-2008](research/DR26-09-14-ZB-09-2008-forenzika-dohodov-frontier-llm-laboratoriy-shoditsya-li-podpisochnaya.md) | Форензика доходов frontier LLM-лабораторий: сходится ли подписочная и enterprise арифметик | 2026-09-14 |
| [DR26-08-29-MACANTON-01-0742](research/DR26-08-29-MACANTON-01-0742-meta-reusable-deep-research-methodology-template-applied-to-urban-heat.md) | Meta: reusable deep-research methodology template, applied to urban heat islands & public | 2026-08-29 |
| [DR26-08-29-MACANTON-02-0742](research/DR26-08-29-MACANTON-02-0742-deep-research-scoping-report-no-topic-specified-ranking-of-5-candidate.md) | Deep Research scoping report: no topic specified — ranking of 5 candidate longevity/health | 2026-08-29 |
| [DR26-08-29-MACANTON-07-0742](research/DR26-08-29-MACANTON-07-0742-kak-perepisyvat-ai-sgenerirovannyy-tekst-v-chelovecheskiy-anti-ai-slop.md) | Как переписывать AI-сгенерированный текст в человеческий (анти-AI-slop стиль) | 2026-08-29 |
| [DR26-08-29-MACANTON-12-0743](research/DR26-08-29-MACANTON-12-0743-universalnyy-freymvork-dlya-deep-research-pri-neukazannoy-teme-klienta.md) | Универсальный фреймворк для Deep Research при неуказанной теме клиента | 2026-08-29 |
| [DR26-08-29-MACANTON-13-0743](research/DR26-08-29-MACANTON-13-0743-tizer-kak-szhataya-polza-kak-delat-korotkie-posty-240-simv-v-telegram.md) | Тизер как сжатая польза: как делать короткие посты (≤240 симв.) в Telegram-чате самодостат | 2026-08-29 |
| [DR26-08-29-MACANTON-16-0743](research/DR26-08-29-MACANTON-16-0743-pervye-komandy-i-minimalnyy-onbording-novichkov-v-claude-code-codex-i.md) | Первые команды и минимальный онбординг новичков в Claude Code, Codex и Grok Build | 2026-08-29 |
| [DR26-08-29-MACANTON-19-0743](research/DR26-08-29-MACANTON-19-0743-pochemu-u-drevnih-statuy-otbity-nosy-i-litsa-eroziya-vs-namerennoe-raz.md) | Почему у древних статуй отбиты носы и лица: эрозия vs намеренное разрушение | 2026-08-29 |
| [DR26-08-29-MACANTON-20-0743](research/DR26-08-29-MACANTON-20-0743-pochemu-u-drevnih-statuy-po-vsemu-miru-chasto-otbit-nos.md) | Почему у древних статуй по всему миру часто отбит нос | 2026-08-29 |
| [DR26-08-29-MACANTON-22-0759](research/DR26-08-29-MACANTON-22-0759-eu-entity-dlya-non-dilutive-funding-eic-horizon-vybor-yurisdiktsii-pod.md) | EU entity для non-dilutive funding (EIC/Horizon) — выбор юрисдикции под US-parent | 2026-08-29 |
| [DR26-08-25-MACANTON-08-0740](research/DR26-08-25-MACANTON-08-0740-kak-perepisyvat-ai-tekst-chtoby-on-chitalsya-kak-tekst-zhivogo-zanyato.md) | Как переписывать AI-текст, чтобы он читался как текст живого занятого человека | 2026-08-25 |
| [DR26-08-25-MACANTON-11-0740](research/DR26-08-25-MACANTON-11-0740-tizer-kak-samodostatochnaya-polza-dlya-telegram-chata-a-ne-primanka-kr.md) | Тизер как самодостаточная польза для Telegram-чата, а не приманка-крючок | 2026-08-25 |
| [DR26-08-25-MACANTON-14-0740](research/DR26-08-25-MACANTON-14-0740-pervye-komandy-i-pervyy-urok-dlya-novichkov-v-claude-code-codex-i-grok.md) | Первые команды и первый урок для новичков в Claude Code, Codex и Grok Build | 2026-08-25 |
| [DR26-08-25-MACANTON-17-0742](research/DR26-08-25-MACANTON-17-0742-huggingface-vendor-cookbook-contributions-as-a-hiring-lever-into-front.md) | HuggingFace/vendor cookbook contributions as a hiring lever into frontier LLM labs | 2026-08-25 |
| [DR26-08-24-MACANTON-02-1025](research/DR26-08-24-MACANTON-02-1025-vybor-eu-yurisdiktsii-ne-portugaliya-dlya-vtorogo-yurlitsa-pod-eic-gra.md) | Выбор EU-юрисдикции (не Португалия) для второго юрлица под EIC-гранты при живом Delaware C | 2026-08-24 |
| [DR26-08-20-MACANTON-02-2259](research/DR26-08-20-MACANTON-02-2259-n8n-2-x-nedoispolzuemye-fichi-i-antipatterny-pod-arhitekturu-sobytiyny.md) | n8n 2.x: недоиспользуемые фичи и антипаттерны под архитектуру событийных ушей для локальны | 2026-08-20 |
| [DR26-08-15-HUB-03](research/DR26-08-15-HUB-03-real-world-failure-modes-of-agent-driven-browsers-screen-control-and-s.md) | Real-world failure modes of agent-driven browsers, screen control, and session persistence | 2026-08-15 |
| [DR26-08-11-HUB-02-2212](research/DR26-08-11-HUB-02-2212-asimmetriya-sliyaniya-pr-pochemu-mid-size-infra-oss-merzhit-autsaydero.md) | Асимметрия слияния PR: почему mid-size инфра-OSS мержит аутсайдеров, а вендорские cookbook | 2026-08-11 |
| [DR26-08-02-ZB-04-2324](research/DR26-08-02-ZB-04-2324-multi-llm-coding-orchestration-claude-code-as-orchestrator-codex-antig.md) | Multi-LLM coding orchestration: Claude Code as orchestrator, Codex/Antigravity/Grok/Cursor | 2026-08-02 |
| [DR26-08-02-ZB-05-2357](research/DR26-08-02-ZB-05-2357-cursor-anysphere-kak-implementer-3-v-multi-llm-konveyere-kodinga-svyaz.md) | Cursor (Anysphere) как имплементер №3 в мульти-LLM конвейере кодинга + связь с SpaceX/xAI/ | 2026-08-02 |
| [DR26-07-28-HUB-04-2338](research/DR26-07-28-HUB-04-2338-qa-protsess-retro-testirovanie-vs-vydelennye-bugfix-sessii-strategiya.md) | QA-процесс: ретро-тестирование vs выделенные bugfix-сессии + стратегия test/agent harness | 2026-07-28 |
| [DR26-07-28-HUB-05-2338](research/DR26-07-28-HUB-05-2338-claude-code-execution-50-besplatnyh-chasov-den-kak-zamena-tekstovomu-k.md) | Claude Code Execution (50 бесплатных часов/день) как замена текстовому кодингу при пошагов | 2026-07-28 |
| [DR26-07-28-HUB-09-2338](research/DR26-07-28-HUB-09-2338-ispolzovanie-obsidian-kak-vtoroy-mozg-arhitektura-pamyati-mozga-tsifro.md) | Использование Obsidian как второй мозг: архитектура памяти мозга → цифровая система хранен | 2026-07-28 |
| [DR26-07-28-HUB-11-2339](research/DR26-07-28-HUB-11-2339-usm-used-serviceable-aircraft-parts-market-entry-playbook-for-a-small.md) | USM (used serviceable aircraft parts) market entry playbook for a small independent broker | 2026-07-28 |
| [DR26-07-28-HUB-15-2339](research/DR26-07-28-HUB-15-2339-a2a-protocol-and-the-emerging-agent-interoperability-stack-vs-original.md) | A2A protocol and the emerging agent-interoperability stack (vs original agent's overstated | 2026-07-28 |
| [DR26-07-28-HUB-17-2339](research/DR26-07-28-HUB-17-2339-safety-action-gate-architecture-for-a-solo-operator-multi-agent-stack.md) | Safety action-gate architecture for a solo-operator multi-agent stack (MCP + non-MCP) | 2026-07-28 |
| [DR26-07-28-HUB-18-2339](research/DR26-07-28-HUB-18-2339-sota-architecture-for-shared-local-first-agent-memory-across-claude-co.md) | SOTA architecture for shared, local-first agent memory across Claude Code, Codex, Gemini C | 2026-07-28 |
| [DR26-07-28-HUB-19-2339](research/DR26-07-28-HUB-19-2339-durable-structured-failure-negative-knowledge-memory-architecture-for.md) | Durable structured failure/negative-knowledge memory architecture for coding agents | 2026-07-28 |
| [DR26-07-28-HUB-21-2339](research/DR26-07-28-HUB-21-2339-persistent-structural-code-memory-for-coding-agents-symbol-call-graph.md) | Persistent structural code memory for coding agents (symbol/call graph, blast-radius analy | 2026-07-28 |
| [DR26-07-28-HUB-22-2339](research/DR26-07-28-HUB-22-2339-voice-to-content-editorial-systems-achieving-near-100-conversion-witho.md) | Voice-to-content editorial systems achieving near-100% conversion without losing author vo | 2026-07-28 |
| [DR26-07-21-HUB-02-2124](research/DR26-07-21-HUB-02-2124-grok-heavy-as-a-deep-research-engine-architecture-prompting-limits-ris.md) | Grok Heavy as a Deep Research engine: architecture, prompting, limits, risks | 2026-07-21 |
| [DR26-07-20-HUB-01](research/DR26-07-20-HUB-01-reddit-voice-self-promotion-norms-across-r-localllama-r-claudeai-r-ai.md) | Reddit voice & self-promotion norms across r/LocalLLaMA, r/ClaudeAI, r/AI_Agents, r/Machin | 2026-07-20 |
| [DR26-07-20-HUB-02](research/DR26-07-20-HUB-02-reddit-distribution-playbook-for-ai-engineering-subreddits-r-localllam.md) | Reddit distribution playbook for AI/engineering subreddits (r/LocalLLaMA, r/ClaudeAI, r/AI | 2026-07-20 |
| [DR26-07-20-HUB-03](research/DR26-07-20-HUB-03-reddit-voice-rules-playbook-for-r-localllama-r-claudeai-r-ai-agents-r.md) | Reddit voice/rules playbook for r/LocalLLaMA, r/ClaudeAI, r/AI_Agents, r/MachineLearning, | 2026-07-20 |
| [DR26-07-20-MACANTON-02-2127](research/DR26-07-20-MACANTON-02-2127-multi-vendornaya-karta-zhivosti-oss-cookbook-examples-repo-top-llm-kom.md) | Мульти-вендорная карта живости OSS cookbook/examples-репо топ-LLM-компаний: кто реально ме | 2026-07-20 |
| [DR26-07-20-MACANTON-03-2339](research/DR26-07-20-MACANTON-03-2339-kak-sdelat-rol-ai-kofaundera-rabochey-geyty-vmesto-persony-anti-sikofa.md) | Как сделать роль AI-кофаундера рабочей: гейты вместо персоны, анти-сикофантия, bounded aut | 2026-07-20 |
| [DR26-07-17-HUB-01](research/DR26-07-17-HUB-01-world-class-public-roadmaps-for-build-in-public-projects.md) | World-class public roadmaps for build-in-public projects | 2026-07-17 |
| [DR26-07-17-HUB-02](research/DR26-07-17-HUB-02-prior-art-zaschita-4-uzlovogo-konsensusa-ot-split-brain-fencing-epoch.md) | Prior-art: защита 4-узлового консенсуса от split-brain (fencing/epoch, partition detection | 2026-07-17 |
| [DR26-07-17-HUB-03](research/DR26-07-17-HUB-03-reliable-headless-firefox-chromium-automation-with-a-persistent-logged.md) | Reliable headless Firefox/Chromium automation with a persistent logged-in session on manag | 2026-07-17 |
| [DR26-07-17-HUB-04](research/DR26-07-17-HUB-04-conditional-rule-activation-in-llm-agents-lazy-loading-rules-context-v.md) | Conditional Rule Activation in LLM Agents (lazy-loading rules/context vs always-on) | 2026-07-17 |
| [DR26-07-17-HUB-05](research/DR26-07-17-HUB-05-world-class-public-roadmaps-for-build-in-public-projects.md) | World-Class Public Roadmaps for Build in Public Projects | 2026-07-17 |
| [DR26-07-16-FLEE-01](research/DR26-07-16-FLEE-01-conditional-rule-activation-index-lazy-body-dispatcher-for-always-load.md) | Conditional rule activation: index+lazy-body dispatcher for always-loaded CLAUDE.md-style | 2026-07-16 |
| [DR26-07-16-HUB-02](research/DR26-07-16-HUB-02-split-brain-hardening-dlya-roaming-leader-arbiter-poverh-syncthing-4-n.md) | Split-brain hardening для roaming-leader arbiter поверх Syncthing (4-node personal fleet) | 2026-07-16 |
| [DR26-07-16-HUB-04](research/DR26-07-16-HUB-04-firefox-vs-chrome-chromium-browsers-for-cookie-session-automation-work.md) | Firefox vs Chrome/Chromium browsers for cookie/session automation workarounds | 2026-07-16 |
| [DR26-07-16-HUB-05](research/DR26-07-16-HUB-05-research-plan-frameworks-to-validate-connect-rule-v2-built-vs-used-vs.md) | Research plan: frameworks to validate 'Connect Rule v2' (built vs used vs valuable artifac | 2026-07-16 |
| [DR26-07-16-HUB-05-2237](research/DR26-07-16-HUB-05-2237-ustoychivost-always-on-yakorya-mayak-hetzner-vps-billing-monitoring-de.md) | Устойчивость always-on якоря (Маяк/Hetzner VPS): биллинг-мониторинг, детерминированный три | 2026-07-16 |
| [DR26-07-14-HUB-02](research/DR26-07-14-HUB-02-approval-fatigue-and-task-drift-in-agentic-ai-coding.md) | Approval Fatigue and Task Drift in Agentic AI Coding | 2026-07-14 |
| [DR26-07-14-HUB-03](research/DR26-07-14-HUB-03-audience-participation-design-without-strategy-capture-and-public-buil.md) | Audience participation design without strategy capture, and public-build path to LLM DevRe | 2026-07-14 |
| [DR26-07-14-HUB-04](research/DR26-07-14-HUB-04-best-practices-for-maintaining-a-very-large-personal-knowledge-graph-g.md) | Best practices for maintaining a very large personal knowledge graph grounding an AI digit | 2026-07-14 |
| [DR26-07-14-HUB-05](research/DR26-07-14-HUB-05-brain-as-a-service-exposing-the-vault-rag-index-to-the-personal-agent.md) | Brain as a Service: exposing the vault RAG index to the personal agent fleet | 2026-07-14 |
| [DR26-07-14-HUB-07](research/DR26-07-14-HUB-07-declarative-canon-distribution-architecture-for-a-heterogeneous-multi.md) | Declarative canon distribution architecture for a heterogeneous multi-machine agent fleet | 2026-07-14 |
| [DR26-07-14-HUB-08](research/DR26-07-14-HUB-08-engineering-communities-as-a-hiring-asset-in-the-ai-era.md) | Engineering Communities as a Hiring Asset in the AI Era | 2026-07-14 |
| [DR26-07-14-HUB-09](research/DR26-07-14-HUB-09-fleet-wide-memory-architecture-for-a-multi-machine-ai-agent-system-ove.md) | Fleet-Wide Memory Architecture for a Multi-Machine AI Agent System over Syncthing | 2026-07-14 |
| [DR26-07-14-HUB-11](research/DR26-07-14-HUB-11-improving-the-second-brain-onboarding-pitch-for-non-technical-users.md) | Improving the Second Brain onboarding pitch for non-technical users | 2026-07-14 |
| [DR26-07-14-HUB-13](research/DR26-07-14-HUB-13-personal-site-strategy-for-an-ai-builder-targeting-frontier-labs.md) | Personal Site Strategy for an AI Builder Targeting Frontier Labs | 2026-07-14 |
| [DR26-07-14-HUB-15](research/DR26-07-14-HUB-15-codex-cli-as-a-live-telegram-consensus-participant-alongside-claude-co.md) | Codex CLI as a live Telegram consensus participant alongside Claude Code | 2026-07-14 |
| [DR26-07-14-ZB-01](research/DR26-07-14-ZB-01-agent-bus-arhitektura-telegram-syncthing-vs-vydelennyy-transport-nats.md) | Agent-bus архитектура: Telegram+Syncthing vs выделенный транспорт (NATS/JetStream) при рос | 2026-07-14 |
| [DR26-07-10-MACB-02](research/DR26-07-10-MACB-02-agent-facing-docs-agents-md-llms-txt-for-robots-md-vs-prompt-injection.md) | Agent-facing docs (AGENTS.md/llms.txt/FOR-ROBOTS.md) vs prompt injection: line & disclosur | 2026-07-10 |
| [DR26-07-08-HUB-01](research/DR26-07-08-HUB-01-edinyy-canon-story-state-vmesto-dvuh-rashodyaschihsya-spaynov-kniga-li.md) | Единый canon story-state вместо двух расходящихся спайнов (книга + live-лента) | 2026-07-08 |
| [DR26-07-08-MACB-01](research/DR26-07-08-MACB-01-approval-fatigue-and-task-drift-in-agentic-ai-coding-diagnosis-and-fix.md) | Approval fatigue and task drift in agentic AI coding — diagnosis and fixes | 2026-07-08 |
| [DR26-07-07-HUB-01](research/DR26-07-07-HUB-01-engineering-communities-as-a-hiring-asset-in-the-ai-era.md) | Engineering Communities as a Hiring Asset in the AI Era | 2026-07-07 |
| [DR26-07-07-HUB-02](research/DR26-07-07-HUB-02-audience-participation-design-without-strategy-capture-llm-devrel-hiri.md) | Audience participation design without strategy capture + LLM DevRel hiring signals (OpenAI | 2026-07-07 |
| [DR26-07-07-HUB-03](research/DR26-07-07-HUB-03-engineering-communities-as-a-hiring-asset-in-the-ai-era.md) | Engineering Communities as a Hiring Asset in the AI Era | 2026-07-07 |
| [DR26-07-07-HUB-04](research/DR26-07-07-HUB-04-fleet-wide-memory-architecture-for-a-multi-machine-syncthing-based-ai.md) | Fleet-wide memory architecture for a multi-machine Syncthing-based AI agent system | 2026-07-07 |
| [DR26-07-07-HUB-06](research/DR26-07-07-HUB-06-declarative-canon-distribution-architecture-for-a-heterogeneous-person.md) | Declarative Canon Distribution Architecture for a Heterogeneous Personal Agent Fleet | 2026-07-07 |
| [DR26-07-07-HUB-08](research/DR26-07-07-HUB-08-brain-as-a-service-exposing-the-hub-s-rag-vault-search-pipeline-to-a-p.md) | Brain as a Service: exposing the hub's RAG/vault-search pipeline to a personal agent fleet | 2026-07-07 |
| [DR26-07-07-MACB-01](research/DR26-07-07-MACB-01-gigiena-dedup-i-perelinkovka-znanievogo-grafa-175k-zametok-obsidian-ra.md) | Гигиена, дедуп и перелинковка знаниевого графа 175k заметок (Obsidian+RAG) для AI-двойника | 2026-07-07 |
| [DR26-07-06-HUB-01](research/DR26-07-06-HUB-01-ssh-access-to-hetzner-ubuntu-vps-from-claude-desktop-vs-code-cli-and-p.md) | SSH access to Hetzner Ubuntu VPS from Claude Desktop, VS Code, CLI, and phone | 2026-07-06 |
| [DR26-07-06-HUB-03](research/DR26-07-06-HUB-03-telegram-as-transport-rail-for-a-multi-machine-autonomous-agent-fleet.md) | Telegram as transport rail for a multi-machine autonomous agent fleet: risks, limits, alte | 2026-07-06 |
| [DR26-07-06-HUB-05](research/DR26-07-06-HUB-05-building-a-deterministic-daily-activity-ledger-from-ai-agent-logs-comm.md) | Building a deterministic daily activity ledger from AI-agent logs, commits, and vault arti | 2026-07-06 |
| [DR26-07-06-HUB-06](research/DR26-07-06-HUB-06-ssh-access-to-hetzner-ubuntu-vps-from-claude-desktop-vs-code-cli-and-p.md) | SSH access to Hetzner Ubuntu VPS from Claude Desktop, VS Code, CLI, and phone | 2026-07-06 |
| [DR26-07-06-HUB-07](research/DR26-07-06-HUB-07-distributed-on-air-board-for-a-small-ai-fleet.md) | Distributed ON AIR Board for a Small AI Fleet | 2026-07-06 |
| [DR26-07-05-HUB-02](research/DR26-07-05-HUB-02-multi-agent-llm-consensus-in-production-landscape-best-practices-prior.md) | Multi-agent LLM consensus in production: landscape, best practices, prior art | 2026-07-05 |
| [DR26-07-05-HUB-03](research/DR26-07-05-HUB-03-repairability-first-multi-agent-llm-systems-can-cheap-models-build-and.md) | Repairability-first multi-agent LLM systems: can cheap models build and repair what they b | 2026-07-05 |
| [DR26-07-05-HUB-04](research/DR26-07-05-HUB-04-high-quality-ai-task-decomposition-for-parallel-llm-sessions-cut-quali.md) | High-quality AI task decomposition for parallel LLM sessions: cut quality + part lifecycle | 2026-07-05 |
| [DR26-07-05-HUB-07](research/DR26-07-05-HUB-07-distributed-on-air-work-declaration-board-for-a-small-multi-machine-ai.md) | Distributed 'ON AIR' work-declaration board for a small multi-machine AI agent fleet | 2026-07-05 |
| [DR26-07-05-HUB-09](research/DR26-07-05-HUB-09-repairability-first-multi-agent-systems-architecture-cheap-repair-expe.md) | Repairability-First Multi-Agent Systems: architecture, cheap-repair/expensive-escalation d | 2026-07-05 |
| [DR26-07-05-ZB-02](research/DR26-07-05-ZB-02-single-host-isolation-of-concurrent-ai-agent-sessions-editing-shared-s.md) | Single-host isolation of concurrent AI-agent sessions editing shared sensitive files | 2026-07-05 |
| [DR26-07-04-HUB-01](research/DR26-07-04-HUB-01-token-budgeted-memory-md-design-applying-claude-md-optimization-pointe.md) | Token-budgeted MEMORY.md design: applying CLAUDE.md optimization (pointer-form, dedup, tie | 2026-07-04 |
| [DR26-07-04-HUB-02](research/DR26-07-04-HUB-02-embeddings-v-2025-2026-dlya-local-first-ru-en-bazy-znaniy-migratsiya-s.md) | Embeddings в 2025-2026 для local-first RU+EN базы знаний: миграция с e5, мультимодальность | 2026-07-04 |
| [DR26-07-04-HUB-03](research/DR26-07-04-HUB-03-keeping-an-unattended-windows-11-ai-workstation-google-gmail-authentic.md) | Keeping an unattended Windows 11 AI workstation Google/Gmail-authenticated for 45 days | 2026-07-04 |
| [DR26-07-04-HUB-07](research/DR26-07-04-HUB-07-voice-note-to-content-pipeline-capture-triage-task-alpha-post-dedup-pr.md) | Voice-note-to-content pipeline: capture, triage (task/alpha/post), dedup, privacy gate, ep | 2026-07-04 |
| [DR26-07-04-HUB-10](research/DR26-07-04-HUB-10-best-practices-for-multi-session-multi-agent-llm-orchestration-in-codi.md) | Best practices for multi-session/multi-agent LLM orchestration in coding: subagent vs sess | 2026-07-04 |
| [DR26-07-04-HUB-11](research/DR26-07-04-HUB-11-multi-session-multi-agent-orchestration-patterns-for-coding-agents-cla.md) | Multi-session / multi-agent orchestration patterns for coding agents (Claude Code, Cursor, | 2026-07-04 |
| [DR26-07-04-HUB-12](research/DR26-07-04-HUB-12-writing-the-journey-as-a-truthful-blockbuster-style-daily-diary-with-h.md) | Writing 'The Journey' as a truthful blockbuster-style daily diary with human+AI duet narra | 2026-07-04 |
| [DR26-07-04-HUB-13](research/DR26-07-04-HUB-13-connect-rule-v2-consumption-adoption-test-for-built-but-unused-interna.md) | Connect rule v2: consumption/adoption test for built-but-unused internal artifacts | 2026-07-04 |
| [DR26-07-04-ZB-01](research/DR26-07-04-ZB-01-zero-trust-security-wave-in-agent-platforms-product-positioning-for-a.md) | Zero-trust security wave in agent platforms: product/positioning for a small agent-farm op | 2026-07-04 |
| [DR26-07-04-ZB-02](research/DR26-07-04-ZB-02-graph-rag-on-sqlite-for-agents-validating-the-niche-and-article-angles.md) | Graph RAG on SQLite for agents — validating the niche and article angles | 2026-07-04 |
| [DR26-07-04-ZB-03](research/DR26-07-04-ZB-03-dynamic-lead-temperature-bands-rfm-style-reactivation-scoring-for-a-fo.md) | Dynamic lead temperature bands + RFM-style reactivation scoring for a founder-led relation | 2026-07-04 |
| [DR26-07-04-ZB-07](research/DR26-07-04-ZB-07-voice-to-content-editorial-systems-at-near-total-conversion-rate.md) | Voice-to-content editorial systems at near-total conversion rate | 2026-07-04 |
| [DR26-07-03-11](research/DR26-07-03-11-validatsiya-20-sota-optimizatsiy-agentskogo-harnesa-self-evolve-dlya-l.md) | Валидация 20 SOTA-оптимизаций агентского харнеса + self-evolve для local-first стека | 2026-07-03 |
| [DR26-07-03-HUB-01](research/DR26-07-03-HUB-01-llm-pipelines-for-mining-verbatim-vc-sales-call-transcripts-commitment.md) | LLM pipelines for mining verbatim VC/sales call transcripts: commitment/fact extraction + | 2026-07-03 |
| [DR26-07-03-HUB-02](research/DR26-07-03-HUB-02-distribution-channels-for-a-free-mit-licensed-claude-code-anthropic-ag.md) | Distribution channels for a free, MIT-licensed Claude Code / Anthropic agent-framework OSS | 2026-07-03 |
| [DR26-07-03-HUB-03](research/DR26-07-03-HUB-03-keeping-an-unattended-windows-11-ai-workstation-authenticated-for-45-d.md) | Keeping an unattended Windows 11 AI workstation authenticated for 45 days | 2026-07-03 |
| [DR26-07-03-HUB-04](research/DR26-07-03-HUB-04-architecting-a-linux-vps-anchor-node-for-a-personal-multi-machine-ai-a.md) | Architecting a Linux VPS anchor node for a personal multi-machine AI agent fleet | 2026-07-03 |
| [DR26-07-02-HUB-01](research/DR26-07-02-HUB-01-go-to-market-assessment-for-productizing-anton-s-second-brain-ai-agent.md) | Go-to-market assessment for productizing Anton's second-brain/AI-agent system (PKM + CRM + | 2026-07-02 |
| [DR26-07-02-HUB-02](research/DR26-07-02-HUB-02-claude-code-plugin-skill-marketplace-landscape-and-distribution-strate.md) | Claude Code plugin/skill marketplace landscape and distribution strategy | 2026-07-02 |
| [DR26-07-02-HUB-03](research/DR26-07-02-HUB-03-scaling-a-decentralized-personal-ai-agent-fleet-multi-machine-claude-c.md) | Scaling a decentralized personal AI-agent fleet (multi-machine Claude Code) using distribu | 2026-07-02 |
| [DR26-07-02-HUB-04](research/DR26-07-02-HUB-04-quorum-design-for-a-sleeping-personal-fleet.md) | Quorum Design for a Sleeping Personal Fleet | 2026-07-02 |
| [DR26-07-02-HUB-05](research/DR26-07-02-HUB-05-reliable-programmatic-extraction-of-granola-meeting-notes-and-transcri.md) | Reliable programmatic extraction of Granola meeting notes and transcripts | 2026-07-02 |
| [DR26-07-02-HUB-06](research/DR26-07-02-HUB-06-authentic-narrative-engineering-for-solo-build-in-public.md) | Authentic Narrative Engineering for Solo Build in Public | 2026-07-02 |
| [DR26-07-02-HUB-08](research/DR26-07-02-HUB-08-where-accessible-crypto-money-flows-really-are-in-july-2026.md) | Where Accessible Crypto Money Flows Really Are in July 2026 | 2026-07-02 |
| [DR26-07-02-HUB-09](research/DR26-07-02-HUB-09-monetizing-a-curated-community-of-ai-native-engineers-in-2026.md) | Monetizing a Curated Community of AI-Native Engineers in 2026 | 2026-07-02 |
| [DR26-07-02-HUB-10](research/DR26-07-02-HUB-10-building-a-role-tailored-starter-pkm-kit-obsidian-claude-code-plugin-m.md) | Building a role-tailored starter PKM kit (Obsidian + Claude Code plugin marketplace) for o | 2026-07-02 |
| [DR26-07-02-HUB-11](research/DR26-07-02-HUB-11-build-vs-adopt-a-claude-obsidian-pkm-ai-starter-kit-for-non-technical.md) | Build vs adopt a Claude+Obsidian PKM/AI starter kit for non-technical friends & family | 2026-07-02 |
| [DR26-07-02-HUB-12](research/DR26-07-02-HUB-12-claude-code-plugin-skill-marketplace-distribution-channels-compared.md) | Claude Code plugin/skill marketplace distribution channels compared | 2026-07-02 |
| [DR26-07-02-HUB-13](research/DR26-07-02-HUB-13-should-anton-s-personal-ai-second-brain-digital-twin-system-become-a-p.md) | Should Anton's personal AI second-brain/digital-twin system become a public product? | 2026-07-02 |
| [DR26-07-02-HUB-14](research/DR26-07-02-HUB-14-architecting-an-always-on-hetzner-arm64-vps-as-a-narrow-control-plane.md) | Architecting an always-on Hetzner ARM64 VPS as a narrow control-plane anchor node for a pe | 2026-07-02 |
| [DR26-07-01-HUB-02](research/DR26-07-01-HUB-02-mechanisms-for-guaranteed-task-completion-in-multi-agent-pipeline-syst.md) | Mechanisms for guaranteed task completion in multi-agent/pipeline systems | 2026-07-01 |
| [DR26-07-01-ZB-01](research/DR26-07-01-ZB-01-sota-architecture-for-a-unified-local-first-second-brain-memory-shared.md) | SOTA architecture for a unified local-first second-brain memory shared across Claude Code, | 2026-07-01 |
| [DR26-07-01-ZB-02](research/DR26-07-01-ZB-02-persistent-structural-code-memory-symbol-call-graph-blast-radius-for-c.md) | Persistent structural code memory (symbol/call-graph, blast-radius) for coding agents like | 2026-07-01 |
| [DR26-07-01-ZB-03](research/DR26-07-01-ZB-03-architecture-for-a-safety-action-gate-layer-over-a-personal-multi-agen.md) | Architecture for a safety/action-gate layer over a personal multi-agent setup (MCP gateway | 2026-07-01 |
| [DR26-06-30-HUB-01](research/DR26-06-30-HUB-01-generative-engine-optimization-geo-platform-citability-llms-txt-conten.md) | Generative Engine Optimization (GEO) — platform citability, llms.txt, content structure, G | 2026-06-30 |
| [DR26-06-29-LEG-01](research/DR26-06-29-LEG-01-cross-vendor-llm-agent-collaboration-on-a-shared-markdown-vault-rules.md) | Cross-vendor LLM agent collaboration on a shared markdown vault (rules, consensus, concurr | 2026-06-29 |
| [DR26-06-29-LEG-02](research/DR26-06-29-LEG-02-architecting-multi-vendor-llm-collaboration-claude-code-codex-antigrav.md) | Architecting multi-vendor LLM collaboration (Claude Code, Codex, Antigravity, Grok) over a | 2026-06-29 |
| [DR26-06-29-LEG-03](research/DR26-06-29-LEG-03-multi-llm-collaboration-architecture-across-native-vendor-harnesses-on.md) | Multi-LLM collaboration architecture across native vendor harnesses on a shared Obsidian v | 2026-06-29 |
| [DR26-06-28-HUB-01](research/DR26-06-28-HUB-01-architecture-for-multi-llm-agents-claude-codex-gemini-grok-collaborati.md) | Architecture for multi-LLM agents (Claude, Codex, Gemini, Grok) collaborating on a shared | 2026-06-28 |
| [DR26-06-28-HUB-05](research/DR26-06-28-HUB-05-facebook-personal-account-automation-ban-risk-rate-limits-and-safe-met.md) | Facebook personal-account automation: ban risk, rate limits, and safe methods for posting/ | 2026-06-28 |
| [DR26-06-28-HUB-07](research/DR26-06-28-HUB-07-comparative-table-workflow-orchestration-engines-n8n-vs-windmill-vs-te.md) | Comparative table: workflow/orchestration engines (n8n vs Windmill vs Temporal vs Make vs | 2026-06-28 |
| [DR26-06-27-HUB-01](research/DR26-06-27-HUB-01-owned-platform-blogging-multi-channel-x-telegram-content-pipeline-and.md) | Owned-platform blogging + multi-channel (X/Telegram) content pipeline and voice-note-to-co | 2026-06-27 |
| [DR26-06-27-HUB-02](research/DR26-06-27-HUB-02-competitive-landscape-for-a-unified-second-brain-agent-memory-crm-for.md) | Competitive landscape for a unified 'second brain + agent memory + CRM for humans & agents | 2026-06-27 |
| [DR26-06-27-HUB-03](research/DR26-06-27-HUB-03-extracting-comments-on-a-personal-facebook-profile-graph-api-vs-graphq.md) | Extracting comments on a personal Facebook profile (Graph API vs GraphQL vs browser automa | 2026-06-27 |
| [DR26-06-27-HUB-04](research/DR26-06-27-HUB-04-memory-architecture-patterns-for-long-running-ai-agents-working-vs-lon.md) | Memory architecture patterns for long-running AI agents (working vs long-term, active/arch | 2026-06-27 |
| [DR26-06-27-HUB-05](research/DR26-06-27-HUB-05-one-line-heartbeat-status-protocol-for-a-personal-machine-fleet-sre-st.md) | One-line heartbeat/status protocol for a personal machine fleet (SRE-style liveness, RED/U | 2026-06-27 |
| [DR26-06-26-HUB-01](research/DR26-06-26-HUB-01-validating-and-monetizing-a-dual-rtx-3090-workstation.md) | Validating and monetizing a dual RTX 3090 workstation | 2026-06-26 |
| [DR26-06-25-HUB-01](research/DR26-06-25-HUB-01-security-and-design-best-practices-for-a-headless-syncthing-mailbox-ll.md) | Security and design best practices for a headless Syncthing-mailbox LLM agent | 2026-06-25 |
| [DR26-06-25-HUB-04](research/DR26-06-25-HUB-04-claude-code-agent-teams-for-an-individual-power-user.md) | Claude Code Agent Teams for an Individual Power-User | 2026-06-25 |
| [DR26-06-25-HUB-05](research/DR26-06-25-HUB-05-designing-memory-for-a-coding-assistant-digital-twin-raw-transcripts-v.md) | Designing Memory for a Coding Assistant Digital Twin (raw transcripts vs curated RAG) | 2026-06-25 |
| [DR26-06-25-HUB-06](research/DR26-06-25-HUB-06-designing-an-essence-and-evidence-split-for-a-personal-knowledge-vault.md) | Designing an Essence and Evidence Split for a Personal Knowledge Vault | 2026-06-25 |
| [DR26-06-25-HUB-07](research/DR26-06-25-HUB-07-persistent-memory-architecture-for-a-personal-ai-agent-digital-twin-on.md) | Persistent memory architecture for a personal AI agent (digital twin) on top of Obsidian | 2026-06-25 |
| [DR26-06-24-HUB-01](research/DR26-06-24-HUB-01-claude-desktop-code-recents-on-windows-storage-model-and-safe-cleanup.md) | Claude Desktop Code Recents on Windows: storage model and safe cleanup | 2026-06-24 |
| [DR26-06-24-HUB-02](research/DR26-06-24-HUB-02-claude-desktop-code-tab-recents-list-storage-architecture-on-windows.md) | Claude Desktop Code tab Recents list storage/architecture on Windows | 2026-06-24 |
| [DR26-06-23-HUB-01](research/DR26-06-23-HUB-01-claude-code-session-management-and-backup-across-multiple-accounts-and.md) | Claude Code session management and backup across multiple accounts and machines | 2026-06-23 |
| [DR26-06-23-HUB-02](research/DR26-06-23-HUB-02-claude-code-multi-account-and-multi-machine-operations.md) | Claude Code Multi-Account and Multi-Machine Operations | 2026-06-23 |
| [DR26-06-22-HUB-01](research/DR26-06-22-HUB-01-designing-an-ai-creator-watcher-for-practical-knowledge-capture-ai-cod.md) | Designing an AI Creator Watcher for practical knowledge capture (AI/coding/PKM creators) | 2026-06-22 |
| [DR26-06-21-HUB-01](research/DR26-06-21-HUB-01-designing-a-safe-and-helpful-in-chat-ai-team-assistant.md) | Designing a Safe and Helpful In-Chat AI Team Assistant | 2026-06-21 |
| [DR26-06-18-LEG-01](research/DR26-06-18-LEG-01-ai-native-services-business-model-in-2026-sequencing-productized-servi.md) | AI-native services business model in 2026: sequencing productized services, managed agent | 2026-06-18 |
| [DR26-06-17-LEG-01](research/DR26-06-17-LEG-01-designing-a-synthetic-ai-cofounder-composite-founder-trait-blueprint-a.md) | Designing a synthetic AI cofounder: composite founder-trait blueprint and deployable promp | 2026-06-17 |

## Отчёты (русский)

| ID | Тема | Дата |
|---|---|---|
| [DR26-12-16-ZB-03-2156](research/DR26-12-16-ZB-03-2156-konkurenty-intent-aligner-nablyudaemost-verifikatsiya-namereniy-agento.md) | Конкуренты intent-aligner: наблюдаемость, верификация намерений агентов и деньги в нише | 2026-12-16 |
| [DR26-12-12-MACSTUDIOM4-01-1407](research/DR26-12-12-MACSTUDIOM4-01-1407-grafovye-rag-grafovye-bd-i-pamyat-ii-landshaft-na-dek-2026-i-biznes-ne.md) | Графовые RAG, графовые БД и память ИИ: ландшафт на дек. 2026 и бизнес Neo4j | 2026-12-12 |
| [DR26-12-11-MAYAK-03](research/DR26-12-11-MAYAK-03-rost-obsidian-second-brain-do-5-640-zvezd-i-chto-mozhno-skopirovat-za.md) | Рост obsidian-second-brain до 5 640 звёзд и что можно скопировать за две недели | 2026-12-11 |
| [DR26-12-11-MAYAK-06](research/DR26-12-11-MAYAK-06-pamyat-kak-sleduyuschiy-bolshoy-sloy-ii-karta-proektov-sloev-i-tezis.md) | Память как следующий большой слой ИИ: карта проектов, слоёв и тезис | 2026-12-11 |
| [DR26-12-09-HUB-01](research/DR26-12-09-HUB-01-grafovaya-bd-neo4j-vmesto-rag-chto-pravda-chto-marketing.md) | Графовая БД (Neo4j) вместо RAG: что правда, что маркетинг | 2026-12-09 |
| [DR26-12-08-HUB-04-1910](research/DR26-12-08-HUB-04-1910-grafovaya-bd-neo4j-protiv-rag-graphrag-text2cypher-zamenyaet-li-graf-r.md) | Графовая БД Neo4j против RAG: GraphRAG, text2cypher, заменяет ли граф RAG | 2026-12-08 |
| [DR26-12-04-MACSTUDIOM4-01-0237](research/DR26-12-04-MACSTUDIOM4-01-0237-sostyazatelnoe-multi-llm-revyu-panel-lomateley-praktiki-industrii-i-ka.md) | Состязательное мульти-LLM ревью (панель ломателей): практики индустрии и калибровка | 2026-12-04 |
| [DR26-12-03-MAYAK-01](research/DR26-12-03-MAYAK-01-povtornaya-podacha-sqlite-graph-memory-v-joss-yanv-2027-trebovaniya-ii.md) | Повторная подача sqlite-graph-memory в JOSS (янв. 2027): требования, ИИ-политика, риски | 2026-12-03 |
| [DR26-12-02-MACSTUDIOM4-03-0314](research/DR26-12-02-MACSTUDIOM4-03-0314-skill-orkestrator-multi-llm-pretsedenty-empirika-vybor-lidera.md) | Skill-оркестратор мульти-LLM: прецеденты, эмпирика, выбор лидера | 2026-12-02 |
| [DR26-12-02-MACSTUDIOM4-05-0525](research/DR26-12-02-MACSTUDIOM4-05-0525-luchshiy-orkestrator-multi-llm-komandy-model-harnes-i-pochemu-komanda.md) | Лучший оркестратор мульти-LLM команды (модель × харнес) и почему команда тупее одной | 2026-12-02 |
| [DR26-11-28-HUB-02-0204](research/DR26-11-28-HUB-02-0204-google-antigravity-2-0-orchestrator-carbon-neon-argon-hydrogen-executo.md) | Google Antigravity 2.0 Orchestrator (Carbon/Neon/Argon + Hydrogen Executor), внутреннее меню, 5 примитивов орк | 2026-11-28 |
| [DR26-11-27-HUB-02](research/DR26-11-27-HUB-02-hranilischa-vtoroy-pamyati-agentov-sqlite-yadro-zerkala-i-zameny-kvoru.md) | Хранилища второй памяти агентов: SQLite-ядро, зеркала и замены (кворум Gemini, ноябрь 2026 | 2026-11-27 |
| [DR26-11-27-MAYAK-01](research/DR26-11-27-MAYAK-01-hranilischa-vtoroy-pamyati-agentov-sqlite-yadro-vs-vneshnie-dvizhki-kv.md) | Хранилища второй памяти агентов: SQLite-ядро vs внешние движки (кворум, Gemini) | 2026-11-27 |
| [DR26-11-21-HUB-01](research/DR26-11-21-HUB-01-bustit-li-algoritm-x-kontent-pro-grok-i-teg-grok-dokazatelnaya-baza-i.md) | Бустит ли алгоритм X контент про Grok и тег @grok: доказательная база и форматы | 2026-11-21 |
| [DR26-11-20-MACSTUDIOM4-01-0251](research/DR26-11-20-MACSTUDIOM4-01-0251-srok-zhizni-kesha-prompta-u-codex-claude-code-i-gemini-sintez-dr-i-nas.md) | Срок жизни кэша промпта у Codex, Claude Code и Gemini: синтез ДР и наш замер | 2026-11-20 |
| [DR26-11-19-MAYAK-01](research/DR26-11-19-MAYAK-01-pereliv-auditorii-mezhdu-tiktok-instagram-threads-i-x-pravila-platform.md) | Перелив аудитории между TikTok, Instagram, Threads и X: правила платформ и практика | 2026-11-19 |
| [DR26-11-17-MAYAK-04](research/DR26-11-17-MAYAK-04-katalogi-mcp-serverov-i-skillov-tipy-biznes-modeli-trafik-vhody-noyabr.md) | Каталоги MCP-серверов и скиллов: типы, бизнес-модели, трафик, входы (ноябрь 2026) | 2026-11-17 |
| [DR26-11-17-MAYAK-05](research/DR26-11-17-MAYAK-05-katalogi-skillov-i-mcp-serverov-tipy-monetizatsiya-trafik-vhody-noyabr.md) | Каталоги скиллов и MCP-серверов: типы, монетизация, трафик, входы (ноябрь 2026) | 2026-11-17 |
| [DR26-11-13-MACANTON-01-0708](research/DR26-11-13-MACANTON-01-0708-apple-photos-embedding-revision-mismatch-chto-eto-i-chto-delat.md) | Apple Photos: «embedding revision mismatch», что это и что делать | 2026-11-15 |
| [DR26-11-12-MAYAK-01](research/DR26-11-12-MAYAK-01-ekonomika-bug-bounty-2024-2026-i-90-dnevnyy-plan-monetizatsii-oss-vkla.md) | Экономика bug bounty 2024–2026 и 90-дневный план монетизации OSS-вкладов | 2026-11-12 |
| [DR26-11-10-HUB-04-1439](research/DR26-11-10-HUB-04-1439-web-summit-2026-realno-li-yadernoe-pitanie-tsod-k-2030-i-kak-proveryat.md) | Web Summit 2026: реально ли ядерное питание ЦОД к 2030 и как проверять обещания панели | 2026-11-10 |
| [DR26-11-09-HUB-03](research/DR26-11-09-HUB-03-workshop-labs-pbc-thinking-machines-lab-sdelka-tehnologii-bezopasnost.md) | Workshop Labs PBC × Thinking Machines Lab: сделка, технологии, безопасность, benchmark | 2026-11-09 |
| [DR26-11-05-HUB-01-0805](research/DR26-11-05-HUB-01-0805-nochnoy-son-ii-agenta-sleep-time-compute-refleksiya-dnya-zagotovki-otv.md) | Ночной сон ИИ-агента: sleep-time compute, рефлексия дня, заготовки ответов | 2026-11-05 |
| [DR26-11-04-HUB-02-1908](research/DR26-11-04-HUB-02-1908-alternativy-terminum-dlya-brauzernyh-i-mobilnyh-multiagentnyh-sessiy-p.md) | Альтернативы Terminum для браузерных и мобильных мультиагентных сессий по SSH-хостам | 2026-11-04 |
| [DR26-11-01-HUB-03](research/DR26-11-01-HUB-03-grepai-v1-2-0-udalennye-embeddingi-pilot-ryadom-s-codeindexer.md) | grepai v1.2.0: удалённые эмбеддинги, пилот рядом с CodeIndexer | 2026-11-01 |
| [DR26-11-01-HUB-06-1441](research/DR26-11-01-HUB-06-1441-mixedbread-mgrep-kak-perenosimyy-oblachnyy-fallback-k-codeindexer-wind.md) | Mixedbread mgrep как переносимый облачный fallback к CodeIndexer (Windows/Mac) | 2026-11-01 |
| [DR26-11-01-HUB-07](research/DR26-11-01-HUB-07-codeindexer-nettechnologys-ispolzovanie-vo-flote-svezhest-indeksa-eksp.md) | CodeIndexer (NetTechnologys): использование во флоте, свежесть индекса, эксплуатация | 2026-11-01 |
| [DR26-10-30-HUB-01](research/DR26-10-30-HUB-01-tesla-i-globalnaya-elektrifikatsiya-avto-uskoritel-passazhir-ili-siste.md) | Tesla и глобальная электрификация авто: ускоритель, пассажир или система | 2026-10-30 |
| [DR26-10-30-HUB-02](research/DR26-10-30-HUB-02-bezopasnost-tesla-i-sistem-avtomatizatsii-vozhdeniya-autopilot-fsd-rob.md) | Безопасность Tesla и систем автоматизации вождения (Autopilot, FSD, Robotaxi) | 2026-10-30 |
| [DR26-10-28-HUB-01](research/DR26-10-28-HUB-01-alternativy-screenpipe-audit-nepreryvnoy-audiozapisi-ishodnikov-i-remo.md) | Альтернативы Screenpipe: аудит непрерывной аудиозаписи, исходников и ремонтопригодности | 2026-10-28 |
| [DR26-10-28-HUB-05](research/DR26-10-28-HUB-05-seeray11-openflow-i-vizualnye-konstruktory-agentnyh-workflow-dlya-ai-l.md) | SeeRay11/OpenFlow и визуальные конструкторы агентных workflow для AI-лаборатории | 2026-10-28 |
| [DR26-10-27-HUB-06-1703](research/DR26-10-27-HUB-06-1703-rasshirenie-ai-creator-watcher-sobytiya-pervichnye-dokazatelstva-karto.md) | Расширение AI Creator Watcher: события, первичные доказательства, карточки знаний и радар | 2026-10-27 |
| [DR26-10-26-HUB-01-0658](research/DR26-10-26-HUB-01-0658-replit-chto-eto-segodnya-i-kakaya-polza-palo-alto-ai-research-lab-dr-4.md) | Replit: что это сегодня и какая польза Palo Alto AI Research Lab (ДР 4 рельсы, 26.10.2026) | 2026-10-26 |
| [DR26-10-26-HUB-04-1338](research/DR26-10-26-HUB-04-1338-kak-llm-dumaet-po-sloyam-i-chto-proishodit-v-glubine-sintez-dr-dr26-10.md) | Как LLM думает по слоям и что происходит в глубине: синтез ДР DR26-10-26-HUB-04-1338 (5 ног из 6) | 2026-10-26 |
| [DR26-10-24-HUB-04-0512](research/DR26-10-24-HUB-04-0512-lsd-uskoryaet-ritmy-mozga-i-delaet-ego-fraktalnym-proverka-nautilus-po.md) | LSD ускоряет ритмы мозга и делает его фрактальным: проверка Nautilus по статье Communicati | 2026-10-24 |
| [DR26-10-22-MACANTON-01-1334](research/DR26-10-22-MACANTON-01-1334-brauzernye-agent-harnessy-dlya-podachi-form-i-zagruzki-cv.md) | браузерные агент-харнессы для подачи форм и загрузки CV | 2026-10-23 |
| [DR26-10-19-MACPRO192-03-1044](research/DR26-10-19-MACPRO192-03-1044-dr-odna-sessiya-agenta-na-neskolko-kompyuterov-i-lyudey-sintez-4-nog.md) | ДР: одна сессия агента на несколько компьютеров и людей (синтез 4 ног) | 2026-10-20 |
| [DR26-10-19-HUB-05-2154](research/DR26-10-19-HUB-05-2154-kak-llm-servis-obsluzhivaet-mnogo-polzovateley-filtruet-vrednye-zapros.md) | Как LLM-сервис обслуживает много пользователей, фильтрует вредные запросы и хранит контекс | 2026-10-19 |
| [DR26-10-19-MACANTON-01-0501](research/DR26-10-19-MACANTON-01-0501-sqlite-graph-memory-put-ot-100-k-10-000-ustanovok-v-nedelyu.md) | sqlite-graph-memory, путь от 100 к 10 000 установок в неделю | 2026-10-19 |
| [DR26-10-18-HUB-12-1034](research/DR26-10-18-HUB-12-1034-publichnye-claude-md-agents-md-ploschadki-patterny-i-bezopasnaya-publi.md) | Публичные CLAUDE.md/AGENTS.md: площадки, паттерны и безопасная публикация | 2026-10-18 |
| [DR26-10-16-HUB-02-0652](research/DR26-10-16-HUB-02-0652-distillyatsiya-llm-i-izvlechenie-modeley-chto-perenositsya-chto-net-i.md) | Дистилляция LLM и извлечение моделей: что переносится, что нет, и что с весами | 2026-10-16 |
| [DR26-10-14-HUB-04-1949](research/DR26-10-14-HUB-04-1949-gashenaya-i-negashenaya-izvest-v-betone-i-drevnih-putstsolanovyh-smesy.md) | Гашеная и негашеная известь в бетоне и древних пуццолановых смесях | 2026-10-14 |
| [DR26-10-11-HUB-01-0535](research/DR26-10-11-HUB-01-0535-desktop-multi-harness-ade-dlya-windows-haba-emdash-kanareykoy-orca-net.md) | desktop multi-harness ADE для Windows-хаба: Emdash канарейкой, Orca нет, bb не трогаем | 2026-10-11 |
| [DR26-10-11-HUB-03-0732](research/DR26-10-11-HUB-03-0732-roi-agentov-na-odnom-pk-rynok-koordinatsii-agent-agent-vs-nash-stek-cl.md) | рои агентов на одном ПК. Рынок координации агент↔агент vs наш стек claw-consensus | 2026-10-11 |
| [DR26-10-09-HUB-03-2112](research/DR26-10-09-HUB-03-2112-lenses-io-community-edition-chem-polezna-laboratorii-kafka-kak-log-flo.md) | Lenses.io Community Edition — чем полезна лаборатории (Kafka как лог флота, MCP OAuth 2.1, OSS, найм, контент) | 2026-10-09 |
| [DR26-10-07-HUB-04-1222](research/DR26-10-07-HUB-04-1222-n8n-kak-orkestrator-parallelnogo-deep-research-parallelizm-dolgie-vyzo.md) | n8n как оркестратор параллельного Deep Research: параллелизм, долгие вызовы, кворум | 2026-10-07 |
| [DR26-10-07-HUB-07-1720](research/DR26-10-07-HUB-07-1720-chto-takoe-red-test-probe-prompt-body-zond-telo-prompta-i-krasnyy-test.md) | Что такое «red-test probe prompt body»: зонд, тело промпта и красный тест в LLM red-teamin | 2026-10-07 |
| [DR26-10-07-MACANTON-02-1738](research/DR26-10-07-MACANTON-02-1738-kanaly-pervyh-100-polzovateley-malogo-oss-primitiva-dlya-llm-agentov-2.md) | Каналы первых 100 пользователей малого OSS-примитива для LLM-агентов (2025–2026) | 2026-10-07 |
| [DR26-10-03-ZB-01-0157](research/DR26-10-03-ZB-01-0157-ats-2026-kak-realno-prohodyat-filtry-nayma-v-ai-laboratoriyah.md) | ATS 2026: как реально проходят фильтры найма в AI-лабораториях | 2026-10-03 |
| [DR26-10-01-MACANTON-01-0726](research/DR26-10-01-MACANTON-01-0726-matching-oss-vklada-s-offerami-v-ii-laboratoriyah-vostok-dver-vs-zapad.md) | Матчинг OSS-вклада с офферами в ИИ-лабораториях: восток-дверь vs запад-просьба | 2026-10-01 |
| [DR26-09-26-HUB-01-2230](research/DR26-09-26-HUB-01-2230-jev-typesafe-ai-system-one-perenosit-li-reshayuschie-tochki-flota-na-t.md) | Jev (TypeSafe AI System One) — переносить ли решающие точки флота на типизированную decisi | 2026-09-26 |
| [DR26-09-25-HUB-01-1226](research/DR26-09-25-HUB-01-1226-opencode-desktop-vs-codex-desktop-i-cursor-gui-alternativy-dlya-window.md) | OpenCode Desktop vs Codex Desktop и Cursor: GUI-альтернативы для Windows с доступом к Deep | 2026-09-25 |
| [DR26-09-24-ZB-01-1922](research/DR26-09-24-ZB-01-1922-plaud-note-note-pro-notepin-integratsiya-s-claude-codex-obsidian-volto.md) | Plaud (Note/Note Pro/NotePin): интеграция с Claude/Codex/Obsidian-волтом/CRM | 2026-09-24 |
| [DR26-09-22-HUB-01-1118](research/DR26-09-22-HUB-01-1118-grok-build-cli-protiv-cursor-kak-chetvertyy-agent-v-sisteme-iz-treh-ag.md) | Grok Build CLI против Cursor как четвёртый агент в системе из трёх агентов в одной папке | 2026-09-22 |
| [DR26-09-22-HUB-02-1159](research/DR26-09-22-HUB-02-1159-multi-agentnaya-koordinatsiya-v-odnoy-papke-claude-codex-loki-protokol.md) | Мульти-агентная координация в одной папке: Claude×Codex локи/протоколы в мире vs наш прото | 2026-09-22 |
| [DR26-09-22-HUB-03-1433](research/DR26-09-22-HUB-03-1433-intervyu-lupy-top-laboratoriy-ii-dlya-research-scientist-mts-2025-2026.md) | Интервью-лупы топ-лабораторий ИИ для Research Scientist/MTS (2025-2026) | 2026-09-22 |
| [DR26-09-22-HUB-05-1433](research/DR26-09-22-HUB-05-1433-kak-netipichnye-kandidaty-bez-ml-publikatsiy-zahodyat-v-top-laboratori.md) | Как нетипичные кандидаты без ML-публикаций заходят в топ-лаборатории ИИ (2024–2026) | 2026-09-22 |
| [DR26-09-22-HUB-06-1433](research/DR26-09-22-HUB-06-1433-platnye-servisy-podgotovki-k-ml-ai-intervyu-chto-vnutri-tseny-brat-li.md) | Платные сервисы подготовки к ML/AI-интервью: что внутри, цены, брать ли для research-трека | 2026-09-22 |
| [DR26-09-22-HUB-07-1433](research/DR26-09-22-HUB-07-1433-katalog-publichnyh-dnevnikov-trudoustroystva-v-ii-pomimo-alisa-liu.md) | Каталог публичных дневников трудоустройства в ИИ помимо Alisa Liu | 2026-09-22 |
| [DR26-09-20-HUB-01-1819](research/DR26-09-20-HUB-01-1819-kompensatsii-senior-urovnya-hedzh-fondy-kvant-treyding-vs-ai-laborator.md) | Компенсации senior-уровня: хедж-фонды/квант-трейдинг vs AI-лаборатории vs крипто (NY/Londo | 2026-09-20 |
| [DR26-09-14-ZB-07-2007](research/DR26-09-14-ZB-07-2007-kartina-mira-faunderov-frontier-ai-laboratoriy-teh-faundery-vs-ideolog.md) | Картина мира фаундеров frontier-AI-лабораторий: тех-фаундеры vs идеологи, боли 2026, слепы | 2026-09-14 |
| [DR26-09-14-ZB-08-2007](research/DR26-09-14-ZB-08-2007-fandreyzing-glazami-faunderov-ai-laboratoriy-pod-kakie-produktovye-kat.md) | Фандрейзинг глазами фаундеров AI-лабораторий: под какие продуктовые категории в 2026 дают деньги | 2026-09-14 |
| [DR26-09-06-MACANTON-01-0753](research/DR26-09-06-MACANTON-01-0753-cloakbrowser-claude-integratsiya-mcp-mcr-neodnoznachnost-alternativy-d.md) | CloakBrowser + Claude: интеграция, MCP/MCR-неоднозначность, альтернативы для LLM-управлени | 2026-09-06 |
| [DR26-09-02-MACANTON-02-0343](research/DR26-09-02-MACANTON-02-0343-storytelling-playbook-kak-upakovyvat-mysli-v-istorii-sintez-3-rels.md) | Storytelling playbook — как упаковывать мысли в истории (синтез 3 рельс) | 2026-09-03 |
| [DR26-09-03-HUB-01-2037](research/DR26-09-03-HUB-01-2037-bulvarnoe-chtivo-kak-metod-perenos-tabloidnyh-reality-priemov-na-build.md) | «Бульварное чтиво» как метод: перенос таблоидных/reality-приёмов на build-in-public сторит | 2026-09-03 |
| [DR26-09-02-HUB-01-1307](research/DR26-09-02-HUB-01-1307-dopingovanie-mirovye-kadensy-re-ping-dunning-i-verdikt-originalnosti-d.md) | Допингование — мировые каденсы re-ping, dunning и вердикт оригинальности delete-and-resend | 2026-09-02 |
| [DR26-09-01-HUB-02-1604](research/DR26-09-01-HUB-02-1604-pritok-roznitsy-v-ton-realnaya-dohodnost-steyblkoin-strategiy-i-nahodi.md) | Приток розницы в TON, реальная доходность стейблкоин-стратегий и находимость smart-money-ф | 2026-09-01 |
| [DR26-08-29-MACANTON-03-0742](research/DR26-08-29-MACANTON-03-0742-rezonansy-shumana-i-magnitosfera-zemli-fizika-izmerenie-vliyanie-na-te.md) | Резонансы Шумана и магнитосфера Земли: физика, измерение, влияние на технику и человека | 2026-08-29 |
| [DR26-08-29-MACANTON-06-0742](research/DR26-08-29-MACANTON-06-0742-partizanskoe-prodvizhenie-github-profilya-inzhenera-dlya-trudoustroyst.md) | Партизанское продвижение GitHub-профиля инженера для трудоустройства и известности | 2026-08-29 |
| [DR26-08-29-MACANTON-08-0742](research/DR26-08-29-MACANTON-08-0742-chto-realno-povyshaet-konversiyu-da-zabukannyy-zvonok-v-b2b-telegram-d.md) | Что реально повышает конверсию «да» → забуканный звонок в B2B (Telegram DM, advisor-ask и | 2026-08-29 |
| [DR26-08-29-MACANTON-09-0742](research/DR26-08-29-MACANTON-09-0742-istorii-uspeha-nekoderov-i-low-code-contributors-na-github-kak-stroit.md) | Истории успеха некодеров и low-code contributors на GitHub — как строить репутацию без код | 2026-08-29 |
| [DR26-08-29-MACANTON-10-0742](research/DR26-08-29-MACANTON-10-0742-sravnenie-novyh-llm-2026-glm-mimo-kimi-k3-vs-claude-fable-5-opus-5-i-g.md) | Сравнение новых ЛЛМ 2026: GLM, MiMo, Kimi K3 vs Claude Fable 5/Opus 5 и GPT-5.6 Sol | 2026-08-29 |
| [DR26-08-29-MACANTON-11-0742](research/DR26-08-29-MACANTON-11-0742-limity-deep-research-v-chatgpt-plus-pro-na-avgust-2026-i-povedenie-pos.md) | Лимиты Deep Research в ChatGPT Plus/Pro на август 2026 и поведение после исчерпания | 2026-08-29 |
| [DR26-08-29-MACANTON-14-0743](research/DR26-08-29-MACANTON-14-0743-granty-i-nonprofit-lgoty-ssha-2026-chto-realno-dostupno-i-stoit-li-soz.md) | Гранты и nonprofit-льготы США 2026: что реально доступно и стоит ли создавать 501(c)(3) | 2026-08-29 |
| [DR26-08-29-MACANTON-15-0743](research/DR26-08-29-MACANTON-15-0743-registratsiya-nonprofit-501-c-3-v-kalifornii-servisy-pod-klyuch-i-poln.md) | Регистрация nonprofit 501(c)(3) в Калифорнии — сервисы под ключ и полная процедура | 2026-08-29 |
| [DR26-08-29-MACANTON-17-0743](research/DR26-08-29-MACANTON-17-0743-google-antigravity-2-0-arhitektura-interfeysy-cli-headless-desktop-man.md) | Google Antigravity 2.0: архитектура, интерфейсы (CLI/headless/desktop/managed API) и приго | 2026-08-29 |
| [DR26-08-29-MACANTON-18-0743](research/DR26-08-29-MACANTON-18-0743-venice-ai-vs-fanvue-proverka-faktov-pro-unicorn-status-finansirovanie.md) | Venice.ai vs Fanvue: проверка фактов про unicorn-статус, финансирование и founders | 2026-08-29 |
| [DR26-08-29-MACANTON-21-0747](research/DR26-08-29-MACANTON-21-0747-catchclub-connectli-rynok-platnyh-telegram-klubov-konkurenty-platforme.md) | CatchClub/Connectli: рынок платных Telegram-клубов, конкуренты, платформенный риск Telegra | 2026-08-29 |
| [DR26-08-28-MACANTON-01-1114](research/DR26-08-28-MACANTON-01-1114-dual-agent-codex-cli-claude-code-nad-obschim-voltom-monorepo-instrukts.md) | Dual-agent Codex CLI + Claude Code над общим волтом/монорепо: инструкции, конкурентность, | 2026-08-28 |
| [DR26-08-25-HUB-01-0712](research/DR26-08-25-HUB-01-0712-dr26-08-25-hub-01-sintez-koren-claw-eto-chuzhaya-grammatika-imen-a-ne.md) | DR26-08-25-HUB-01 Синтез: корень CLAW — это чужая грамматика имён, а не свободное слово | 2026-08-25 |
| [DR26-08-25-MACANTON-02-0740](research/DR26-08-25-MACANTON-02-0740-rezonansy-shumana-i-magnitosfera-zemli-fizika-izmereniya-vliyanie-na-t.md) | Резонансы Шумана и магнитосфера Земли: физика, измерения, влияние на технику и человека | 2026-08-25 |
| [DR26-08-25-MACANTON-05-0740](research/DR26-08-25-MACANTON-05-0740-partizanskoe-prodvizhenie-github-profilya-inzhenera-dlya-vidimosti-i-t.md) | Партизанское продвижение GitHub-профиля инженера для видимости и трудоустройства | 2026-08-25 |
| [DR26-08-25-MACANTON-06-0740](research/DR26-08-25-MACANTON-06-0740-b2b-chto-realno-povyshaet-konversiyu-da-zabukannyy-zvonok-telegram-dm.md) | B2B: что реально повышает конверсию «да» → забуканный звонок (Telegram DM, advisor-ask) | 2026-08-25 |
| [DR26-08-25-MACANTON-07-0740](research/DR26-08-25-MACANTON-07-0740-kak-nekoder-lou-kod-kontribyutor-stroit-kareru-i-offer-cherez-github-b.md) | Как некодер/лоу-код контрибьютор строит карьеру и оффер через GitHub без написания кода | 2026-08-25 |
| [DR26-08-25-MACANTON-09-0740](research/DR26-08-25-MACANTON-09-0740-sravnenie-novyh-llm-2026-glm-mimo-kimi-k3-claude-fable-5-opus-5-gpt-5.md) | Сравнение новых LLM 2026: GLM, MiMo, Kimi K3, Claude Fable 5/Opus 5, GPT-5.6 Sol | 2026-08-25 |
| [DR26-08-25-MACANTON-10-0740](research/DR26-08-25-MACANTON-10-0740-limity-deep-research-v-chatgpt-plus-pro-na-avgust-2026-i-chto-posle-is.md) | Лимиты Deep Research в ChatGPT Plus/Pro на август 2026 и что после исчерпания | 2026-08-25 |
| [DR26-08-25-MACANTON-12-0740](research/DR26-08-25-MACANTON-12-0740-granty-i-nonprofit-skidki-ot-google-microsoft-aws-walmart-costco-bofa.md) | Гранты и nonprofit-скидки от Google/Microsoft/AWS/Walmart/Costco/BofA — нужна ли US 501(c) | 2026-08-25 |
| [DR26-08-25-MACANTON-13-0740](research/DR26-08-25-MACANTON-13-0740-registratsiya-nonprofit-501-c-3-v-kalifornii-protsess-formy-sroki-serv.md) | Регистрация nonprofit 501(c)(3) в Калифорнии: процесс, формы, сроки, сервисы | 2026-08-25 |
| [DR26-08-25-MACANTON-15-0740](research/DR26-08-25-MACANTON-15-0740-venice-ai-vs-fanvue-sravnenie-finansirovaniya-otsenki-i-riskov-avg-202.md) | Venice.ai vs Fanvue: сравнение финансирования, оценки и рисков (авг. 2026) | 2026-08-25 |
| [DR26-08-25-MACANTON-16-0740](research/DR26-08-25-MACANTON-16-0740-google-antigravity-2-0-arhitektura-interfeysy-desktop-cli-headless-sdk.md) | Google Antigravity 2.0: архитектура, интерфейсы (Desktop/CLI/headless/SDK/Managed API), пр | 2026-08-25 |
| [DR26-08-24-MACANTON-01-0007](research/DR26-08-24-MACANTON-01-0007-zametnost-v-top-10-llm-vtoroe-kasanie-a-ne-obem-sintez-dr-0007.md) | Заметность в топ-10 LLM: второе касание, а не объём — синтез DR-0007 | 2026-08-24 |
| [DR26-08-15-HUB-01](research/DR26-08-15-HUB-01-browser-rail-cdp-chrome-i-screen-automation-rail-po-os-dlya-bezlyudnyh.md) | Browser rail (CDP/Chrome) и screen automation rail по ОС для безлюдных агентов | 2026-08-15 |
| [DR26-08-15-HUB-02](research/DR26-08-15-HUB-02-grabli-cdp-brauzer-rels-i-ekrannogo-kontrolya-dlya-ai-agentov-na-win-m.md) | Грабли CDP/браузер-рельс и экранного контроля для AI-агентов на Win/Mac/Linux (2025–2026) | 2026-08-15 |
| [DR26-08-14-MACANTON-01-2117](research/DR26-08-14-MACANTON-01-2117-brauzernaya-i-ekrannaya-relsa-dlya-mac16-i-flota-grabli-agentnyh-brauz.md) | браузерная и экранная рельса для Mac16 и флота — грабли агентных браузеров и экранного контроля | 2026-08-14 |
| [DR26-08-10-MACANTON-01-1154](research/DR26-08-10-MACANTON-01-1154-perplexity-kak-sedmaya-dr-relsa-rabotaet-tolko-pryamoy-api-i-on-platny.md) | Perplexity как седьмая DR-рельса — работает только прямой API, и он платный отдельно от подписки | 2026-08-12 |
| [DR26-08-04-ZB-14-2214](research/DR26-08-04-ZB-14-2214-geyt-po-intent-s-ogranichennym-fan-control.md) | гейт по intent с ограниченным fan-control | 2026-08-10 |
| [DR26-08-06-HUB-01-1055](research/DR26-08-06-HUB-01-1055-dr26-08-06-hub-01-1055-triz-chto-brat-chto-otkazat-i-gde-ona-pryamo-pr.md) | DR26-08-06-HUB-01-1055 — ТРИЗ: что брать, что отказать, и где она прямо противоречит АК-47 | 2026-08-06 |
| [DR26-08-06-HUB-02-1055](research/DR26-08-06-HUB-02-1055-dr26-08-06-hub-02-1055-5-pochemu-po-serii-chto-podtverdilos-v-nashem-t.md) | DR26-08-06-HUB-02-1055 — «5 почему» по серии: что подтвердилось в нашем ТЗ и две дыры, которых там не было | 2026-08-06 |
| [DR26-08-05-HUB-02-2156](research/DR26-08-05-HUB-02-2156-fb-graph-api-svoi-posty-s-lichnogo-profilya-chitayutsya-legalno-i-bez.md) | FB Graph API — свои посты с личного профиля читаются легально и без браузера, App Review не нужен | 2026-08-05 |
| [DR26-08-04-ZB-01-1437](research/DR26-08-04-ZB-01-1437-dr26-08-04-zb-01-1437-sintez-kitayskie-llm-kak-4-ya-para-glaz-ryadom-s.md) | DR26-08-04-ZB-01-1437 — синтез: китайские LLM как 4-я пара глаз рядом с Grok и Gemini | 2026-08-04 |
| [DR26-08-04-ZB-13-2207](research/DR26-08-04-ZB-13-2207-brauzernye-mcp-servery-sverh-firefox-karta-agentskih-dverey-avg-2026.md) | Браузерные MCP-серверы сверх Firefox: карта агентских дверей (авг. 2026) | 2026-08-04 |
| [DR26-07-31-MACANTON-04-2124](research/DR26-07-31-MACANTON-04-2124-sintez-dr-anthropic-ekvivalenta-promo-sidov-kone-vc-net-stroim-cpn-svo.md) | Синтез DR: Anthropic-эквивалента промо-сидов kone.vc НЕТ — строим CPN + свой лид-магнит | 2026-08-01 |
| [DR26-07-31-MACANTON-05-2135](research/DR26-07-31-MACANTON-05-2135-sintez-dr-oss-dveri-vne-vendorov-antikythera-i-google-pi-zhivye-sfi-mi.md) | Синтез DR: OSS-двери вне вендоров — Antikythera и Google Pi живые, SFI/MIT/Mila зеркала | 2026-08-01 |
| [DR26-08-01-MACANTON-01-558](research/DR26-08-01-MACANTON-01-558-kak-prihodyat-pervye-kontribyutory-v-neizvestnyy-oss-repo.md) | Как приходят первые контрибьюторы в неизвестный OSS-репо | 2026-08-01 |
| [DR26-07-29-MACANTON-01-1302](research/DR26-07-29-MACANTON-01-1302-sintez-dr-kontent-zavody-na-llm-agentah-konveyer-tselikom-okna-apruva.md) | Синтез DR: контент-заводы на LLM-агентах — конвейер целиком (окна апрува, валидация детектора, хранилище, дист | 2026-07-31 |
| [DR26-07-10-MACANTON-03](research/DR26-07-10-MACANTON-03-insight-idr-carlini-claude-nahodit-zero-day-verifikatsiya-pervoistochn.md) | Insight (ИДР): Carlini / Claude находит zero-day — верификация первоисточниками + разговорный материал под мис | 2026-07-30 |
| [DR26-07-30-MACANTON-01-1456](research/DR26-07-30-MACANTON-01-1456-sintez-dr-anti-ai-slop-humanizator-skill-ai-slop.md) | Синтез DR: анти-AI-slop хуманизатор → скилл ai-slop | 2026-07-30 |
| [DR26-07-27-ZB-03-2306](research/DR26-07-27-ZB-03-2306-seo-geo-karta-ploschadok-sintez-grok-heavy-github-kanonicheskiy-dom-ha.md) | SEO+GEO карта площадок — синтез Grok Heavy: GitHub канонический дом, Habr/VC подтверждены частично, HackerNoon | 2026-07-29 |
| [DR26-07-23-ZB-02](research/DR26-07-23-ZB-02-dr26-07-23-zb-02-sintez-tsifrovoy-dvoynik-iz-lichnogo-korpusa-metriki.md) | DR26-07-23-ZB-02 — Синтез: цифровой двойник из личного корпуса + метрики фиделити | 2026-07-28 |
| [DR26-07-26-ZB-03](research/DR26-07-26-ZB-03-panteon-vtorogo-mozga-karpaty-vs-luman-forte-matushak-milo-gwern-volfr.md) | Пантеон второго мозга — Карпаты vs Луман/Форте/Матушак/Мило/gwern/Вольфрам; что переносить в AI-first волт | 2026-07-28 |
| [DR26-07-27-HUB-01-2203](research/DR26-07-27-HUB-01-2203-format-always-loaded-faylov-spor-top-protiv-ploskogo-spiska-zakryt-fak.md) | Формат always-loaded файлов: спор «ТОП+§ против плоского списка» закрыт факторным замером — структура НЕ влияе | 2026-07-28 |
| [DR26-07-27-ZB-04-2349](research/DR26-07-27-ZB-04-2349-hackernoon-kak-rabochaya-ploschadka-sintez-3-vendorov-razvilka-hn-firs.md) | HackerNoon как рабочая площадка — синтез 3 вендоров: развилка HN-first решена третьим ответом | 2026-07-28 |
| [DR26-07-28-HUB-07-2338](research/DR26-07-28-HUB-07-2338-vliyanie-siney-galochki-verifikatsii-na-engagement-postov-v-facebook-i.md) | Влияние синей галочки верификации на engagement постов в Facebook/Instagram и X (Twitter) | 2026-07-28 |
| [DR26-07-28-HUB-10-2339](research/DR26-07-28-HUB-10-2339-grok-coding-grok-4-5-grok-build-ot-spacexai-vozmozhnosti-sliyanie-s-cu.md) | Grok Coding (Grok 4.5 / Grok Build) от SpaceXAI: возможности, слияние с Cursor, сравнение | 2026-07-28 |
| [DR26-07-28-HUB-14-2339](research/DR26-07-28-HUB-14-2339-approval-fatigue-i-task-drift-v-agentnom-ai-kodinge-kak-ih-lechat-v-20.md) | Approval fatigue и task-drift в агентном AI-кодинге: как их лечат в 2025–2026 | 2026-07-28 |
| [DR26-07-28-HUB-16-2339](research/DR26-07-28-HUB-16-2339-vybor-istochnika-signala-intent-to-buy-dlya-ai-crm-radar-vozmozhnostey.md) | Выбор источника сигнала intent-to-buy для AI-CRM «Радар возможностей» (крипто/Web3-база) | 2026-07-28 |
| [DR26-07-28-HUB-25-2339](research/DR26-07-28-HUB-25-2339-nua-rudel-kak-sloy-skill-intelligence-dlya-claude-code-i-codex-demo-st.md) | Nua/Rudel как слой skill-intelligence для Claude Code и Codex — демо-сценарий и риски | 2026-07-28 |
| [DR26-07-26-ZB-05](research/DR26-07-26-ZB-05-analogi-obsidian-2026-nuzhen-li-gui-esli-glavnyy-chitatel-ai-mnogomern.md) | Аналоги Obsidian 2026 — нужен ли GUI, если главный читатель AI; многомерная перелинковка на 226k заметок | 2026-07-26 |
| [DR26-07-25-HUB-01-2126](research/DR26-07-25-HUB-01-2126-doktrina-razmescheniya-rutin-v-lichnom-ai-flote-vps-yakor-vs-desktop-h.md) | Доктрина размещения рутин в личном AI-флоте: VPS-якорь vs десктоп-хаб vs ноуты | 2026-07-25 |
| [DR26-07-07-MACB-02](research/DR26-07-07-MACB-02-onbording-pitch-vtorogo-mozga-dlya-netehnichnyh-rol-identichnost-claud.md) | Онбординг-питч «второго мозга» для нетехничных + роль-идентичность Claude-ведомого | 2026-07-21 |
| [DR26-07-14-MACB-01](research/DR26-07-14-MACB-01-ne-zhdat-hab-rasscheplenie-3-roley-haba-gpu-reindeks-control-plane-sin.md) | «Не ждать хаб»: расщепление 3 ролей хаба (GPU-реиндекс / control-plane / single-writer-мёрдж) на 3 дома | 2026-07-21 |
| [DR26-07-15-HUB-01](research/DR26-07-15-HUB-01-dr-sintez-nadezhnyy-nochnoy-eksport-dialogov-grok-i-gemini-v-volt-arhi.md) | DR-синтез: надёжный ночной экспорт диалогов Grok и Gemini в волт (архитектура импортёров) | 2026-07-21 |
| [DR26-07-16-MACANTON-01-1533](research/DR26-07-16-MACANTON-01-1533-karta-oss-kontributsiy-v-ekosistemu-anthropic-gde-i-kak-kontribyutit-c.md) | Карта OSS-контрибуций в экосистему Anthropic — где и как контрибьютить, чтобы заметили | 2026-07-21 |
| [DR26-07-21-HUB-02](research/DR26-07-21-HUB-02-grok-heavy-kak-dvizhok-deep-research-svodnaya-metodika-sintez-2-vendor.md) | Grok Heavy как движок Deep Research — сводная методика (синтез 2 вендоров) | 2026-07-21 |
| [DR26-07-14-HUB-01](research/DR26-07-14-HUB-01-troyanskaya-alfa-prizma-karantina-dlya-otravlennogo-znaniya.md) | Троянская альфа — призма карантина для отравленного знания | 2026-07-14 |
| [DR26-07-14-HUB-06](research/DR26-07-14-HUB-06-inzheneriya-bezopasnosti-llm-agentov-vektory-atak-zaschita-ishodyaschi.md) | Инженерия безопасности LLM-агентов: векторы атак, защита исходящих артефактов, протоколы к | 2026-07-14 |
| [DR26-07-14-HUB-12](research/DR26-07-14-HUB-12-rynok-i-postavschiki-vokrug-openclaw-setapy-integratory-riski-i-altern.md) | Рынок и поставщики вокруг OpenClaw: сетапы, интеграторы, риски и альтернативы | 2026-07-14 |
| [DR26-07-11-HUB-03](research/DR26-07-11-HUB-03-bezopasnost-llm-agentov-ishodyaschie-artefakty-prompt-inektsii-huki-pr.md) | Безопасность LLM-агентов: исходящие артефакты, промпт-инъекции, хуки, протокол A2A | 2026-07-11 |
| [DR26-07-11-HUB-04](research/DR26-07-11-HUB-04-bezopasnost-publikatsii-for-robots-md-agents-md-i-zaschita-flota-claud.md) | Безопасность публикации FOR-ROBOTS.md/AGENTS.md и защита флота Claude Code агентов от prom | 2026-07-11 |
| [DR26-07-11-MAYAK-01](research/DR26-07-11-MAYAK-01-dr26-07-11-mayak-01-telegram-relsy-dlya-agent-flota-karta-optsiy-ban-r.md) | DR26-07-11-MAYAK-01 — Telegram-рельсы для агент-флота: карта опций, бан-риск, вердикт | 2026-07-11 |
| [DR26-07-10-MACB-01](research/DR26-07-10-MACB-01-flot-syncthing-chinit-tyuningom-ili-drobit-na-3-sloya-dannye-konfig-sh.md) | Флот Syncthing: чинить тюнингом или дробить на 3 слоя (данные/конфиг/шина) | 2026-07-10 |
| [DR26-07-05-HUB-05](research/DR26-07-05-HUB-05-dr26-07-05-hub-05-sintez-interaktiv-auditorii-konversiya-build-in-publ.md) | DR26-07-05-HUB-05 — Синтез: интерактив аудитории + конверсия build-in-public в найм DevRel (Anthropic/OpenAI) | 2026-07-07 |
| [DR26-07-07-HUB-05](research/DR26-07-07-HUB-05-arhitektura-fleet-wide-pamyati-dlya-multi-mashinnoy-claude-sistemy-per.md) | Архитектура fleet-wide памяти для мульти-машинной Claude-системы (per-node namespace vs gi | 2026-07-07 |
| [DR26-07-07-HUB-07](research/DR26-07-07-HUB-07-kanon-distributsiya-skriptov-na-geterogennom-flote-windows-hab-win-mac.md) | Канон-дистрибуция скриптов на гетерогенном флоте (Windows хаб + Win/macOS узлы, Syncthing) | 2026-07-07 |
| [DR26-07-07-HUB-09](research/DR26-07-07-HUB-09-mozg-kak-servis-rag-poisk-haba-cherez-http-mcp-api-dlya-flota-claude-a.md) | Мозг как сервис: RAG-поиск хаба через HTTP/MCP-API для флота Claude-агентов | 2026-07-07 |
| [DR26-07-07-MACB-03](research/DR26-07-07-MACB-03-alternativy-syncthing-dlya-multi-mashinnoy-ai-flotilii-chinit-ili-meny.md) | Альтернативы Syncthing для мульти-машинной AI-флотилии: чинить или менять файловую рельсу | 2026-07-07 |
| [DR26-07-07-MACB-04](research/DR26-07-07-MACB-04-adopt-framework-dokazatelnoe-testirovanie-i-vnedrenie-vneshney-alfy-id.md) | ADOPT framework — доказательное тестирование и внедрение внешней альфы (idea→test→trial→im | 2026-07-07 |
| [DR26-07-06-HUB-02](research/DR26-07-06-HUB-02-priemy-vovlekayuschih-vstavok-voprosov-dlya-serializovannogo-build-in.md) | Приёмы вовлекающих вставок-вопросов для сериализованного build-in-public дневника (The Jou | 2026-07-06 |
| [DR26-07-06-HUB-04](research/DR26-07-06-HUB-04-vizualnaya-tipografika-github-markdown-dlya-serializovannoy-knigi-the.md) | Визуальная типографика GitHub-markdown для сериализованной книги (The Journey) | 2026-07-06 |
| [DR26-07-06-ZB-01](research/DR26-07-06-ZB-01-vybor-signalnogo-istochnika-intent-to-buy-dlya-ai-crm-radar-vozmozhnos.md) | Выбор сигнального источника intent-to-buy для AI-CRM «Радар возможностей» (крипто/Web3) | 2026-07-06 |
| [DR26-07-05-HUB-08](research/DR26-07-05-HUB-08-pleybuk-near-zero-downtime-migratsii-docker-steka-sayt-crm-dengi-s-het.md) | Плейбук near-zero-downtime миграции Docker-стека (сайт+CRM, деньги) с Hetzner Dedicated на | 2026-07-05 |
| [DR26-07-05-ZB-01](research/DR26-07-05-ZB-01-non-profit-feasibility-oformlenie-vs-realnye-donaty-god-1-dlya-ai-educ.md) | Non-profit feasibility: оформление vs реальные донаты год-1 для AI-education проекта | 2026-07-05 |
| [DR26-07-04-HUB-05](research/DR26-07-04-HUB-05-zhurnal-zadach-done-undone-dlya-claude-code-markdown-v-obsidian-vs-bea.md) | Журнал задач done+undone для Claude Code: markdown-в-Obsidian vs Beads/Backlog.md/Task Mas | 2026-07-04 |
| [DR26-07-04-HUB-08](research/DR26-07-04-HUB-08-zhurnal-zadach-done-undone-dlya-claude-code-markdown-in-obsidian-vs-be.md) | Журнал задач done+undone для Claude Code: markdown-in-Obsidian vs Beads/Task Master/Backlo | 2026-07-04 |
| [DR26-07-04-ZB-04](research/DR26-07-04-ZB-04-monetizatsiya-ai-native-agentstva-odnogo-cheloveka-vybor-pervogo-vekto.md) | Монетизация AI-native агентства одного человека: выбор первого вектора | 2026-07-04 |
| [DR26-07-01-HUB-01](research/DR26-07-01-HUB-01-rekomendatsii-anthropic-dlya-sistemnyh-podskazok-claude.md) | Рекомендации Anthropic для системных подсказок Claude | 2026-07-01 |
| [DR26-07-01-ZB-04](research/DR26-07-01-ZB-04-deshevaya-arhitektura-negativnogo-znaniya-pamyati-provalov-dlya-koding.md) | Дешёвая архитектура «негативного знания» / памяти провалов для кодинг-агентов | 2026-07-01 |
| [DR26-06-30-HUB-02](research/DR26-06-30-HUB-02-shablon-prompta-dlya-generatsii-tseplyayuschih-tvit-tizerov-hukov.md) | Шаблон промпта для генерации цепляющих твит-тизеров (хуков) | 2026-06-30 |
| [DR26-06-30-HUB-03](research/DR26-06-30-HUB-03-ofitsialnye-api-facebook-meta-i-x-twitter-2025-2026-limity-posting-mon.md) | Официальные API Facebook/Meta и X(Twitter) 2025-2026: лимиты, постинг, мониторинг, анти-ба | 2026-06-30 |
| [DR26-06-30-HUB-04](research/DR26-06-30-HUB-04-prichiny-razrastaniya-claude-md-kontekstnyh-faylov-i-tehniki-ih-optimi.md) | Причины разрастания CLAUDE.md/контекстных файлов и техники их оптимизации | 2026-06-30 |
| [DR26-06-29-HUB-01](research/DR26-06-29-HUB-01-tokenizatsiya-russkogo-vs-angliyskogo-i-yazyk-sistemnogo-prompta-llm.md) | Токенизация русского vs английского и язык системного промпта LLM | 2026-06-29 |
| [DR26-06-28-HUB-02](research/DR26-06-28-HUB-02-arhitektura-multi-agentnoy-sistemy-s-vault-kak-edinym-hranilischem-zna.md) | Архитектура мульти-агентной системы с Vault как единым хранилищем знаний, доступов и памят | 2026-06-28 |
| [DR26-06-28-HUB-03](research/DR26-06-28-HUB-03-razbor-kommentariya-pro-obsidian-claudian-mempalace-hermes-kak-trehslo.md) | Разбор комментария про Obsidian+Claudian+MemPalace+Hermes как «трёхслойную память» | 2026-06-28 |
| [DR26-06-26-HUB-02](research/DR26-06-26-HUB-02-katalog-ai-servisov-dlya-monetizatsii-domashnih-gpu-2x-rtx-3090-v-2026.md) | Каталог AI-сервисов для монетизации домашних GPU (2x RTX 3090) в 2026 | 2026-06-26 |
| [DR26-06-26-HUB-03](research/DR26-06-26-HUB-03-sravnenie-kanalov-svyazi-i-nadezhnost-mezhagentnoy-kommunikatsii-mezhd.md) | Сравнение каналов связи и надёжность межагентной коммуникации между машинами Антона | 2026-06-26 |
| [DR26-06-26-HUB-04](research/DR26-06-26-HUB-04-otkazoustoychivost-llm-infrastruktury-failover-mezhdu-claude-opus-sonn.md) | Отказоустойчивость LLM-инфраструктуры: failover между Claude Opus, Sonnet и локальной LLM | 2026-06-26 |
| [DR26-06-26-HUB-07](research/DR26-06-26-HUB-07-sravnenie-messendzher-kanalov-i-modeley-identichnosti-dlya-multi-agent.md) | Сравнение мессенджер-каналов и моделей идентичности для мульти-агентных Claude-команд | 2026-06-26 |
| [DR26-06-26-HUB-08](research/DR26-06-26-HUB-08-inventarizatsiya-i-stress-testirovanie-b-u-gpu-rtx-3090-5060ti-pered-p.md) | Инвентаризация и стресс-тестирование б/у GPU (RTX 3090, 5060Ti) перед покупкой | 2026-06-26 |
| [DR26-06-25-HUB-03](research/DR26-06-25-HUB-03-aktivnye-loty-rtx-3090-4090-24gb-na-ebay-risk-tsena-i-dostavka-v-lissa.md) | Активные лоты RTX 3090/4090 24GB на eBay: риск, цена и доставка в Лиссабон | 2026-06-25 |
| [DR26-06-16-LEG-01](research/DR26-06-16-LEG-01-arhitektura-notebooklm-poverh-obsidian-volta-i-claude-code-dlya-tsifro.md) | Архитектура NotebookLM поверх Obsidian-волта и Claude Code для цифрового двойника | 2026-06-16 |
| [DR26-06-14-LEG-01](research/DR26-06-14-LEG-01-personalizatsiya-cloud-code-i-agentnyh-kodovyh-sred-kak-stroit-lichnos.md) | Персонализация Cloud Code и агентных кодовых сред: как строить 'личность' AI-агента безопа | 2026-06-14 |
| [DR26-05-01-HUB-01](research/DR26-05-01-HUB-01-rynok-i-postavschiki-vokrug-openclaw-setapy-integratory-riski-i-altern.md) | Рынок и поставщики вокруг OpenClaw: сетапы, интеграторы, риски и альтернативы | 2026-05-01 |
| [DR26-07-14-FLEE-01](research/DR26-07-14-FLEE-01-sintez-konsensus-dr26-07-14-flee-01-nadezhnaya-bezlyudnaya-orkestratsi.md) | Синтез-консенсус DR26-07-14-FLEE-01 — надёжная безлюдная оркестрация DR-fanout |  |
| [DR26-07-16-HUB-03](research/DR26-07-16-HUB-03-dr26-07-16-hub-03-synthesis-safe-fleet-skill-autonomy-supply-chain-rai.md) | DR26-07-16-HUB-03 — Synthesis: safe fleet skill autonomy (supply-chain rails) |  |
| [DR26-07-21-HUB-01-0755](research/DR26-07-21-HUB-01-0755-codex-cli-marshrutizatsiya-skorosti-myshleniya-fast-deep-lane-i-mehani.md) | Codex CLI — маршрутизация скорости мышления (fast/deep lane) и механика квот Max-подписки |  |
| [DR26-07-22-ZB-01-1948](research/DR26-07-22-ZB-01-1948-openrouter-prakticheskiy-gid-iyul-2026-sintez-konsensus-3-vendornogo-d.md) | OpenRouter практический гид (июль 2026) — синтез-консенсус 3-вендорного DR |  |
| [DR26-07-26-ZB-01](research/DR26-07-26-ZB-01-alfa-iz-ai-filmov-chto-iz-ghost-in-the-shell-blade-runner-her-realno-s.md) | Альфа из AI-фильмов: что из Ghost in the Shell / Blade Runner / Her реально строится в 2026 (DR26-07-26-ZB-01) |  |
| [DR26-07-26-ZB-02](research/DR26-07-26-ZB-02-alfa-iz-yuvalya-harari-chto-zabrat-v-sistemu-a-chto-trep-dr26-07-26-zb.md) | Альфа из Юваля Харари: что забрать в систему, а что трёп (DR26-07-26-ZB-02) |  |
| [DR26-07-26-ZB-04](research/DR26-07-26-ZB-04-sintez-dr26-07-26-zb-04-neyronauka-pamyati-chto-kopirovat-v-tsifrovoy.md) | Синтез DR26-07-26-ZB-04 — нейронаука памяти: что копировать в цифровой мозг, а что категорически нет |  |
| [DR26-07-29-MACANTON-02-1537](research/DR26-07-29-MACANTON-02-1537-partizanskiy-github-sintez-dr26-07-29-macanton-02-1537.md) | Партизанский GitHub — синтез DR26-07-29-MACANTON-02-1537 |  |
| [DR26-07-31-MACANTON-03-2122](research/DR26-07-31-MACANTON-03-2122-omniroute-konsensus-treh-rels-nashi-zamery-svod-04-08-2026.md) | OmniRoute — КОНСЕНСУС ТРЁХ РЕЛЬС + наши замеры (свод 04.08.2026) |  |
| [DR26-08-01-MACANTON-01-0631](research/DR26-08-01-MACANTON-01-0631-brauzernaya-relsa-agenta-chemu-uchat-openclaw-i-hermes-sintez-dr26-08.md) | Браузерная рельса агента: чему учат OpenClaw и Hermes — синтез DR26-08-01-MACANTON-01-0631 |  |
| [DR26-08-01-MACANTON-02-726](research/DR26-08-01-MACANTON-02-726-dieta-mcp-i-sessiy-claude-code-chto-realno-est-u-vendora-a-chego-net.md) | Диета MCP и сессий Claude Code: что реально есть у вендора, а чего нет |  |
| [DR26-08-01-MACANTON-02-727](research/DR26-08-01-MACANTON-02-727-substack-dlya-laboratorii-bez-email-bazy-brat-ili-net-v-kakom-formate.md) | Substack для лаборатории без email-базы: брать или нет, в каком формате, по каким цифрам |  |
| [DR26-08-04-ZB-03-1552](research/DR26-08-04-ZB-03-1552-sintez-dr26-08-04-zb-03-ack-protokol-flota-chinit-semantiku-a-ne-trans.md) | Синтез DR26-08-04-ZB-03 — ACK-протокол флота: чинить семантику, а не транспорт |  |
| [DR26-08-04-ZB-08-1744](research/DR26-08-04-ZB-08-1744-sintez-dr26-08-04-zb-08-geo-analitika-po-origin-logam-zrelogo-oss-net.md) | Синтез DR26-08-04-ZB-08 — GEO-аналитика по origin-логам: зрелого OSS нет, дом инструмента = свой репо |  |
| [DR26-08-04-ZB-09-1803](research/DR26-08-04-ZB-09-1803-sintez-dr26-08-04-zb-09-put-v-otvety-ai-uzkoe-mesto-indeks-i-vneshnie.md) | Синтез DR26-08-04-ZB-09 — путь в ответы AI: узкое место = ИНДЕКС и внешние ссылки, не краул |  |
| [DR26-08-04-ZB-12-2205](research/DR26-08-04-ZB-12-2205-sintez-dr26-08-04-zb-12-golos-v-vesa-cpt-na-base-chekpointe-a-ne-vendo.md) | Синтез DR26-08-04-ZB-12 - голос в веса: CPT на BASE-чекпоинте, а не вендорский fine-tune |  |
| [DR26-08-14-NAT-01-0941](research/DR26-08-14-NAT-01-0941-sintez-kak-malenkoy-ai-laboratorii-zahodit-na-habr.md) | Синтез: как маленькой AI-лаборатории заходить на Хабр |  |
| [DR26-08-14-NAT-03-1248](research/DR26-08-14-NAT-03-1248-synthesis-neangloyazychnaya-distributsiya-agent-skills.md) | SYNTHESIS: неанглоязычная дистрибуция Agent Skills |  |
| [DR26-08-14-ZB-01-0159](research/DR26-08-14-ZB-01-0159-synthesis-ai-native-premium-servisy-dlya-sostoyatelnoy-russkoyazychnoy.md) | SYNTHESIS: AI-native премиум-сервисы для состоятельной русскоязычной диаспоры вне РФ |  |
| [DR26-08-16-MACANTON-01-0731](research/DR26-08-16-MACANTON-01-0731-dr26-08-16-macanton-01-0731-codex-claude-nad-odnim-voltom-sintez-4-rel.md) | DR26-08-16-MACANTON-01-0731 · Codex+Claude над одним волтом — синтез 4 рельс |  |
| [DR26-08-21-HUB-02-1609](research/DR26-08-21-HUB-02-1609-ekonomika-sinteticheskih-sotrudnikov-chto-iz-tezisa-90-na-tokeny-mozhn.md) | Экономика синтетических сотрудников — что из тезиса «90% на токены» можно публиковать |  |
| [DR26-08-26-HUB-01-0727](research/DR26-08-26-HUB-01-0727-smb-mid-market-ai-gipoteza-1-oprovergnuta-gorizontalnyy-vtoroy-mozg-dl.md) | SMB/mid-market AI: гипотеза «<1%» опровергнута, горизонтальный «второй мозг для SMB» — слабейшая упаковка |  |
| [DR26-08-26-HUB-02-0727](research/DR26-08-26-HUB-02-0727-karta-agentskogo-sekyuriti-2024-2026-tri-perepolnennye-polki-odna-pust.md) | Карта агентского секюрити 2024-2026: три переполненные полки + одна пустая (fleet control plane) — наш клин |  |
| [DR26-08-26-HUB-03-0935](research/DR26-08-26-HUB-03-0935-dr-sintez-optimizatsiya-retro-i-kompakta-sota-szhatiya-konteksta-bench.md) | ДР-синтез: оптимизация ретро и компакта (SOTA сжатия контекста, бенчмарки, апгрейды) |  |
| [DR26-08-29-ZB-01-0856](research/DR26-08-29-ZB-01-0856-korporativnyy-vtoroy-mozg-vozrazhenie-oprovergnuto-po-suti-verno-tolko.md) | Корпоративный второй мозг: возражение опровергнуто по сути, верно только про СЛОВО; дверь = память для агентов |  |
| [DR26-09-04-HUB-02-2326](research/DR26-09-04-HUB-02-2326-bb-dva-proekta-s-odnim-imenem-chto-iz-harnesa-browserbase-brat-a-chto.md) | bb: два проекта с одним именем — что из харнеса Browserbase брать, а что у нас уже стоит |  |
| [DR26-09-14-ZB-10-2009](research/DR26-09-14-ZB-10-2009-devrel-developer-education-v-ai-laboratorii-sobiratelnyy-portret.md) | DevRel / Developer Education в AI-лаборатории: собирательный портрет |  |
| [DR26-09-14-ZB-13-2009](research/DR26-09-14-ZB-13-2009-steyblkoiny-vs-kriptobirzhi-vs-hedzh-fondy-gde-profil-kripto-faundera.md) | Стейблкоины vs криптобиржи vs хедж-фонды: где профиль крипто-фаундера заходит легче |  |
| [DR26-09-14-ZB-14-2009](research/DR26-09-14-ZB-14-2009-inkubatory-akseleratory-i-issledovatelskie-roli-v-laboratorii-bez-ml-p.md) | Инкубаторы/акселераторы и исследовательские роли в лаборатории без ML-PhD |  |
| [DR26-09-15-HUB-01-1111](research/DR26-09-15-HUB-01-1111-stoit-li-nepreryvnaya-zapis-ekrana-svoey-tseny-esli-zvuk-i-tekst-uzhe.md) | Стоит ли непрерывная запись экрана своей цены, если звук и текст уже есть |  |
| [DR26-09-15-HUB-05-1826](research/DR26-09-15-HUB-05-1826-kak-vesti-sebya-v-semi-komnatah-intervyu-povedencheskaya-mehanika-dr26.md) | Как ВЕСТИ СЕБЯ в семи комнатах интервью: поведенческая механика (DR26-09-15-HUB-05-1826) |  |
| [DR26-09-15-MACANTON-02-1229](research/DR26-09-15-MACANTON-02-1229-sintez-dr26-09-15-macanton-02-1229-ai-vizionery-slova-protiv-stavok-pr.md) | Синтез DR26-09-15-MACANTON-02-1229 — AI-визионеры: слова против ставок, прогноз 2026-2030, двери для внешнего  |  |
| [DR26-09-16-MACANTON-02-0453](research/DR26-09-16-MACANTON-02-0453-sintez-dr26-09-16-macanton-02-0453-vtoraya-pamyat-kakie-repo-vzyat-v-g.md) | Синтез DR26-09-16-MACANTON-02-0453 — вторая память: какие репо взять в Graph RAG над волтом, какие тесты стави |  |
| [DR26-09-22-ZB-01-1143](research/DR26-09-22-ZB-01-1143-dr-zb-01-1143-ai-compute-provaydery-neocloud-kak-rabotodateli-sintez.md) | DR ZB-01-1143: AI-compute провайдеры (neocloud) как работодатели — синтез |  |
| [DR26-10-02-HUB-02-1811](research/DR26-10-02-HUB-02-1811-dr26-10-02-hub-02-github-kak-vtoraya-shina-razdelenie-volta-sobytiynoe.md) | DR26-10-02-HUB-02: GitHub как вторая шина + разделение волта + событийное пробуждение — синтез 4/6 (кворум) |  |
| [DR26-10-18-HUB-02-0542](research/DR26-10-18-HUB-02-0542-fabrika-podkastov-notebooklm-na-vse-platformy-sintez-dr-18-10-2026.md) | Фабрика подкастов NotebookLM на все платформы (синтез ДР, 18.10.2026) |  |
| [DR26-10-22-MACANTON-02-1416](research/DR26-10-22-MACANTON-02-1416-dr26-10-22-macanton-02-1416-chuzhaya-distributsiya-sgm-i-put-k-1000-zv.md) | DR26-10-22-MACANTON-02-1416: чужая дистрибуция sgm и путь к 1000 звёздам (синтез 4 ног) |  |
| [DR26-10-23-ZB-01-2006](research/DR26-10-23-ZB-01-2006-chto-flot-mozhet-dostich-cherez-ssh-sintez-5-vendorov.md) | Что флот может достичь через SSH: синтез 5 вендоров |  |
| [DR26-10-25-HUB-02-1107](research/DR26-10-25-HUB-02-1107-svyazka-claude-code-codex-na-odnoy-mashine-sintez-dr-dr26-10-25-hub-02.md) | Связка Claude Code + Codex на одной машине: синтез ДР DR26-10-25-HUB-02-1107 |  |
| [DR26-11-01-MACPRO192-01-1537](research/DR26-11-01-MACPRO192-01-1537-monitoring-nagruzki-flota-pod-llm-agentami-sintez-dr26-11-01-macpro192.md) | Мониторинг нагрузки флота под LLM-агентами: синтез DR26-11-01-MACPRO192-01-1537 |  |
| [DR26-11-03-HUB-03-1102](research/DR26-11-03-HUB-03-1102-dr-chto-konkretno-delaet-anima-labs-v-pamyati-agentov.md) | ДР: что конкретно делает Anima Labs в памяти агентов |  |
| [DR26-11-11-ZB-01-1753](research/DR26-11-11-ZB-01-1753-dr26-11-11-zb-01-1753-kakie-mcp-konnektory-brat-pod-nashi-zadachi.md) | DR26-11-11-ZB-01-1753 — какие MCP-коннекторы брать под наши задачи |  |
| [DR26-11-12-HUB-01-0234](research/DR26-11-12-HUB-01-0234-dr26-11-12-hub-01-0234-konnektory-pod-dyry-flota-i-verdikt-po-x-api.md) | DR26-11-12-HUB-01-0234: коннекторы под дыры флота и вердикт по X API |  |
| [DR26-11-12-HUB-02-1343](research/DR26-11-12-HUB-02-1343-tiktok-i-sotsseti-vred-umnoe-ispolzovanie-gde-auditoriya-obucheniya-ii.md) | TikTok и соцсети: вред, умное использование, где аудитория обучения ИИ и сколько платят |  |
| [DR26-11-15-MACSTUDIOM4-01-1401](research/DR26-11-15-MACSTUDIOM4-01-1401-sintez-dr-pereliv-auditorii-mezhdu-tiktok-instagram-threads-i-x.md) | Синтез ДР: перелив аудитории между TikTok, Instagram, Threads и X |  |
| [DR26-11-17-MACANTON-01-1941](research/DR26-11-17-MACANTON-01-1941-katalogi-skillov-i-mcp-tulzov-kto-na-chem-zarabatyvaet-i-chto-realno-d.md) | Каталоги скиллов и MCP-тулзов: кто на чём зарабатывает и что реально даёт листинг (синтез ДР) |  |
| [DR26-11-22-MACPRO192-01-2003](research/DR26-11-22-MACPRO192-01-2003-claude-code-bez-slepogo-doveriya.md) | Claude Code без слепого доверия |  |
| [DR26-12-08-MACSTUDIOM4-05-1518](research/DR26-12-08-MACSTUDIOM4-05-1518-coreweave-forge-fine-tune-i-evals-agentov-sintez-dr26-12-08-macstudiom.md) | CoreWeave Forge: fine-tune и evals агентов (синтез DR26-12-08-MACSTUDIOM4-05-1518) |  |
| [DR26-12-12-MACSTUDIOM4-03-1430](research/DR26-12-12-MACSTUDIOM4-03-1430-dr-rvy-moats-ii-startapov-2024-2026-i-rynok-pamyati-dlya-ii.md) | ДР: рвы (moats) ИИ-стартапов 2024–2026 и рынок памяти для ИИ |  |
| [DR26-12-16-HUB-02-0909](research/DR26-12-16-HUB-02-0909-intent-aligner-zhe-zhang-kod-kanareyka-pr-i-konkurenty.md) | intent-aligner (Zhe Zhang): код, канарейка, PR и конкуренты |  |
| [DR26-12-16-HUB-03-1216](research/DR26-12-16-HUB-03-1216-bystrorastuschie-oss-v-agentah-pamyati-orkestratsii-i-bezopasnosti-ii.md) | Быстрорастущие OSS в агентах, памяти, оркестрации и безопасности ИИ: куда зайти бизнес-кофаундером (синтез 4 н |  |
| [DR26-12-16-HUB-04-1216](research/DR26-12-16-HUB-04-1216-chto-organicheski-rastet-v-mire-vne-github-i-kuda-zayti-partnerom-sint.md) | Что органически растёт в мире вне GitHub и куда зайти партнёром (синтез 4 ног из 6) |  |
| [DR26-12-17-MACSTUDIOM4-08-0812](research/DR26-12-17-MACSTUDIOM4-08-0812-kak-open-source-startapy-v-nishah-agentov-monetiziruyutsya-i-reyzyat-s.md) | Как open-source стартапы в нишах агентов монетизируются и рейзят (синтез 4 ног из 6, кворум) |  |
| [DR26-12-21-MACSTUDIOM4-03-1115](research/DR26-12-21-MACSTUDIOM4-03-1115-dr-konveyery-koda-i-orkestratsiya-agentov-7-roley-testirovschik-troyka.md) | ДР: конвейеры кода и оркестрация агентов (7 ролей, тестировщик-тройка, замок) |  |
| [DR26-12-21-MACSTUDIOM4-04-1723](research/DR26-12-21-MACSTUDIOM4-04-1723-dr-kak-kodovomu-agentu-ponyat-zamysel-cheloveka-dr26-12-21-macstudiom4.md) | ДР: как кодовому агенту понять замысел человека (DR26-12-21-MACSTUDIOM4-04-1723) |  |
| [DR26-12-21-MACSTUDIOM4-05-1817](research/DR26-12-21-MACSTUDIOM4-05-1817-roy-agentov-bez-prismotra-kak-derzhat-kachestvo.md) | Рой агентов без присмотра: как держать качество |  |

---

<!--ecosystem-map:start-->

## 🧩 One piece of a working system

This repository is one piece lifted out of a live operation: one engineer running a fleet of
machines, built with Claude as implementation collaborator; the machines reach consensus with
each other and wake the human only for money or the irreversible. It was extracted after it
survived production, not written as a demo — and it runs on its own: nothing here phones home
to the rest.

**See how the whole thing fits together → [SYSTEM.md](https://github.com/tonydzi/tonydzi/blob/main/SYSTEM.md)**

<!--ecosystem-map:end-->

## AI contributors

This project is built by a human + AI team, and the git log says so: Claude writes most of
the code, Codex and Grok review it, Gemini feeds the research. Each is credited on a commit
**only if its output changed that commit's content** — no decorative credits. Lab-wide
policy, one source for every repo: [AI-CONTRIBUTORS.md](https://github.com/tonydzi/.github/blob/main/AI-CONTRIBUTORS.md).
