# DR26-12-08-MACSTUDIOM4-04-1417 — raw report from grok

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# grok (Expert + deep-research skill, 109 sources) DR26-12-08-MACSTUDIOM4-04-1417
URL: https://приватный чат · saved 2026-12-08 PST by S92852 (MacStudioM4). Verbatim answer text from the page (link markup is stripped by page text; the opened-link list from the DOM is at the end).

Russian executive summary (кратко):
В 2026 году рынок хостинга/рантайма AI-агентов быстро растёт (E2B, Daytona, Modal, Browserbase и др. привлекают десятки–сотни миллионов), но «персональный агент-хостинг» (типа Maritime $1/мес) — узкая ниша внутри более широкого agentic AI (оценки TAM/SAM от ~$8–30 млрд в 2026 до $35–67 млрд+ к 2027–2030 у разных аналитиков; определения сильно расходятся). Дальше — память/портативность, identity/permissions, agentic payments (Visa/Mastercard/Stripe/Google протоколы), always-on desktop/mobile, multi-agent. Браузерные агенты не запрещены полностью: работают через сессии пользователя, residential proxies, emerging signed-agent standards (Cloudflare Web Bot Auth); Amazon судится с Perplexity Comet. Банки (Chase, Wells и др.) блокируют/перекладывают риск на клиента при передаче credentials; open banking APIs и HITL безопаснее. На X скриптинг сайта запрещён, API — с ограничениями и лейблами.

Overall confidence: Medium-High on competitive landscape and rules; Medium on market size (definition variance); Low-Medium on precise 12–36-month winners and rare incidents.

Q1. Competitors of Maritime: agent sandboxes and agent hosting

Verdict: Maritime (YC F26, Maria Gorskikh) targets managed persistent per-customer agent computers (sleep/wake, $1/mo 2 GB boxes, Linux/Windows/Android desktops) as “the other 90% beyond a sandbox.” Competitors are mostly short-lived or CPU/memory-billed sandboxes (E2B/Daytona ~$0.166/hr for 2vCPU/4GB), browser infra, or general VMs; few match the low idle price + full lifecycle + multi-OS desktop. Traction is real at E2B/Daytona/Modal (hundreds of millions in ARR claims or run-rate).

Evidence (selected, with sources opened):
Maritime: “Hosting starts at $1 per agent per month… persistent virtual machines… sleep and wake… Windows, Linux and Android… $1 a month per agent. Because most agents are asleep…” (maritime.sh, ycombinator.com/companies/maritime, fondo.com/blog/maritime-gives-ai-agents-persistent-computers-starting-at-1-monthly; launched ~Oct 2026, 3 free agents).
Pricing comparisons (2 vCPU / 4 GiB, wall-clock while running): E2B and Daytona both ~$0.166/hr ($0.0504/vCPU-hr + $0.0162/GiB-hr); Modal higher (~$0.24); others (Runtime, Northflank, InstaBox, boat) lower for intermittent use. Sources: multiple 2026 comparisons citing vendor pages (workpaper.co/sandbox-pricing, nodus-compute.ai/blog/e2b-vs-daytona, tryquivvo.com/compare/sandbox-pricing, withruntime.com/calculators/sandbox-cost-calculator; rates checked late 2026). Fly Machines lower for always-on small shapes (~$10–15/mo continuous for modest RAM).
Funding/traction: E2B $21M Series A Jul 2025 (Insight Partners lead; total ~$32–43M; 88% F100 signed up claim) (e2b.dev/blog/series-a). Daytona $60M Series B Oct 2026 at $1B val (FirstMark; total ~$91M; revenue ~25× Jan–Sep, CEO claims) (daytona.io/dotfiles/daytona-raises-60m-series-b-to-build-the-agent-cloud, techcrunch.com/2026/10/23/agent-cloud-startup-daytona-hits-1b-valuation-backed-by-firstmark-and-a-whos-who-of-angels, Fortune/Yahoo). Modal sandboxes ~$300M run-rate (company >$1B ARR, $750M Series D ~$15.75B) (multiple 2026 reports citing company). Browserbase $40M Series B Jun 2025 (~$300M val; total ~$67M) (browserbase.com/blog/series-b-and-beyond, Sacra).
Others: Fly Machines/Sprites, Cloudflare Sandbox/Agents (hibernating Durable Objects cheap), Modal, Browserbase/Anchor/Steel/Hyperbrowser (browser sessions ~$0.08–0.12/hr + proxies), general sandboxes (Vercel, Morph, etc.). Persistent state: E2B pause keeps memory+files; Daytona snapshots/VM options; Maritime emphasizes always-available persistent disk + sleep. Desktop/browser: Maritime explicit Linux/Windows/Android desktops with human takeover; others mostly headless or browser-focused.
Confidence: High on product categories and list prices (cross-checked multiple 2026 vendor-cited comparisons); Medium on exact traction numbers (company claims).
Strongest counter-argument: Many “sandboxes” already add persistence, sleep, and browser; hyperscalers (AWS Bedrock AgentCore, Anthropic Managed Agents, Google) and open-source Firecracker stacks can undercut specialized hosts for teams that already run cloud.

