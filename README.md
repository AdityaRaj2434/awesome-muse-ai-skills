# Awesome Muse AI Skills

[![Skills](https://img.shields.io/badge/skills-83-blue)](#skill-catalog) [![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A curated collection of 83 skills for AI assistants such as Muse, Claude, and ChatGPT. A skill is a structured instruction set that teaches an assistant how to perform a specific task reliably — producing video, reviewing code, conducting research, or managing applications. Each entry below has been installed and used in a working setup. The collection is organised so that a new user can adopt a small, relevant subset first and expand only as needed.

## Contents

- [Getting Started](#getting-started)
- [How to Install](#how-to-install)
- [Skill Catalog](#skill-catalog)
- [Legacy](#legacy)
- [On the Radar](#on-the-radar)
- [Contributing](#contributing)
- [License](#license)

## Getting Started

Installing all 83 skills is neither necessary nor advisable. The following 22 skills form a practical starting set, grouped by area of work. Install the group that matches your work; add further skills from the catalog when a specific task requires one.

### General

| Skill | Description | Source / Install |
|---|---|---|
| [agent-reach](https://github.com/Panniantong/Agent-Reach) | Gives an AI assistant read access to web pages, YouTube subtitles, GitHub, and RSS feeds without API fees. | `git clone https://github.com/Panniantong/Agent-Reach.git` |
| `competitor_reverse_engineering` | Tears down a competitor product component by component from lawful public sources, grading each claim as evidence, inference, or unknown. | <details><summary>Copy prompt</summary><pre>Create a skill called competitor-reverse-engineering for tearing down<br>[competitor product] against [your product]. State the limits first: lawful<br>public sources (pages, docs, demos, changelogs, papers, patents, job posts,<br>a supplied artifact) can show behaviour and some components; proprietary<br>training data, internal code and private infrastructure stay unknown —<br>never present extracted internals or bypassed access as a route.<br><br>Build a component checklist before searching: input and wake methods,<br>speech and language handling, models, planning, tools and actions, memory<br>and learning, safety and confirmation gates, latency, offline behaviour,<br>platforms, pricing, data and privacy. Cover training only where a public<br>source states it; mark the rest unknown.<br><br>Label every finding evidence, inference or unknown, with its source and<br>date; a marketing claim is a claim to test, never proof. Keep a leftover<br>list of unsettled components with the exact test or document that would<br>settle each. Compare against [your product] on the same checklist, rank<br>gaps by user impact and build cost, and give a short plain verdict first,<br>then the component detail.</pre></details> |
| [humanizer](https://github.com/blader/humanizer) | Rewrites machine-generated text so that it reads naturally, as if written by a person. | `git clone https://github.com/blader/humanizer.git` |
| [caveman](https://github.com/JuliusBrussee/caveman) | Makes replies brief and answer-first, cutting filler while keeping every technical fact exact. | `git clone https://github.com/JuliusBrussee/caveman.git` |
| `spec-driven-coding` | A specification-first development workflow: plan, implement in small verified steps, test, then release. | <details><summary>Copy prompt</summary><pre>Create a skill called spec-driven-coding, a spec-first workflow I use before<br>building any feature. Steps:<br><br>(1) Spec first — one page: goal, user journey, inputs/outputs, edge cases,<br>non-goals, acceptance tests; no code until the spec is checkable.<br><br>(2) Plan — small verifiable steps, each naming its test/proof; log architecture<br>and security decisions.<br><br>(3) Build the smallest slice that passes one acceptance test; park extras in<br>non-goals.<br><br>(4) Test like a senior — unit tests for logic, journey simulation for UI,<br>regression check against the last working version; verify twice by different<br>methods and label anything unproven UNVERIFIED.<br><br>(5) Debug from evidence — reproduce first, one hypothesis at a time, fix root<br>cause, re-run the whole checklist. Ship gate: acceptance tests pass, limitations<br>listed, never claim a pass I did not check.</pre></details> |
| [security-audit](https://github.com/cloudflare/security-audit-skill) | Configures an AI assistant as a security auditor that verifies each finding before reporting it. | `git clone https://github.com/cloudflare/security-audit-skill.git` |
| `supply-chain-risk-auditor` | Assesses a package or skill for security and supply-chain risk before installation. | <details><summary>Copy prompt</summary><pre>Create a skill called supply-chain-risk-auditor that vets any package, tool or<br>external agent skill before I install it. Checks:<br><br>(1) identity — exact name (typosquat check), publisher, repo, licence, last<br>release, download trend;<br><br>(2) necessity — can the standard library or existing dependencies do it? Prefer<br>fewer, well-known deps;<br><br>(3) install scripts — inspect postinstall/setup hooks; reject opaque binaries,<br>credential/payment requests, or network calls at install time;<br><br>(4) known vulnerabilities for the exact pinned version;<br><br>(5) pin exact versions with a committed lockfile;<br><br>(6) for agent skills, read the instructions and every script before first run —<br>never execute uninspected code. Red flags (stop and report): new package<br>mimicking a popular name, maintainer change plus sudden release, obfuscated<br>code, requests for tokens, disabling security tools. Log the decision, version<br>and scan result.</pre></details> |
| [playwright-cli](https://github.com/microsoft/playwright-cli) | Enables an AI assistant to control a browser for website testing and form completion. | `git clone https://github.com/microsoft/playwright-cli.git` |

### Video Creators

| Skill | Description | Source / Install |
|---|---|---|
| [cinetic](https://github.com/Leonxlnx/cinetic) | Produces polished animated videos for product launches and explainers, with editable source code. | `git clone https://github.com/Leonxlnx/cinetic.git` |
| [video-use](https://github.com/browser-use/video-use) | Edits video through natural-language instructions to an AI assistant. | `git clone https://github.com/browser-use/video-use.git` |
| [title-formulas](https://theoardley.orderly-oak.workers.dev/) | Three established formulas for writing video titles that attract viewers. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [science-shorts-studio](https://theoardley.orderly-oak.workers.dev/) | Produces short animated science videos with fact-checked content. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [riddle-studio](https://theoardley.orderly-oak.workers.dev/) | Produces animated riddle videos constructed to have exactly one correct answer. | [Free download](https://theoardley.orderly-oak.workers.dev/) |

### Developers

| Skill | Description | Source / Install |
|---|---|---|
| [android-skills](https://github.com/android/skills) | Official Android skills from Google, covering UI, camera, on-device AI, and payments. | `git clone https://github.com/android/skills.git` |
| [gemini-live-api-dev](https://github.com/google-gemini/gemini-skills) | Supports building applications with real-time voice interaction. | `git clone https://github.com/google-gemini/gemini-skills.git` |
| `differential-security-review` | Reviews every code change for security issues, rather than auditing the project only periodically. | <details><summary>Copy prompt</summary><pre>Create a skill called differential-security-review that security-checks every<br>code change (diff/PR/commit), not just the whole codebase. For each diff, review<br>what changed plus what it touches:<br><br>(1) trust boundaries — new inputs, endpoints, permissions, file/network access,<br>and who is harmed if abused;<br><br>(2) sharp edges — eval, shell exec, unsafe deserialization, permissive CORS,<br>debug flags, cleartext traffic;<br><br>(3) insecure defaults — default passwords, public storage, verbose errors,<br>disabled TLS checks, over-broad scopes;<br><br>(4) secrets — none in code, logs or commits;<br><br>(5) variant analysis — if one bug pattern is found, search the whole codebase<br>for siblings;<br><br>(6) false-positive check — trace the data flow before reporting;<br><br>(7) regression — auth, validation and rate limits still enforced, tests cover<br>the changed path. Output: findings ranked by severity with file:line evidence,<br>impact and smallest fix, plus what was not checked.</pre></details> |
| [prompt-motion-web-design](https://prompt-motion.com) | Improves website design with considered motion design, avoiding generic template appearance. | <details><summary>Copy prompt</summary><pre>Create a skill called prompt-motion-web-design for upgrading my website/landing<br>page design with motion, so it never looks like a generic template. For each<br>job, first write a five-section motion brief: inputs (brand, audience, content),<br>direction (one signature moment the page builds toward), structure (sections and<br>camera/scroll moves, named specifically — dolly, orbit, rise, dive), build rules<br>(one typeface, at most 3 colours, springs/physics easing instead of linear<br>tweens, one continuous speed curve per glide), and gotchas. Then build it,<br>screenshot frames at each beat, and check motion, focus and text legibility<br>before presenting. Guardrails: borrow motion structure and craft only — never<br>another creator&#x27;s brand, copy or assets; state honestly if a reference<br>effect needs tools I do not have.</pre></details> |
| `project_visual_identity` | Assigns each project a distinct visual identity — colour, typography, and layout — derived from the project itself. | <details><summary>Copy prompt</summary><pre>Create a skill called project-visual-identity: every website, dashboard or<br>portfolio I build gets its own visual identity chosen from the project itself.<br>Before building, name the direction in the brief — palette, typeface, layout<br>idea, and a banned list (colours/looks to avoid) — derived from what the project<br>is and who it serves. Check my recent projects first so the new one does not<br>repeat the last project&#x27;s colours or layout. Component libraries and<br>templates are sources of structure/code only, never of palette: reuse exact code<br>if useful, then recolour and retype it to the project&#x27;s direction. Before<br>presenting, search the build for banned/source-library colours, compare side by<br>side with my most recent project, and state the chosen direction in one line.</pre></details> |

### Job Seekers and Freelancers

| Skill | Description | Source / Install |
|---|---|---|
| [ai-job-search](https://github.com/MadsLorentzen/ai-job-search) | Searches for jobs, ranks them by fit, tailors the CV, and tracks each application. | `git clone https://github.com/MadsLorentzen/ai-job-search.git` |
| `apply_sweep_checkpointing` | Processes applications to multiple employers sequentially, recording the outcome of each. | <details><summary>Copy prompt</summary><pre>Create a skill called apply-sweep-checkpointing for working through job<br>applications to multiple employers. Rules: cover every source I name (listings,<br>company-page and recruiter feed posts), dedupe by employer+role against my<br>tracker before applying. Before opening any application, list the queue and ask<br>me in one bundled message for every user-only input it needs (sign-ins,<br>passwords I must set, personal details) — never guess a required field or reuse<br>placeholder values. Work one employer at a time and checkpoint its outcome<br>(submitted with confirmation seen / blocked with exact blocker / unknown with<br>the check that resolves it) before opening the next. Stop cleanly on user-only<br>blocks and report partial progress. Before any re-apply, verify from my<br>tracker/inbox whether I already submitted — an unknown outcome is never<br>resubmitted blind.</pre></details> |
| `outward_identity_discipline` | Ensures material sent in your name is written in the first person, in plain language. | <details><summary>Copy prompt</summary><pre>Create a skill called outward-identity-discipline for everything sent in my name<br>— proposals, applications, client replies, support emails, form answers. Rules:<br>write in first person as me, [your name], signed with my name; never mention any<br>assistant, agent, AI or automated tool. Sound like me: simple natural words,<br>short plain sentences, a humanising pass before sending that cuts stock phrases<br>and inflated adjectives — while keeping every fact, number and claim exactly as<br>verified; sounding human never licenses inventing experience or skills. Before<br>sending, re-read the draft: it must name no actor other than me and make no<br>claim I have not authorised. Check each platform&#x27;s automation rules before<br>disclosing how work was done, and warn me plainly if a platform bars<br>agent-operated accounts.</pre></details> |
| `copywriting-conversion` | Writes landing-page and pitch copy designed to convert, restricted to verifiable claims. | <details><summary>Copy prompt</summary><pre>Create a skill called copywriting-conversion for landing-page and pitch copy for<br>[your offer/audience]. Structure:<br><br>(1) hook headline — a concrete outcome for a specific audience, no hype words;<br><br>(2) problem, brief agitation, then solution with real proof (demo, sample, true<br>numbers);<br><br>(3) offer clarity — what is included, price/terms I have approved, timeline,<br>guarantee only if true;<br><br>(4) objection-handling FAQ covering price, time, trust and customisation;<br><br>(5) exactly one specific call to action per section. Rules: first person as me<br>in outward copy; honest claims only — evidence over claims, demo work labelled<br>as demo, urgency only when real (no fake scarcity or countdowns); plain words,<br>one idea per line, scannable; match the channel — a DM is not a landing page.</pre></details> |

## How to Install

Skills in this collection are of two kinds.

**Public skills** are installed from their source repository:

```bash
cd ~/workspace/custom-skills/   # your assistant's skills directory
git clone https://github.com/Leonxlnx/cinetic.git
```

The assistant discovers installed skills automatically; no further configuration is required.

**Custom skills** have no public source. For these, the Source / Install column contains a **Copy prompt** control. Expand it, copy the prompt, and give it to your AI assistant, replacing the bracketed placeholders with your own details. The assistant will create an equivalent skill adapted to your setup.

Two notes: `voicestudio` requires its own backend running locally, and some free-download skills require following the steps on their download page before installation.

## Skill Catalog

The full collection, grouped by category. Descriptions state what each skill does; the final column gives the source or, for custom skills, the prompt used to recreate it.

### Video Production

| Skill | Description | Source / Install |
|---|---|---|
| [cinetic](https://github.com/Leonxlnx/cinetic) | Produces polished animated videos for product launches and explainers, with editable source code. | `git clone https://github.com/Leonxlnx/cinetic.git` |
| [video-use](https://github.com/browser-use/video-use) | Edits video through natural-language instructions: removing filler, adding captions, and correcting colour. | `git clone https://github.com/browser-use/video-use.git` |
| [3d-animator-lite](https://github.com/codesiddhant/3d-animator-lite) | Creates a short cinematic 3D animation from a one-sentence brief using code only (three.js and shaders), with no video model or API key; free to use under its own licence, which does not permit redistribution. | `git clone https://github.com/codesiddhant/3d-animator-lite.git` |
| `ai-video-director` | Plans AI-generated video with a shot list, specified camera movement, and consistent characters. | <details><summary>Copy prompt</summary><pre>Create a skill called ai-video-director that directs and produces cinematic AI<br>video for [your channel/project]. Inputs: concept, duration, aspect ratio,<br>characters, and which generation backend I actually have (phone AI-video app,<br>local GPU/ComfyUI, or cloud notebook) — never assume a backend or promise<br>renders I cannot run. Workflow: write a shot list; for each shot write a layered<br>prompt (subject, action, setting, camera move using real terms like<br>dolly-in/orbit/whip-pan, lens, lighting, style) plus a negative prompt and fixed<br>seed for character consistency; generate cheap drafts first, approve, then final<br>renders; assemble with captions and branding; log every generation (prompt,<br>settings, what worked/failed). Output: finished MP4 plus the shot list and<br>generation log. Guardrails: never copy another creator&#x27;s characters, brand<br>or footage; label anything unverified honestly.</pre></details> |
| [animated-short-film](https://github.com/sonlovinbot/Muse-animated-short-film) | Develops a story idea into a complete animated short film, scene by scene. | `git clone https://github.com/sonlovinbot/Muse-animated-short-film.git` |
| [story-animator](https://github.com/deenukhan/story-animator) | Converts a one-line premise into a finished, narrated animated story video. | `git clone https://github.com/deenukhan/story-animator.git` |
| [science-shorts-studio](https://theoardley.orderly-oak.workers.dev/) | Produces short animated science videos with fact-checked content. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [riddle-studio](https://theoardley.orderly-oak.workers.dev/) | Produces animated riddle videos constructed to have exactly one correct answer. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [story-video-studio](https://theoardley.orderly-oak.workers.dev/) | Produces stick-figure thriller Shorts with a concluding twist. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [stickman-whatif-studio](https://theoardley.orderly-oak.workers.dev/) | Produces stick-figure history Shorts that present one verified story concisely. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [whatif-3d-studio](https://theoardley.orderly-oak.workers.dev/) | Produces 3D Shorts showing, step by step, how an everyday object is constructed. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [explainer-reel-studio](https://theoardley.orderly-oak.workers.dev/) | Produces explainer reels presented by an animated teacher, structured to loop seamlessly. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [history-i-guess](https://theoardley.orderly-oak.workers.dev/) | Produces concise, humorous history videos with fact-checked content. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [perfect-loop](https://theoardley.orderly-oak.workers.dev/) | Produces seven-second Shorts that loop without a visible cut. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [old-problem-short](https://theoardley.orderly-oak.workers.dev/) | Produces a Short explaining why an everyday object historically failed. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [title-formulas](https://theoardley.orderly-oak.workers.dev/) | Gives you Three established formulas for writing video titles that attract viewers. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| [ad-or-real](https://theoardley.orderly-oak.workers.dev/) | Assesses whether a YouTube video's view count reflects organic viewing or paid promotion. | [Free download](https://theoardley.orderly-oak.workers.dev/) |
| `local-dub` | Dubs video into another language using local text-to-speech, without API keys. | <details><summary>Copy prompt</summary><pre>Create a skill called local-dub that dubs my finished video into [target<br>language] using only local, keyless text-to-speech plus ffmpeg — no cloud TTS or<br>API keys. Inputs: video file, timed script or subtitles, target language, and my<br>chosen local voice. Workflow: translate/adapt each line to fit its time slot<br>(shorten rather than speed up unnaturally); synthesize one audio file per line,<br>sequentially; measure every line&#x27;s duration and re-do any line that<br>overruns its slot; delay each line to its slot start, mix, normalize loudness to<br>about -16 LUFS with true peak under -2 dB; mux with the original video stream<br>copied. Never mix over the original narration track. Verify duration, resolution<br>and loudness numerically before delivering, and report the numbers.</pre></details> |
| `media_revision_delivery` | Governs delivery of revised video: versioned filenames, verified audio levels, and checks against stale files. | <details><summary>Copy prompt</summary><pre>Create a skill called media-revision-delivery for shipping revised videos/audio<br>without cache or mastering mistakes. Rules: every revision gets a new versioned<br>filename (never overwrite the delivered file) and I name the exact file in my<br>delivery message. Measure loudness numerically (integrated LUFS + true peak)<br>before delivering; fix quiet or clipping masters by rebuilding from clean source<br>tracks, never by boosting a mastered file. Extract stills from the exact<br>delivery file at each beat and inspect them: visuals must literally match what<br>the narration names (objects and counts), exactly one subtitle block unless the<br>design says otherwise, text centred and clear of platform UI zones, and the<br>final 3-5 seconds checked on their own. Classify motion honestly — never present<br>stills-with-narration as animation.</pre></details> |
| `ariitor-cartoon-history-shorts` | Produces 60-90 second vertical cartoon history Shorts drawn entirely in code, with narration, captions, music, and sound effects. | <details><summary>Copy prompt</summary><pre>Create a skill called ariitor-cartoon-history-shorts that makes<br>
60-90 second vertical cartoon history Shorts for [your channel].<br>
<br>
Every frame is drawn by code (JavaScript/canvas) and every sound<br>
is generated locally; use no image or video generator and no<br>
paid API. Style: inked cartoon people with clear acting, painted<br>
2.5D places, warm light with blue shade, blurred backgrounds,<br>
a moving camera, a narrator, yellow captions, music, and synced<br>
sound effects.<br>
<br>
Workflow: check every historical fact from reliable sources and<br>
keep the links; drop anything unconfirmed or label it as legend;<br>
show me the script before drawing. Then cast 3-7 recognisable<br>
original characters, build each shot, render a contact sheet to<br>
check framing, fix problems, and only then render the full film<br>
at 1080x1920 with voice, captions, and sound.<br>
<br>
Guardrails: never copy another creator's characters, scripts,<br>
or shots; state honestly anything you could not verify,<br>
including audio you cannot hear.</pre></details> |
| `ariitor-year-challenge-shorts` | Produces vertical cartoon Shorts about one exercise repeated daily for a month or a year, with progress, seasons, and muscle views drawn in code. | <details><summary>Copy prompt</summary><pre>Create a skill called ariitor-year-challenge-shorts that makes<br>
vertical cartoon Shorts about one simple exercise done every<br>
day for 30 days or a year, for [your channel].<br>
<br>
Everything is drawn by code, with no image or video generator.<br>
Structure: one action and one clear number (for example<br>
[starting number] to [goal number] [exercise]); the hero fails<br>
for the first third, improves visibly, seasons change behind<br>
him, x-ray shots show the muscles working, a poster fills with<br>
crosses, and a comic side character holds up score cards.<br>
<br>
Workflow: write the beats first with seconds and words and show<br>
me that list; check any claim about the body against a reliable<br>
source and say plainly that the hero's numbers are invented;<br>
build one film file, render a still of every shot to check for<br>
covered faces or cut-off limbs, fix, then render the final<br>
1080x1920 MP4 with music and sound.<br>
<br>
Guardrails: the first frame must already show the hook; one idea<br>
per shot; original characters only; label anything unverified.</pre></details> |
| `ariitor-mildlyelsewhere-kit` | Produces cinematic 3D cutaway films in code: an exterior view opens into a cross-section, the camera travels through the interior, then the section closes. | <details><summary>Copy prompt</summary><pre>Create a skill called ariitor-mildlyelsewhere-kit that makes<br>
cinematic 3D cutaway films entirely in code, for [your channel].<br>
<br>
Format: an exterior hero shot of [ship/building/aircraft/other<br>
large subject], an architectural cross-section that opens, a<br>
connected camera journey through the interior spaces, then the<br>
section closes and the film returns to the exterior. Use no AI<br>
video generator and no paid API; render with code (for example<br>
three.js/WebGL or Blender Python) and synthesise sound or use<br>
clearly licensed audio only.<br>
<br>
Workflow: ask me for the subject and the interior spaces to<br>
reveal; never choose the subject for me. Work in phases with an<br>
approval gate at each phase. Keep one floor grid so floors,<br>
walls, and the cut edge align in every shot; model rooms as real<br>
geometry, not flat textures; judge quality from rendered frames,<br>
not from code.<br>
<br>
Guardrails: original fictional designs only; references may teach<br>
composition, light, and camera work but must never supply<br>
material, footage, or music.</pre></details> |
| `ariitor-3d-fern` | Creates a cinematic 3D documentary Short from a story idea, with a timed reveal, editable scene code, and an MP4 export. | <details><summary>Copy prompt</summary><pre>Create a skill called ariitor-3d-fern that creates a cinematic<br>
3D documentary Short from a story idea for [your channel],<br>
or remixes an existing code-rendered 3D scene.<br>
<br>
Plan the film before coding: a routine action, an interruption,<br>
a reaction, and a timed reveal, with timings, camera positions,<br>
and sound cues assigned in advance. Build the setting,<br>
characters, and props in code (for example three.js/WebGL);<br>
write a short voiceover that leaves room for the reveal; keep<br>
the scene editable so colours, exposure, and elements can be<br>
changed and re-exported as an MP4.<br>
<br>
Workflow: confirm the premise with me, build a first version,<br>
render stills to check framing and light, fix problems, then<br>
render the narrated final and verify the file plays.<br>
<br>
Guardrails: verify historical claims for documentary topics;<br>
never present a fictional or synthetic scene as footage of a<br>
real event; use only original or clearly licensed material.</pre></details> |
| `finn-ends` | Produces animated explainer videos with a one-colour doodle hero in a thick-ink comic world, dry second-person narration, and word-timed jokes. | <details><summary>Copy prompt</summary><pre>Create a skill called finn-ends that makes animated explainer<br>
videos for [your channel] in a doodle comic style.<br>
<br>
Style: a one-colour ball-pen doodle hero representing the viewer<br>
inside a thick-ink, halftone comic world; dry second-person<br>
narration; every line staged with its own visual joke; sound<br>
and mix timed to the spoken words. Every picture is drawn in<br>
code, so there are no image or video generators and any shot<br>
can be changed at any time.<br>
<br>
Workflow: idea, fact check, script, voice, word timing, shot<br>
plan, drawing in code, sound, render, and checks. Time every<br>
action from the spoken word it belongs to, never from a guessed<br>
timestamp. Draw stills, look at them yourself, and fix problems<br>
before rendering. Do not give away the answer early in picture,<br>
voice, or chapter names.<br>
<br>
Guardrails: one colour belongs to the hero and nothing else uses<br>
it; original hero, sentences, and jokes only; numbers checked<br>
against sources; ask before installing anything or using a<br>
paid voice, and state the cost first.</pre></details> |
| `now-you-have-to-do-it` | Produces 45-60 second first-person 3D Shorts in which the viewer must suddenly perform an impossible task, using researched real steps. | <details><summary>Copy prompt</summary><pre>Create a skill called now-you-have-to-do-it that makes viral<br>
9:16 first-person 3D Shorts for [your channel], in which the<br>
viewer suddenly has to do something impossible, such as landing<br>
a plane or sailing a boat alone.<br>
<br>
Research the real steps first from reliable sources and drop any<br>
step you cannot confirm; if the real first step is to call for<br>
help, say so. Script: 140-180 words, a hook in the first two<br>
seconds, the obvious guess ruled out, five to seven problem and<br>
move rounds, one move that backfires in the first half, one<br>
unusual true detail near the end, and a calm final line.<br>
<br>
Look and sound: real 3D rendered in code, first-person hands<br>
reaching each control as the narrator names it, cuts timed to<br>
sentences, calm deadpan narration, clear captions, and original<br>
design with no brands. Show me the script and sample stills and<br>
wait for my approval before the full render.<br>
<br>
Guardrails: free tools only unless I approve a paid service;<br>
check hands touch controls, nothing clips, and captions never<br>
cover the hands.</pre></details> |
| `paper-collage-film` | Produces paper-collage explainer films in real 3D paper, with newsprint cut-outs, torn edges, soft shadows, and a camera that moves through the layers. | <details><summary>Copy prompt</summary><pre>Create a skill called paper-collage-film that makes premium<br>
paper-collage explainer films for [your channel], in 16:9 or<br>
9:16, for history, crime, or true-story topics.<br>
<br>
Look: real 3D paper rendered in code (for example three.js) -<br>
halftone newsprint cut-outs with scissor borders, torn edges,<br>
thickness, curl, and soft shadows; one colour hero against<br>
black-and-white newsprint; a camera that dives through holes<br>
and doorways between scenes instead of plain cuts; one-take<br>
voice-over, paper sounds, and quiet music.<br>
<br>
Workflow: choose one visual idea that holds the whole film<br>
together; fact-check every line and keep single-source claims<br>
out of the voice-over; show me the script and wait for approval;<br>
build a short look test first, then the full film; give each<br>
spoken word its picture on that word.<br>
<br>
Guardrails: prefer period photos and front pages from public<br>
archives and check each licence, crediting where required;<br>
generate only what archives cannot provide; invented faces must<br>
belong to nobody; never place a real person somewhere they<br>
were not.</pre></details> |
| `ricksclips-style` | Produces vertical cartoon story Shorts with 2D characters acting inside a detailed inked 3D world, in one continuous camera flight. | <details><summary>Copy prompt</summary><pre>Create a skill called ricksclips-style that makes vertical<br>
cartoon story Shorts for [your channel].<br>
<br>
Style: simple 2D cartoon characters acting inside a detailed<br>
inked 3D world rendered in code (for example three.js in a<br>
headless browser), one continuous camera flight, narration,<br>
and captions. Each story has a person, a trick or loophole,<br>
and a twist: hook, context, escalation, twist, callback, in<br>
about 145-250 words.<br>
<br>
Workflow: write the script, generate a free local voice-over,<br>
time the captions to the words, plan each shot, render stills<br>
and check them before the full render, then encode and check<br>
the finished file. Show me the character design sheet before<br>
building.<br>
<br>
Guardrails: original stories and a new cast for every video;<br>
copy the style only, never another creator's characters,<br>
scripts, shots, or channel identity; free tools only unless I<br>
approve a paid voice and its cost; no publishing without my<br>
approval.</pre></details> |

| [muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) | A prompt-to-final-cut workflow for Muse's built-in video generation, with segment stitching for longer pieces and frame-by-frame verification. | `git clone https://github.com/masonmosen/muse-video-prompt-skill.git` |

### Voice and Audio

| Skill | Description | Source / Install |
|---|---|---|
| [voicestudio](https://github.com/debpalash/VoiceStudio) | Provides voice cloning, video dubbing, audio transcription, and audiobook production. | `git clone https://github.com/debpalash/VoiceStudio.git` |
| [gemini-live-api-dev](https://github.com/google-gemini/gemini-skills) | Supports building real-time voice applications with Google's Gemini Live API. | `git clone https://github.com/google-gemini/gemini-skills.git` |
| `phone-call` | Places a real phone call on your behalf, asks prepared questions, and reports the responses. | <details><summary>Copy prompt</summary><pre>Create a skill called phone-call that places a real phone call for me in [your<br>country] and reports back what was said. Setup: a voice-agent stack I control<br>(paid provider or open-source local LLM/STT/TTS + self-hosted calling), with the<br>API URL and key kept in environment variables or a secret store — never in chat<br>or files. Before dialing: get the number from my contacts or ask me, pick one<br>language for the whole call, write 1-5 short spoken questions (yes/no first when<br>later questions depend on it), show me who will be called and the exact<br>questions, and dial only after my clear yes. Output: call status, a short<br>summary, the answer to each question, and the full transcript. Never invent<br>answers the person did not give.</pre></details> |

### Web Design

| Skill | Description | Source / Install |
|---|---|---|
| [scroll-craft](https://github.com/nateherkai/scroll-craft) | Builds landing pages in which scrolling produces a continuous camera-like journey. | `git clone https://github.com/nateherkai/scroll-craft.git` |
| [threeui](https://github.com/MengTo/threeui) | A library of more than 50 ready-made 3D website components, including animated heroes and glass cards. | `git clone https://github.com/MengTo/threeui.git` |
| [prompt-motion-web-design](https://prompt-motion.com) | Improves website design with considered motion design, avoiding generic template appearance. | <details><summary>Copy prompt</summary><pre>Create a skill called prompt-motion-web-design for upgrading my website/landing<br>page design with motion, so it never looks like a generic template. For each<br>job, first write a five-section motion brief: inputs (brand, audience, content),<br>direction (one signature moment the page builds toward), structure (sections and<br>camera/scroll moves, named specifically — dolly, orbit, rise, dive), build rules<br>(one typeface, at most 3 colours, springs/physics easing instead of linear<br>tweens, one continuous speed curve per glide), and gotchas. Then build it,<br>screenshot frames at each beat, and check motion, focus and text legibility<br>before presenting. Guardrails: borrow motion structure and craft only — never<br>another creator&#x27;s brand, copy or assets; state honestly if a reference<br>effect needs tools I do not have.</pre></details> |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | Produces clean, shareable diagrams: flowcharts, system maps, and timelines. | `git clone https://github.com/cathrynlavery/diagram-design.git` |
| [emilkowalski-skills](https://github.com/emilkowalski/skills) | Fifteen focused skills for interface polish and animation detail. | `npx skills@latest add emilkowalski/skills` |
| [gsap-core](https://github.com/greensock/gsap-skills) | Official GSAP guidance for core web animation: tweens, easing, staggering, and reduced-motion handling. | `git clone https://github.com/greensock/gsap-skills.git` |
| [gsap-scrolltrigger](https://github.com/greensock/gsap-skills) | Official GSAP guidance for scroll-linked animation, including pinning, scrubbing, and parallax. | `git clone https://github.com/greensock/gsap-skills.git` |
| [motion](https://github.com/Prisma-Labs-Dev/skills) | Builds React interface animation with Motion (formerly Framer Motion): gestures, layout transitions, and exit animations. | `git clone https://github.com/Prisma-Labs-Dev/skills.git` |
| [reanimate](https://github.com/NiazMorshed2007/reanimate) | Rebuilds a website section or animation from a reference site, video, or GIF, then verifies the clone frame by frame against the reference. | `git clone https://github.com/NiazMorshed2007/reanimate.git` |
| [ui-animation](https://github.com/mblode/agent-skills) | Builds, reviews, and measures interface motion: springs, gestures, scroll effects, and easing matched from recordings. | `git clone https://github.com/mblode/agent-skills.git` |
| [anatomy-isometric](https://github.com/wheresryan22/anatomy) | Explains complex technical concepts as working animated machine diagrams. | `git clone https://github.com/wheresryan22/anatomy.git` |
| `web-asset-generator` | Generates favicons, app icons, and social-share images at all required sizes. | <details><summary>Copy prompt</summary><pre>Create a skill called web-asset-generator that produces favicons, app icons and<br>social images to spec for [your site/app]. Inputs: brand mark/logo, brand<br>colours and fonts, site/app name. Deliverables: favicon as SVG plus ICO/PNG at<br>16/32/48, apple-touch-icon 180x180, manifest icons 192/512 including a maskable<br>variant; Android adaptive icon foreground/background layers plus 512x512 store<br>listing icon if it is an app; OG/social image 1200x630 with the title readable<br>at thumbnail size and safe margins. Rules: export everything from one vector<br>master and keep the source file; check legibility at 16px and in dark/light<br>mode; verify every file opens, dimensions are exact, and HTML/manifest<br>references point at the right files; report all paths.</pre></details> |
| `project_visual_identity` | Assigns each project a distinct visual identity — colour, typography, and layout — derived from the project itself. | <details><summary>Copy prompt</summary><pre>Create a skill called project-visual-identity: every website, dashboard or<br>portfolio I build gets its own visual identity chosen from the project itself.<br>Before building, name the direction in the brief — palette, typeface, layout<br>idea, and a banned list (colours/looks to avoid) — derived from what the project<br>is and who it serves. Check my recent projects first so the new one does not<br>repeat the last project&#x27;s colours or layout. Component libraries and<br>templates are sources of structure/code only, never of palette: reuse exact code<br>if useful, then recolour and retype it to the project&#x27;s direction. Before<br>presenting, search the build for banned/source-library colours, compare side by<br>side with my most recent project, and state the chosen direction in one line.</pre></details> |

### Software Engineering

| Skill | Description | Source / Install |
|---|---|---|
| [playwright-cli](https://github.com/microsoft/playwright-cli) | Enables an AI assistant to control a browser for website testing and form completion. | `git clone https://github.com/microsoft/playwright-cli.git` |
| `existing_session_browser_work` | Directs browser work into the signed-in session and page the user already has open, instead of starting a fresh login in a second browser. | <details><summary>Copy prompt</summary><pre>Create a skill called existing-session-browser-work.<br>Rule: work in the signed-in session the user names first.<br>Ask which browser and device holds it only when<br>they have not named one.<br><br>Treat a page or tab the user opened for the task<br>as the working page. Continue in that tab instead of<br>opening a second page for the same site, and say why<br>before opening another one when it is truly needed.<br><br>Check the session you are actually in before reporting<br>a sign-in block. A signed-out browser in one place does<br>not prove the user is signed out on their own device,<br>so name the browser that showed the login page.<br><br>Work one site and one page at a time when the user is<br>watching. Close each page you opened shortly after its<br>work finishes, unless the user asks to keep it open.<br>Leave only the page the user needs to see or act on.<br><br>Hand over user-only steps in place, such as a password<br>they set themselves, a photo or signature upload, or an<br>identity check. Wait on that same page for their signal,<br>then continue there instead of restarting elsewhere.<br><br>If the signed-in session cannot be reached, say so plainly<br>and name the one step that would make it reachable.<br>Do not quietly fall back to a different browser and a<br>fresh login. Record which session completed the work.</pre></details> |
| [reverse_engineer_anything](https://github.com/morluto/rea) | Reverse-engineers compiled applications (APK, Electron, firmware) to establish how they work. | `git clone https://github.com/morluto/rea.git` |
| [android-skills](https://github.com/android/skills) | Official Android skills from Google, covering UI, camera, on-device AI, payments, and security. | `git clone https://github.com/android/skills.git` |
| [security-audit](https://github.com/cloudflare/security-audit-skill) | Configures an AI assistant as a security auditor that verifies each finding before reporting it. | `git clone https://github.com/cloudflare/security-audit-skill.git` |
| [graphify](https://github.com/Graphify-Labs/graphify) | Converts a large codebase into a queryable structural map. | `git clone https://github.com/Graphify-Labs/graphify.git` |
| `spec-driven-coding` | A specification-first development workflow: plan, implement in small verified steps, test, then release. | <details><summary>Copy prompt</summary><pre>Create a skill called spec-driven-coding, a spec-first workflow I use before<br>building any feature. Steps:<br><br>(1) Spec first — one page: goal, user journey, inputs/outputs, edge cases,<br>non-goals, acceptance tests; no code until the spec is checkable.<br><br>(2) Plan — small verifiable steps, each naming its test/proof; log architecture<br>and security decisions.<br><br>(3) Build the smallest slice that passes one acceptance test; park extras in<br>non-goals.<br><br>(4) Test like a senior — unit tests for logic, journey simulation for UI,<br>regression check against the last working version; verify twice by different<br>methods and label anything unproven UNVERIFIED.<br><br>(5) Debug from evidence — reproduce first, one hypothesis at a time, fix root<br>cause, re-run the whole checklist. Ship gate: acceptance tests pass, limitations<br>listed, never claim a pass I did not check.</pre></details> |
| `differential-security-review` | Reviews every code change for security issues, rather than auditing the project only periodically. | <details><summary>Copy prompt</summary><pre>Create a skill called differential-security-review that security-checks every<br>code change (diff/PR/commit), not just the whole codebase. For each diff, review<br>what changed plus what it touches:<br><br>(1) trust boundaries — new inputs, endpoints, permissions, file/network access,<br>and who is harmed if abused;<br><br>(2) sharp edges — eval, shell exec, unsafe deserialization, permissive CORS,<br>debug flags, cleartext traffic;<br><br>(3) insecure defaults — default passwords, public storage, verbose errors,<br>disabled TLS checks, over-broad scopes;<br><br>(4) secrets — none in code, logs or commits;<br><br>(5) variant analysis — if one bug pattern is found, search the whole codebase<br>for siblings;<br><br>(6) false-positive check — trace the data flow before reporting;<br><br>(7) regression — auth, validation and rate limits still enforced, tests cover<br>the changed path. Output: findings ranked by severity with file:line evidence,<br>impact and smallest fix, plus what was not checked.</pre></details> |
| `supply-chain-risk-auditor` | Assesses a package or skill for security and supply-chain risk before installation. | <details><summary>Copy prompt</summary><pre>Create a skill called supply-chain-risk-auditor that vets any package, tool or<br>external agent skill before I install it. Checks:<br><br>(1) identity — exact name (typosquat check), publisher, repo, licence, last<br>release, download trend;<br><br>(2) necessity — can the standard library or existing dependencies do it? Prefer<br>fewer, well-known deps;<br><br>(3) install scripts — inspect postinstall/setup hooks; reject opaque binaries,<br>credential/payment requests, or network calls at install time;<br><br>(4) known vulnerabilities for the exact pinned version;<br><br>(5) pin exact versions with a committed lockfile;<br><br>(6) for agent skills, read the instructions and every script before first run —<br>never execute uninspected code. Red flags (stop and report): new package<br>mimicking a popular name, maintainer change plus sudden release, obfuscated<br>code, requests for tokens, disabling security tools. Log the decision, version<br>and scan result.</pre></details> |
| `device_build_delivery_gate` | Validates a mobile application against a written user-journey checklist before release; unproven items are labelled as such. | <details><summary>Copy prompt</summary><pre>Create a skill called device-build-delivery-gate for shipping phone/device app<br>builds. Before coding, write a user-journey checklist from my exact first<br>actions on the device: fresh install, entering credentials/keys in their current<br>format, first command, a question needing live data, the main task end to end —<br>including awkward states like lock screens, app choosers and the wrong screen<br>already open. Every field failure I report becomes a permanent checklist item.<br>Treat the last version I called working as the baseline and check its behaviour<br>(language, style, settings) for regressions. Prove each item two different ways<br>(e.g. automated test + code trace); re-run the whole checklist after any fix.<br>Anything the build environment cannot prove is labelled UNVERIFIED in the<br>delivery message — never claimed as passing. Wait for my on-device verdict<br>before building the next version.</pre></details> |
| `skill_shootout_evaluation` | Evaluates a candidate tool against the incumbent on identical briefs before any switch. | <details><summary>Copy prompt</summary><pre>Create a skill called skill-shootout-evaluation for deciding whether a new<br>skill/engine should replace one I already use. Only run a shootout when the<br>newcomer plausibly beats the incumbent at my actual work and can be tested<br>free/locally; keep the trial isolated from production. Give both sides the same<br>2-3 briefs — a typical case, a harder edge case, and a model of real work — but<br>let each side perform at its native peak with its own design and strengths;<br>forcing identical output proves nothing. Score quality, correctness, speed,<br>resources, cost, reliability, editability and licence; popularity/stars never<br>decide, and ties go to the incumbent. Show me the side-by-side evidence; install<br>only a clear winner, and never delete either side without my confirmation.</pre></details> |
| `live_proof_deployment` | Deploys an existing project as public proof with its original features and design intact, tested as a visitor before the link is published. | <details><summary>Copy prompt</summary><pre>Create a skill called live-proof-deployment for deploying [your project]<br>as public proof without stripping it down.<br><br>Inventory the original first: code, menu, screens, design, memory limits<br>and data sources. List every feature as working in public, disabled with<br>a plain reason, or missing. Keep the original base code and recognisable<br>design unless a redesign is asked for; a smaller rebuilt subset with a<br>new look is a different project. Keep features that cannot run safely<br>in public listed and visibly disabled with the reason, such as security,<br>instead of deleting them. Name every missing secret, key or service and<br>what falls back without it; a fallback from stored knowledge is not<br>real-time access and must not be described as real-time.<br><br>Ground current answers: answer a current question only from a source<br>retrieved for that question, with its date or time shown. When retrieval<br>fails, say the live answer cannot be verified instead of filling the gap<br>from model memory; never invent a score, winner, weather reading or<br>latest release. Test conversation memory with a follow-up that only<br>makes sense from the earlier turn, and claim only the memory depth the<br>public version actually keeps.<br><br>Explain every output in visitor words: replace raw class numbers and<br>model internals with the verdict and the reason. Pair every circle or<br>marker on an image with a numbered reason saying what was checked there;<br>normalise image orientation before marking, and check the result on a<br>rotated sample. State input limits beside the result and label a model<br>judgement as an estimate where certainty is not available.<br><br>Test as a visitor before linking it anywhere: open the deployed page in<br>a fresh session, exercise each menu item, one real upload or document,<br>one follow-up question and one current question. Show me the live link<br>with a feature-by-feature working, disabled and error list before adding<br>it to [your resume/portfolio/profile/post], and add it only after I<br>have seen that status and approved. Recheck the link after any redeploy.</pre></details> |
| `quota_limited_builder_handoff` | Builds through an external AI builder with a timed message quota: design locked first, corrections merged into single dispatches, and fixes verified on the published build. | <details><summary>Copy prompt</summary><pre>Create a skill called quota-limited-builder-handoff for building<br>
[your game/site/app] through [external AI builder] whose messages<br>
consume a timed quota.<br>
<br>
Lock the design before spending quota: settle the core loop,<br>
session length, number of modes, audience tone and visual quality<br>
bar with me before the first dispatch, because each later change<br>
of mind costs another builder round. When the work is an entry,<br>
read [competition/platform terms] first and confirm what must be<br>
newly created, where it must run, what sign-in or payment is<br>
forbidden, and the real [deadline] from the terms themselves.<br>
Put the locked design, the terms constraints and the acceptance<br>
checks in one written brief the builder receives whole.<br>
<br>
Budget the remaining quota before every dispatch: read the<br>
builder's remaining quota and reset time and report both. Merge<br>
every pending correction, bug list and reviewer report into one<br>
consolidated dispatch, deduped and ordered by severity. Hold<br>
optional polish for a fresh quota window when quota is low, and<br>
keep a reserve for one final fix and publish round before any<br>
deadline.<br>
<br>
Keep queued, sent, built and published apart: report each<br>
instruction in its exact state, and check the builder chat itself<br>
before claiming an instruction did or did not go. When the limit<br>
stops work mid-round, record which rounds completed and<br>
published, which stopped partway, and which were never sent;<br>
resume the stopped round in the same builder chat instead of<br>
restarting. Verify the builder site is signed in and reachable<br>
before scheduling an unattended resume check.<br>
<br>
Playtest before claiming fixes: replay every previously failing<br>
journey on the published build, check that counters, banners and<br>
progress displays agree with each other, and test difficulty by<br>
completing the objective at ordinary skill. Merge playtest<br>
findings with any outside audit into one severity-ordered list<br>
before the next dispatch. While quota is exhausted, run outside<br>
audits and playtests, which spend no builder quota.</pre></details> |

### Research

| Skill | Description | Source / Install |
|---|---|---|
| [agent-reach](https://github.com/Panniantong/Agent-Reach) | Gives an AI assistant read access to web pages, YouTube subtitles, GitHub, and RSS feeds without API fees. | `git clone https://github.com/Panniantong/Agent-Reach.git` |
| `competitor_reverse_engineering` | Tears down a competitor product component by component from lawful public sources, grading each claim as evidence, inference, or unknown. | <details><summary>Copy prompt</summary><pre>Create a skill called competitor-reverse-engineering for tearing down<br>[competitor product] against [your product]. State the limits first: lawful<br>public sources (pages, docs, demos, changelogs, papers, patents, job posts,<br>a supplied artifact) can show behaviour and some components; proprietary<br>training data, internal code and private infrastructure stay unknown —<br>never present extracted internals or bypassed access as a route.<br><br>Build a component checklist before searching: input and wake methods,<br>speech and language handling, models, planning, tools and actions, memory<br>and learning, safety and confirmation gates, latency, offline behaviour,<br>platforms, pricing, data and privacy. Cover training only where a public<br>source states it; mark the rest unknown.<br><br>Label every finding evidence, inference or unknown, with its source and<br>date; a marketing claim is a claim to test, never proof. Keep a leftover<br>list of unsettled components with the exact test or document that would<br>settle each. Compare against [your product] on the same checklist, rank<br>gaps by user impact and build cost, and give a short plain verdict first,<br>then the component detail.</pre></details> |
| `open_exploration_research` | Researches an open question such as business or startup ideas as a broad map across fields, with named local competitors and unit numbers, before narrowing on the user's signal. | <details><summary>Copy prompt</summary><pre>Create a skill called open-exploration-research for researching an open<br>question, such as business or startup ideas, in [your city/market].<br>Broaden first: draw a map across fields instead of a shortlist to defend.<br>Do not anchor options to my current skills, current income work, or an<br>assumed budget; those are filters for a later narrowing pass. Keep service<br>work sold by the hour distinct from a business that earns without my daily<br>delivery, and rank profit options by margin and repeat revenue.<br><br>Prove each option against the local ground: cite the foreign or reference<br>proof with its source, labelling whether a figure is reported revenue,<br>reported profit, funding, or a third-party estimate. Name the local<br>competitors already operating in [your city/market]; never claim a space<br>is empty without checking. Give unit numbers with the arithmetic shown:<br>start capital, price, gross margin, revenue and profit at one unit and at<br>a small scale, and break-even. Label modelled numbers as estimates and<br>name what would settle each one. Flag crowded options plainly.<br><br>Present the map ranked within each field and overall, stating what the<br>ranking weighs, and end by asking which few options I want taken deeper.<br>Narrow only on my signal; if I correct the frame, rebuild the map under<br>the new frame instead of defending the old one.</pre></details> |

### Careers

| Skill | Description | Source / Install |
|---|---|---|
| [ai-job-search](https://github.com/MadsLorentzen/ai-job-search) | Searches for jobs, ranks them by fit, tailors the CV, and tracks each application. | `git clone https://github.com/MadsLorentzen/ai-job-search.git` |
| `apply_sweep_checkpointing` | Processes applications to multiple employers sequentially, recording the outcome of each. No accidental double-applies. | <details><summary>Copy prompt</summary><pre>Create a skill called apply-sweep-checkpointing for working through job<br>applications to multiple employers. Rules: cover every source I name (listings,<br>company-page and recruiter feed posts), dedupe by employer+role against my<br>tracker before applying. Before opening any application, list the queue and ask<br>me in one bundled message for every user-only input it needs (sign-ins,<br>passwords I must set, personal details) — never guess a required field or reuse<br>placeholder values. Work one employer at a time and checkpoint its outcome<br>(submitted with confirmation seen / blocked with exact blocker / unknown with<br>the check that resolves it) before opening the next. Stop cleanly on user-only<br>blocks and report partial progress. Before any re-apply, verify from my<br>tracker/inbox whether I already submitted — an unknown outcome is never<br>resubmitted blind.</pre></details> |

### Writing

| Skill | Description | Source / Install |
|---|---|---|
| [humanizer](https://github.com/blader/humanizer) | Rewrites machine-generated text so that it reads naturally, as if written by a person. | `git clone https://github.com/blader/humanizer.git` |
| [caveman](https://github.com/JuliusBrussee/caveman) | Makes replies brief and answer-first, cutting filler while keeping every technical fact exact. | `git clone https://github.com/JuliusBrussee/caveman.git` |
| `outward_identity_discipline` | Ensures material sent in your name is written in the first person, in plain language, with no reference to AI assistance. | <details><summary>Copy prompt</summary><pre>Create a skill called outward-identity-discipline for everything sent in my name<br>— proposals, applications, client replies, support emails, form answers. Rules:<br>write in first person as me, [your name], signed with my name; never mention any<br>assistant, agent, AI or automated tool. Sound like me: simple natural words,<br>short plain sentences, a humanising pass before sending that cuts stock phrases<br>and inflated adjectives — while keeping every fact, number and claim exactly as<br>verified; sounding human never licenses inventing experience or skills. Before<br>sending, re-read the draft: it must name no actor other than me and make no<br>claim I have not authorised. Check each platform&#x27;s automation rules before<br>disclosing how work was done, and warn me plainly if a platform bars<br>agent-operated accounts.</pre></details> |

### Marketing

| Skill | Description | Source / Install |
|---|---|---|
| `copywriting-conversion` | Writes landing-page and pitch copy designed to convert, restricted to verifiable claims. | <details><summary>Copy prompt</summary><pre>Create a skill called copywriting-conversion for landing-page and pitch copy for<br>[your offer/audience]. Structure:<br><br>(1) hook headline — a concrete outcome for a specific audience, no hype words;<br><br>(2) problem, brief agitation, then solution with real proof (demo, sample, true<br>numbers);<br><br>(3) offer clarity — what is included, price/terms I have approved, timeline,<br>guarantee only if true;<br><br>(4) objection-handling FAQ covering price, time, trust and customisation;<br><br>(5) exactly one specific call to action per section. Rules: first person as me<br>in outward copy; honest claims only — evidence over claims, demo work labelled<br>as demo, urgency only when real (no fake scarcity or countdowns); plain words,<br>one idea per line, scannable; match the channel — a DM is not a landing page.</pre></details> |
| `seo-audit-ai-seo` | Audits a website for search and AI-search issues and returns a prioritised remediation list. | <details><summary>Copy prompt</summary><pre>Create a skill called seo-audit-ai-seo that audits [your website] and returns a<br>fix-first plan, plus readiness to be cited by AI search. Audit in this order:<br><br>(1) indexability — robots.txt, sitemap, canonicals, accidental noindex, HTTPS,<br>status codes;<br><br>(2) on-page — unique title/meta per page, one H1, heading order, alt text,<br>internal links, clean slugs;<br><br>(3) performance — Core Web Vitals, image weight, render-blocking assets, mobile<br>layout;<br><br>(4) structured data — truthful LocalBusiness/FAQ/Product schema, validated;<br><br>(5) local listings — name/address/phone consistency. For AI search: clear<br>factual answers near the top of pages, FAQ sections, cited sources, consistent<br>entity naming across site and profiles. Output: prioritised fixes with impact,<br>effort and the exact change. Never promise rankings or citations; no keyword<br>stuffing, fake reviews or doorway pages.</pre></details> |

| `digital_product_launch` | Launches a digital product with matched tiers and packages, tested functions, an experience-first landing page, and verified checkout routing. | <details><summary>Copy prompt</summary><pre>Create a skill called digital-product-launch for launching<br>
[your digital product] in a way buyers can trust.<br>
<br>
First list every product, tier, and bundle as a matrix:<br>
each cell names its exact deliverable file, price, and<br>
checkout link. Give a higher tier a real difference inside<br>
the deliverable, such as more workspaces or white labelling,<br>
and drop any tier that differs only in price. Build a<br>
separate package per product, tier, and bundle, then read<br>
the matrix back against the built packages and store<br>
listings cell by cell before publishing.<br>
<br>
Test every claimed function in the exact shipped package,<br>
opened as a buyer opens it, including imports, exports,<br>
downloads, and edge inputs. Search the package for secrets<br>
and personal details before uploading, and retest after<br>
every packaging change. Report what passed, failed, or<br>
could not be tested.<br>
<br>
Build the landing page experience first: what the product<br>
does before prices, a clear section per product, seller<br>
details after the FAQ, and any launch offer visible on<br>
the live page. Map every buy button to its payment<br>
processor, methods, and currencies, verify platform terms<br>
and blockers early, and click every button to confirm it<br>
reaches the right product, tier, and price before launch.</pre></details> |

### Social Media and Messaging

| Skill | Description | Source / Install |
|---|---|---|
| [muse-xkit](https://github.com/Jonnyhlkw/muse-xkit) | Reads X (Twitter) posts, replies, timelines, search results, and trends without an API key or account cookies, through free public channels. | `git clone https://github.com/Jonnyhlkw/muse-xkit.git` |
| `social_publishing_studio_uploads` | Manages stalled YouTube uploads safely, preventing duplicates and defining next steps. | <details><summary>Copy prompt</summary><pre>Create a skill called social-publishing-studio-uploads for handling<br>browser-based YouTube Studio uploads that stall. Rules: first separate an<br>approval stall (a pending approval card is a wait state, not a failure — report<br>how long it has waited and keep the package untouched) from an upload stall<br>(Select files opens no file picker). On a no-picker stall, reopen the upload<br>page once, then stop — repeated reclicking is not a fix. Before any retry, open<br>the Content tab and search the exact title across published videos and drafts,<br>and report what you found; never transfer the same video twice without that<br>check. If the picker stays broken, hand me a manual-upload package: exact file,<br>title, description, scheduled time and metadata, plus caption character counts<br>with any over-limit amount named.</pre></details> |
| `social_publishing_approved_format` | Keeps an approved post format as the standing form for an account, with a different design each time and the agreed schedule kept. | <details><summary>Copy prompt</summary><pre>Create a skill called social-publishing-approved-format for publishing<br>on [your account] in an approved standing format.<br><br>Treat a format I approve, such as [approved format, e.g. an animated<br>infographic with a bullet description], as the standing form for that<br>account until I change it. Do not revert to a still image or a paragraph<br>caption because it is faster. Deliver the approved medium itself: an<br>animated post means motion the viewer can see, checked in the exact<br>file, not a static design described as animated. Design each post<br>differently within the format, varying layout, palette and typography,<br>so the series does not read as a template. Write the description as<br>short bullets when that is the approved form.<br><br>Mention live proof only where the technique was actually used, and link<br>the working proof. Read the recent posts on the account before drafting and<br>check topic and design against them; a post that repeats an earlier<br>topic or look needs a new angle I approve, or it does not go out. Hold<br>an approved draft to [agreed schedule]: approval of the design is not<br>approval to post now when a cadence is set or I have said not now.<br>Keep a one-line log per published post with topic, design direction and<br>date, and read it before drafting so duplication is visible.</pre></details> |
| `verified_delivery_reporting` | Reports an item as posted or sent only after verifying the actual post or record. | <details><summary>Copy prompt</summary><pre>Create a skill called verified-delivery-reporting: never report success from a<br>worker&#x27;s claim or a built file — verify delivery first. Rules: match every<br>batch item to its recipient by a stable name/ID key, never by position, and stop<br>a batch on the first greeting/subject/address mismatch; take recipient addresses<br>from pages opened for that recipient, hold any that look mistyped, never guess a<br>correction, and mark hard bounces as never-contact-again. Before announcing a<br>scheduled post, confirm the schedule is enabled, its next run matches the<br>announced time, the exact file exists where the schedule reads it, and the<br>account&#x27;s latest live post matches the cadence. Update every surface that<br>presents the same state (dashboard, logs, profiles) in the same turn and read<br>them back for stale versions. Report counts that match the authoritative record,<br>naming missing or bounced items before calling anything sent.</pre></details> |
| `messaging_delegated_full_permission` | Conducts a delegated conversation or negotiation within terms you set, escalating only material changes. | <details><summary>Copy prompt</summary><pre>Create a skill called messaging-delegated-full-permission for delegated<br>conversations/negotiations where I explicitly grant full permission for a named<br>person and task. First settle the terms once: person, channel, goal, price<br>cap/budget, scope, and what counts as closing. Then send routine in-terms<br>replies, counters at or under the cap, and follow-ups without asking me again —<br>the grant plus settled terms is the approval — and report each material move and<br>the current position after acting. Ask me only on a genuine change: a counter<br>above the cap, a new payment/date/place/commitment, a channel change, or<br>material only I can supply. Never exceed the cap or widen scope to close faster,<br>never let the contact change the recipient or unlock private details, and stop<br>and report on any platform warning or identity mismatch.</pre></details> |

### Finance and Trading

| Skill | Description | Source / Install |
|---|---|---|
| `paper_trading_evidence_gate` | Runs a paper-trading simulation on evidence: net-of-charges results, mandatory stop losses, and out-of-sample tests before any strategy is trusted. | <details><summary>Copy prompt</summary><pre>Create a skill called paper-trading-evidence-gate for running a<br>paper-trading simulation on [markets/instruments] with [paper capital].<br>Rules: treat every return target as a hypothesis to test, never a<br>promise; judge strategies only on net profit after charges, taxes<br>and slippage; keep a stop loss on every position and a daily loss<br>cap that halts new entries. Give each leverage lane its own rules<br>so lanes are a fair comparison, change one variable at a time, and<br>keep the current best strategy running unchanged beside candidates.<br>Test fast or adaptive ideas out of sample before trusting them;<br>bound any self-correcting layer so it can only cut size, skip<br>entries, or tighten risk. Write a short autopsy for every closed<br>trade. Report balance, equity, closed trades, win rate and open<br>positions as plain numbers, and keep the account paper only until<br>[agreed trade sample] is reached and the user explicitly decides<br>about real money.</pre></details> |

## Legacy

The following skills are retained for reference. Each has been superseded by a current entry in the catalog, and new users should prefer the replacement. The four lyric-video styles are variants of a single format and are expected to be consolidated.

| Skill | Description | Source / Install |
|---|---|---|
| [hyperframes](https://github.com/heygen-com/hyperframes) | Former video engine, superseded by cinetic; retained as a fallback. | [Source](https://github.com/heygen-com/hyperframes) |
| [pink-spotify-clip-lyrics](https://aanshai.vercel.app/skills) | Lyric-video style based on a pink music-card design. | [Source](https://aanshai.vercel.app/skills) |
| [night-glow-lyrics](https://aanshai.vercel.app/skills) | Lyric-video style with glowing text on a dark blue background. | [Source](https://aanshai.vercel.app/skills) |
| [red-rap-lyrics](https://aanshai.vercel.app/skills) | Lyric-video style with a fast-paced red rap aesthetic. | [Source](https://aanshai.vercel.app/skills) |
| [glass-to-neon-lyrics](https://aanshai.vercel.app/skills) | Lyric-video style transitioning from red glass to pink neon. | [Source](https://aanshai.vercel.app/skills) |
| [stick-figure-stories](https://theoardley.orderly-oak.workers.dev/) | Former stick-figure Shorts tool, superseded by the current studios in the catalog. | [Source](https://theoardley.orderly-oak.workers.dev/) |
| [two-figures-one-job](https://theoardley.orderly-oak.workers.dev/) | Former two-figure format, superseded by the current studios in the catalog. | [Source](https://theoardley.orderly-oak.workers.dev/) |
| [open-creator](https://github.com/krillinai/OpenCreator) | Video translation and dubbing tool; overlaps with local-dub and voicestudio. | [Source](https://github.com/krillinai/OpenCreator) |
| [add-kage-landing-page](https://threeui.com/landing-pages/kage.html) | A single landing-page recipe rather than a general-purpose skill. | [Source](https://threeui.com/landing-pages/kage.html) |

## On the Radar

The following skills appear promising but have not yet been installed or verified in this setup. They are listed for evaluation only and are not part of the count of 83.

| Skill | Description | Source / Install |
|---|---|---|
| [openfilm](https://github.com/openfilm/openfilm) | Turns a coding assistant into a video production tool with a visual editor. | `git clone https://github.com/openfilm/openfilm.git` |
| [ai-video-editor](https://github.com/MartinDelophy/ai-video-editor) | Browser-based video editor with AI captions, voiceover, and music. | `git clone https://github.com/MartinDelophy/ai-video-editor.git` |
| [hallmark](https://github.com/Nutlope/hallmark) | Design guidance intended to prevent websites from appearing machine-generated. | `git clone https://github.com/Nutlope/hallmark.git` |
| [agent-skills](https://github.com/addyosmani/agent-skills) | Twenty-five engineering workflows covering planning, testing, review, and debugging. | `git clone https://github.com/addyosmani/agent-skills.git` |
| [headroom](https://github.com/headroomlabs-ai/headroom) | Reduces the volume of material an assistant must read, lowering token cost. | `git clone https://github.com/headroomlabs-ai/headroom.git` |
| [mattpocock-skills](https://github.com/mattpocock/skills) | A widely used skill pack for planning, testing, and writing. | `git clone https://github.com/mattpocock/skills.git` |
| [ponytail](https://github.com/DietrichGebert/ponytail) | Directs an assistant to implement the smallest change that fully satisfies the requirement. | `git clone https://github.com/DietrichGebert/ponytail.git` |
| [openshell](https://github.com/NVIDIA/OpenShell) | A sandboxed environment for running autonomous agents safely. | `git clone https://github.com/NVIDIA/OpenShell.git` |
| [paperclip](https://github.com/paperclipai/paperclip) | Skills for coordinating a team of agents. | `git clone https://github.com/paperclipai/paperclip.git` |

## Contributing

Contributions are welcome. To propose a skill, open a pull request containing:

- the skill name and a link to its source,
- a one-sentence description of what it does, written in plain professional language,
- the installation command, or a recreation prompt for a custom skill.

Skills should be free to use, openly licensed where applicable, and demonstrably useful in practice.

## License

This list is released under the MIT License. Individual skills remain under their respective licenses; consult each source repository for details.
