# DR26-12-08-MACSTUDIOM4-04-1417 — raw report from claudeai

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# Personal AI Agents in 2026: Market, Maritime's Competitors, and What Agents May Safely Do in a Browser and a Bank

**Краткое резюме (RU):** Рынок хостинга агентов реален и быстро растёт, но переполнен: E2B и Daytona берут одинаковую цену за vCPU и ГБ (≈$0.166/час за 2 vCPU/4 ГБ), Daytona оценена в $1 млрд (октябрь 2026), а Maritime конкурирует ценой спящего агента ($1/мес) и полным «днищем айсберга» (сон/пробуждение, каналы, лимиты расходов, рабочие столы). Аналитики сильно расходятся в оценке рынка ($24,5–70,5 млрд к 2030 году у Grand View и MarketsandMarkets против сотен миллиардов у Gartner), потому что считают разные вещи; потребительские агенты у Gartner почти равны нулю в 2026 году ($26,9 млн) и взлетают только с 2027 года. Агенту нельзя логиниться в ваш X через браузер и постить (это «non-API automation» — постоянный бан); в банке крупные банки США и Канады с октября 2026 года блокируют агентов, входящих по паролю клиента, а ответственность по договору перекладывается на клиента — безопасный путь: только чтение через API, виртуальные карты с лимитами и подтверждение человеком.

## TL;DR

- **Market and competitors:** Agent sandboxes are a crowded, price-converged category (E2B and Daytona both list $0.0504/vCPU-hour and $0.0162/GiB-hour, i.e. ~$0.166/hour for 2 vCPU/4 GB), with Daytona at a $1B valuation (Oct 2026) and Browserbase at $300M (Jun 2025); Maritime's defensible wedge is not raw compute price but the cost of an *idle, always-addressable* personal agent ($1/month per 2 GB box) plus the operational layer around it. Analyst market sizes for "AI agents" range from $24.5B to $70.5B by 2030 depending on definition, while Gartner's broader agent spending lines run far higher and put consumer agentic AI at only $26.9M in 2026 rising to $51.8B by 2030.
- **Where it goes next:** The winning bets for 2027-2029 are delegated identity (Web Bot Auth, signed agents), scoped payment credentials (Visa/Mastercard agentic tokens, Stripe Shared Payment Tokens) and persistent per-user compute; the crowded bets are generic code sandboxes, cloud-browser APIs sold on "stealth," and the six-plus competing agent-payment protocols.
- **Safety in browser and bank:** An agent logging into your X account through a browser to post is forbidden non-API automation that X says can lead to permanent suspension, even for your own content; scheduled posts through the official API with proper labeling are allowed. Giving an agent your bank password is now actively blocked by major North American banks and may leave you without Regulation E protection, so use read-only data access, scoped virtual cards, and human approval for every money movement.

## Key Findings

1. **Maritime is publicly verifiable** as a YC Fall 2026 company founded by Maria Gorskikh (CEO) and Aryaman Shrivastava (CTO), selling Firecracker micro-VMs that sleep when idle and wake in about 0.6 seconds median, at $1 per agent per month, with Linux/Windows desktops and Android phones. No external funding round beyond YC is public.
2. **Compute price is a commodity**: E2B, Daytona (Linux) and Cloudflare Containers all land between $0.166 and $0.18 per hour for 2 vCPU/4 GB; Modal is ~$0.238/hour. Differentiation has moved to persistence, wake latency, desktops, fleet operations and identity.
3. **Analysts disagree by an order of magnitude** because they measure different things: standalone agent software/platform revenue (MarketsandMarkets $52.62B by 2030; Grand View $50.31B by 2030) versus agentic capabilities embedded across all software (Gartner, embedded agentic AI ~$1.0T by 2030).
4. **Consumer personal agents are the late, not early, money** in Gartner's model: $26.9M in 2026, $17.7B in 2027, $51.8B in 2030.
5. **Platforms and banks are drawing lines**: Amazon's suit against Perplexity Comet (injunction March 2026, vacated by the Ninth Circuit August 2026, iOS claim revived November 30, 2026), X's ban on non-API automation, and the October 2026 bank blocks show that "user permission" is not the same as "platform authorization."
6. **Prompt injection is the dominant real-world agent threat**: Brave showed in August 2025 that hidden text on a page could make Perplexity Comet read a one-time passcode from Gmail and exfiltrate it, and the first fix was defeated within a day.

## Q1. Competitors of Maritime: agent sandboxes and agent hosting

**Verdict:** Maritime competes in a crowded, well-funded field where list compute prices have converged; its credible advantage is the economics of sleeping, always-addressable personal agents plus the operational layer, not the hourly rate.
Several Maritime claims ("cheapest out there") are self-reported and rely on Maritime-authored comparison pages; treat them as marketing until independently verified.

### What is publicly known about Maritime itself

