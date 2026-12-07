# DR26-11-28-HUB-01-0158 — raw report from grok

> Unedited output of one model. Our reconciled synthesis is the page one level up.

I'll research live sources for each pipeline stage and only cite pages opened in this run.

Official docs and pricing pages are next, then lip-sync models, composition stacks, and publishers.

A. Scope and how to read this

This is a plug-in map for a pipeline you already half-own: an LLM script skill, a Python renderer that turns `shots.json` (hook, terminal, big number, screenshot, rule, question) into a 1080x1920 mp4 with ASS subtitles via ffmpeg, local Whisper, an RTX 5060 Ti 16GB, a Mac Studio M4, self-hosted n8n, and paid LLM subscriptions. The recommendation is to keep that renderer as the composition source of truth and buy or clone only the missing stages.

Prices are what the cited page showed when opened in this run (28 Nov 2026). Where two pages disagree, both numbers are shown. Anything not opened is marked UNVERIFIED. No benchmark opened in this run used an RTX 5060 Ti, so every local speed figure is from another GPU.

B. Stage 1. Trend and style discovery

What is actually official

TikTok Creative Center has no documented public API. A 30 Oct 2026 write-up of the breakage says the old `/creative_radar_api/v1/popular_trend/` paths returned `code: 0, data: null, msg: deprecated` on 27 Oct 2026, the site moved to `ads.tiktok.com/creative/creativeCenter`, and a new unsigned US endpoint (`CreativeCenterGetTopContentsList`) returned 4 videos per call. https://adextract.co/blog/tiktok-creative-center-api and https://dev.to/meng_xipeng_139608bde0640/tiktok-creative-center-trends-changed-how-to-get-this-weeks-trending-tiktoks-with-transcripts-3ell (27 Oct 2026). Logged-out visitors see a short hashtag list. Industry filter and See Analytics (trendline, related videos, audience, region) are described on TikTok’s own help flow as of 18 Nov 2026: https://heymark.ai/en/guides/find-tiktok-trends/

Songs are in conflict. A 7 Oct 2026 check found no songs tab and a redirect of the old song-trends URL: https://outfeed.ai/blog/tiktok-creative-center/. A 6 Nov 2026 guide still describes a songs board and points brands at the Commercial Music Library: https://superdirector.app/how-to/how-to-use-tiktok-creative-center-to-find-trends. Treat “trending sounds inside Creative Center” as unstable. The legal music path that is documented is the Commercial Music Library. bundle.social exposes `GET /api/v1/misc/tiktok/cml/trending-list` (genre plus 1, 7, or 30 day window) and a `song_clip_id` you can attach as `musicSoundId` on a scheduled post. Page last updated July 2026: https://bundle.social/tiktok-music-api

TikTok Research Tools (the old Research API) are not available to you. Eligibility, opened live: academic institutions in the US, EEA, UK, Canada, or Switzerland, or an EU non-profit, or a Brazil academic/non-profit studying youth safety. The work must be non-commercial, funded in the open, ethically reviewed, and approved per project. A developer account is not enough. https://developers.tiktok.com/products/research-api/ (opened this run). The codebook (updated 10 Sep 2026) includes public video likes, comments, voice-to-text, subtitles, create time, and duration for public 18+ creators, which would be the clean transcript source, and commercial use is out. https://developers.tiktok.com/docs/en/research-api-codebook and https://developers.tiktok.com/docs/en/about-research-api (updated 26 Nov 2026).

Meta has no equivalent public “Reels trends API” that this run could open. Instagram professional accounts can publish and read their own insights (stage 5). Hashtag Search exists in the Instagram Platform nav, but that reference was not opened here, so its limits are UNVERIFIED.

Ready tools

| Tool | Cost seen this run | API | Verdict |
|---|---|---|---|
| Creative Center in a browser, plus Commercial Music Library | Free | No official trends API. CML list via bundle.social | Best legal weekly habit. Songs tab is unreliable. |
| Apify clockworks TikTok Scraper | About $3.70 / $3.00 / $2.30 / $1.70 per 1,000 results on Free / Starter ($19) / Scale ($199) / Business ($999), read 24 Nov 2026 from Apify’s actor API. ~403k users, 4.75 rating. https://use-apify.com/docs/best-apify-actors/best-tiktok-scrapers | Yes, Apify API, schedule from n8n | Best cheap metadata pull (caption, plays, sound id, hashtags). Scraping is against TikTok’s terms. See risks. |
| Apify apidojo TikTok scraper | From $0.30 / 1,000 posts on the store card, 15 Nov 2026. https://apify.com/socialcrawler/tiktok-scraper/pricing | Yes | Cheaper rows, less battle-tested than clockworks. |
| Apify Instagram (nologin and official) | nologin posts/reels about $0.73 / 1,000 on Starter, $0.52 on Business, 16 Nov 2026. https://apify.com/nologin/instagram-scraper Official actor about $2.30 / 1,000 on Starter in that same comparison. | Yes | Good for a named niche (hashtag or account), not a true “trending Reels” census. A dedicated trending-reels actor at $0.67 / 1,000 had 2 users. https://apify.com/socialdataapi/instagram-trending-reels-scraper/pricing |
| SocQ / SocialTap Creative Center wrappers | SocQ 0.5 credits/result, page dated 12 Nov 2026. https://socq.ai/apis/tiktok-creative-center/trending-hashtags SocialTap `GET /v1/tiktok/trending_hashtags` with industry `tech_and_electronics` among others. https://socialtap.dev/docs/reference/tiktok/trending_hashtags/index.md | Yes | Thin wrappers over Creative Center. Useful, not a system of record. Dollar price of a SocQ credit was not on the page. |
| Exolyt | Secondary pages disagree. RottenWiFi and The Geeks Club, both citing exolyt.com/pricing on 15 Oct 2026: free = 1 account, 1 hashtag, 7-day history. Essentials 1,085 PLN/month (912.50 PLN annual). Advanced 2,600 PLN/month. https://rottenwifi.com/services/exolyt/pricing/ A Russian roundup on 27 Nov 2026 says Essentials $400/month or $330 annual. https://niksolov.ru/services/exolyt A May 2026 list saying “from $49” looks stale. https://scavio.dev/best/best-tiktok-hashtag-analytics-apis-2026 | API claimed by a Nov 2026 comparison, not opened on Exolyt’s own docs. https://virlo.ai/compare/exolyt-vs-pentos | Over budget. TikTok only. Skip. |
| Pentos, Trendpop | Pentos: “custom” in that Virlo page, “from $49” on the stale Scavio page. Trendpop’s current price was not opened. UNVERIFIED. | Pentos API: no, per Virlo | Skip. |