Q2. Market size of personal assistants / autonomous agents

Verdict: Broad AI agents/agentic AI market estimates cluster ~$7–16B in 2025 and ~$8–30B in 2026, growing to $35–67B+ by 2027–2030 depending on definition (software spend vs. total AI influence vs. commerce). Personal AI assistants are a smaller slice (~$3–5B in 2025–26 in some reports). No clean primary “personal agent hosting” TAM; bottom-up is speculative. Analysts disagree on scope (task-specific agents in apps vs. standalone autonomous vs. spending vs. revenue).
Evidence:
Grand View: ~$7.63B (2025) / $10.91B (2026) AI agents, to $50.31B by 2030 (45.8% CAGR) (cited in raftlabs.com/blog/ai-agents-statistics and others).
MarketsandMarkets: $7.84B (2025) to $52.62B (2030) (46.3% CAGR).
Gartner: agents & assistants ~$16.5B (2025), ~$29–30B (2026), to ~$65–67B (2027); 40% of enterprise apps with task-specific agents by end-2026 (multiple secondary citing Gartner Aug–Sep 2026).
Deloitte: ~$8.5B (2026) to $35B (2030).
IDC: 2.5B agents worldwide by 2030; agentic AI driving large share of AI IT spend toward $1.3T (2029) (event.idc.com PDF, Forbes Dec 2026 citing IDC ~85M enterprise agents now).
Personal assistants: Business Research Company $3.40B (2025) to $19.63B (2030); other reports $4B+ in 2026 range (thebusinessresearchcompany.com/report/personal-artificial-intelligence-ai-assistant-market-report). McKinsey agentic commerce $3–5T consumer goods influence by 2030 (separate from software TAM).
Bottom-up “personal agent hosting”: No primary source. Illustrative: if 10M users × $1–5/mo = $120–600M ARR (order-of-magnitude only; “no source” for validated number).
Confidence: Medium (figures from reputable secondary compilations of named analysts; primary reports are paywalled, definitions vary widely).
Strongest counter-argument: Definitions differ so much (in-app features vs. full autonomous systems vs. spend vs. influenced GMV) that cross-firm comparison is weak; many “agent” forecasts include existing RPA/chatbot spend.

Q3. Where personal agents go next (12–36 months)

