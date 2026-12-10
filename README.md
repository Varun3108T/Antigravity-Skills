# Antigravity Skills

A curated collection of production-ready **Antigravity Agent Skills** (`SKILL.md`) for end-to-end local YouTube Shorts creation, Instagram Reels clipping campaigns, long-form YouTube highlight editing, and investigative documentary production — built for fast Windows + NVIDIA CUDA / NVENC workflows.

---

## Included Skills

| Skill | Format | What It Does |
|---|---|---|
| **[yt-shorts-creation](skills/yt-shorts-creation/SKILL.md)** | `9:16` YouTube Shorts (`1080x1920 @ 60fps/30fps`) + `16:9` Compilations | Retention & SEO-focused YouTube Shorts pipeline split into **3 calibrated sub-types**: (1) **[Gaming Stream Clipping](skills/yt-shorts-creation/references/gaming-stream-clipping.md)** (split-screen, mood-matched BGM/SFX, Aura/Phonk), (2) **[Motivational Shorts Clipping](skills/yt-shorts-creation/references/motivational-shorts-clipping.md)** (6 templates calibrated up to 4.48M views, including procedural book-highlighter reveals), and (3) **[Emotional Shorts Clipping](skills/yt-shorts-creation/references/emotional-shorts-clipping.md)** (5 templates calibrated up to 3.13M views, including `YOUvsU`-style `16:9` dark wisdom compilations) — plus matching thumbnails & per-clip SEO tags. |
| **[instagram-reels-creation](skills/instagram-reels-creation/SKILL.md)** | `9:16` Instagram Reels (`1080x1920 @ 60fps/30fps`) | Share-first & Loop-first Instagram Reels pipeline built for paid clipping campaigns (movie/TV promos, IRL Kick/Twitch streamers, dating/live shows). Handles strict IG UI safe zones, uncropped cinema/crowd cards, official brand logos/banners, commercially cleared/original audio, approved non-AI covers, and campaign captions/pinned comments. |
| **[gaming-highlight-making](skills/gaming-highlight-making/SKILL.md)** | `16:9` Widescreen (`1920x1080 @ 60fps`) | Turns multi-hour gaming livestreams into narrative long-form YouTube highlight episodes (20+ min) using YouTube's Most Replayed heatmap + captions, segment-only stream slicing, chapter cards, and matching `1280x720` high-CTR thumbnails. |
| **[investigative-doc-editing](skills/investigative-doc-editing/SKILL.md)** | `16:9` or `9:16` Documentary | Cinematic investigative documentary, OSINT breakdown, and mystery video-essay pipeline featuring dark forensic grading, Ken Burns evidence cards, animated highlighter sweeps, dark ambient sidechain scoring, and surgical reveal sound design. |
| **[davinci-resolve-editing](skills/davinci-resolve-editing/SKILL.md)** | Live DaVinci Resolve MCP (`37 tools`) | Live DaVinci Resolve editing, timeline assembly, color grading, LUTs, Fusion comps, and rendering via `davinci-resolve-mcp` + hybrid local CUDA Whisper/yt-dlp prep, with a living recipes log. |
| **[davinci-resolve-mcp-scripting](skills/davinci-resolve-mcp-scripting/SKILL.md)** | DaVinci Resolve MCP + Python Scripting | Connect to DaVinci Resolve via `davinci-resolve-mcp` and author, validate, install, or run in-app (`script_plugin`) and external (`DaVinciResolveScript`) Python automation scripts. |

---

## Repository Structure

```text
antigravity-skills/
├── README.md
└── skills/
    ├── yt-shorts-creation/
    │   ├── SKILL.md
    │   └── references/
    │       ├── gaming-stream-clipping.md
    │       ├── motivational-shorts-clipping.md
    │       └── emotional-shorts-clipping.md
    ├── instagram-reels-creation/
    │   └── SKILL.md
    ├── gaming-highlight-making/
    │   └── SKILL.md
    ├── investigative-doc-editing/
    │   └── SKILL.md
    ├── davinci-resolve-editing/
    │   └── SKILL.md
    └── davinci-resolve-mcp-scripting/
        └── SKILL.md
```

---

## Quick Start (Use in Antigravity)

Copy any skill folder (or all of `skills/`) into your workspace's `.agents/skills/` directory (or globally under `~/.gemini/config/skills/`):

```powershell
# Clone the repo
git clone https://github.com/Varun3108T/Antigravity-Skills.git

# Copy skills into your Antigravity workspace
Copy-Item -Recurse Antigravity-Skills\skills\* <your-workspace>\.agents\skills\
```

Antigravity automatically discovers `SKILL.md` files via progressive disclosure and loads the matching skill whenever you ask it to create YouTube Shorts, cut campaign-compliant Instagram Reels, assemble a highlight episode, or edit a documentary.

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

Each new skill lives in its own folder under `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name` and `description`), optional `references/` playbooks, local tool paths, workflow steps, and mandatory verification checks.
