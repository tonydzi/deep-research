# DR26-12-08-HUB-01-1638 — raw report from grok

> Unedited output of one model. Our reconciled synthesis is the page one level up.

**Deep Research Report: Global Builder-First AI Developer Communities**

**Research questions:** Registry of ≥20 builder-first AI communities (formats, selection, scale); funding/revenue models with documented vs estimated numbers; unit economics of 50–150 person in-person meetups in SF/Paris/Lisbon; concrete 3–5 entry options for a small independent European lab (agent memory/reliability focus, Palo Alto + Lisbon) with 90-day plans, costs, 12-month revenue, credibility impact, risks; white-space analysis on agent memory, reliability/evals, Europe outside SV, Russian-speaking AI engineers abroad, researcher-builder crossover.

**Scope / Date:** Worldwide, emphasis on 2024–2026 data (today 2026-12-08). Primary sources only (official sites, Luma/Meetup pages, sponsorship pages, founder interviews, press). “Do not do it” is an acceptable outcome.

**Overall confidence:** Medium-High on registry and formats (public pages); Medium on money/unit economics (many prices not public or city-specific estimates); Medium-Low on exact lab revenue projections (highly path-dependent).

## Executive Summary
AI Tinkerers is the clearest large-scale builder-first model: founded 2022 Seattle by Joe Heitzeberg, ~150k members, 281 cities, demo-first monthly meetups with screening, no-pitch policy, local organizers, HQ platform + sponsorships + job board + fund. Most peer communities are either company-backed (LangChain ambassadors, HF events, W&B Fully Connected conferences), volunteer/nonprofit (MLOps Community, Machine Learning Tokyo), conference-centric (AI Engineer), or aggregator/hackathon producers (Cerebral Valley). 

Documented local meetup sponsorship benchmarks are roughly $1k–$3k per ~100-person event in major markets (AI Tinkerers new-city guide); higher packages exist ($5k+ single event, $25k–$100k/quarter regional/global). Venues are often free via sponsors/hosts; food/drinks + organizer time dominate costs. 

For a small lab: pure franchise of AI Tinkerers or generic “AI builders” meetup is low-differentiation and high competition in SF/Paris/Berlin. Highest-leverage options are a tightly scoped agent-memory/reliability “eval night” or paper+demo series in Lisbon/Paris/Berlin (researcher-builder crossover), a paid micro-fellowship/advisor network tied to your existing Speaker→Visiting Fellow→Advisor ladder, or a sponsor-funded European series focused on open benchmarks. Realistic 12-month revenue for a niche chapter is modest (low tens of thousands if sponsorships land); credibility with top labs comes more from quality of demos/papers/benchmarks than from event volume. “Do not copy the full AI Tinkerers model as a primary community vehicle” is a reasonable answer if the goal is deep technical signal rather than broad reach.

## (1) Registry Table
Columns: name | URL | founded | cities | cadence | format | size | selection | business model | funding