How to turn videos into format templates without stealing them

Pull metadata only: duration, caption, hashtag set, sound name, on-screen text if the caption or burned-in OCR is public, view and like counts, posting hour. Cluster with the LLM you already pay for into a small JSON schema: `hook_pattern`, `beat_count`, `duration_s`, `face_layout` (none, bubble, split, green-screen), `caption_style`, `proof_type` (terminal, number, screenshot). Do not download and re-upload other people’s pixels. Transcripts of other people’s audio are the legally sharp edge. The Research Tools voice-to-text field is the clean route and you cannot get it. A practical substitute is to transcribe only your own posts and any clip you have a license for, and to store other people’s structure as hand labels, not as copied scripts.

Named formats in developer and tech shorts

No census with percentages was opened. A 20 Nov 2026 SaaS short-form guide names the repeatable faceless formats: a 6 to 15 second screen-recorded result with one line of text, a tip slideshow, a text story over b-roll, and a voiceover on footage. https://sendhour.com/blog/faceless-short-form-videos-for-apps. The layouts you already render (talking-head plus terminal, big number, screenshot, rule, question) match what that guide treats as the software niche. Green-screen over a screenshot, split screen, and a face-cam bubble are widespread creator habits. This run did not open a 2025 to 2026 study that ranks them for “AI agents” specifically. Treat dominance order as UNVERIFIED.

Pick

Apify clockworks (or apidojo if the row price holds) on the free $5 credit, scheduled from n8n once a week, filtered to 10 to 20 accounts and hashtags you name (`#buildinpublic`, tool names, “AI agent”). Store JSON. Cluster with your LLM into 5 format templates. Spend 20 minutes in Creative Center for the hashtags the scraper will miss. Do not buy Exolyt. Do not apply for Research Tools.

C. Stage 2. Script per format

Ready pieces

| Tool | What it emits | Cost | API | Verdict |
|---|---|---|---|---|
| Your existing script skill plus `shots.json` | Timed beats your renderer already understands | LLM subscription you have | Yes, it is your code | The schema to keep. Do not adopt a second edit list. |
| MoneyPrinterTurbo, harry0703/MoneyPrinterTurbo | Topic to script, stock footage, TTS, Whisper subs, 1080p, 9:16. WebUI, REST API, CLI. MIT. 146k stars on the GitHub page opened this run. Release v1.3.11 on 23 Nov 2026. https://github.com/harry0703/MoneyPrinterTurbo and https://releasealert.dev/github/harry0703/MoneyPrinterTurbo | Free, plus your LLM and a stock API (Pexels) | Yes | Strong faceless stock pipeline. Wrong picture for “real bugs, real terminal.” Use it as a reference pipeline, not as the product. |
| gyoridavid/short-video-maker | MCP plus REST, Remotion, Pexels, TikTok/Reels/Shorts. MIT. 937 stars. Last activity page entries are May to June 2025. Package version 1.3.4. https://github.com/gyoridavid/short-video-maker/activity and https://github.com/gyoridavid/short-video-maker/blob/main/package.json | Free | Yes, MCP | Stale. Do not build on it. |
| Remotion agent skills | React compositions an agent can edit | Free at your team size. See stage 4 | Local | Useful later if a beat becomes a React component. Not a script format. |

ShortGPT star count and last commit were not opened. UNVERIFIED.

A format template that models can fill

One prompt, one JSON object, no prose around it. Fields that matched your renderer: `format_id`, `duration_s` (30 to 60), `language` (`ru` or `en`), `hook` (spoken plus on-screen, under 8 words), `beats[]` with `t0`, `t1`, `kind` (`hook`, `terminal`, `big_number`, `screenshot`, `rule`, `question`), `say`, `on_screen`, `asset` (path to a log, png, or number). Source block pasted above the prompt: the real log line, the real error, the real metric. Rule in the prompt: if a number is not in the source block, the beat is omitted. That is the whole framework. Hook-story-offer and similar named copy formulas were not needed to specify this, and no open-source repo opened here beats a schema your renderer already consumes.

Pick

Keep the skill. Add a format library of about 8 JSON templates mined in stage 1. Validate with a 30-line Python check (duration sums, every number appears in the source, hook is first). MoneyPrinterTurbo is the fallback only when a post is deliberately faceless stock.

D. Stage 3. Talking head of the real person

Paid twins, prices opened or closely cited

HeyGen, public pricing page opened this run: Free, Creator $29/month for 600 credits, Pro $49/month for 1,000 credits, Business $149/month for 1,500 credits with n8n, Make, Zapier, and HubSpot listed. Creator includes a custom video avatar, your likeness and voice, 1080p, watermark off, 175 languages. Pro adds Avatar 6 Pro and one professional voice clone. https://www.heygen.com/pricing. The page links API prices to a logged-in modal (`https://app.heygen.com/developers/api?modal=pricing`). That rate card was not public.

API figures that were opened disagree, and the product names have moved:

