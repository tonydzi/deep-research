---
dr_id: DR26-12-17-ZB-02-2331
title: "ИИ-сомелье за $100/мес: как продавать ресторанам США в одиночку (синтез 4 ног ДР)"
date: 
lang: ru
source: Palo Alto AI Research Lab — deep research programme
---

Machine: ноутбук · Agent: Claude Opus 5.5 · Operator: Anton · 2026-12-17

# ИИ-сомелье за $100/мес: как продавать ресторанам США в одиночку (синтез 4 ног ДР)

**Легенда ног:** G = Grok, C = claude.ai, Ge = Gemini, M = Mistral. **Консенсус** = согласны 3-4 ноги. **Одна нога** = утверждение только в одном отчёте. **Противоречие** = показаны оба значения. **оценка** = расчёт или мнение автора отчёта, не факт.

**Главный вывод (консенсус 4/4):** автоматизировать можно и нужно холодные письма (CAN-SPAM разрешает B2B без согласия), генерацию персональной демо-страницы на реальной винной карте ресторана, входящую ИИ-линию и самостоятельный онбординг со Stripe. Исходящие холодные ИИ-звонки и холодные SMS на мобильные номера без письменного согласия: прямой путь к искам $500-1,500 за каждый звонок. Первых 10 клиентов фаундер добывает руками (визиты и живые звонки), дальше конвейер писем.

## 1. Экономика: churn, LTV, допустимый CAC

| Показатель | Значение | Ноги | Источник |
|---|---|---|---|
| Средний месячный отток B2B SaaS (Recurly 2025) | 3.5%/мес (2.6% добровольный + 0.8% неоплата) | [C,Ge] | https://www.vitally.io/post/saas-churn-benchmarks |
| Restaurant POS churn | 3.9%/мес (~38%/год), 34% отмен из-за закрытия | [G,M] | https://retentioncheck.com/churn-benchmarks/restaurant-pos |
| Foodservice tech churn | 2.5-4%/мес, 40-50% оттока = закрытие ресторана | [M] | https://retentioncheck.com/churn-benchmarks/foodservice-tech |
| Food & Beverage SaaS churn | 8.9%/мес (67%/год) | [Ge] | https://retentioncheck.com/churn-benchmarks |
| Baremetrics, ARPU $50-100 | 8.4%/мес клиентов, LTV когорты $885 | [C] | https://baremetrics.com/blog/saas-financial-benchmarks-by-baremetrics |
| SMB SaaS logo churn медиана | 4.7%/мес, 70% оттока в первые 90 дней | [M] | https://www.smbs.com/statistics/saas-churn-rate , https://optif.ai/learn/questions/b2b-saas-churn-rate-benchmark/ |
| Toast SaaS NRR | 109% за 2025 | [C,Ge,M] | https://s28.q4cdn.com/141746709/files/doc_financials/2025/q4/Q4-25-Prepared-Remarks.pdf |
| CAC payback медиана B2B SaaS | 16 мес, топ-квартиль ≤6 мес | [G,M] | https://www.getaleph.com/answers/cac-payback-period-saas-2026 |
| LTV:CAC медиана | 3.2:1 | [G,M] | https://optif.ai/learn/questions/b2b-saas-ltv-benchmark/ |
| Закрытие независимых ресторанов | 26.16% в 1-й год, 61.36% за 3 года (Parsa 2005) | [C] | https://daniels.du.edu/assets/research-hg-parsa-part-1-2015.pdf |
| То же, микроданные BLS | ~17% в 1-й год, медиана жизни 4.5 года | [C] | https://arxiv.org/pdf/1410.8603 |

**Противоречие по оттоку:** ресторанный SaaS 2.5-4%/мес [G,M] против 8.4-8.9%/мес для дешёвого чека $50-100 и F&B [C,Ge]. Разница объясняется выборкой: первое POS с железом (lock-in), второе дешёвые подписки без привязки. Для нашего чека $100 без POS-интеграции ближе вторая цифра (оценка). **Противоречие по Parsa:** M считает «60% за 3 года» неподтверждённым, C даёт первоисточник и оговорку, что смена владельца засчитана как провал.

**Допустимый CAC (оценка, все ноги):** G $200-500, C ≤$400 (коридор $300-500), Ge $150-350, M теоретически $700-1,000, но рабочий ориентир ≤$300-500. **Консенсус 4/4: рабочий CAC $300-500, payback ≤6 мес.** Денежный CAC соло (без времени фаундера) $30-100 [C, оценка]: узкое место не деньги, а часы фаундера.

