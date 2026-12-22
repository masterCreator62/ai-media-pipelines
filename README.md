# AI Media Automation — Portfolio

[![Demo video preview](media/portfolio_demo.webp)](media/portfolio_demo.mp4)

**Demo video, 2:08** ([watermarked 720p file](media/portfolio_demo.mp4)) — the pipelines at work: a one-line request becomes a rendered Short, QA blocks a broken render until it is fixed, then music Shorts, local image generation and Blender → Roblox weapons. AI voice (edge-tts).

**Sergey** · AI-native media engineer ("vibe coder") · Python · ffmpeg · LLM agents · Blender · Roblox/Luau

I build automated content factories with AI coding agents (Claude Code): a script or a JSON brief goes in, a finished, fact-checked, branded video, image set or game asset comes out, together with upload metadata. Everything below runs on one consumer PC (RTX 3060 Ti, 8 GB VRAM) at near-zero running cost.

## New: commercial AI video

Eight finished works, December 2026. Click a preview to open the video.

| NINE LIVES, 3D character show | NORD ROAST, product ad | ARKTIK, marketplace video | Nika, AI presenter |
|---|---|---|---|
| [![NINE LIVES](06-commercial-ai-video/media/nine_lives.webp)](06-commercial-ai-video/media/nine_lives.mp4) | [![NORD ROAST](06-commercial-ai-video/media/nord_roast.webp)](06-commercial-ai-video/media/nord_roast.mp4) | [![ARKTIK](06-commercial-ai-video/media/arktik.webp)](06-commercial-ai-video/media/arktik.mp4) | [![Nika](06-commercial-ai-video/media/nika.webp)](06-commercial-ai-video/media/nika.mp4) |

| Game hook: a win on the bus | Game hook: hiding from mum | History Short, English | History Short, Russian |
|---|---|---|---|
| [![Game hook 2](06-commercial-ai-video/media/game_hook_2.webp)](06-commercial-ai-video/media/game_hook_2.mp4) | [![Game hook 1](06-commercial-ai-video/media/game_hook_1.webp)](06-commercial-ai-video/media/game_hook_1.mp4) | [![History EN](06-commercial-ai-video/media/history_en.webp)](06-commercial-ai-video/media/history_en.mp4) | [![History RU](06-commercial-ai-video/media/history_ru.webp)](06-commercial-ai-video/media/history_ru.mp4) |

[How each one was made](06-commercial-ai-video/). Previews carry a visible and an invisible watermark; clean masters go to clients.

## All pipelines

| | Pipeline | What it produces | Output so far |
|---|---|---|---|
| 1 | [Game news video factory](01-game-news-video-factory/) | News Shorts and 8–9 min long videos from official press kits: script → AI narration → animated infographics → captions → procedural music → automated QA → scheduled upload | 68 videos rendered since November 19, 2026; 64 published or scheduled on the channel |
| 2 | [Music lyric Shorts](02-music-lyric-shorts/) | Vertical Shorts for an AI-music channel, with sung lyrics synced on screen by speech recognition and alignment | 60+ Shorts, plus a full-album video, a 3-hour mix and one music video a day |
| 3 | [Local image generation](03-local-image-generation/) | Free, offline image generation (covers, icons, game art) with batch jobs and a licence log | 400+ images; commercial-safe Apache-2.0 models only |
| 4 | [Blender → Roblox 3D pipeline](04-blender-to-roblox-3d-pipeline/) | Procedural game weapons modelled in code, rendered for review, imported into a Roblox game with automated checks | 22 weapons with 6 skin rarities each, in a game that is now live (see below) |
| 5 | [Live system map](05-live-system-map/) | A 2D/3D "city" visualising an AI agent workstation, rebuilt every 10 minutes from live logs | Runs unattended via Windows Task Scheduler |
| 6 | [Commercial AI video](06-commercial-ai-video/) | Product ads, an animated 3D character, a recurring AI presenter, game hooks and a bilingual Short | 8 watermarked samples, December 2026 |

