---
dr_id: DR26-12-02-MACSTUDIOM4-07-1228
title: "Антибот-стены и браузеры для агента подач: синтез ДР"
date: 
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

# Антибот-стены и браузеры для агента подач: синтез ДР

Machine: MacStudioM4 · Agent: Claude Code (Opus 5.5) · Operator: Anton · 2026-12-02 · сессия S72809

Связи: browserbase-eval-20261201 (эвал 01.12, статья `projects/browserbase-eval-20261201/article/`), hub-job-search. Оригиналы ног: `_originals/deep-research/DR26-12-02-MACSTUDIOM4-07-1228-antibot-browser-engines-<vendor>.md`.

## Вопрос
Почему в эвале 01.12 Playwright Firefox (headless) прошёл Indeed и Reddit 3/3, а все Chromium-варианты получили BLOCKED; верна ли гипотеза Антона «у сайтов аллергия на самый популярный у агентов браузер (Chromium/CDP)»; какие редкие движки пробовать; какие капчи реально стоят на ATS.

## Наши замеры (база, 01.12, один домашний IP, один день, n мал)
- Стенд без LLM, 27 URL: pw-firefox 22 OK, browserbase 20, pw-chromium 18, chrome-headless 18 (`report-table.md`).
- UA у pw-chromium и chrome-headless содержал `HeadlessChrome`; у Firefox обычный `Firefox/150.0` (`results/*.jsonl`, поле `ua`).
- `navigator.webdriver = true` у Firefox тоже, а он прошёл. Browserbase webdriver=false и всё равно 403 на Indeed/Reddit.
- Indeed отдал Chromium 403 «Blocked - Indeed.com» на первом же запросе документа, до исполнения JS страницы.

## Вердикт по гипотезе Антона: частично верна, в основном подмена причины
5 из 5 ног независимо: «частично верна». Сайты не любят не движок Chromium и не CDP как таковые, а **дефолтную сборку Playwright headless Chromium, которая сама представляется `HeadlessChrome`**, и облачные IP.