- Enterprise docs: 1 credit = $0.50. Avatar IV photo, digital twin, and studio are 0.1 credits/second, which is $0.05/second or $3.00/minute. Avatar III digital twin is 0.0167 credits/second, about $0.50/minute. https://developers.heygen.com/docs/enterprise-pricing
- Avatar IV is `POST https://api.heygen.com/v3/videos`, async, poll `GET /v3/videos/{id}`, engines include photo, digital twin, and an arbitrary image. https://developers.heygen.com/avatar-iv (10 Nov 2026)
- HeyGen’s own 3 Nov 2026 blog: presenter video from $0.60/minute on an Avatar III twin, $4.83 on Avatar IV, $7.20 on Avatar V. https://www.heygen.com/blog/best-ai-video-generation-apis
- Resellers: AI/ML API $0.0385/second ($2.31/minute) checked 12 Nov 2026. https://aimlapi.com/models/heygen-avatar-iv. Replicate $0.075/second ($4.50/minute) as of 17 Nov 2026. https://models.litellm.ai/models/avatar-iv. Segmind about $0.125/second. https://www.segmind.com/models/heygen-avatar-iv/pricing
- An older help article (API Pro $99 for 100 credits, “about 16.7 minutes of Avatar IV”) does not match the Nov 2026 public plan names. https://help.heygen.com/en/articles/11269603-new-feature-alert-heygen-avatar-iv-is-here and https://help.heygen.com/en/articles/10060327-new-heygen-api-plans. Treat it as stale.

The public page no longer sells “Avatar IV” as the plan headline. It sells Avatar 6 Turbo, Avatar 6 Pro, and Avatar Lipsync. Credit-to-minute on those engines was not on the page. A 45 second Avatar IV clip is about $2.25 at the enterprise $3/minute math and about $3.60 at the blog’s $4.83/minute. How many such minutes 600 Creator credits buy is UNVERIFIED on the current engines.

Synthesia, secondary capture of the pricing page on 27 Nov 2026: Starter $19/month ($14 yearly), Pro $89 ($59 yearly), Team $99 ($79 yearly). Pro lists 5 personal avatars. A Studio Express-1 custom avatar add-on was $1,000/year. https://www.consultantsinabox.com/synthesia-consulting/synthesia-pricing and https://www.consultantsinabox.com/synthesia-consulting/synthesia-ai-avatars. The API page opened in search is interactive avatars at $0.10 to $0.20/minute and dubbing at $0.40 to $0.80/minute, not a rendered short. https://www.synthesia.io/api-pricing. Wrong shape for a daily engineer short. Slow and corporate.

Hedra Character-3 API, cited from Hedra’s pages on 23 Nov 2026: $0.025/second at 540p, $0.05 at 720p ($3/minute), $0.0625 at 1080p ($3.75/minute), prepaid, clip up to 10 minutes. Play plans from $20/month in a 10 Nov 2026 review. https://www.stork.ai/blog/hedra-alternatives-lip-sync and https://aivideovault.com/reviews/hedra/. This is one photo plus audio. It is not a filmed twin. Fine for a test, weak for trust.

D-ID, two secondary reads that do not match: PulseSignal on 27 Nov 2026, Lite about $5.90/month ($4.70 annual) with on the order of 10 minutes, Pro $29 or $16 annual with about 15 minutes. https://getpulsesignal.com/pricing/d-id. A September 2026 API table: Build $18/month for 64 credits and about 16 minutes of offline video. https://www.spatius.ai/blog/d-id-pricing-2026/. Photo avatars, watermark on trial. Not the quality pick.

Tavus is a live conversational replica, not a batch short. Developer plans verified 4 Nov 2026 against their pricing page: Starter $22 (60 CVI minutes), Builder $59 (175, overage $0.35/minute), Growth $397 (1,300, overage $0.31). https://www.spatius.ai/blog/tavus-pricing-2026/. Skip unless you want a live clone on a site.

Argil API docs: 160 credits/minute of video, 20 credits/minute of voice, 20 royalty per video only for Argil’s own avatars, 10 to 20 per B-roll. Your own trained avatar skips royalty. ElevenLabs can be linked to skip voice credits. https://docs.argil.ai/resources/api-pricings. A 15 Oct 2026 read of argil.ai/pricing put an entry tier near $50 and a 30 second own-clone near $2.25. https://ugcgen.ai/argil-ai-pricing. Built for ad UGC. Usable, another bill.

Akool, secondary, checked 18 to 21 Nov 2026: Starter $12/seat, Pro $30, Pro Max $59 is where the API starts, Business $249. Streaming avatar is the priced API unit, not a clear offline short rate. https://www.lifeinside.io/ai-avatar-tools/akool-pricing and https://getpulsesignal.com/pricing/akool.

Captions / Mirage: a 10 Nov 2026 review says Captions Basic from $9.99/month in the app. The vendor pricing page was not opened. Mirage API price is UNVERIFIED.

Open source on 16GB

| Model | Fit on 16GB | Speed evidence opened | License and quality | Pick? |
|---|---|---|---|---|
| MuseTalk 1.5 | Yes. Peak about 7.5 GiB FP16 on an RTX 4090, 7 Oct 2026, for a 3.64 s 512px clip. https://musetalkai.com/gpu-requirements/ | Median about 27 s on that 4090, about 30 s on an RTX 3090 for a 3.6 s clip (15 Oct 2026). https://musetalkai.com/musetalk-vs-latentsync/. Roughly 8x slower than realtime on a 3090. 5060 Ti speed UNVERIFIED. README also claims an 8 s clip in about 5 minutes on a 4GB laptop GPU in FP16. https://cloudgpu.app/guides/how-to-run-musetalk-on-a-cloud-gpu | MIT code and commercial weights per a July 2026 engine matrix. https://plexusone.github.io/omniavatar-core/specs/local-render/engine-landscape/. Lip-syncs a 256 face region on video you already filmed. English, Chinese, Japanese named on a model-card summary. Russian lip-sync UNVERIFIED. | Yes. This is the local engine. |
| LatentSync 1.6 | No. Author guide says 18GB minimum for 1.6. A 3090 run sampled 17,394 MiB. https://musetalkai.com/musetalk-vs-latentsync/ and https://ltx.io/blog/open-source-lip-sync-models (4 Nov 2026) | About 81 s for a 3.7 s clip on a 3090. Apache-2.0. GitHub 6.3k stars, 1.6 released 11 Jun 2025. https://github.com/bytedance/LatentSync | Sharper than MuseTalk, does not fit. | 1.5 is the 8GB variant. Quality step down. Only if you refuse MuseTalk. |
| SadTalker | Yes. About 3.2 to 4.7GB at 256px, about 8.5 to 10GB at 512px plus GFPGAN, measured on T4, 3090, 4090, and a 3060. https://sadtalker.ai/sadtalker-system-requirements (updated 25 Nov 2026) | 28 s for a short clip at 256px on a 4090, 119 s at 512 plus enhancer. CPU is unusable. | Photo plus audio. Looks like a talking photo. Apache code, some bundled non-commercial pieces called out in the engine matrix. | Demo only. |
| LivePortrait | Yes. About 4.5GB on a 3060. https://sadtalker.ai/open-source-digital-human (24 Nov 2026) | Expression transfer from a driving video, not “script audio to mouth” by itself. | MIT code. InsightFace weights called non-commercial in that same matrix. | Use only to steal head motion onto a plate, with a commercial face detector swapped in. |
| Hallo2 / Hallo3 | Tight or no. A secondary page says Hallo wants 16GB+ and is much slower per second than SadTalker. https://sadtalker.ai/sadtalker-vs-liveportrait | Not measured here. | Cinematic, too slow for a daily short on 16GB. | No. |
| InfiniteTalk | Claimed. A 18 Apr 2026 write-up says 8GB at 360p to 480p quantized, 12GB+ for 720p, Apache-2.0, long video, about 1.6k stars at that date. https://devpress.csdn.net/v1/article/detail/160287404 | Current stars, last commit, and 5060 Ti speed UNVERIFIED. | Worth a weekend test after MuseTalk, not as the week-1 engine. | Later. |
| EchoMimic, Sonic | VRAM and dates not opened. UNVERIFIED. | | | Do not plan on them this week. |
| Wav2Lip | Runs small. | Fast and famous. | Non-commercial weights (LRS2) per the engine matrix. | Do not ship. |

