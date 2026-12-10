---
name: instagram-reels-creation
description: >-
  End-to-end local Instagram Reels creation pipeline (1080x1920) optimized for
  Instagram's Share-first & Loop-first algorithm and paid clipping campaigns
  (movie/TV promos, IRL Kick/Twitch streamers, dating/live shows, brand briefs).
  Handles strict campaign compliance, IG UI safe zones, brand logos/banners,
  commercially cleared/original audio, approved non-AI covers, and captions.
---

# Instagram Reels Creation Pipeline

## Local Environment & Tool Paths

- **Python venv:** `.venv\Scripts\python.exe`
- **yt-dlp:** `.venv\Scripts\yt-dlp.exe` (supports YouTube, Kick HLS `160p` proxy scan -> `1080p60` section download, etc.)
- **gdrive CLI:** `gdrive readonly ...` for approved Google Drive campaign folders, briefs, and official logos/banners.
- **FFmpeg / FFprobe:** `.venv\Lib\site-packages\static_ffmpeg\bin\win32\ffmpeg.EXE` and `ffprobe.EXE` (`libass` + NVIDIA `h264_nvenc`)
- **Whisper cache:** `~/.cache/huggingface/hub/models--Systran--faster-whisper-large-v3` (16kHz WAV via stdlib `wave` + `numpy`, `condition_on_previous_text=False`, CUDA `float16`)

## Instagram Reels Audience & Algorithm Rules

- **Primary growth drivers:** **DM Shares (Sends)** and **Average Watch Time / Looping Retention** (75%–120%+).
- **Target length:** **`12–30 seconds`** (tight `12–16s` loop cuts for IRL/hook clips; `20–32s` for movie/dating-show dialogue arcs; never exceed campaign max duration).
- **Instagram UI Safe Zones (`1080x1920`):**
  - Keep top hooks & brand logos inside **`y=120–480`** (clear of IG's top status bar).
  - Keep bottom subtitles, CTAs, and campaign banners **above `y=1560`** so Instagram's username, caption, and audio bar (`y=1580–1920`) never cover them.
  - Keep right-side elements clear of IG's like/comment/share buttons (`x > 920` in the lower half).

## Framing & Visual Layouts (Platform-Native)

1. **Cinema Card (Movies / TV / Trailers — e.g. Tubi, Westerns):**
   - Strip baked-in letterbox bars first (e.g. `2.39:1` -> `crop=1920:804:0:138`).
   - Place the full uncropped widescreen frame centered over a blurred, darkened matching backdrop with sleek hairline borders so no faces, subtitles, or tabloid pop-ups get cut off.
   - Clean Instagram-native **Super / Hook** in top safe zone + synced word-highlighted captions + subtle release/streaming tag above `y=1540`.
2. **IRL Streamer / Live Crowd Card (Kick / Twitch / Offline Shows — e.g. NotIkee, Rivet Live):**
   - Center-crop `4:3` or `1:1` (`1080x810` to `1080x1024`) over a blurred dark matching backdrop so multiple people/crowds stay 100% in frame.
   - Place required **official campaign banner or logo** (trimmed of excess whitespace) cleanly in its designated safe zone (top-right logo or bottom-center banner above `y=1560`).
   - Match accent colors (borders & active caption word) to the campaign's brand palette.

## Strict Campaign Compliance Workflow

Before cutting any campaign Reel, read the campaign brief in full and enforce every rule:
1. **Approved Footage Only:** Pull exclusively from the campaign's approved Drive folder or stream URL. Zero unrelated film/franchise imagery.
2. **Required Brand Assets:** Overlay the exact official logo/banner provided in campaign assets (never invent or alter brand marks).
3. **Audio Clearance Rule:**
   - If the brief requires **commercially cleared audio or original audio only** (e.g., Rivet Live, movie promos), use **100% clean original audio** normalized to `-14 LUFS` (`highpass=f=80,loudnorm=I=-14:TP=-1.5:LRA=11`) — **ZERO uncleared meme songs or personal-use trending audio**.
   - If SFX/BGM is allowed (e.g., IRL streamer clips), keep main dialogue clearly audible with `sidechaincompress` ducking and vary BGM/SFX across clips.
4. **Approved Non-AI Cover (`thumbnails/`):** Always export a matching **`1080x1920` JPG cover** directly from the approved Reel footage (compliant with "no AI-generated thumbnails/covers" rules).
5. **100% Organic Policy:** Never use botted views, fake comments, or engagement pods (they fail Insights audits and risk permanent platform bans).

## Mandatory Deliverables & Verification

1. **Rendered MP4(s):** `1080x1920`, `30fps` or `60fps`, `h264_nvenc`, `yuv420p`, AAC `192k` `48kHz`, `+faststart`.
2. **Approved Cover (`thumbnails/`):** Matching `1080x1920` JPG extracted from approved footage.
3. **Campaign Copy (`campaign_copy.md` + Inline in Chat Reply):** Always provide the **copy-paste compliant caption**, **exact required hashtags / `@mentions`**, **pinned comment**, **approved cover file**, and a concise **"Things to Do Before/After Posting" compliance checklist** directly in the final chat response for every Reel delivered (never hide it only inside a markdown file).
4. **Verification:** Run `ffprobe` + audio RMS check (confirming non-zero audio through the final second, especially when assembling `24fps`/`30fps` clips in a `60fps` Resolve timeline!) and visually inspect a rendered frame strip before delivering clickable `file:///` links.