## Featured game: Sugar Bloom (Roblox)

[Play on Roblox](https://www.roblox.com/games/130029142104592) · [Discord](https://discord.gg/tTmb2wrrvx) · [YouTube](https://www.youtube.com/channel/UCLS0bKs7XWBHZcuAMA6x8rA) · [TikTok](https://www.tiktok.com/@sugarbloomgame) · [Instagram](https://www.instagram.com/playsugarbloom/)

A garden game with a team shooter inside it. You grow a candy garden, and its flowers drop weapons and skins; you take them into Garden Wars, a shooter with 20 arenas and four modes (free-for-all, team deathmatch, king of the hill, capture the flag). It went public on Roblox on December 7, 2026.

I have built it alone with Claude Code since mid-November 2026. The agent writes the Luau code in a Rojo project; I set the rules, play it, and decide what stays. What is in the game:

- 22 weapons and 9 classes, with balance numbers checked by simulation scripts before they go into the code
- weapon meshes generated in Blender from Python, 6 skin rarities per weapon, each with its own model
- a raid boss, weekend events, 54 achievements and battles of up to 20 v 20, with bots filling empty slots
- a kill announcer voiced with a local TTS model (Qwen3-TTS) and music synthesised in code, so there are no licensed tracks
- 25 self-test suites that run inside Roblox Studio, and a register of past bugs that is checked before every release
- a Discord server in 27 languages and short gameplay videos cut from bot matches recorded in the game

The game's source is private.

## Also running

[Historical Facts DYK](https://www.youtube.com/@HistoricalFactsDYK): a documentary channel about great battles in chronological order. Each day the pipeline makes one film and two Shorts from a fact-checked script: narration by one consistent voice (Qwen3-TTS, run locally), paintings in a 19th-century academic style from ComfyUI, animated maps, battle sound design and a loudness check. English is the main version; a Russian version is rendered alongside it. 7 days so far: 21 videos in each language.

## How I work

- **Agents write, I direct and verify.** I set the spec, constraints and acceptance checks; the coding agent implements them; an independent critic agent reviews facts, policy and quality before anything ships.
- **Every pipeline checks itself.** Loudness (−14 LUFS), safe areas for the Shorts UI, length against the title's promise, banned claims, source URLs that open, contact sheets of frames, transcription of the rendered audio. A video that fails QA does not get uploaded.
- **Cost-aware by default.** Free TTS, local diffusion models, procedural music (no Content ID claims), a local LLM router for bulk text work. Paid services only where they clearly win.
- **Rights first.** Only official press-kit material and my own generated assets; sources listed in every description; AI disclosure on AI music.

## Stack

Python (Pillow, NumPy, edge-tts, Qwen3-TTS) · ffmpeg (filter graphs, libass, two-pass loudnorm, Media Foundation H.264) · ComfyUI (Z-Image-Turbo, FLUX.1 schnell) · Blender Python API + Blender MCP · Roblox Studio, Rojo, Luau · three.js · browser automation of YouTube Studio · Claude Code with custom skills and sub-agents · local LLMs (LM Studio, OpenAI-compatible router)

## Certifications

In progress: Anthropic Academy (Claude Code in Action, Building with the Claude API), GitHub Foundations.

## Notes on the code

The scripts are shown as they run in production on my workstation, so paths point to local folders and some names are in Russian. Third-party footage, channel credentials and personal data are not included.

## Contact

GitHub: [masterCreator62](https://github.com/masterCreator62) · YouTube: [Game Pulse News](https://www.youtube.com/channel/UCVTV79tn8Ap07EiKKa3qBng) · [World Metal Empire](https://www.youtube.com/channel/UCDw5DJxMjjiqrDTudBJrITg)

© 2026 Sergey. Code shown for portfolio review; all rights reserved.
