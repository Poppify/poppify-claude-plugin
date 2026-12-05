---
name: poppify-render-debug
description: Verify a rendered Poppify reel by downloading the MP4, running ffprobe, and extracting sample frames. Use after render() returns videoUrl, OR when the user says: "check the video", "verify the reel", "is the render OK", "the video looks wrong", "missing audio", "no music", "no sound", "captions missing", "captions wrong color", "text is wrong color", "wrong duration", "video is too short", "video is too long", "no captions on slide N", or any similar verification / debugging request on a finished Poppify render. Produces a Markdown verdict table.
---

# Verifying a Poppify render

Once `get_session({ sessionId, apiKey })` returns `status: "complete"` with a `videoUrl`, run this verification BEFORE handing the URL to the user. `videoUrl` is `https://poppify.ai/v/<jobId>`: a "Rendering" HTML page until the reel is ready, then a 302 redirect to the MP4, kept 7 days from delivery. Verify, then hand it over with the 7-day note.

## Prerequisites

```bash
which ffprobe ffmpeg curl   # all three should exist
```

If ffmpeg/ffprobe are missing: `brew install ffmpeg` on macOS, `apt-get install ffmpeg` on Debian/Ubuntu.

## Step 1 — Download the MP4

```bash
mkdir -p /tmp/poppify-verify
curl -sL "$VIDEO_URL" -o /tmp/poppify-verify/render.mp4      # -L follows the redirect to the MP4
file /tmp/poppify-verify/render.mp4                              # must say "ISO Media" (MP4)
ls -l /tmp/poppify-verify/render.mp4   # should be ≥ 200KB for a 15s reel
```

If `file` says HTML, the reel is still rendering (the link serves a "Rendering" page until then): poll `get_session` until `complete` and download again. If the MP4 is < 50KB, the render produced an empty file, or the link is past its 7 days.

## Step 2 — ffprobe for the structural verdict

```bash
ffprobe -v error -print_format json -show_streams -show_format /tmp/poppify-verify/render.mp4
```

Check these fields against expectations:

| Question | Where to look | Expected |
|---|---|---|
| Has video? | `streams[].codec_type === "video"` | h264, 720x1280, ~24fps |
| Has audio? | `streams[].codec_type === "audio"` | aac, sample_rate 44100 or 48000 |
| Duration | `format.duration` | matches the sum of per-slide durations from `get_session view:"plan"` / `get_session` (text-length-driven; media floors play in full) within ±1s |
| Resolution | `streams[0].width` x `streams[0].height` | 720x1280 (vertical) |

If audio stream is missing: the session's `selectedAudio` likely had an empty `resolvedUrl`. Check `get_session`'s response for the session's audio attach state.

## Step 3 — Extract sample frames

Extract one frame per second to a thumbs directory:

```bash
ffmpeg -y -i /tmp/poppify-verify/render.mp4 -vf "fps=1" /tmp/poppify-verify/frame_%03d.png 2>/dev/null
ls /tmp/poppify-verify/frame_*.png
```

Read each frame with the Read tool (it accepts PNG paths) and verify visually:

- **Caption present?** Captions are opt-in: text appears only on shots whose text was set (`edit_session {slide}` set_text, or a text card). A shot with no text set renders wordless — not a bug.
- **Caption color matches request?** If user asked for `textColor: "#FFFFFF"` and you see another color, the schema-drop bug returned — file via `submit_feedback`.
- **Caption position matches `textAnimation`?** editorial → bottom serif lockup (small eyebrow over a gold rule, then a large hero line and a smaller support line); lower_third → broadcast plate bottom-left, lines staggering in behind a growing rule; karaoke → centred 2–3 line block with the spoken word in the accent colour. The large line should be the one the deck view showed as `large:Ln/m` (never a URL/domain).
- **Image content matches slides[i] intent?** If a slide's `copy` says "before" but the image is the "after" frame, the visual edits queue may have applied in wrong order.

## Step 4 — Produce a verdict for the user

Output a small Markdown table:

```markdown
| Check | Result |
|---|---|
| Video stream | ✅ h264 720x1280 @ 24fps |
| Audio stream | ✅ aac 44.1kHz, 30.0s |
| Duration | ✅ 30.2s, matches per-slide sum (29.8s) |
| Caption color | ✅ matches request (#FFFFFF) |
| Caption position | ✅ bottom lockup (editorial) |
| All slides have captions | ⚠️ slide 3 has no caption (intentional? check get_session view:"plan") |
```

If everything is green, hand the URL to the user with a note that it expires in ~7 days (save it before then). If anything is red, surface the specific failure and offer to re-render with a corrected patch.

## Common failure patterns

- **Audio stream missing.** Library audio attached without resolution OR the audio was attached with an `assetId` that's no longer in the library. Resolution: call `search {music}` for a fresh asset list, re-attach via `edit_session({commands:[{patch:{audio:{source:"library", assetId}}}]})`, then `render` again.
- **Duration drift > 1s.** Usually means a shot's committed line (`copy`) was rewritten shorter with no explicit duration, so the text-driven length computed below expectations. Resolution: write longer text (`edit_session {slide} set_text`), OR set an explicit per-slide hold via `edit_session({commands:[{slide:{action:"set_duration", slideIndex, duration:N}}]})` (2–15s captioned, 0.5–15s uncaptioned; any slide, overrides text-length). Note: voiceover audio is an unconditional floor and never truncates. A live clip is NOT — an explicit `set_duration` deliberately trims it, so a short live clip may be an edit rather than a bug.
- **Wrong caption color.** If `textColor` was requested but not applied, the MCP `edit_session {patch}` schema may be stale. Re-check current build via `poppify-schema-introspect` skill.
- **Captions baked into the image AND drawn by composer (double text).** Don't render text-heavy slides via `generate {image}` — the model bakes text into the image AND composer adds drawtext on top. Use HTML/CSS screencap + `add_media {upload}` instead, and pass `edit_session({commands:[{slide:{action:"set_text", newText:""}}]})` to skip composer text for that slide.

## Cleanup

```bash
rm -rf /tmp/poppify-verify
```
