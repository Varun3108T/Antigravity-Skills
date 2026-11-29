---
name: gaming-highlight-making
description: >-
  End-to-end local pipeline for turning multi-hour gaming livestreams/VODs into
  long-form 16:9 YouTube highlight episodes (e.g., 20+ minutes, TheBurntPeanut
  narrative style) plus matching 1280x720 high-CTR YouTube thumbnails. Use when
  the user wants a long-form widescreen highlight video, full-stream recap,
  multi-chapter YouTube episode, or YouTube gaming thumbnail.
---

# Long-Form 16:9 Gaming Highlight Pipeline

## Local Environment & Tool Paths

- **Python venv:** `.venv\Scripts\python.exe`
- **yt-dlp:** `.venv\Scripts\yt-dlp.exe`
- **FFmpeg / FFprobe:** `.venv\Lib\site-packages\static_ffmpeg\bin\win32\ffmpeg.EXE` and `ffprobe.EXE` (NVIDIA `h264_nvenc` enabled)
- **Transition SFX:** `assets/sfx/transition_ui/whoosh.mp3`
- **No watermarks** on videos or thumbnails unless explicitly requested.

## Core Workflow

### 1. Inspect VOD & Avoid Downloading Multi-Hour Raw Streams
Always inspect metadata first (`--skip-download --print "%(title)s | %(uploader)s | %(duration)ss"`).
For long livestreams (2–10+ hours), **never download the entire raw VOD**. Instead:
1. Pull YouTube's **Most Replayed heatmap** + full **English auto-captions** in seconds:
   ```powershell
   .venv\Scripts\yt-dlp.exe --skip-download --write-info-json --write-auto-subs --sub-lang en --sub-format json3 "<URL>" -o "<scratch>\vod" --no-playlist
   ```
2. Parse `vod.en.json3` and `vod.info.json` (`heatmap`) into 30s bins, then score 90s windows using:
   - YouTube `heatmap` replay intensity (heavily weighted)
   - Action/comedy/drama keyword density + energetic speech pace (filter out quiet/BRB/looting stretches)
3. Greedily select non-overlapping top windows spaced across the entire stream and sort **chronologically** to preserve the story arc.

### 2. Narrative Structure (16:9 YouTube Style)
- **Cold Open (12–18s):** Start at `00:00` with the #1 Most Replayed climax moment (`heat = 1.00`).
- **Chronological Story Chapters:** Chain 90s highlight chapters to hit the target runtime (e.g., 16 × 90s = ~24 minutes for a `20+ min` request).
- **Clean 16:9 Presentation:** Keep full `1920x1080` 60fps widescreen gameplay + natural streamer avatar/facecam with zero clutter and no constant subtitles.
- **Minimalist Chapter Cards (`1.2s`):** Dark charcoal (`0x0B0D12`) card with bold centered `Arial Black` white title, smooth fade-in/out, and `whoosh.mp3` at `volume=0.35`.

### 3. Fast Segment-Only Download & NVENC Assembly
1. Resolve direct 1080p stream URLs with `yt-dlp -g -f "bv*[height<=1080][ext=mp4]+ba[ext=m4a]/bv*[height<=1080]+ba"` (refresh URLs halfway through large batches).
2. Stream-trim and normalize each segment directly with `ffmpeg` (`-reconnect 1 -reconnect_streamed 1 -ss <start> -t <dur>`):
   - Video: `scale=1920:1080:flags=lanczos,fps=60`, subtle `0.2s` fade-in/out, `h264_nvenc -preset p4 -cq 22 -pix_fmt yuv420p`
   - Audio: `aformat=sample_rates=48000:channel_layouts=stereo,alimiter=limit=0.95`, `aac -b:a 192k`
3. Losslessly concatenate all chapter cards and segments via `ffmpeg -f concat -safe 0 -i concat.txt -c copy -movflags +faststart`.
4. Provide a clean YouTube chapter timestamp table (`00:00` Cold Open, `00:16` Chapter 1, etc.) ready to paste into the video description.

### 4. High-CTR YouTube Thumbnail Creation
- Use the `image-generator` subagent with any user reference thumbnail + game/streamer details:
  - Movie-poster 16:9 composition: oversized expressive streamer/avatar focal point, dramatic split lighting (warm fiery/action left vs. moody atmospheric right), bold distressed game logo top-right, chaotic gameplay foreground left & right, **no watermarks or duration badge**.
- Inspect the generated image via `read_file`, save the full-res master, and export a YouTube upload-ready **`1280x720`** JPG (`scale=1280:720:flags=lanczos -q:v 2`, `<2 MB`) in the same output folder.

### 5. Mandatory Verification
- Run `ffprobe` on the final MP4 to verify `1920x1080`, `60fps`, H.264 + AAC, and target duration.
- Extract and visually inspect at least one chapter card frame plus early and late gameplay frames before delivering clickable `file:///` links.
