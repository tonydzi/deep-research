---
dr_id: DR26-12-08-MACSTUDIOM4-05-1518
title: "CoreWeave Forge: fine-tune и evals агентов (синтез DR26-12-08-MACSTUDIOM4-05-1518)"
date: 
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

# CoreWeave Forge: fine-tune и evals агентов (синтез DR26-12-08-MACSTUDIOM4-05-1518)

Machine: MacStudioM4 · Agent: Claude Code (Opus 5.5) · Operator: Anton · 2026-12-08 · рутина auto-macstudiom4-261208-dr-runner-05-1518 · сессия S16697

Повод: вебинар CoreWeave Virtual Workshop "Fine-Tune and Evaluate an AI Agent", 08.12.2026, 11:30 ET, ведущий Travis DePuy. Связано: coreweave-20261208 (папка `.shared/acceptance/coreweave-20261208-claude` в AI-Workspace).

## Вердикт одной фразой

Forge продаёт не дешёвое обучение, а замкнутую петлю «прод-трейсы -> датасет -> LoRA SFT/RL -> автохостинг -> сравнение до/после» в одном аккаунте. Публичных кейсов дообучения с названным клиентом и цифрами два (You.com+NVIDIA, Method), оба измерены вендором и участниками, независимой проверки нет ни у одного.

## Проверено мной по первоисточнику (curl 08.12.2026, все HTTP 200)

| Факт | Цитата первоисточника | URL |
|---|---|---|
| Agent Lens: Insights и онлайн LLM-судьи бесплатны до конца 2026 | "Insights and online LLM judges are free until the end of 2026." | https://www.coreweave.com/blog/automate-agent-observability-and-improvement-with-coreweave-agent-lens |
| Serverless SFT: $2.70 за GPU-час активного обучения, контекст 32K | "Training costs $2.70 per GPU-hour, prorated by active training time, with a 32K context limit." | https://www.coreweave.com/forge-pricing/post-training |
| Forge Pro от $60/мес, есть Free и Enterprise | "Free, Pro from $60 per month, and custom Enterprise" | https://wf.coreweave.com/forge-pricing |
| Model Distillation бесплатна в превью | "Model Distillation is free during Private Preview." | https://wf.coreweave.com/forge-pricing |
| You.com+NVIDIA: BrowseComp 36.97% -> 45.45%, вызовов инструментов 168 -> 115 | "reached 45.45% accuracy on BrowseComp, compared with 36.97% for the original baseline" | https://www.coreweave.com/blog/post-training-at-the-frontier (22.10.2026) |
| Method: Llama 3.1 8B, дистилляция, 57.5% побед head-to-head | "won 57.5% of head-to-head evaluations against the version that had been running in production" | https://www.coreweave.com/blog/closing-the-loop-between-inference-and-post-training (05.10.2026) |
| Вебинар: ведущий Travis DePuy, регистрация закрыта | "Presenter: Travis DePuy, Senior Account Solutions Architect at CoreWeave"; "Sold Out" | https://luma.com/wandb-dpo1 |

## 1. Что продаёт и почём (сошлись 5/5 ног)

- **Forge** (запуск 30.09.2026, Fully Connected 2026): зонтик над W&B Models, Weave, Agent Lens, Serverless SFT/RL (бывший OpenPipe: ART, RULER), Serverless Inference, Notebooks (бывший marimo), Sandboxes, ARIA, Registry. Тарифы: Free $0, Pro от $60/мес (команды до 50 человек, 30 дней триала), Enterprise по договору.
- **Serverless SFT и RL**: $2.70 за GPU-час только активного обучения. Роллауты, оценки, LLM-судья RULER и хранение оплачиваются отдельно по ставкам инференса. Это главный скрытый счёт у RL.
- **Serverless Inference**: оплата за токены; LoRA после SFT/RL хостится автоматически по цене базовой модели.
- **Weave**: квота ингеста Free 1 ГБ/мес, Pro 1.5 ГБ/мес, сверх $0.10/МБ (около $100/ГБ) на Pro, $0.20/МБ на Enterprise.
- **ARENA**: 14-дневная оценочная лаборатория, бесплатно для «квалифицированных» команд.
- **Бесплатно до конца 2026 по дате**: только Agent Lens Insights и онлайн-судьи. ARIA и кредит $5/мес на инференс в Pro: «на ограниченное время» без даты. Обучение SFT/RL сейчас платное.