### Юнит-экономика при $100/мес (оценка, расчёт синтеза, маржа 85%)

| Месячный churn | Ноги-основа | Жизнь, мес | LTV выручка | LTV валовая | Макс. CAC при 3:1 | Payback при CAC $400 |
|---|---|---|---|---|---|---|
| 2.5% | [M] | 40 | $4,000 | $3,400 | ~$1,130 | 4.7 мес |
| 3.5% | [C,Ge] | 28.6 | $2,860 | $2,430 | ~$810 | 4.7 мес |
| 5% | [Ge, оценка] | 20 | $2,000 | $1,700 | ~$570 | 4.7 мес |
| 8.4% | [C] | 11.9 | $1,190 | $1,010 | ~$340 | 4.7 мес |
| 8.9% | [Ge] | 11.2 | $1,120 | $955 | ~$320 | 4.7 мес |

Payback не зависит от оттока: $400 / $85 валовой в месяц = 4.7 мес; при CAC $300 = 3.5 мес, при $500 = 5.9 мес. Если ресторан уходит раньше 5 мес, CAC не окупается вовсе. Отсюда консенсус [C,Ge,M]: **годовая предоплата со скидкой ($990-1,000/год)** с первого дня. Owner.com поднимал порог квалификации по eGMV ($1,500 -> $2,000 -> $2,500) и увёл ~80% новых сделок в когорту с низким оттоком [G,C]: https://getlatka.com/blog/how-owner-com-grew-to-20m-arr-the-revenue-journey . Для нас аналог: винная карта ≥60-100 позиций [C, оценка].

## 2. Каналы: рейтинг по силе доказательств

| # | Канал | Цифры | Ноги | Источник | Вердикт |
|---|---|---|---|---|---|
| 1 | Холодные письма | reply 3.43% (Instantly, данные 2025), топ-10% от 10.7% | [G,C,Ge,M] | https://instantly.ai/cold-email-benchmark-report-2026 | Канал №1, законен |
| | | reply 0.45% на каждое письмо (Belkins, 7.5 млн писем) | [G,C,Ge] | https://belkins.io/blog/cold-email-response-rates | строгая методика |
| | | медиана 0.74%, топ-10% 2.63% (Smartlead) | [G,C] | https://www.smartlead.ai/blog/cold-email-stats | |
| | | 4.5%; без трекинга открытий 7.4% против 4.4% (Hunter) | [C] | https://www.pitchradius.com/blog/cold-email-reply-rate | отключить трекинг |
| | | 58% ответов на первое письмо | [C] | https://instantly.ai/cold-email-benchmark-report-2026 | |
| | | встречи 0.69-2.34% от отправленных | [M] | https://thedigitalbloom.com/learn/cold-outbound-reply-rate-benchmarks/ | |
| 2 | Живые звонки фаундера | 1 встреча на ~370 наборов, connect 9.9% (Belkins) | [C,M] | https://belkins.io/blog/cold-calling-benchmarks | только руками |
| | | connect 5.4%, топ-квартиль 13.3% (Gong) | [C,M] | https://prospeo.io/s/b2b-cold-calling-conversion-rate | |
| | | Owner.com: 100 звонков = ~3 разговора с владельцем | [C] | https://getlatka.com/blog/how-owner-com-grew-to-20m-arr-the-revenue-journey | |
| 3 | Визиты (door-to-door) | независимых цифр нет [Ge,G]; оценка C: 15-20 визитов в день -> 1-3 триала | [C, оценка] | - | для первых 10-20 клиентов |
| 4 | LinkedIn | acceptance 20.75%, reply 22.22% (HeyReach, 96k кампаний) | [Ge] | https://www.heyreach.io/blog/linkedin-outreach-benchmark-report-2026 | вспомогательный, группы и отели |
| | | acceptance 28.5%, reply ~10% (Expandi) | [G] | https://expandi.io/?p=25445 | |
| 5 | POS-маркетплейсы | Toast: ресторан платит $25/мес за Partner Connect | [C,M] | https://www.mindshare.consulting/blog/best-toast-pos-integrations-guide/ | 6-12 мес, не на старт |
| | | Toast: 30% rev-share с партнёра (договор 2019, не подтверждено) | [G,M] | https://reformingretail.com/index.php/2019/07/16/as-we-predicted-toast-has-greatly-increased-their-pos-integration-fees/ | |
| | | Clover: разработчику 70%, Clover 30% | [C,M] | https://docs.clover.com/dev/docs/monetizing-your-apps | самый быстрый |
| | | Square: листинг без платы за API | [G,C,M] | https://squareup.com/au/en/partnerships/app-partner | винные рестораны редко на Square [C, оценка] |
| | | доля Toast 41.8% локаций с детектируемым POS | [M] | https://restauranttools.ai/blog/restaurant-technology-statistics-2026 | |
| 6 | Дистрибьюторы и импортёры | цифр комиссий нет [Ge,M]; Fla. Stat. §561.42 tied-house запрещает дистрибьютору «помогать» ресторану вещами ценности | [C] | https://m.flsenate.gov/statutes/561.42 | только интро, ресторан платит сам |
| 7 | Ассоциации, выставки | FRLA Allied ~$300/год + $25 | [M] | https://www.frla.org/membership/dues | дешёвая легитимность |
| | | Florida Restaurant Show, Орландо 25-27.10.2026; $39.95/кв.фут, 10x10 ≈ $4,300 место, полная выставка $15-40k | [G,C,M] | https://www.floridarestaurantshow.com/booth-rates-and-sponsorships | только посетителем |
| 8 | Исходящий ИИ-голос | конверсия: надёжных публичных данных нет | [G,C,Ge,M] | - | юридически закрыт для холодных |
| | | AI-SDR: reply 4.1% против 5.2% у людей, встречи 0.7% против 1.1% | [M] | https://algoacquisition.ai/blog/ai-sdr-software-vs-outbound-agency.html | |
| | | «в 4.2 раза лучше писем»: вендорский маркетинг | [Ge] | https://www.zellpin.com/blog/ai-voice-calling-beats-cold-email-b2b-2026 | не опираться |
| 9 | Холодные SMS | 10-15% ответов (анекдотично) | [M] | https://prospeo.io/s/sms-outreach | во Флориде не использовать |

