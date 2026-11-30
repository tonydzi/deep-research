---
dr_id: DR26-11-29-HUB-01-1855
title: "Nick Saraev (Maker School $184/мес, Maker Zero и LeftClick): механика воронки, реальная экономика, отзывы и план повторимости 2026"
date: 2026-11-29
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

Machine: хаб (Хаб) · Agent: Antigravity · Operator: Anton · 2026-11-29

# Insight (DR DR26-11-29-HUB-01-1855): Nick Saraev (Maker School & LeftClick): стратегия, математика и план на 90 дней

> Связи: plan-10k-to-100k-eli5-2026-11-29 · teach-2026-11-29-nick-saraev-playbook · mission-get-noticed-hired-by-llm-company

---

## 1. Просто: что это за машина и в чём правда (без розовых очков)

**Было:** в наших заметках Ник Сараев числился как владелец одного 4-часового курса по Claude Code (2,3 млн просмотров) и платного клуба Skool за $184/мес на ~2,8 тыс. человек с выручкой $227-$335 тыс./мес.  
**Стало:** по прямой проверке 29 ноября 2026 года у него работает **двухступенчатая связка на Skool** плюс B2B-агентство **LeftClick AI**:
- Главный YouTube `@nicksaraev` вырос до **658 000 подписчиков** (353 длинных видео + 19 Shorts), а 4-часовой курс по Claude Code дошёл до **3 090 690 просмотров**.
- Бесплатный мост **Maker Zero** (`skool.com/maker-zero/about`) собрал **49 535 участников** и забирает почту при входе за бесплатные курсы и шаблоны.
- Платный клуб **Maker School** (`skool.com/makerschool/about`) стоит **$184/мес** (или **$1 546/год**, то есть скидка 30%), показывает **2 836 участников**, 54 047 постов и рейтинг **4,9/5** по 127 отзывам.
- Умножать `2 836 x $184 = $521 824/мес` нельзя: по датированным постам самого Ника реальный средний чек на участника около **$104-$115** ($280-$300 тыс./мес валом), потому что ранние участники навсегда сидят на старых дешёвых тарифах ($28-$128/мес, правило Skool grandfathering), плюс годовые скидки и акции 50% на годовой тариф.

**Три опоры вывода:**
1. *На чём стоит:* живой JSON страниц Skool (`/makerschool/about`, `/maker-zero/about`, `/makemoneywithmake/about`, `/maker-school-lite-3685/about`), выгрузка `yt-dlp` с `@nicksaraev`, запись канадского реестра `LeftClick AI Inc.` (`#15728894`), условия на `leftclick.ai/terms` (`Nick Saraev Media LLC.`), его 5000-словный Google Doc и 4 прошедшие гейт ветки DR (`codex`, `grok`, `gemini-web`, `claude`).
2. *Чем проверено:* все ссылки проверены живым запросом (HTTP 200), цифры выручки сверены по датам и пойманы на противоречии внутри его же сайта (`$250K` на главной `leftclick.ai` против `$330K` на `leftclick.ai/about`).
3. *Что опровергло бы:* официальная выписка Stripe/Skool за 12 месяцев с реальной долей возвратов по 90-дневной гарантии.

---

## 2. Реестр проверяемости (Origin · Assessment · Self-Reported)

