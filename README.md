# ✨ Awesome Muse AI Skills

> 58 agent skills actually installed in a real daily-driver **Muse AI** setup — audited 2026-12-23, honestly counted, with a curated starter setup up front so you don't have to evaluate all 58.

If you run an AI agent (Muse, Claude Code, or any agent that supports skill packs), start with the **Starter Setup** below (~20 skills by role). The full catalog underneath lists every skill installed locally, including niche and deprecated/legacy ones (marked ⚠️). Skills we are watching but have **not** installed or verified live in their own clearly-labelled section at the end — no "verified working" claim is made for those.

⭐ **Star this repo** if it saves you an evening — and star the skill repos too, so their authors keep building.


---

## 🚀 Starter Setup — install these first

Don't install 58 skills. Install the row for your role; add from the full catalog only when a real task needs it. (Two more — `voicestudio` and `threeui` — join this list once their pending fixes land; see catalog.)

### 🧰 Core — every agent setup

| Skill | Why | Install |
|---|---|---|
| [agent-reach](https://github.com/Panniantong/Agent-Reach) | Internet reading layer: web pages, YouTube subtitles, GitHub, RSS — zero API fees | `git clone https://github.com/Panniantong/Agent-Reach.git` |
| [humanizer](https://github.com/blader/humanizer) | Kills AI-writing tells so outward text reads human | `git clone https://github.com/blader/humanizer.git` |
| spec-driven-coding 🛠️ *custom* | Spec-first workflow with honest UNVERIFIED ship gates | custom skill — adapt the pattern |
| [security-audit](https://github.com/cloudflare/security-audit-skill) | 6-phase security audit with adversarially verified findings | `git clone https://github.com/cloudflare/security-audit-skill.git` |
| supply-chain-risk-auditor 🛠️ *custom* | Vet packages/skills before installing them | custom skill — adapt the pattern |
| [playwright-cli](https://github.com/microsoft/playwright-cli) | Token-efficient browser automation & testing | `git clone https://github.com/microsoft/playwright-cli.git` |

### 🎬 Video creator

| Skill | Why | Install |
|---|---|---|
| [cinetic](https://github.com/Leonxlnx/cinetic) | Default motion/render engine — script, animate, score, export, editable code | `git clone https://github.com/Leonxlnx/cinetic.git` |
| [video-use](https://github.com/browser-use/video-use) | Edit video by conversation: cut, grade, captions | `git clone https://github.com/browser-use/video-use.git` |
| [title-formulas](https://theoardley.orderly-oak.workers.dev/) | 3 title formulas that got new channels millions of views | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) |
| [science-shorts-studio](https://theoardley.orderly-oak.workers.dev/) | Sourced, animated science Shorts rendered locally | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) |
| [riddle-studio](https://theoardley.orderly-oak.workers.dev/) | Riddle Shorts with code-proven single answers | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) |

### 💻 Developer / app builder

| Skill | Why | Install |
|---|---|---|
| [android-skills](https://github.com/android/skills) | Official Google Android skills (Compose, CameraX, on-device AI…) | `git clone https://github.com/android/skills.git` |
| [gemini-live-api-dev](https://github.com/google-gemini/gemini-skills) | Real-time voice/video apps on the Gemini Live API | `git clone https://github.com/google-gemini/gemini-skills.git` (skill at `skills/gemini-live-api-dev/`) |
| differential-security-review 🛠️ *custom* | Security-check every diff, not just the codebase | custom skill — adapt the pattern |
| [prompt-motion-web-design](https://prompt-motion.com) 🛠️ *custom* | Motion-first website design upgrades, no generic templates | custom skill — patterns from prompt-motion.com |
| project_visual_identity 🛠️ *local* | Every project gets its own palette/type/layout identity | local workflow skill — no public repo yet |

### 💼 Job hunter / freelancer

| Skill | Why | Install |
|---|---|---|
| [ai-job-search](https://github.com/MadsLorentzen/ai-job-search) | Portal scraping, fit-ranked shortlists, tailored CVs, tracking | `git clone https://github.com/MadsLorentzen/ai-job-search.git` |
| apply_sweep_checkpointing 🛠️ *local* | Multi-employer application sweeps, checkpointed, no blind re-applies | local workflow skill — no public repo yet |
| outward_identity_discipline 🛠️ *local* | Outward writing first-person as you, identity-checked | local workflow skill — no public repo yet |
| copywriting-conversion 🛠️ *custom* | Landing/pitch copy that converts, honest claims only | custom skill — adapt the pattern |

---

## 📦 Full Catalog (58 installed skills)

Everything below is installed locally in the setup this list is curated from. ⚠️ marks deprecated/legacy skills kept for reference — new installs should prefer their replacements.

### 🎬 Video & Animation

| Skill | What it does for you | Install |
|---|---|---|
| ai-video-director 🛠️ *custom* | Directs cinematic AI video like a film director — camera language, shot lists, character consistency, captions & branding | custom skill, no public upstream yet — adapt the pattern |
| [animated-short-film](https://github.com/sonlovinbot/Muse-animated-short-film) | End-to-end animated short film pipeline: character sheets → story bible → keyframes → per-scene prompts → voiceover → ffmpeg assembly | `git clone https://github.com/sonlovinbot/Muse-animated-short-film.git` |
| [hyperframes](https://github.com/heygen-com/hyperframes) | ⚠️ *superseded by cinetic for new work — fallback only, removal pending 25 Dec 2026 review.* Deterministic MP4 video from HTML/CSS animations — lyric videos, explainers, motion graphics, captioned clips | `git clone https://github.com/Leonxlnx/cinetic.git` |
| [cinetic](https://github.com/Leonxlnx/cinetic) | Motion-design films for coding agents (MIT): brief a launch, feature demo, product update or explainer — Cinetic Studio helps script, animate, cut to music and check the export, and you get the film *and* the editable code (Remotion kit) | `git clone https://github.com/Leonxlnx/cinetic.git` |
| [video-use](https://github.com/browser-use/video-use) | Edit video by *conversation*: "cut the filler words, grade it warm, burn subtitles" — transcribe → cut → grade → captions | `git clone https://github.com/browser-use/video-use.git` |
| [story-animator](https://github.com/deenukhan/story-animator) | One line → finished narrated 2D animated story film (MP4, 16:9/9:16/4:5): story written by the agent, ElevenLabs narration, every frame drawn in code as SVG in Remotion — no AI image or video generation | `git clone https://github.com/deenukhan/story-animator.git` (skill lives at `skills/story-animator/`) |
| [science-shorts-studio](https://theoardley.orderly-oak.workers.dev/) | 45–80 s animated science Short in the flat-vector explainer style: every fact sourced first, scenes drawn in SVG and rendered frame-by-frame in headless Chrome on the CPU, free local voice-over, synthesized music, 1080×1920 master + 7:8 X cut | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/science-shorts-studio/`) |
| [riddle-studio](https://theoardley.orderly-oak.workers.dev/) | 45–60 s animated riddle Short in a painted storybook style: invents a brand-new logic riddle, proves with code it has exactly one answer, animates it with public-domain characters, countdown + step-by-step reveal | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/riddle-studio/`) |
| [story-video-studio](https://theoardley.orderly-oak.workers.dev/) | Second-person survival thriller with stickmen in 3D sets — 60–90 s vertical Shorts with a twist ending people argue about in the comments | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/story-video-studio/`) |
| [stickman-whatif-studio](https://theoardley.orderly-oak.workers.dev/) | Stick-figure history Shorts: flat cartoon people in 3D sets, 55–66 s, one true story told fast | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/stickman-whatif-studio/`) |
| [whatif-3d-studio](https://theoardley.orderly-oak.workers.dev/) | "How a hole in your yard becomes ___" 3D explainer Shorts, 60–75 s, everyday thing built step by step in cross-section | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/whatif-3d-studio/`) |
| [explainer-reel-studio](https://theoardley.orderly-oak.workers.dev/) | Lecture-style explainer reels with a talking cartoon teacher, 45–60 s, last frame matches the first so the reel loops | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/explainer-reel-studio/`) |
| [history-i-guess](https://theoardley.orderly-oak.workers.dev/) | Fast, deadpan "history of anything, i guess" videos on a spinning globe, every fact sourced first, CPU-rendered 1080×1920 + 7:8 X cut | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/history-i-guess/`) |
| [perfect-loop](https://theoardley.orderly-oak.workers.dev/) | 7-second Shorts where the last frame flows into the first, so they replay forever | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/perfect-loop/`) |
| [two-figures-one-job](https://theoardley.orderly-oak.workers.dev/) | ⚠️ *deprecated/legacy — superseded by the stickman studios.* Two stick figures do the same job side by side. One finishes. | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/two-figures-one-job/`) |
| [old-problem-short](https://theoardley.orderly-oak.workers.dev/) | A finished Short on why an everyday thing used to fail, as a glossy 3D desk model on a small stage | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/old-problem-short/`) |
| [stick-figure-stories](https://theoardley.orderly-oak.workers.dev/) | ⚠️ *deprecated/legacy — superseded by stickman-whatif-studio / story-video-studio.* A 27-second stick figure story Short, drawn in code from one prompt | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/stick-figure-stories/`) |
| [title-formulas](https://theoardley.orderly-oak.workers.dev/) | 3 title formulas that got new channels millions of views — YouTube titles | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/title-formulas/`) |
| [ad-or-real](https://theoardley.orderly-oak.workers.dev/) | Tells real YouTube views from paid ad reach | Free from [Theo Ardley's skills page](https://theoardley.orderly-oak.workers.dev/) (follow-gated; install as `custom-skills/ad-or-real/`) |
| [open-creator](https://github.com/krillinai/OpenCreator) (~14k ⭐) | ⚠️ *deprecated/legacy — overlaps local-dub + voicestudio; external dependency.* Translate + dub any video into 120+ languages (Whisper transcription, bilingual SRT, TTS dubbing), render 9:16 vertical or 16:9 horizontal versions, generate covers — 7 skills driving the KrillinAI Go CLI (needs Go + pnpm build and LLM/TTS provider keys) | `git clone https://github.com/krillinai/OpenCreator.git` (skills live at `skills/`, install as `custom-skills/open-creator/`) |
| local-dub 🛠️ *local* | Dub a finished video into another language using only local, keyless voices — per-line VoiceStudio TTS (Aria / Grounded Cup), slot-fit timing checks, ffmpeg mix + mux, loudness-verified to −16 LUFS, no API keys or cloud TTS | local workflow skill — no public repo yet |
| media-revision-delivery 🛠️ *local* | Delivery discipline for revised media: versioned filenames, numeric loudness verification, verify-the-exact-file before shipping — no stale-cache or clipping surprises | local workflow skill — no public repo yet |
> 🎵 **Lyric-video family (legacy variants):** the four rows below are one skill family with different look presets — pink Spotify card, night-glow, red rap, glass-to-neon. They are being merged into a single parameterized lyric-video skill; treat them as look presets, not four separate installs.

| [pink-spotify-clip-lyrics](https://aanshai.vercel.app/skills) 🛠️ *custom* | ⚠️ *legacy look preset (see lyric family note above).* Poetic 16:9 lyric video in the pink Spotify-card style: tilted pink lyrics card, motion graphics per line, emotional clips softly behind the words, word-timed to the voice | custom skill, no public upstream yet — adapted from @aansh.ai's free skills page |
| [night-glow-lyrics](https://aanshai.vercel.app/skills) 🛠️ *custom* | ⚠️ *legacy look preset (see lyric family note above).* Night-blue glowing emotional lyric video: glowing white serif lyrics over dreamy clips, styles that shift with the music, last line dissolving into light | custom skill, no public upstream yet — adapted from @aansh.ai's free skills page |
| [red-rap-lyrics](https://aanshai.vercel.app/skills) 🛠️ *custom* | ⚠️ *legacy look preset (see lyric family note above).* Fast red rap lyric video in 4 looks: red glass lyrics card, neon words on a rainy street, particle portrait of the rapper, 3D word tower, ending on a DAMN! slam | custom skill, no public upstream yet — adapted from @aansh.ai's free skills page |
| [glass-to-neon-lyrics](https://aanshai.vercel.app/skills) 🛠️ *custom* | ⚠️ *legacy look preset (see lyric family note above).* Emotional 16:9 lyric video that changes mood with the song: red glass card that shatters, full-screen clips, fire burning inside giant letters, pink neon rain ending | custom skill, no public upstream yet — adapted from @aansh.ai's free skills page |

### 🎙️ Voice & Audio

| Skill | What it does for you | Install |
|---|---|---|
| [voicestudio](https://github.com/debpalash/VoiceStudio) | Voice cloning & design, video dubbing, dictation, transcription, audiobooks (646 languages) via local backend | `git clone https://github.com/debpalash/VoiceStudio.git` |
| [gemini-live-api-dev](https://github.com/google-gemini/gemini-skills) | Official Google skill for real-time bidirectional audio/video apps on the Gemini Live API — Live Interactions (WebRTC/WebSocket), ephemeral auth tokens, VAD, async tools, live translation & transcription, legacy-model migration (Apache-2.0) | `git clone https://github.com/google-gemini/gemini-skills.git` (skill lives at `skills/gemini-live-api-dev/`) |
| phone-call 🛠️ *custom* | Place a real phone call in India and bring back what they said: an AI voice agent dials, asks up to five short questions in Hindi or English, and returns a summary, answers and full transcript — paid stack or open-source stack (local LLM/STT/TTS + self-hosted LiveKit) | custom skill, no public upstream yet — adapt the pattern |

### 🌐 Web, 3D & Diagrams

| Skill | What it does for you | Install |
|---|---|---|
| [scroll-craft](https://github.com/nateherkai/scroll-craft) | Premium scroll-driven landing pages — cinematic camera journeys, not generic templates | `git clone https://github.com/nateherkai/scroll-craft.git` |
| [threeui](https://github.com/MengTo/threeui) | 50+ production Three.js components: shader heroes, particle systems, glass cards, 3D scenes | `git clone https://github.com/MengTo/threeui.git` |
| [prompt-motion-web-design](https://prompt-motion.com) 🛠️ *custom* | Website design upgrade from Prompt Motion patterns: five-section motion briefs (inputs/direction/structure/build/gotchas/start), one signature moment, one typeface + ≤3 colours, named camera moves only, springs/physics over linear tweens, frame-per-shot check before render | custom skill, no public upstream yet — patterns adapted from prompt-motion.com, honest reuse (motion structure only, never another creator's brand/copy/assets) |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | 45 diagram types — architecture, sequence, ER models, flowcharts, Sankey, Wardley maps — as polished, branded HTML/SVG/PNG | `git clone https://github.com/cathrynlavery/diagram-design.git` |
| [emilkowalski-skills](https://github.com/emilkowalski/skills) | 15 design-engineering skills by Emil Kowalski — UI polish, animation craft, prototyping, and the invisible details that make software feel right instead of generic | `npx skills@latest add emilkowalski/skills` |
| [anatomy-isometric](https://github.com/wheresryan22/anatomy) | Explains a technical idea by *building* it as a working isometric machine in SVG/WebGL — dial gauges, plotters, arcade cabinets — every number from a live model | `git clone https://github.com/wheresryan22/anatomy.git` (installs into `custom-skills/anatomy-isometric/`) |
| [add-kage-landing-page](https://threeui.com/landing-pages/kage.html) 🛠️ *custom* | ⚠️ *deprecated/legacy — single-project recipe, not a general skill.* Build the Kage temple landing page from its verified authored source — full HTML + DOM/CSS + Three.js renderer, interactions and assets, hash-checked byte-for-byte instead of reconstructing the visual from screenshots | custom skill, no public upstream yet — source pattern from ThreeUI (MIT) |
| web-asset-generator 🛠️ *custom* | Favicons, app icons and OG/social images done to spec: SVG + ICO/PNG sizes, apple-touch and maskable manifest icons, adaptive Android icon layers, 1200×630 OG image legible at thumbnail size — exported from a vector master, dimensions verified | custom skill, no public upstream yet — adapt the pattern |
| project_visual_identity 🛠️ *local* | Give every website, dashboard or portfolio its own visual identity: palette, typeface and layout chosen from the project itself — never a component library's house style or the last project's look — with a banned-colour list and a side-by-side check against your recent projects before presenting | local workflow skill — no public repo yet |

### 💻 Engineering

| Skill | What it does for you | Install |
|---|---|---|
| [playwright-cli](https://github.com/microsoft/playwright-cli) | Token-efficient browser automation & testing from the CLI | `git clone https://github.com/microsoft/playwright-cli.git` |
| [reverse_engineer_anything](https://github.com/morluto/rea) | Decompile APKs, Electron apps, .NET assemblies, firmware — explain how *shipped* software actually works | `git clone https://github.com/morluto/rea.git` |
| [android-skills](https://github.com/android/skills) | Official Google Android skills: Compose, CameraX, on-device AI, Play billing, security — 30 modules | `git clone https://github.com/android/skills.git` |
| [security-audit](https://github.com/cloudflare/security-audit-skill) (~40k ⭐) | Turn your coding agent into a security auditor: 6-phase recon→hunt→validate→report workflow, isolated hunter agents, adversarial verification of every finding, machine-readable findings ledger | `git clone https://github.com/cloudflare/security-audit-skill.git` |
| [graphify](https://github.com/Graphify-Labs/graphify) (~135k ⭐) | Turn any codebase into a queryable knowledge graph: local deterministic AST parsing, every edge tagged EXTRACTED or INFERRED, no vector store, 0 LLM credits for code maps — ask questions instead of grepping | `git clone https://github.com/Graphify-Labs/graphify.git` (CLI: `uv tool install graphifyy`) |
| spec-driven-coding 🛠️ *custom* | Spec-first coding workflow: one-page checkable spec → small verifiable steps → build the smallest slice → test like a senior → debug from evidence → ship gate with honest UNVERIFIED labels | custom skill, no public upstream yet — adapt the pattern |
| differential-security-review 🛠️ *custom* | Security-check every code change, not just the whole codebase: trust boundaries, sharp edges, insecure defaults, secrets, variant analysis for sibling bugs, and a false-positive check before any finding is reported | custom skill, no public upstream yet — adapt the pattern |
| supply-chain-risk-auditor 🛠️ *custom* | Flag risky npm/PyPI/Gradle packages and external skills *before* installing: typosquat and publisher checks, install-script inspection, known-CVE lookup, pinned versions with lockfiles, safety scan before first run | custom skill, no public upstream yet — adapt the pattern |
| device_build_delivery_gate 🛠️ *local* | Gate phone/device app builds on the real user journey: written checklist from the user's exact first actions, each item proven two different ways, baseline regressions checked, and anything the build environment cannot prove labelled UNVERIFIED in the delivery message | local workflow skill — no public repo yet |
| skill_shootout_evaluation 🛠️ *local* | Compare a new skill or engine against the installed one peak-vs-peak on the same 2–3 briefs (typical, harder/edge, real-work model), scored on quality, correctness, speed, resources, cost, reliability and editability — install only a clear winner, retire the loser only with the user's confirmation | local workflow skill — no public repo yet |

### 🌍 Research & Internet

| Skill | What it does for you | Install |
|---|---|---|
| [agent-reach](https://github.com/Panniantong/Agent-Reach) (~100k ⭐) | Internet reading layer: any web page, YouTube subtitles, GitHub repos, RSS — one CLI, zero API fees | `git clone https://github.com/Panniantong/Agent-Reach.git` |

### 💼 Career

| Skill | What it does for you | Install |
|---|---|---|
| [ai-job-search](https://github.com/MadsLorentzen/ai-job-search) (~50k ⭐) | Automate the job hunt: portal scraping, fit-ranked shortlists, tailored CVs & cover letters, interview prep, outcome tracking | `git clone https://github.com/MadsLorentzen/ai-job-search.git` |
| apply_sweep_checkpointing 🛠️ *local* | Work a multi-employer application sweep one employer at a time: finish each employer's outcome and checkpoint it (fields filled, result, blocker) before opening the next — stop cleanly on user-only blocks, never re-apply blind | local workflow skill — no public repo yet |

### ✍️ Writing

| Skill | What it does for you | Install |
|---|---|---|
| [humanizer](https://github.com/blader/humanizer) | Rewrites AI-sounding prose so it reads human — kills the tells (no "delve", no not-X-but-Y contrasts) | `git clone https://github.com/blader/humanizer.git` |
| outward_identity_discipline 🛠️ *local* | Every outward message goes out in first person as *you* — no mention of any assistant, agent, or AI — with a pre-send identity check and a platform-automation-rules check before disclosing how the work was done | local workflow skill — no public repo yet |

### 📣 Marketing & Growth

| Skill | What it does for you | Install |
|---|---|---|
| copywriting-conversion 🛠️ *custom* | Landing-page and pitch copy that converts: concrete-outcome hook headline, problem → solution with real proof, clear offer, objection-handling FAQ, one specific CTA per section — honest claims only, no fake scarcity | custom skill, no public upstream yet — adapt the pattern |
| seo-audit-ai-seo 🛠️ *custom* | SEO audit with a fix-first plan plus AI-search citation readiness: indexability, on-page structure, Core Web Vitals, truthful structured data, local-listing consistency, and clear factual answers AI search can cite — no ranking promises | custom skill, no public upstream yet — adapt the pattern |

### 📱 Social & Publishing

| Skill | What it does for you | Install |
|---|---|---|
| social_publishing_studio_uploads 🛠️ *local* | Corrects browser-based YouTube Studio uploads when the file picker stalls or approval is pending: one bounded retry, then a Content-tab recheck and a manual handoff package instead of blind retries or duplicate uploads | local workflow skill — no public repo yet (amends the social-publishing skill) |
| verified_delivery_reporting 🛠️ *local* | Verify delivery before reporting success: confirms the publish schedule is enabled with its next run, the exact file is in place, and the live post or authoritative send record matches entry-by-entry — so a built file or a worker claim is never announced as delivered | local workflow skill — no public repo yet |
| messaging_delegated_full_permission 🛠️ *local* | Delegated messaging under an explicit full-permission grant: confirm the terms (person, channel, goal, price cap, closing) once, then send routine in-terms replies and follow-ups without re-asking — questions reserved for a genuine change like a counter above the cap | local workflow skill — no public repo yet (amends the messaging skill) |

> 🛠️ **ai-video-director** is a custom skill built for this setup (no public upstream yet) — included here as a pattern you can adapt: directing + producing AI video with phone apps as the generation backend.

---

## 🔭 On the Radar — not yet installed or verified

These look promising but are **not installed** in this setup and have **not** been verified working here. They are listed for tracking only — evaluate before relying on them.

| Skill | What it claims to do | Install |
|---|---|---|
| [openfilm](https://github.com/openfilm/openfilm) | Turn any coding agent into a video agent: it writes the film as animated web pages (`film.html` + `window.film` `frame(t)` contract), a local Studio editor lets you change anything by hand, then export MP4/GIF/stems or Premiere/Final Cut timelines | `git clone https://github.com/openfilm/openfilm.git` |
| [ai-video-editor](https://github.com/MartinDelophy/ai-video-editor) | Local-first browser AI video editor + agent skill: CapCut-style multi-track timeline with local AI captions, voiceover, music & repair, reversible declarative edits, deterministic offline export | `git clone https://github.com/MartinDelophy/ai-video-editor.git` |
| [hallmark](https://github.com/Nutlope/hallmark) (~32k ⭐) | Anti-AI-slop design skill: 48 material themes, a hard floor against AI-generated tells (no purple-blue gradients, no card-in-card, no invented metrics), browser lint (`sloplint`) plus redesign/audit verbs for existing pages | `git clone https://github.com/Nutlope/hallmark.git` (skill lives at `skills/hallmark/`) |
| [agent-skills](https://github.com/addyosmani/agent-skills) | 25 production-grade engineering workflows: spec-driven dev, TDD, code review, debugging, security hardening, CI/CD, ADRs | `git clone https://github.com/addyosmani/agent-skills.git` |
| [headroom](https://github.com/headroomlabs-ai/headroom) | Context compression layer for agents — squeezes tool outputs, logs, RAG chunks & conversation history to a fraction of the tokens. Same answers, lower cost, runs locally | `git clone https://github.com/headroomlabs-ai/headroom.git` |
| [mattpocock-skills](https://github.com/mattpocock/skills) (~300k ⭐) | Matt Pocock's daily-driver skill pack: clarifying-question loops before coding, spec→implementation, TDD, retrospectives, codebase wayfinding, plus writing docs agents actually follow | `git clone https://github.com/mattpocock/skills.git` |
| [ponytail](https://github.com/DietrichGebert/ponytail) (~174k ⭐) | Lazy senior-dev mode for any coding task: the smallest change that fully solves it — YAGNI, reuse before inventing, never cut validation/security/error handling, plus `/ponytail-review` and `/ponytail-audit` rituals | `git clone https://github.com/DietrichGebert/ponytail.git` |
| [openshell](https://github.com/NVIDIA/OpenShell) (~19k ⭐) | Safe private runtime for autonomous agents: kernel-enforced sandboxes, declared file/syscall/network policies, credential brokering, formally verified policy changes — plus agent skills for CLI, policy authoring & debugging | `git clone https://github.com/NVIDIA/OpenShell.git` |
| [paperclip](https://github.com/paperclipai/paperclip) (~100k ⭐) | 9 skills for running agent teams: heartbeat tasks, boards, hiring agents, plan→tasks, AgentMail, Slack | `git clone https://github.com/paperclipai/paperclip.git` |

---

## ⚡ Installation

```bash
# 1. Open your agent's skills folder (Muse shown here)
cd ~/workspace/custom-skills/

# 2. Clone any skill from the tables above, e.g:
git clone https://github.com/Leonxlnx/cinetic.git

# 3. Done. Your agent discovers it automatically —
#    just describe the task: "make a lyric video for this song"
```

**Requirements some skills have** (called out honestly):
- `voicestudio` needs its backend running on your own machine (it isn't a self-contained tool).
- `paperclip` (on the radar, not installed) is inert without a running Paperclip server.
- `ai-video-director` generates clips on your phone (Higgsfield/Kling/Hailuo) — the skill directs & assembles.

---

## 🔥 Before vs After

| Task | ❌ Before (no skills) | ✅ After (skills installed) |
|---|---|---|
| Editing a video | Wrestling ffmpeg flags or Premiere timelines for an hour | *"Cut the filler words, warm up the grade, burn subtitles"* — done |
| Landing page | Generic AI-template look, card grids | Cinematic scroll-driven 3D journey |
| Website showcase | Static screenshots or a plain screen recording | One continuous camera fly-over with a named signature moment, springs not tweens, frame-per-shot check |
| Voiceover | Robotic TTS everyone recognizes | Cloned / emotive voice, dubbed video |
| Research | Copy-pasting 10 articles by hand | One command pulls pages + YouTube subtitles + GitHub code |
| LinkedIn post | Obviously AI-written, zero engagement | Humanizer pass — reads like you wrote it |
| Animated short film | Months of animation work | Character sheets → keyframes → VO → assembled film |
| Animated story video | Hiring an animator or wrestling keyframes | One line → narrated 2D animated MP4, every frame drawn in code |
| Lyric / explainer video | After Effects learning curve | HTML/CSS animation → deterministic MP4 |
| Lyric video (song + lyrics) | Hunting templates or hand-keyframing every word | Four ready styles — pink Spotify card, night-blue glow, red rap in 4 looks, red glass → pink neon — every word force-aligned to the voice |
| Android bug | Docs spelunking for an hour | Official Google skill answers with the right API |
| Shipping code | Cowboy commits, hope-driven | Spec → tests → review → ADR pipeline |
| Job hunt | 50 tabs, spreadsheets, burnout | Scraped, fit-ranked, tailored, tracked |
| Closed-source app | Guessing how a feature works | Decompile it and read the actual logic |
| Architecture diagram | Whiteboard photo or default Mermaid boxes | Editorial, branded diagram in 45 types, export-ready |
| Technical explainer graphic | Generic stock illustration, static and vague | Working isometric "machine" figure — animated, every number from a live model |
| Video for a non-Hindi audience | Re-record everything or skip those viewers | Translate + dub into 120+ languages, bilingual subtitles, 9:16 render from the same video |
| Dubbing with no API keys | Keyed cloud TTS or a blocked Edge TTS stage | Local keyless dub — per-line VoiceStudio voices, slot-fit timing, ffmpeg mix, loudness-verified to −16 LUFS |
| Security review of a build | Grep-and-hope, findings with no evidence trail | Agent runs a 6-phase audit — coverage ledger, isolated hunters, each finding adversarially verified before it lands in the report |
| Understanding a big codebase | Grepping files one by one, losing the architecture | Build a knowledge graph once, then query it: "what calls Y?", "trace the data flow", every link labelled as read or inferred |
| Client / platform outreach drafts | Drafts that accidentally reveal an AI is operating the account | Every message written first-person as you with a pre-send identity check — platform automation rules respected before disclosing how work was done |
| Multi-employer application sweep | Juggling employers, losing track of who was applied where, re-applying blind | One employer at a time, each outcome checkpointed before moving on — user-only blocks named, duplicates checked before any re-apply |
| Stalled YouTube Studio upload | Reopening, reclicking and retrying the same file picker, risking a duplicate upload | One bounded retry, then a Content-tab recheck for an existing video/draft and a ready manual-upload package with its exact metadata |
| Announcing a scheduled post or a sent batch | "Built" reported as "posted", worker summaries repeated as sent — schedules sit switched off, batches silently short | Schedule enabled + next run and file in place checked, live post / send record read back entry-by-entry; missing or bounced items named before anything is called sent |
| Science explainer Short | Animating every scene by hand, or settling for a static slideshow with a voiceover | One prompt → 45–80 s flat-vector science Short, every fact sourced first, free local voice, 1080×1920 master |
| Riddle / puzzle Short | Writing a riddle and hoping it has exactly one answer, then animating it by hand | Agent invents a riddle, proves with code it has exactly one answer, animates it with public-domain characters and a countdown reveal |
| Loopable reel | Reels that end with a dead stop | 7-second loops where the last frame flows into the first, so they replay forever |
| Video titles | Titles guessed from gut feel | 3 title formulas that got new channels millions of views |
| Real-time voice assistant | Stitching WebSocket audio, auth and reconnection from scattered docs | Official Gemini Live skill — WebRTC/WebSocket patterns, ephemeral tokens, VAD and tool calling done right |
| Delegated negotiation | Agent asks permission before every routine reply, slowing the deal | Terms confirmed once under a full-permission grant; routine in-terms messages go out, only genuine changes come back to you |
| Shipping a phone app build | "Tests pass" — then it breaks on the real device's lock screen, app chooser or first voice command | Written user-journey checklist, each item proven two ways, baseline checked, unprovable items labelled UNVERIFIED before delivery |
| Reviewing a code change for security | Full-codebase audit once in a while; risky diffs slip through between audits | Every diff checked for trust boundaries, sharp edges, insecure defaults and secrets — sibling bugs hunted, false positives weeded out |
| Installing a new package or skill | `npm install` and hope the maintainer is honest | Identity, install scripts, CVEs and licence checked first; versions pinned, decision logged |
| Landing-page copy | Hype headlines, vague offers, five competing CTAs | Concrete outcome, real proof, objection FAQ, one specific CTA per section |
| Getting found on Google + AI search | Keyword stuffing and ranking promises | Fix-first SEO audit plus citation-ready answers, schema and entity consistency |
| Second project, same look | Every site ships in the component library's house palette — or a repeat of your last project's colours | Identity named from the project first (palette, typeface, layout, banned list), exact component code recoloured to match, result checked side by side against recent projects |
| Motion-design launch film | Identical-design tests / generic templates, or paying for motion design | Cinetic directs, animates, scores and reviews the film in Remotion — script to checked export, with editable code |
| Asking a shop / person by phone | Calling yourself and taking notes, or messaging and waiting | AI voice agent dials in Hindi or English, asks up to five short questions, returns summary + answers + transcript |
| Choosing between two skills/engines | Star counts and hype, or forcing both into identical designs that hide their strengths | Peak-vs-peak shootout on the same 2–3 briefs, scored on quality/correctness/speed/cost — clear winner installed, loser retired only on confirmation |

---

## 🤝 Contributing

Found a skill that deserves a spot? Open a PR with: name, repo link, one-line superpower, install command. Bar is simple — **free, open-source, and genuinely useful in an agent workflow.**

## 📄 License

MIT — do whatever you want with this list.

---
*Curated from a real daily-driver Muse AI setup. If it helped you, a ⭐ is the cheapest thank-you there is.*
