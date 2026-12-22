---
dr_id: DR26-12-16-HUB-03-1216
title: "Быстрорастущие OSS в агентах, памяти, оркестрации и безопасности ИИ: куда зайти бизнес-кофаундером (синтез 4 ног из 6)"
date: 
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

Machine: хаб (Хаб) · Agent: Claude Code (Opus) · Operator: Anton · 2026-12-22

# DR26-12-16-HUB-03-1216: куда зайти бизнес-кофаундером в агентном OSS

Метки: [ФАКТ] значит, что число или утверждение есть в ноге со ссылкой или перепроверено мной 22.12.2026 03:10 UTC через GitHub API (такие помечены «сверено 22.12»). [ГИПОТЕЗА] значит вывод ноги или мой. «Не проверено» значит, что источника нет ни в одной ноге.

## 1. Короткий вердикт

Четыре независимые ноги сошлись в главном: место «бизнес-кофаундера за долю» в органически растущих агентных репозиториях сейчас почти никто не предлагает, и в открытых раундах 2025-2026 годов внешний нетехнический кофаундер не встретился ни разу. Mem0, Browser Use, Cognee, Promptfoo и остальные подняли деньги технические основатели. Самые громкие репозитории 2026 года либо корпоративные, либо организации с десятками авторов, либо выглядят накрученными. Живой спрос лучше видно не по звёздам, а по загрузкам: context-mode у соло-автора набрал 347 941 загрузку npm за месяц, у Headroom сотни тысяч загрузок PyPI. Поэтому рабочий вход для Антона не кресло сооснователя сразу, а измеримая польза: независимый бенчмарк на нашем флоте агентов, упаковка и первые пилоты, затем advisor по шаблону FAST, и только после первой выручки разговор о доле. Первые касания: context-mode, Headroom, marm-memory, затем claude-obsidian и Stringers.

## 2. Сводный шорт-лист кандидатов

Ноги отбирали почти непересекающиеся множества (см. раздел 4), поэтому таблица собирает всех, кого хотя бы одна нога поставила в шорт-лист, плюс тёплые двери. Звёзды не усредняю: у каждой ноги своя дата.

