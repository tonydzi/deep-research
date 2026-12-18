---
dr_id: DR26-12-16-ZB-03-2156
title: "Конкуренты intent-aligner: наблюдаемость, верификация намерений агентов и деньги в нише"
date: 2026-12-16
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

# Insight (DR DR26-12-16-ZB-03-2156): Конкуренты intent-aligner: наблюдаемость, верификация намерений агентов и деньги в нише

> Кто конкурирует с intent-aligner (граф намерений по транскриптам Claude Code/Codex), сколько денег вложено в соседние классы агентной наблюдаемости, безопасности и верификации и насколько проект готов к питчу инвесторам.

## Ключевые выводы
- Деньги идут в соседние слои, а не в проверку намерений: runtime-безопасность и управление агентами (Runlayer, Rein, Zenity, WhiteMatter) и ревью и верификацию кода. По одному из отчётов, в классах A–D за 2025–2026 раскрыто около $0,9 млрд: B около $310 млн, C около $222 млн, D около $371 млн, A около $0. Другой отчёт насчитал около $518 млн проверенных раундов в общей observability и $714,9 млн в третьем отчёте. Цифры у вендоров расходятся из-за разной методики подсчёта.
- Крупные сделки в runtime-мониторинге агентов за 2026 год: F5 покупает Zenity примерно за $700 млн (объявлено 3–4 декабря 2026, по CTech это премия $200 млн к последней оценке). SailPoint купила Entro примерно за $200 млн (15.06.2026, закрытие в третьем квартале). Okta купила Permiso за $200 млн (30.07.2026, закрытие в третьем квартале 2027 финансового года Okta). Atlassian купил DX примерно за $1 млрд (по Reuters от 18.09.2025). Cisco купил Galileo (объявлено 09.04.2026, закрыто 22.05.2026).
- Раунды в классе B: Runlayer, Series B $90 млн, ICONIQ, 10.12.2026, оценка $850 млн, всего $132 млн. Onyx Security, Series B $113 млн, Bessemer, июль 2026. White Circle, Series A $60 млн при оценке около $500 млн, 08.12.2026. Rein Security, Series A $25 млн, 08.10.2026. WhiteMatter, Series A $20 млн, ноябрь 2026. Bay, $50 млн, Battery, ноябрь 2026. Formal, Series A $35 млн, a16z, 08.12.2026. Capsule Security, seed $7 млн, 14.04.2026. Kontext, $4 млн, 24.09.2026. Eve Security, расширение seed $4,5 млн, всего seed $7,5 млн.
- Наблюдаемость роя на хуках Claude Code стала бесплатным open-source-товаром без раундов. Claude-Code-Agent-Monitor имеет около 1,3 тыс. звёзд (MIT, создан 05.03.2026), disler/claude-code-hooks-multi-agent-observability около 1,4–1,6 тыс., agents-observe около 744, claude-hud около 29 тыс., abtop около 2,1 тыс. В самом Claude Code уже есть нативный OpenTelemetry: спаны сабагентов вкладываются в спан родителя. Есть также Agent View и скрытые observer agents (флаг CLAUDE_CODE_EXPERIMENTAL_OBSERVER_AGENTS=1, около июля 2026), то есть «теневой агент» автора частично выпущен нативно, но он работает вживую и по одному воркеру.
- Прямое поведение агентов и хранение сессий уже получили институциональные деньги. Judgment Labs: seed+A $32 млн, Lightspeed, май 2026, термин «Agent Behavior Monitoring». Raindrop: $15 млн, Lightspeed, 01.12.2025. Entire (Thomas Dohmke): seed $60 млн при оценке $300 млн, Felicis, 10.02.2026. По Gartner, класс «guardian agents» займёт 10–15% рынка агентного ИИ к 2030 году.
- Консолидация observability массовая: ClickHouse купил Langfuse (16.01.2026), Mintlify купил Helicone (03.03.2026), Anthropic принял команду Humanloop (август 2025). По M&A KnowledgeBase 451 Research, в AI observability за 2025–2026 было 42 сделки на $6,6 млрд. По другому источнику (New Market Pitch), венчурные вложения не менее $1,1 млрд в 49 сделках, 10 вендоров куплены с мая 2025 по октябрь 2026.
- Ближайшие по смыслу конкуренты: Judgment Labs (коммерческий, поведенческие метки без модели «чья это цель»), Entire (захват сессий без анализа намерений), SpecStory, intent-drift-skill (OSS, дрейф «цель против плана», без графа человек/ИИ), Zenity (намерение уровня политики безопасности), Tiden (Qase) и Brunel (Loadsys) как первые продукты «intent verification» без раскрытого финансирования. Никто не продаёт граф намерений человека против решений агента со ссылками на транскрипт.
- Состояние intent-aligner на 16.12.2026: 0 звёзд, 0 форков, 2 коммита, AGPL-3.0-only, один правообладатель (spikezz). Реализован офлайн-граф намерений с evidence.jsonl, привязывающим рёбра к исходной временной шкале. Нет живого захвата через хуки, мультиагентной склейки сабагентов и проверки «done ≠ intent».
- Научное обоснование есть: в 37,24% отчётов coding-агентов есть хотя бы одно недостоверное утверждение (arXiv 2611.25760); работы по goal drift (2505.02709, 2603.03258, 2603.03456, 2612.06122, 2610.22316, 2605.09863). Но размеченных датасетов «намерение человека против намерения ИИ» по реальным сессиям мало.
- Стандарт OpenTelemetry GenAI для агентов остаётся в статусе Development; первый отдельный релиз v0.1.0 вышел 21.11.2026 с ломающими изменениями.

