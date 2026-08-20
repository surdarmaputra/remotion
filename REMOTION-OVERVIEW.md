# Remotion — Overview & YouTube Feasibility

> Snapshot: 2026-08-20 · Remotion `4.0.513` · repo `remotion-dev/remotion`

---

## 1. What is this project

**Remotion = make videos programmatically with React.**

React components → frames → real MP4/WebM/GIF.

```mermaid
flowchart LR
  A[React/TSX components] --> B[Composition<br/>fps · duration · size]
  B --> C[Headless Chromium<br/>frame-by-frame capture]
  C --> D[Rust compositor<br/>FFmpeg encode]
  D --> E[MP4 / WebM / GIF / PNG seq]
  B -.live preview.-> S[Remotion Studio]
```

Core idea → `useCurrentFrame()` gives frame number → you return JSX for that frame → deterministic render.

Three workflows, same source of truth (code):
| Workflow | How | Who |
|---|---|---|
| Agentic | prompt a coding agent (Claude Code / Cursor / Codex plugins + skills) | anyone |
| Interactive | Studio, drag & drop, Visual Mode | designers |
| Programmatic | code + data (APIs, DB, JSON) | devs, automation |

Monorepo → ~150 packages: `remotion` core, `@remotion/cli`, `player`, `lambda`, `captions`, `media`, `webcodecs`, `whisper-web`, `elevenlabs`, `transitions`, `effects`, `shapes`, `three`, `skia`, `lottie`, ~30 templates.

---

## 2. Statistics

