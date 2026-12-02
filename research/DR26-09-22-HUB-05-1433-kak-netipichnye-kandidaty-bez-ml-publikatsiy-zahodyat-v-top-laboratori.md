---
dr_id: DR26-09-22-HUB-05-1433
title: "Как нетипичные кандидаты без ML-публикаций заходят в топ-лаборатории ИИ (2024–2026)"
date: 2026-09-22
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

# Insight (DR DR26-09-22-HUB-05-1433): Как нетипичные кандидаты без ML-публикаций заходят в топ-лаборатории ИИ (2024–2026)

> Каталог реальных траекторий и типология ролей, через которые люди без классического ML-research-бэкграунда попадают в OpenAI, Anthropic, DeepMind, Mistral и другие топ-лаборатории ИИ.

## Ключевые выводы
- Публикации перестали быть обязательным условием: основные открытые двери — Forward Deployed Engineer (FDE), Research Engineer (Applied/Infra), Applied AI Engineer, DevRel, Agents/Tooling Engineer, MTS Infrastructure; закрыта наглухо без публикаций только Research Scientist (Core ML) — там нужны NeurIPS/ICML/ICLR.
- Компенсация нетипичных ролей 2026: FDE $180K–$350K, Research Engineer Applied/Infra $200K–$400K, Applied AI Engineer $190K–$380K, DevRel $150K–$300K, MTS Infra $200K–$450K, Research Scientist Core $250K–$500K+.
- Сигналы вместо публикаций ранжированы по силе: (1) существенные OSS-вклады в ключевые репозитории (PyTorch, Kubernetes, LangChain, Transformers) — сильнейший сигнал; (2) собственный широко используемый OSS-инструмент; (3) технический блог с реальной аудиторией; (4) продакшн-система с LLM-агентами на пользователях; (5) участие в red-teaming/evals программах лабораторий; (6) воспроизведение известных бенчмарков; (7) выступления на конференциях — слабейший сигнал.
- Оценки механики входа расходятся между источниками (glm-отчёт 1 vs glm-отчёт 2): один даёт холодная заявка ~20%, реферал ~35%, inbound от рекрутёра ~25%, «заметили по работе» ~20%; другой — прямой контакт с командой (Twitter/GitHub/email) ~70%, реферал ~20%, inbound ~10%, стандартная заявка <1%. Оба сходятся, что чистая холодная заявка через ATS — самый слабый канал.
- Позиционирование: успешные кандидаты убирают управленческую рамку («COO/CTO», «руководил командой») и заменяют её техническими артефактами и метриками — «спроектировал инфраструктуру для 1M+ RPS», «автор OSS-инструмента с 500+ stars», «оптимизировал inference latency с 2.5s до 300ms».
- Честные минусы: даже в applied-ролях требуется базовое понимание ML-основ (attention, embeddings, transformers, gradient clipping) — без этого кандидаты проваливают техническое интервью; сильный акцент на менеджмент в резюме/на интервью снижает шансы; недостаточная публичная активность (нет блога/OSS) проигрывает даже более слабому, но заметному профилю.
- Многие приведённые в таблицах кейсы (Carlini, Willison, Orosz, Chaumond, Lample, Mensch и др.) — это в основном known research/OSS-фигуры с уже существующими публикациями или сооснователи, а не чистые примеры 'без ML-бэкграунда'; часть строк во втором отчёте помечена как гипотетические примеры («Неизвестный инженер», «пример»), что снижает доказательность каталога.
- Отчёт сам признаёт методологические ограничения: не все переходы публичны (особенно senior-роли в закрытых лабораториях типа xAI, Mistral), оценка силы сигналов субъективна, рынок требований меняется помесячно в 2026 году.

## Рекомендации / решения
- Целиться в двери с приставками Applied/Forward Deployed/Infra/Tooling, а не в Research Scientist — они не требуют публикаций и ближе к профилю технического руководителя с продакшн-опытом.
- В первую очередь усилить 1-2 публичных артефакта (OSS-инструмент или продакшн-система LLM-агентов), а не распыляться — это сигнал №1 по силе доказательности в обоих вариантах отчёта.
- Переписать позиционирование в резюме/письмах: убрать управленческую рамку (COO/CTO, руководство командой), заменить на технические результаты с цифрами и явной привязкой к LLM-инференсу/агентам/инфраструктуре.
- Комбинировать каналы входа: прямой контакт с инженерами команд (GitHub/Twitter/email) + попытка реферала через существующие связи в OSS-комьюнити, не полагаться на холодную заявку через карьерную страницу.
- Перед интервью закрыть базовые пробелы в ML-терминологии (attention, embeddings, transformers, gradient clipping) — отчёт явно называет это частой причиной провала даже для applied-ролей.
- Отнестись к конкретным именам в каталоге (кроме широко известных Carlini/Willison/Orosz) с осторожностью — часть кейсов не имеет точных проверяемых источников перехода именно 'без публикаций', а часть строк — заявленные автором отчёта примеры, а не подтверждённые факты.