## Рекомендации / решения
- Позиционировать intent-aligner как верификатор намерения (аудит самодеятельности агента для code review и governance), а не как ещё одну телеметрию или replay.
- Построить живой захват через хуки Claude Code. Ориентир 2–4 недели (оценка автора отчёта, не данные).
- Собрать бенчмарк или размеченный датасет «намерение против результата» до питча инвесторам.
- Ввести CLA и затем рассмотреть двойное лицензирование, чтобы снять возражение про AGPL и единственного правообладателя.
- Использовать нативный OTel и хуки Claude Code как сырьё, а не конкурента. Для слайда «рынок и деньги» опираться на прецеденты: Entire $60 млн, Judgment $32 млн, DX около $1 млрд, Zenity около $700 млн.
- Действовать быстро: окно короткое, так как Entire и Judgment Labs технически близки, а Datadog и Claude Code observer agents подходят вплотную.

## Сущности
- **Люди:** Thomas Dohmke, Mike Cannon-Brookes, Satya Nadella, Mustafa Suleyman
- **Компании:** Runlayer, Rein Security, Zenity, F5, WhiteMatter, Eve Security, Capsule Security, Kontext Security, White Circle, Onyx Security, Bay, Formal, CodeIntegrity, WitnessAI, SailPoint, Okta, Entire, Judgment Labs, Raindrop, LangChain, Braintrust, Arize, ClickHouse, Langfuse, Cisco, Galileo, Mintlify, Helicone, Anthropic, Humanloop, Atlassian, DX, Datadog, Lightspeed, Felicis, ICONIQ, Collibra, CrowdStrike, Grafana Labs, Qase, Loadsys, Bloop, Meta
- **Продукты/инструменты:** intent-aligner, Claude Code, Codex, disler/claude-code-hooks-multi-agent-observability, Claude-Code-Agent-Monitor, agents-observe, claude-hud, abtop, SpecStory, AgentLens, intent-drift-skill, Datadog Agent Console, Nimbalyst, Vibe Kanban, Claude Squad, OpenTelemetry GenAI conventions, Claude Code observer agents, Tiden, Brunel, Vibe Kanban, Conductor

## Открытые вопросы
- Суммы по классам включают только найденных игроков и дают нижнюю границу рынка. В одном из отчётов выполнено 18 поисков из 30, часть раундов взята из вторичных агрегаторов.
- Не получены данные по вендорам продуктивности разработчиков (Faros AI, Span, LinearB, Jellyfish) и по внутренней системе Clio в Anthropic.
- По многим OSS-инструментам не проверены звёзды, даты создания и лицензии; некоторые цифры помечены как гипотеза.
- Уточнить, сколько уйдёт на живой захват и склейку сабагентов и можно ли успеть до того, как Anthropic и другие встроят это нативно.
- Расхождения в суммах раундов и сделок между вендорами (например, оценка сделки Zenity и общие объёмы финансирования) требуют сверки по первичным источникам.

## Источник
- DR-ID `DR26-12-16-ZB-03-2156` · реестр _DR-Registry
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний путь лаборатории»

## Связано
- intent graph
- agent observability
- guardian agents
- goal drift
- runtime agent security
- AI code verification
- OpenTelemetry GenAI
- shadow agents

## 🤔 Факт-линт (dr_fact_lint)
<!-- авто-секция dr_fact_lint.py: перезаписывается при каждом прогоне, при разборе вырезается -->
Проверено 2026-12-18 через gh: 0 ссылок · ✅ 0 · ⚠️ 0 · ❓ 0 · ⚪ 0 · 🤷 0.
