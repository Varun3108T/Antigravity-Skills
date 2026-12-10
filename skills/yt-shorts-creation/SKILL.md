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

## Sub-Format 2: Motivational Shorts (`Money Files` — Calibrated from 9 Viral References: `35K` to `4.48M` Views)

Focused on **money, status, discipline, resilience, and high-status mindset** (`7–27s`, `30fps`/`60fps`, zero goofy meme SFX or stickers).
- **Auto-Select Highest-Dopamine Format:** When given raw footage or a quote brief, automatically choose whichever of the 6 templates below maximizes visual twist, retention, and dopamine.
- **Strict BGM Variety (User Song Library):** Always check `c:\Users\ASHWATHAMA\Documents\Personal` (root & `assets/bgm/motivational/`) for user-supplied songs first, auto-detect each track's `drop_sec`, and **never repeat the same BGM across consecutive edits**.
- **Closing Follow-Hook Card (Final `1.5–2.0s`):** End motivational Shorts with a crisp, minimalist dark-fade closing text hook (e.g. `"Follow or you'll probably never see this page again."`) to convert high-retention viewers into subscribers/followers.

1. **Template 2A — 2-Act Contrast Quote Edit (Struggle -> Golden-Hour Triumph)** *(ref `-pK4ygobZmk`, 54.8K, `23s`, `60fps`)*:
   - Act 1 (`0–8s`): dim, low-saturation moody icon footage + centered crisp white uppercase quote (`REAL MEN DON'T RUN FROM PAIN`).
   - Act 2 (`8–22s`): beat-drop cut into warm golden-hour triumph footage + centered glowing gold payoff quote (`THEY GROW THROUGH IT !`).
2. **Template 2B — White-Strip Header "Power of Money" Visual-Twist Clip** *(refs `S-y2OZwa7Mw` 4.48M, `aV7PyHJFlNg` 2.26M, `6fJb-Edz_nY` 1.26M, `WsKp20wf3rI` 755K, `psASWwpsaUk` 681K — `16–25s`, `30fps`)*:
   - Pure black `1080x1920` letterbox canvas with a **solid white title strip** directly above a crisp `1:1` / `4:5` video frame (clean bold black sans-serif quote, e.g. `'The Real Power of Money'` / `'Money Is Everything in This World.'`).
   - **Silent-Visual + BGM Bass-Drop Rule (CRITICAL):** **Mute 100% of the messy original talking audio** (`-an` on source) and tell the entire twist visually, carried 100% by a dark motivational/sigma BGM track from `assets/bgm/motivational/` (`mot_bgm1_psASW.mp3`, `mot_bgm2_aV7Py.mp3`, `mot_bgm3_Sy2OZ.mp3` — or slowed phonk). Time the **2–3s bass tension dip** right before the supercar/cash/status reveal so the **bass slam** hits on the exact frame the reaction flips!
3. **Template 2C — Black-Header "Harsh Reality -> Only Focus on Success" Flip** *(ref `eEOrPJGJF1Q`, 2.70M, `27s`, `30fps`)*:
   - Act 1 (`0–20s`): pure black top block with bold **white-box headline** (`A man with no money`) + yellow/white reality sub-lines over raw emotional footage.
   - Act 2 (`20–27s`): hard beat drop flipping the top text to **`That's why ONLY FOCUS ON SUCCESS`** (gold + bold white) over triumphant high-status/billionaire victory footage.
4. **Template 2D — Ultra-Short Dual-POV Contrast** *(ref `ToceJGB2g84`, 36K, `10.3s`, `60fps`)*:
   - Pure black letterbox over a `1:1` clip: Act 1 (`0–5s`, `POV: You got rich selling your soul...`) -> beat drop into Act 2 (`5–10s`, `POV: You got rich working hard and helping others...`) for 150%+ looping retention.
5. **Template 2E — Founder / Podcast Spoken Clip** *(for paid business/podcast RPM clipping campaigns)*:
   - `14–22s` max, aggressive dead-air jump-cuts (`>0.25s`), `0.0s` top curiosity hook, clean bold white + gold active-word captions, subtle dark ambient BGM (`-22 dB`, voice-ducked).
6. **Template 2F — Ultra-Short White-Strip Blackout -> Book-Page Highlighter Reveal** *(ref `eny8EwLlE9E` `DREAMIFY`, 35K+, `7.0–9.0s`, `50/60fps`, 100% copyright-free procedural)*:
   - Pure black `1080x1920` canvas with a solid white hook strip (`THE SECRET BEHIND / EVERY GREAT COMEBACK... 🔥`) above a `1:1` square frame.
   - **Act 1 (`0.0–2.2s` — Blackout Curiosity Hold):** White hook strip visible while the `1:1` square below stays **pitch black** during the BGM buildup so viewers hold to see the reveal.
   - **Act 2 (`2.2–7.0s` — Beat-Drop Spotlight & Highlighter Reveal):** On the exact beat drop, procedurally generated macro book-paper texture (Pillow grain + warm overhead radial spotlight sweep + `1.00x -> 1.04x` slow zoom) fades up from shadow, revealing crisp serif book print (`Georgia` / `Playfair`) with semi-transparent **neon yellow-green marker highlight** (`#C8E038`) for 130%–180% loop retention.