| Проект | Ссылка | ★ и дата | Кто назвал | Риск накрутки | Тёплая дверь | Путь к деньгам |
|---|---|---|---|---|---|---|
| context-mode (соло, экономия токенов) | https://github.com/mksglu/context-mode | Grok 41 700 (16.12); Claude 41 521 (16.12, пост @contextmode в X); сверено 22.12: 43 708 | Grok (G #5), Claude (G #1) | средний (обе ноги) | нет | автор объявил «Private AI Gateway» (Claude, X 13.12) [ФАКТ]; npm 327 145 за 16.11-15.12 (Grok), сверено 22.12: 347 941 за 21.11-20.12 |
| Headroom (экономия токенов) | https://github.com/headroomlabs-ai/headroom | Grok 82 171 (16.12); Claude 82,3K (неделя 14.12, AgentGid); ChatGPT 82 434 (22.12); GLM 82 435 (22.12); сверено 22.12: 82 435 | Claude (G #2), ChatGPT (контакт вне рейтинга); Grok и GLM отсеяли по команде | низкий (Claude, Grok) | да | enterprise control plane, «small pre-seed» уже поднят (Claude, AI Accelerator Institute) [ФАКТ]; PyPI headroom-ai 360 951 за месяц (Grok) |
| marm-memory (локальная память) | https://github.com/Lyellr88/marm-memory | Grok 440 (16.12); Claude 441; ChatGPT 441; GLM 441; сверено 22.12: 441 | Grok (G #1); Claude, ChatGPT, GLM отсеяли (старше 12 мес., удвоение спорно) | низкий (Grok) | да | платная версия не планируется: «MARM is not currently being built as a paid upgrade product» (ROADMAP, ChatGPT) [ФАКТ]; PyPI marm-mcp-server 573 (Grok, 16.12), сверено 22.12: 656 за месяц |
| claude-obsidian (второй мозг) | https://github.com/AgriciDaniel/claude-obsidian | Claude 17,3k (декабрь); GLM 17 270 (22.12); сверено 22.12: 17 270 | Claude (G #4), GLM (G #1) | средний (Claude), низкий (GLM) | нет | автор уже монетизирует платное сообщество AI Marketing Hub Pro (Claude, GLM) [ФАКТ]; npm 72 загрузки за месяц (GLM) |
| obsidian-second-brain | https://github.com/eugeniughelbur/obsidian-second-brain | Grok 5 708 (16.12); Claude 5,7k; GLM 5 756 (22.12) | Claude (G #3); GLM в таблице B; Grok отсеял (29 авторов) | средний (Claude), низкий (GLM) | нет | Sponsor, рассылка, функция Crew под командный продукт (Claude); npm 101 за месяц (GLM) |
| Stringers (данные для мобильных агентов) | https://github.com/komako-workshop/stringers | ChatGPT 1 972 (22.12); сверено 22.12: 1 976 | ChatGPT (G #1) | низкий (ChatGPT) | нет | API уже есть, «Free in Beta» (ChatGPT) [ФАКТ]; права на данные не проверены |
| Explainroo (видео и демо) | https://github.com/vincentsch/explainroo | ChatGPT 1 712 (22.12) | ChatGPT (G #2) | низкий | нет | npm 8 312 за 22.11-21.12 (ChatGPT; сверено 22.12, тот же ответ API) |
| Shift (оркестрация патчей) | https://github.com/chen9965/shift | ChatGPT 1 392 (22.12) | ChatGPT (G #3) | средний: 69% звёзд за один день 19.12 | нет | не проверено, [ГИПОТЕЗА] проверка competing patches |
| Cinetic + Cook (один автор) | https://github.com/Leonxlnx/cinetic | ChatGPT 8 946 (22.12); Claude 5,6k (без даты, отсеял как вне ниши) | ChatGPT (G #4) | низкий (ChatGPT) | нет | GitHub Sponsors; [ГИПОТЕЗА] облачный генератор видео |
| optimAIzr | https://github.com/blendbunjaku/optimaizr | ChatGPT 272 (22.12) | ChatGPT (G #5) | низкий | нет | «optimAIzr Pro will be a hosted dashboard for you or your team» (README, ChatGPT) [ФАКТ]; npm 1 306 за месяц |
| agentmemory | https://github.com/rohitg00/agentmemory | GLM 31 041 (22.12) | GLM (G #2) | низкий (GLM) | нет | [ГИПОТЕЗА] облачная синхронизация; 83 контрибьютора, мимо фильтра ≤5 |
| bla (blue team) | https://github.com/qybaihe/bla | GLM 9 079 (22.12) | GLM (G #3) | средний | нет | npm 1 314 за месяц (GLM); 17 контрибьюторов |
| AiSOC | https://github.com/beenuar/AiSOC | GLM 9 302 (22.12) | GLM (G #4) | низкий | нет | AGPL-3.0, enterprise-поддержка [ГИПОТЕЗА] |
| fast-anything | https://github.com/EL4CTEO/fast-anything | GLM 8 144 (22.12) | GLM (G #5) | средний | нет | только спонсор Neon (GLM) |
| Decepticon (red team) | https://github.com/BitterSecurity/Decepticon | Grok 17 571 (16.12); Claude 17 201 (16.12, The Terminal) и 20,9k (20.12, star-history) | Claude (G #5); Grok отсеял (10 авторов) | высокий (Claude), «однодневный хайп или накрутка» (Grok) | нет | Rust-порт и десктоп «в подготовке»; abliterated-модели в README (Claude) |
| open-instinct | https://github.com/mariagorskikh/open-instinct | Grok 546 (16.12); ChatGPT 559; GLM 559 (22.12); Claude: не проверено | Claude (G #6), GLM (G #6); Grok и ChatGPT отсеяли (13-14 авторов) | низкий (GLM) | да | [ГИПОТЕЗА] подписка на hosted-агента; возможна аффилиация с Maritime (Claude) |
| auto-browser, claude-code-memory-setup, COG-second-brain, swarmvault, agentcall | https://github.com/LvcidPsyche/auto-browser и др. | Grok: 929 / 1 102 / 1 591 / 744 / 249 (16.12) | только Grok (G #2, #3, #4, #6, #7) | средний / низкий / средний / низкий / низкий | нет | у agentcall уже есть поминутный Pricing (Grok) |

## 3. Где ноги сошлись (2+ ноги)

