# DR26-12-08-MACSTUDIOM4-05-1518 — the exact prompt sent to every model

# DR26-12-08-MACSTUDIOM4-05-1518 — CoreWeave Forge: что продаёт для fine-tune и evals агентов, кейсы моделей

# Deep Research: что именно продаёт CoreWeave для дообучения (fine-tune) и оценки (evals) AI-агентов
Контекст: 8 декабря 2026 вебинар CoreWeave Virtual Workshop "Fine-Tune and Evaluate an AI Agent" (11:30-13:00 EST, Travis DePuy).
Вопросы:
1. Какие продукты и цены: Forge (30.09.2026), Serverless SFT, Serverless RL (ART, RULER), Serverless Inference, Agent Lens, W&B Weave/Models, OpenPipe, marimo, Arena. Что входит, что бесплатно до конца 2026.
2. Реальные кейсы клиентов: какие модели и агенты реально дообучены на CoreWeave (имя клиента, базовая модель, метод SFT/RL/APO, метрика до и после, кто измерял). Отделять результаты поставщика от независимых.
3. Зачем клиентам: какая бизнес-боль, какие альтернативы (Together, Fireworks, Modal, Thinking Machines Tinker, OpenAI RFT), чем CoreWeave отличается.
4. Риски и ограничения: цифры вендора, скрытые затраты, замок в экосистему.
Формат: таблица кейсов с URL первоисточника, дата каждого факта, пометка факт/оценка.

## notes

- ~15:27 PST chatgpt#a2 started: https://приватный чат (Deep research, Extra High, статус Researching)
- ~15:28 PST claudeai#590983a(Max) started: https://приватный чат (Research, Fable 5.2 Extra, Starting research)
- ~15:29 PST gemini#a@ sent: https://приватный чат (Deep research, аккаунт почтовый ящик, кнопка Upgrade видна; статус «Starting research...», порог зависания 15 мин = ~15:45)
- ~15:30 PST grok#TonyDzi started: https://приватный чат (Heavy = paywall Ultra $200, взят Expert + Skills deep-research по поправке 26.10)
- ~15:32 PST glm#PaloAlto(Pro) sent: https://приватный чат (GLM-5.3 Max, новая вёрстка без глобуса; API: user:1396 assistant:0 через 10 с, проверить)
- ~15:33 PST mistral#PaloAlto started: https://chat.mistral.ai/work/ba765d71-e498-4a71-afc2-b765f830cfb8 (Vibe Work, чип deep-research, Think)
- ~15:43 PST mistral: missing. Ответ 171 тыс. знаков бессвязного мусора (выборки на 3K/20K/60K/120K без смысла, кириллицы почти нет). Повтор не жёг: кворум 5/6.
- ~15:44 PST collected 5/6: chatgpt ✅182, claudeai ✅145, gemini ✅202, grok ✅141 (⚠️13 в тексте), glm ✅86 (dr_leg_gate --strict --prompt). Забор: Blob в Chrome не долетал, рабочий путь = фрагмент URL -> локальный приёмник 127.0.0.1 -> POST. GLM API /api/v1/chats отдавал assistant:0 при готовом ответе в DOM.
- Синтез: 03-Insights/insight-DR-DR26-12-08-MACSTUDIOM4-05-1518-coreweave-forge-finetune-evals.md; несущие факты сверены curl по 6 первоисточникам (HTTP 200).
