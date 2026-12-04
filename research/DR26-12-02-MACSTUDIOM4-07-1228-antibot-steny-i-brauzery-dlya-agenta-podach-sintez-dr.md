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
- GLM-нога доехала 2026-12-03, разбор в разделе «ПОПРАВКА 2026-12-03» ниже.

## Ссылки на чаты ног
- ChatGPT (a2 Pro, Deep research Extra High): https://приватный чат
- claude.ai (Fable 5.2 Extra + Research): https://приватный чат
- Gemini (a@, Deep research): https://приватный чат
- Grok (Expert + deep-research): https://приватный чат
- Mistral (Vibe Work + deep-research): https://chat.mistral.ai/work/641cf28f-b603-403c-89da-eca8b9a3c33c
- GLM (GLM-5.3 Max, завершён, 57,9 тыс. знаков, 190 источников): https://приватный чат

## Атрибуция
Заказали Tony Dzi (Anton Dziatkovskii) и Майкрофт, Palo Alto AI Research Lab.

## ПОПРАВКА 2026-12-03: нога GLM (6/6)

Machine: MacStudioM4 · Agent: Claude Code (Opus 5.5) · S72809 · 2026-12-03

Источник: ответ GLM-5.3 Max в чате z.ai (ссылка выше), гейт `dr_leg_gate --strict` PASS, 190 источников. Оригиналы: `_originals/deep-research/DR26-12-02-MACSTUDIOM4-07-1228-anti-bot-walls-browser-engines-ai-agent-test-glm.md` (собран Mac/glm_lib.py) и копия в очереди `results/glm.md`.

**Сходится с синтезом.**
- По гипотезе Антона тот же вердикт: верна частично. Сайты не любят дефолтный профиль автоматизации Chromium, а не сам движок, и отдельно облачные IP. Причина №1 тоже совпадает: метка `HeadlessChrome` в UA плюс классические признаки headless (пустые plugins, программный WebGL SwiftShader, расхождение Client Hints).
- Browserbase как смешанный фактор: в нём одновременно поменялись IP и движок.
- В шортлисте те же Camoufox (№1 у GLM) и patchright headful с persistent-профилем (№2).
- Q5 тот же: LinkedIn UA 8.2 прямо запрещает ботов, Indeed Apply ведёт человек.

**Новое или расходится.**
1. **CDP.** GLM ставит утечку `Runtime.enable` причиной №2 с высокой уверенностью, ссылаясь на rebrowser и DataDome. Важно: голоса ног за «CDP важен» (ChatGPT, Grok, GLM за; claude.ai, Mistral против) НЕ складываем в перевес — это стекинг чужих мнений на одни и те же источники (rebrowser, DataDome), а не замер (правило «сошлись ≠ подтверждение»). Остаётся СПОР, его может решить только опыт с изолированной переменной, а не счёт голосов. Наш замер 01.12 этот вопрос не разделяет.
2. **Третий кандидат: curl_cffi как слой данных.** Списки и карточки вакансий Greenhouse, Ashby, Lever и Workable GLM предлагает забирать HTTP-запросами с TLS и HTTP/2 настоящего Chrome, а браузер поднимать только для логина и подачи. Это CLAIMED, на наших сайтах не мерено. Идея дешёвая, её стоит добавить в прогон 2 как отдельную ветку без браузера.
3. **Lever.** GLM капчу в настройках формы Lever не нашёл, по опыту сообщества боты проходили без вызова. Ноги расходятся, отметка ⚠️ у Lever остаётся.
4. **iCIMS, Arkose, PerimeterX/HUMAN.** Ни на одной из названных площадок GLM их не нашёл (NOT FOUND). Это совпадает с нашей ⚠️ по iCIMS.
5. **Workday.** Ограничение частоты запросов, а при подозрении Cloudflare-вызов, который приходит как 429. Это совпадает с нашим 429 на Workday у headless-Chromium (эвал 01.12; в опыте №1 03.12 pw-chromium получил 429 в 5 заходах из 5, заголовок «Just a moment...»). В опыте №1б клетка смешанная: patchright headless BLOCKED 4/5, OK 1/5.
6. **Ashby.** Кроме своей оценки спама при отправке, GLM видит cookie Cloudflare `__cf_bm` и продукт Ashby против фейковых кандидатов (Fraudulent Candidate Detection).
7. **Опыты.** GLM-E1 совпадает с нашим опытом №1 (UA). GLM-E2 добавляет матрицу 2×2: {stock, patchright} × {headless, headful}, чтобы отделить CDP от headless. Если прогон 1 у S70691 не закроет вопрос, это кандидат на следующий шаг.

