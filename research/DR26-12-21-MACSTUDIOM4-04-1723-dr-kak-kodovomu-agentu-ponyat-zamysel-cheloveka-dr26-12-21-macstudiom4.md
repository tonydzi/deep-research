---
dr_id: DR26-12-21-MACSTUDIOM4-04-1723
title: "ДР: как кодовому агенту понять замысел человека (DR26-12-21-MACSTUDIOM4-04-1723)"
date: 
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

# ДР: как кодовому агенту понять замысел человека (DR26-12-21-MACSTUDIOM4-04-1723)

Machine: MacStudioM4 · Agent: Claude Code (Fable 5.2) · Operator: Anton · 2026-12-22 · сессия S14846

Кворум 4 из 6 (ChatGPT, claude.ai, Gemini, Mistral; Grok без кредитов, GLM с капчей). 54 цифры сверены по первоисточникам, выдуманных ссылок нет, 6 поправок.

**Вывод.** Строить в Intent Aligner проверку по пунктам (просьба -> нумерованные условия -> каждый пункт против диффа) и проверку честности отчёта («готово» только с уликой в том же ходе). Общего судью «задача выполнена?» и угадывание жалобы не строить как продукт. Память: реестр поправок с областью действия и проверкой при исполнении, а не поиск.

**Опоры:** ReqClarifyBench (arXiv 2610.13022), Ask or Assume? (2603.26233), TellOnce (2606.13174), MTAC-IFBench (2609.14992), Yang и др. об отчётах агентов (2611.25760), Tang и др. 20 574 сессии (2605.29442), Xu и Wu о файлах правил (2610.30571), AgentRewardBench (2504.08942).

- Полный отчёт: `/Volumes/Vault/Work/AI-Workspace/projects/intent-aligner-canary/dr-intent-verification-20261221.md`
- Сырьё ног и таблицы сверки: папка `dr-intent-verification-20261221-raw` рядом
- Подкаст NotebookLM: https://notebooklm.google.com/notebook/25f1ea5d-87dc-4810-8ea4-acc04a98cc13
- Прошлый ландшафт: insight-DR-DR26-12-16-HUB-02-0909-intent-aligner-landscape