Опоры:
1. 403 пришёл на первый HTML-запрос: в этот момент сервер видит только IP, TLS/HTTP2 и заголовки. JS-признаки (webdriver, CDP, WebGL) ещё не сработали (claude.ai, Mistral, Gemini; вывод из нашего же замера).
2. IP у Firefox и Chromium один и тот же, значит IP не объясняет разницу дома; объясняет только провал Browserbase (все ноги).
3. TLS Chromium настоящий хромовский: по замеру ScrapeBadger 2026 curl_cffi с профилем Chrome получил на Indeed 200 вместо 403 с того же IP (claude.ai; CLAIMED третьей стороной, у нас не перепроверено).
4. Playwright с 1.49 по умолчанию гоняет headless через отдельный бинарь `chromium-headless-shell` (**проверено curl'ом**: github.com/microsoft/playwright/issues/33566, 200, цитата «will use chromium-headless-shell when running headless»).

Что в гипотезе верно: исследования и коммерческие детекторы заточены под Chromium/CDP, у Firefox/Juggler меньше опубликованных сигнатур (CLAIMED, не измерено количественно).

## Расхождения ног (не усредняем)
- **CDP-утечки.** ChatGPT и Grok ставят CDP на 2 место (High). claude.ai и Mistral ставят низко: классический сигнал Runtime.enable сломан двумя коммитами V8 в мае 2025 (Chrome 138, Castle.io 2025-08-28), и он не может дать 403 до JS. Довод claude.ai сильнее для первого запроса; для капч на странице CDP-след остаётся в игре.
- **Третий кандидат.** ChatGPT предлагает stock Firefox + Selenium/geckodriver BiDi как чистый контроль Juggler-vs-стандарт; claude.ai, Gemini, Grok, Mistral ставят patchright (headful, `channel="chrome"`).
- **Lever.** ChatGPT нашёл первоисточник Lever help с hCaptcha (страница 200, текст SPA curl'ом не читается, ⚠️ содержимое не сверено); Grok пишет «мало данных». claude.ai: hCaptcha на Lever отбивала даже решённую человеком капчу при webdriver=true (zenpilot issue #8, n=1).
- **Indeed durability.** claude.ai: в job-newsroom #1 (сент. 2026) даже настоящий Chrome headless=new ловил вызов на втором и следующих запросах сессии: один чистый заход не доказывает устойчивость. Это касается и нашего Firefox 3/3.

## Шортлист движков (консенсус)
| Кандидат | Голоса ног | Почему |
|---|---|---|
| Настоящий видимый браузер со своим профилем, агент через расширение, человек решает капчу и жмёт Submit | ChatGPT #1, claude.ai #1, Grok #3 | нет webdriver, родные TLS/HTTP2/куки; единственный вариант, где решённая человеком hCaptcha не отбивается |
| **Camoufox** (патченый Firefox, Juggler, Python, Playwright-совместим) | claude.ai #2, Grok #1, Gemini, Mistral | наследует то, что у нас уже сработало, плюс правит webdriver и headless-признаки; живой, релизы ноябрь 2026 (claude.ai, версии в источниках расходятся) |
| **patchright + системный Chrome, headful, persistent profile** | claude.ai #3, Grok #2, Gemini, Mistral | если нужен Chromium (Stagehand, Browserbase); прирост в основном от headful, сам патч даёт мало (scalebrowser 25 vs 24 из 31) |
| stock Firefox + geckodriver/BiDi | ChatGPT #3 | контроль: Juggler или просто «не Chromium» |
Не брать: undetected-chromedriver (последний PyPI 2024-02-17, заброшен), Lightpanda (нет рендера, CDP-флаг 100%), Ladybird/Servo (альфа, WebDriver падает), Pale Moon/LibreWolf/Waterfox (никто не нашёл рабочего драйвера или замеров). curl_cffi только как сетевой контроль, формы с капчей не отправит.

## Капчи на ATS и досках (Q4)
| Площадка | Что стоит | Когда | Уровень доказательства |
|---|---|---|---|
| Greenhouse | невидимая Google reCAPTCHA; эскалация в чекбокс или код на почту | на Submit | первоисточник, **проверено curl** (support.greenhouse.io …115005448066, 200) |
| Ashby | своя «Application Spam Protection» (Strict…Off), видимую hCaptcha видели после Submit | на Submit | документ Ashby + репо 2026 |
| Lever | hCaptcha (невидимая, `execute()` на Submit) | на Submit | Lever help (⚠️ не сверено) + репо 2026 |
| Workday | Cloudflare `__cf_bm`, ханипоты, 429; именной капчи не найдено | вход/регистрация/частые запросы | cookie-доки Workday; наш 429 у chrome-headless |
| Indeed | Cloudflare WAF + Bot Management; Turnstile на входе; reCAPTCHA в Indeed Apply | загрузка страницы, вход, отклик | кейс Cloudflare (страница 200, ⚠️ текст про Bot Management в навигации, не в кейсе) + наш замер |
| LinkedIn | своя проверка при входе; Arkose/FunCaptcha по слабым данным | вход, рискованные действия | LinkedIn help; вендор Easy Apply не установлен |
| iCIMS | hCaptcha (+ AWS WAF CAPTCHA по репо) | шаг email/Next | список субпроцессоров iCIMS (⚠️ PDF сжат, curl'ом не прочитан) |
| Oracle Recruiting (Taleo-наследник) | hCaptcha, включается настройкой | apply/профиль | **проверено curl** (docs.oracle.com … enable-hcaptcha) |
| Workable | Cloudflare (+Turnstile) | форма | help Workable + security.pdf |
| SmartRecruiters, Wellfound | DataDome (слайдер) по репо; у SmartRecruiters в cookie-политике reCAPTCHA | загрузка/отправка | слабые, репо 2026 |
Kasada, Imperva, PerimeterX/HUMAN, Akamai на этих ATS: ни одна нога первичных доказательств не нашла.

Главное для дела: на трёх нужных Антону ATS (Greenhouse, Lever, Ashby) капча невидимая и решает **на Submit** по оценке браузера и IP. Человек, нажимающий Submit в своём браузере, это ровно тот случай, под который они настроены.

## Правила и риски (Q5)
- Indeed ToS (обновлены 2026-09-29) прямо запрещают автоматизировать Indeed Apply: «use of any automation, scripting, or bots to automate the Indeed Apply process outside of Indeed's official vendors and tooling is prohibited» (**проверено curl**, indeed.com/legal). Значит наш «Firefox прошёл Indeed» годится как замер, но не как путь подачи.
- LinkedIn User Agreement §8.2 запрещает ботов и расширения, автоматизирующие активность; риск ограничения аккаунта.
- Работодательские ATS: риск не бан, а отказ спам-фильтром.
- Безопасная схема (все 5 ног): агент ищет, пишет, заполняет форму на ATS работодателя в видимом браузере с домашнего IP; человек решает интерактивную капчу и жмёт финальный Submit; на LinkedIn/Indeed агент только готовит текст; без капча-ферм; скрин подтверждения каждой подачи (Lever/Ashby молча не отправляют при отбитом токене).

## План небольшого замера (без прогона, ждёт слова Антона)
Стенд: `projects/browserbase-eval-20261201/`, без LLM через `bench.py` (27 URL) и с агентом через `agent_eval.py` + `run_matrix.sh`. Подробно: `projects/browserbase-eval-20261201/next-engine-test-plan.md`.
1. **2×2 «заголовки или движок»** (Mistral, claude.ai, Gemini): pw-chromium как есть / pw-chromium с обычным UA Chrome 158 + Sec-CH-UA / pw-firefox как есть / pw-firefox с UA `HeadlessChrome`. Indeed, Reddit, claude.ai/login, x.com по 5 раз в свежем контексте. Ожидание: Chromium с нормальным UA проходит Indeed → гипотеза «аллергия на Chromium» опровергнута, причина в заголовке.
2. **Камоуфокс и patchright-headful против pw-firefox** на тех же 15 агентских задачах + заполнение Greenhouse/Lever/Ashby до кнопки Submit (без отправки). Ожидание: все три грузят страницы; разница проявится на капчах форм.
3. **Устойчивость**: победитель из 1-2, 20 страниц Indeed подряд в одной сессии против 1 страницы на сессию. Ожидание: деградация после первых запросов у любого движка (job-newsroom #1).
Стоимость: 0 денег, Browserbase не нужен; агентский прогон на 1 дешёвой модели (glm-5.3-sub или claude-haiku-5.5-low) ≈ 3 движка × 15 задач × 3 повтора.

## Ограничения
- Ноги ссылаются в основном на хоббийные GitHub-репо 2026 и блоги прокси-вендоров (коммерческий интерес). Первоисточники подтверждены только для Greenhouse, Oracle, Indeed ToS, Playwright headless-shell.
- В теле отчётов claude.ai и Mistral ссылки списком в конце (гейт: 0 инлайн), привязка цитат к утверждениям не проверена.
- Grok шёл на Expert + skill deep-research: Heavy за пейволлом Ultra $200, не покупали.
- claude.ai Research автоматически получил доступ к коннектору Google Drive аккаунта 590983a (запись карточки отчёта); в следующий раз снимать коннекторы до Send.
- GLM-нога не собрана на момент синтеза; если доедет, дописать «ПОПРАВКА <дата>» сюда, отдельную заметку не создавать.

## Ссылки на чаты ног
- ChatGPT (a2 Pro, Deep research Extra High): https://приватный чат
- claude.ai (Fable 5.2 Extra + Research): https://приватный чат
- Gemini (a@, Deep research): https://приватный чат
- Grok (Expert + deep-research): https://приватный чат
- Mistral (Vibe Work + deep-research): https://chat.mistral.ai/work/641cf28f-b603-403c-89da-eca8b9a3c33c
- GLM (GLM-5.3 Max, не завершён): https://приватный чат

## Атрибуция
Заказали Tony Dzi (Anton Dziatkovskii) и Майкрофт, Palo Alto AI Research Lab.