- [ФАКТ] Выборку 50 последних звездочётов не сделала ни одна нога. Grok получил HTTP 404 (список закрыт для не-админов с 30.06.2026, changelog GitHub), ChatGPT получил HTTP 401 и ссылается на новый публичный эндпоинт агрегированной истории звёзд от 04.09.2026, Claude не имел доступа к API, GLM упёрся в лимит без авторизации. Все вердикты о накрутке косвенные. (4 ноги)
- [ФАКТ] Внешнего нетехнического кофаундера, пришедшего после продукта, нет ни в одном проверенном раунде 2025-2026. Grok (6 примеров), Claude (8), ChatGPT (5), GLM (7). (4 ноги)
- [ФАКТ] Mem0 поднял $24M (сид $3,9M + серия A $20M, Basis Set ведёт A, Kindred сид), объявление 28.10.2025 (Grok, ChatGPT, GLM; Claude даёт 29.10.2025). Browser Use сид $17M, Felicis, март 2025 (4 ноги).
- [ФАКТ] Лидеры радара deepseek-harness, ECC, orca, graphify, gstack, caveman, paperclip, Agent-Reach, Understand-Anything в кофаундерский список не идут: организации, корпорации или десятки авторов. (4 ноги)
- [ФАКТ] Тёплые двери fastmcp (PrefectHQ), memsearch (Zilliz), qwen-code (Alibaba), go-sdk (организация MCP) корпоративные. (4 ноги)
- [ФАКТ] Carta: у двух основателей равный сплит вырос с 31,5% (2015) до 45,9% (2024); медиана 51/49 в 2024. Это дележ при основании, а не поздний вход. (Grok, Claude, ChatGPT; GLM через обзор FoundingMind)
- [ФАКТ] Смена лицензии ради монетизации раскалывает сообщество: Redis -> Valkey (4 ноги), HashiCorp -> OpenTofu (Claude, ChatGPT, GLM), Elastic -> OpenSearch (Claude, GLM).
- [ФАКТ] Лучший дешёвый отделитель «звездой пользуются» от «звезду поставили» это загрузки пакетов на звезду. (4 ноги, раздел H каждой)
- [ГИПОТЕЗА] Рабочая форма входа: advisor или пилот с конверсией в долю после первой выручки, а не «кофаундер за процент» сразу. (Grok, Claude, GLM явно; ChatGPT через поэтапную сделку)
- [ГИПОТЕЗА] Экономия токенов это ниша с самым понятным покупателем (Grok, Claude, ChatGPT). GLM спорит: провайдеры поглотят прокси-слой кэшированием и тарифами.
- [ГИПОТЕЗА] Память агентов переполнена клонами и консолидируется (Claude: 2 995 репо с тегом second-brain на 02.12.2026, 2 691 из них созданы в 2026, Baalda; ChatGPT, GLM, Grok).

## 4. Где разошлись и почему (критерий каждой ноги)

- **Grok (16.12):** жёсткий фильтр «до 5 живых авторов коммитов за 90 дней» плюс точки истории звёзд 16.06 и 16.09 из `stargazers/history`. Поэтому в шорт-листе мелкие соло-репо (marm-memory 440★, auto-browser 929★) и context-mode, а Headroom (54 автора), obsidian-second-brain (29) и Decepticon (10) отсеяны. Сильная сторона: две точки роста у каждого, загрузки PyPI и npm.
- **Claude.ai (22.12):** без API, на агрегаторах (star-history, AgentGid, Trendshift, посты в X). Критерий «команда» трактует как число основателей, а не авторов коммитов. Поэтому Headroom проходит («2 чел.: CEO и CTO»), obsidian-second-brain и claude-obsidian названы «соло». Отказался добирать список: «фильтры проходят только 6 проектов».
- **ChatGPT (22.12):** самый узкий критерий возраста: только репозитории, созданные после 22.09.2026, личные аккаунты, Contributors API. Отсюда полностью другой список из 18 молодых проектов (Cinetic, Stringers, Shift, Explainroo) с дневной историей звёзд и загрузками; ни один не пересекается с шорт-листами других ног. Headroom вынес «отдельным приоритетом вне рейтинга».
- **GLM (22.12):** GitHub Search по 12 запросам, 905 репо, фильтр по типу владельца, а не по числу авторов: в «прошедших» стоят проекты с 51, 83, 232 и 341 контрибьютором (claude-seo, agentmemory, ai-memory, OpenCLI). Трёхмесячных точек нет ни у одного кандидата, вместо них средний прирост с даты создания. Отсюда крупные звёзды и отсутствие соло-команд в строгом смысле.
- **marm-memory:** Grok берёт первым (204★ на 16.09 -> 440, рост 2,16x за 3 месяца по истории GitHub); Claude отсеивает (394★ на 21.09 по релизу v2.51.0, рост меньше 2x); ChatGPT и GLM: «удвоение не подтверждено». Расхождение в точке сентября: 204 против 394. Источник Grok первичнее (API истории), но точку Claude никто не опроверг: не проверено.
- **Headroom:** проходит у Claude, отсеян у Grok и GLM по размеру команды, у ChatGPT «размер организации и финансирование не подтверждены». Все четыре сходятся, что это тёплая дверь и что CEO и CTO на местах.
- **Размер долей позднего кофаундера:** ChatGPT по SaaStr (Lemkin) 1:2-1:3 к основателю до PMF, около 1:4 после раннего PMF, то есть 20-33% при одном основателе; Claude 10-30% по слабым блогам и сам советует 5-15%; GLM 5-15% как гипотеза; Grok: «20-40% в открытых раундах не встречается». Критерий: ChatGPT считает арифметику для full-time перехода, Claude и GLM для прихода без зарплаты.