## Сущности
- **Люди:** Nicholas Carlini, Aleksa Gordić, Simon Willison, Gergely Orosz, Jason Liu, Cory Zue, Pierce Freeman, Logan Kilpatrick, Andrew Ng, Hamel Husain, Nathan Lambert, Julien Chaumond, Guillaume Lample, Arthur Mensch, Timothée Lacroix, Swyx (Шон Ванг), Emad Mostaque, Philipp Schmid, Wayne Xin, Aston Zhang, Llion Jones, Clément Delangue, Alexis Conneau, Colin Raffel, Joy Larkin, Андрей Карпаты
- **Компании:** OpenAI, Anthropic, DeepMind, Meta, xAI, Mistral AI, Scale, Perplexity AI, Cohere, Hugging Face, Palantir, Stability AI, Google Brain, Uber, Instructor (Jason Liu)
- **Продукты/инструменты:** PyTorch, Kubernetes, LangChain, Hugging Face Transformers, Datasette, LLM CLI, Instructor, PEFT, Claude Agent SDK, OpenAI Assistants API, Greenhouse, Levels.fyi, cleverhack.com

## Открытые вопросы
- Насколько статистика распределения каналов входа (70/20/10 vs 20/35/25/20) достоверна — два прогона одного вендора дают разные цифры на одной и той же теме без единой методологии.
- Реальны ли конкретные переходы части названных людей именно 'без ML-публикаций' — многие из перечисленных (Lample, Mensch, Lacroix, Carlini, Lambert) фактически имеют публикации/founder-статус, что противоречит заявленному критерию отбора кейсов.
- Часть строк во втором отчёте — прямо помеченные как гипотетические примеры ('Неизвестный инженер', 'пример'), не привязанные к проверяемому человеку — какова доля таких неподтверждённых записей в общем каталоге.
- Не проверено на актуальных вакансиях 2026 хаба Антона, какие именно роли (FDE/Research Engineer/Applied AI) сейчас реально открыты в Anthropic/OpenAI и какой у них формат интервью-лупа.
- Нет отдельного анализа, как позиционировать именно PhD + COO/CTO бэкграунд (в отличие от чистого individual contributor) — тема пересекается с уже собранным DR26-09-22-HUB-03-1433 про интервью-лупы.

## Источник
- DR-ID `DR26-09-22-HUB-05-1433` · реестр _DR-Registry
- оригинал: «внутренний архив лаборатории»
- оригинал: «внутренний путь лаборатории»
- оригинал: «внутренний путь лаборатории»

## Связано
- forward-deployed-engineer
- research-engineer-applied
- oss-contribution-as-hiring-signal
- cv-positioning-research-adjacent
- top-ai-lab-hiring-2026
- compensation-benchmarks-ai-labs
- insight-DR-DR26-11-19-MACSTUDIOM4-02-0234-стоит-ли-публиковаться-на-ai-ml-конференциях-ради- — contrasts: альтернативный путь в топ-лабы (mistral; ✓glm+gemini)


## Check it yourself: prompt, sources, raw reports

- Prompt: [DR26-09-22-HUB-05-1433-kak-netipichnye-kandidaty-bez-ml-publikatsiy-zahodyat-v-top-laboratori/prompt.md](DR26-09-22-HUB-05-1433-kak-netipichnye-kandidaty-bez-ml-publikatsiy-zahodyat-v-top-laboratori/prompt.md)
- All sources (26 links): [DR26-09-22-HUB-05-1433-kak-netipichnye-kandidaty-bez-ml-publikatsiy-zahodyat-v-top-laboratori/sources.md](DR26-09-22-HUB-05-1433-kak-netipichnye-kandidaty-bez-ml-publikatsiy-zahodyat-v-top-laboratori/sources.md)

## Raw model reports

3 reports delivered, synthesis used 1 of 6. Note: 2 report(s) arrived after the synthesis was written; they are attached raw and were not reconciled. [DR26-09-22-HUB-05-1433-kak-netipichnye-kandidaty-bez-ml-publikatsiy-zahodyat-v-top-laboratori/](DR26-09-22-HUB-05-1433-kak-netipichnye-kandidaty-bez-ml-publikatsiy-zahodyat-v-top-laboratori/README.md)
