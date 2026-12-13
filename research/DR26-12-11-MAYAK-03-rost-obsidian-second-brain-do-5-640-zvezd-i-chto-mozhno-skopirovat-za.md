---
dr_id: DR26-12-11-MAYAK-03
title: "Рост obsidian-second-brain до 5 640 звёзд и что можно скопировать за две недели"
date: 2026-12-11
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

# Insight (DR DR26-12-11-MAYAK-03): Рост obsidian-second-brain до 5 640 звёзд и что можно скопировать за две недели

> Почему репозиторий eugeniughelbur/obsidian-second-brain набрал ~5 640 звёзд и 684 форка с 24 марта по 11 декабря 2026 и какие тактики наша лаборатория может повторить за две недели.

## Ключевые выводы
- Рост был устойчивым, а не одним вирусным пиком: 2 766 звёзд к июню 2026 (AgentHiveX, ~49% от декабрьского итога за первые 3 месяца), 3 400 к 19 июля (комментарий автора на Substack), ~5 640 к 11 декабря. За 145 дней с июля прибавилось 2 240 звёзд (+65,9%), около 15,4 звезды в день; доля форков к звёздам 12,1% (684/5 640). Ежедневную кривую звёзд получить не удалось.
- Гипотеза отчёта: автор выиграл не исследованием хранилищ памяти, а таймингом, упаковкой, охватом многих агентов и воронкой поиска и контрибьюторов. Репозиторий создан 24.03.2026, за 11 дней до гиста Карпати «LLM Wiki» (04.04.2026), и подан как готовая реализация этого паттерна.
- Раннее SEO и оптимизация под ИИ-поиск (AEO): к 26.04 (v0.6.0), то есть за 33 дня после запуска, были llms.txt, CITATION.cff, GitHub Pages и FAQ из 10 вопросов. Автор сообщает за 14 дней 5 960 просмотров и 2 692 уникальных посетителя, среди источников Google, Twitter, Claude.ai, ChatGPT и Perplexity. Позже были SEO/AEO-проход (#156) и единое описание «agent memory» (#428).
- Дистрибуция через CLI-агентов: 8 платформ (Claude Code, Codex CLI, Cursor, Gemini CLI, Grok Bot, Hermes, Agent Skills) через adapters/*.sh и режим Crew без Obsidian. Отдельный API-ключ не нужен, и это обходит маленький каталог плагинов Obsidian: у плагинов-конкурентов ~1 000 и 44 скачивания против тысяч звёзд на GitHub.
- Упаковка README: первый экран без жаргона («Claude forgets you when a chat ends. Your Obsidian vault doesn't», владение обычным Markdown), цикл из четырёх глаголов (Save, Feed, Find, Push back) на 48 командах, онбординг в три команды (init, save, find), лаунчер osb, необычные демо-команды /obsidian-challenge и /research-deep.
- AI-FIRST.md выпущен как независимая спецификация «AI-First Note Spec v1.0», которую можно вставить в CLAUDE.md, AGENTS.md или GEMINI.md. Гипотеза: она работает как магнит цитирований и ссылок (её цитируют сторонние гайды, например shimanski.dev).
- Контрибьюторская воронка: good first issue с точными файлами и строками, задачи без Python (#163, i18n), раздача сборок платформ владельцам (#171, 29 комментариев), разбор 408 форков (26 расходящихся) в FORK_INSIGHTS.md, постоянное упоминание контрибьюторов в README. Релизы идут примерно раз в 12 дней до v0.21.0 «The Idle Save» (~6 декабря) с обязательной церемонией выпуска.
- Реальные отличия от рядовых функций: валидатор AI-FIRST при записи, битемпоральная модель OKM, единый источник для 8 агентов, обход лимита 10 000 символов при инъекции хука Claude Code, Crew, /research-deep по пробелам хранилища, сквозной поведенческий eval. Хранилище Markdown, вики-ссылки и YAML считаются базовым минимумом.
- Монетизация и слабые места: проект бесплатный (MIT), доход через консалтинг (LinkedIn, e-mail), GitHub Sponsor и баннер Zapply, воронка на theaioperator.io; вендоры сами просят интеграции (#337 Parallel Search, #444 Tapline). Трения: упоминания Claude в терминологии, сложность внедрения в готовое PARA-хранилище, сканер SkillSpector (18.08), оценка Hlido 50/100, раздувание контекста хуками при росте Crew (#398). Hacker News, Product Hunt и крупный пост на Reddit не подтверждены.

## Рекомендации / решения
- Вынести самое сильное архитектурное соглашение из sqlite-graph-memory или vault-recall в отдельный SPEC.md без зависимостей, который можно вставить в CLAUDE.md или AGENTS.md, как магнит цитирований.
- Добавить llms.txt, CITATION.cff, GitHub Pages и FAQ из 10 вопросов под сравнительные запросы («SQLite graph memory vs Markdown vault», «Codex CLI persistent memory»); единое описание в GitHub About, README, llms.txt и на tonydzi.github.io.
- Переписать первые экраны README у second-brain-starter-kit и vault-recall по схеме «боль → старт тремя командами → один запоминающийся сценарий», внутренности убрать ниже сгиба; добавить гарантию локального владения данными.
- Упаковать starter-kit и vault-recall как кросс-CLI SKILL.md плюс MCP (.claude-plugin/plugin.json и marketplace.json, сниппеты установки для Codex CLI и Gemini CLI) и подать минимум в 6 каталогов: AgentHiveX, RiverX, SkillsLLM, AI-Powered.com, OpenAgentSkill, GitHub Signals; в awesome-claude-code подавать только через веб-форму (иначе повтор закрытого #1723).
- Использовать наше сопровождение codex-cli и 9 принятых PR в obsidian-second-brain: предложить опциональный адаптер или мост бенчмарка поиска для vault-recall и sqlite-graph-memory, с чистыми ссылками на нашу лабораторию в документации.
- Перейти на именованные релизы раз в две недели с благодарностями контрибьюторам и открыть по два точечных good first issue на репозиторий (точные файлы и строки, задачи без зависимостей: триггеры на других языках, фиксы Windows/Codex, шаблоны PARA).
- Заложить в дизайн защиту от трений конкурента: нейтральная к вендору терминология, публичная гигиена против сканеров безопасности, лимит размера контекста для хуков.

## Сущности
- **Люди:** Eugeniu Ghelbur, Andrej Karpathy, Tiago Forte, chrono-meta, konsone, PetiteFlamme31, robertcamero, ayaoray, Anton Dziatkovskii
- **Компании:** Zapply, Tapline, Parallel Search, Hlido, AgentHiveX, RiverX, SkillsLLM, AI-Powered.com, OpenAgentSkill, GitHub Signals, theaioperator.io, Anthropic, OpenAI, Perplexity
- **Продукты/инструменты:** obsidian-second-brain, Obsidian, Claude Code, Codex CLI, Cursor, Gemini CLI, Grok Bot, Hermes, Agent Skills, MCP, llms.txt, CITATION.cff, GitHub Pages, AI-FIRST.md, FORK_INSIGHTS.md, osb, Crew, SkillSpector, awesome-claude-code, sqlite-graph-memory, second-brain-starter-kit, vault-recall, ruowenwang/second-brain, MelodyDuplaix/second-brain-manager, Substack, claude-mem, basic-memory, mem0, cognee

## Открытые вопросы
- Точная ежедневная кривая звёзд, топики, число коммитов и контрибьюторов, задержка ответа на PR и доля внешних мёрджей: сам репозиторий не удалось загрузить напрямую, живые числа не перепроверены.
- Были ли реальные всплески от X/Twitter, Reddit, Product Hunt, GitHub Trending и Hacker News, какова аудитория автора на X, LinkedIn и YouTube.
- Появился ли репозиторий в awesome-claude-skills, awesome-obsidian, awesome-mcp-servers после закрытия #1723.
- Продаёт ли theaioperator.io курсы, платные рассылки или продукты, помимо консалтинга и спонсорства.
- Позиции в поиске по запросам «second brain», «Karpathy LLM wiki», «Claude Code memory» и реальный вид GIF и скриншотов в README.
- Сравнение с claude-mem, basic-memory, mem0 и cognee не проведено: их данные не найдены в доступных источниках.
- Какие именно пять проверок публичной поверхности провалил проект у Hlido (C01–C05), что отметил SkillSpector, каковы оценки eval и число тестов.
- Видео LTT_8kQHXJk не удалось связать с репозиторием, даты и просмотры обоих роликов неизвестны.

## Источник
- DR-ID `DR26-12-11-MAYAK-03` · реестр _DR-Registry
- оригинал: «внутренний путь лаборатории»

## Связано
- Karpathy LLM Wiki
- Оптимизация под ИИ-поиск (AEO) и llms.txt
- Кросс-CLI дистрибуция скиллов
- Спецификация как магнит цитирований
- Воронка контрибьюторов и майнинг форков
- Битемпоральная память агента
- Каталоги скиллов и агентов
- Монетизация open-source через консалтинг

## 🤔 Факт-линт (dr_fact_lint)
<!-- авто-секция dr_fact_lint.py: перезаписывается при каждом прогоне, при разборе вырезается -->
Проверено 2026-12-12 через gh: 8 ссылок · ✅ 0 · ⚠️ 0 · ❓ 0 · ⚪ 8 · 🤷 0.