## 5. Прямое опровержение внутри веера

- **HashiCorp, кто менял лицензию.** Grok: «публично известный CEO там сооснователь, а не поздний внешний человек» (страницу не открывал). ChatGPT со ссылкой на hashicorp.com/en/about/origin-story: Dave McJannet пришёл внешним CEO в июле 2016, лицензия сменена 10.08.2023. Опровергает Grok. Claude отдельно: в Elastic лицензию менял основатель, роль внешних CEO в HashiCorp и Redis «не проверена ссылкой».
- **ARTEX.** GLM: «однозначный репозиторий не найден, вердикт не проверено». Grok (43 792★, 16.12), Claude (44,3k, GitTrend) и ChatGPT (48 822, API 22.12) нашли BaaRai/ARTEX. GLM пропустил.
- **freefall.** GLM ставит первым номером в таблицу кандидатов (38 651★, «соло», риск средний). Grok: 10 488★ в день создания из 16 712, «похоже на накрутку»; ChatGPT отсеял (12 контрибьюторов). Сам GLM в карточке пишет «2 336 открытых issues, аномально много для недельного проекта». Кандидатом считать нельзя.
- **«Соло» у obsidian-second-brain и open-instinct.** Claude и GLM пишут «соло»; Grok считает 29 авторов за 90 дней у obsidian-second-brain и 14 у open-instinct, ChatGPT 13 исторических аккаунтов у open-instinct, GLM сам даёт 68 контрибьюторов у obsidian-second-brain. Слово «соло» здесь значит «владелец личный аккаунт», а не размер команды.
- **Headroom, профиль CEO.** Grok по полю профиля: «компания Netflix, Inc.». Claude по QCon и LinkedIn: Чопра ушёл из Netflix, CEO Headroom Labs. Поле профиля у Grok устарело.
- **Cognee, валюта.** Grok: «сид $7,5M» (cognee.ai); Claude: «€7,5M seed» (EU-Startups). Не разрешено, обе версии со ссылкой.
- **Supermemory.** Claude сам ловит расхождение: $2,6M у TechCrunch против $3M в посте основателя.
- **Promptfoo, дата серии A.** Grok: «календарной даты нет, зеркало PR Newswire отдало 404». Claude: 29.07.2025 (блог Promptfoo, CNBC) и покупка OpenAI 09.03.2026. Claude закрывает пробел Grok.

## 6. Проверка накрутки (лидеры радара из раздела F заказа)

Метод у всех косвенный: форма кривой, форки и issues на звезду, внешний повод.