**Противоречие по дистрибьюторам:** Ge и M предлагают оффер 20-30% recurring rev-share дистрибьюторам; C показывает §561.42, по которому оплата подписки ресторану дистрибьютором почти наверняка запрещена (оценка, требует юриста). Безопасная версия: рекомендация представителя без денег, ресторан платит сам, рекомендации бренд-нейтральны.

**Цена ИИ-голоса (консенсус 4/4):** Bland $0.14/мин (Start) или $0.12/мин + $299/мес (Build) [G,C,Ge,M] https://www.bland.ai/blog/voice-ai-platform-pricing-comparison-2026 ; Vapi $0.05/мин хостинг, all-in ~$0.08-0.14/мин [G,C,Ge,M] https://synthflow.ai/blog/vapi-ai-pricing ; Retell $0.07-0.31/мин [G,C,Ge,M] https://toolcrew.app/ai-voice-agent-cost-per-minute ; Synthflow без публичной цены, enterprise от $30,000/год [C,Ge,M] https://autocalls.ai/ai-voice-agent-pricing ; ElevenLabs $0.08/мин [C,Ge] https://www.11x.ai/guides/ai-voice-agent-pricing .

## 3. Закон: что можно автоматизировать

| Норма | Суть | Штраф | Ноги | Источник |
|---|---|---|---|---|
| FCC 24-17 (принят 02.02.2024, опубл. 08.02.2024) | ИИ-голос = «artificial or prerecorded voice» по TCPA; нужно предварительное согласие, для телемаркетинга письменное (PEWC); «эквивалент живого агента» исключений не даёт | $500 за звонок, до $1,500 при умысле | [G,C,Ge,M] | https://www.fcc.gov/document/fcc-confirms-tcpa-applies-ai-technologies-generate-human-voices , https://docs.fcc.gov/public/attachments/FCC-24-17A1.pdf |
| TCPA и B2B | единого B2B-исключения нет: мобильные номера защищены, даже если рабочие | то же | [G,C,Ge,M] | https://www.wiley.law/alert-FCC-Extends-Regulatory-Reach-Over-AI-Announces-TCPA-Restrictions-Cover-AI-Generated-Voices-in-Outbound-Calls |
| FTC TSR и National DNC | большинство B2B-звонков освобождены; бизнес-стационарные номера DNC не защищает; мобильные в реестре презюмируются жилыми | до $53,088 за нарушение [Ge] | [G,C,Ge,M] | https://www.ftc.gov/business-guidance/resources/complying-telemarketing-sales-rule |
| SMS = «call» по TCPA | Campbell-Ewald v. Gomez, 2016; DNC действует и для текстов | $500-1,500 за SMS | [C], подтверждают [G,M] | https://caselaw.findlaw.com/court/us-supreme-court/14-857.html |
| CAN-SPAM | согласие не нужно, B2B тоже покрыт: честные заголовки и тема, пометка рекламы, физический адрес, opt-out за 10 рабочих дней | до $53,088 за письмо | [G,C,Ge,M]; сумма [C,Ge,M] | https://www.govinfo.gov/content/pkg/FR-2025-01-17/html/2025-01361.htm , https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business |
| FTSA, Fla. Stat. §501.059 (после HB 761, 25.05.2023) | PEWC для звонков и SMS с автоматическим выбором И набором или с записанным голосом; досудебный «STOP» и 15 дней на исправление | $500, до $1,500 при умысле + гонорары адвокатов | [G,C]; Ge: суммы не нашёл | https://www.flsenate.gov/Laws/Statutes/2025/501.059 |
| Иски по FTSA | 500+ исков до поправок 2023 | - | [C] | https://www.legal500.com/intelligence/united-states/litigation-mediation-arbitration/florida-legislature-takes-steps-to-amend-florida-telephone-solicitation-act |
| Florida Telemarketing Act §501.616 | звонки 8:00-20:00 по времени получателя, не больше 3 за 24 часа | - | [G,C] | https://www.flsenate.gov/Laws/Statutes/2025/501.616 |
| Почтовые провайдеры | Gmail/Yahoo (с 02.2024) и Microsoft (с 05.05.2025) для 5,000+ писем/день: SPF, DKIM, DMARC, one-click unsubscribe, спам <0.3% | отказ 550 5.7.515 | [C] | https://dmarcreport.com/blog/microsoft-outlook-dmarc-requirements-may-2025/ |

