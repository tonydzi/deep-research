# DR26-12-08-HUB-01-1638 — raw report from chatgpt

> Unedited output of one model. Our reconciled synthesis is the page one level up.

# Global registry of builder-first AI developer communities: formats, money, unit economics, and an entry plan for a small European lab

## Executive decision

**Decision: GO — but do not copy AI Tinkerers as a generic “AI builders” community.** The generic builder-meetup category is already crowded in Lisbon, Paris, Berlin, London, Zürich and globally: AI Tinkerers has hundreds of city pages; AI Builders reports 14,000+ builders and 100+ events per year across several cities; Lisbon alone now has AI Tinkerers, Unblock AI, AI Builders, Embrace:AI and other technical events. AI Tinkerers explicitly screens for active builders and centres events on working demos rather than slideware, while Unblock AI already runs monthly 60–100-person practical-AI evenings in Lisbon. (https://aitinkerers.org/p/ai-tinkerers-faq; https://halifax.aitinkerers.org/presskit?brand=global; https://unblockai.pt/sponsors/) citeturn958080view0turn958080view2turn958080view6

The more defensible opening is **a narrower institution built around agent reliability, runtime integrity, memory failure and reproducible evaluation**: something closer to an *eval lab with a live community attached* than another meetup brand. The event should require artefacts: failing traces, eval harnesses, benchmark submissions, memory corruption examples, recovery mechanisms or reproducible production incidents. That is meaningfully different from “come demo your AI app”.

Even that niche is **not empty**. SurrealDB now markets “Agent Memory” and operates an “Agents in Production” series for engineers shipping agents; its programme includes talks, demos and an application to speak. AI Tinkerers Lisbon has already run specialised builder programming, and the global AI Tinkerers organisation is visibly moving deeper into agentic infrastructure. LangChain, W&B/Weave and the wider observability ecosystem also occupy reliability/evaluation territory. (https://surrealdb.com/events/agents-in-production; https://lisbon.aitinkerers.org/?tab=community; https://halifax.aitinkerers.org/presskit?brand=global) citeturn477040view4turn477040view5turn958080view1

The proposed differentiation therefore should be:

> **“Show us where an agent failed, prove the failure, and show the measurement.”**

That is better aligned with your `agent-runtime-integrity-bench` asset than “persistent memory” alone. Memory can be one track, but the umbrella should be **Agent Reliability / Runtime Integrity / Evals**.

For the first year, I would **not launch chapters**. Start in Lisbon, use Paris opportunistically around NeurIPS/ELLIS and other major events, and consider Berlin only after the Lisbon format produces repeatable demo supply. A chapter network before you have a format that reliably attracts 4–6 high-quality demonstrations per event creates operational work faster than it creates credibility.

The monetisation order should be **sponsor underwriting → technically rigorous paid workshops/benchmark partnerships → opt-in recruiting only after trust exists**. Charging members, monetising attendee lists, or creating a pay-to-be-an-advisor/fellow ladder would damage the precise credibility you are trying to build. AI Tinkerers itself emphasises that sponsorship supports builders rather than controlling programming and says attendee contact lists are not sold. (https://halifax.aitinkerers.org/presskit?brand=global) citeturn958080view1

**Overall recommendation: 8/10 GO for a specialised Agent Reliability/Evals Night; 3/10 GO for a generic AI-Tinkerers clone; 2/10 GO for a multi-city network in year one.**

### Research method and limitations

I ran more than 30 web searches across official community sites, Luma/Meetup-style event pages, community sponsorship pages, corporate funding announcements, event organisers and venue/catering sources, prioritising 2025–2026 material. Wherever a metric is absent from the reviewed primary source, the tables say **not public** rather than manufacture an estimate.

“Members”, “registrations”, “RSVPs”, “participants” and actual attendance are not interchangeable. The registry therefore preserves the wording used by each organisation. Likewise, venture funding of Hugging Face, LangChain or W&B is **parent-company financing**, not evidence that the associated community programme earns that amount.

One KHIPU source was a PDF. I attempted the required rendered-page inspection, but the PDF screenshot endpoint failed; only the document's parsed text was usable. I therefore treat the KHIPUx figures as lower-confidence than normal webpage-derived evidence and do not infer anything from charts or layout in that PDF. (https://khipu.ai/wp-content/uploads/2026/10/KHIPU_2027_Prospectus.pdf)

## Global registry

| name | URL | founded | cities | cadence | format | size | selection | business model | funding |
|---|---|---:|---|---|---|---|---|---|---|
| **AI Tinkerers** | https://aitinkerers.org/p/ai-tinkerers-faq | 2022, Seattle; founder Joe Heitzeberg. (https://halifax.aitinkerers.org/presskit?brand=global) citeturn958080view0 | 285 city pages shown on current FAQ; locally organised chapters. (https://aitinkerers.org/p/ai-tinkerers-faq) citeturn958080view2 | Local cadence varies; chapter model. | Demo-first: working code, raw systems, technical Q&A; also hackathons, specialist tracks, workshops, newsletter/podcast. No vendor pitches as core programming. (https://halifax.aitinkerers.org/presskit?brand=global) citeturn958080view1 | Capacity-limited; exact typical attendance not published globally. | Screened for active builders; registration is not automatic admission. Investors/recruiters/non-building job-seekers excluded as general attendees. (https://halifax.aitinkerers.org/presskit?brand=global) citeturn958080view0 | Sponsorship, talent/recruiting offering, jobs, training/editorial extensions; local organisers. Attendee lists explicitly not sold. (https://lisbon.aitinkerers.org/?tab=community; https://halifax.aitinkerers.org/presskit?brand=global) citeturn477040view5turn958080view1 | Sponsor support includes compute, credits, experts and hosted programmes; package prices not public in sources reviewed. |
| **MLOps Community / AAIF user community** | https://home.mlops.community/public/blogs/mlops-community-20 | March 2020; Demetrios Brinkmann describes starting the original Zoom calls. citeturn477040view2 | 600+ events in 45 cities; 15,000 local-chapter members. (same URL) citeturn477040view2 | Began as weekly calls; local events vary. | Production ML/LLM discussions, talks, community Slack, events, media. | Organisation says it supports 150,000+ developers/engineers; 31k Slack members, 60k newsletter subscribers. These are separate audience metrics, not event attendance. citeturn477040view2 | Broad technical community rather than demo-gated. | Partnerships, workshops, sponsorship/content collaborations, job board/community media. | Joined the Linux Foundation's Agentic AI Foundation ecosystem in May 2026. This is an organisational affiliation, not a disclosed revenue figure. citeturn477040view2 |
| **Latent Space** | https://latent.space/about/ | Newsletter began 2022; podcast 2023. Swyx is founder/CEO; Alessio Fanelli was founding podcast co-host. citeturn924627view2 | Online/global plus in-person AI-engineer-oriented gatherings; exact chapter count not public. | Newsletter/podcast plus weekly LLM Paper Club. | Podcast, newsletter, paper club, technical community and events. | Member/event attendance not public in reviewed primary source. | Paper club/community access; presenter selection details not public. | Media/community partnerships and sponsorship opportunities; exact rate card not public. | Independent media/community operation; external venture funding not public in reviewed source. |
| **AI Engineer / AI Engineer World's Fair** | https://ai.engineer/worldsfair/2026 | Founding year not public on reviewed 2026 event page. | Flagship SF/global conference ecosystem rather than chapter network. | Major annual conference plus related events. | Keynotes, engineering tracks, expo, 50+ workshops and side events. citeturn924627view3 | Large industry conference; exact 2026 verified attendance not stated in the opened material. | Paid/registered attendees; speakers curated. | Tickets, exhibition/sponsorship, workshops and conference partnerships. | Private conference/media business; financing details not public on reviewed page. |
| **Cerebral Valley** | https://cerebralvalley.ai/e/weave-hacks-3-self-improving-agents-hackathon-with-weights-and-biases-7014fe80 | Founder Ivan Porollo identified on official event page; founding year not public there. citeturn924627view4 | Primarily Silicon Valley/SF ecosystem; exact chapters not public. | Summits, dinners, hackathons and other irregular events. | Founder/investor events, technical hackathons, AI ecosystem gatherings. | Event-specific; no single published community attendance metric reviewed. | Often curated/application-based depending on event. | Sponsorship and ecosystem events; separate commercial/deal activity exists on the broader platform. | Hackathon sponsors include W&B, Redis, Browserbase, Vercel, Daily and Marimo. Amounts not public. citeturn924627view4 |
| **Hugging Face Builders** | https://huggingface.co/hf-builders | Programme year not public. Operated by Hugging Face. | City-based global chapters; exact current chapter count not stated on opened page. | Local organisers run repeated activities; annual chapter review. | Meetups, workshops, hackathons and talks. citeturn924627view5 | Event-dependent; global membership/attendance not public on reviewed page. | Prospective “Builders” apply; chapters have programme criteria. | Company DevRel/community programme; HF provides credits, swag and resources. | Community programme budget not public. Hugging Face parent company raised a $100m Series C in May 2022 led by Lux Capital with other investors; that is company financing, **not community revenue**. (https://huggingface.co/blog/series-c) citeturn166714view9 |
| **LangChain Community / Ambassadors** | https://www.langchain.com/community | Company/community programme; founding date of ambassador programme not public. | Ambassadors worldwide; exact active chapter count not public. | Local meetups/events plus online content. | Meetups, community groups, educational content and ecosystem events. | Not public. | Ambassador participation/application; individual events vary. | DevRel/community attached to commercial LangChain/LangSmith business. | Parent company announced a $300m Series C at a $3bn valuation in Nov 2026 led by CapitalG with GIC, DFJ Growth, IVP and Sapphire among participants; **not community revenue**. (https://www.langchain.com/blog/series-c) citeturn924627view6turn166714view7 |
| **LlamaIndex community/events** | https://www.llamaindex.ai/events | Company founded separately; community-programme founding year not public in reviewed source. | Global event schedule; chapter count not public. | Ongoing meetups, workshops and dinners. | Technical meetups/workshops; some invitation-only senior practitioner dinners. citeturn924627view7 | Event-specific, not public centrally. | Mixed: open registration and invitation-only formats. | DevRel and customer/ecosystem development for LlamaIndex/LlamaCloud. | Community-specific funding not public. Parent-company financing deliberately not conflated here because the primary funding page was inaccessible in this crawl. |
| **AICamp** | https://www.aicamp.ai/ | Founding year/founders not public on current homepage reviewed. | Global city events; current page includes Melbourne, Miami, New York, SF, Atlanta and London examples. citeturn477040view0 | Frequent; multiple events within the same week in Dec 2026. | Enterprise-AI meetups, showcases, workshops and virtual deep dives. | Current listings show **RSVPs**, not verified attendance: e.g. 140 Melbourne, 55 Miami, 289 SF showcase and 133 London on displayed listings. citeturn477040view0 | Event registration; speaker/organiser selection not public. | Community/events platform with vendor-organised events and likely sponsorship/DevRel participation; exact financial model not public. | Not public. |
| **Machine Learning Tokyo / MLT** | https://www.mlt.ai/ | 2017, Tokyo. citeturn958080view4 | Now global rather than only Tokyo; exact chapters not given. | Recurrent online/in-person programmes. | Talks, workshops, hackathons, paper reading, open-source and open-science projects. | 350+ talks/workshops/hackathons and 30,000+ **participants** cumulatively; this is not current membership or local attendance. citeturn958080view4 | Explicitly open: “Everyone is welcome to learn, contribute, and lead.” | Community/open-source organisation; formerly a Japanese nonprofit. | Funding figures not public on reviewed page. |
| **Weights & Biases / Fully Connected** | https://wandb.ai/site/resources/events/fully-connected-san-francisco-2026/ | W&B founded 2017; Fully Connected event-series inception not established from reviewed source. | Major SF event plus W&B global event ecosystem. | Annual flagship plus other company events. | Conference: keynotes, technical breakouts and hands-on labs. | 2026 Fully Connected SF advertises 2,000+ attendees over three days. citeturn924627view9 | Conference registration; speakers curated. | Commercial company event/DevRel, product marketing and ecosystem. | W&B parent company raised $50m in Aug 2023 at a $1.25bn valuation; **not community revenue**. (https://site.wandb.ai/press-release/weights-biases-raises-50-million-round-led-by-daniel-gross-and-nat-friedman-announces-wb-prompts/) citeturn166714view10 |
| **AI Builders network** | https://luma.com/ber-jan19 | Says it has operated since 2023. | Amsterdam, Berlin, London, Lisbon, Rotterdam and Miami named on official event description. citeturn924627view11 | 100+ events/year claimed network-wide. | Builder events, talks and networking; in person. | 14,000+ AI builders claimed; one Berlin event description indicates ~80+ builders in a room. These are network and event metrics respectively. citeturn924627view11 | Registration/event-specific; no global technical screening policy published in source reviewed. | Says it is nonprofit and volunteer-driven; donations and sponsorship support events. | Sponsors do not fully cover costs according to organiser description; exact annual budget not public. citeturn924627view11 |
| **buildersklub, Berlin** | https://buildersklub.com/ | Since 2022. citeturn958080view5 | Berlin, with occasional events “on the road”. | Monthly meetups; annual Berlin AI Day; workshops. | Real company case studies, meetups and hands-on workshops; explicit anti-hype positioning. | 3,000+ subscribers; 30+ events since 2022; Berlin AI Day lists 550+ attendees, 30+ speakers and 10+ workshops. citeturn958080view5 | Event registration; no strict demo gate stated. | Sponsorship/partners around community events and Berlin AI Day; commercial structure not explicit. | Partner list includes AWS, Langdock, HelloFresh, Make and others; package prices not public on homepage. |
| **AI Demo Nights London** | https://aidemonights.ajt.dev/ | Not public. | London. | Event-series cadence not public. | Short live demos; no slides; intentionally builder-heavy. citeturn972140view4 | Not public. | Curated engineers, builders and very early founders; deliberately high-signal. | Sponsorship/revenue not public in reviewed source. | Not public. |
| **Unblock AI, Lisbon** | https://unblockai.pt/sponsors/ | Independent and in person since April 2026; organisers Diogo Figueiredo, Pedro Ganço and Catarina Canelas. citeturn958080view6 | Lisbon. | Monthly weekday evenings, 18:30–21:30. | Talks followed by networking. | 900+ in community, 8 meetups, 35 talks; **60–100 people per night** stated by organiser. citeturn958080view6 | Free registration; presenter criteria not fully public. | Free to attendees. Sponsors donate office space, food/drink, licences/credits, printing, recording or speaker travel. | Cash rates not public. Past venue sponsors include Dashlane, Critical Software, Cloudflare, Mercedes-Benz.io, diconium, Premium Minds and Teleperformance. citeturn958080view6 |
| **Embrace:AI, Lisbon** | https://embrace-ai.org/index.html | Founding date not public in reviewed page. | Lisbon. | Repeated events during 2025–2026. | Technical talks/workshops covering agents, evals, red teaming and related areas. citeturn972140view5 | Not public. | Technical community; detailed screening not public. | Community/event model; commercial structure and revenue not public. | Not public. |
| **AI Builders Zürich / Zurich Tech Collective** | https://luma.com/zurich-ai | First “#0” event documented in 2026; organisers Edouard Treccani and Gian Sbetta. citeturn477040view1 | Zürich. | Early-stage/irregular at time of source. | One short talk/fireside chat plus substantial networking. | First edition intentionally ~50 people. citeturn477040view1 | Invite-only; curated for founders, big-tech engineers and ambitious master's/PhD participants; referrals considered. | Sponsor-supported free event. | Support from Founderful and Google Cloud disclosed; cash amount not public. citeturn477040view1 |
| **ETH AI Club** | https://www.ethaiclub.org/ | Founding year not stated on reviewed homepage. | ETH Zürich. | Multiple activities during academic calendar. | Demo nights, hackathons, AI sprints, research logs and club events. citeturn958080view7 | Not public centrally. | ETH/student-community oriented; individual events vary. | University/community club with industry collaborations. | Homepage documents an Anthropic–ETH AI Sprint; budget not public. citeturn958080view7 |
| **ELLIS Sites / NeurIPS Fest** | https://ellis.eu/events/ellis-sites-neurips-fest-2026 | ELLIS network predates this 2026 event format; specific fest programme is 2026. | Distributed across ELLIS sites in Europe. | Conference-linked/decentralised. | Local poster sessions and discussion around accepted NeurIPS/workshop research. citeturn972140view7 | Site-dependent; not a single global attendance number. | Research-selection signal comes from accepted conference/workshop work; local attendance policies vary. | Research-network activity, not primarily a commercial developer community. | Community-event revenue not public; funded through institutional network mechanisms, which are outside the scope of this meetup comparison. |
| **AISEA** | https://luma.com/ai-sea | Founding year/founders not public on reviewed Luma hub. | Southeast Asia, with Singapore/Kuala Lumpur-oriented activity visible in the network. citeturn972140view0 | Ongoing calendar. | Builder-first, hands-on AI experimentation for engineers/founders/builders. | Not public. | Event registration varies. | Community/event ecosystem; revenue model not public. | Not public. |
| **Agentic Builders Collective, Singapore** | https://www.agenticbuilders.sg/ | Founding year not public. | Singapore. | Monthly meetups. | Talks, demos, hands-on sessions plus WhatsApp project-sharing. citeturn958080view8 | Member count not public. | Open to all skill levels; members are encouraged to build and share projects. | Community-run appearance; legal/ownership structure and revenue not published. | Not public. |
| **Airtribe GenAI community / events, India** | https://airtribe.live/genai-bootcamp-blr | Commercial education/community operator; founding details of this specific community format not public in reviewed event page. | India, particularly Bengaluru, with broader online reach. | Bootcamps/events rather than a pure monthly meetup model. | GenAI learning and builder programming. citeturn972140view2 | Public landing material promotes large community/event reach, but a directly comparable local-attendance figure was not reliably available in the opened excerpt; treated as not public here. | Registration/application depends on programme. | Paid education plus community/event acquisition funnel. | Parent-company funding/community budget not public on reviewed page. |
| **KHIPUx, Latin America** | https://khipu.ai/wp-content/uploads/2026/10/KHIPU_2027_Prospectus.pdf | KHIPUx programme launched 2024 according to 2027 prospectus. citeturn972140view3 | Prospectus says 30+ local events across 10 Latin-American countries. citeturn972140view3 | Local 1–3-day events. | Research/AI education/community events with regional academic-builder orientation. | Event-specific; total local attendance not safely extracted. | Local organisation/participation varies. | Sponsor/institution-supported regional programme. | Sponsorship prospectus exists; exact community revenue not treated as established because rendered PDF inspection failed in this research session. |
| **Station F / Mistral AI ecosystem, Paris** | https://stationf.co/news/mistral-ai | Not one standalone meetup community; included because it is an important Paris builder ecosystem and requested comparison. | Paris/Station F. | Continuous ecosystem programming. | Startup campus, AI ecosystem activities and Mistral-linked programming. | Station F states that 80% of its startups are building AI products; this is a campus statistic, not community membership. citeturn972140view6 | Startup/campus-programme based. | Commercial startup campus with partnerships; Mistral collaboration is ecosystem development rather than a community membership business. | Individual programme finances not public in reviewed source. |
| **SurrealDB — Agents in Production** | https://surrealdb.com/events/agents-in-production | Current series operating in 2026; origin date not public. | Page names London, New York and San Francisco as recurring cities and lists Berlin for a Dec 2026 context-engineering event. citeturn477040view4 | “Every few months” per city. | Talks, live demos, discussion; selected talks recorded. | Not public. | Attendees register; speakers can apply. | Vendor-funded DevRel/community programme directly tied to SurrealDB's agent-memory/product positioning. | Community-specific budget not public. |

### What the registry says

There are four distinct models hiding under the label “AI community”.

**Community as DevRel.** Hugging Face Builders, LangChain, LlamaIndex, W&B events and SurrealDB's Agents in Production exist partly because a commercial software company values adoption, developer goodwill and product feedback. Their economics do not need to work as standalone event businesses. Hugging Face explicitly provides local organisers with credits, swag and resources, while SurrealDB's event series directly supports its positioning around agent memory and production agents. (https://huggingface.co/hf-builders; https://surrealdb.com/events/agents-in-production) citeturn924627view5turn477040view4

**Community as media/conference funnel.** Latent Space and AI Engineer combine content, reputation, events and commercial partnerships. Their highest-value product is not necessarily the local meetup itself; it is access to an unusually concentrated technical audience. (https://latent.space/about/; https://ai.engineer/worldsfair/2026) citeturn924627view2turn924627view3

**Community as sponsor-underwritten public good.** AI Tinkerers, Unblock AI, AI Builders and Machine Learning Tokyo are closer to this model. The economic goal of a local meeting is often to make venue + food + operations approximately zero-cost to organisers while preserving programme independence. Unblock AI is unusually transparent: companies provide offices, food/drink and product credits; attendees pay nothing. (https://unblockai.pt/sponsors/; https://www.mlt.ai/; https://halifax.aitinkerers.org/presskit?brand=global) citeturn958080view6turn958080view4turn958080view1

**Community as commercial product.** Conferences, bootcamps and paid workshops can actually produce margin, but that is a different business from a monthly meetup. AI Engineer, Fully Connected and commercial training operators belong closer to this category than AI Tinkerers. (https://ai.engineer/worldsfair/2026; https://wandb.ai/site/resources/events/fully-connected-san-francisco-2026/; https://airtribe.live/genai-bootcamp-blr) citeturn924627view3turn924627view9turn972140view2

## Money: what is documented, and what is not

### Public sponsorship reference points

The cleanest comparable public sponsorship pricing I found comes from AI Community Days and Ship AI. These are **observed price lists, not proof of a universal “typical sponsor cheque”**.

AI Community Days publishes a 2026–27 fixed price list: **€450** for a startup “Launch” slot in one city, **€1,500 per city** for a Single Event partnership, **€4,900** for a 12-month Tour 5 package covering three cities plus two online nights, and **€9,500** for a 12-month Season 10 package. Its site says the network spans 60+ cities in 35+ countries and is community-run. (https://aicommunitydays.ai/sponsors) citeturn477040view7

Ship AI's Phoenix programme publishes **$1,000/month** for a year-round Meetup Partner, **$1,000/year** for branding on the standby screen, **$2,000/quarter** for a speaker travel fund and **$12,000/year** for a Season Partner. For a seven-event programme, its tiers range from **$1,000 to $10,000+**, with a $10,000 title tier, $5,000 Gold and $2,500 Silver. The organiser explicitly says its free public events are made possible by sponsorship. (https://www.shipai.club/programs/zero-to-launch/hackathon/sponsor) citeturn477040view8

These two sources suggest that **€/$1k–2k for a single technically credible local event is commercially plausible**, but that sentence is an inference from two public price cards, not an observed market average. The strong upper-end cheques are attached to multi-event programmes, title rights or materially larger deliverables.

Lisbon's Unblock AI gives a useful non-cash benchmark. Sponsors host a 60–100-person meetup in their office, provide a screen/microphone, pay for food and drinks, or contribute licences, API credits, recording or speaker travel. It does not publish cash package prices. (https://unblockai.pt/sponsors/) citeturn958080view6

### Community-by-community revenue picture

For **AI Tinkerers**, documented monetisation surfaces include sponsorship, a talent product, jobs and expert/training programming. Its public positioning says sponsorship should support builders and that attendee lists are not sold. Sponsor amounts are not public in the reviewed pages. (https://lisbon.aitinkerers.org/?tab=community; https://halifax.aitinkerers.org/presskit?brand=global) citeturn477040view5turn958080view1

For **MLOps Community**, partnerships, events, content and jobs are visible parts of the ecosystem; exact sponsorship revenue, package pricing and annual community P&L are not public in the reviewed primary material. Its scale is much larger than a local meetup: 31k Slack members, 15k local chapter members and 600+ events in 45 cities are reported by the organisation. (https://home.mlops.community/public/blogs/mlops-community-20) citeturn477040view2

For **Latent Space**, partnerships/media are the obvious commercial surface around a podcast, newsletter and technical community, but the current public About page does not publish sponsor pricing or annual revenue. (https://latent.space/about/) citeturn924627view2

For **AI Engineer**, the business model is structurally stronger: paid conference attendance, workshops, expo and sponsors. Current 2026 sponsorship/ticket economics were not sufficiently disclosed in the opened page to quote a verified ticket price here; I therefore mark exact ticket revenue as **not public in the source reviewed** rather than reconstructing it from secondary listings. (https://ai.engineer/worldsfair/2026) citeturn924627view3

For **Cerebral Valley**, public event pages show substantial vendor participation in hackathons — W&B, Redis, Browserbase, Vercel, Daily and Marimo in one example — but sponsor cash amounts are not public. (https://cerebralvalley.ai/e/weave-hacks-3-self-improving-agents-hackathon-with-weights-and-biases-7014fe80) citeturn924627view4

For **Hugging Face Builders, LangChain, LlamaIndex, W&B and SurrealDB**, the community function should be analysed as a DevRel/customer-acquisition cost centre or strategic ecosystem asset unless the company explicitly discloses separate community revenue. None of the reviewed primary sources provides that separate P&L. Parent-company financing is substantial in some cases, but it should not be mistaken for meetup economics. Hugging Face's documented $100m Series C in 2022 and LangChain's $300m Series C in Nov 2026 are company financing; W&B's documented $50m 2023 round was likewise company financing. (https://huggingface.co/blog/series-c; https://www.langchain.com/blog/series-c; https://site.wandb.ai/press-release/weights-biases-raises-50-million-round-led-by-daniel-gross-and-nat-friedman-announces-wb-prompts/) citeturn166714view9turn166714view7turn166714view10

For **Machine Learning Tokyo**, **ETH AI Club**, **ELLIS**, **AISEA**, **Agentic Builders Collective**, **AI Demo Nights London** and **Embrace:AI**, I found no public community-specific revenue or sponsor price card in the reviewed primary sources. Treat them as **not public**, not zero.

For **AI Builders**, the organisation describes itself as nonprofit and volunteer-driven and says sponsor support does not cover everything, implying donations or organiser subsidy also matter. Exact revenue and event budget are not public. (https://luma.com/ber-jan19) citeturn924627view11

For **buildersklub**, sponsor/partner visibility is obvious, including AWS and multiple operating companies, but the reviewed site does not publish package pricing. (https://buildersklub.com/) citeturn958080view5

For **Unblock AI**, the model is unusually clear but mostly in-kind: venue, food/drinks, licences/credits, prizes, recording, printing or speaker travel. Cash sponsorship price is **not public**. (https://unblockai.pt/sponsors/) citeturn958080view6

For **AI Builders Zürich**, Founderful and Google Cloud supported the first ~50-person event; the cash amount, if any, is **not public**. (https://luma.com/zurich-ai) citeturn477040view1

For **AICamp**, **Airtribe**, **KHIPUx** and **Station F/Mistral ecosystem programming**, commercial or institutional backing is visible, but a clean community-only P&L is not publicly disclosed in the reviewed sources. Therefore I do not estimate historical revenue for them.

### The practical conclusion on money

A meetup itself is a weak standalone business. The economically attractive assets are **the audience filter, reputation graph, technical artefacts and downstream commercial products**.

If your only plan is “sell one sponsor logo on a monthly meetup”, you are building yourself a low-margin events job. If the meetup produces benchmark submissions, public eval reports, trusted technical relationships and a verified graph of high-signal engineers, it becomes an acquisition channel for higher-value activity: paid technical workshops, benchmark/evaluation services, recruiting introductions, research partnerships and possibly a serious conference later.

That is the core reason not to clone the AI Tinkerers model literally.

## Meetup unit economics

The following separates **documented market observations** from **scenario assumptions**. Numbers under “scenario” are planning calculations, not claims about what organisers currently pay.

### Documented cost anchors

In **San Francisco**, Tagvenue's Oct 2026 convention-venue guide reports around **$500/hour for medium 100–150-person venues** and around $250/hour for small venues up to 60 people. That is commercial venue inventory, not sponsor-hosted office space. (https://www.tagvenue.com/us/hire/convention-venues/san-francisco) citeturn166714view4

In **Paris**, Eventflare's 2026 dataset reports an average meeting-room rate of roughly **€170/hour** across its inventory. Large professionally serviced networking/conference packages can be dramatically more expensive, so using a corporate host or modest meeting room is economically important. (https://eventflare.io/venues/paris) citeturn166714view5

A Paris corporate caterer publishes 2026 ex-VAT prices ranging from **€6/person for an afternoon break to €51.90/person for a 16-piece cocktail**, with classic breakfast at €8, lunch trays around €28.90–30.90 and a 12-piece cocktail example costing €2,045 for 50 people. These are caterer list prices, not universal averages. (https://www.lecrin-traiteur.fr/en/journal/budget-traiteur-entreprise-paris) citeturn477040view6

In **Lisbon**, Fundação Cidade de Lisboa publicly lists meeting-room prices starting around **€130/day**, with a room accommodating up to 120 people at **€380/day excluding VAT**; included facilities vary by room. (https://fundacaocidadedelisboa.pt/en/meeting-rooms-lisbon/) citeturn166714view6

And the strongest real-world Lisbon reference is that Unblock AI gets companies to open their offices and cover food/drinks for monthly 60–100-person events — effectively reducing venue expense to zero for the organiser. (https://unblockai.pt/sponsors/) citeturn958080view6

### Planning model for a 100-person evening

| Cost component | San Francisco | Paris | Lisbon |
|---|---:|---:|---:|
| **Venue, host-sponsored scenario** | **$0 assumption** | **€0 assumption** | **€0 assumption** |
| **Venue, paid scenario** | **$2,000** scenario = 4 h × documented ~$500/h reference | **€680** scenario = 4 h × documented ~€170/h reference | **€380** documented example for up-to-120-person day room |
| **Simple food/drink** | **$2,000 assumption** = $20 × 100 | **€1,500 assumption** = €15 × 100; below full cocktail catering and above a basic €6–8 break | **€1,200 assumption** = €12 × 100 |
| **AV/incidentals** | $0–500 assumption | €0–300 assumption | €0–250 assumption |
| **Direct cash, sponsor-hosted** | **~$2.0–2.5k scenario** | **~€1.5–1.8k scenario** | **~€1.2–1.45k scenario** |
| **Direct cash, paid venue** | **~$4.0–4.5k scenario** | **~€2.2–2.5k scenario** | **~€1.6–1.85k scenario** |
| **Organiser labour** | 20–30 h assumption | 20–30 h assumption | 20–30 h assumption |

The venue anchors come respectively from Tagvenue, Eventflare and Fundação Cidade de Lisboa. (https://www.tagvenue.com/us/hire/convention-venues/san-francisco; https://eventflare.io/venues/paris; https://fundacaocidadedelisboa.pt/en/meeting-rooms-lisbon/) citeturn166714view4turn166714view5turn166714view6

The food/drink assumptions are deliberately lean. Paris commercial cocktail catering can exceed €40/person before VAT according to the published caterer source, so a catered “nice” event can blow through this model quickly. (https://www.lecrin-traiteur.fr/en/journal/budget-traiteur-entreprise-paris) citeturn477040view6

### Organiser time

A serious event is not three hours of labour because it lasts three hours. A plausible **scenario assumption** is 20–30 organiser hours per event across speaker sourcing, demo review, sponsor negotiation, venue coordination, registration screening, reminders, production, photography/content and follow-up.

If you price internal opportunity cost at $75/hour in SF, €60/hour in Paris and €50/hour in Lisbon — **pure planning assumptions, not market wage observations** — labour contributes roughly $1,500–2,250, €1,200–1,800 and €1,000–1,500 respectively.

That means a sponsor-hosted Lisbon meetup can have only ~€1.2–1.5k of external cash expense while still consuming ~€2.2–3k of economic resources after labour. This is why “free venue” does not mean “free event”.

### Sponsor cheque scenario

Documented public anchors are **€1,500 for one AI Community Days city event** and **$1,000/month for Ship AI's Meetup Partner**, with Ship AI multi-event packages escalating to $12,000/year. (https://aicommunitydays.ai/sponsors; https://www.shipai.club/programs/zero-to-launch/hackathon/sponsor) citeturn477040view7turn477040view8

Based on those anchors, my **planning range**, explicitly not an observed market average, would be:

| Market | Planning assumption for one high-signal 60–120-person technical meetup | Planning assumption for annual sponsor |
|---|---:|---:|
| Lisbon | €1,000–2,000 | €6,000–12,000 |
| Paris | €1,500–3,000 | €8,000–18,000 |
| San Francisco | $2,000–5,000 | $12,000–30,000 |

The upper end only makes sense if the sponsor gets repeated exposure, a genuinely selected technical audience, recruiting/employer-brand value or a useful product feedback loop. A logo on an event page is not enough.

### Chapter-budget scenarios

For one event per month, before labour and assuming mixed in-kind venue support:

**Lisbon:** roughly **€12k–18k/year direct cash**.  
**Paris:** roughly **€18k–30k/year direct cash**.  
**SF:** roughly **$24k–45k/year direct cash**.

These are calculations from the scenarios above, **not published chapter budgets**.

The optimal economics are therefore straightforward: **get venue + AV in kind, sell one annual underwriting relationship rather than twelve one-off sponsor deals, and keep food modest.** Every hour spent repeatedly selling €1,000 sponsor slots destroys the economics.

## Entry options for Palo Alto AI Research Lab

### Ranked options

| Rank | Model | First 90 days | 12-month revenue scenario | Cash cost scenario | Credibility effect | Main risk |
|---|---|---|---:|---:|---|---|
| **1** | **Agent Runtime Integrity / Evals Night — Lisbon** | Three monthly events; 4–6 demos each; all demos must include measurable failure/recovery evidence; publish a short benchmark/eval digest after each event; secure one venue/food underwriter; invite Paris/ELLIS/NeurIPS contacts as presenters rather than audience ornaments. | **€12k–30k** sponsor + workshop revenue scenario | **€8k–18k** direct cash before labour, potentially much lower with venue/food in kind | **High** if benchmark artefacts are credible and presenters include researchers/infra builders | Too few people have genuinely interesting failure data to sustain monthly demo quality |
| **2** | **Open Benchmark “Eval Night” + leaderboard/submission pipeline** | Make each event a live submission/reproduction session for `agent-runtime-integrity-bench`; publish failure cases, baseline changes and reproducibility notes; offer remote submission and local demo slots. | **€10k–35k** scenario from sponsors, benchmark partners and 2–4 paid technical workshops | **€6k–15k** | **Very high** if benchmark becomes referenced independently of your lab | Looks self-promotional if benchmark methodology is weak or governance is closed |
| **3** | **Sponsor-funded Lisbon–Paris–Berlin series** | Prove Lisbon first; one Paris popup around a high-density conference; line up one Berlin partner; sell one 6–12-month sponsor package rather than city-by-city. | **€20k–45k** scenario | **€15k–30k** plus travel and substantial labour | Medium–high | Operational spread causes quality collapse; generic European AI events already crowded |
| **4** | **Paid reliability/evals workshops attached to free community** | Keep meetup free; run 3-hour or half-day practical workshop the following day on eval harnesses, memory tests, runtime integrity and observability. | **€9k–45k gross scenario**: e.g. 4–6 workshops × 15–25 seats × €150–300 | **€4k–15k** delivery/event cost scenario | Medium–high if content is genuinely technical | Community becomes sales funnel; workshop product may overshadow research |
| **5** | **Operate an AI Tinkerers chapter / partnership** | Talk to global organisers; host locally under their standards; use it for relationship density rather than proprietary brand-building. | **€0–10k retained-value scenario**, depending on local sponsor rules; not enough public information to assert a business margin | Low-to-moderate | Useful network credibility, but accrues heavily to AI Tinkerers brand | You build someone else's network and remain indistinguishable from existing chapters |

All revenue figures above are **forward scenario calculations**, not forecasts based on historical lab revenue.

### The preferred 90-day execution

The first event should be small — **40–60 accepted registrations**, with no claim about attendance until you measure check-ins. Your existing 2025 online-call history of 188 registrations across 57 calls, median three registrations per call, is evidence that “we already have a community” would be the wrong operating assumption. Treat those calls as an experiment archive, not an acquisition channel.

The format should be approximately 90 minutes of technical content inside a 2.5-hour evening. Four demos is enough. Each presenter gets roughly 10 minutes plus questions. The submission form should force four answers: **What failed? How did you detect it? Can another person reproduce it? What changed the metric?** That filter will do more for brand quality than an invitation-only aesthetic.

The post-event product matters as much as the event. Publish a compact **Runtime Integrity Field Notes** issue after every night: benchmark case, failure trace, instrumentation stack, reproduction link, and what remains unresolved. That gives top labs something citeable to evaluate rather than photographs of people holding beer.

For sponsorship, sell a **three-event founding underwriter**, not individual nights. A scenario price of **€4.5k–6k for three Lisbon events** is consistent in order of magnitude with AI Community Days' documented €1,500 single-city price while giving you enough margin to avoid constant selling. This is a proposed price, not an observed competitor package. (https://aicommunitydays.ai/sponsors) citeturn477040view7

Give the sponsor logo/thanks, two technical passes and optionally one technical expert in the room. Do **not** guarantee a talk. That preserves the distinction between underwriter and editorial programme.

### Fellowship and advisor network

I would **not sell membership in your Speaker → Visiting Fellow → Advisor ladder**. Doing so risks turning scientific affiliation into a status product.

Instead, use the community to source contributors. A speaker who ships a useful benchmark case can become a Visiting Fellow; an Advisor should require sustained technical contribution or institutional value. If money enters the fellowship layer, money should flow **from the lab to the fellow** as a stipend or project grant whenever possible, not the other direction.

That structure has more credibility with serious labs because affiliation becomes evidence of work rather than evidence of willingness to pay.

### Recruiting

Recruiting can eventually be profitable, but introduce it late and opt-in. AI Tinkerers itself now has a Talent product positioned around warm introductions backed by demos, shipped projects, talks and organiser context, which validates the basic idea — and also shows that the niche is already occupied. (https://lisbon.aitinkerers.org/?tab=community) citeturn477040view5

A year-one **scenario** might be two successful specialist placements at €10k each = €20k, but €10k is an internal modelling assumption here, not a documented market fee. The larger issue is trust: once attendees believe every interaction is a recruiting funnel, candour falls.

## White space and competitive map

### Agent memory

**White-space score: 3/10 if framed simply as “agent memory”.**

SurrealDB has made agent memory an explicit product category, describing persistent/provable memory and supporting concepts such as typed memory, knowledge graphs, recall, provenance and temporal memory; it also runs an Agents in Production event series. (https://surrealdb.com/events/agents-in-production) citeturn477040view4

LangChain and the wider agent-framework ecosystem are also moving into runtime, observability, evaluation and production reliability, while AI Tinkerers is increasingly oriented around the “agentic economy”. (https://www.langchain.com/blog/series-c; https://halifax.aitinkerers.org/presskit?brand=global) citeturn166714view7turn958080view0

Therefore **“persistent memory matters more than the model” is a research thesis, not an uncontested community niche**.

The narrower opening is *memory integrity*: provenance, contamination, contradiction, temporal invalidation, cross-agent state portability, recovery after corrupted state and adversarial manipulation of long-term memory. That is more specific than a general “memory meetup”.

### Agent reliability, evals and runtime integrity

**White-space score: 7/10 — best opportunity, but only with a strong technical constraint.**

SurrealDB's series is production-agent oriented; LangChain and W&B/Weave are deeply adjacent to observability/evaluation; Embrace:AI already touches evals and red teaming in Lisbon; AI Tinkerers can host essentially any compelling demo. (https://surrealdb.com/events/agents-in-production; https://embrace-ai.org/index.html; https://halifax.aitinkerers.org/presskit?brand=global) citeturn477040view4turn972140view5turn958080view0

The gap I do see is **a neutral event where the unit of contribution is a reproducible failure case rather than a product demo**.

That has four useful properties. It is technically legible to researchers; it produces artefacts; it complements rather than competes directly with generic builder events; and it connects naturally to your benchmark.

I would name it around the problem, not the lab:

**Agent Reliability Night**  
*Failures, evals, memory and runtime integrity.*

The lab can be “presented by” or “research partner”, but avoid naming the community after Palo Alto AI Research Lab at first. Neutrality increases the probability that other labs participate.

### Europe outside Silicon Valley

**White-space score: 4/10 for generic AI builders; 7/10 for specialised research-builder programming.**

Lisbon is not empty. Unblock AI alone reports 900+ community members, monthly meetings and 60–100 attendees per night, with companies routinely providing venues. (https://unblockai.pt/sponsors/) citeturn958080view6 AI Tinkerers has a Lisbon chapter. (https://lisbon.aitinkerers.org/?tab=community) citeturn477040view5 AI Builders includes Lisbon in a network that claims 14,000+ builders and 100+ events per year. (https://luma.com/ber-jan19) citeturn924627view11 Embrace:AI also has an active Lisbon technical calendar. (https://embrace-ai.org/index.html) citeturn972140view5

Berlin is similarly occupied by buildersklub and wider AI Builders activity. buildersklub has run 30+ events since 2022, monthly meetups and an annual 550+ person Berlin AI Day. (https://buildersklub.com/) citeturn958080view5

London has curated formats such as AI Demo Nights in addition to AI Tinkerers and vendor communities. (https://aidemonights.ajt.dev/) citeturn972140view4

Zürich has ETH AI Club plus curated AI Builders Zürich gatherings targeting founders, big-tech engineers and master's/PhD participants. (https://www.ethaiclub.org/; https://luma.com/zurich-ai) citeturn958080view7turn477040view1

Paris has the Station F/Mistral ecosystem, Hugging Face's home-market gravity, AI Tinkerers and ELLIS/NeurIPS-related density. Station F describes itself as hosting a major AI startup ecosystem and says 80% of its startups are building AI products. (https://stationf.co/news/mistral-ai) citeturn972140view6

So Europe is not the white space. **A precise format traversing Europe's research–builder boundary is.**

### Researcher–builder crossover

**White-space score: 8/10.**

Machine Learning Tokyo explicitly spans engineering, open source and open science, with members ranging from LLM application builders to people publishing at NeurIPS. (https://www.mlt.ai/) citeturn958080view4 ETH AI Club mixes demos, hackathons and research activity. (https://www.ethaiclub.org/) citeturn958080view7 ELLIS's 2026 NeurIPS Fest creates decentralised European spaces around accepted research. (https://ellis.eu/events/ellis-sites-neurips-fest-2026) citeturn972140view7

But these are not yet a dominant **Europe-wide brand centred on people who both publish and ship production agents**.

That is where your conference relationships are useful. Instead of inviting a NeurIPS researcher to “give a talk”, invite them to show one experimental failure that turned into engineering insight. Likewise, ask a production engineer to map a production failure back to an open research problem.

That is a recognisable editorial identity.

### Russian-speaking AI engineers abroad

**White-space score: unknown/high uncertainty.**

In the searches conducted for this report, I did **not** find a durable, clearly branded, builder-first Russian-speaking AI developer community spanning Lisbon/Paris/Berlin that was comparable in visibility to AI Tinkerers, MLOps Community or the city communities above.

That is **not evidence that none exists**; search discovery is particularly poor for Telegram-first and invitation-only communities. I would therefore not build the business thesis around this gap without direct field validation.

There is also a strategic problem: organising around language may create a strong social bond but a weaker connection to your benchmark thesis and to top-lab credibility than organising around a technical problem.

Use Russian as an acquisition channel if you have a strong network there, not as the brand boundary.

### The final positioning map

| Niche | Existing occupants | White-space assessment | Recommendation |
|---|---|---|---|
| Generic AI builders | AI Tinkerers, AI Builders, AICamp, Unblock AI, buildersklub, local city groups | **Crowded** | **Do not enter generically** |
| Agent memory | SurrealDB, LangChain ecosystem, vector/database vendors, AI Tinkerers talks | **Moderately crowded** | Make memory one track, not the whole brand |
| Agent evals/observability | W&B/Weave, LangChain/LangSmith ecosystem, vendor DevRel, Embrace:AI sessions | **Crowded commercially, less consolidated communally** | Viable if neutral and reproducible |
| Runtime integrity / failure reproduction | Fragmented; no reviewed community clearly owns this editorial category | **Best opening** | **Own this phrase/problem aggressively** |
| Lisbon AI | Unblock AI, AI Tinkerers, AI Builders, Embrace:AI | **Crowded** | Differentiate by technical admission criteria |
| Paris AI | Station F/Mistral/HF ecosystem, AI Tinkerers, ELLIS/NeurIPS density | **Crowded but unusually high-quality** | Use as conference-linked popup, not home base initially |
| Berlin AI | buildersklub, AI Builders, vendor communities | **Crowded** | Expand only after proven format |
| Researcher + builder crossover | ELLIS, ETH AI Club, MLT and conference side events | **Under-branded as a coherent global community** | **Strong secondary wedge** |
| Russian-speaking engineers abroad | No dominant comparable brand surfaced in reviewed sources | **Unvalidated** | Test privately before branding around it |

The moat is therefore **not the meetup**. It is the combination:

**curated failure cases → reproducible eval artefacts → public benchmark → contributor reputation graph → high-signal research-builder network.**

That is substantially harder to copy than “four demos and pizza”.

## Sources and methodological notes

Only sources actually opened during this research are listed below. Publication dates and claims were checked against the page contents where available.

AI Tinkerers press kit and editorial policy:  
https://halifax.aitinkerers.org/presskit?brand=global citeturn958080view0turn958080view1

AI Tinkerers FAQ:  
https://aitinkerers.org/p/ai-tinkerers-faq citeturn958080view2

AI Tinkerers Lisbon:  
https://lisbon.aitinkerers.org/?tab=community citeturn477040view5

MLOps Community 2.0 / Linux Foundation transition:  
https://home.mlops.community/public/blogs/mlops-community-20 citeturn477040view2

Latent Space About:  
https://latent.space/about/ citeturn924627view2

AI Engineer World's Fair 2026:  
https://ai.engineer/worldsfair/2026 citeturn924627view3

Cerebral Valley / Weave hackathon:  
https://cerebralvalley.ai/e/weave-hacks-3-self-improving-agents-hackathon-with-weights-and-biases-7014fe80 citeturn924627view4

Hugging Face Builders:  
https://huggingface.co/hf-builders citeturn924627view5

Hugging Face Series C announcement:  
https://huggingface.co/blog/series-c citeturn166714view9

LangChain community:  
https://www.langchain.com/community citeturn924627view6

LangChain Series C announcement, 2026:  
https://www.langchain.com/blog/series-c citeturn166714view7

LlamaIndex events:  
https://www.llamaindex.ai/events citeturn924627view7

AICamp:  
https://www.aicamp.ai/ citeturn477040view0

Machine Learning Tokyo / MLT:  
https://www.mlt.ai/ citeturn958080view4

Weights & Biases Fully Connected SF 2026:  
https://wandb.ai/site/resources/events/fully-connected-san-francisco-2026/ citeturn924627view9

Weights & Biases 2023 funding announcement:  
https://site.wandb.ai/press-release/weights-biases-raises-50-million-round-led-by-daniel-gross-and-nat-friedman-announces-wb-prompts/ citeturn166714view10

AI Builders network / Berlin event description:  
https://luma.com/ber-jan19 citeturn924627view11

buildersklub Berlin:  
https://buildersklub.com/ citeturn958080view5

AI Demo Nights London:  
https://aidemonights.ajt.dev/ citeturn972140view4

Unblock AI Lisbon sponsors/economics:  
https://unblockai.pt/sponsors/ citeturn958080view6

Embrace:AI Lisbon:  
https://embrace-ai.org/index.html citeturn972140view5

AI Builders Zürich:  
https://luma.com/zurich-ai citeturn477040view1

ETH AI Club:  
https://www.ethaiclub.org/ citeturn958080view7

ELLIS Sites NeurIPS Fest 2026:  
https://ellis.eu/events/ellis-sites-neurips-fest-2026 citeturn972140view7

AISEA:  
https://luma.com/ai-sea citeturn972140view0

Agentic Builders Collective, Singapore:  
https://www.agenticbuilders.sg/ citeturn958080view8

Airtribe Bengaluru GenAI programme:  
https://airtribe.live/genai-bootcamp-blr citeturn972140view2

KHIPU 2027 prospectus / KHIPUx:  
https://khipu.ai/wp-content/uploads/2026/10/KHIPU_2027_Prospectus.pdf citeturn972140view3

Station F / Mistral AI ecosystem:  
https://stationf.co/news/mistral-ai citeturn972140view6

SurrealDB Agents in Production:  
https://surrealdb.com/events/agents-in-production citeturn477040view4

AI Community Days sponsorship pricing:  
https://aicommunitydays.ai/sponsors citeturn477040view7

Ship AI sponsorship pricing:  
https://www.shipai.club/programs/zero-to-launch/hackathon/sponsor citeturn477040view8

San Francisco venue reference:  
https://www.tagvenue.com/us/hire/convention-venues/san-francisco citeturn166714view4

Paris venue reference:  
https://eventflare.io/venues/paris citeturn166714view5

Paris corporate catering reference, June 2026:  
https://www.lecrin-traiteur.fr/en/journal/budget-traiteur-entreprise-paris citeturn477040view6

Lisbon meeting-room pricing:  
https://fundacaocidadedelisboa.pt/en/meeting-rooms-lisbon/ citeturn166714view6

**Bottom line:** do not spend 2027 trying to become “AI Tinkerers, but ours”. Use the existing generic communities as distribution and recruiting surfaces. Build the narrower category they do not structurally own: **a reproducible agent-failure and eval community whose output feeds an open runtime-integrity benchmark**. Lisbon is the lowest-cost place to prove it; Paris is the best periodic credibility amplifier; Berlin is an expansion market only after the event generates a reliable stream of technical artefacts. Monetise underwriting and technical work, not belonging.

## Sources (safe_urls/citations from ChatGPT metadata)
- https://ai.engineer/worldsfair/2026
- https://aicommunitydays.ai/sponsors
- https://aidemonights.ajt.dev/
- https://airtribe.live/genai-bootcamp-blr
- https://aitinkerers.org/p/ai-tinkerers-faq
- https://buildersklub.com/
- https://cerebralvalley.ai/e/weave-hacks-3-self-improving-agents-hackathon-with-weights-and-biases-7014fe80
- https://ellis.eu/events/ellis-sites-neurips-fest-2026
- https://embrace-ai.org/index.html
- https://eventflare.io/venues/paris
- https://fundacaocidadedelisboa.pt/en/meeting-rooms-lisbon/
- https://halifax.aitinkerers.org/presskit?brand=global
- https://home.mlops.community/public/blogs/mlops-community-20
- https://huggingface.co/blog/series-c
- https://huggingface.co/hf-builders
- https://khipu.ai/wp-content/uploads/2026/10/KHIPU_2027_Prospectus.pdf#page=12
- https://latent.space/about/
- https://lisbon.aitinkerers.org/?tab=community
- https://luma.com/ai-sea
- https://luma.com/ber-jan19
- https://luma.com/zurich-ai
- https://site.wandb.ai/press-release/weights-biases-raises-50-million-round-led-by-daniel-gross-and-nat-friedman-announces-wb-prompts/
- https://stationf.co/news/mistral-ai
- https://surrealdb.com/events/agents-in-production
- https://unblockai.pt/sponsors/
- https://wandb.ai/site/resources/events/fully-connected-san-francisco-2026/?aad=BAhJIlN7InR5cGUiOiJjb3Vyc2UiLCJ1cmwiOiJodHRwczovL3dhbmRiLmFpL3NpdGUvY291cnNlcy9hZ2VudHMvIiwiaWQiOjE3MDg4MDk1NX0GOgZFVA%3D%3D--3161bda8b168a4ab19367e678efcf4f60962a6da&e-page-372140d=5
- https://www.agenticbuilders.sg/
- https://www.aicamp.ai/
- https://www.ethaiclub.org/
- https://www.langchain.com/blog/series-c
- https://www.langchain.com/community
- https://www.lecrin-traiteur.fr/en/journal/budget-traiteur-entreprise-paris
- https://www.llamaindex.ai/events
- https://www.mlt.ai/
- https://www.shipai.club/programs/zero-to-launch/hackathon/sponsor
- https://www.tagvenue.com/us/hire/convention-venues/san-francisco