| Проект | Grok (16.12) | Claude (22.12) | ChatGPT (22.12) | GLM (22.12) | Итог |
|---|---|---|---|---|---|
| rea | 501 620★; 378 на 16.09, день 12.10 = 53 675★; похоже на накрутку | 501,6k (16.12), 505k (20.12); +25k за сутки 9-10.10, у автора ~1 600 подписчиков, пост HN 2 балла; похоже | 506 841; «не похоже, значительная независимая активность» (Mid or Real: 147 226 на 12.10, 8 780 коммитов за месяц) | 506 865; 24% форков; похоже или бот-форки | 3 из 4: похоже на накрутку. Сверено 22.12: 506 913★, 120 933 форка |
| deepseek-harness | 296 015; 73 521 в день создания 13.08; не похоже | 297,8k; рост объясним запуском V4; не похоже | 298 395; 73 482 на 13.08 (VentureBeat); не похоже | 298 409; не похоже | 4 из 4: не похоже, корпоративный. Сверено 22.12: 298 427★ |
| sculta | 29 728; похоже | 33,4k; 38 watchers на 12 400★; похоже | 35 295; не похоже, наблюдать | 35 314; не похоже, launch-driven | 2 на 2 |
| ARTEX | 43 792; 36% форков; похоже | 44,3k; похоже | 48 822; «не похоже, аномально высокая доля форков» | не найден | 2 похоже, 1 не похоже |
| orca | 188 426; не похоже, 13 909 issues | 197,3k; +29 159 за день, 220 watchers; частично похоже | 202 186; не похоже | 202 313; не похоже | 3 из 4: не похоже |
| ECC, graphify, gstack, caveman, paperclip, Understand-Anything | не похоже | не похоже (UA: данных мало) | не похоже | не похоже | 4 из 4: не похоже |
| Agent-Reach | не похоже | неоднозначно, ступень, китайские каналы | не похоже | не похоже | 3 из 4: не похоже |
| magpie | не в выборке | не похоже, аномалия issues | не похоже, аномалия issues (14,5% issues к звёздам) | не похоже | не похоже |
| freefall | похоже (10 488 в день создания) | не в выборке | отсеян по команде | кандидат | см. раздел 5 |
| Claude-BugHunter, zword, Dulus | похоже (только Grok) | нет | нет | нет | одна нога |

[ФАКТ] StarScout (arXiv 2412.13459, DOI 10.1145/3744916.3764531): около 6 млн подозрительных звёзд на 18 617 репозиториях, июль 2019 - декабрь 2024 (GLM); накрутка резко выросла в 2024, AI/LLM вторая категория после фишинга, эффект фальшивых звёзд держится меньше двух месяцев (Claude). Универсального порога доли пустых профилей исследование не даёт (ChatGPT).

## 7. Прецеденты OSS -> раунд

Только то, что ноги дали со ссылкой.

| Проект | Первый всплеск | Раунд | Сумма, инвесторы | Внешний кофаундер | Ссылка (нога) |
|---|---|---|---|---|---|
| Mem0 | 16.07.2024, +137 (ClickHouse github_events, ChatGPT) | 28.10.2025 | $24M: сид $3,9M (Kindred) + A $20M (Basis Set), YC, Peak XV, GitHub Fund | нет | https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps/ (Grok, GLM; сверено 22.12: HTTP 200) · https://mem0.ai/series-a (ChatGPT) |
| Browser Use | 23.12.2024, +407 (ChatGPT) | 22-23.03.2025 | сид $17M, Felicis, A Capital, Nexus, YC, Paul Graham | нет | https://techcrunch.com/2025/03/23/browser-use-the-tool-making-it-easier-for-ai-agents-to-navigate-websites-raises-17m/ (Grok, GLM) · https://browser-use.com/posts/seed-round (ChatGPT) |
| Firecrawl | не проверено | 19.08.2025 / 22.09.2026 | A $14,5M (Nexus, YC, Tobias Lütke) / B $75M (GLM) | нет, CMO с основания | https://techcrunch.com/2025/08/19/ai-crawler-firecrawl-raises-14-5m-is-still-looking-to-hire-agents-as-employees/ (Grok) · https://dealroom.co/news/155341-firecrawl-raises-75m-series-b-to-build-a-knowledge-library-for-ai-agents (GLM) |
| Cognee | не проверено | 19.02.2026 | $7,5M (Grok) или €7,5M (Claude), Pebblebed, 42CAP, Vermilion | нет | https://www.cognee.ai/cognee-raises-seven-million-five-hundred-thousand-dollars-seed (Grok) · https://www.eu-startups.com/2026/02/german-ai-infrastructure-startup-cognee-lands-e7-5-million-to-scale-enterprise-grade-memory-technology/ (Claude) |
| Promptfoo | не проверено | 29.07.2025 (Claude); покупка OpenAI 09.03.2026 | A $18,4M, Insight Partners, a16z | нет | https://www.promptfoo.dev/blog/series-a-announcement/ (Grok, Claude) · https://www.cnbc.com/2026/03/09/open-ai-cybersecurity-promptfoo-ai-agents.html (Claude) |
| Composio | не проверено | 22.07.2025 | A $25M, Lightspeed | нет | https://siliconangle.com/2025/07/22/composio-raises-25m-funding-ease-ai-agent-development (GLM) · https://yourstory.com/ai-story/composio-funding-round-raises-29m-led-by-lightspeed-venture-partners (Claude) |
| Cline | 15.07.2024, +279 (ChatGPT) | 31.07.2025 | сид + A $32M, Emergence, Pace, 1984 | нет | https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust (ChatGPT) |
| OpenHands | 13.03.2024, +621 (ChatGPT) | 18.11.2025 | A $18,8M, Madrona, Menlo | нет подтверждения | https://www.openhands.dev/blog/weve-just-raised-18-8m-to-build-the-open-standard-for-autonomous-software-development (ChatGPT) |
| Mastra | 22.11.2024, +155 (ChatGPT) | 08.10.2025 | сид $13M, YC, Gradient | CEO Sam Bhagwat, сооснователь Gatsby | https://mastra.ai/blog/seed-round (ChatGPT) |
| Supermemory | не проверено | 06.10.2025 | $2,6M (TechCrunch) или $3M (пост основателя), Susa | нет, соло-основатель | https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/ (Claude) |
| E2B | не проверено | 28.07.2025 | A $21M | не найден | https://e2b.dev/resources/series-a (GLM) |
| Letta (вне окна) | всплеск HN после препринта 12.10.2023 (Grok) | 23.09.2024 | сид $10M @ $70M, Felicis | нет | https://techcrunch.com/2024/09/23/letta-one-of-uc-berkeleys-most-anticipated-ai-startups-has-just-come-out-of-stealth/ (Grok) |
| Earendil, General Inference | не проверено | дата не проверена / 07.12.2026 | $25M сид (GLM) / A$7,6M сид (Claude) | не найден | dealroom.co (GLM), unite.ai (Claude); одна нога каждый |

