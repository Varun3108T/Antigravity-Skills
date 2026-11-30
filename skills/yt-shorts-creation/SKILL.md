---
name: yt-shorts-creation
description: >-
  End-to-end local YouTube Shorts creation pipeline (1080x1920, 60fps/30fps)
  with 3 dedicated sub-formats: (1) Gaming Stream Shorts, (2) Motivational
  Shorts, and (3) Emotional Shorts — plus matching 1080x1920 thumbnails,
  per-clip SEO tags, and pinned comments. Use whenever the user wants YouTube
  Shorts from gaming VODs, podcasts/business/mindset videos, or emotional clips.
---

# YouTube Shorts Creation Pipeline

## Local Environment & Tool Paths

- **Python venv:** `.venv\Scripts\python.exe`
- **yt-dlp:** `.venv\Scripts\yt-dlp.exe` (pass `--js-runtimes node` on YouTube)
- **FFmpeg / FFprobe:** `.venv\Lib\site-packages\static_ffmpeg\bin\win32\ffmpeg.EXE` and `ffprobe.EXE` (`libass` + NVIDIA `h264_nvenc`)
- **Whisper cache:** `~/.cache/huggingface/hub/models--Systran--faster-whisper-large-v3` (load 16kHz WAV with stdlib `wave` + `numpy`, `condition_on_previous_text=False`, CUDA `float16`)
- **Local Asset Bank:** `assets/sfx/` (catalog.json), `assets/bgm/` (catalog.json), `assets/bgm/phonk/`, `assets/stickers/` (`format=rgba` before scaling/overlaying)
- **No watermarks** on rendered clips or thumbnails unless explicitly requested.

## Core YouTube Shorts Retention Rules

- **Target length:** **`14–22 seconds`** (designed for **85%–105%+** average percentage viewed; avoid 40–60s clips that stall at 30%–38% retention).
- **0.0s Hook:** Persistent top hook banner visible from frame 1, inside YT Shorts safe zone (`y=185–240`).
- **Zero dead air:** Trim intros/setup and cut pauses `>0.25s` where appropriate.
- **Unique sound design:** Never repeat the exact same BGM across a multi-clip batch — match BGM & SFX to each clip's mood.
- **Strict ASS captions:** Strictly monotonic, non-overlapping timestamps (`end <= next_start`), Windows path escaping (`/` and `\:`).

---

## Sub-Format 1: Gaming Stream Shorts (`Stream Chaos`)

- **Framing:** Split-screen `1080x1920` (`60fps`, `h264_nvenc`) — Top `1080x960` facecam/VTuber avatar (`flags=lanczos,unsharp=3:3:0.5`) + `6px` white divider bar (`y=957`) + Bottom `1080x960` gameplay (`crop=1216:1080` positioned cleanly away from facecam/chat). **Always visually inspect a mid-clip frame per clip** before rendering because facecams shift across VODs.
- **Captions:** Bold uppercase `Arial Black` centered at `y=960` (automatically shifted to `y=1155` whenever a `260x260` 3D sticker bounces on the center seam), auto-censored swears (`F**K`, `SH*T`, `B*TCH`, `K*LL`), active-word color highlight.
- **Audio & Tiers:**
  - *Pro Meme / Mood-Matched:* Unique mood-matched BGM from `assets/bgm/` with `sidechaincompress` voice ducking + millisecond-timed SFX from `assets/sfx/` (`adelay`, `amix=normalize=0`, `alimiter=limit=0.95`).
  - *Aura / Phonk Montage:* Only when a clip genuinely fits Phonk/Chad/Clutch hype — align `drop_sec` to climax, vivid HDR CC -> `0.14s` white flash -> dark high-contrast Aura CC + beat-synced camera shake + dual-layer neon glow captions.

---

## Sub-Format 2: Motivational Shorts (`Money Files` — Calibrated from 7 Viral References: `36K` to `4.48M` Views)

Focused on **money, status, discipline, resilience, and high-status mindset** (`10–27s`, `30fps`/`60fps`, zero goofy meme SFX or stickers). Support 5 proven templates:

1. **Template 2A — 2-Act Contrast Quote Edit (Struggle -> Golden-Hour Triumph)** *(ref `-pK4ygobZmk`, 54.8K, `23s`, `60fps`)*:
   - Act 1 (`0–8s`): dim, low-saturation moody icon footage + centered crisp white uppercase quote (`REAL MEN DON'T RUN FROM PAIN`).
   - Act 2 (`8–22s`): beat-drop cut into warm golden-hour triumph footage + centered glowing gold payoff quote (`THEY GROW THROUGH IT !`).
2. **Template 2B — White-Strip Header "Power of Money" Visual-Twist Clip** *(refs `S-y2OZwa7Mw` 4.48M, `aV7PyHJFlNg` 2.26M, `6fJb-Edz_nY` 1.26M, `WsKp20wf3rI` 755K — `16–25s`, `30fps`)*:
   - Pure black `1080x1920` letterbox canvas with a **solid white title strip** directly above a crisp `1:1` / `4:5` video frame (clean bold black sans-serif quote, e.g. `'The Real Power of Money'` / `'Money Is Everything in This World.'`).
   - Pure music-driven visual twist (ignored -> supercar/cash/luxury reveal -> instant shift in treatment) synced to dark bass-heavy Sigma/Phonk/slowed audio (zero spoken dialogue required).