Voice, Russian and English

ElevenLabs, prices read 15 to 16 Nov 2026: free 10,000 credits, no clone. Starter $6/month, 30,000 credits, instant clone, commercial license. Creator from $22 (one page said $11 for the first month) for a professional clone. API about $0.08 / 1,000 characters on the flagship and $0.04 on Turbo. Russian IP was redirected to “Access restricted” on 16 Nov 2026. https://tproger.ru/articles/nejroseti-dlya-klonirovaniya-golosa-v-2026-godu-ceny-i-dostup-iz and https://techstackups.com/comparisons/fish-audio-vs-elevenlabs/ and https://haass.io/blog/elevenlabs-vs-fish-audio. A blind arena in Nov 2026 had Eleven v4 at the top. A separate Aug 2026 bench ranked Eleven v3 poorly. Do not treat “best” as settled. Russian likeness versus English was not in those tests.

Fish Audio: free 8,000 credits, public clones, non-commercial. Plus $15/month. API about $15 per million UTF-8 bytes on S2.1 Pro. One listener test preferred Fish for clone likeness and ElevenLabs for clean delivery and for numbers. https://techstackups.com/comparisons/fish-audio-vs-elevenlabs/. Russian quality UNVERIFIED.

CosyVoice 3 (Fun-CosyVoice), README opened: nine languages explicitly including Russian and English, zero-shot clone, local. https://github.com/QwenAudio/CosyVoice/blob/main/README.md. This is the local voice to run. Russian naturalness versus ElevenLabs was not in that README. UNVERIFIED which wins a blind test.

F5-TTS base: Russian is marked unsupported in a multi-engine matrix. https://raw.githubusercontent.com/diodiogod/TTS-Audio-Suite/main/docs/LANGUAGE_SUPPORT.md. A Russian fine-tune exists, `Misha24-10/F5-TTS_RUSSIAN`, trained on 5,000 hours, license CC-BY-NC-4.0. https://huggingface.co/Misha24-10/F5-TTS_RUSSIAN. Good research clone, not a commercial default.

XTTS v2 Russian quality was not opened. UNVERIFIED.

Labels, C2PA, and the law

YouTube, official help opened: you must disclose realistic GenAI that makes a real person appear to say or do something they did not do, alters a real event or place, generates a realistic scene that did not occur, or makes AI music the focus. Set “AI use” to Yes in Studio. A photorealistic label can sit on the player. “Disclosing AI content alone won’t limit a video’s audience or impact its eligibility to earn money.” YouTube also auto-labels its own tools, C2PA metadata, and content its systems detect. Consistent non-disclosure can mean removal or loss of the partner program. https://support.google.com/youtube/answer/14328491. A 27 May 2026 YouTube blog says the Shorts label is an overlay on the video. https://blog.youtube/news-and-events/improving-ai-labels-viewers-creators/

TikTok newsroom, 24 Nov 2026: they say they have labeled over 5 billion AI videos, they adopted C2PA Content Credentials in 2024, and they are rolling out a public checker plus opt-in Likeness Detection. https://newsroom.tiktok.com/TikTok-more-tools-to-provide-clarity-and-control-around-ai-generated-content. Creator-side rules (the in-app “AI-generated content” toggle, an `is_aigc` field on posting APIs, “the label does not change distribution”) come from secondary roundups dated Oct to Nov 2026, not from TikTok’s help page opened here. https://hypefox.app/blog/ai-label-youtube-instagram-tiktok/ and https://join.genhq.io/post/do-you-have-to-label-ai-video-youtube-tiktok-meta. Treat the toggle as required for a realistic twin and confirm the help page before you ship.

Meta’s own newsroom page was not opened. Secondary summaries say Meta may require a label on photorealistic video or realistic AI audio and that it reads metadata signals. https://www.binai.it/en/blog/do-you-have-to-disclose-ai-content. Mark the exact Meta toggle as UNVERIFIED against the primary page.

EU AI Act Article 50 transparency duties apply from 2 Aug 2026. Deployers must clearly label deepfakes. Providers must mark synthetic media in a machine-readable way. Systems already on the market before 2 Aug 2026 get until 2 Dec 2026 for the marking duty. The code of practice is voluntary. The article is not. https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content and https://digital-strategy.ec.europa.eu/en/factpages/quick-facts-transparency-rules-ai-systems (18 Nov 2026) and the Commission press PDF of 10 Jun 2026 https://ec.europa.eu/commission/presscorner/api/files/document/print/en/ip_26_1328/IP_26_1328_EN.pdf. A synthetic face of a real person is the case the article is about. Label it in the video and in the post, in Russian and in English.