| Факт / заявление | Ось 1 (`origin`) | Ось 2 (`assessment`) | `self_reported` | Уверенность и ссылка |
|---|---|---|---|---|
| Юрлица: `LeftClick AI Inc.` (#15728894, инкорп. 29.01.2024, Калгари AB, дир. Nickolas Juri Saraev; перенос в Альберту 12.08.2026) и `Nick Saraev Media LLC.` (`leftclick.ai/terms`, право Альберты). | `public_primary` / `public_secondary` | `supported` | `false` (реестр) / `true` (Terms) | `[established]` [Federal Corp 15728894](https://federalcorporation.ca/corporation/15728894), [Terms](https://leftclick.ai/terms) |
| Команда и чек LeftClick: Nick Saraev (CEO), Cody McLean (Head of AI Solutions), George Dinu (Head of Delivery); проекты от $5K (обычно $10K-$50K). "$10M+ для клиентов" и логотипы Anthropic/MrBeast не подтверждены. | `public_primary` | команда `supported`, деньги/логотипы `unverified` | `true` | `[emerging]` состав / `[speculative]` суммы [LeftClick About](https://leftclick.ai/about), [Pricing](https://leftclick.ai/pricing) |
| Maker School (29.11.2026): 2 836 чел., 102 онлайн, 2 админа, 54 047 постов, 14 курсов / 757 модулей, $184/мес, $1 546/год, партнёрка 20%, 4,9/5 (127 отзывов), копирайт "$194/мес скоро" и гарантия 90 дней. | `public_primary` | `supported` (гарантия как текст) | `true` (условия гарантии) | `[established]` [Maker School](https://www.skool.com/makerschool/about) |
| Бесплатный мост Maker Zero: **49 535** участников, Free, 11 курсов / 161 модуль; архивная MMWM (375 чел., $368/мес в описании, чекаут закрыт); Maker School Lite (13 чел., до 18 лет). | `public_primary` | `supported` (MMWM `conflict_open`) | `true` | `[established]` [Maker Zero](https://www.skool.com/maker-zero/about), [MMWM](https://www.skool.com/makemoneywithmake/about) |
| YouTube `@nicksaraev`: 658K подписчиков (`yt-dlp`), 4-ч курс Claude Code = 3,09M просм.; свежие ролики 5-15 мин набирают 0,4M-1,8M просм.; пресс-кит на сайте устарел ("400K / 50M"). | `public_primary` | `supported`, пресс-кит `contradicted` | `false` (`yt-dlp`) | `[established]` [YouTube](https://www.youtube.com/@nicksaraev), [4h Course](https://www.youtube.com/watch?v=QoQBzR1NIqI) |
| Валовая выручка Maker School: июль 2025 ($290K-$306K + $35K MMWM = $335K), сентябрь 2026 ($286,5K на 2 493 чел., $280K в интервью, $300K в X), SkoolFiles ($217,7K на 2 094 чел.), конфликт на `leftclick.ai` ($250K vs $330K). | `public_primary` & `public_secondary` | `conflict_open` / касса `unverified` | `true` | `[established]` конфликт / `[speculative]` нетто [5000-word Doc](https://docs.google.com/document/d/1Odo0fNcZ4ORjnJrGmGhso6n0So6hbZziFd1--L1akYg/export?format=txt), [SkoolFiles](https://www.skoolfiles.com/blog/maker-school-nick-saraev-skool) |
| Product Hunt (`@nick_saraev` 403) и Hacker News (после `1SecondPainting` 2020 г.): разборов Maker School нет. | `unknown` | `unknown` | `false` | `[no source found]` |

---

## 3. Контент-движок, воронка, удержание и экономика Skool

- **Сдвиг контента 2025 -> ноябрь 2026:** к длинным "вечным" курсам (Claude Code 4ч 10м = 3,09M; n8n 6ч = 1,46M; AI Agents 2ч 13м = 1,19M; Claude Code Advanced 3ч 18м = 609K; Vibe-Coding Antigravity 6ч 23м = 441K) добавился поток почти ежедневных роликов по 5-15 минут (17-21 видео/мес в ноябре 2026, до 1,84M просмотров на разборе GitHub-репо и 1,74M на списке "33 Ways to Use Claude in 2027"). При этом он использует SEO-датировку будущим годом ("2027" в заголовках с октября 2026) и тратит 5 минут утром на мониторинг X и рассылок (`/the-next-leg/`).
- **Воронка под каждым видео:** первые 2 строки описания ведут одновременно в платный `Maker School` и бесплатный `Maker Zero` (в свежих роликах через UTM/редирект `go.nicksaraev.com/...`), плюс доп. потоки: SaaS `clairvo.io`, спонсоры вроде Higgsfield (`Pyl5yyT7h-g`), реферальные коды Apify (`30NICKSARAEV`) и n8n (`11` шаблонов на `n8n.io/creators/nicksaraev/`). Активный GitHub живёт на `github.com/nickjwells` (`skills-workspace` 33 звезды, обновлён 22.11.2026), тогда как `github.com/nicksaraev` заброшен в 2020 году.
- **Комиссии и арифметика удержания:** Skool Pro ($99/мес) берёт **2,9% + $0,30** до $899 и **3,9% + $0,30** от $900 (`$1 546` за год отдаёт $60,59 комиссии и оставляет $1 485,41 или $123,78/мес до налогов). Включённый по умолчанию **Growth Boost** берёт **30%** с приведённых самим Skool платников.
- **5 механик удержания (из его Google Doc):**
  1. Ответы на все новые посты 1 раз в 24 часа голосом (160 слов/мин против 40 слов/мин печати) + 4-8 Loom-видео по 2 мин в день -> **0,021 мин на участника в день** (~1 час/день на 2,7 тыс. человек).
  2. Поэтапное открытие уроков (`Day 1, Day 2, Month 2`), вынуждающее оставаться на 2-й и 3-й месяц.
  3. Закрепление 1-2 историй успеха в `#wins` каждые 48 часов.
  4. Регулярное повышение цены ($28 -> $60-$80 -> $128 -> $184 -> анонс $194) с сохранением старой цены тем, кто не отменяет.
  5. Заявленные "$21K скидок на инструменты" и 15-минутный созвон 1:1 на 6-м месяце как психологический якорь.

---

## 4. Независимые отзывы клиентов (3 похвалы и 3 жалобы)

*На Skool (4,9/127) и Trustpilot (4,9/70, 100% пятёрок без верификации чеков) видна ошибка выжившего (пишут те, кто остался и доволен). Независимые критики и Reddit показывают обратную сторону:*

- **Плюсы:** (1) владелец реально присутствует каждый день и записывает персональные Loom-ответы (`Skool`, `Trustpilot`, ветка `r/automation/comments/1m77orb`); (2) чёткий дневной план действий и 50+ готовых шаблонов; (3) живой чат из 2 836 практиков (54K постов) и внутренняя доска вакансий/субподрядов.
- **Жалобы:** (1) сильное пересечение базовых техник с бесплатным YouTube + поэтапное закрытие модулей (`Reddit r/FakeGuru`, `r/automation`); (2) высокий скрытый чек на софт (к $184/мес или $552 за 3 месяца добавляются $150-$400/мес на n8n/Make/Instantly/API) при необходимости жёстких холодных продаж (`OfferRanker`, `ScamRisk`); (3) правила 90-дневного возврата не выложены до оплаты (`AI Funnel Insider`), а 2 админа на 2 836 человек (1:1 418) не дают персонального сопровождения.

---

## 5. План повторимости 30/60/90 дней для Palo Alto AI Research Lab (M1 + M2 + M3)

**Главный фильтр:** режем всё, что вредит входу в топ-60 ИИ-лабораторий (`M1`) и инженерной репутации (`M2`). Поэтому никаких гарантий "первый клиент на агентстве за 90 дней", фриланс-скриптов под Upwork и нарисованных логотипов. Забираем чистую инженерную копию его механик для **Системного инженера с PhD и автономным флотом из 9 машин**:

1. **Дни 1-30 (M1 + M2: открытое доказательство компетенции, цена $0):**
   - 1 большой инженерный разбор (60-120 мин) архитектуры нашего 9-машинного флота (блокировки записи `workspace_write_lease`, падения квот, кросс-вендорный ревью Claude/Codex/Grok) + 8 коротких роликов (5-15 мин) на YouTube/Shorts/Reels/TikTok US + статья на Substack `@tonydzimycroft`.
   - 1 чистый GitHub-репозиторий с воспроизводимыми тестами + 1 бесплатная комната ресурсов (аналог Maker Zero) для сбора email.
   - **Приглашение Ника Сараева (M2 митап / обмен аудиторией):** не писать холодным в лоб до выхода 2 сильных открытых репо и роликов по Claude Code. После выхода 2-го инженерного ролика отправить короткое 3-строчное письмо на `nick@leftclick.ai` и в X `@nicksaraev` с двумя конкретными вариантами: (а) **10-15 минутный гостевой слот на нашем инженерном онлайн-митапе** о том, как устроена его контент-машина на 658K подписчиков и пакетная модель 0,021 мин/чел/день, либо (б) **10-минутное техническое демо нашего 9-машинного оркестратора Claude Code** на его `Stacked Podcast` / звонке Maker School.
2. **Дни 31-60 (M3: первые $10K/мес на честном инженерном продукте):**
   - Открыть одну платную комнату (ранний поток, лимит 50 мест): **$99-$149/мес** или **$990-$1 290/год** (скидка ~28-30%, цена фиксируется навсегда).
   - Содержание: еженедельный 60-минутный разбор реальных агентных систем участников, пакетные ответы 45 мин/день голосом + 2-мин Loom, закрытые скиллы и конфиги флота, ветка `#wins` (релизы, PR, офферы).
   - Математика M3: **50 чел. x $149 = $7 450/мес** + **4 места 4-недельной инженерной когорты по $750 = $3 000/мес** -> **~$10 450/мес**. Порог успеха: отток во 2-й месяц ниже 15%.
3. **Дни 61-90 (Масштабирование к $100K/мес):**
   - Повысить вход для новых участников до **$184-$199/мес** (старым оставить $99-$149), переводить новых на годовой план.
   - Добавить 1-2 выборочных B2B-аудита агентных систем ($5K-$15K фикс) без ухода в операционную текучку агентства.
   - Дорога к **$100K/мес** (горизонт 6-12 мес): **~670-870 платных участников** (при среднем чеке $115-$149/мес с учётом годовых и старых ставок), поддерживаемых 1 флагманским многочасовым курсом в квартал и регулярными короткими техническими разборами.

---

## 6. Ключевые источники

- Skool: [Maker School](https://www.skool.com/makerschool/about) · [Maker Zero](https://www.skool.com/maker-zero/about) · [Make Money With Make](https://www.skool.com/makemoneywithmake/about) · [Skool Payments FAQ](https://help.skool.com/article/86-subscriptions-faq) · [Skool Pricing](https://www.skool.com/pricing)
- Реестр и компания: [Federal Corp #15728894](https://federalcorporation.ca/corporation/15728894) · [LeftClick About](https://leftclick.ai/about) · [Pricing](https://leftclick.ai/pricing) · [Terms](https://leftclick.ai/terms) · [Privacy](https://leftclick.ai/privacy)
- Первичные материалы Ника: [Biography](https://nicksaraev.com/biography/) · [The Next Leg](https://nicksaraev.com/the-next-leg/) · [5000-Word Skool Doc](https://docs.google.com/document/d/1Odo0fNcZ4ORjnJrGmGhso6n0So6hbZziFd1--L1akYg/export?format=txt) · [LinkedIn Post](https://www.linkedin.com/posts/nick-saraev_i-won-the-latest-skool-games-with-a-290k-activity-7356331758415482880-FZ5v) · [GitHub @nickjwells](https://github.com/nickjwells) · [n8n Creator](https://n8n.io/creators/nicksaraev/) · [Gumroad](https://leftclicker.gumroad.com/)
- YouTube и интервью: [@nicksaraev](https://www.youtube.com/@nicksaraev) · [4h Claude Code](https://www.youtube.com/watch?v=QoQBzR1NIqI) · [n8n 6h](https://www.youtube.com/watch?v=2GZ2SNXWK-c) · [Skool News $280K](https://www.youtube.com/watch?v=iiphpecbCIY) · [Q2 2025 Hormozi](https://www.youtube.com/watch?v=yW1Y-Imp2H8)
- Независимые обзоры: [SkoolMakers](https://skoolmakers.com/communities/maker-school/) · [AcademyGems](https://academygems.com/reviews/maker-school) · [SkoolFiles](https://www.skoolfiles.com/blog/maker-school-nick-saraev-skool) · [AI Insider Edge](https://aiinsideredge.com/maker-school-nick-saraev-review/) · [AI Funnel Insider](https://aifunnelinsider.com/maker-school-review/) · [ProofOfIncomeAI](https://www.proofofincomeai.com/case-maker-school) · [OfferRanker](https://offerranker.com/blog/maker-school-review/) · [SkoolInsiders](https://skoolinsiders.com/skool-games/) · [Trustpilot](https://www.trustpilot.com/review/nicksaraev.com)
