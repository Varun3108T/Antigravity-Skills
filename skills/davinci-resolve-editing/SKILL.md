---
name: davinci-resolve-editing
description: >-
  End-to-end DaVinci Resolve live editing workflow via the davinci-resolve MCP
  server (37 tools). Use whenever the user asks to edit, cut, color grade, add
  Fusion effects/titles, mix audio, or render videos inside DaVinci Resolve, or
  wants to save new DaVinci Resolve editing techniques learned in this workspace.
---

# DaVinci Resolve Live Editing Skill

## Verified Local Setup (Windows + Resolve 21.0.3 Free)

- **DaVinci Resolve Build:** `21.0.3.7` (Free Edition) — **keep on `21.0.x` Free** (or upgrade to Studio); Resolve `21.1+` Free removed Python scripting.
- **MCP Server:** `davinci-resolve` (`davinci-resolve-mcp v5.7.14`, 37 compound tools) registered globally in `C:\Users\ASHWATHAMA\.gemini\config\mcp_config.json`.
- **Server Venv & Repo:** `c:\Users\ASHWATHAMA\Documents\Personal\davinci-resolve-mcp\venv\Scripts\python.exe` -> `src\server.py`.
- **In-App Bridge:** `127.0.0.1:49632` (`~/.config/davinci-resolve-mcp/bridge.json`).
  - Allowed media root: `C:\Users\ASHWATHAMA`
  - Allowed render output root: `C:\Users\ASHWATHAMA\Movies`
- **Session Reconnect Step:** Every time DaVinci Resolve restarts, open a saved project and click **Workspace > Scripts > `resolve_bridge`** once before invoking MCP tools.

## Core MCP Editing Workflow

Always inspect tool schemas in `C:\Users\ASHWATHAMA\.gemini\antigravity\mcp\davinci-resolve\<tool>.json` before calling `call_mcp_tool`.

1. **Pre-Flight Check:**
   - Call `project_manager(action="get_current")` or `project_manager(action="snapshot")` to verify live bridge connectivity and inspect current project/timelines.
2. **Project & Timeline Setup:**
   - Use `project_manager` (`create` / `load`) and `project_settings` to lock resolution & frame rate before adding clips:
     - **Shorts / Reels:** `1080x1920`, `30fps` or `60fps`
     - **YouTube Long-Form:** `1920x1080`, `60fps` or `24fps`
3. **Media Import & Organization:**
   - Use `media_pool` and `folder` to create clean bins (`Footage`, `BGM`, `SFX`, `Logos`, `Captions`) and import local files from `c:\Users\ASHWATHAMA\Documents\Personal\...`.
4. **Timeline Assembly & Precision Cuts:**
   - Use `timeline` and `edit_engine` to create timelines, place clips with exact in/out frames, trim dead air, align BGM bass drops to climax frames, and add markers (`timeline_markers`).
5. **Transforms, Color Grading, LUTs & Fusion:**
   - Use `timeline_item` for zoom/pan/crop/position/speed, `timeline_item_color` / `graph` / `lut` for cinematic color grades, and `timeline_item_fusion` / `fusion_comp` for animated titles, glow effects, and overlays.
6. **Render & Mandatory Verification:**
   - Use `render` / `render_presets` to configure H.264/MP4 output (into an allowed output root such as `C:\Users\ASHWATHAMA\Movies`), start the render job, wait for completion, and verify the rendered file with `ffprobe` + visual frame inspection before delivering clickable `file:///` links.

## Hybrid Pipeline (Best of Both Worlds)

Combine our fast local Python/CUDA tools with DaVinci Resolve:
- **Download & Transcribe Locally:** Use `yt-dlp` + `gdrive` + CUDA `faster-whisper` (`large-v3`) to download exact sections, generate word-timed `.srt` subtitles, and detect BGM bass-drop timestamps (`lowpass=f=180`).
- **Finish in Resolve:** Import the prepared clips, `.srt` captions, and BGM/SFX from `assets/` into DaVinci Resolve via `media_pool` for studio-grade color grading, smooth optical-flow speed ramps, Fusion titles, and Fairlight audio polish.

## Safety & Stability Rules

- Never switch to the Color page or call `restore_state` while playback is running (`PLAYBACK_ACTIVE` hang risk).
- Never close a project mid-render (pass `stop_render=true` first if cancelling).
- Call `project_manager(action="save")` after major edit milestones.
- No watermarks on outputs unless explicitly required by a campaign brief.
- **Codec Rule for Resolve Free on Windows:** Always use H.264 (`avc1`, `yuv420p`) or ProRes (`422`/`4444`) — avoid VP9/AV1-in-MP4 (`yt-dlp` format `616`/`399`) or Resolve's Deliver render will fail with `"Error decoding full resolution media"`. For `yt-dlp`, prefer `-f "bv*[vcodec^=avc1][height<=1080]+ba[ext=m4a]"`.
- **Animated Fusion Expressions Over Bridge:** `fusion_comp.add_keyframe` / `add_modifier` / `bulk_set_expressions` can hit `'BridgeProxy' object is not subscriptable` on `21.0.3` Free; the clean workaround is `timeline_item_fusion.export_comp` -> inject Fusion Lua `Expression` / spline into the `.comp` text -> `timeline_item_fusion.import_comp`.
- **Frame-Accurate Overlays:** Still PNGs expand to Resolve's default still duration on `append_to_timeline`; encode short flashes and timed title overlays as exact-frame ProRes 4444 Alpha `.mov` clips so they drop onto `V2`/`V3` frame-accurately.

