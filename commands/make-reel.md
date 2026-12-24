---
description: Generate a cinematic vertical reel via the Poppify MCP — photo-led or topic-led. Uses the poppify-build-reel skill for the canonical flow.
argument-hint: [photos or topic description]
---

The user wants to create a Poppify reel. Args provided: $ARGUMENTS

Invoke the `poppify-build-reel` skill and follow its flow:

1. If a call answers "needs authentication", ask the user to run `/mcp` → poppify → Authenticate and sign in with Google once; the connector then carries their account on every call (no `apiKey` to pass). A new wallet starts at 0 seeds; planning is free, and a paid step offers chat.poppify.ai's buy link (`buyUrl` — a $1.99/30-seed starter pack on their first purchase, skippable).

2. Pick the entry based on what the user provided. **Multi-brand user** (`portfolio_required`): ask which brand and pass `portfolioId` on `start_session` — the reel keeps that brand through render and publish; never `portfolio:{action:"switch"}` for one reel.
   - Photos (1–20, data URLs or http URLs) → `start_session({apiKey, portfolioId?, photos:{userWords, photos, goal, audience?, platform?}})` (`apiKey` / `portfolioId` are top-level) — `userWords` is REQUIRED and is their brief VERBATIM, never your paraphrase
   - Topic / brand intent (no photos) → `start_session({apiKey, topic:{userWords, topic, audience, goal}})` — `userWords` REQUIRED, verbatim (no `platform` — not in the topic schema, silently dropped). It plans ONE reel — there are no concepts to pick. **Topic-led sessions start with NO images**: the pictures it needs come back as one priced question — put it to the user (ask for 4–6 photos, and offer "I'll make N pictures · N×5 seeds"). Free first: place their photos or a `search {images}` match. A made picture attaches in the same call: `generate({sessionId, image:{slideIndex, prompt}})`. Without images `render` is refused BEFORE any charge (`slides_missing_images`).

3. Review the plan with the user — short, one line a shot, and say "shot", never "slide". Put any priced choice through `edit_session {choice}`, never a menu in prose. Default to ONE bulk call to apply any edits:
   ```
   edit_session({
     sessionId,
     expectedVersion: N,           // the N in the "DECK vN" line every response ends with
     commands: [
       {slide: {action: "set_text", slideIndex: 0, newText: "..."}},   // setting text turns that caption ON (captions are opt-in)
       {patch: {
         textColor: "#FFFFFF",         // or any hex
         textAnimation: "editorial",   // editorial | lower_third | karaoke
         videoEffect: "push_in",       // canonical vocabulary: push_in, pull_out, lateral_pan, vertical_pan, focus_pull, epic_parallax, static
         audioMood: "uplifting",
         audio: { source: "library", assetId: "..." }
       }}
     ]
   })
   ```

4. Use `search {images}` and `search {music}` BEFORE recommending `generate {image}` / `generate {music}` — library matches are free; generation is 5 seeds each. Attach images per shot by asset id from the deck view: `edit_session({commands:[{slide:{action:"set_image", slideIndex, asset:"G1"}}]})`, several at once with `edit_session({commands:[{slide:{…}}, {slide:{…}}]}) (one {slide} command per op)` — **not** the legacy pool and not by re-pasting URLs. Move one shot with `edit_session({commands:[{slide:{action:"move", asset:"P4", to:"first"}}]})`. To swap music, `edit_session({commands:[{patch:{audio:{source:"library", assetId}}}]})` — or `assetId:"M2"` for a track already in the session. When the user says what an asset IS ("that's the cover", "only an example", "don't crop it"), record it with `edit_session({commands:[{asset:{action:"set", asset, attrs:{...}}}]})` so later edits can't undo it.

5. When the user asks for the render (or says yes to the price you quoted — never in reply to a correction or a complaint): call `get_session` to confirm seed cost — pre-confirm it returns the exact price breakdown — then `render({ sessionId, apiKey })`. Poll `get_session` every 20–30 seconds. When complete, hand the `videoUrl` to the user first, with the note that it's valid ~7 days; "bring shot N to life" is the second option.

6. **Single-image reels**: when one image carries the whole reel, keep ONE `videoEffect` and set `continuousEffect: true` (opt-in, default `false`) so the camera makes one continuous move across the slides. Assigning a DIFFERENT effect per slide on a same-image run disables continuous smoothing and produces a visible reset at each cut.

7. **Live Motion.** On a reel that SELLS something (product, local business, app promo, brand identity) the moving treatment is the RECOMMENDATION — offer it first with its price, the 1-seed stills render second; `render` refuses with `motion_decision_unrecorded` until the choice is on record, and its question is keyed `1`/`2` with NO default, so a bare "yes" is not an answer. On any other reel it stays an upgrade offered after the baseline. To animate: `search {clips}` first (cache hits free), else `edit_session({commands:[{slide:{action:"set_motion_mode", slideIndex, motionMode:"live", userWords:"<their words>"}}]})` + `generate {video}` (10 seeds/clip). The server writes the motion; `suggest {live_prompt}` shows it and its price. When the server offers a "bring all N to life" menu, make the picked shots in ONE `generate({video:{slideIndexes:[…]}})`. Otherwise at most one live shot, usually the hook. For before/after transformations (`endFrameUri`), invoke the `poppify-live-motion` skill first — it needs a composition-locked end frame; the server directs the shot to it.

8. **Reel length is per-slide — no global knob.** Two DRIVERS: text length, or an explicit `edit_session({commands:[{slide:{action:"set_duration", slideIndex, duration:N}}]})` (2–15s captioned, 0.5–15s uncaptioned; works on ANY slide, overrides the text-length formula). Voiceover audio is an UNCONDITIONAL floor. A live clip plays in full BY DEFAULT — so an **8s morph slide holds all 8s** and you never pad a caption to keep it on screen — but an explicit `set_duration` deliberately TRIMS it. A photo held past 7 s is refused before charging (`still_held_too_long`): split the time across more shots or text cards instead of stretching one picture. A reel with no length asked is 7–15 s; quote `runtimeNote`. Lengthen a slide by writing more text OR set_duration.

9. **Optional consistency / before-after** (5 seeds/frame, same as an image): for the SAME subject across slides, `generate({image:{referenceAssetId|referenceImageUrl, prompt:"same subject, <new pose/scene>"}})` (consistent-frames mode) → `set_image`, animate normally. For a before/after transformation in ONE slide, `generate {image}` the "after" from the same reference, then `edit_session({commands:[{slide:{action:"set_motion_mode", ..., endFrameUri:<after url>}}]})` so the engine interpolates start → end (pass their sentence as `userWords`). Each frame is one intentional call — not a random batch. Send `endFrameUri` only for transitions, never for plain micro-motion.

For verification of the finished MP4, use `/poppify:verify-render`. For symptoms (wrong color, missing audio, etc.), use `/poppify:troubleshoot`.