3. **Template 2C — Black-Header "Harsh Reality -> Only Focus on Success" Flip** *(ref `eEOrPJGJF1Q`, 2.70M, `27s`, `30fps`)*:
   - Act 1 (`0–20s`): pure black top block with bold **white-box headline** (`A man with no money`) + yellow/white reality sub-lines over raw emotional footage.
   - Act 2 (`20–27s`): hard beat drop flipping the top text to **`That's why ONLY FOCUS ON SUCCESS`** (gold + bold white) over triumphant high-status/billionaire victory footage.
4. **Template 2D — Ultra-Short Dual-POV Contrast** *(ref `ToceJGB2g84`, 36K, `10.3s`, `60fps`)*:
   - Pure black letterbox over a `1:1` clip: Act 1 (`0–5s`, `POV: You got rich selling your soul...`) -> beat drop into Act 2 (`5–10s`, `POV: You got rich working hard and helping others...`) for 150%+ looping retention.
5. **Template 2E — Founder / Podcast Spoken Clip** *(for paid business/podcast RPM clipping campaigns)*:
   - `14–22s` max, aggressive dead-air jump-cuts (`>0.25s`), `0.0s` top curiosity hook, clean bold white + gold active-word captions, subtle dark ambient BGM (`-22 dB`, voice-ducked).

---

## Sub-Format 3: Emotional Shorts (Calibrated from 8 Viral References: `212K` to `3.13M` Views)

High-impact anime, superhero/comic, and cinema emotional edits (`17–55s`, **`60fps`** preferred) built around **slowed+reverb / melancholic music drops** and **cinematic `4:5` or `1:1` black-bar framing** (centered inside `1080x1920` pure black so faces, eyes, and artwork stay uncropped and filmic). Support 4 proven templates:

1. **Template 3A — Dark DM-Bubble Hook -> Beat-Drop Montage** *(ref `2qEqMviOsXc`, 1.56M views, 20s)*:
   - Pure black (`#000000`) dark-mode chat opener (`0–5.5s`, `#262626` rounded bubbles + rounded character image card) -> hard beat cut into cold desaturated blue/cyan slow-mo close-ups (`eq=contrast=1.22:saturation=0.55`).
2. **Template 3B — White Top-Banner Quote + Beat-Synced Loop** *(refs `zrmp2_AP5EQ` 334K, `1pmKrZ8QDVU` 212K, 17–18s)*:
   - Solid off-white top quote banner (`~16–18%` height, bold black uppercase or italic serif quote) directly above a `4:5` moody anime/cinema montage with beat-synced cuts every `1.5–2.5s`, ending back on Shot 1 for a seamless loop. Pure slowed+reverb music (no speech).
3. **Template 3C — Emotional Monologue Over Animated Comic / Art Panels** *(refs `vjR2TAmViIo` 951K, `AzkcvPtGyVw` 699K, 25–44s)*:
   - Heartbreaking character monologue over slow Ken Burns / zoom-pan comic panels or rain-lit artwork, with **minimalist center-screen glowing captions** (small crisp uppercase white/crimson/amber text with soft outer glow & fade-in, optional thin white top hook bar) building into a slowed+reverb or dark phonk beat drop.
4. **Template 3D — Iconic Movie-Dialogue Build -> Slowed+Reverb Beat-Drop Payoff** *(refs `1Sq9GfH0dao` 364K, `arhzwRBJ0Jw` 3.13M, `c6F6tjaahzA` 3.13M, 45–58s)*:
   - **Act 1 (`0–18s`):** Raw, emotional movie scene dialogue with **tasteful, small center-screen glowing white captions** (clean sans-serif, subtle letter-spacing, soft blur glow — zero thick gaming outlines) over rising slowed+reverb atmospheric music.
   - **Act 2 (`18–50s`):** Hard beat drop on the final cold/heartbreaking line -> `60fps` velocity-ramped high-contrast cinema montage with flash cuts synced to every bass/snare hit.
- **Audio & Polish:** Melancholic / nostalgic / slowed+reverb tracks (`-14 LUFS`, voice-ducked during Act 1 dialogue, full swell on Act 2 drop). **NEVER use goofy meme SFX, 3D emoji stickers, or neon gaming captions.**

---

## Mandatory Thumbnails, Metadata & Verification

1. **Vertical Thumbnails (`thumbnails/`):** Generate a matching **`1080x1920` JPG thumbnail** for every Short from a real peak-expression frame (vivid contrast + bold 2–4 word high-CTR hook text, zero watermarks).
2. **Upload Pack (`descriptions.md`):** Include per-clip **Title**, **Description**, **3–5 Hashtags**, **YouTube Studio Tags** (comma-separated), and a debate-bait **Pinned Comment**.
3. **Verification:** Run `ffprobe` on all rendered MP4s (`1080x1920`, H.264 + AAC 48kHz, target duration) and visually inspect a rendered frame strip AND the `thumbnails/` contact sheet before delivering clickable `file:///` links.