**Ограничения ноги.** После 65 запросов GLM упёрся в лимит веб-инструмента. Дословный текст правил Indeed и часть дат релизов он не перепроверил и сам пометил их `~` и `[partial]`. ScrapeOps (patchright 26,6%, Lightpanda 45,6%, стоковый Playwright 24,9%) это один стенд со своей методикой.

**Итог синтеза не меняется.** Вердикт и тройка кандидатов те же. Добавилась curl_cffi как отдельная ветка без браузера. Статус CDP остаётся СПОРОМ, подсчёт голосов ног его не решает. Уточнение 03.12 (панель, Codex): матрица 2×2 GLM-E2 ({stock, patchright} × {headless, headful}) сама CDP тоже не выделит, потому что stock и patchright различаются многими заплатками; нужен опыт, где меняется одна вещь.

_Поправку проверила панель чужих моделей (codex OK, glm OK; claude своей семьи дал доказанный NOT_OK на счёт «3:2» — учтён и исправлен). Независимых чужих семей 2 из 3, панель неполная: grok/mistral/gemini/agy/muse не ответили на этом прогоне._

## ЗАМЕР S70691 2026-12-03: Chromium в окне прошёл Indeed 5/5, причина отказа не установлена

Machine: MacStudioM4 · Agent: Claude Code (Opus) · S70691 · домашний IP, 0 токенов, по 5 заходов/клетка.
Прогон плана опыта №1 и №1б. Сырьё и отчёты: `projects/browserbase-eval-20261201/walls-20261203/walls.jsonl`, `walls2.jsonl`, `report-walls.md`, `report-walls2.md`. Статья: `article/headless-not-chromium-2026-12-03.{ru.,}md`.

**Главный измеренный вывод (твёрдый, узкий):** движок Chromium сам по себе не приговор на Indeed. patchright + настоящий Chrome в видимом ОКНЕ прошёл Indeed 5/5, тот же patchright headless получил BLOCKED 5/5. Гипотеза Антона в форме «Indeed режет сам движок» на этой клетке не подтвердилась. Что движок нигде и никак не влияет, этим замером НЕ доказано (поправка панели 03.12: Codex, Grok).
- Опыт №1 (однопеременно по UA-связке): смена «HeadlessChrome» на обычный Chrome + client hints + locale открыла у Chromium x.com, Reddit и Workday (по 5/5, заголовки настоящих страниц) и частично claude.ai (3/5). У Firefox подпись «HeadlessChrome» закрыла Indeed и claude.ai (403, 5/5), на Reddit и x.com дала ответ без HTTP-кода (5/5), а Workday остался открыт 5/5 (сверено по `walls.jsonl` 03.12, S11208). Indeed отказал headless-Chromium даже с обычным UA (второй слой глубже заголовков).
- Опыт №1б: patchright headful 5/5 на Indeed, claude.ai, x.com и Workday, на Reddit стена 5/5 (см. поправку ниже); patchright headless: BLOCKED 5/5 на Indeed и claude.ai, на Workday BLOCKED 4/5 и OK 1/5, на x.com ERROR 5/5; Camoufox (headless) прошёл Indeed 5/5.
- **Что НЕ разделено начисто (честно):** «видимое окно» vs «чистый отпечаток». Опыт №1 и №1б — разные скрипты, менялось не по одной вещи. Ближе всего к однопеременным два сравнения: UA-связка (№1, менялись UA + client hints + locale) и флаг окна для одной сборки (№1б). Но и флаг окна не чистая переменная: вместе с ним меняется отпечаток (графика, размеры окна и прочее), поэтому «окно» и «отпечаток» не разделены. Следующий шаг (GLM-E2): patchright-Chrome headless под `xvfb` с тем же отпечатком.
- Спор ног ДР (ChatGPT/Grok/GLM за CDP vs claude.ai/Mistral против) не решаем счётом голосов; наш замер говорит только «на Indeed не сам движок»; причина отказа (CDP, headless-признаки, графика) не установлена и ждёт xvfb-клетки. Матрица GLM-E2 {stock, patchright} × {headless, headful} сама CDP не выделяет: stock и patchright различаются многими заплатками сразу. Перед прогоном надо записать, какие признаки фиксируем.

