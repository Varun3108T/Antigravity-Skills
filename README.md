# Antigravity Skills

A curated collection of production-ready **Antigravity Agent Skills** (`SKILL.md`) for end-to-end local video clipping, long-form YouTube highlight editing, and investigative documentary production — built for fast Windows + NVIDIA CUDA / NVENC workflows.

---

## Included Skills

| Skill | Format | What It Does |
|---|---|---|
| **[gaming-streamer-clipping](skills/gaming-streamer-clipping/SKILL.md)** | `9:16` Vertical (`1080x1920 @ 60fps`) | Converts YouTube VODs and livestreams into viral Shorts / Reels / TikToks with local `faster-whisper` (`large-v3`) CUDA transcription (English/Hindi/Hinglish), per-clip facecam/gameplay crop detection, meme SFX/BGM ducking, 3D emoji stickers, and **Tier 3 Brazilian Phonk / Aura** beat-drop edits. |
| **[gaming-highlight-making](skills/gaming-highlight-making/SKILL.md)** | `16:9` Widescreen (`1920x1080 @ 60fps`) | Turns multi-hour gaming livestreams into narrative long-form YouTube highlight episodes (20+ min) using YouTube's Most Replayed heatmap + captions, segment-only stream slicing, chapter cards, and matching `1280x720` high-CTR thumbnails. |
| **[investigative-doc-editing](skills/investigative-doc-editing/SKILL.md)** | `16:9` or `9:16` Documentary | Cinematic investigative documentary, OSINT breakdown, and mystery video-essay pipeline featuring dark forensic grading, Ken Burns evidence cards, animated highlighter sweeps, dark ambient sidechain scoring, and surgical reveal sound design. |

---

## Repository Structure

```text
antigravity-skills/
├── README.md
└── skills/
    ├── gaming-streamer-clipping/
    │   └── SKILL.md
    ├── gaming-highlight-making/
    │   └── SKILL.md
    └── investigative-doc-editing/
        └── SKILL.md
```

---

## Quick Start (Use in Antigravity)

Copy any skill folder (or all of `skills/`) into your workspace's `.agents/skills/` directory (or globally under `~/.gemini/config/skills/`):

```powershell
# Clone the repo
git clone https://github.com/Varun3108T/antigravity-skills.git

# Copy skills into your Antigravity workspace
Copy-Item -Recurse antigravity-skills\skills\* <your-workspace>\.agents\skills\
```

Antigravity automatically discovers `SKILL.md` files via progressive disclosure and loads the matching skill whenever you ask it to clip a VOD, assemble a highlight episode, or edit a documentary.

---

## Local Environment Setup (Windows + NVIDIA GPU)

```powershell
# 1. Create and activate a Python virtual environment
python -m venv .venv

# 2. Install core dependencies
.venv\Scripts\python.exe -m pip install --upgrade `
  yt-dlp static-ffmpeg faster-whisper numpy opencv-python Pillow `
  indic-transliteration nvidia-cublas-cu12 nvidia-cudnn-cu12 requests

# 3. Initialize static-ffmpeg (includes libass + h264_nvenc)
.venv\Scripts\python.exe -c "import static_ffmpeg; static_ffmpeg.add_paths()"
```

> **Windows CUDA Tip:** Register `.venv\Lib\site-packages\nvidia\*\bin` via a `.pth` file (`.venv\Lib\site-packages\_nvidia_cuda_dlls.pth`) so `ctranslate2` / `faster-whisper` automatically locates `cublas64_12.dll` and `cudnn64_9.dll` on every invocation.

---

## Contributing / Adding More Skills

Each new skill lives in its own folder under `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name` and `description`) plus clear local tool paths, workflow steps, and mandatory verification checks.