Real footage versus a twin

For a channel whose promise is “real bugs,” a consented digital twin still reads as a puppet the moment the mouth is slightly late. The higher-trust path is the one a working app team described on 23 Nov 2026: film a batch, let code cut variants, post the real face. https://x.com/DeaglePc/status/2125096457783161048 (quoting Nicholas Calez). Auto-cut tools: n8n template 22146 wires Opus Clip to Buffer. https://n8n.io/workflows/22146-create-short-social-clips-from-long-videos-with-opus-clip-airtable-cloudinary-and-buffer. Opus Clip and Descript prices were not opened. UNVERIFIED. `auto-editor` star count was not opened. UNVERIFIED. Your ffmpeg renderer plus Whisper timestamps already cuts a recorded plate if the plate is one locked-off take.

Pick

Do not make the twin the default. Record 10 minutes on a phone in one sitting (same shirt, same corner, several hooks). Cut with your renderer. Use MuseTalk only when a line must be replaced without a reshoot, on that real plate, on the 5060 Ti. If you insist on a twin for days you will not film: HeyGen Creator at $29, custom video avatar from footage you record once, HeyGen’s included voice, render inside the plan rather than through the metered API until you know the Avatar 6 credit burn. Label every synthetic face. CosyVoice locally if you want a cloned voice under the real face without ElevenLabs.

E. Stage 4. Head plus slides plus captions

You already have the stack that wins this stage. `shots.json` to ffmpeg to ASS is JSON-driven, free, and on the machine. An LLM agent drives it by writing the JSON. That is the MCP-shaped interface. Do not replace it with a SaaS compositor.

| Tool | Cost opened | Agent control | Verdict |
|---|---|---|---|
| Your renderer | $0 | JSON file | Keep. Face bubble, split, green-screen, terminal, and big number are layout presets in that JSON, not new products. |
| Remotion | Free for an individual or a company of up to 3 people, unlimited commercial use. Above that, Automators is $0.01 per render with a $100/month minimum, Creators $25 per seat per month, Enterprise from $500. Page opened. https://www.remotion.dev/docs/license/pricing | React, CLI, agent skills | Add only for a beat ffmpeg cannot animate cleanly (a chart that draws itself). You qualify for the free license if the company is 3 people or fewer. Confirm on their quiz before you ship a fourth employee. |
| Revideo | MIT, free. About 4.1k stars and npm 0.11.0 in an Oct 2026 roundup. https://snapcn.dev/remotion-alternatives | TypeScript | Remotion-like without the license cliff. Stars not re-counted on GitHub this run. |
| Motion Canvas | MIT, free. About 19k stars, release 3.17.2 in that same roundup. | TypeScript | Programmatic motion. Heavier than a preset. |
| Shotstack | Secondary, Oct 2026: Starter $39/month for 250 minutes, pay-as-you-go $0.20/minute, Volume $0.05/minute at $499. https://renderster.com/blog/shotstack-alternatives and https://snapcn.dev/remotion-alternatives | JSON API | Real API. Burns the $100 budget if volume grows. Redundant next to ffmpeg. |
| Creatomate | Dollar amounts conflict. One Oct 2026 table says Essential $54 for 2,000 credits, about 14 credits per 720p minute. https://renderster.com/blog/shotstack-alternatives. A later scrape of the pricing page hid the dollars. https://rottenwifi.com/services/creatomate/pricing/ | JSON API | Good templates. Skip while your JSON renderer exists. |
| JSON2Video | Secondary: Professional about $49.95 for 200 minutes. https://renderster.com/blog/shotstack-alternatives | JSON API | Same verdict. |
| Plainly | Secondary: Starter $69 for 50 minutes, about $1.38/minute. | After Effects templates via API | Too expensive and the wrong authoring tool. |
| MoneyPrinterTurbo | Free | API | Faceless stock. Not this layout. |
| HyperFrames | Apache-2.0, free, about 69k stars in the Oct 2026 roundup. HeyGen enterprise docs also bill a “HyperFrames” render at 0.1 credits/minute at 1080p30, which is a different hosted product. https://developers.heygen.com/docs/enterprise-pricing | HTML | UNVERIFIED whether the open-source project and HeyGen’s line item are the same code. Do not assume. |

Word-level captions: keep Whisper plus ASS. Animated charts: one Remotion component, or matplotlib to png to your existing “big number” beat. Auto B-roll: Pexels API inside a beat marked `broll`, which MoneyPrinterTurbo already does, if you want it. For this brand, a real screenshot beats stock.

Pick

Renderer stays. Add two ffmpeg layout presets if they are not there yet: face-cam bubble over a slide, and vertical split (face top, terminal bottom). Add Remotion only for the chart beat, under the free license. n8n calls `python render.py shots.json`. No Shotstack, no Creatomate, this month.

F. Stage 5. Package and publish

Official APIs

TikTok Content Posting API, guidelines opened, last updated 4 Aug 2026. https://developers.tiktok.com/docs/en/content-sharing-guidelines

- Unaudited client: posts are private (`SELF_ONLY`). At most 5 users in 24 hours. Those accounts must be private at post time. To go public later, the owner sets the account public and then each post to Everyone.
- Audited and unaudited: a per-creator cap, “typically around 15 posts per day,” shared across all clients, plus a creator cap from your audit estimates.
- Direct Post init is 6 requests per minute per token. Error `unaudited_client_can_only_post_to_private_accounts` blocks a public attempt. https://developers.tiktok.com/docs/content-posting-api/get-started was the wrong page (generic get-started). The direct-post reference in search results matches the guidelines: https://developers.tiktok.com/docs/en/content-posting-api-reference-direct-post (updated 25 Nov 2026).
- The intended-use test is the blocker for a private lab tool. “Not acceptable: a utility tool to help upload contents to the account(s) you or your team manages.” The audit is for a product aimed at a wide audience. A homegrown app that only posts to your account should not pass.
- UX rules fight full automation: the user must pick privacy from a dropdown with no default, turn on comment, duet, and stitch manually, see a preview, and tap a consent line about music. Pull-from-URL requires a domain you have verified.
- Watermarks, logos, and promotional text burned in by the posting app are forbidden and can get the post or the account removed.

