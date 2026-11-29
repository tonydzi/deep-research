---
dr_id: DR26-11-28-MAYAK-01
title: "Как харнесы браузерных ИИ-агентов обходят passkey/WebAuthn"
date: 2026-11-28
lang: mixed
source: Palo Alto AI Research Lab — deep research programme
---

# Insight (DR DR26-11-28-MAYAK-01): Как харнесы браузерных ИИ-агентов обходят passkey/WebAuthn

> Как браузерные ИИ-агенты (Claude, Operator, Browser Use, Playwright MCP и др.) справляются с passkey/WebAuthn-логинами, какие есть обходы, риски и рекомендации для оператора.

## Ключевые выводы
- Нативные биометрические и платформенные диалоги (Windows Hello, Touch ID) невидимы для DOM-автоматизации, поэтому агент не может их нажать сам.
- Большинство харнесов (Claude Desktop/in Chrome, OpenAI Operator, Browser Use, Skyvern) при passkey-запросе приостанавливаются и передают управление пользователю (takeover) либо опираются на уже авторизованную сессию. Подтверждено слабо: для Operator источник — system card, прямой цитаты про passkey нет; для Browser Use/Skyvern — только вторичный список (REPORTED).
- Семейство обходов (a): повторное использование авторизованного профиля, cookie jar или storage state; при этом по QASkills passkeys не загружаются через опцию Playwright storageState.
- Семейство обходов (c): виртуальный аутентификатор через CDP (WebAuthn.enable, addVirtualAuthenticator) в Chrome DevTools, Playwright, Selenium; в Chrome DevTools MCP есть issue #1004 с запросом инструмента configure_webauthn. Подходит для тестов, не для высокоуровневого продакшена.
- Семейство (d): программные хранилища passkey: Claude Desktop в одном из источников добавляет passkey в Windows Credential Manager (Reddit, REPORTED).
- Семейство (f): откат на email-ссылку или одноразовый код как более автоматизируемую дверь; пример — GitHub issue #84862 в anthropics/claude-code.
- Обходы ослабляют привязку к устройству и криптографическое владение ключом: виртуальный аутентификатор и перенос профиля снимают hardware-binding и user verification.
- По вопросам 3-5 (позиции FIDO/W3C/IdP, пороги блокировки, инциденты и prompt-injection) отчёт доказательств не дал: утверждения помечены INFERRED или опираются на нерелевантные источники (Palantir Docs, Reddit про утечку ключей).
- Отчёт Gemini заметно слабее заявленного объёма: вместо 15-25 источников открыто около 9, часть цитат не относится к вопросу, а даты в таблице (2026-10-23, 2026-11-03) позже даты задания 2026-10-19.

## Рекомендации / решения
- Первым делом использовать сохранённую авторизованную сессию или профиль (storage state), чтобы вообще не доходить до passkey-диалога.
- При появлении passkey-запроса останавливать агента и передавать управление человеку (live-view или takeover), не повторяя попытки.
- Виртуальные аутентификаторы CDP или Playwright использовать только в тестовых контурах, не для боевых логинов с высокой гарантией.
- Для полной автоматизации настроить у аккаунта запасные способы входа: OAuth, магическая ссылка, одноразовый код.
- Перед автоматизацией чужих платформ учесть риск нарушения ToS, если обход ломает намеренные меры защиты.
- Не опираться на отчёт Gemini как на единственный источник: нужна повторная верификация по другим вендорам из того же веера (chatgpt, claudeai, grok, glm, mistral).

## Сущности
- **Люди:** Tony Dzi (Anton Dziatkovskii), Mycroft
- **Компании:** Anthropic, OpenAI, Google, Perplexity, Browserbase, Steel, Anchor Browser, Skyvern, Opera, Microsoft, 1Password, Bitwarden, Palantir, Simular, Curity, QASkills, FIDO Alliance, W3C
- **Продукты/инструменты:** Claude in Chrome, Claude Desktop, OpenAI Operator, ChatGPT agent, Browser Use, Playwright MCP, Chrome DevTools MCP, Stagehand, Skyvern, Gemini, Project Mariner, Windows Credential Manager, Windows Hello, Touch ID, Chrome DevTools Protocol, Selenium, WebAuthn

## Открытые вопросы
- Что именно официально делают Google Mariner, Perplexity Comet, Steel, Anchor, Opera Neon, Microsoft Copilot Mode и интеграции 1Password/Bitwarden при passkey: в отчёте не найдено.
- Какие документированные пороги блокировки и безопасная политика повторных попыток у Google, Microsoft, GitHub, OpenAI, LinkedIn и банков: не найдено.
- Какие есть спецификации 2025-2026 (FIDO agentic authentication, delegated passkeys, Web Bot Auth, OAuth for agents, AP2): не подтверждено первичными источниками.
- Реальные инциденты и prompt-injection атаки на логины и passkey с датами и ссылками: не найдены.
- Точные цитаты из первичных источников (Anthropic, OpenAI docs) о поведении при passkey: не получены.

## Источник
- DR-ID `DR26-11-28-MAYAK-01` · реестр _DR-Registry
- оригинал: «внутренний путь лаборатории»

## Связано
- WebAuthn virtual authenticator
- human takeover / hand-off
- storage state и profile reuse
- passkey provider и password manager
- Web Bot Auth
- OAuth для агентов и delegated credentials
- prompt injection в браузерных агентах
- блокировки при неудачных попытках логина

## 🤔 Факт-линт (dr_fact_lint)
<!-- авто-секция dr_fact_lint.py: перезаписывается при каждом прогоне, при разборе вырезается -->
Проверено 2026-11-29 через gh: 2 ссылок · ✅ 0 · ⚠️ 0 · ❓ 0 · ⚪ 2 · 🤷 0.