[ФАКТ] Что видели инвесторы на дату раунда: Browser Use 50 тыс. звёзд; Mem0 41 тыс. звёзд, 14 млн загрузок Python, 186 млн вызовов API за III кв. 2025; Cline 48 тыс. звёзд, 2,7 млн установок, 20 тыс. в Discord (ChatGPT по объявлениям компаний).

## 8. Устройство сделок для бизнес-кофаундера

| Модель | Доля | Вестинг | Источник (нога) |
|---|---|---|---|
| Кофаундер на старте | около 50%, медиана 51/49 (2024) | 4 года, клифф 1 год (YC, Seibel 2015) | Carta https://carta.com/data/founder-equity-split-trends-2024/ (Grok, Claude, ChatGPT) |
| Поздний кофаундер до PMF | 25-33% при одном основателе (1:2-1:3) | не указан | SaaStr, Lemkin https://www.saastr.com/fair-amount-equity-late-co-founder-2-original-founders/ (ChatGPT; сверено 22.12: HTTP 200) |
| Поздний кофаундер после раннего PMF | около 20% (1:4) | не указан | SaaStr (ChatGPT) |
| Поздний кофаундер, слабые источники | 10-30% | полный клифф | ycinsight, ideaproof, [ГИПОТЕЗА] (Claude) |
| Поздний без зарплаты | 5-15% | 4 года, клифф 1 год | [ГИПОТЕЗА] Claude и GLM (foundingmind.com, gai.ventures) |
| Первый ключевой найм (нижний ориентир) | медиана 1,75%, 75-й перцентиль 4,26% | стандарт | Carta (Claude) |
| Advisor FAST v3 (июль 2026) | стандарт 0,50% pre-seed / 0,25% seed / 0,10% A; эксперт 1,00% / 0,75% / 0,50% | 2 года, отсечка 3 месяца | https://fi.co/fast (Grok); Claude даёт 0,10-1,00% только по вторичному redbison.dev |
| Advisor, медианы Carta H1 2024 | 0,21% pre-seed, 0,12% seed, 0,05% A | 2 года, клифф 3 мес. (FAST) | Carta advisory shares (ChatGPT) |
| Fractional COO / CMO | 0,15-0,40% / 0,10-0,35% | 2-4 года, клифф 1 год | FractionalCXO, слабый источник (ChatGPT) |
| Fractional COO/CBO | 0,25-1,5% плюс оплата | не указан | beancount.io, startupfortune.com (GLM) |

