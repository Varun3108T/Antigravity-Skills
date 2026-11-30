# Gaming Stream Clipping (YouTube Shorts Sub-Format 1)

End-to-end spec for turning gaming livestreams and VODs (YouTube, Kick, Twitch) into high-retention **`14–22s`** YouTube Shorts (`1080x1920`, `60fps`, `h264_nvenc`).

## Framing & Crop Detection
- **Always visually inspect a mid-clip frame per clip** before rendering because facecams and VTuber avatars shift size/position across VODs.
- **Top Panel (`1080x960`):** Tightly cropped facecam or VTuber avatar (`flags=lanczos,unsharp=3:3:0.5`), dead-centered with zero chat or HUD bleed.
- **Center Seam:** Crisp `6px` white divider bar (`y=957`).
- **Bottom Panel (`1080x960`):** Clean `1216x1080` gameplay crop positioned strictly away from facecam and chat overlays.

## Captions & Visual Polish
- **0.0s Hook Banner:** Persistent bold top hook banner (`y=195`, inside YouTube Shorts safe zone).
- **Kinetic Captions:** Bold uppercase `Arial Black` centered at `y=960` with active-word color highlight and auto-censored swears (`F**K`, `SH*T`, `B*TCH`, `K*LL`).
- **3D Stickers:** Convert `pal8` PNG stickers with `format=rgba` before scaling to `260x260` on the center seam; automatically shift captions down to `y=1155` while a sticker is active to guarantee zero overlap.

## Unique Sound Design (Never Repeat Templates Across a Batch)
- **Mood-Matched Pro Meme (Default):** Pick a **different, mood-matched BGM track** per clip from `assets/bgm/` (`comedic_goofy`, `hype_action`, `dramatic_fail`, `meme_general`) with `sidechaincompress` voice ducking (`loudnorm=I=-14`) + millisecond-timed viral SFX (`adelay`, `amix=normalize=0`, `alimiter=limit=0.95`).
- **Aura / Phonk Beat-Drop (Use Selectively for Clutch/Chad/Hype Moments):** Align Phonk `drop_sec` to the clip's climax (`bgm_offset = max(0, drop_sec - climax_t)`), transition vivid HDR CC -> `0.14s` white flash -> dark high-contrast Aura CC + beat-synced camera shake + dual-layer neon glow captions.

## Deliverables
- `1080x1920` `60fps` MP4 (no watermarks) + matching `1080x1920` high-CTR thumbnail in `thumbnails/` + `descriptions.md` (title, description, 3–5 hashtags, comma-separated YouTube Studio tags, debate-bait pinned comment).