| Metric | Value | Source |
|---|---|---|
| Latest commit (this checkout) | `9342fc5` — *`@remotion/studio`: Fix out-of-memory crash when tiling looped waveforms (#10588)* — Jonny Burger, 2026-08-19 | local `git log` |
| Upstream last push | 2026-08-19 | GitHub API |
| ⭐ Stars | **56,846** | GitHub API |
| Forks | 4,282 | GitHub API |
| Open issues | 207 | GitHub API |
| Version | 4.0.513 | `packages/core/src/version.ts` |
| Created | 2020-06-23 | GitHub API |
| npm `remotion` — last month | **6,726,836** | npm API |
| npm `remotion` — last week | 1,453,705 | npm API |
| npm `remotion` — last 18 months | 29,357,578 | npm API |
| npm `@remotion/player` — month | 5,713,193 | npm API |
| npm `@remotion/lambda` — month | 820,201 | npm API |
| Language | TypeScript (+ Rust compositor, Go/PHP/Python/Ruby Lambda clients) | — |
| License | Source-available, dual: free ≤3 employees / paid company license | `LICENSE.md` |

Read → very healthy, actively shipped daily, strong commercial backing.

---

## 3. Capabilities

**1. Generate motion graphics / animation**
`input:` React component + props → `prompt:` "make a countdown 5→1 with spring easing" (agent writes TSX) → `output:` MP4/WebM
`result:` fully deterministic keyframe animation via `interpolate()` / `spring()`; no diffusion model, code is the animation.

**2. Data-driven video at scale**
`input:` JSON / API / DB rows → `prompt:` n/a, pass `--props` → `output:` N videos, one per record
`result:` personalized videos (GitHub Unwrapped style), batch/millions on Lambda.

**3. Video editing primitives**
`input:` existing MP4/MOV/WebM → `<Video>`, `<OffthreadVideo>`, `trimBefore/trimAfter`, `<Sequence>` → `output:` re-encoded composition
`result:` cut, trim, speed, layer, crop, overlay, picture-in-picture, transitions.

**4. Overlays & ornaments on footage**
`input:` footage + text/logo/shape/emoji layers → `output:` burned-in video
`result:` lower-thirds, progress bars, zooms, `@remotion/effects`, `@remotion/transitions`, `@remotion/shapes`, `@remotion/animated-emoji`, `@remotion/light-leaks`.

**5. Captions / subtitles**
`input:` audio track → `@remotion/whisper-web` or `@remotion/install-whisper-cpp` or ElevenLabs STT → `output:` SRT + animated TikTok-style captions
`result:` word-level highlight captions, fully styleable.

**6. Text-to-speech voiceover**
`input:` script text → `@remotion/elevenlabs` → `output:` audio + word timestamps → auto-synced captions
`result:` narrated video without recording yourself.

**7. Screen recording → edited video (Recorder template)**
`input:` webcam + screen + mic recorded in browser → `output:` edited screencast
`result:` full "video production for developers" pipeline; captions, scene cuts, b-roll, branding.

**8. Rendering anywhere**
`input:` composition → CLI / Node SSR / AWS Lambda / GCP Cloud Run / Vercel Sandbox / Cloudflare / **browser (`@remotion/web-renderer` + WebCodecs)**
`result:` 5s–10min renders in seconds, parallelized.

**9. Embeddable player & app building**
`input:` composition → `@remotion/player` (React component) / Editor Starter / Timeline
`result:` build your own SaaS video editor; user edits props live, then server renders.

**10. Media utilities**
`@remotion/media-parser`, `@remotion/webcodecs`, `@remotion/convert` → probe, transcode, convert formats client-side, no server.

**11. Agent-native tooling**
`@remotion/mcp`, Claude Code / Codex / Cursor / Kimi plugins, 12 bundled skills (`remotion-create`, `remotion-captions`, `remotion-render`, …), docs served as markdown (`any-doc-url.md`).
`result:` "prompt → video" works end-to-end inside a coding agent.

**12. Ecosystem renderers**
3D (`@remotion/three`), Skia, Lottie, Rive, GIF, maps, audiograms, music visualization, code animations (Code Hike).

---

## 4. Relevancy for YouTube video / Shorts

### Verdict up front

> Remotion is a **video compiler, not a video generator.**
> Excellent for **motion graphics, explainers, data videos, code/tutorial content, caption+overlay automation, and templated Shorts at scale.**
> It will **not** hallucinate footage or a human presenter — you supply those.

### Feasibility matrix

| Question | Answer | Detail |
|---|---|---|
| a. What content type? | ✅ Explainers, animated infographics, code/tech tutorials, product demos, data-viz, listicles/quote Shorts, audiograms, karaoke/lyric, news-brief, screencasts | Anything expressible as layout + animation |
| b. Generate animation? | ✅ **Yes, best-in-class** | Deterministic code animation, springs, transitions, effects, 3D |
| c. Generate real person visual? | ❌ **No** | No generative model. Options → record yourself (Recorder), stock footage, or 3rd-party avatar API (HeyGen/D-ID) then composite in Remotion |
| d. Combine existing video + ornaments/text? | ✅ **Yes, strong** | `<OffthreadVideo>` + absolute-positioned layers, captions, zooms, transitions |
| e. Edit existing video? | ⚠️ **Yes, programmatically** | Trim/cut/reorder/speed/overlay via code. **Not** a timeline **NLE** (Non-Linear Editor = drag-and-drop timeline app like Premiere / Final Cut / DaVinci / CapCut) by default — Studio Visual Mode + Editor Starter ($600) add GUI editing |
| f. Verdict | 🟢 Strong for templated/automated channels · 🟡 Overkill for one-off vlogs · 🔴 Wrong tool for "type a prompt, get cinematic footage" | — |

### Honest limitations

- No text-to-video diffusion, no image generation, no voice — those are **external APIs you call**, Remotion only composites the result.
- Render is CPU/GPU-bound headless Chromium → long 4K videos are slow locally.
- Requires React/TypeScript. Agents lower this a lot, but debugging is coding.
- Not a click-and-drag **NLE** (Non-Linear Editor — a timeline UI where you drag clips around) like CapCut / Premiere. Visual Mode ≠ full timeline editing.
- Free license only if you're an individual or ≤3-employee company.

### Pipeline for an automated Shorts channel

```mermaid
sequenceDiagram
  participant U as You / cron
  participant LLM as LLM (script)
  participant TTS as ElevenLabs (voice)
  participant IMG as Image/stock API
  participant W as Whisper (captions)
  participant R as Remotion render
  participant YT as YouTube API
  U->>LLM: topic prompt
  LLM-->>U: script + scene breakdown (JSON)
  U->>TTS: script text
  TTS-->>U: mp3 + word timestamps
  U->>IMG: scene prompts
  IMG-->>U: images / b-roll
  U->>W: mp3
  W-->>U: SRT captions
  U->>R: props {script, audio, images, captions}
  R-->>U: short.mp4 (1080x1920)
  U->>YT: upload + metadata
```

Already shipped as a template → `packages/template-prompt-to-video` (OpenAI `gpt-4.1` script + `dall-e-3` images + ElevenLabs voice + Remotion render). Also `template-tiktok`, `template-audiogram`, `template-recorder`, `template-prompt-to-motion-graphics`.

### How to start (5 steps)

1. `npx create-video@latest` → pick `tiktok` or `prompt-to-video` template
2. `npx remotion studio` → live preview at localhost:3000
3. Prompt your coding agent (Remotion skills/MCP installed) to build the scenes
4. `npx remotion render <comp-id> out/short.mp4`
5. Scale → `@remotion/lambda` + YouTube Data API upload

### Cost to produce

**Remotion itself**

| Tier | Price | Who |
|---|---|---|
| Free License | **$0** | individual, ≤3 employees, non-profit, commercial use allowed |
| Company — Creators | **$25/mo per seat** (3 seats bundle $75/mo) | teams making videos manually |
| Company — Automators | **$100/mo min, $0.01/render** (10k renders incl.) | SaaS / automated pipelines |
| Enterprise | from **$500/mo** | custom terms, compliance |
| Editor Starter (store) | **$600** one-time | prebuilt browser video editor |
| Timeline component | **$300** one-time | — |

**Render infra** (measured in `docs/lambda/cost-example.mdx`, 2048MB, us-east-1)

| Render | Cost | Time |
|---|---|---|
| Hello World short | ~$0.001 | 8–11 s |
| 1 min video (S3 source) | $0.017–0.021 | ~16–19 s |
| 10 min remote HD | ~$0.10 | ~1 min |
| 10 s remote 4K | ~$0.014 | ~45–53 s |
| Local render | $0 | your CPU/time |

**External AI (per ~60s Short, order of magnitude)**

| Component | Typical | Note |
|---|---|---|
| Script LLM | < $0.01 | ~1k tokens |
| TTS (ElevenLabs) | ~150 words ≈ 900 credits | Starter $6/mo = 30k credits ≈ ~30 min speech; Creator $22/mo = 121k credits |
| Images (DALL·E 3 / SD) | ~$0.04/image × 6–10 | or $0 with stock/own assets |
| Captions (Whisper local/WASM) | $0 | `@remotion/whisper-web` runs in browser |
| **Total per Short** | **≈ $0.30–0.60** all-AI, **≈ $0.02** if you supply script/voice/visuals | + $0 Remotion on free license |

Solo creator on free license, local rendering, own voice → **$0/video**.

---

## 5. Tested scenarios — 5-prompt benchmark

Purpose → run the **same 5 prompts** against every tool you evaluate (Remotion, Veo/Sora, Runway, CapCut AI, InVideo, Pictory, Canva…) so limitations show up side by side.
Ladder → S1 trivial · S2 simple · S3 medium · S4 advanced · S5 deliberately beyond this tool.

> ⚠️ Status: prompts + expected behaviour derived from repo code and docs. **Not executed in this session** — `Actual` column left blank for you to fill after running.

```mermaid
flowchart LR
  S1[S1 Title card<br/>pure animation] --> S2[S2 Listicle Short<br/>data-driven]
  S2 --> S3[S3 Footage + captions<br/>+ overlays]
  S3 --> S4[S4 Topic → full Short<br/>script+voice+images]
  S4 --> S5[S5 Cinematic +<br/>real presenter]
  style S1 fill:#1b5e20,color:#fff
  style S2 fill:#1b5e20,color:#fff
  style S3 fill:#2e7d32,color:#fff
  style S4 fill:#ef6c00,color:#fff
  style S5 fill:#b71c1c,color:#fff
```

### S1 — Animated title card *(trivial)*

**Prompt**
> Create a 5-second 1080×1920 vertical video. Dark gradient background. Text "Hello World" fades in and scales up with a spring bounce, then a thin underline sweeps left→right. Export MP4.

| | |
|---|---|
| Input | none |
| Output | `s1.mp4`, 5s, 1080×1920, 30fps |
| Remotion path | `npx create-video@latest` (blank) → one component, `spring()` + `interpolate()` → `npx remotion render` |
| Predicted | 🟢 **Pass** — canonical use case, ~1 agent prompt |
| Effort | < 5 min |
| Cost | $0 |
| Actual | _______ |

### S2 — Data-driven listicle Short *(simple)*

**Prompt**
> Build a 20-second vertical Short titled "5 JavaScript Tricks". Read the 5 tips from a JSON array. Each tip slides in from the bottom with a stagger, shows an index badge and monospace code snippet, holds 3s, slides out. Add a top progress bar and background music. Duration must auto-derive from the number of items.

| | |
|---|---|
| Input | `tips.json`, `music.mp3` |
| Output | `s2.mp4`, ~20s, 1080×1920 |
| Remotion path | `<Sequence>` per item + `calculateMetadata()` for auto-duration + `<Audio>` + `@remotion/shapes` |
| Predicted | 🟢 **Pass** — this is Remotion's sweet spot; re-render with new JSON = new video, no editing |
| Effort | 15–30 min |
| Cost | $0 |
| Actual | _______ |

**Discriminator** → change JSON to 8 items, re-render. Tools without data-binding force manual re-edit.

### S3 — Edit existing footage + captions + ornaments *(medium)*

**Prompt**
> Take `input.mp4` (60s talking-head, 1920×1080). Crop to 1080×1920. Auto-transcribe the audio and burn word-level TikTok-style captions (active word highlighted yellow). Add my logo watermark top-right at 60% opacity. Trim out 0:12–0:18. Punch-in zoom to 1.3× between 0:25 and 0:30 with easing. Add a bottom progress bar and an end card. Export MP4.

| | |
|---|---|
| Input | `input.mp4`, `logo.png` |
| Output | `s3.mp4`, ~54s, 1080×1920 |
| Remotion path | `<OffthreadVideo trimBefore/trimAfter>` + `@remotion/whisper-web` or `install-whisper-cpp` → `@remotion/captions` → `<AbsoluteFill>` overlays + `interpolate()` zoom |
| Predicted | 🟡 **Pass with effort** — every piece is first-class, but zoom/trim timings are hand-written numbers, not dragged on a timeline. Transcription is a separate build step. |
| Effort | 1–3 h first time, then reusable template |
| Cost | $0 (local Whisper) |
| Actual | _______ |

**Discriminator** → this is where "programmatic editor" vs "NLE" separates. Remotion wins on *repeatability*, loses on *first-time speed*.

### S4 — Topic → complete AI Short, end to end *(advanced)*

**Prompt**
> Given only the topic "Why is the sky blue?", produce a 45-second vertical Short: write a hook-first script, generate a voiceover, generate 6 illustration images, apply Ken Burns pan/zoom per image, sync captions to the voice word-by-word, add background music and a subscribe end card, render 1080×1920, and upload to YouTube with title, description and tags.

| | |
|---|---|
| Input | one topic string + API keys |
| Output | `s4.mp4` + YouTube upload |
| Remotion path | `packages/template-prompt-to-video` → LLM script (`gpt-4.1`) → images (`dall-e-3`) → ElevenLabs voice **with word timestamps** → Remotion render → YouTube Data API (you add this step) |
| Predicted | 🟠 **Partial — orchestration, not generation.** Remotion renders and syncs perfectly; script/voice/images come from 3 external paid APIs you wire yourself. YouTube upload is not included in any template. |
| Effort | 2–4 h to wire, then ~2 min/video unattended |
| Cost | ~$0.30–0.60/video in API calls + $0 Remotion (free license) |
| Actual | _______ |

**Discriminator** → all-in-one tools (InVideo, Pictory, Revid) do this in one click but give you no control. Remotion gives total control but you assemble the pipeline.

### S5 — Cinematic footage + real presenter *(deliberately out of scope)*

**Prompt**
> Generate a 30-second cinematic video: a photorealistic human presenter walks through a neon-lit Tokyo street at night, speaking my script directly to camera with accurate lip-sync, shallow depth of field, a slow dolly-in, anamorphic flares and 35mm film grain. Colour-grade teal-and-orange.

| | |
|---|---|
| Input | script text |
| Output | `s5.mp4`, 30s |
| Remotion path | none for the footage. Remotion can only composite a clip produced elsewhere (Veo / Sora / Runway / HeyGen) and then add grain, flares, grade, captions, cuts |
| Predicted | 🔴 **Fail on generation, pass on post** — Remotion has **no diffusion model, no image generation, no lip-sync, no human synthesis**. `@remotion/light-leaks`, effects and shaders handle grain/flares/grade only. |
| Effort | n/a |
| Cost | external video-gen API (typically $0.10–0.75 per second of footage) |
| Actual | _______ |

**Discriminator** → this scenario exists to expose the hard boundary: Remotion is a **compositor/compiler**, generative video tools are **content synthesizers**. They are complements, not competitors.

### Summary matrix

| # | Scenario | Difficulty | Remotion predicted | Bottleneck |
|---|---|---|---|---|
| S1 | Animated title card | ⬜ trivial | 🟢 Pass | none |
| S2 | Data-driven listicle Short | 🟨 simple | 🟢 Pass | none — ideal fit |
| S3 | Footage + captions + overlays | 🟧 medium | 🟡 Pass, manual timings | no drag timeline |
| S4 | Topic → full AI Short | 🟥 advanced | 🟠 Partial | needs external LLM/TTS/image APIs |
| S5 | Cinematic + real presenter | ⬛ beyond | 🔴 Fail (generation) | no generative model at all |

### Scoring rubric — reuse for every tool

| Criterion | Weight | 1 | 3 | 5 |
|---|---|---|---|---|
| Output fidelity vs prompt | 30% | unusable | roughly right | exactly as asked |
| Control / editability | 20% | black box | presets only | every pixel + versionable code |
| Repeatability at scale | 20% | manual each time | template + manual | data-driven, N videos from N rows |
| Time to first render | 15% | > 1 day | hours | minutes |
| Cost per finished minute | 15% | > $5 | $0.50–5 | < $0.50 |

Expected Remotion profile → **high** on control + repeatability + cost, **low** on time-to-first-render and on anything requiring synthesized footage.

### How to run the suite

```bash
npx create-video@latest              # 1. scaffold (blank / tiktok / prompt-to-video)
npx remotion studio                  # 2. live preview, iterate with agent prompts
npx remotion render <comp-id> out/sN.mp4 --props=./props.json
# time it, record cost, screenshot the result, fill the Actual column
```
Log per scenario → wall-clock time, number of agent prompts needed, manual fixes required, $ spent, subjective 1–5 fidelity.

---

## 6. Example showcase

From `packages/docs/src/data/showcase-videos.tsx` (remotion.dev/showcase):

| Project | What it does | Relevance to YouTube |
|---|---|---|
| **GitHub Unwrapped** | Personalized year-in-review video per GitHub user (millions rendered) | proof of data→video at scale |
| **Submagic** | Viral shorts: captions, b-roll, zooms, SFX | ⭐ exactly the Shorts use case |
| **Revid** | AI platform: idea → short-form social video | ⭐ prompt→video product built on Remotion |
| **Hackreels** | Beautiful animated code diffs | dev/tech YouTube content |
| **Vibrantsnap** | Screen recording → product demos, "youtube tutorials", 4K export, auto zoom | ⭐ tutorial channels |
| **Remotion Recorder** | Screen + webcam recorder/editor, in-house Remotion YouTube videos | Remotion's own channel is made with it |
| **MyKaraoke** | Lyric/karaoke videos, AI vocal removal | music Shorts |
| **AnimStats** | Statistics → animated GIF/video | data Shorts |
| **Banger Show** | Music visuals without 3D software | music channels |
| **Electricity Maps / Hello Météo** | Daily auto-generated data & weather videos | recurring auto-published content |
| **SportGraphics** | Matchday graphics from match data | templated sports content |
| **AdmoveAI / SuperMotion / Clippulse** | Ecommerce ads, product promos, brand videos | ad creative at scale |

In-repo starting points → `packages/template-tiktok`, `packages/template-prompt-to-video`, `packages/template-recorder`, `packages/template-audiogram`, `packages/template-music-visualization`, `packages/template-stargazer`.

---

### Bottom line

```
Remotion  =  React  →  deterministic frames  →  video
Great at  :  animation, overlays, captions, templating, automation, scale
Not at    :  generating footage or humans from a prompt
For YouTube: 🟢 use it as the *renderer/editor layer*, pair with LLM+TTS+image APIs for the *content layer*
```

**Sources:** [GitHub repo](https://github.com/remotion-dev/remotion) · [npm remotion](https://www.npmjs.com/package/remotion) · [Remotion docs](https://www.remotion.dev/docs) · [remotion.pro license pricing](https://www.remotion.pro/license) · [remotion.pro store](https://www.remotion.pro/store) · [Showcase](https://www.remotion.dev/showcase) · [Lambda cost example](https://www.remotion.dev/docs/lambda/cost-example) · [ElevenLabs pricing](https://elevenlabs.io/pricing)