## 2. Кейсы клиентов

| Клиент | Модель | Метод | Метрика до -> после | Кто мерил | Независимо? | Ноги |
|---|---|---|---|---|---|---|
| You.com + NVIDIA | Nemotron 3.5 Lightning 30B-A3B | SFT (4 932 трейса) -> RL GRPO (1 480 задач), около 9 ч на B200, RL Rollouts | BrowseComp 36.97% -> 45.45%; вызовы 168 -> 115 | CoreWeave, NVIDIA, You.com совместно; карточка HF «self-reported» | Нет | 5/5 |
| Method (банк IVR) | Llama 3.1 8B | дистилляция: 2024 на GPT-4o, август 2026 переразметка GPT-5.6 Sol + Model Distillation | 57.5% побед против прод-версии | CoreWeave (блог) | Нет | только Grok (проверено мной) |
| Willow Voice | своя ASR + малая LLM | SFT -> RL-скореры | цифр нет, только качественно | CTO в интервью SiliconANGLE | частично | Grok, GLM |
| OpenPipe ART·E (демо, не клиент) | Qwen 2.5 14B | RL GRPO + RULER | «точнее o3, в 5 раз быстрее, в 64 раза дешевле» | OpenPipe | Нет | claude.ai, ChatGPT |
| MasterClass, Cline, Grammarly | н/д | без дообучения: трейсинг/инференс | количественных метрик нет | вендор | — | 4/5 |
| Canva, SquadStack, QA Wolf | н/д | «строят на Forge» / «will use» | нет | пресс-релизы | — | 3/5 |

Важная оговорка (ChatGPT, claude.ai, Gemini): у You.com часть прироста дала смена поискового слоя (около 4% ещё до обучения), а Nemotron 3.5 Lightning уже был пост-тренирован NVIDIA. Эффект «обучение на CoreWeave» чистым не выделен.

## 3. Зачем клиентам и альтернативы

- Боль (слова вендора): прод-трейсы не доезжают до следующего цикла обучения, потому что наблюдаемость, данные, обучение и оценка у разных поставщиков. Вторая боль: фронтир-API дорог и медлен для узкой агентной задачи.
- Together и Fireworks: SFT за токен (около $0.48–0.50 за 1M для LoRA до 16B), дешевле и проще для чистого SFT. Modal: голые GPU посекундно (H100 около $4/ч), всё пишешь сам. Tinker: низкоуровневый API, оплата за операции с токенами. OpenAI RFT: сворачивается (по сторонним обзорам, первоисточник OpenAI ни одна нога не открыла).
- Отличие CoreWeave: связка наблюдаемости и обучения в одном месте, а не цена прогона. $2.70/ч напрямую с RFT Fireworks ($7+/ч) не сравнить: тип GPU не указан, роллауты отдельно.

## 4. Риски

- Все цифры эффективности (Agent Lens «+20% обнаружения сбоев», Serverless RL «-40% стоимости», ARENA «>2x», Hot-Load «15x») вендорские, третьей стороны нет ни одной.
- Скрытые счета: роллауты и судьи RL, Weave сверх квоты, хранение; цена Agent Lens после 2026 не объявлена.
- Привязка: веса LoRA переносимы, ART/RULER/marimo open source; держат не веса, а накопленные трейсы, датасеты, судьи и оценки в Weave/Agent Lens. Futurum (06.10.2026): сервисный слой работает только на CoreWeave.
- Финансы CoreWeave (10-Q за 3 кв. 2026, по claude.ai и sec-api.io, мной построчно не сверено): долг около $46.9 млрд на 30.09.2026, два клиента дают 54% выручки квартала.
- Документация противоречит сама себе: страница Usage limits местами пишет «Training is free during the public preview», страница цен даёт $2.70; контекст SFT 64K в тексте и 32K в разметке (32K подтверждено мной в JSON страницы цен).

## Расхождения между ногами (не усредняю)