[ФАКТ] Carta Founder Ownership Report 2026: у основателей после сида остаётся медиана около 56%, к серии A 36% (Claude). [ГИПОТЕЗА] Практический коридор (Claude, GLM, ChatGPT поэтапно): знакомство без доли -> advisor FAST 0,5-1% на 6 месяцев с результатом (пилот, контракт) -> доля кофаундера 5-15% (без зарплаты) или 20-30% (full-time, по SaaStr) после первой выручки. В term sheet заранее закрепить границу open-core и запрет на релицензирование ядра (Claude), плюс владение GitHub-организацией, доменом, торговой маркой и аккаунтами публикации пакетов (ChatGPT). У Headroom место кофаундера закрыто, реалистична только advisor- или fractional-роль (Claude).

## 9. Сигналы для нашего радара

[ФАКТ, проверено 22.12] Эндпоинт `GET /repos/{owner}/{repo}/stargazers/history` отвечает HTTP 200 без авторизации (marm-memory). В growth-radar-index записано, что «GitHub отдаёт 404 на даты звёзд чужих репо (замер 16.12.2026)»: Grok и ChatGPT этим эндпоинтом сняли дневную историю, значит радар может перестать ждать недели своих снимков. Правку радара в этом заходе не делал.

Дешёвые сигналы, по убыванию согласия ног:
1. **Загрузки за 30 дней на звезду** (4 ноги). Один GET в npm или pypistats. Пример: context-mode 347 941 npm при 43 708★ против claude-obsidian 72 npm при 17 270★. У ChatGPT формула U = downloads_30d / stars.
2. **Доля максимального дня в звёздах плюс устойчивость после пика** (4 ноги). Grok: красный флаг при дне больше 20% всех звёзд без релиза [ГИПОТЕЗА порог]; ChatGPT добавляет Persistence = медиана дней +8..+21 к медиане дней -14..-1.
3. **Тип владельца и живые авторы коммитов за 90 дней** (4 ноги). Отсекает корпорации и организации с десятками авторов; это же главная причина расхождений ног.
4. **Форки и issues на звезду** (Grok, Claude, GLM; ChatGPT через классификацию содержания issues). Высокие форки без issues (ARTEX 36%, cc-haha 54%) и мало issues при больших звёздах (Claude-BugHunter 12 на 38 927).
5. **Коммерческое намерение и лицензия текстом** (ChatGPT). Поиск в README «hosted version», «paid plan», «looking for a cofounder» и отрицательных фраз вроде «not currently being built as a paid», плюс чтение файла LICENSE, а не значка: GraphMemory объявлен MIT, а LICENSE «MIT-FC 1.0 (Free for All Except Anthropic / Claude)».

Одна нога: watchers на звезду (Claude: sculta 38 на 12 400★), подписчики автора на звезду (Claude: у rea ~1 600 подписчиков).

## 10. Решение и первый ход

[ГИПОТЕЗА, моё решение] Пять касаний без просьбы о доле, в первом сообщении только измеримая польза. Отправка сообщений третьим лицам в этом заходе не делалась.

1. **context-mode, Mert Koseoglu.** Почему: две ноги, соло-автор, сверенные 43 708★ и 347 941 npm за месяц, сам объявил платный шлюз. Риск: лицензия NOASSERTION (сверено 22.12), читать до любых разговоров. Канал: X @mksglu или contextmode.ai. Первое касание (по Grok и Claude): «context-mode recorded about 348k npm downloads in the last 30 days. We run Claude Code, Codex and Gemini across several machines and can publish an independent before/after token benchmark for your Private AI Gateway, plus a one-page for eng managers. Want the numbers first?»
2. **Headroom, Tejas Chopra (тёплая дверь).** Почему: принятые PR, enterprise-план, pre-seed закрыт. Роль: advisor, не кофаундер. Канал: тред принятого PR или контакт с сайта headroomlabs.ai. Касание (по ChatGPT): «I've already contributed to Headroom. We can independently measure compression, task success, regressions and effective subscription capacity across a real multi-agent setup, as a joint benchmark you can use in enterprise conversations. Interested?»
3. **marm-memory, Lyellr88 (тёплая дверь).** Почему: Apache-2.0, 4 автора, сверено 656 загрузок PyPI за месяц. Риск: автор публично не строит платную версию, поэтому предлагать совместимый сервис или внедрение, а не SaaS. Канал: GitHub Discussions. Касание: «MARM had about 650 PyPI downloads last month. Without changing your roadmap, I can write a one-page on MARM for teams that refuse hosted memory and run a reproducible recall benchmark on our agent fleet. You edit everything before anyone sees it.»
4. **claude-obsidian, Agrici Daniel.** Почему: две ноги, 17 270★, автор уже зарабатывает на сообществе. Риск: 72 загрузки npm в месяц, автор сам силён в маркетинге. Касание (по Claude): «claude-obsidian has a B2B case: a Markdown team knowledge base without vendor lock-in. I can draft a team-pilot offer and bring three teams to try it. Useful?»
5. **Stringers, Komako.** Почему: API и данные уже есть, 1 976★ (сверено 22.12). Риск: одна нога, права на данные и состав команды не проверены. Канал: stringers.io. Касание (по ChatGPT): «I'd like to test Stringers with real app builders and bring you structured feedback on which API capabilities they would actually pay for. Would that be useful?»