Verdict: Winning bets: persistent memory/portability + strong permissions/identity + agentic commerce rails (signed mandates, tokens). Always-on/mobile/desktop agents and multi-agent grow but face cost, reliability, and liability. Enterprise orchestration is less crowded than pure consumer “personal OS” agents; pure hosting is competitive.
Evidence:
Memory/portability and identity/permissions: Explicit in Maritime and competitor pitches; agent identity via signed requests (Cloudflare Web Bot Auth / signed agents, Aug 2025+; blog.cloudflare.com/signed-agents, developers.cloudflare.com/bots/concepts/bot/signed-agents/policy).
Payments: ACP (OpenAI+Stripe, Sep 2025, Apache 2.0); AP2 (Google, donated to FIDO); Visa Intelligent Commerce / Trusted Agent Protocol; Mastercard Agent Pay; Google UCP with Shopify etc. (everything-pr.com/agentic-commerce-protocols, meshpay.com/blog/agentic-payment-protocols-compared, wetheflywheel.com/en/agentic-commerce/acp-vs-ap2).
Always-on / multi-agent / enterprise vs consumer: Sleep/wake economics central to Maritime; multi-agent and enterprise platforms (Bedrock AgentCore, Anthropic Managed, Microsoft Agent 365, Google) highlighted in late-2026 analyses. Crowded: generic browser agents and short-lived sandboxes.
Confidence: Medium (clear technical and protocol direction; commercial winners still open).
Strongest counter-argument: Many protocols are early/beta; liability and user trust may slow consumer always-on agents more than enterprise ones.

Q4. Can an agent log into my X/Twitter through a browser and post/spam?

Verdict: Browser scripting of the X site is explicitly forbidden and can lead to permanent suspension. API-based automation is allowed only under strict rules (opt-in, no spam/bulk/keyword replies, Automated label, human-linked account, etc.). Own-account scheduled non-spam posts are more feasible via API than mass replies or browser bots.
Evidence (primary):
“Use non-API-based forms of automation, such as scripting the X website. The use of these techniques may result in the permanent suspension of your account.” Updated April 2026 (help.x.com/en/rules-and-policies/x-automation).
Forbidden: spam, bulk follows/likes, unsolicited DMs, keyword-based replies, identical cross-posting. Allowed with conditions: opt-in replies (one per interaction), informational posts from external sources, AI replies only with prior written X approval. Automated accounts need “Automated” label, bio disclosure, human-managed account link (help.x.com/en/rules-and-policies/x-automation, docs.x.com/developer-terms/restricted-use-cases, docs.x.com/developer-guidelines).
Terms also emphasize user responsibility for autonomous actions (Oct 2026 updates noted in secondary). Enforcement: rate limits, search filtering, suspensions; device fingerprinting and bot detection exist but specifics vary.
Confidence: High (direct from X Help and developer docs).
Strongest counter-argument: Enforcement is imperfect; some gray-area tools exist, but risk of permanent ban for website scripting is high and documented in the rules.

Q5. Why are browser agents not banned?

Verdict: They are not fully banned because many run in the user’s own browser/session (appearing as the user), use residential IPs/proxies, and emerging cryptographic identity (Web Bot Auth) lets sites allow trusted ones. Sites can and do block or sue specific implementations; detection (Cloudflare/Akamai/DataDome) is improving but not absolute.
Evidence:
Mechanics: User-session agents (Claude for Chrome, Perplexity Comet, Gemini in Chrome, ChatGPT agent variants) use existing logins/cookies; cloud browsers may use separate sessions or proxies. OpenAI Atlas shut down Aug 2026; features moved to app/extension (secondary 2026 comparisons).
Standards: Cloudflare Web Bot Auth (cryptographic HTTP message signatures, key directories) and signed agents program (Aug 2025 blog; policy requires min traffic etc.) (blog.cloudflare.com/signed-agents, developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth).
Explicit bans/lawsuits: Amazon sued Perplexity (Nov 2025) over Comet agents accessing accounts and shopping; preliminary injunction Mar 2026 vacated by 9th Cir. Aug 2026; Dec 2026 ruling allowed some CFAA claims (esp. iOS) to proceed while dismissing others (reuters.com/legal/government/perplexity-fends-off-some-claims-amazon-lawsuit-over-ai-shopping-agents-2026-12-01, court order summaries). Sites differ on agent policy.
Detection: Standard bot tools + emerging agent identity; residential proxies help evade IP blocks.
Confidence: High on lawsuit and Cloudflare standards; Medium on comprehensive “why not banned” (policy still evolving).
Strongest counter-argument: Major platforms can and do restrict via ToS, technical blocks, and litigation; user-session agents still risk account bans or liability.

Q6. Can an agent access my online bank if I give credentials?

