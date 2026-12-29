# Sergey Korzhakov | AI Video Production & Automated Media Pipelines

**Senior Video Editor · AI Video Director · Media Automation Engineer**  
**[Portfolio Website: sergeykorzhakov.pages.dev](https://sergeykorzhakov.pages.dev)** · Minsk, Belarus (UTC+3 · Remote worldwide)  
[korzhakovsergeywork@gmail.com](mailto:korzhakovsergeywork@gmail.com) · [YouTube](https://www.youtube.com/@sergeykorzhakov-ai) · [LinkedIn](https://www.linkedin.com/in/sergeykorzhakov-ai/) · Telegram `@SergeySergeevichBusiness`

I direct and edit commercial AI videos, 3D+AI hybrid visuals, and automated content pipelines. My workflow combines 8+ years of video editing (since 2018), Blender 5.3 staging and camera tracking, current AI video models, and Python/FFmpeg/Claude Code automation with automated quality checks before delivery.

> **Showreel 2026 (39 s, 16:9):** [Watch on YouTube](https://youtu.be/62M35xej4kM) · **Interactive Portfolio & Before/After Sliders:** [sergeykorzhakov.pages.dev](https://sergeykorzhakov.pages.dev)

---

## Selected Work

All links open directly on YouTube with instant playback.

### 1. Commercial Spec: Auto & Luxury — APEX Night GT & Chronograph Macro (10 s, 16:9)
- **Brief:** Deliver agency-grade automotive and luxury product shots without a studio shoot, keeping reflections, motion, and dial details physically clean.
- **Process & Stack:** 2K keyframe art direction in Nano Banana 3, controlled camera motion in Kling 4.5 Director mode, editorial 2K macro cut on the mechanical tourbillon, and custom sound design (hypercar Doppler flyby, Swiss mechanical ticking, water droplets) mastered at −14 LUFS.
- **Watch:** [YouTube (1080p, EN)](https://youtu.be/xvVbxfxoUlU)

### 2. Miniature St. Petersburg: 3D Street Inside Live Footage (13 s: Before/After + 5 s Final Shot, 16:9)
- **Brief:** Place a moving 3D miniature city (canal, Admiralty, moving tram) on the floor of a real palace hall with a new camera move while keeping the person unchanged.
- **Process & Stack:** Custom Python camera solver using feature points, architectural vanishing points, and floor plane (0.2–0.4 px reprojection error), BiRefNet matting in ComfyUI, clean-plate hall projection, Blender Cycles render with matched shadows, depth of field, motion blur, and grain. Source footage: Pexels 37410270. $0 in paid AI generation credits.
- **Output:** 13 s 16:9 showcase (3 s original footage, 3 s smooth wipe, 5 s full final shot, 2 s credits).
- **Watch:** [YouTube (1080p, EN)](https://youtu.be/9KtCFPxshfA) · [Case details](06-commercial-ai-video/#miniature-st-petersburg-3d-street-inside-live-footage)

### 3. Blender 3D Rig → Photorealistic AI Video (Rybak, 6 s, Before/After)
- **Brief:** Control facial acting, framing, and timing in AI video using 3D geometry instead of relying on text prompts alone.
- **Process & Stack:** 3D head rig based on ICT-FaceKit (MIT) animated in Blender, paired with an original 67-year-old fisherman character sheet and driven via Higgsfield Motion Control. SFX: Freesound CC0 1.0.
- **Output:** 6 s before/after split showing exact sync between the grey 3D rig and the photoreal output.
- **Watch:** [YouTube (1080p)](https://youtube.com/shorts/QekyX5ALjes)

### 4. NINE LIVES: 3D Character & Concert Show (30 s, 16:9)
- **Brief:** Keep one original character visually consistent across camera angles and concert lighting across a 30-second music sequence.
- **Process & Stack:** Character concept in local ComfyUI (Z-Image-Turbo), image-to-3D mesh in TRELLIS.2, IK rig and hand animation at the DJ decks in Blender 5.3, stage equalizer driven by the real audio spectrum of my own track, followed by a Seedance 2.5 `video_edit` finishing pass. Crowd intro shots from Pexels.
- **Output:** 30 s master with a built-in 9 s breakdown (concept, clay rig, before/after wipe).
- **Watch:** [YouTube (1080p, EN)](https://youtu.be/JpujODY0lc4) · [Case details](06-commercial-ai-video/#nine-lives-an-animated-character-and-a-concert-show)

### 5. NORD ROAST: Concept Coffee Commercial (20 s, 9:16, EN & RU)
- **Brief:** Build a vertical D2C-style product commercial from scratch (hook, pour, steam macro, packshot, discount offer) with no camera shoot.
- **Process & Stack:** Script and beat sheet, stills approved first in Nano Banana, cheap 480p motion tests, 1080p finals in Kling via Higgsfield, original music, sound mix (−14 LUFS), and mobile-safe typography.
- **Output:** 20 s commercial in English and Russian versions.
- **Watch:** [English version on YouTube](https://youtube.com/shorts/XluxoQDXju0) · [Russian version](https://youtube.com/shorts/DUhlK0gEDTA)

---

## More Commercial Samples

Additional concept work in [`06-commercial-ai-video/`](06-commercial-ai-video/):
- **ARKTIK:** vertical thermos concept ad (9:16) and 3:4 marketplace video covers (Nano Banana + Kling).
- **Nika:** recurring AI presenter with lip-synced Russian and English speech.
- **Mobile Game Hooks:** two 10-second UGC-style opening tests built without actors or locations.
- **Bilingual History Short:** one verified script rendered into both English and Russian cuts.

---

## Automated Production Pipelines (Code Included)

All pipelines run on a single workstation (RTX 3060 Ti, 8 GB VRAM) with Python, FFmpeg, local models, and Claude Code agents. [Watch Automated Pipelines Overview →](https://youtu.be/_pcVriqj_E0)

| # | Pipeline | What it does | Verified output |
|---|---|---|---|
| 1 | [Game News Video Factory](01-game-news-video-factory/) | JSON brief → script → ElevenLabs voiceover → animated infographics → word captions → automated QA → YouTube upload | 49 videos rendered in the first 4 days; 60+ total, Shorts + episodes up to 14.5 min ([Game Pulse News](https://www.youtube.com/channel/UCVTV79tn8Ap07EiKKa3qBng)) |
| 2 | [Music Lyric Shorts](02-music-lyric-shorts/) | ASR word-level alignment syncs sung lyrics to vertical cuts + full-album & 3-hour builds | 60+ Shorts + full albums ([World Metal Empire](https://www.youtube.com/channel/UCDw5DJxMjjiqrDTudBJrITg)) |
| 3 | [Local Image Generation](03-local-image-generation/) | Offline ComfyUI CLI (Z-Image-Turbo, FLUX.1 schnell, Apache-2.0 only) with prompt/seed/licence logging | 1,506 images at $0/image |
| 4 | [Blender → Roblox 3D Pipeline](04-blender-to-roblox-3d-pipeline/) | Procedural weapon meshes in Blender Python API → 4-angle QA renders → Roblox Studio import | 22 weapons × 6 skin rarities, 25 automated Studio test suites |
| 5 | [Live System Map](05-live-system-map/) | 2D/3D workstation activity map rebuilt every 10 minutes from logs with PII/secret stripping | Runs unattended via Task Scheduler |
| — | **Bilingual Documentary Pipeline** | Fact-checked historical scripts → consistent voice → academic-style paintings + maps → EN & RU cuts | 20 topics, 120 videos total (60 EN + 60 RU) on [Historical Facts DYK](https://www.youtube.com/@HistoricalFactsDYK) |

---

## Featured Game Project (Gamedev / 3D Track)

**[Sugar Bloom: Candy Battle Arena (Roblox)](https://www.roblox.com/games/130029142104592):** solo-built with Claude Code and Rojo (public Dec 2026). 20 arenas, 22 Blender-generated weapons, 9 classes, raid boss, 54 achievements, 25 Studio self-test suites, and a gameplay trailer/Shorts pipeline. Source is private.

---

## How I Work

- **Controlled generation:** stills approved first, cheap 480p motion tests next, 3D blocking where camera or action must be exact, 1080p renders only for approved shots.
- **Automated QA gates:** loudness (−14 LUFS / True Peak ≤ −1.5 dBTP), mobile safe areas, length checks, source link checks, frame contact sheets, and audio re-transcription before delivery.
- **Error registry:** written checklists and production error log so caught issues do not repeat.
- **Rights and privacy:** commercial-safe open models, licensed/original music, zero NDA client footage in public showcases.

## Stack

- **AI Video & Image:** Kling 4.5 · Seedance 2.5 · Veo · Higgsfield · Nano Banana 3 · ComfyUI (FLUX, Z-Image-Turbo)
- **Audio:** ElevenLabs · Suno · Qwen3-TTS · Whisper ASR · Demucs · Custom SFX (−14 LUFS)
- **Editing, Motion & 3D:** Premiere Pro · After Effects · DaVinci Resolve · CapCut · Blender 5.3 (Python API + MCP) · Figma · Illustrator
- **Automation & Code:** Python · FFmpeg · Claude Code (skills, sub-agents, MCP) · Luau / Rojo · three.js

## Contact

Website: [sergeykorzhakov.pages.dev](https://sergeykorzhakov.pages.dev) · Email: [korzhakovsergeywork@gmail.com](mailto:korzhakovsergeywork@gmail.com) · LinkedIn: [linkedin.com/in/sergeykorzhakov-ai](https://www.linkedin.com/in/sergeykorzhakov-ai/) · YouTube: [@sergeykorzhakov-ai](https://www.youtube.com/@sergeykorzhakov-ai) · Telegram: `@SergeySergeevichBusiness`

© 2026 Sergey Korzhakov. Portfolio review only; all rights reserved.