| Name | URL | Founded | Cities | Cadence | Format | Size | Selection | Business model | Funding |
|------|-----|---------|--------|---------|--------|------|-----------|----------------|---------|
| AI Tinkerers | https://aitinkerers.org/ | 2022 Seattle (Joe Heitzeberg) | 281 | ~Monthly per city | Demo-first (live code, 4–8 short demos), workshops, hackathons, tracks (Dev Tools, GTM, AI Science), VIP dinners | Global ~150k members; events vary (curated rooms) | Application + screening for active builders; demo requirement preferred; no pure investors without sponsorship | Local + global sponsorships, job board (tiered free posts), platform, merch, AI Tinkerers Fund | Sponsorships (documented local $1k–$3k/meetup guidance; higher packages); Fund participates in deals (e.g. Relai); HQ lean |
| MLOps Community | https://mlops.community/ | ~2020 | Multiple (NYC, Stockholm, Denver, Melbourne, etc.; ~45 cities historically) | Monthly/quarterly local; virtual weekly | Talks (2–3 speakers), workshops, hackathons, Slack, podcast, newsletter, virtual conferences | 70k–150k+ claimed (Slack 31k, local chapters 15k, newsletter 60k in one post) | Open; some professional preference | Sponsorships, virtual conferences, content | Sponsors (Databricks, Microsoft etc. for venues/food); community-supported |
| Latent Space | https://www.latent.space/ | Newsletter 2022; podcast 2023 (swyx et al.) | SF-focused + NY/London/Berlin/Singapore etc. informal | Weekly paper club (online); occasional IRL dinners/meetups; AI Engineer side events | Podcast + newsletter + Discord + LLM Paper Club + occasional demos/hackathons | Newsletter/podcast audience large (tens to hundreds of thousands claimed over years) | Open Discord; paper club open | Newsletter/podcast ads, AI Engineer conferences | Media + conference revenue |
| AI Engineer (Summit / World's Fair) | https://www.ai.engineer/ | Summit 2023; World's Fair ongoing | SF primary (Moscone); side events global; Paris edition | Annual large conference + many side meetups/hackathons | Conference (tracks, expo, workshops) + community side events | World's Fair ~6k engineers (2026); Paris ~900–1000 | Tickets (paid); some invite tracks | Ticket sales, sponsors, expo | Conference commercial |
| Cerebral Valley | https://cerebralvalley.ai/ | ~2023 (Hayes Valley “Cerebral Valley” naming) | SF primary + hubs listed (NY, London, Paris, Berlin, São Paulo, Singapore etc.) | Frequent hackathons, meetups, build days | Hackathons (lab launches), meetups, private enterprise activations, newsletter | 100k+ community claimed | Varies; many open or application for hackathons | Event production for labs/companies, newsletter | Lab/enterprise partnerships (OpenAI, Google DeepMind etc.) |
| Hugging Face community / meetups | https://huggingface.co/ + Meetup groups (e.g. HF London) | Ongoing community | Multiple (London, Bengaluru collabs, etc.) | Occasional to monthly local | Talks, workshops, study groups, some demos | Varies (HF London events 50–140+) | Mostly open | Company-supported + local hosts | Hugging Face + partners (venues, food) |
| LangChain / LlamaIndex meetups & ambassadors | https://www.langchain.com/community | Ambassadors ~2024 | Global (SF, NY, London, Paris, Bengaluru, Stockholm, Amsterdam, etc.) | Regular community-led + company-led | Meetups, hackathons, office hours, dinners | Local events 100s; ambassadors program | Ambassador application (contributors preferred); events mostly open/Luma | Company grants/swag/product access for ambassadors; sponsor collabs | LangChain (and LlamaIndex) funded |
| AICamp / AI Camp meetups | https://www.aicamp.ai/ | Ongoing (developer community) | Many cities (NYC, London, SV, Boston, Melbourne, etc.) | Frequent | Tech talks, workshops, networking | Events often 50–600 RSVPs | Mostly open | Sponsorships / collabs with tool vendors | Vendor-supported events |
| Machine Learning Tokyo (MLT) | https://www.mlt.ai/ | 2017 Tokyo | Tokyo primary + global remote | Regular talks, workshops, paper reading, hackathons | Open education, study groups, demos, hybrid | ~12k members; 30k+ participants historically; 350+ events | Open | Nonprofit; free events | Community / nonprofit |
| Weights & Biases / Fully Connected | https://wandb.ai/site/community/ | Fully Connected conference series ~2023 | SF primary; London editions | Annual multi-day conference | Hands-on workshops, keynotes, labs, case studies | 1k–2k+ for SF editions | Tickets (paid) | Conference tickets + company | W&B (now CoreWeave-related) |
| Paris / Station F / Mistral / HF / ELLIS related | Various (Station F events, AI Engineer Paris, ELLIS UnConference, Mindstone, Hi! PARIS, Mistral collabs) | Ongoing | Paris | Occasional large (AI Engineer Paris ~900–1000 at Station F) + regular smaller meetups | Talks, workshops, hackathons, researcher-industry | Large events 900+; smaller 50–150 | Varies (tickets, open, approval) | Conference + sponsor/host | Mistral, HF, Station F, academic (ELLIS/Hi! PARIS) |
| Berlin builder meetups (AI Builders Club, Berlin AI, BLISS, Global AI Berlin) | Various Meetup/Luma (AI Builders Club, etc.) | Ongoing (BLISS ~2022 student) | Berlin | Monthly-ish | Demos, talks, paper reading, pizza networking | 50–150 typical; AI Builders claims 5–6k community | Mostly open | Community / local sponsors / donations | Volunteer + hosts |
| Lisbon AI communities (Lisbon AI, Unblock AI) | Meetup groups | Recent (Lisbon AI opening ~2026) | Lisbon | Occasional to monthly | Talks, demos, practical AI | 25–75 typical so far | Open | Local hosts / community | Emerging |
| Zurich AI (AI Tinkerers Zurich + local groups) | https://zurich.aitinkerers.org/ + Meetup | AI Tinkerers chapter exists | Zurich | Monthly AI Tinkerers | Demos + networking | AI Tinkerers Zurich reported ~800+ local members | Screened (AI Tinkerers) | Sponsorships | Chapter model |
| Indian builder communities (LangChain Bengaluru, AI Bangalore, etc.) | Meetup / Luma | Ongoing | Bengaluru primary | Regular | Talks, agent workshops, demos | 100–300+ per event | Mostly open / Luma | Ambassador + local hosts (Razorpay etc.) | Community + company support |
| LatAm (AI Tinkerers São Paulo, hack@latam / indies.la, Comunidad IA LATAM, various) | Various (saopaulo.aitinkerers.org, hacklatam.com, comunidadialatam.org) | Ongoing | São Paulo, multiple LatAm cities, remote | Meetups + hackathons | Demos, hackathons, talks | indies.la ~2k; local events 50–150; AI Tinkerers chapters | Varies | Community / sponsors | Emerging / volunteer |

Additional notes: Many cities have overlapping groups (AICamp-style, local Meetup AI groups). AI Tinkerers is the most standardized global builder-first network. Selection is generally open except AI Tinkerers (active-builder screening) and some invite/VIP tracks.

## B. Money
**Documented:**
- AI Tinkerers: No central HQ budget for routine local food/venue (local organizers raise in-kind/cash). New-city pricing guidance: $1,000–$3,000 for ~100-person meetup package (logo, short slot, etc.). One city sponsor page lists Local Presence from $5k/event, Regional from $25k/quarter, Global from $100k/quarter (starting points). Job board has tiered free posts based on participation. AI Tinkerers Fund exists and has participated in deals (e.g. Relai). Sponsors include major labs (OpenAI, Anthropic, Google DeepMind logos on materials). Contact lists not shared (opt-in only). Sources: https://aitinkerers.org/sponsors , https://aitinkerers.org/docs/public/guides/new_city_sponsor_coaching , city sponsor pages, press kit, FAQ.
- MLOps Community: Sponsor-supported events (venues/food by Databricks/Microsoft etc.); virtual conferences with partners; large Slack/newsletter/podcast. Exact package prices not public.
- AI Engineer: Paid tickets + heavy sponsorship/expo (World's Fair scale).
- Cerebral Valley: Produces paid/sponsored hackathons for labs (OpenAI, Google DeepMind etc.); newsletter.
- LangChain: Ambassador grants, product access, event support; company-funded.
- W&B Fully Connected: Paid conference tickets.
- Most local groups: Venue free from host/sponsor; food/drinks covered by sponsors; organizer time volunteer or company-supported.

**Not public / estimates:** Exact annual revenue for any community (AI Tinkerers HQ or chapters) is not published. Typical chapter budget for a well-run 50–150 person monthly meetup is low thousands per event if venue is free (food $500–2k+, AV minimal, organizer time 10–40h). Multi-city or global packages are higher but require HQ coordination.

## C. Unit Economics (one in-person builder meetup, 50–150 people)
**SF / Paris / Lisbon (2025–2026 public guidance and typical practice):**
- Venue: Often free (sponsor office, Station F, university, co-working, fund). Paid venues rare for monthly meetups.
- Food & drinks: $500–2,500 depending on city and quality (pizza/drinks common; higher in SF).
- AV: Minimal if venue has projector; $0–500.
- Organizer time: 10–40 hours (outreach, screening, demo recruitment, logistics). Volunteer or company-supported in most models.
- Typical sponsor check per meetup: Documented AI Tinkerers new-city guidance $1k–$3k for ~100 people in major markets. Higher in SF for strong rooms. Paris/Lisbon lower but growing (Station F and local hosts help).
- Per year (monthly): $12k–$36k sponsorship if consistent, minus costs → modest surplus or break-even after food. Many chapters run near break-even with in-kind.
- Chapter budget: Lean; HQ does not reimburse routine costs. Sources: AI Tinkerers new-city sponsor coaching guide, city pages, organizer FAQ, typical Meetup/Luma practice.

## D. Options for Our Lab (ranked honestly)
Your existing assets: weekly Luma calls (57 in 2025, low median regs), Speaker→Visiting Fellow→Advisor ladder, open benchmark (agent-runtime-integrity-bench), NeurIPS/ELLIS presence, small lab reputation.

1. **Niche “Agent Memory & Runtime Integrity Eval Night” series (Lisbon / Paris / Berlin or hybrid)** — Rank 1  
   First 90 days: 3–4 focused evenings (demo + paper club + benchmark run). Recruit 4–6 strong demos from your network + NeurIPS attendees. Use Luma + existing ladder.  
   Costs: Low (venue free via host, food $300–800/event).  
   12-month revenue: $5–20k if 1–2 sponsors/quarter (tool vendors in memory/evals/observability).  
   Credibility: High with top labs if demos/benchmarks are rigorous (direct signal on your thesis).  
   Main risk: Low attendance if too narrow; sponsor sales time.  
   Honest: Best fit for your thesis and existing research credibility.

2. **Paid micro-fellowship / advisor network extension of your existing ladder** — Rank 2  
   First 90 days: Formalize 1–2 cohorts of Visiting Fellows with clear deliverables (benchmark contribution, demo, short write-up). Charge modest fee or make sponsor-supported.  
   Costs: Time + small ops.  
   12-month revenue: $10–40k possible (fees + sponsor placement).  
   Credibility: High (selective, output-oriented).  
   Main risk: Delivery quality; competition with free communities.  
   Honest: Leverages what you already do; higher signal-to-noise than open meetups.

3. **Sponsor-funded European series (agent reliability / memory focus)** — Rank 3  
   First 90 days: Pitch 2–3 tool/infra sponsors for a 3-city pilot (Lisbon + Paris + Berlin).  
   Costs: Travel + coordination.  
   12-month revenue: $20–60k if packages close.  
   Credibility: Medium-High if content stays technical.  
   Main risk: Sales cycle long; brand dilution if too sponsor-driven.  
   Honest: Viable but slower than pure content.

4. **Local AI Tinkerers-style chapter in Lisbon (or co-organize existing)** — Rank 4  
   First 90 days: Apply to organize or partner; run 3 screened demo nights.  
   Costs: Similar to above.  
   12-month revenue: Local sponsorships only (low thousands).  
   Credibility: Medium (network effect of AI Tinkerers brand).  
   Main risk: Low differentiation; organizer time sink; competition with existing local groups.  
   Honest: “Do not do it as primary” if goal is unique positioning. Franchise value is the global network, not the local event itself.

5. **Open-benchmark “Eval Night” franchise or independent series** — Rank 5 (or combine with #1)  
   Similar to #1 but more public leaderboard style. Higher visibility, harder to monetize early.  
   Honest: Strong for credibility, weak for near-term revenue.

**Overall ranking recommendation:** Prefer #1 or #2. Do not copy full AI Tinkerers model as a standalone community unless you want the network effect and are willing to run it as a volunteer chapter first. Your existing low-registration Luma series shows demand is selective; quality > volume.

## E. Free Angle / White Space
- **Agent memory:** Occupied by research (LongMemEval, MemoryAgentBench/ICLR 2026, Agent Memory Leaderboard / AML, Mozilla+Mila HEAMS/AMS Card, various arXiv). No dominant dedicated builder meetup series focused solely on memory systems, retrieval, forgetting, consistency. AI Tinkerers and LangChain events touch agents but not memory-specific eval nights. White space for rigorous demo + benchmark events.  
- **Agent reliability / evals / runtime integrity:** Similar — research and tool vendors (Langfuse, etc.) exist; no large dedicated builder community. Your benchmark is differentiated.  
- **Europe outside Silicon Valley (Lisbon, Paris, Berlin):** Paris has density (Station F, Mistral, AI Engineer Paris, ELLIS, multiple meetups). Berlin has several active groups (AI Builders Club, Berlin AI, BLISS). Lisbon is thinner (Unblock AI, new Lisbon AI). Zurich has AI Tinkerers chapter. White space is selective, high-signal rooms rather than another general meetup.  
- **Russian-speaking AI engineers abroad:** Informal groups exist (Munich Russian-speaking meetup with occasional AI, NL professionals networking, AGI Russia online seminars, language groups). No strong dedicated technical builder meetup series for Russian-speaking AI engineers in Europe. Potential niche but small and sensitive.  
- **Researcher-builder crossover (NeurIPS/ELLIS people who ship):** ELLIS UnConference, Latent Space paper club, some AI Tinkerers tracks, Hi! PARIS. Gap is regular, low-friction “ship + paper” nights that mix academic and applied builders without conference scale.

## Limitations and Open Questions
Many sponsorship prices and exact revenues are not public. Chapter quality and actual attendance vary widely. Data is strongest for AI Tinkerers (official pages) and large conferences. Local European numbers are more anecdotal. What would change conclusions: published chapter P&Ls, consistent attendance data, or a clear sponsor package price list from multiple communities.

## Source Catalog (key opened URLs)
- https://aitinkerers.org/ (members ~150k, 281 cities, formats)
- https://aitinkerers.org/about , /sponsors , /presskit , FAQ, organizer first 90 days guide, new city sponsor coaching guide
- https://mlops.community/ , Meetup pro pages, Stockholm MLOps
- https://www.latent.space/ (podcast, paper club, community)
- https://www.ai.engineer/ (World's Fair, Paris edition)
- https://cerebralvalley.ai/ (community, hackathons)
- https://www.langchain.com/community (ambassadors)
- https://www.mlt.ai/ (Machine Learning Tokyo)
- Hugging Face Meetup (London), AICamp.ai event pages
- Paris: AI Engineer Paris, Station F/Mistral collabs, ELLIS UnConference, Mindstone, Hi! PARIS
- Berlin: AI Builders Club Luma/Meetup, Berlin AI, BLISS
- Lisbon: Lisbon AI Meetup, Unblock AI
- Zurich AI Tinkerers chapter pages
- Indian: LangChain Bengaluru Meetup
- LatAm: saopaulo.aitinkerers.org, hacklatam, comunidadialatam
- Agent memory: Agent Memory Leaderboard, MemoryAgentBench, Mila/Mozilla tools, LongMemEval references
- GeekWire 2024 interview on AI Tinkerers founding
- Various city sponsor pages and Luma/Meetup event listings (2025–2026)

All factual claims above are tied to the opened primary pages listed. Numbers marked “not public” where no primary source exists.

## Sources (webSearchResults from Grok)
- https://aitinkerers.org/about
- https://aitinkerers.org/explore/topics
- https://aitinkerers.org/ai-meetups
- https://aitinkerers.org/
- https://aitinkerers.org/presskit?brand=global
- https://aitinkerers.org/tracks
- https://aitinkerers.org/sponsors
- https://aitinkerers.org/p/ai-tinkerers-faq
- https://aitinkerers.org/docs/public/guides/organizer_first_90_days?markdown=1
- https://aitinkerers.org/technologies/ai-tinkerers
- https://aitinkerers.org/all_cities
- https://aitinkerers.org/events
- https://dhaka.aitinkerers.org/p/ai-tinkerers-dhaka-from-rickshaws-to-robots-dhaka-builds-ai
- https://dc.aitinkerers.org/
- https://aitinkerers.org/gallery
- https://mlops.community/
- https://dev.mlops.community/
- https://mlops.community/meetups/
- https://www.meetup.com/pro/mlops-community/
- https://www.meetup.com/mlops-nyc/
- https://www.stockholmmlops.se/events
- https://home.mlops.community/home/blogs/mlops-community-20
- https://www.meetup.com/mlops-community-norway/events/310967033/
- https://www.meetup.com/stockholm-mlops-community/
- https://www.meetup.com/melbourne-mlops-community1/
- https://www.latent.space/p/community
- https://latent.space/podcasts/
- https://www.latent.space/about
- https://www.youtube.com/watch?v=-ovBCxO4FOc
- https://latent.space/
- https://www.youtube.com/@LatentSpaceTV
- https://podwise.ai/podcasts/11659
- https://thestill.me/podcasts/latent-space-the-ai-engineer-podcast
- https://metacast.app/podcast/latent-space-the-ai-engineer-podcast/uNjxKwgL/filter/date/after/2023-12-08T16%253A16%253A07.000Z
- https://x.com/latentspacepod
- https://www.ai.engineer/faq
- https://ai.engineer/worldsfair/2026
- https://www.ai.engineer/worldsfair
- https://ai.engineer/2025
- https://www.ai.engineer/worldsfair/2026
- https://www.ai.engineer/worldsfair/llms.md
- https://www.ai.engineer/worldsfair?date=Jul+1
- https://www.ai.engineer/worldsfair/schedule
- https://www.ai.engineer/worldsfair/2025
- https://www.ai.engineer/summit/2023
- https://cerebralvalley.ai/llms.txt
- https://cerebralvalley.ai/home
- https://cerebralvalley.beehiiv.com/
- https://cerebralvalley.beehiiv.com/p/announcing-the-built-for-chatgpt-hackathon-with-openai
- https://cerebralvalley.ai/events/san-francisco
- https://x.com/cerebral_valley/status/2128289128626487787
- https://cerebralvalley.beehiiv.com/p/cerebral-valley-week-of-october-5
- https://archive.ph/2023.03.16-151750/https://www.washingtonpost.com/technology/2023/03/15/ai-cerebral-valley-hacker-house/
- https://sfstandard.com/2023/01/13/what-is-cerebral-valley-san-franciscos-nerdiest-new-neighborhood/
- https://cerebralvalley.beehiiv.com/p/cerebral-valley-week-of-july-6
- https://x.com/LangChain/status/2118084118990688628
- https://www.langchain.com/community
- https://www.llamaindex.ai/events
- https://x.com/LangChain_OSS/status/2021570033722208554
- https://x.com/LangChain/status/2033876179229266211
- https://x.com/LangChain/status/1967598276040892586
- https://x.com/LangChain/status/1840803706209779862
- https://x.com/LangChain/status/1992807589134897466
- https://x.com/LangChain/status/1979308111459684586
- https://x.com/LangChain/status/1981739246047379611
- https://huggingface.co/aiworldsociety
- https://www.meetup.com/hugging-face-london/
- https://github.com/huggingface/community-events.git
- https://huggingface.co/SFEvent
- https://www.meetup.com/hugging-face-london/events/313354822/
- https://pytorch.org/blog/pytorch-x-hugging-face-in-bengaluru-building-indias-next-generation-of-ml-systems-contributors/
- https://huggingface.co/blog/Arm/arm-at-pytorch-conference
- https://huggingface.co/buckets/hf-doc-build/doc/tree/huggingface_hub/main/ko/guides/community.html
- https://www.meetup.com/pl-PL/hugging-face-london/events/317398746/
- https://wandb.ai/site/community/
- https://x.com/wandb/status/2066747730098372905
- https://x.com/wandb/status/1975439982975422472
- https://wandb.ai/site/resources/events/fully-connected/sf/2024/
- https://wandb.ai/site/resources/events/how-to-iterate-ai-faster-lessons-from-fully-connected-2025/
- https://www.linkedin.com/posts/wandb_build-agentic-ai-at-fully-connected-sf-activity-7321575737545703425-adxX
- https://www.businesswire.com/news/home/20240411165185/en/Weights-Biases-to-Host-Annual-Fully-Connected-Conference-in-San-Francisco
- https://x.com/wandb/status/2090477486568022201
- https://www.linkedin.com/posts/wandb_weights-biases-presents-fully-connected-activity-7371065234834452480-eavi
- https://www.youtube.com/watch?v=8ptPdOmbZsI
- https://www.ai-camp.org/
- https://www.aicamp.ai/
- https://www.aicamp.ai/event/eventsbypage/1
- https://bit.ly/3YHygFh
- https://www.aicamp.ai/event/eventsquery?organizer=Coder
- https://www.aicamp.ai/event/eventsquery?city=US-Silicon+Valley
- https://www.aicamp.ai/event/eventsquery?organizer=AIcamp
- https://www.aicamp.ai/event/eventsquery?city=US-New+York
- https://aicamp.ai/?subject=question:
- https://www.aicamp.ai/event/eventsquery?city=US-Boston
- https://www.meetup.com/machine-learning-tokyo/
- https://www.mlt.ai/
- https://www.meetup.com/ko-KR/machine-learning-tokyo/
- https://www.meetup.com/topics/machine-intelligence/jp/
- https://www.meetup.com/tokyomachinelearning/
- https://www.meetup.com/machine-learning-meetup-by-team-ai/
- https://machinelearningtokyo.connpass.com/
- https://www.meetup.com/tokyo-h2o-ai-meetup/
- https://www.patreon.com/MLTOKYO/about
- https://www.patreon.com/MLTOKYO
- https://luma.com/docker-paris
- https://x.com/MistralDevs/status/2105234872939823488
- https://community.mindstone.com/events/mindstone-paris-june-ai-meetup
- https://ellis-unconference.github.io/
- https://www.maddyness.com/2026/01/29/mistral-ai-debarque-a-station-f-pour-faire-decoller-les-startups-ia-du-campus/
- https://ai.engineer/paris/2026
- https://x.com/MistralDevs/status/2080627461772001784
- https://hi-paris.fr/meet-ups/
- https://www.meetup.com/fr-fr/paris-ai/
- https://nomad.watch/events/ahead-of-time-a-hackathon-by-mistral-and-clickhouse-20261205
- https://aitinkerers.org/docs/public/guides/new_city_sponsor_coaching
- https://pereira.aitinkerers.org/sponsors
- https://nyc.aitinkerers.org/jobs/about
- https://aitinkerers.org/jobs/ad_Vg5lvHPnCJQ/apply
- https://ai-tinkerers.cards/pricing/
- https://dublin.aitinkerers.org/sponsors
- https://taskmachine.io/blog/ai-agent-economics-for-indie-hackers
- https://www.indiehackers.com/post/numbers/a-developer-says-his-pay-once-community-is-nearing-400k-in-revenue-uHLysSbNEC9OSwQurDnc
- https://irpr.io/blog/the-honest-cost-of-running-an-ai-startup-in-2026
- https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-economics-of-digital-ftes/
- https://files.speakerdeck.com/presentations/dc575d31e2d0468abb67c7ed946fbc21/_2026__AI_TInkereres_Montreal_-_Sponsor_Deck.pdf
- https://aitinkerers.org/docs/public/hackathon/hackathon_platform_overview_for_sponsors?markdown=1
- https://aitinkerers.org/sponsor/hackathons
- https://www.meetup.com/langchain-bengaluru-community/events/314888339/
- https://www.meetup.com/langchain-bengaluru-community/events/312193517/
- https://www.meetup.com/langchain-bengaluru-community/
- https://www.meetup.com/tfugblr/
- https://www.linkedin.com/posts/langchain_join-the-next-bangalorecommunitymeetup-activity-7398572269859414016-gETK
- https://www.meetup.com/langchain-bengaluru-community/events/313093114/
- https://www.meetup.com/aumos-bengaluru-ai-builders-open-source/
- https://www.meetup.com/bangalore-ai-tech-talks/
- https://www.meetup.com/1b62cf78-a729-40a2-90f1-55997a437c4a/events/310191022/
- https://hacklatam.com/deck/
- https://groups.gsb.columbia.edu/ClubCo/rsvp_boot?id=147434
- https://hack0.dev/
- https://comunidadialatam.org/
- https://saopaulo.aitinkerers.org/
- https://luma.com/9r3j7rj7
- https://hornero.tech/eventos/tema/ia
- https://andresospina.co/eventos-ia/tipo/hackathon/
- https://luma.com/mfxcoval
- https://comunidadialatam.org/blog/noticias-lo-que-viene-ia-latam.html
- https://createwith.com/event/berlin-ai-builders-berlin-december-dec-2026
- https://www.meetup.com/berlinai/
- https://luma.com/berlin-nov17
- https://www.meetup.com/berlin-ai-tech-talk/
- https://www.meetup.com/meetup-group-fifndaad/events/317047677/
- https://bliss.berlin/
- https://www.meetup.com/nl-NL/aibuildersclub/events/315242256/
- https://www.meetup.com/meetup-group-fifndaad/
- https://www.meetup.com/pt-BR/unblock-ai/
- https://www.meetup.com/global-ai-berlin/
- https://www.aievals.co/task-types/agent-memory
- https://x.com/AgentMemoryL/status/2101312784688726331
- https://dev.to/aml-/real-world-ai-agents-need-better-memory-evaluation-heres-why-2545
- https://mlflow.org/articles/agent-memory-evaluation/
- https://agentmemoryleaderboard.ai/competition/
- https://mila.quebec/en/article/your-ai-agent-remembers-can-you-trust-it
- https://alphasignal.ai/deep_dive/the-blind-spot-in-ai-agent-memory-benchmarks-and-how-to-fix-it
- https://dev.to/kapilanspec/how-to-evaluate-ai-agent-memory-retrieval-recall-stale-facts-and-cross-user-leaks-fcd
- https://github.com/HUST-AI-HYZ/MemoryAgentBench
- https://dev.to/aml-/building-a-fair-benchmark-for-ai-agent-memory-systems-1i1i
- https://zurich.aitinkerers.org/all_cities
- https://www.meetup.com/zurich-ai-developers-group/
- https://zurich.aitinkerers.org/p/ai-tinkerers-zurich-april-9th
- https://www.londonaihub.co.uk/events/ai-tinkerers
- https://london.aitinkerers.org/?page=4
- https://www.youtube.com/watch?v=HMGIYjh_Z80
- https://london.aitinkerers.org/p/ai-tinkerers-london-22nd-september-2026
- https://aisat.uk/
- https://www.meetup.com/agentic-ai-london/
- https://london.aitinkerers.org/events
- https://www.cbinsights.com/company/ai-tinkerers/financials
- https://aitinkerers.org/joe
- https://www.geekwire.com/2024/seattle-tech-vet-calls-rapidly-growing-ai-tinkerers-meetups-the-new-homebrew-computer-club-for-ai/
- https://www.linkedin.com/in/joeheitzeberg
- https://www.signalhire.com/companies/ai-tinkerers
- https://aitinkerers.org/explore/topics/episodes/263-christina-pan-podcast-ai-tinkering-for-leaders-from-experimentation-to-compounding-leverage/transcript
- https://seattle.aitinkerers.org/hackathons/h_T20nr4pfSt4/teams/ht_y8Zg5yEB2Jw
- https://open.spotify.com/show/0Ukg0baZ2ekTjG8gygVfWs
- https://www.podscan.fm/podcasts/the-christina-pan-podcast/episodes/ai-tinkering-for-leaders-from-experimentation-to-compounding-leverage
- https://www.meetup.com/de-DE/de-DE/russian-speaking-munich/events/qmgnvtyjcfbnb/
- https://www.meetup.com/de-DE/russian-speaking-professionals-in-nl-networking/
- https://www.meetup.com/russianspeakersclubofannecy/
- https://www.meetup.com/ru-RU/language-ai-meetup/
- https://engineer.yadro.com/risc-v-meetup/
- https://aigents.timepad.ru/event/1412596/
- https://www.meetup.com/ru-RU/topics/machine-intelligence/
- https://networkly.app/community/moscowai
- https://networkly.app/event/mitap-justai-x-garage-eight-vaibkoding-navyk-2026-goda-16-09-2026_6837