Verdict: Technically yes if you share credentials, but major banks now prohibit or heavily restrict it in ToS, shift liability to the customer, and prefer open-banking APIs. Agents from OpenAI/Anthropic/Perplexity typically hand control back for logins/payments. Safer: read-only open banking, virtual cards with limits, HITL approvals, credential vaults. Real incidents exist via prompt injection and credential exposure.
Evidence:
Bank ToS: Chase Digital Services Agreement (credential ban for external AI effective ~Oct 2026; data only via approved APIs; customer authorizes agent actions). Wells Fargo Online Access Agreement (effective Nov 24, 2026): “Your use of any AI Agent is AT YOUR OWN RISK”; deems agent transactions authorized; disclaims monitoring duty (hellowarrant.com/blog/bank-terms-ai-agents-customer-liability, hunton.com/insights/legal/major-banks-move-to-block-or-limit-customer-directed-ai-agents, CBS News Oct 2026). Similar moves at Citi, Schwab, others.
Regulation: Reg E liability for unauthorized transfers has limits when consumer gives access device; PSD2/SCA in EU requires strong authentication. Open banking (1033 in US stalled) preferred path.
Agent behavior: Many (Claude, ChatGPT variants, Comet) require user takeover for logins/payments or prohibit direct payment handling (2026 comparisons).
Incidents: Prompt-injection campaigns (e.g., LayerX/Zenity tests stealing credentials via browser agents; Unit 42 531-domain git exfil via coding agents Dec 2026; broader 2026 AI incident compilations note credential/key exposure and unapproved actions) (construct.computer/blog/ai-incidents-2026, kalkishield.com/insights/hidden-webpage-instructions-browser-agents, Hacker News/Unit 42 coverage).
Confidence: High on bank ToS changes and safer patterns; Medium on exact liability outcomes (case-specific).
Strongest counter-argument: Some banks allow controlled use at customer risk or build their own agents; open-banking APIs and virtual cards reduce (but do not eliminate) risk if properly scoped.

What we do not know
Exact current production scale or revenue of Maritime (early YC stage; company claims infrastructure capability, not disclosed fleet size).
Validated bottom-up TAM for pure “personal agent hosting” (only illustrative).
Precise 2026–2027 enforcement rates for X browser automation or bank agent blocks.
Long-term commercial winners among competing agent-identity and payment protocols (still early).
Full extent of undetected prompt-injection credential thefts (public incidents are the visible tip).
How consumer liability under Reg E / PSD2 will be interpreted for manipulated agents (untested in many cases).

Primary sources opened and cited above include vendor sites (maritime.sh, e2b.dev, daytona.io, browserbase.com), X official rules/docs, Cloudflare blogs/docs, bank ToS analyses with direct quotes, court/Reuters coverage of Amazon v. Perplexity, and analyst secondary compilations referencing Gartner/IDC/MarketsandMarkets/Grand View. All figures marked with source and approximate date; no invented numbers.
109 sources

Opened links (from DOM, first 16 of the list; tool truncated the rest):
https://maritime.sh/
https://www.ycombinator.com/companies/maritime
https://fondo.com/blog/maritime-gives-ai-agents-persistent-computers-starting-at-1-monthly
https://workpaper.co/sandbox-pricing
https://www.nodus-compute.ai/blog/e2b-vs-daytona/
https://tryquivvo.com/compare/sandbox-pricing
https://withruntime.com/calculators/sandbox-cost-calculator
https://e2b.dev/blog/series-a
https://www.daytona.io/dotfiles/daytona-raises-60m-series-b-to-build-the-agent-cloud
https://techcrunch.com/2026/10/23/agent-cloud-startup-daytona-hits-1b-valuation-backed-by-firstmark-and-a-whos-who-of-angels/
https://browserbase.com/blog/series-b-and-beyond/
https://www.raftlabs.com/blog/ai-agents-statistics
https://event.idc.com/
https://www.thebusinessresearchcompany.com/report/personal-artificial-intelligence-ai-assistant-market-report
https://blog.cloudflare.com/signed-agents/
https://developers.cloudflare.com/bots/concepts/bot/signed-agents/policy/
https://everything-pr.com/agentic-commerce-protocols
