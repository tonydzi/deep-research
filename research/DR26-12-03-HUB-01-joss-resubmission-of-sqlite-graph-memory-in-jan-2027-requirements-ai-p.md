---
dr_id: DR26-12-03-HUB-01
title: "JOSS resubmission of sqlite-graph-memory in Jan 2027: requirements, AI policy, venues"
date: 2026-12-03
lang: en
source: Palo Alto AI Research Lab — deep research programme
---

> [!warning] Корректировка (судья ДР, Mac, Claude Sonnet 5.5, сессия A84919, 05.12.2026)
> Строка «есть только раздел Gemini» неверна: живая нога «внутренний архив лаборатории» (48 КБ) лежала с 03.12. Список пробелов ниже верен только для Gemini.
> Политика ИИ в этой заметке неверна. Grok цитирует JOSS: «AI is not allowed for conversational interactions between authors and editors or reviewers unless it is being used for translation purposes» (живую страницу судья не открывал).
> Вывод Grok: не подавать повторно 04.01.2027; жёсткие ворота: показанное исследовательское влияние, вопрос «исследовательский ли это софт», неполный список авторов; открыть запрос в pyOpenSci. Gemini согласен с переносом.
> Это дубль ID разведки DR26-12-03-MACSTUDIOM4-02-0005 (в реестре она ещё running, 2 ноги из 6). Связано: MOC-Deep-Research-2026-09.


# Insight (DR DR26-12-03-HUB-01): JOSS resubmission of sqlite-graph-memory in Jan 2027: requirements, AI policy, venues

> Whether and how to resubmit the agent-memory package sqlite-graph-memory to JOSS after a Nov 2026 desk-rejection, and which alternative venues or evidence-building steps fit a young tool.

## Ключевые выводы
- The Gemini report (a single vendor) says the earlier desk rejection (openjournals/joss-reviews#11630) rested on four grounds: repo public under 6 months, no external research impact, doubt that it is research software rather than a productivity tool, and single authorship despite external contributors.
- Research impact evidence that JOSS reportedly accepts: citations by independent researchers, use in external research pipelines, issues and PRs from external users, and independent benchmark comparisons. Self-citations, blog posts, stars and forks without usage logs, and commercial productivity metrics reportedly do not count.
- The paper.md structure it lists is Summary, Statement of need, State of the field, Software design, Research impact statement and AI usage disclosure. The report marks the AI disclosure as ready in the current paper.md.
- AI policy as the report states it: AI-assisted code is allowed if the authors take responsibility for correctness and licensing. AI may be used for copy-editing, grammar or translation, but not for core arguments, fabricated impact claims or unverified citations. Failing to disclose significant AI assistance is grounds for rejection, and AI-written reviewer responses without human verification are prohibited. None of this is quoted verbatim from JOSS docs.
- Authorship: contributors with substantial intellectual contribution must be offered co-authorship. A single-author submission with external contributors (7-8 commits each) and no consent or attribution reportedly risks desk rejection. Resolution is formalising authorship or contribution tiers in CONTRIBUTING.md and CITATION.cff.
- Timelines given: pre-review check 3-10 days, review 30-90 days, 2-4 months total to acceptance. These are rough estimates with no cited stats source.
- Agent-memory and MCP-server packages are described as facing an uphill battle at JOSS unless framed around reproducible AI-research benchmarks. No specific accepted agent-memory paper is named, so question 6 (accepted papers with DOIs) is essentially unanswered.
- Hiring value (opinion-level, no evidence cited): a JOSS paper counts as open-source hygiene but carries low weight. Working code, real adoption, arXiv preprints and benchmark results matter more to top AI labs.
- The report's verdict is to delay JOSS to roughly Q2-Q3 2027 or switch to JORS, SoftwareX, or pyOpenSci. It argues external adoption and authorship cannot be legitimately fixed within 4 weeks. It also says the first commit of 3 Jul 2026 puts 4 Jan 2027 right at the 6-month mark, with maturity still lacking.
- The 4-week plan: a reproducible public benchmark against vector-only RAG, outreach to 3-5 external research groups, resolving co-authorship, and an arXiv technical note. The report itself discourages forcing a January resubmission.

## Рекомендации / решения
- Do not resubmit to JOSS on 4 Jan 2027. Delay until real external research usage exists, or move to JORS, SoftwareX or pyOpenSci.
- Resolve authorship before any submission by offering co-authorship to the two external contributors or documenting contribution tiers in CONTRIBUTING.md and CITATION.cff.
- Publish a reproducible benchmark against vector-only RAG on a public dataset, and invite external groups to run it independently.
- Post a short arXiv technical note on retrieval latency and recall, so the paper has a legitimate non-self citable source.
- Mint Zenodo DOIs and archive in Software Heritage for citable releases without journal overhead.
- Keep the AI usage disclosure section in paper.md, and have a human write all editor and reviewer communication.
- Use no fake usage and no citation rings, in line with the user's brief.

## Сущности
- **Люди:** —
- **Компании:** —
- **Продукты/инструменты:** —

## Открытые вопросы
- The report quotes none of the JOSS documentation verbatim and gives no exact URLs beyond three page-level links, so every policy claim (six-month rule, AI policy, impact criteria) still needs checking against joss.readthedocs.io.
- The 6-month rule is internally contradictory in the report: it says Jan 2027 is both 'at the mark' and a violation.
- No real joss-reviews issues beyond #11630 are cited, and there is no data on how resubmissions after desk rejection fared.
- No accepted JOSS papers on RAG, agent memory, knowledge graphs, PKM or MCP servers are listed with DOIs, so the existence of accepted agent-memory packages is unconfirmed.
- Timeline figures (3-10 days, 30-90 days, 2-4 months) have no cited JOSS statistics.
- Fees, age requirements and review times for JORS, SoftwareX, pyOpenSci, NeurIPS D&B and workshop tracks are not given.
- Hiring-value claims are unsupported by job posts, statements or surveys.
- The report does not meet the requested 25+ sources and 30+ searches.
- Only the Gemini vendor section is present, so the 4/6 quorum is not met and findings are single-source.

## Источник
- DR-ID `DR26-12-03-HUB-01` · реестр _DR-Registry
- оригинал: «внутренний путь лаборатории»

## Связано
- JOSS research impact statement
- six-month public history rule
- desk rejection at pre-review
- scholarly effort
- agent memory / MCP servers
- RAG with wikilink graph expansion
- authorship and CITATION.cff
- pyOpenSci

## 🤔 Факт-линт (dr_fact_lint)
<!-- авто-секция dr_fact_lint.py: перезаписывается при каждом прогоне, при разборе вырезается -->
Проверено 2026-12-04 через gh: 2 ссылок · ✅ 0 · ⚠️ 0 · ❓ 0 · ⚪ 1 · 🤷 1.
- 🤷 cited-only `openjournals/joss-reviews#11630` — реально: «[PRE REVIEW]: sqlite-graph-memory: Graph RAG over human-curated wikilinks for agent memory»; в тексте только ссылка без описания сути («- The Gemini report (a single vendor) says the earlier desk rejection ») → не судим (ни ✅, ни ⚠️).