Резерв: Explainroo (8 312 npm, автор «Available for freelance work»), optimAIzr (объявлен Pro). Отрезано: freefall, rea, Decepticon (abliterated-модели и анонимная команда), проекты GLM с 50+ контрибьюторами.

## 11. Ограничения

- Режимы ног: ChatGPT работал как GPT-6.3 Astra Medium + web.run, отдельного режима Deep research в UI 22.12 не было; его CSV лежит в sandbox ChatGPT и в волт не выгружен. Grok снят 16.12, на 6 дней старше остальных: его звёзды ниже на 1-5%. Claude.ai без GitHub API, на агрегаторах, «поисковый бюджет исчерпан». GLM без авторизации GitHub, без трёхмесячных точек, нога собрана из docx.
- Missing: Gemini (a2@ дважды сбросил чат без URL, a@ Deep research disabled) и Mistral (лимит бесплатных сообщений). Кворум 4/6.
- Не проверено ни одной ногой: доля фейковых аккаунтов у любого проекта, размер Discord, зависимые репозитории, корпоративные авторы issues, отсутствие непубличных раундов, готовность мейнтейнеров делиться долей. Ни один финалист не пишет публично «ищу кофаундера».
- Мои проверки 22.12.2026 03:10 UTC (curl, коды ответа):
  - https://github.com/mksglu/context-mode HTTP 200; API: 43 708★, 2 880 форков, лицензия NOASSERTION, владелец User.
  - https://github.com/headroomlabs-ai/headroom HTTP 200; API: 82 435★, Apache-2.0, Organization.
  - https://github.com/Lyellr88/marm-memory HTTP 200; API: 441★, 93 форка, Apache-2.0, User.
  - https://github.com/morluto/rea HTTP 200; API: 506 913★, 120 933 форка.
  - https://github.com/deepseek-ai/deepseek-harness HTTP 200; API: 298 427★, Organization.
  - https://github.com/komako-workshop/stringers HTTP 200; API: 1 976★.
  - https://api.github.com/repos/AgriciDaniel/claude-obsidian: 17 270★.
  - https://api.npmjs.org/downloads/point/last-month/context-mode HTTP 200: 347 941 за 21.11-20.12.2026.
  - https://pypistats.org/api/packages/marm-mcp-server/recent HTTP 200: last_month 656.
  - https://api.npmjs.org/downloads/point/2026-11-22:2026-12-21/explainroo HTTP 200: 8 312.
  - https://api.github.com/repos/Lyellr88/marm-memory/stargazers/history HTTP 200.
  - https://github.com/Lyellr88/marm-memory/blob/MARM-main/docs/ROADMAP.md HTTP 200 (цитату внутри не перечитывал).
  - TechCrunch Mem0 HTTP 200; SaaStr late co-founder HTTP 200.
- Звёзды остальных кандидатов из раздела 2 взяты из ног без моей перепроверки.
- Файл `_STYLE-footer.md` полным поиском `find` по волту не найден (на него ссылаются старые заметки), поэтому атрибуция ниже стандартной строкой.

## 12. Ссылки на оригиналы ног

- Заказ: «внутренний архив лаборатории»
- Grok: «внутренний архив лаборатории»
- ChatGPT: «внутренний архив лаборатории»
- Claude.ai: «внутренний архив лаборатории»
- GLM: «внутренний архив лаборатории»
- Связано: insight-DR-DR26-12-17-MACSTUDIOM4-08-0812-oss-monetization · insight-2026-10-23-warm-repos-pool

growth-radar-index

## Атрибуция
Заказали Tony Dzi (Anton Dziatkovskii) и Майкрофт, Palo Alto AI Research Lab.
