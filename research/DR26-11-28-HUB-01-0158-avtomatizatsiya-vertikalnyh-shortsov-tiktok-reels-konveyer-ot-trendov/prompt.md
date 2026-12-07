# DR26-11-28-HUB-01-0158 — the exact prompt sent to every model

# DR26-11-28-HUB-01-0158 — Автоматизация вертикальных шортсов TikTok/Reels: тренды, сценарий, аватар-голова + слайды, сборка, автопубликация

Research question (answer in English, dense, practical, with source URLs and dates; mark anything unverified as UNVERIFIED; prices as of late 2026):

We want a near-fully AUTOMATED pipeline that produces and publishes vertical short videos (TikTok, Instagram Reels, YouTube Shorts, also LinkedIn/X video) for one person: a senior software engineer who builds AI agents in public (real bugs, failures, wins). We already have: a scriptwriting LLM skill, a Python renderer that turns a shots.json (hook / terminal / big number / screenshot / rule / question beats) into a 1080x1920 mp4 with ASS subtitles via ffmpeg, local Whisper, an RTX 5060 Ti 16GB Windows PC, a Mac Studio M4, self-hosted n8n, paid LLM subscriptions. We do NOT want to build from scratch: find READY tools, APIs, open-source repos and n8n/Make templates we can plug in today. Budget: prefer free/open-source or under $100/month total; flag every paid step.

Decompose into 5 stages. For each stage give: (a) top 3-5 ready tools (SaaS with API, open-source repo with stars and last commit date, n8n template), (b) cost, (c) API/automation access (yes/no, how), (d) quality verdict, (e) recommended pick and why.

1. TREND & STYLE DISCOVERY. How to automatically find trending short-video formats, hooks, sounds and styles on TikTok and Instagram in the "AI / developer / tech" niche. Cover: TikTok Creative Center (trends, hashtags, songs; API or scrapable?), TikTok Research API eligibility, Meta limits, third-party trend data (Apify actors for TikTok/Instagram, Exolyt, Pentos, Trendpop, etc.), how to legally collect top videos' metadata + transcripts and cluster them into reusable "format templates" (hook pattern, beat structure, length, caption style). Which named formats dominate developer/tech shorts in 2025-2026 (talking head + B-roll, green screen over screenshot, split screen, text-on-screen storytelling, screen recording with face-cam bubble, etc.).

2. SCRIPT GENERATION PER FORMAT. Proven prompt frameworks / open-source repos that turn a format template + our real material (logs, screenshots, notes) into a 30-60 s script with timed beats and on-screen text, ideally output as machine-readable edit list (JSON/EDL).

3. TALKING-HEAD VIDEO OF THE REAL PERSON (digital twin / lip-sync), the core question. Compare for a realistic twin of the owner speaking a script in Russian AND English: HeyGen (Avatar IV, API, price per minute), Synthesia, Captions/Mirage, D-ID, Tavus, Hedra, Argil, Akool; open source: LatentSync, MuseTalk, Hallo2/Hallo3, EchoMimic, LivePortrait, SadTalker, Wav2Lip, InfiniteTalk, Sonic and newer. Which open-source ones run on a 16GB RTX 5060 Ti and how fast. Voice cloning: ElevenLabs, Fish Audio, F5-TTS, XTTS, CosyVoice; quality in Russian. AI-content disclosure rules on TikTok/Meta/YouTube (mandatory labels, C2PA). Alternative: owner records 10 min of raw talking head on phone in a batch, AI auto-cuts it (Descript, Captions, Opus Clip, open-source auto-editor): compare effort and audience trust vs avatar.

4. COMPOSITION: HEAD + SLIDES + INFOGRAPHICS + CAPTIONS. Programmatic video stacks: Remotion (licensing), Revideo, Motion Canvas, Shotstack API, Creatomate API, JSON2Video, Plainly; MoviePy/ffmpeg recipes; open-source short-video generators (ShortGPT, MoneyPrinterTurbo, short-video-maker MCP, AI-Youtube-Shorts-Generator, etc.). Layouts: face-cam bubble, split screen, green screen over slide; animated word-level captions; auto B-roll; animated charts from numbers. Which can be driven by an LLM agent via MCP or JSON.

5. PACKAGING & AUTO-PUBLISHING. Official APIs: TikTok Content Posting API (audited vs unaudited app: what is allowed), Instagram Graph API Reels (account requirements), YouTube Data API Shorts quotas, LinkedIn, X. Aggregators with API: Upload-Post, Ayrshare, Blotato, Publer, Buffer, Metricool, Late (getlate.dev), Postiz (open source self-host). Caption/hashtag/cover automation, schedule, cross-posting watermark rules, analytics pull-back for a weekly loop.

FINALLY:
- Propose 2 concrete end-to-end pipelines we can stand up THIS WEEK: (A) cheapest/open-source on our hardware, (B) best quality with minimal paid SaaS. Each as numbered steps with the exact tool per step, the glue (n8n / Python / MCP), cost per video and per month, human touchpoints left.
- 5 real creators/teams who publicly run automated AI short-video pipelines and what results they reported (links).
- Risks: reach penalties for AI content, platform ToS on automation, deepfake rules, account safety.
