---
name: investigative-doc-editing
description: >-
  Investigative documentary, OSINT breakdown, and mystery video-essay editing
  pipeline synthesized from ENDEVR, RAINBOLT, and LEMMiNO. Use when the user
  wants a cinematic documentary edit, mystery/true-crime video essay, OSINT/Reddit
  evidence breakdown, or narrated commentary video with Ken Burns document cards,
  animated highlighter callouts, dark ambient tension scoring, and surgical sound design.
---

# Investigative Documentary & Mystery Essay Editing Pipeline

Synthesized from **ENDEVR** (broadcast investigative documentary), **RAINBOLT** (modern OSINT/screen investigation), and **LEMMiNO** (minimalist mystery video essay).

## Local Environment & Tool Paths

- **Python venv:** `.venv\Scripts\python.exe`
- **FFmpeg / FFprobe:** `.venv\Lib\site-packages\static_ffmpeg\bin\win32\ffmpeg.EXE` and `ffprobe.EXE` (NVIDIA `h264_nvenc` + `libass`)
- **Whisper (for narration alignment):** `faster-whisper` `large-v3` (CUDA `float16`, word-level timestamps)
- **No watermarks** unless explicitly requested.

---

## Core Visual Grammar (16:9 `1920x1080` or 9:16 Doc Shorts)

1. **Dark Forensic Palette & Grade:**
   - Canvas background: deep matte charcoal (`#0B0C0E`).
   - Desaturated/cinematic archival look (`eq=contrast=1.08:saturation=0.82`) + subtle vignette (`vignette=PI/4`) + light organic film grain (`noise=alls=3:allf=t`).
   - **Single surgical accent color** per video: crimson red (`#C62828`, LEMMiNO style) or amber yellow (`#F5B724`, RAINBOLT style) for highlights, underlines, and titles.
2. **Evidence & Document Cards (LEMMiNO / RAINBOLT Style):**
   - Place screenshots (Reddit posts, PDFs, articles, photos) inside a crisp thin-bordered frame (`2–4px` white/grey border) with subtle drop shadow over `#0B0C0E`.
   - Apply slow **Ken Burns push-in zooms** (`1.00x -> 1.07x` over 5–8s) so still evidence always breathes.
   - Sweep **animated highlighter bars / underlines** (`drawbox` or ASS vector/clip animation) left-to-right beneath key quoted sentences right as the narrator reads them.
   - Use clean **black redaction bars** over sensitive faces/names when mimicking classified/OSINT files.
3. **Title Reveals & Lower-Thirds:**
   - **Chapter / Mystery Title Cards:** Monochrome or heavily darkened background artwork + bold clean sans-serif/stencil title in the accent color, slow `0.4s` fade-in paired with a deep sub-bass hit.
   - **Clean Lower-Thirds:** Minimalist left-aligned `Name / Date / Source` tag for interviewees or archival clips — **no wall-to-wall Shorts captions** in 16:9 documentary mode.
4. **Rhythm & Cut Cadence:**
   - Intercut talking-head/interview footage with visual evidence B-roll every **3–6 seconds** (measured, deliberate pacing — never frantic jump-cuts).

---

## Core Audio & Sound Design Grammar

- **Zero meme SFX** (no vine booms, cartoon pops, metal pipes, or phonk).
- **Narration First:** Clean, consistent voiceover leveled to `-14 LUFS` (`loudnorm`) with `alimiter=limit=0.95`.
- **Dark Ambient Tension Bed:** Minimalist low cello/piano/synth drone sitting at `-20 dB` to `-24 dB`, smoothly ducked under narration via `sidechaincompress=threshold=0.03:ratio=4:attack=40:release=400`.
- **Signature Reveal Structure:**
  1. **Hook / Setup** over quiet ambient bed (or upbeat contrast montage like ENDEVR).
  2. **0.4–0.8s Silence Dropout** right before the twist line (*"And it begins with one post on Reddit."*).
  3. **Sub-Bass Riser -> Deep Cinematic Boom** on the exact reveal cut / title card.
- **Surgical Foley SFX:** Subtle mouse/UI clicks when highlighting web pages or files, soft camera shutter on archival photos, gentle paper/whoosh on document slides.

---

## Narrative Assembly Workflow

1. **Script / Narration Sync:** Transcribe voiceover or interview track with `faster-whisper` (`word_timestamps=True`) to lock visual evidence cues and highlighter sweeps to exact spoken phrases.
2. **Act Structure:**
   - **Cold Open (`0:00–0:25`):** Establish the mystery/stakes -> sub-bass riser + boom -> **Title Reveal**.
   - **Acts 1–N:** Chronological investigation intercutting narration/talking-head, highlighted evidence cards, archival B-roll, and timeline maps.
   - **Resolution / Lingering Question:** Drop music back to sparse piano/drone on final thought.
3. **Render & Verify:**
   - Encode `1920x1080` (`30fps` or `60fps`) via `h264_nvenc -preset p4 -cq 20 -pix_fmt yuv420p` + `aac -b:a 192k`.
   - Always `ffprobe` final output, visually inspect at least 1 evidence-card frame + 1 title card frame, and spot-check the narration-to-music ducking & reveal boom.