- **Grok против остальных по «бесплатно до конца 2026»**: Grok написал «нет публичного обещания». Опровергнуто первоисточником (цитата выше): обещание есть, но только на Agent Lens Insights и судей.
- **Grok один нашёл Method** (57.5% head-to-head, Llama 3.1 8B). Проверено мной, это второй названный кейс с цифрой. Остальные четыре ноги его пропустили.
- **Округление You.com**: Gemini пишет «37% -> 45%, +21.6% отн.», первоисточник даёт 36.97% -> 45.45%, +22.94% отн. Беру первоисточник.
- **Сокращение вызовов инструментов**: 31.55% (блог), 30.24% (другие посты CoreWeave), около 32% (карточка HF). Беру блог.
- Критерии ног: claude.ai и ChatGPT судили строже всех по независимости и сделали упор на скрытые счета; Gemini дал самую длинную таблицу продуктов; Grok шире всех по клиентам, но слабее по привязке цитат (13 ссылок в тексте из 141); GLM дал свежие оценки «самая полная петля на рынке» [О].

## Что это значит для нас

- Вебинар покажет цикл Serverless SFT (LoRA) -> Inference -> Agent Lens на учебной задаче «логистика в пустыне»; RL там, судя по описанию, не будет.
- Дешёвый вход: бесплатны Insights и онлайн-судьи Agent Lens до конца 2026 (цитата в таблице выше), Forge Free $0; «туториал SFT стоил $0.57» ⚠️ источник не проверен мной, не цитировать. Для своего агента реально прогнать «карта сбоев -> LoRA -> сравнение» почти бесплатно до конца года.
- Для разговора с CoreWeave/W&B (найм, партнёрство): честный узкий угол их маркетинга = один независимо не проверенный кейс RL. Независимая репликация на открытом бенчмарке была бы заметной работой.

## Ноги

| Нога | Режим | Объём | Гейт | Оригинал |
|---|---|---|---|---|
| ChatGPT (a2 Pro) | Deep research, Extra High | 53 КБ | ✅ 182 ист. | DR26-12-08-MACSTUDIOM4-05-1518-coreweave-chatgpt |
| claude.ai (Max) | Research, Fable 5.2 Extra | 46 КБ | ✅ 145 ист. | DR26-12-08-MACSTUDIOM4-05-1518-coreweave-claudeai |
| Gemini (a@) | Deep research | 84 КБ | ✅ 202 ист. | DR26-12-08-MACSTUDIOM4-05-1518-coreweave-gemini |
| Grok | Expert + skill deep-research (Heavy за paywall Ultra $200) | 24 КБ | ✅ 141 ист., ⚠️ 13 в тексте | DR26-12-08-MACSTUDIOM4-05-1518-coreweave-grok |
| GLM | GLM-5.3 Max | 54 КБ | ✅ 86 ист. | DR26-12-08-MACSTUDIOM4-05-1518-coreweave-glm |
| Mistral | Vibe Work, deep-research | 171 тыс. знаков мусора | ⛔ missing | ответ выродился в поток обрывков без смысла (замер DOM ~15:43 PST), повтор не делал: кворум уже 5/6 |

Чаты: ChatGPT https://приватный чат · claude.ai https://приватный чат · Gemini https://приватный чат · Grok https://приватный чат · GLM https://приватный чат · Mistral https://chat.mistral.ai/work/ba765d71-e498-4a71-afc2-b765f830cfb8

Оператор: Codex пробован первым (приказ 03.11), headless Codex ответил NO_BROWSER, ноги вёл Claude.

Заказали: Tony Dzi (Anton Dziatkovskii) и Майкрофт, Palo Alto AI Research Lab.


## Check it yourself: prompt, sources, raw reports

- Prompt: [DR26-12-08-MACSTUDIOM4-05-1518-coreweave-forge-fine-tune-i-evals-agentov-sintez-dr26-12-08-macstudiom/prompt.md](DR26-12-08-MACSTUDIOM4-05-1518-coreweave-forge-fine-tune-i-evals-agentov-sintez-dr26-12-08-macstudiom/prompt.md)
- All sources (402 links): [DR26-12-08-MACSTUDIOM4-05-1518-coreweave-forge-fine-tune-i-evals-agentov-sintez-dr26-12-08-macstudiom/sources.md](DR26-12-08-MACSTUDIOM4-05-1518-coreweave-forge-fine-tune-i-evals-agentov-sintez-dr26-12-08-macstudiom/sources.md)

## Raw model reports

5 reports delivered, synthesis used 5 of 5. [DR26-12-08-MACSTUDIOM4-05-1518-coreweave-forge-fine-tune-i-evals-agentov-sintez-dr26-12-08-macstudiom/](DR26-12-08-MACSTUDIOM4-05-1518-coreweave-forge-fine-tune-i-evals-agentov-sintez-dr26-12-08-macstudiom/README.md)
