---
name: gaming-streamer-clipping
description: >-
  End-to-end local gaming streamer clipping pipeline for converting YouTube VODs
  into viral 9:16 vertical split-screen Shorts/Reels/TikToks with matching
  1080x1920 thumbnails. Use when the user provides a YouTube link or gaming VOD
  to clip, transcribe (English/Hindi/Hinglish), add meme SFX/BGM, or render
  Brazilian Phonk / Aura montage edits.
---

# Gaming Streamer Clipping Pipeline

## Local Environment & Tool Paths

- **Python venv:** `.venv\Scripts\python.exe` (with `.venv\Lib\site-packages\_nvidia_cuda_dlls.pth` auto-registering `nvidia/*/bin` CUDA 12 DLLs for `ctranslate2` instead of `sitecustomize.py`, which can be shadowed)
- **yt-dlp:** `.venv\Scripts\yt-dlp.exe` (use `-4` to avoid IPv6 stalls, and pass `--cookies cookies.txt` when `cookies.txt` is present in the workspace for authenticated YouTube access)
- **FFmpeg / FFprobe:** `.venv\Lib\site-packages\static_ffmpeg\bin\win32\ffmpeg.EXE` and `ffprobe.EXE` (includes `libass` and NVIDIA `h264_nvenc`)
- **Whisper cache:** `~/.cache/huggingface/hub/models--Systran--faster-whisper-large-v3`
- **No watermarks** on rendered clips unless explicitly requested.

## Local Asset Bank (`assets/`)

- `assets/sfx/` — Categorized viral SFX (`impact/`, `suspense_reveal/`, `fail_sad/`, `comedy_reaction/`, `laugh/`, `transition_ui/`, `censor/`) indexed in `assets/sfx/catalog.json`.
- `assets/bgm/` — Mood-sorted BGM (`comedic_goofy/`, `hype_action/`, `dramatic_fail/`, `meme_general/`) indexed in `assets/bgm/catalog.json`.
- `assets/bgm/phonk/` — Full Brazilian Phonk / Aura tracks with buildup -> drop structure.
- `assets/stickers/` — Transparent 3D emoji PNGs (`skull.png`, `fire.png`, `laughing.png`, `face_with_symbols_on_mouth.png`, `ok_hand.png`). Always convert with `format=rgba` before scaling/overlaying (`pal8` compatibility).
- **Fetching new SFX/BGM:** Prefer `myinstants.com` public MP3 links (politely with delay) or `yt-dlp`, then sort into category folders and update `catalog.json`.

## Core Workflow

### 1. Download (1080p MP4)
Use `yt-dlp` with `--ffmpeg-location` pointing to the `static_ffmpeg` bin directory:
```powershell
.venv\Scripts\yt-dlp.exe -4 --ffmpeg-location "<static_ffmpeg_dir>" -f "bv*[height<=1080][ext=mp4]+ba[ext=m4a]/bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4]" --merge-output-format mp4 "<URL>" -o "source_video.mp4" --no-playlist
```
- **Multi-hour livestreams/VODs:** Inspect metadata and top timestamped comments first (`--skip-download --write-comments --extractor-args "youtube:max_comments=120,all,0,0;comment_sort=top"`), then download only the best candidate windows with `--download-sections "*START-END"` and `-o "raw_clips/seg_%(section_start)s.mp4"` (omit `--force-keyframes-at-cuts` so FFmpeg stream-copies quickly instead of CPU re-encoding).

### 2. Local Transcription (`faster-whisper` `large-v3`)
- Extract 16kHz mono PCM WAV via `ffmpeg`.
- If downloading from Hugging Face on Windows, set `HF_HUB_DISABLE_XET=1`.
- Load the WAV with stdlib `wave` + `numpy` (`np.frombuffer(..., np.int16).astype(np.float32) / 32768.0`) and pass the numpy array directly to `model.transcribe(..., word_timestamps=True, vad_filter=True)` on CUDA `float16` (bypasses PyAV `metadata_errors` incompatibility).
- Transliterate any Devanagari Hindi words to casual Romanized Hinglish via `indic_transliteration`.

### 3. Moment Selection & Per-Clip Crop Detection
- Select high-retention moments (20–40s or 30–60s as requested) based on hooks, reactions, comedy, or intense gameplay.
- **Always detect facecam bounds per clip** (extract a mid-clip frame and run edge detection) because multi-segment VODs shift facecam size/position.
- Crop gameplay (`1216x1080`) cleanly to the right of the facecam so zero chat or facecam bleeds into the bottom half.

### 4. Editing Tiers (All `1080x1920`, 60fps, `h264_nvenc`)

1. **Tier 1 — Clean Split-Screen:**
   - Top `1080x960` facecam (`flags=lanczos,unsharp=3:3:0.5`) stacked over bottom `1080x960` gameplay.
   - Bold uppercase `Arial Black` middle captions (`y=960`) with active word in yellow (`&H00FFFF&`) and context words in white (`&HFFFFFF&`), thick black outline + shadow.
2. **Tier 2 — Pro Meme Edit:**
   - Adds persistent top hook title banner, pop-in caption scale bounce, and auto-censored swears (`F**K`, `SH*T`, `K*LL`).
   - Mixes mood-matched BGM with `sidechaincompress` voice ducking + millisecond-timed SFX (`adelay`, `amix=normalize=0`, `alimiter=limit=0.95`).
3. **Tier 3 — Aura / Phonk Montage:**
   - Analyze Phonk track (`lowpass=f=180` RMS jump + onset autocorrelation) to find exact `drop_sec` and `beat_sec` (BPM).
   - Align buildup -> bass drop onto the clip's climax (`bgm_offset = max(0, drop_sec - climax_t)`), passing `-stream_loop -1` before shorter Phonk tracks so BGM never cuts out early.
   - Add `6px` white split-screen divider bar (`y=957`), vivid HDR CC -> `0.14s` white exposure flash at `drop_t` -> dark high-contrast Aura CC + beat-synced camera shake & brightness pulses.
   - Burn dual-layer neon glow ASS captions (blurred outer glow layer + sharp foreground; cyan setup, neon green italic hype, fiery red/yellow rage + `*WAIT FOR IT*` callout). Avoid Unicode emojis in `Arial Black` ASS text (Windows `libass` renders missing glyphs as boxes); use transparent 3D PNG stickers instead.
   - Overlay bouncing `260x260` 3D stickers on the center seam; automatically shift captions to `y=1150` while a sticker is active.

### 5. Vertical Thumbnails / Covers (`thumbnails/`)
- **Always generate a matching `1080x1920` JPG thumbnail/cover for every rendered clip** and save it in a `thumbnails/` subfolder alongside the rendered clips (e.g., `thumbnails/<clip_name>_thumb.jpg`).
- Pick the **peak reaction / climax frame** from the rendered clip (or build a crisp split-screen keyframe with vivid contrast, bold 2–4 word high-CTR hook text, and optional 3D sticker) — using real footage from the clip so it stays 100% compliant with clipping campaign rules that prohibit AI-generated covers.
- No watermarks on thumbnails unless explicitly requested by a campaign.

### 6. Mandatory Verification
- Enforce strict monotonic, non-overlapping ASS caption timestamps (`end <= next_start`) and escape Windows ASS paths (`/` and `\:`).
- Run `ffprobe` on all rendered MP4s to confirm `1080x1920`, H.264 + AAC, and target duration.
- Extract and visually inspect at least 2 rendered frames AND the generated `thumbnails/` contact sheet (checking caption overlap, sticker placement, crop alignment, and thumbnail readability) and spot-check the rendered audio mix before delivering clickable file links.