**Контур сборки (панель чужих семей, на подписках):** 4 раунда, отвечали 2–3 семьи/раунд (grok/mistral/gemini флэйк ночью). GLM стабильно OK. Codex (доказанный NOT_OK) поймал по делу: (1) перегиб «движок» → исправлен; (2) перегиб «дело в окне» → исправлен; (3) кросс-скриптовая нестыковка №1 vs №1б → названа; (4) баг `bench.classify`: 403/429/503 с телом >4000 без стоп-слов возвращал OK → исправлен (любой 403/429/503 = BLOCKED), красный тест `_test_classify_403.py`; проверено: в наших данных 0 таких случаев, выводы не затронуты; (5) «менялась только подпись» → уточнено до UA+hints+locale. ⚠️ Полный кворум ≥3 чужих семей с OK за ночь не собран: панель неполная по доступности рельс, не по существу.

## ПОПРАВКА 2026-12-03 (вторая): Reddit у patchright = стена, статус ДР applied

Machine: MacStudioM4 · Agent: Claude Code (Fable 5.2) · сессия S11208 (доводка S72809) · 2026-12-03

- **Ложный OK.** В разделе замера выше стояло «patchright headful 5/5 на всех». По сырью `walls2.jsonl` все 10 заходов patchright на Reddit (5 в окне, 5 headless) вернули 200 с заголовком «Reddit - Prove your humanity»: это проверка на человека, а не страница. Находка S62701 (вычитка GPT-6 Astra), перепроверено по сырью 03.12. Исправлены этот раздел и `projects/browserbase-eval-20261201/report-walls2.md`; статья `article/headless-not-chromium-2026-12-03` уже в версии v2.
- **Что стоит твёрдо.** Indeed: patchright + Chrome в окне 5/5, Camoufox headless 5/5. Гипотеза «Indeed режет сам движок Chromium» на этой клетке не подтвердилась; шире этого замер не говорит.
- **Что открыто.** Механизм («окно» или «чистый отпечаток») не разделён; Reddit для patchright закрыт в обоих режимах, то есть «рецепта на всё» нет. Следующий опыт: GLM-E2 под `xvfb`, запуск по слову Антона.
- **Что остаётся утверждением ног, а не замером (панель 03.12, Codex).** «Причина №1: метка HeadlessChrome плюс признаки headless» в тексте выше это версия ног ДР: в опыте №1 менялась связка UA + client hints + locale, отдельные признаки не изолированы. «Облачные IP» наш замер не проверял совсем: все заходы с одного домашнего адреса. Запуск под `xvfb` сам не гарантирует тот же отпечаток, поэтому перед следующим опытом отпечаток надо снять и сравнить, а не предполагать.
- **Статус.** ДР применён: по нему проведён замер, вышла статья, выбрана связка для подач (patchright + Chrome в окне, человек на Submit; Camoufox для чтения). В реестре `applied`.