So the week-1 TikTok path is an aggregator whose app is already audited, or a draft into the TikTok inbox that you tap through yourself. Building your own audited app is a multi-week project that the guidelines say is the wrong shape.

Instagram, content publishing guide opened, updated 20 Oct 2026. https://developers.facebook.com/docs/instagram-platform/content-publishing

- Professional account (business or creator), the right login product, and `instagram_content_publish` or `instagram_business_content_publish`.
- Reels: `media_type=REELS` and a `video_url` Meta’s servers can fetch, or a resumable upload.
- 100 API-published posts per rolling 24 hours. The carousel section of the same page still says 50. Read `GET /<IG_ID>/content_publishing_limit` and stay far under both.
- Container dies if unpublished for 24 hours. JPEG only for images. No shopping tags, no filters.
- App review is required before a production app posts for a real account. A 5-hashtag in-app cap since Dec 2025 is from a third-party spec checked 4 Nov 2026, not from the Meta page opened here. https://raw.githubusercontent.com/social-media-skills/instagram-skill/main/skills/instagram-skill/references/instagram-specs.md. UNVERIFIED against Meta.

YouTube Data API, quota calculator opened, updated 12 Nov 2026. https://developers.google.com/youtube/data/determine_quota_cost

- No separate Shorts API. `videos.insert` is the upload. Default bucket: 100 inserts per day, 1 per call. `search.list` is a separate 100 per day. Everything else shares 10,000 units. `thumbnails.set` is 50 units. Reset midnight Pacific.
- OAuth of the channel owner. An API key cannot upload.
- A secondary page says that since 3 Nov 2026 a custom thumbnail can be set on a Short, and since 2 Nov 2026 unverified projects are no longer forced to private. https://postgate.studio/blog/youtube-data-api (21 Nov 2026). The quota page does not mention those two changes. Treat them as UNVERIFIED against the revision history.
- AI disclosure is a Studio attribute. Whether `videos.insert` accepts that flag was not in the quota doc. UNVERIFIED. Plan on a human toggle or a later API check.
- One Short a day is nowhere near the quota. Captions are expensive (insert 400 units) if you also upload subtitle tracks. Burn ASS into the picture instead and skip `captions.insert`.

LinkedIn Posts API, Microsoft Learn, versioned page `li-lms-2026-11`, opened. Organic posts can be video. Flow is upload a video to get `urn:li:video:{id}`, then `POST https://api.linkedin.com/rest/posts` with `Linkedin-Version` and `X-Restli-Protocol-Version: 2.0.0`. The sample author is an organization URN. https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api?view=li-lms-2026-11. Personal-profile scope names and daily caps were not on that section. UNVERIFIED. Marketing products need app review. The older UGC Post API still documents video playable streams and is the migration source. https://learn.microsoft.com/en-us/linkedin/compliance/integrations/shares/ugc-post-api?tabs=http

X, not from a first-party pricing page. A developer-forum thread on 27 Oct 2026 says each media upload was billing as an extra PostCreate, so one video post looked like $0.030 rather than the listed $0.015, and staff had not yet confirmed it. https://devcommunity.x.com/t/pay-per-use-please-document-media-upload-billing-follow-up-to-274646/279445. A 29 Oct 2026 write-up citing X’s media docs says API post video is 20 minutes and 8GB on a default account, 125 minutes and 16GB if the posting user is Premium, and that the 140 second / 512MB figure is now the DM limit, not the post limit. https://social-api.ai/blog/x-video-upload-limits-2026. The help-center 140 second cap for free accounts in the composer is a different surface. https://kalen.si/blog/twitter-video-specs (25 Nov 2026). A post with a URL is cited at $0.20. https://opentweet.io/best-api-to-post-to-x (31 Oct 2026). For a 45 second vertical file, the API length is fine. Budget about $0.02 to $0.03 per post until X documents media billing, and put links in the reply or the bio, not in the body, if you care about the URL price.

Aggregators, prices from comparison pages that say they read vendor pricing pages on 21 Oct, 30 Oct, 5 Nov, and 22 Nov 2026. Not re-opened on each vendor’s checkout.

| Aggregator | Entry price cited | TikTok | API | Note |
|---|---|---|---|---|
| Upload-Post | Free: 10 uploads/month, 2 profiles, no TikTok. Basic $24/month or $16 yearly, 5 profiles, TikTok included. https://dev.to/perufitlife/9-social-media-posting-apis-compared-by-price-october-2026-read-from-each-pricing-page-509b and https://www.upload-post.com/ayrshare-vs-zernio-vs-blotato/ | Yes on Basic | Yes, including free tier without TikTok. MCP claimed. | Best small bill if you need TikTok this month. |
| Zernio, formerly Late, getlate.dev redirects | First 2 accounts $0, then $6 each for accounts 3 to 10. https://www.post2all.com/blog/social-media-api-pricing-compared | Yes, per those pages | Yes, MCP | Cheapest if you only connect two networks. X fees passed through. |
| Postiz Cloud | From $29/month for 5 channels in the Oct comparison. Open source self-host is AGPL, same features, you bring Postgres, Redis, Temporal, and you pass each platform’s app review yourself. GitHub README opened via search. https://useharbor.io/blog/open-source-social-media-schedulers-2026 (17 Oct 2026, about 37.3k stars then) | Cloud: their audited app. Self-host: your audit problem returns | Public API, n8n node | Self-host does not escape the TikTok audit. Cloud does. |
| Blotato | Starter $29/month, 20 accounts, 1,250 AI credits. API not in the 7-day trial. | Yes | Yes. n8n template 5338 uses it. https://n8n.io/workflows/5338-generate-ai-viral-videos-with-seedance-and-upload-to-tiktok-youtube-and-instagram | Pays for AI video you do not need. |
| Ayrshare | Premium $149/month for 1 profile. | Yes | Yes, broad | Over the $100 budget before you have made a video. |
| Buffer | Free: 3 channels, 10 scheduled posts per channel. Paid about $5 to $6 per channel. API request caps cited (3,000 / 30 days on free). https://www.hookstudio.ai/blog/best-tiktok-scheduler (25 Nov 2026) | Yes, auto or a reminder | Yes | Fine scheduler. Thin as a video pipeline API. |
| Publer | Free: 3 accounts, 10 posts each. API and MCP on a higher plan, about $10/account in one comparison. | Yes | Business plan | Optional. |
| Metricool | Free: 1 brand, 20 posts/month. Paid from about $20 to $25. | Auto or a notification to finish inside TikTok | Not confirmed as a developer API in the pages opened | Dashboard, not the glue. |

