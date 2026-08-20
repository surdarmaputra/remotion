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
| e. Edit existing video? | ⚠️ **Yes, programmatically** | Trim/cut/reorder/speed/overlay via code. **Not** a timeline NLE by default — Studio Visual Mode + Editor Starter ($600) add GUI editing |
| f. Verdict | 🟢 Strong for templated/automated channels · 🟡 Overkill for one-off vlogs · 🔴 Wrong tool for "type a prompt, get cinematic footage" | — |

### Honest limitations

- No text-to-video diffusion, no image generation, no voice — those are **external APIs you call**, Remotion only composites the result.
- Render is CPU/GPU-bound headless Chromium → long 4K videos are slow locally.
- Requires React/TypeScript. Agents lower this a lot, but debugging is coding.
- Not a click-and-drag NLE like CapCut/Premiere. Visual Mode ≠ full timeline editing.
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

## 5. Example showcase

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