**Противоречия в законе:**
1. **FTSA и B2B:** C: «consumer» определён как покупатель потребительских товаров, поэтому чистый B2B, возможно, вне FTSA, но судебной ясности нет (оценка). M: B2B-исключения в FTSA нет (Bradley, https://www.bradley.com/insights/publications/2024/11/navigating-claims-under-the-florida-telephone-solicitation-act-and-florida-telemarketing-act ). Вывод синтеза: считать, что исключения нет.
2. **One-to-one consent:** Ge пишет, что с 27.01.2025 нужно согласие на одного продавца. C и M: правило отменено 11-м округом 24.01.2025 (Insurance Marketing Coalition v. FCC), FCC формально убрал его в 09.2025 (https://www.kelleydrye.com/viewpoints/blogs/ad-law-access/eleventh-circuit-vacates-tcpa-11-consent-rule ). Верна версия C и M (2 ноги с юридическим первоисточником).
3. **Часы звонков:** федерально 8:00-21:00 [Ge,M], Флорида 8:00-20:00 [G,C]. Обе верны, действует более строгая флоридская.
4. **Номер статьи FTSA:** M ссылается на «ст. 768.734», остальные на §501.059 (основная норма). Брать §501.059.
5. **Отзыв согласия:** действует с 11.04.2025, за 10 рабочих дней [C,M]; новый порядок FCC 26-67 с 25.11.2026 [M] https://www.federalregister.gov/documents/2026/10/26/2026-21821/enhancing-the-ability-of-consumers-to-control-the-robocalls .

**Итог по закону (консенсус):**
- **Можно автоматизировать:** холодные письма на рабочие адреса с адресом и отпиской; LLM-персонализацию по реальной карте; демо-страницы (только данные, не чужой дизайн, noindex [C]); входящую ИИ-линию; ИИ-перезвон тем, кто поставил галочку PEWC на форме (хранить дату, источник, точный текст); SMS только триальщикам с согласием и STOP.
- **Можно, но руками:** живой звонок фаундера на стационарный номер ресторана 8:00-20:00, не чаще 3 раз в сутки.
- **Даёт штрафы:** исходящий ИИ-голос на мобильные без PEWC ($500-1,500 по TCPA плюс столько же по FTSA за звонок, классовые иски); холодные SMS во Флориде; письмо без адреса или отписки (до $53,088 за письмо); оплата подписки ресторану дистрибьютором (§561.42); боты в LinkedIn (бан); хранение данных Google Places в CRM (ToS, кроме place_id) [C].

## 4. Стек соло-фаундера и цена в месяц

| Блок | Инструмент | Цена | Ноги | Источник |
|---|---|---|---|---|
| Лиды | Google Places API (New): Text Search Pro $32/1k (5,000 бесплатно), Enterprise с телефоном и сайтом $35/1k (1,000 бесплатно) | $0-150 | [G,C,M] | https://developers.google.com/maps/documentation/places/web-service/usage-and-billing |
| ICP-список | Wine Spectator Restaurant Awards: 4,012 лауреатов в 2026, Miami Metro 101 | $0 | [C] | https://thepolishedpalate.substack.com/p/marvin-shanken-wine-spectator-awards |
| Yelp Fusion | от $229/мес, ToS запрещает лид-базы | не брать | [C,M] | https://business.yelp.com/data/products/fusion/?amp= |
| Обогащение | Apollo от $49/мес; Clay Launch $185/мес | $50-235 | [G,M]; Clay [G,M] | https://www.clay.com/pricing |
| Секвенсер + прогрев | Smartlead Base $39/мес; Instantly Growth $47/мес | $39-100 | [G,M] | https://topalternatives.to/blog/cold-email-software-pricing |
| Ящики и домены | 3-5 доменов, 10-20 ящиков Workspace | $70-150 | [C,M, оценка] | - |
| Прогрев | 14-28 дней, потом 15-50 холодных писем/день на ящик | - | [G,C,M] | https://www.smartlead.ai/blog/email-warm-up-guide |
| ИИ-голос (вход, PEWC) | Vapi или Retell, 200-500 мин | $20-90 | [G,C,Ge,M] | https://synthflow.ai/blog/vapi-ai-pricing |
| Twilio | номер $1.15/мес + $0.014/мин | $5-10 | [Ge] | https://synthflow.ai/blog/vapi-ai-pricing |
| LLM | парсинг карт, письма, сомелье | $50-200 | [C, оценка] | - |
| CRM, хостинг, оплата | Attio/Close/свой; Vercel+Postgres; Stripe Billing + Smart Retries | $20-150 + % Stripe | [C,Ge,M, оценка] | - |

**Итого в месяц:** G $200-500, Ge $180-500, M $425-635, C $300-900 (все оценка). **Консенсус: ~$300-600/мес**, окупается 3-6 платящими ресторанами.

Конвейер (консенсус C, Ge, M): сайт ресторана -> PDF/HTML винной карты -> LLM-парсинг в JSON -> страница /demo/{slug} «ваше блюдо + вино из вашей карты» с QR -> письмо 50-125 слов с одним наблюдением о карте и ссылкой -> 3-4 follow-up за 14 дней -> «да» -> онбординг за 10 минут (PDF или фото карты, проверка спорных позиций, PDF тейбл-тентов) -> Stripe с годовым планом.

## 5. Кейсы

- **Owner.com** (основатель Adam Guild лично обзванивал рестораны в 2018-2020) [G,C,M]: $3M ARR (2021-2022) -> $20M (03.2024) -> ~$100M (2026). **Противоречие:** $81M ARR «конец 2024» [G] против «конец 2025» [C,M]; оценка компании $1B+ [G] против $2.3B [M]. Продажи 64 -> 93 человека [C]. Ранний отток ~30% в первые 90 дней [G]; закрытие сделки 55% -> 66% [C]. Урок консенсуса: звонки владельцам работают, но масштабируются людьми; соло нужна версия «ИИ готовит контекст, говорит человек». https://research.contrary.com/company/owner , https://newsletter.outbound.kitchen/p/ownercom-founder-led-to-30m-outbound
- **Toast** [C,Ge,M]: 164,000 локаций на конец 2025 [C], 189,000 на 30.09.2026 [Ge]; S&M $571 млн в 2025 ≈ $19,000 на чистую новую локацию [M] https://hyperresearch.ai/samples/restaurant-pos-competitor-analysis : полевая модель соло недоступна.
- **7shifts** [Ge]: оценка выручки $72.9 млн, привлечено $131.2 млн, 317 сотрудников https://getlatka.com/companies/7shifts .
- **Castanet** (соло, LinkedIn-инструмент) [M]: $60k MRR при расходах $3k/мес, 76% MRR от аффилиатов и реселлеров https://partnerkin.com/en/blog/case_study/bootstrapping-a-saas .
- **Входящий ИИ-голос в ресторанах** [M]: Rodizio Grill 1,481 бронь за 30 дней из 15,508 звонков https://www.positionone.ai/insights/case-studies/ai-phone-agent-reservations ; Hostie +141% covers [G, один кейс].
- **Провалы** [M]: AI-SDR (11x, Artisan) годовой churn клиентов 50-70%, Artisan 1.8% ответов за 6 мес https://algoacquisition.ai/blog/ai-sdr-software-vs-outbound-agency.html ; 42% операторов без прибыли в 2025 https://addmi.com/guides/restaurant-pos-system-guide .
- **Конкуренты:** Uncorkd ~3,000 клиентов, белые перчатки [C] https://www.winevizer.com/en/comparison/uncorkd-comparison ; Winevizer €24.99/мес, COENA от €75/мес [C] https://coena.fr/en/digital-wine-list-software-compared-2026 ; Sommly, My Wine Guide [M] https://www.sommly.ai/ ; DirectOrders с ИИ-голосом $349/мес [M]. Наши $100 = верх ценового диапазона QR-сомелье [C, оценка]. **Соло-кейсов «ИИ для ресторанов, 100+ клиентов, полностью автоматически» не найдено ни одной ногой [G,C,Ge,M].**

## Топ-5 шагов на 90 дней (из консенсуса)

1. **Дни 1-14: генератор демо + биллинг + compliance** [G,C,Ge,M]. Парсер винной карты -> /demo/{slug} + QR, Stripe $100/мес и $990/год, CAN-SPAM футер, PEWC-чекбокс на форме перезвона. **Цель:** демо по 100 ресторанам генерируются автоматически за <2 мин каждое, <5% ошибок парсинга, 0 ручных операций при оплате.
2. **Дни 1-21: домены и список** [G,C,M]. 3-5 доменов, 10-20 ящиков, SPF/DKIM/DMARC, прогрев с первого дня. Список: лауреаты Wine Spectator Флориды + Google Places по кластерам (Майами, Naples, Тампа, Орландо, Палм-Бич), карта ≥60 позиций. **Цель:** 1,500-2,000 лидов с проверенным email, bounce <2%.
3. **Дни 15-45: первые 10 клиентов руками** [C,Ge]. 20 визитов в неделю 14:30-16:30 с iPad и их демо, живые звонки на стационарные номера. **Цель:** 5-10 платящих, 3 главных возражения, 1 кейс с цифрой «+X% продаж вина».
4. **Дни 30-90: конвейер писем** [G,C,Ge,M]. 300-400 писем/день, 4 письма за 2 недели, трекинг открытий выключен, ответы в Telegram, «да» -> ссылка на онбординг. **Цель:** reply ≥3%, демо -> триал ≥60%, триал -> оплата ≥50%, 25-30 платящих к дню 90, CAC ≤$400.
5. **Дни 45-90: долгие каналы и удержание** [G,C,M]. Заявки Clover и Square сразу, Toast с перечнем общих клиентов; FRLA Allied; 3-5 встреч с представителями малых дистрибьюторов (только интро); входящая ИИ-линия «позвоните сомелье»; одна консультация юриста по TCPA/FTSA до любых автоматических звонков. **Цель:** отток первых когорт <5%/мес, ≥20% клиентов на годовом плане; при оттоке >8% чинить продукт, а не лить трафик.

Расхождение по цели 90 дней: G 20-40 платящих, C ~30, M 25+, Ge 40-55 (оптимистично). Консенсус: **25-30 платящих к дню 90, 100 к 6-9 месяцу** (оценка).

## Что опровергло бы вывод

- Реальный месячный отток первых когорт >8% даже при годовом плане: модель $100/мес не сходится, нужна цена выше или POS-интеграция.
- Reply на персональное демо <1% после 2,000 писем: письма не канал, переходить на визиты и партнёров.
- Юрист подтверждает, что FTSA не применяется к чистому B2B и стационарным бизнес-линиям: открывается ИИ-обзвон стационарных номеров.
- Независимые данные о конверсии исходящего ИИ-голоса выше живых звонков при законной схеме согласия.
- Актуальный договор Toast с rev-share заметно ниже 30% и быстрым листингом: маркетплейс становится каналом первых 90 дней.
- Число винных ресторанов Флориды с картой ≥60 позиций окажется <1,000: к сотне придётся выходить в Джорджию, Техас, Каролины раньше.