## Learned Techniques & Recipes (Living Log)

*(Append newly tested Resolve MCP recipes, Fusion node graphs, color grades, speed-ramp curves, and render presets here as we build them together.)*

- **2026-12-03 — Live Bridge Verified:** Confirmed `DaVinci Resolve 21.0.3.7` Free + `resolve_bridge` (`127.0.0.1:49632`) responds in `~8ms` via `davinci-resolve-mcp v5.7.14` (37 tools).

### Recipe 1 — Freeze-Frame Cutout Transition (Works 100% in DaVinci Resolve FREE)
*Reference: `eF-ux78ZI9o` (Calvin Uy)*
1. Place **Clip A** (base) followed by **Clip B** (clip with subject to cut out) on `V1`.
2. Duplicate **Clip B** onto `V2` and **Freeze Frame** its first frame.
3. On the **Color page**, use **Power Window** (Curve/Pen tool) to mask out the subject and connect the node's **Alpha Output** (or in Hybrid mode, export frame 1 -> run local Python segmentation/alpha cutout -> import transparent PNG onto `V2`).
4. Back on the **Edit page**, position the masked cutout **`4 frames` before Clip B starts** (overlapping the tail of Clip A).
5. **White Flash Pro Tip:** Slice **`1 frame`** off the start/end of the masked cutout clip and set its **Composite Mode to `Linear Dodge (Add)`** for a crisp 1-frame white flash pop right before Clip B hits.

### Recipe 2 — Animated Mask-Person Slide-In Transition
*Reference: `qbZ-X1ITRuI` (RESO\VED)*
1. Duplicate **Clip B** directly above itself on `V2` (`Option/Alt + drag`).
2. Isolate the moving subject on `V2`:
   - **Resolve Studio:** In **Fusion**, add **Magic Mask** -> draw stroke on subject at frame 0 -> Inspector: `Mode = Better`, `Refine Range = ~40` -> **Track Forward**.
   - **Resolve 21.0.3 Free Equivalent:** Use **Fusion Polygon/B-Spline Mask** (or Color page Power Window + Alpha Output + Tracker, or local Python alpha-matte PNG sequence imported to `V2`) to isolate the subject cleanly without Studio-only Magic Mask.
3. On the **Edit page**, extend **Clip A** (`V1`) **`5–10 frames` under Clip B's `V2` cutout** (shifting Clip B on `V1` forward by `5–10 frames` so Clip A plays behind the entering subject).
4. Park the playhead at the **cut point** (where Clip B begins on `V1`), select the `V2` masked subject, and set a **Position `Y` keyframe** (resting position).
5. Move to the **first frame of `V2`** and animate **Position `Y` off-screen** (below/above frame) with smooth Ease-Out so the cut-out subject flies smoothly into place right on the cut!

### Recipe 3 — Anime / Beat-Impact Shake Effect (Works 100% in DaVinci Resolve FREE)
*Reference: `uOy7fw4pMxs` (Zackichan — 15 Most Feared Titles in Fiction, `24fps`, `0.75s` beat grid)*

**Measured Physics:** Right on each beat cut, the frame jolts `±1.5–2.5%` (`±8–16 px` on `720×900`, or `±20–35 px` on `1080×1920`) with slightly stronger vertical bounce, then **exponentially decays to `0` within `0.25–0.30s`** (`6–7 frames` @ 24fps / `15–18 frames` @ 60fps), paired with subtle motion blur and a `1.06× → 1.00×` micro-zoom punch so it snaps cleanly to stillness before the next beat.

- **Method A — Edit Page `Camera Shake` Adjustment Clip (Fastest, Reusable Preset):**
  1. Place a **`6–8 frame` (24fps) / `15–18 frame` (60fps) Adjustment Clip** on `V2` aligned to the start of every beat cut.
  2. Apply **OpenFX -> Resolve FX Transform -> `Camera Shake`**.
  3. Recommended settings:
     - `Motion Scale`: `0.45 – 0.65` (tight anime punch) or `0.90 – 1.20` (heavy Phonk bass drop)
     - `Speed Scale`: `1.8 – 2.5` (fast twitch, not slow handheld)
     - `Pan Amplitude`: `0.35`, `Tilt Amplitude`: `0.50`, `Rotation Amplitude`: `0.10 – 0.20`
     - `Motion Blur`: `0.45 – 0.60`
     - `Edge Behavior`: **`Reflect`** (eliminates black borders without cropping)
  4. **Decay Spline (Crucial):** Keyframe `Global Blend` (or `Motion Scale`) from **`1.0` at frame 0 -> `0.0` at the end of the Adjustment Clip** with an **Ease-Out** curve. Option/Alt-drag this Adjustment Clip onto every beat cut!