n8n templates that already exist: 5787, Google Drive to Instagram, TikTok, and YouTube via upload-post.com, updated about 8 days before this run. https://n8n.io/workflows/5787-from-google-drive-to-instagram-tiktok-and-youtube-with-ai-descriptions-and-airtable-tracking. 5338, Seedance plus Blotato. 22146, Opus Clip plus Buffer. Native n8n has a YouTube node. TikTok and Instagram in n8n are community nodes or HTTP Request.

Caption, cover, schedule, analytics

Generate the caption in the same JSON as the beats: one line, then 3 to 5 hashtags taken from that week’s Creative Center list, then the AI disclosure sentence. Cover: ffmpeg grabs the frame at 0.5 s, or the “big number” slide, and you upload it as the YouTube thumbnail (`thumbnails.set`, 50 units) and as the Reel cover where the API allows a JPEG. Schedule inside the aggregator or with n8n `Wait`. Pull analytics back: YouTube `videos.list` statistics (1 unit), Instagram media insights on the professional account, TikTok only if the aggregator or the Display API returns them. A weekly n8n job that writes views into a sheet and feeds the winning hook back into the format library is the loop. TikTok’s own analytics scope was not opened. UNVERIFIED which fields an unaudited app can read.

Cross-post watermarks: do not burn a TikTok logo into the master. TikTok forbids the posting app adding one, and Instagram will look recycled. One clean master, four captions.

Pick

YouTube: your own OAuth, `videos.insert`, this week, $0. Instagram and TikTok: Upload-Post Basic at $16 to $24, or Zernio’s two free accounts if the live checkout still includes the networks you need. LinkedIn: Posts API if you already have a Marketing developer app, otherwise the same aggregator. X: direct API at a few cents, or skip until the media-billing thread is answered. Do not file your own TikTok audit for a one-account tool.

G. Two pipelines you can stand up this week

Pipeline A. Cheapest, on the hardware you have

Aim: one real-face short per weekday. Marginal cash about $0 to $24 per month. Per video about $0 of new SaaS if YouTube-only, or under $1 of aggregator fees once TikTok is on a $16 to $24 plan.

1. Trend. n8n, weekly. Apify clockworks on the free credit, 20 hashtags you typed. Plus 15 minutes of Creative Center. Output: `formats.json`.
2. Material. You drop a log snippet and one screenshot into a folder. That is human touch 1.
3. Script. Your LLM skill writes `shots.json` in Russian or English from a format template plus that folder. A Python check rejects invented numbers. Human touch 2: you read the hook and the number. Ten minutes.
4. Face. Once a week you record 10 minutes on a phone, locked off, several lines. Human touch 3. Mac Studio or the Windows box runs Whisper. ffmpeg plus your renderer cuts the takes to the beats. MuseTalk on the 5060 Ti only to fix one bad line, not to invent the face.
5. Voice, if you do not want to speak the line: CosyVoice 3 local, cloned from that same 10 minute take. $0.
6. Compose. Your renderer. Bubble or split. ASS captions from Whisper. No stock unless a beat says `broll`.
7. Labels. Burn a small “AI edit” line if any voice or mouth was synthesized. YouTube “AI use” set to Yes when the face or voice was synthesized. If the face is the real take and the AI only wrote the script and the captions, YouTube’s help says a script and ordinary captions do not need the label. https://support.google.com/youtube/answer/14328491
8. Publish. n8n: YouTube `videos.insert` with OAuth. TikTok and Reels through Upload-Post Basic, or TikTok as a manual share from the phone for $0. Human touch 4 on TikTok if you are not on an audited aggregator: you tap Post.
9. Loop. n8n weekly pulls YouTube statistics into a sheet. The winning `format_id` is marked preferred.

Human touches left: choose the bug, approve the facts, record once a week, tap TikTok if you refused the $16 plan. Everything between is Python and n8n.

Pipeline B. Best picture, still under $100 per month

Aim: the same real-bug shorts, with a HeyGen twin only on days you do not film, and publishing that does not depend on your phone.

1. Stages 1 to 3 of pipeline A stay. The script is still your `shots.json`.
2. Voice. HeyGen’s included clone on Creator, so you do not add ElevenLabs. If Russian likeness fails a blind listen, add Fish Audio Plus at $15 or ElevenLabs Starter at $6 and feed that wav into HeyGen as audio. ElevenLabs from a Russian IP was blocked on 16 Nov 2026. You are in Lisbon and Palo Alto, so test the API from the machine that will run n8n.
3. Face, default: the weekly phone plate, same as A. Face, fallback: HeyGen Creator, $29/month, one custom video avatar trained on a 2 to 5 minute consented recording (their page says custom video avatar is included, duration of the training clip was not on the pricing page). Render in the HeyGen UI or via API only after you have measured credits per second on Avatar 6. Budget the ugly case at about $3 to $5 per minute if the API rate card matches Avatar IV enterprise or the Nov 3 blog. Eight 45 second twins would be about $18 to $30 of API, which blows past “use the plan credits” if the plan does not include them. Measure one clip before you automate.
4. Compose. Download the HeyGen plate (or skip it). Your renderer composites the plate as the bubble over the terminal and the slides. Do not let HeyGen be the editor. The slides are the product.
5. Publish. Upload-Post Basic $16 to $24, or Postiz Cloud at $29 if you want the self-serve calendar more than the lower bill. YouTube still goes direct, because the quota is free and the analytics are first-party. n8n template 5787 is a starting graph if you choose Upload-Post.
6. Label every twin post on YouTube, TikTok, and Instagram, and keep a one-line spoken disclosure in the first or last second. Article 50 is in force.