---

## Sub-Format 3: Emotional Shorts & Compilations (Calibrated from 9 Viral References: `212K` to `3.13M` Views)

High-impact anime, animated cinema, superhero/comic, and movie emotional edits (`17–55s` Shorts at **`60fps`**, plus optional `16:9` compilation variant) built around **slowed+reverb / melancholic music drops** and **cinematic `4:5` or `1:1` black-bar framing** (centered inside `1080x1920` pure black so faces, eyes, and artwork stay uncropped and filmic). Support 5 proven templates:

1. **Template 3A — Dark DM-Bubble Hook -> Beat-Drop Montage** *(ref `2qEqMviOsXc`, 1.56M views, 20s)*:
   - Pure black (`#000000`) dark-mode chat opener (`0–5.5s`, `#262626` rounded bubbles + rounded character image card) -> hard beat cut into cold desaturated blue/cyan slow-mo close-ups (`eq=contrast=1.22:saturation=0.55`).
2. **Template 3B — White Top-Banner Quote + Beat-Synced Loop** *(refs `zrmp2_AP5EQ` 334K, `1pmKrZ8QDVU` 212K, 17–18s)*:
   - Solid off-white top quote banner (`~16–18%` height, bold black uppercase or italic serif quote) directly above a `4:5` moody anime/cinema montage with beat-synced cuts every `1.5–2.5s`, ending back on Shot 1 for a seamless loop. Pure slowed+reverb music (no speech).
3. **Template 3C — Emotional Monologue Over Animated Comic / Art Panels** *(refs `vjR2TAmViIo` 951K, `AzkcvPtGyVw` 699K, 25–44s)*:
   - Heartbreaking character monologue over slow Ken Burns / zoom-pan comic panels or rain-lit artwork, with **minimalist center-screen glowing captions** (small crisp uppercase white/crimson/amber text with soft outer glow & fade-in, optional thin white top hook bar) building into a slowed+reverb or dark phonk beat drop.
4. **Template 3D — Iconic Movie-Dialogue Build -> Slowed+Reverb Beat-Drop Payoff** *(refs `1Sq9GfH0dao` 364K, `arhzwRBJ0Jw` 3.13M, `c6F6tjaahzA` 3.13M, 45–58s)*:
   - **Act 1 (`0–18s`):** Raw, emotional movie scene dialogue with **tasteful, small center-screen glowing white captions** (clean sans-serif, subtle letter-spacing, soft blur glow — zero thick gaming outlines) over rising slowed+reverb atmospheric music.
   - **Act 2 (`18–50s`):** Hard beat drop on the final cold/heartbreaking line -> `60fps` velocity-ramped high-contrast cinema montage with flash cuts synced to every bass/snare hit.
5. **Template 3E — `16:9` Dark Animated / Cinema Wisdom Compilation (`YOUvsU` Style)** *(ref `lgExGDsSdEU`, 710K views, `5–8 min`, `1920x1080 @ 30fps`)*:
   - Stitch 12–15 iconic emotional/philosophical animated or movie scenes (`25–45s` each) across `0.8s` fade-to-black transitions.
   - **Grade & Framing:** Dark desaturated filmic look (`eq=contrast=1.18:saturation=0.78`, crushed blacks, or full B&W on peak sorrow scenes) + heavy edge vignette + `2.35:1` letterbox or `4:3` rounded retro frame.
   - **Captions & Score:** Minimalist centered white captions (alternating bold italic sans-serif with soft shadow and thin white serif word-by-word reveals) over a continuous slowed+reverb ambient synth/piano bed sidechain-ducked under dialogue. *(Note: add 8–12s narrated philosophical bridges between clips when targeting AdSense monetization; pure compilations work best as organic affiliate/link-in-bio traffic funnels.)*
- **Audio & Polish:** Melancholic / nostalgic / slowed+reverb tracks (`-14 LUFS`, voice-ducked during Act 1 dialogue, full swell on Act 2 drop). **NEVER use goofy meme SFX, 3D emoji stickers, or neon gaming captions.**

---

## Mandatory Thumbnails, Metadata & Verification

1. **Vertical Thumbnails (`thumbnails/`):** Generate a matching **`1080x1920` JPG thumbnail** for every Short from a real peak-expression frame (vivid contrast + bold 2–4 word high-CTR hook text, zero watermarks).
2. **Upload Pack (`descriptions.md`):** Include per-clip **Title**, **Description**, **3–5 Hashtags**, **YouTube Studio Tags** (comma-separated), and a debate-bait **Pinned Comment**.
3. **Verification:** Run `ffprobe` on all rendered MP4s (`1080x1920`, H.264 + AAC 48kHz, target duration) and visually inspect a rendered frame strip AND the `thumbnails/` contact sheet before delivering clickable `file:///` links.