- **Method B — Fusion `Transform` + `Shake` Modifier (100% Scriptable via MCP `fusion_comp`):**
  1. Insert a **`Transform`** node (`XF_ImpactShake`) between `MediaIn1` and `MediaOut1`.
  2. Set **`Edges = Mirror`** and enable **`Motion Blur`** (`Quality = 4`, `Shutter Angle = 180`).
  3. Attach a **`Shake`** modifier to `Center` (`Smoothness = 0.35`, `Min = 0.48`, `Max = 0.52`) and optionally `Angle` (`±1.5°`).
  4. Keyframe `Size` from `1.07 -> 1.00` (Ease-Out) and `Blend` from `1.0 -> 0.0` over the first `0.28s` of the clip.
- **Method C — Local FFmpeg/Python Hybrid Equivalent:**
  - Overscale clip `1.08×` and apply a damped sinusoidal `crop` (`exp(-10*t)*sin(2*pi*12*t)`) during the first `0.28s` after each beat cut.

### Recipe 4 — Keyflow / Alight Motion "3-GOATS" Anime Edit (Null-Rig Transitions, Aura Cutout Depth Cards & Staggered Intro)
*Reference: `QxhDlcQyrjQ` (Renji Sama — `16s`, `1:1` canvas, `"Montagem Zora" (Slowed Reverb)` + English narrator + Japanese anime voice-lines)*

**4-Act Structure & Timing Breakdown (`15.9s` total):**
1. **Act 1 — Staggered Rapid-Fire Intro (`0.0s – 2.6s`):**
   - 5–6 ultra-fast staggered character clips (`~0.35–0.45s` / `10–14 frames` @ 30fps each) introducing the "strong characters" while a deep narrator line plays (`"There are many strong shinobi in the world..."`).
   - Centered italic gold-glow caption in the lower-mid third.
   - Terminate Act 1 with a **TV Shut Down SFX** (`~2.6s`) hard-cutting into the hero reveal.
2. **Act 2 — Multi-Character Progressive Aura Reveal (`2.6s – 7.0s`):**
   - Hold on a single dark-moody composite hero frame featuring the 2–3 spotlight characters (`~4.4s`) with a slow push-in (`1.00× -> 1.08×`).
   - **Progressive Neon Rim-Glow:** Mask each character separately and ramp up colored neon outline auras (`SoftGlow` + `ErodeDilate` edge matte — e.g. purple/violet for Character A, gold/amber for Character B) right as the narrator finishes (`"...none of them come close to these three..."`).
   - Drop a huge kinetic keyword (`"GOATS"`) over the lower center right on the pre-drop bass riser (`~6.0s – 7.0s`).
3. **Act 3 — Beat-Drop Character Showcases with Null-Rig Transitions (`7.0s – 13.8s`):**
   - **Depth-Layered Cutout Opener (per character, `~0.5–0.7s`):** Sandwich huge bold glowing text (`V2`, e.g., character/editor name) **behind** a transparent-alpha character cutout (`V3`) with a thick colored neon outer glow (`Gold` for Naruto, `Purple` for Sasuke) so the character overlaps the text in 3D depth.
   - **Null-Object Camera Transition Rig (Keyflow/AM -> DaVinci Resolve Equivalent):**
     - In Keyflow/Alight Motion, every beat cut pairs a red `Null` layer to drive whip-zoom/slide/shake smoothly across the cut.
     - **In DaVinci Resolve 21.0.3 Free:** Place a **`10–16 frame` Adjustment Clip** (or Fusion `Transform` node `XF_NullRig` with `Edges = Mirror` + `Motion Blur`) straddling each cut:
       - Outgoing tail (`5–6 frames`): exponential **Ease-In** zoom (`1.00 -> 1.35`) or directional whip (`Center.X/Y` shift) with motion blur.
       - Incoming head (`8–10 frames`): exponential **Ease-Out** settle (`1.30 -> 1.00` or `0.78 -> 1.00`) + damped impact shake (`Recipe 3`).
       - Scriptable via `export_comp -> Lua Expression on Size/Center -> import_comp`.
   - **Anime Voice-Line + Eye-Glow Polish:** Mix each character's iconic Japanese voice line cleanly over the Phonk drop (`-4 dB` BGM ducking during speech) and punch key frames (e.g., Sharingan/Karma) with a `SoftGlow` + directional crimson/cyan light streak.
4. **Act 4 — 3D Metallic Outro Card (`13.8s – 15.9s`):**
   - Hard bass-impact cut to a 3D-extruded gold metallic title over a dark halftone/bokeh backdrop, snapping from perspective zoom-in to clean flat serif shimmer (skip or replace with user's own branding when producing clean edits).