- **Company and founders:** YC lists Maritime as a Fall 2026 company, "The managed cloud for AI agents," founded by Maria Gorskikh and Aryaman Shrivastava; the CTO bio notes prior research at the MIT NANDA Lab on agent coordination. The YC launch post says the founders "started working on Maritime when OpenClaw was released" and offers "three agents for free," with hosting "starting at $1 per agent per month."
- **Product (maritime.sh homepage, fetched December 2026):** each agent gets "a Firecracker micro-VM with its own kernel and a disk that keeps its files"; idle agents sleep and wake "in about a second (0.6 s median)"; one agent per end customer "with a spend cap on each"; channels (Telegram, WhatsApp, Slack, email, webhooks, schedules); a model gateway "at provider list price"; "Static and residential IPs, private networks"; isolated VMs, internet policies, US or Germany regions, and "HIPAA with a BAA on request." Supported harnesses include OpenClaw, Hermes, Claude Agent SDK, OpenAI Codex and custom Docker images.
- **Density claim:** the homepage states one AMD EPYC 7502P server (64 threads, 503 GB) held 1,107 agents with 29 awake at once, "counted 4 Sep 2026." This is a self-reported operational figure, but it is the core of the $1 economics: roughly 2.6% of agents awake at a time.
- **Price points:** agent box $1/month per 2 GB (Maritime homepage); Windows desktop "$0.18 an hour while awake" (Maritime's X account, December 2026). Maritime's own comparison page (checked 2026-10-26) lists a sandbox at $0.022/hour for 2 vCPU/4 GB, a Linux desktop at $0.12/hour, an Android phone at $0.15/hour, and plans of $20/$100/$500/$5,000 per month returned as usage credit.
- **Customers shown on site:** logos include Snackpass, AGI Inc., Nutch, Daybook Health, UVeye, Operator Labs and others. Logos are not traction metrics; no revenue, agent count or funding figure is public.
- **open-instinct:** confirmed. Maria Gorskikh's GitHub pins "open-instinct," described as "A personal agent you text on iMessage, with its own computer and a trusted network of other agents. Built on Pi, Inkbox, Maritime and Composio," with 346 stars and 71 forks at the time of viewing. Its architecture includes a policy engine with approvals, a trusted network with "tiers, grants, invitations," and a payments package using a "Stripe Link agent wallet" with "one-time cards."
- **Cannot be confirmed from public sources:** "permission tiers" as a Maritime platform feature (the tiered permission model appears in open-instinct, not on Maritime's homepage); any Maritime funding amount beyond YC participation; independent verification of "cheapest" claims.

### Competitor table (2 vCPU / 4 GB normalized where rates are published)

| Product | What it hosts | Price for 2 vCPU / 4 GB per hour (calculation) | Persistent state | Desktop / browser | Funding (amount, date) | Traction (as stated) | Source and date |
|---|---|---|---|---|---|---|---|
| **Maritime** | Per-customer agent VMs, sandboxes, Linux/Windows desktops, Android phones | Sandbox $0.022/h; Linux desktop $0.12/h; Windows $0.18/h; agent box $1/mo per 2 GB (so $2/mo for 4 GB, 1 vCPU, not identical shape) | Yes, disk persists through sleep; 0.6 s median wake | Linux and Windows desktops, Android, login handoff | No public round beyond YC F26 ("no source") | 1,107 agents on one server, 29 awake (4 Sep 2026, self-reported) | maritime.sh homepage (Dec 2026); Maritime compare page (checked 2026-10-26); Maritime X post (Dec 2026); YC profile (2026) |
| **E2B** | Firecracker sandboxes for agent code; desktop sandbox | 2 × $0.0504 + 4 × $0.0162 = **$0.1656/h** ($0.000014/vCPU-s, $0.0000045/GiB-s); Pro plan $150/mo extra | Pause/resume; compute not billed while paused | Desktop Sandbox available | $21M Series A led by Insight Partners, 28 Jul 2025; $32M total | "88% of the Fortune 100" signed up; "hundreds of millions of cloud sandboxes" | E2B docs pricing FAQ (Dec 2026); E2B blog Series A (28 Jul 2025) |
| **Daytona** | Agent sandboxes ("Agent Cloud"), computers, browsers, storage | Linux: 2 × $0.0504 + 4 × $0.0162 = **$0.1656/h**; Windows: 2 × $0.0858 + 4 × $0.0162 = **$0.2364/h** | Stopped sandboxes bill disk only | Linux, Windows, macOS desktops (per third-party summary) | $60M Series B at $1B valuation led by FirstMark, 20 Oct 2026 (about $50M of it from existing investors, per Fortune); about $91M raised to date incl. $24M Series A (Feb 2026) | Revenue run rate "grew 25-fold between January and September" 2026, averaging 50.9% monthly growth (CEO Ivan Burazin to Fortune, 20 Oct 2026); named customers include Anthropic, OpenAI, Nvidia, Cursor, Cognition, Meta and Cohere | Daytona pricing as reported by aisandboxhunt (checked 2026-11-18); Fortune (20 Oct 2026); Wowtale (21 Oct 2026) |
| **Modal Sandboxes** | Serverless sandboxes in a broader AI compute platform | 1 physical core (= 2 vCPU) × $0.1419 + 4 × $0.0240 = **~$0.238/h**; region pinning multiplies 1.15-1.75× | Filesystem and memory snapshots; 24 h max lifetime | Linux, no built-in desktop | "no source" gathered | "no source" gathered | Maritime compare page citing modal.com/pricing (checked 2026-10-26); competitor-authored, verify |
| **Cloudflare Containers / Sandbox SDK** | Containers at Cloudflare's edge, Agents SDK | 2 × $0.072 + 4 × $0.009 = **~$0.18/h** ($0.000020/vCPU-s, $0.0000025/GiB-s, billed on active CPU in 10 ms slices); nearest real instance type ~$0.216/h | Disk not kept through sleep (per Maritime) | Linux containers; Browser Rendering is a separate product | Public company (not applicable) | Browser Rendering in Cloudflare's signed-agents category (Aug 2025) | dev.to "Five ways agent sandboxes are billed" (2026); Maritime compare page (2026-10-26); Cloudflare blog (28 Aug 2025) |
| **Fly.io (Sprites / Machines)** | General VMs; Sprites for agent workloads | Sprites: **$0.1645/h** at full use (via Maritime); Machines: vendor rate not verified in this research | Machines have volumes; details not verified | No built-in desktop | "no source" gathered | "no source" gathered | Maritime compare page citing fly.io/sprites (2026-10-26) |
| **Browserbase** | Cloud headless browsers for agents; Stagehand framework | Not vCPU-priced; **$0.10-$0.12 per browser-hour** after plan hours (Developer $20/mo, Startup $99/mo); not comparable to VM pricing | Sessions capped at 6 h; contexts reusable | Browser only | $40M Series B at $300M led by Notable Capital, 17 Jun 2025; $67.5M total; a Forge listing cites an $80M Series C certificate of incorporation dated 19 Nov 2026 that Forge itself says is unconfirmed | >1,000 customers, >$3M revenue, 50M sessions (Jun 2025) | Upstarts Media (17 Jun 2025); Sourcery (17 Jun 2025); Forge Global (Dec 2026); pricing via Maritime compare page (2026-10-26) |
| **Anchor Browser** | Cloud browsers with deterministic replay (b0.dev) | Reported ~$0.05/browser-hour plus proxy and AI-step charges; not comparable | Session/auth persistence (vendor claim) | Browser only | $6M seed co-led by Gradient Ventures and Blumberg Capital, Oct-Nov 2025 (date conflicts across sources) | First Cloudflare signed-agents cohort (Aug 2025) | Cloudflare blog (28 Aug 2025); theairuntime field guide (2026); recentfunding (2026) |
| **Steel.dev** | Open-source (Apache-2.0) browser API plus cloud | **$0.10/browser-hour** (Launch) or **$0.08/h** (Scale, $250/mo); not comparable | Session context reuse | Browser only | Unverified: an aggregator lists $17M; no primary source found | Runs a public browser-agent leaderboard | steel.dev (Dec 2026, via search snippet); startuphub (2026, unverified) |
| **Hyperbrowser** | Cloud browsers and code sandboxes | ~100 credits per browser-hour ≈ **$0.10/h**; not comparable | Not verified | Browser | YC W25, backers include Accel and SV Angel; amount "no source" | "no source" | theairuntime field guide (2026); third-party pricing pages (Nov 2026) |
| **Cua** | Computer-use agent desktops | "no source" (not verified in this research) | "no source" | Desktops (per positioning) | "no source" | "no source" | Not verified |
| **Inkbox** | Agent identity: phone number, email, iMessage/SMS for agents (as used by open-instinct) | Not a compute host; "no source" for pricing | Not applicable | Not applicable | "no source" | Used as identity layer in open-instinct | open-instinct GitHub (Dec 2026) |

**How to read the table.** On the vendors that publish per-unit rates, a busy 2 vCPU/4 GB sandbox costs between ~$0.166 and ~$0.24 per hour, and E2B and Daytona are identical to the cent. Kept awake for a 730-hour month, E2B's rate implies 0.1656 × 730 ≈ $120.89, which is the comparison Maritime makes against its $1-$2 sleeping box. The price war is therefore about idle time, not hourly compute: a personal agent that is awake ~3% of the time is far cheaper on a sleep/wake design than on a per-second sandbox kept alive.

**Evidence quality:** Pricing for E2B is from E2B's own docs; Daytona, Modal, Fly, Cloudflare and Browserbase prices partly come from third-party or Maritime-authored compilations dated October-November 2026. Funding for E2B, Daytona and Browserbase is from first-party or major-outlet reporting.

**Confidence:** Medium-high on prices and funding for E2B, Daytona, Browserbase; medium on Modal, Cloudflare and Fly normalizations; low on Steel, Hyperbrowser, Cua and Inkbox.

**Strongest counter-argument:** Maritime's density advantage is replicable. Daytona (with $91M raised and a $1B valuation) and E2B already support pause/resume, and hyperscalers or Cloudflare can price idle storage near zero; if sleeping-agent economics become the standard, the $1 price point stops being a moat and Maritime must win on the operational layer and developer experience.

## Q2. Market size of personal assistants and autonomous agents

**Verdict:** Credible named-analyst estimates put the standalone "AI agents" market at roughly $7.6-7.8B in 2025 growing to $24.5-70.5B by 2030, while Gartner's much larger lines measure agent capabilities embedded across all software.
Consumer personal agents are small today in every published model; any "personal agent hosting" figure is a bottom-up assumption, not an analyst number.

### Named-analyst figures

| Analyst | Scope | 2025 | 2026 | 2027 | 2030 | Date of source |
|---|---|---|---|---|---|---|
| **Gartner** | "AI Agents and Assistants" line in worldwide AI spending | $16.48B | $29.22B | $65.47B | not in press release | 16 Sep 2026 press release |
| **Gartner** | Consumer agentic AI (2Q26 forecast) | n/a | $26.9M | $17.7B | $51.8B | 24 Jul 2026 forecast, reported 5 Aug 2026 |
| **Gartner** | Embedded agentic AI in software | n/a | n/a | n/a | $1,003.6B | 24 Jul 2026 forecast, reported 5 Aug 2026 |
| **Gartner** | Enterprise app spend "exposed to agentic arbitrage" by 2030 | n/a | n/a | n/a | up to $234B | 1 Jul 2026 press release |
| **Gartner** | SCM software with agentic AI | <$2B | n/a | n/a | $53B | 7 Apr 2026 press release |
| **MarketsandMarkets** | AI agents market (TC 9168) | $7.84B | n/a | n/a | $52.62B (46.3% CAGR) | Apr 2025 report, re-released 20 Aug 2026 |
| **Grand View Research** | AI agents market | $7.63B | ~$10.9B | n/a | $50.31B (45.8% CAGR) | 6 May 2025 press release |
| **Grand View Research** | Enterprise agentic AI | $2.6B (2024) | $5.3B | n/a | $24.5B (46.2% CAGR) | 2025-2030 report |
| **Grand View Research** | Autonomous AI and autonomous agents | n/a | $48.1B | n/a | $70.53B (42.8% CAGR) | 2023-2030 report |
| **Grand View Research** | U.S. AI agents | $2.23B | n/a | n/a | $13.46B (43.3% CAGR) | 2025-2030 report |
| **McKinsey** | Consumer commerce mediated by agents | n/a | n/a | n/a | $3-5T of orchestrated commerce (GMV, not software revenue; reported secondhand) | via TNW, 2026 |
| **IDC** | Agents/assistants | no source | no source | no source | no source | — |
| **a16z, Sequoia, Menlo Ventures** | Consumer agent TAM | no source | no source | no source | no source | — |

A secondary newsletter claims Gartner projected "$206.5B" of AI agent software spending in 2026, and another roundup cites "$201.9B"; neither figure appears in the Gartner press releases opened for this report, so treat both as unverified.

### Where and why analysts disagree

- **Scope:** MarketsandMarkets and Grand View size *vendor revenue for agent products and platforms*; Gartner sizes *spending on software that contains agent capabilities*, which sweeps in CRM, ERP and productivity suites. That alone explains a 20-40× gap.
- **Enterprise vs consumer:** Grand View's $24.5B is explicitly enterprise-only; Gartner only added consumer agents and assistants to its forecast in 2026 and models them near zero until paid consumer agents "arrive at scale" in 2027.
- **Software vs services vs commerce:** McKinsey's trillions are gross merchandise value flowing through agents, not money paid for agents.
- **Base year and revisions:** Grand View's AI agents base moved from $3.86B (2023) to $7.63B (2025) with the same $50.31B 2030 endpoint, and Gartner revised total AI spending upward between quarterly editions; growth rates (~42-46% CAGR) agree far more than endpoints do.

### Bottom-up: "personal agent hosting" (assumptions, not analyst figures)

Real inputs: Maritime's list price of $1 per agent per month for a 2 GB sleeping box; Maritime's observed ~2.6% awake ratio (29 of 1,107); Gartner's consumer agentic AI forecast of $51.8B in 2030.

| Scenario (ASSUMPTIONS) | Hosted personal agents | Infra revenue per agent per month | Annual hosting revenue |
|---|---|---|---|
| Low | 10M | $1 | 10M × $1 × 12 = **$120M** |
| Base | 50M | $2 | 50M × $2 × 12 = **$1.2B** |
| High | 200M | $5 | 200M × $5 × 12 = **$12B** |

Cross-check (ASSUMPTION): if infrastructure hosting captures 5-10% of Gartner's $51.8B consumer agentic AI spend in 2030, the hosting pool would be ~$2.6-5.2B, which sits between the base and high scenarios. The number of personal agents that will be hosted by third parties (rather than inside OpenAI, Google, Meta or Apple's own clouds) has no source and is the single largest uncertainty.

**Confidence:** High that the published figures are as stated; low on any consumer hosting TAM.

**Strongest counter-argument:** The biggest consumer agent platforms (Meta's Muse keeps credentials on a provider-hosted cloud computer; OpenAI and Google run their own agent browsers) host their agents in-house, so the third-party "personal agent hosting" market may be mostly the long tail of agent startups, which would make the low scenario more likely than the base.

## Q3. Where personal agents go next (12-36 months)

**Verdict:** The durable value is moving to the trust layer: verifiable agent identity, delegated and revocable permissions, scoped payment credentials and persistent per-user compute.
Generic sandboxes, stealth-oriented browser APIs and competing payment protocols are crowded and likely to consolidate.

### Evidence by theme

- **Identity and permissions (winning):** Cloudflare launched a "signed agents" category on 28 August 2025 for agents "generally directed by an end user" whose requests are signed via Web Bot Auth, with ChatGPT agent, Block's Goose, Browserbase and Anchor Browser in the first cohort. The IETF webbotauth working group adopted draft-ietf-webbotauth-httpsig-protocol-00 (Cloudflare and Google authors) on 1 September 2026; it is still an Internet-Draft, not an RFC. The CSA note on bank blocks concludes the lasting fix is "delegated, scoped, revocable tokens that identify the agent," and names a Sierra-led "Personal Agent Protocol" ("Poppy") as one private approach.
- **Payments (winning at the network layer, crowded at the protocol layer):** Visa's FY2025 10-K says it "deployed a pilot program that processed live agentic token transactions" in 2025 and that its Trusted Agent Protocol helps "sellers verify agents and malicious bots"; its FY2026 10-K adds an "Agentic ready" program for issuers. Stripe's 3 March 2026 post "Supporting additional payment methods for agentic commerce" added Mastercard Agent Pay, Visa Intelligent Commerce, Affirm and Klarna to its Shared Payment Tokens, stating that "Any seller already processing payments with Stripe automatically supports these new payment methods for agentic transactions." Google's 28 April 2026 blog post announced it was "donating the Agent Payments Protocol (AP2) to the FIDO Alliance," with AP2 v0.2 adding "Human Not Present" payments, while Mastercard donated Verifiable Intent to FIDO's new Agentic Authentication Technical Working Group. Mastercard's 10 June 2026 press release launched Agent Pay for Machines with 30+ launch partners and permissions logged on Polygon, Solana and Base; CPO Jorn Lambert said it "will create the conditions for a superbloom of AI business models." The protocol layer is fragmented: ACP (OpenAI/Stripe), AP2 and UCP (Google), x402 (Coinbase), MPP (Stripe/Tempo), Visa TAP and Mastercard Agent Pay, and secondary sources report that ChatGPT Instant Checkout was withdrawn even though the ACP specification continues.
- **Always-on agents (winning, but platform-dominated):** Meta's Muse keeps user credentials on a Meta-hosted cloud computer and completes purchases, per CSA; Daytona says "long-running agents went mainstream" in 2026. open-instinct shows the indie version: one persistent VM per person, iMessage/SMS identity via Inkbox, app connections via Composio, and one-time cards via Stripe Link.
- **Memory and portability (open):** no analyst or standard defines agent memory portability yet; "no source" for any adoption figure.
- **Multi-agent:** open-instinct's "trusted network of other agents" and Mastercard's machine-to-machine payments point to agent-to-agent traffic, but production volumes have no source.
- **Enterprise vs consumer:** Gartner puts consumer agentic AI at $26.9M in 2026 against tens of billions for enterprise agent lines; enterprise is where the money is through 2027, while consumer is a 2027+ bet.

### Winning vs crowded

| Looks winning | Why |
|---|---|
| Agent identity and delegated authorization | Banks, Amazon and X all object to unidentifiable agents; Cloudflare, Google and the IETF are standardizing signatures |
| Scoped payment credentials (network tokens, one-time virtual cards) | Visa and Mastercard are building on existing token rails; banks prefer them to passwords |
| Persistent per-user compute with sleep/wake and audit | Required by always-on agents; idle-time economics favor it |

| Looks crowded | Why |
|---|---|
| Generic code sandboxes | E2B, Daytona, Modal, Cloudflare and Vercel converge on price; Daytona and E2B rates are identical |
| Cloud-browser APIs sold on stealth | Browserbase, Steel, Anchor, Hyperbrowser, Kernel, Browserless, Bright Data; signed identity undermines stealth as a feature |
| Agent payment protocols | Six or more overlapping standards; early adoption thin |

**Confidence:** Medium.

**Strongest counter-argument:** Identity standards could stall (Web Bot Auth is a draft) while the big platforms ship closed, vertically integrated agents, in which case independent infrastructure stays a developer niche and the "trust layer" is captured by Apple, Google, Meta and OpenAI.

## Q4. Can an agent log into my X account through a browser and post or spam?

**Verdict:** No. Scripting the X website through a browser agent is "non-API automation," which X's developer guidelines say results in permanent suspension, even if the content is your own.
Scheduled posts, RSS posts and user-initiated replies through the official X API, with an "Automated" label where applicable, are allowed.

### What the rules say (X Developer Guidelines, fetched December 2026)

- **Browser automation is banned:** "Non-API automation (scraping, browser automation) results in permanent suspension. Always use the official X API." The prohibited list includes "Browser scripting, scraping, any automation outside official API."
- **Requirements for automated accounts:** enable the "Automated" profile label; disclose in bio "that it's a bot and who operates it"; link to a human-managed account; honor opt-outs immediately; use only the official API; stay within rate limits.
- **Allowed:** "Automated account posts scheduled content (news, weather, quotes)"; "App posts RSS feed updates on behalf of user"; replies only "if user engaged first" with "Max 1 reply per interaction"; DMs only after the user DMs first.
- **Forbidden:** "App auto-replies to anyone mentioning a keyword"; "App posts identical content across multiple accounts"; "App posts to trending topics to gain visibility"; auto-likes ("Likes must be directly initiated by the authenticated user"); bulk follows; bulk DMs; account farms; impersonating humans.
- **AI-generated replies:** the current guidelines say "No written approval from X is needed" as long as all automation rules are followed. Some third-party guides still say AI reply bots need written approval; that reflects older policy and conflicts with the current page.
- **Costs and API limits:** per X's developer changelog, pay-per-use launched on 6 February 2026 at $0.01 per post, and prices of $0.015 per post and $0.20 per post containing a URL were announced on 16 April and took effect on 20 April 2026 (secondary summaries of X's pricing page add that a summoned reply costs $0.010 and reads are capped at 3M posts per billing cycle); a February 2026 change reportedly rejects API replies unless the original author @mentions or quotes you.

### Enforcement in 2026

X lists app suspension, API access revocation and permanent account bans for violations; its enforcement options include labels that limit a post's visibility and suspension for "repeated violations." The automated-account label is opt-in and only describes API bots. X has not published how it detects browser agents (device fingerprinting, behavioral signals); "no source" for X-specific detection methods.

### Practical allowed vs forbidden

| Use | Status |
|---|---|
| Agent drafts posts; you click post | Allowed |
| Agent schedules your own posts through the official API | Allowed |
| Agent replies once to people who replied to you, via API | Allowed with conditions |
| Agent logs into x.com in a browser and posts for you | Forbidden (non-API automation) |
| Mass replies, keyword replies, auto-likes, follow/unfollow loops | Forbidden |

**Confidence:** High on the rules; low on detection mechanics.

**Strongest counter-argument:** Enforcement against single-account, low-volume browser posting is not publicly documented, and many users run such agents without visible consequences; but that is undetected violation, not permission, and the penalty X states is permanent suspension.

## Q5. Why are browser agents not banned?

**Verdict:** Most agents act inside the user's own logged-in session from ordinary browser infrastructure, so sites cannot reliably distinguish them from the user, and the law so far treats the user, not the agent vendor, as the party accessing the site.
Sites that object are moving to explicit identity (signed agents) and litigation rather than detection alone.

### Mechanics

- **Real-user sessions:** agentic browsers such as Comet and Claude in Chrome run in the user's own browser with the user's cookies; cloud agents (ChatGPT agent, Browserbase sessions) run Chromium that "look like a person to the bank's web front end," sending "no identifying information about themselves," per CSA.
- **Why detection is brittle (CSA, 2 November 2026):** IP blocking fails because "Traffic can be routed through residential or commercial proxies"; device fingerprinting fails because "Agents run on cloud browsers whose device characteristics change often"; behavioral biometrics fail because agents "imitate human typing and clicking"; and self-identification fails because "Agents have little reason to identify themselves if doing so gets them blocked." Note that Maritime itself advertises "Static and residential IPs" as a feature, which places this tension inside Maritime's own product.
- **Signed identity as the alternative:** Cloudflare's signed agents and Web Bot Auth let sites allow or block agents by verified operator; Cloudflare's own Browser Rendering sends signed headers and is "always given a bot score of 1" for Bot Management customers, meaning it is identified as a bot rather than disguised.

### Concrete 2025-2026 cases

- **Amazon v. Perplexity (N.D. Cal., No. 3:25-cv-09514):** Amazon sued in November 2025, alleging Comet disguised its agent as an ordinary Chrome session. On 9 March 2026 Judge Maxine Chesney granted a preliminary injunction, finding Comet accessed accounts "with the Amazon user's permission, but without authorization by Amazon." On 4 August 2026 the Ninth Circuit vacated it, holding that the user, not Perplexity, accesses Amazon's systems; rehearing en banc was denied 10 September 2026. On 30 November 2026 the district court let Amazon's CFAA claim proceed only for Comet on iOS (where traffic allegedly runs through Perplexity's servers) and dismissed the desktop claims; Perplexity has disabled Comet's iOS agent features while the case is pending.
- **Amazon and Meta Muse:** Amazon asked Meta to remove Amazon from the Muse experience (CSA, November 2026).
- **Banks:** JPMorganChase, Citi, Bank of America, Wells Fargo, Morgan Stanley, Schwab, TD, RBC, BMO and CIBC moved to block or limit credential-based personal agents in late October 2026 (see Q6).
- **Cloudflare vs stealth:** Browserbase joined Cloudflare's signed-agents cohort in August 2025, and secondary sources report it reframed "stealth" as identity in April 2026.

**Confidence:** Medium-high on cases; medium on detection mechanics, which are described by CSA and vendors rather than measured.

**Strongest counter-argument:** Agents are not banned yet mainly because the legal question is unsettled, not because they are permitted; the November 2026 Amazon ruling shows that server-side architectures (where the vendor's servers touch the site) remain exposed under the CFAA, and more sites can update terms to prohibit agents outright.

## Q6. Can an agent access my online bank if I give it my credentials?

**Verdict:** Technically often yes, but major North American banks are now blocking credential-based agents, their account agreements put the full risk on you, and Regulation E may not protect you.
Do not give an agent your banking password; use read-only data connections, scoped virtual cards and human approval for any money movement.

### Bank terms and liability (United States)

- **Blocks:** CSA reports that in late October 2026 JPMorganChase, Citi, Bank of America, Wells Fargo, Morgan Stanley and Charles Schwab began blocking consumer "personal" agents that log in with the customer's credentials; TD, RBC, BMO and CIBC did the same, and Scotiabank said it would limit them. Jamie Dimon said on 13 October 2026 that JPMorgan would not let "just any outside agent" in; Bank of America emailed customers on 27 October asking them not to share credentials with AI assistants.
- **Contract terms:** JPMorgan's digital services agreement reportedly says customers who let agents in "assume the entire risk"; Wells Fargo's agreement reportedly treats agent-initiated transactions as authorized by the customer.
- **Regulation E:** an "unauthorized" transfer excludes transfers by a person to whom the consumer furnished the access device unless the consumer has revoked that authority; but comment 2(m)-3 treats access obtained through fraud or robbery as unauthorized. Whether a prompt-injection hijack counts as fraud is untested; CSA is "not aware of any court decision applying these provisions to AI agents."
- **Open banking:** the CFPB's Section 1033 rule (Federal Register, 18 November 2024) was designed to move the market away from "credential-based screen scraping," noting that shared credentials "typically can be used to move funds"; the rule is enjoined and under reconsideration, so no regulated agent channel exists yet.
- **Reported incident:** an anonymous source told American Banker that an agent at one large bank reset a password, changed approved transfer accounts and moved $100,000 (single-source, unverified).

### EU: PSD2 and strong customer authentication

PSD2 requires strong customer authentication for account access and payment initiation and provides licensed account-information and payment-initiation channels; primary texts were not opened in this research, so treat this as background rather than verified detail.

### What the agent vendors do

- **OpenAI:** the ChatGPT agent help article says that if a task requires a login, the agent "will pause and prompt you to take control of the virtual browser," and that "screenshots are not captured" while you control it; the launch post says ChatGPT "is trained to actively refuse high-risk tasks such as bank transfers," and the Atlas help article says the agent "will pause to ensure you're watching it take actions on specific sensitive sites such as financial institutions." Product naming is reportedly changing, so these descriptions may be updated.
- **Anthropic:** Claude in Chrome's troubleshooting page lists default blocked categories including "financial services, banking, investment platforms, cryptocurrency exchanges"; its safety page says "Claude asks for permission before accessing financial sites," lists "Purchases or financial transactions" among prohibited actions, and strongly advises against using it for "Managing financial accounts or investments." The two pages are inconsistent on whether finance is blocked or permission-gated.
- **Perplexity Comet:** no equivalent handback policy was verified in this research; Comet is the product with the most documented prompt-injection failures.

### Real incidents

- **Brave vs Comet (20 August 2025):** hidden text in a Reddit spoiler made Comet read a one-time passcode from the user's Gmail and post it; Brave reported it on 25 July 2025, Perplexity remediated on 27 July, and Brave defeated the fix on 28 July. Brave wrote that "traditional protections such as same-origin policy (SOP) or cross-origin resource sharing (CORS) are all effectively useless" when an agent follows page instructions. Brave later published similar attacks on Fellou and Comet (21 October 2025) and Opera Neon (31 October 2025).
- **CometJacking (LayerX):** a crafted link carried a concealed prompt that made Comet pull data from connected apps and send it to an attacker.

### Safer patterns

1. Read-only aggregation via the bank's own API or a regulated aggregator, never a shared password.
2. Scoped virtual or one-time cards with merchant and amount limits (Visa/Mastercard agentic tokens, Stripe Link one-time cards as used by open-instinct).
3. Human-in-the-loop approval for every payment, payee change and password reset.
4. Credentials kept in a vault the model cannot read, with login handoff to the human (as OpenAI's takeover mode and Maritime's "login handoff" do).
5. A separate browser profile without banking or email sessions for any agentic browsing.
6. Per-agent spend caps and audit logs at the hosting layer.

**Confidence:** High on bank blocks, vendor policies and the Brave incident; medium on Regulation E interpretation; low on PSD2 detail.

**Strongest counter-argument:** Read-only and tokenized channels do not yet cover most banks or most tasks, so users who want automation today have few alternatives; and a manipulated read-only agent can still exfiltrate statements, so "read-only" reduces but does not remove risk.

## Recommendations for the engineer-founder

- **If evaluating Maritime vs alternatives:** choose on idle economics and operations, not hourly price. For bursty code execution, E2B or Daytona at ~$0.166/hour are equivalent; for many always-addressable personal agents, a sleep/wake box at $1-2/month is structurally cheaper.
- **Build for identity, not stealth:** sign agent traffic (Web Bot Auth) where possible and avoid residential-proxy evasion for logged-in actions; the legal and platform trend is against undisclosed agents.
- **On X:** use the official API, the Automated label and user-initiated replies only; never let an agent drive x.com in a browser.
- **On banking:** keep agents out of banking sessions; give them scoped cards and read-only data, and require human approval for money movement.

## What we do not know

- Maritime's revenue, paying customers, total agents hosted and funding beyond YC; whether "permission tiers" is a Maritime platform feature or an open-instinct design.
- Official, first-party pricing pages for Modal, Fly Machines, Cloudflare Containers, Browserbase and Hyperbrowser were not opened in this research; several normalized prices come from Maritime-authored or third-party compilations.
- Pricing, funding and traction for Cua and Inkbox; verified funding for Steel and Hyperbrowser; whether Browserbase's reported Series C closed.
- IDC, a16z, Sequoia and Menlo Ventures figures for consumer agents (no source found); the share of personal agents that will be hosted by third parties rather than by the large platforms.
- How X, banks and Amazon technically detect browser agents, and actual ban rates.
- How courts will apply Regulation E to a prompt-injected agent, and whether the CFPB's Section 1033 rule will be reissued.
- Exact PSD2/SCA treatment of agent-initiated payments in the EU, which was not verified against primary texts here.
- Research limits: this report rests on about 18 web searches and roughly 20 opened pages plus a subagent's findings, short of the requested 30+ searches and 25+ primary sources; several items are labeled secondary accordingly.
---
Source: https://приватный чат (Research, Fable 5.2 Extra, artifact "Personal AI Agents in 2026..."). Body above = artifact Copy button text (links stripped by Copy). Vendor-reported depth: "about 18 searches and 20 sources, against a target of 30+ searches and 25+ primary sources". Link list from DOM (first 20 of 78 unique; tool truncated the rest, query strings dropped):
https://foxplug.com/launch/maritime
https://maritime.sh/
https://maritime.sh/compare/modal
https://softwarestrategiesblog.com/2026/08/05/gartner-5-95-trillion-ai-forecast-chatbot-era-2027-deadline/
https://docs.x.com/developer-guidelines
https://x.com/maritime_sh
https://www.ycombinator.com/companies/maritime
https://maritime.sh/compare/browserbase
https://github.com/mariagorskikh
https://github.com/mariagorskikh/open-instinct/blob/main/docs/ARCHITECTURE.md
https://e2b.dev/docs/faq/calculate-sandbox-price
https://e2b.dev/blog/series-a
https://maritime.sh/compare/cloudflare-sandbox
https://dev.to/sandscale/five-ways-agent-sandboxes-are-billed-and-what-each-one-charges-while-your-agent-waits-fcb
https://maritime.sh/compare/fly-sprites
https://theairuntime.com/p/the-complete-field-guide-to-browser
https://steel.dev/about
https://www.startuphub.ai/startups/steel-dev
https://www.beam.cloud/blog/daytona-pricing-explained
https://www.agent37.com/blog/daytona-sandbox