Cash, if you film most days: Apify $0 to $19, HeyGen $29 only if the twin is actually used, Upload-Post $16 to $24. A month with no twin and YouTube-only is pipeline A. A month with the twin and three networks is about $45 to $72, under $100, before X’s per-post cents. Ayrshare at $149 does not fit.

Per video, filmed path: $0 of HeyGen, a few cents of aggregator. Per video, twin path: UNVERIFIED on current Avatar 6 credits. Plan as if it costs $2 to $4 until you time one render against the credit counter.

Human touches left: the bug, the fact check, the weekly filming or the one-time training video, and a kill switch in n8n so nothing posts while you are asleep unless that day’s JSON passed the number check.

H. People who have published results

Only two write-ups opened in this run gave audience or revenue numbers for an automated short pipeline. Three more names are tool builders, not measured channels. Inventing a top-five would be fake.

1. Nicholas Calez, X, 23 Nov 2026, quoted in full in https://x.com/DeaglePc/status/2125096457783161048. He says the app crossed $200k ARR and every dollar came from Instagram trial reels and TikTok. They film a few days, Claude Code plus ffmpeg turns each take into several cuts, and a month of posts goes out while they build the product. A Chinese paraphrase on that same post says $40k a month. $200k ARR is about $17k a month, so the $40k line does not match the ARR line. Use his ARR sentence, not the paraphrase.
2. Jiyao Weng, Medium, 3 Mar 2026. https://medium.com/@j.y.weng/how-i-built-an-automation-platform-that-produced-360-short-videos-4-3m-e5a4892ac5b5. About 360 educational shorts in a year, body text 4.3 million views and 200,000 likes. The headline says 4.5 million. He used GPT, Whisper, MoviePy, ffmpeg, and browser automation because he said TikTok and Instagram had no creator upload API he could use. That API claim is outdated relative to the 2026 posting docs above. The view counts are his report, not an independent audit.
3. Harry (harry0703), MoneyPrinterTurbo. The public result is the repo, 146k stars and v1.3.11 on 23 Nov 2026, not a channel’s views. https://github.com/harry0703/MoneyPrinterTurbo
4. Nevo David, Postiz. Indie Hackers, 16 Nov 2026, says the scheduler passed $400k MRR. That is revenue of a posting tool, not views of an AI short channel. https://www.indiehackers.com/post/numbers/an-open-source-social-media-scheduler-has-passed-400k-mrr-its-founder-says-oP6Ojv6lcrtLTEBWbl9h
5. A fifth creator with a public, sourced view count for a developer-niche automated twin pipeline was not found in this run. Faceless-channel income figures in a 13 Jun 2026 ffmpeg blog (“$2k to $10k a month,” Creator Fund “$0.02 to $0.04 per 1,000 views”) are the author’s estimates, not a named account. https://www.ffmpeg-micro.com/blog/build-faceless-tiktok-channel-pipeline

I. Risks

Reach. YouTube’s own help says the AI label alone does not cut the audience or monetization. TikTok’s “label does not affect distribution” line is from secondary pages, not from a TikTok help URL opened here. A realistic unlabeled twin is the thing that draws penalties: YouTube lists removal and partner-program suspension for people who keep failing to disclose. There is no opened study that says “AI developer shorts get a fixed percent less reach in 2026.” Treat reach-penalty folklore as UNVERIFIED, and treat non-disclosure penalties as real.

Platform automation rules. TikTok’s content sharing guidelines forbid a private uploader for your own accounts, forbid unaudited public posts, forbid app watermarks, and require a human privacy choice with no default. An n8n flow that silent-posts public TikTok through your own unaudited app will fail or will post private. Aggregators exist because they passed that audit. Scraping Creative Center or TikTok HTML is outside the Research Tools terms and outside normal developer terms. Apify works in practice and can still get a scraper account, or yours, limited. Prefer metadata you can see while logged in as yourself, at a human pace, for the niche list.

Deepfakes and likeness. A twin of you, with your consent, posted by you, labeled, is the allowed case. A twin of anyone else is not. EU Article 50 requires a clear deepfake label from 2 Aug 2026. TikTok is shipping likeness detection so other people can flag an unauthorized face. Keep the training video, the consent, and the label next to the render in the same folder as `shots.json`.

Account safety. Do not run browser macros that type into TikTok Studio. Jiyao’s 2026 article did that because the API was missing. The API exists now, and UI automation is how accounts get flagged. Stay under the rough 15 TikTok posts per day, under Instagram’s 100, and far under YouTube’s 100. One a day is the safe cadence. Do not put a TikTok watermark on the file you also send to Reels. Do not put client logs, secrets, or another person’s face in the screenshot beat. Commercial music only from the Commercial Music Library or from audio you generated yourself.

Trust. The audience for “real bugs” will forgive a rough phone take and will not forgive a glossy mouth that says a bug you did not hit. The twin is the fallback for empty weeks, not the brand.

J. What this run did not pin down

Opened and used above: TikTok Research Tools product page, TikTok content sharing guidelines, Instagram content publishing, YouTube quota calculator, YouTube GenAI disclosure help, YouTube’s 27 May 2026 label blog, TikTok’s 24 Nov 2026 AI newsroom post, EU Article 50 pages and the 10 Jun 2026 press PDF, HeyGen public pricing, HeyGen enterprise credit math, HeyGen Avatar IV API doc, Remotion license pricing, LinkedIn Posts API, LatentSync GitHub, MoneyPrinterTurbo GitHub, CosyVoice README, F5 Russian model card, the MuseTalk VRAM tests, the Calez thread, the Weng article.

Not opened, so do not treat as locked: HeyGen’s logged-in API price modal and the Avatar 6 credits-per-second rate, Captions/Mirage price, Trendpop price, Pentos’s own pricing page, Exolyt’s own pricing page (secondaries conflict), Meta’s AI-label newsroom, TikTok’s creator help page for the AI toggle, X’s official pricing page for media uploads, personal LinkedIn video scopes, Opus Clip and Descript prices, EchoMimic and Sonic VRAM, any RTX 5060 Ti timing, and a fifth named creator with audited view counts.
