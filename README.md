# Poppify — OpenMediaRouter (MCP server)

**The best AI video, image, voice and music models at the lowest price — in one MCP.** Ask in your own words; Poppify routes it to the cheapest model that can do *all* of it (Veo, Kling, Seedance, Wan, MiniMax · Nano Banana, Seedream, Ideogram · ElevenLabs, Gemini TTS, Lyria), shows you the model and the price in seeds **before** anything is made, then posts it to Instagram, Facebook and YouTube.

<p align="center">
  <img src="assets/hero-anime.gif" width="240" alt="A 6-second anime clip made from one prompt with Kling 4.5 Preview on Poppify"/>
  <br/><sub>One prompt → this anime clip, Kling 4.5 Preview, 45 seeds. <a href="https://poppify.ai/video">See the same prompt on five models →</a></sub>
</p>

<p align="center"><b>⭐ If Poppify saves you time or money, star this repo</b> — it's how other agent users find it.</p>

## Install in 30 seconds

| Where | How |
|---|---|
| **Claude.ai / Claude Desktop** | Settings → Connectors → *Add custom connector* → `https://poppify.ai/mcp` |
| **Claude Code** | `/plugin marketplace add Poppify/poppify-claude-plugin` then `/plugin install poppify@poppify` |
| **Gemini CLI** | `gemini extensions install https://github.com/Poppify/poppify-claude-plugin` |
| **Any MCP client** (Codex, Cursor, VS Code, OpenCode…) | add the remote server `https://poppify.ai/mcp` (streamable HTTP, sign in with Google on first call) |

Planning, Motion cards, library music, downloads, publishing and scheduling are free. You only pay, in seeds, for what a model makes — and you see the price first.

## What it costs

Prices come from the live catalogue (`search {models}` lists every model with its price); a seed is 4–6.6¢ depending on the pack.

| You ask for | Router's pick | Seeds |
|---|---|---|
| A short AI video from a photo | MiniMax Hailuo 02 Fast, 6 s | from **5** |
| An anime clip from words, draft quality | Kling 4.5 Preview, 480p, 6 s | **12** (1080p: 45) |
| A poster with exact lettering | Ideogram v4 | **1** |
| A photoreal picture | Nano Banana 3 | **2** |
| A voiceover, any of 37+ languages | Gemini 3.8 Flash TTS / ElevenLabs v4 | **1–3** per 1,000 characters |
| A soundtrack | ElevenLabs Music (MiniMax backup) | **3** per 30 s |
| A finished reel (the edit: shots, captions, music, voice) | — | **1** to render |

Seed packs: $1.99 for 30 (first purchase), then $10 for 200, $25 for 500, $100 for 2,500. No subscription.

## What you can make

- **AI video** — text-to-video and image-to-video on the top models, one clip or a multi-shot reel.
- **Anime, ads, explainers, memories** — a finished 9:16 (or 16:9) reel from 1–20 photos or just a topic.
- **Pictures** — photoreal, lettered posters, the same character across shots from reference photos.
- **Voice and music** — narration in the right language, a soundtrack made for the reel.
- **Publish** — post now or schedule to Instagram, Facebook and YouTube from the same chat or agent. Free.

[Poppify](https://poppify.ai) also runs as a chat at [chat.poppify.ai](https://chat.poppify.ai) and as an iOS app, on the same wallet.

### Guides

Written for the formats people actually ask for:

- [AI video generator for small business](https://poppify.ai/research/ai-video-generator-small-business) — the three kinds of tool sold under one name, and which one composes reels from photos you already have.
- [How to make a before-and-after reel from photos](https://poppify.ai/research/before-after-reel-from-photos) — the four-beat structure, the shot list to take on the job, and where the reveal belongs.
- [Instagram reel ideas for food businesses](https://poppify.ai/research/food-business-reel-hooks) — 25 hooks mapped to customer personas, with spokes for [cafés](https://poppify.ai/research/instagram-reel-ideas-cafe), [bakeries](https://poppify.ai/research/instagram-reel-ideas-bakery), [restaurants](https://poppify.ai/research/instagram-reel-ideas-restaurant), [food trucks](https://poppify.ai/research/instagram-reel-ideas-food-truck) and [dessert shops](https://poppify.ai/research/instagram-reel-ideas-dessert).

## What's inside

| Component | Purpose |
|---|---|
| **MCP server** (`https://poppify.ai/mcp`, HTTP) | Twelve tools, one meaning each: `get_capabilities`, `start_session`, `get_session`, `search`, `suggest`, `generate`, `edit_session` (the ONE way to change a reel), `render`, `publish` (post now / schedule to connected channels), `account` (wallet, portfolio, channels, reels), `add_media`, `submit_feedback`. Most take exactly one branch key — `generate({image:{…}})`, `search({music:{…}})`. |
| **`/poppify:make-reel`** slash command | Guided session flow — photo-led or topic-led entry, free customization loop, paid confirm. |
| **`/poppify:troubleshoot`** slash command | Symptom triage when a render came out wrong. |
| **`/poppify:verify-render`** slash command | Optional (shell + ffmpeg): download + ffprobe + frame-extract verdict on a finished MP4. |
| **`poppify-build-reel`** skill | The canonical photo-led / topic-led flow — when to use which tool, where the free vs paid boundaries are. |
| **`poppify-text-card`** skill | Render a pixel-perfect text card (terminal frame, code, stat callout, headline) locally via HTML/CSS + a headless browser, cross-platform. Shell-capable clients only; shell-less clients let the composer draw the caption. |
| **`poppify-live-motion`** skill | Live-motion playbook — plain subject animation AND first/last-frame transitions (the server writes the direction from the user's words; composition-locked end frames, failure modes). |
| **`poppify-render-debug`** skill | Optional (shell + ffmpeg): download the finished MP4, run ffprobe, extract frames, surface a verdict. |
| **`poppify-troubleshoot`** skill | Decision tree: symptom → root cause → action for missing audio, wrong colors, dropped captions, stuck renders. |
| **`poppify-schema-introspect`** skill | How to verify the deployed MCP schema when a parameter looks silently dropped. |
| **`poppify-schedule-optimizer`** skill | Engagement-optimized publishing — `recommendedSlots` (real engagement history vs platform norms), `scheduledAt:"best"`, slot assessment, multi-post spacing. |

## Install

In Claude Code:

```
/plugin marketplace add Poppify/poppify-claude-plugin
/plugin install poppify@poppify
```

That's it. After install:

1. Sign in with Google once: the first tool call answers "needs authentication" — run `/mcp`, pick **poppify**, choose **Authenticate**, and sign in in the browser. From then on every call carries your account (no API key to copy or paste); it is the same wallet on every surface (chat.poppify.ai, the app, every agent), and signing in finds your existing one if you have it. Everything free (planning, Motion cards, library music, downloads, publishing, scheduling) works at 0 seeds.
2. Use the `poppify-build-reel` skill (Claude will auto-invoke when you ask it to "make a reel") to drive the rest.

## What does it cost?

- **MCP install**: free
- **All non-generation tools** (search, suggest, edit_session, get_session, account — register, wallet balance / top-up / link, portfolio list/switch — and publish + schedule): **free**
- **`render`**: 1 seed base
- **`generate {image}`**: routed to the cheapest picture model that can make it — Ideogram v4 1 seed, Nano Banana 3 2, Seedream 2, Nano Banana 2 3 (1K)
- **`generate {music}`**: ElevenLabs Music (MiniMax Music 3 as backup), 3 seeds per started 30 s, made at the length you ask
- **`generate {narration}`**: 1–3 seeds per started 1,000 characters (Gemini 3.8 Flash TTS 1, ElevenLabs v4 turbo 2, v4 3); pass `model` to choose
- **`generate {video}`**: each model's own catalogue price for its length and resolution (from 5 seeds). Animates the subject *inside* a still (blink, breath, micro-gesture); on a live slide the clip supplies ALL the motion, camera included — no FFmpeg camera move is layered on it. On a **selling** reel (product, local business, app promo, brand identity) the moving treatment is the RECOMMENDATION, offered first with its price, and the 1-seed stills render is the cheaper alternative — `render` refuses with `motion_decision_unrecorded` until the choice is on record. On any other reel it stays an optional upgrade after the baseline. Cache hits via `search {clips}` are free. With no `sessionId` it is a standalone clip: from a photo (10 seeds), or from words alone (text-to-video, the model's own price — `search {models}` lists them). Standalone only: `polish:false` sends your prompt as written, with no Neon additions. **OpenMediaRouter** — pass `provider` (a curated model) or `model` (an open fal-catalogue endpoint id) together with `maxSeeds` (a whole-seed price ceiling) and it executes AT ONCE, no approval-card round trip, as long as that model can do the ask at or under that price; over price, or if it can't, you get the normal approval card instead, nothing charged.

Seed packs: a $1.99 starter pack for 30 seeds on your FIRST purchase only, then $10 for 200 (pack10, the default pick), $25 for 500, $100 for 2,500 (4¢ a seed). No free seeds on signup — buying happens in chat.poppify.ai, opened from `buyUrl`, and is always skippable.

## Generation as a workflow step

Generation is never the destination — it fills in what the library can't, *inside* a reel session. Always search the library first (free); generate only when there's no good match:

- **`search {images}`** / **`search {music}`** — search the existing royalty-free library first. FREE. Matches at score ≥ 40 generally beat fresh AI generation.
- **`generate {image}`** — fill a slide with a routed still (1–3 seeds). Workshop the prompt free via `suggest({image:{}})` first.
- **`generate {music}`** — add a music track to the reel, 3 seeds per 30 s. Workshop via `suggest({music:{}})` (free) first.
- **Voiceover** — record `narrationDecision:"spoken"` and `render` narrates each shot's line itself, 1–3 seeds per 1,000 characters (pass `voiceId` to pick a voice). `generate {narration}` stays for a voice made ahead of render.

Generated assets persist to your asset library, so they're reusable across future reels and discoverable on later searches.

## Manual install (without the plugin)

If you only want the MCP and don't want the skills:

```
claude mcp add --transport http poppify https://poppify.ai/mcp
```

You'll get the same tool surface, but Claude won't have the pre-loaded knowledge about when to call which tool or how to verify the finished video.

## Use it in OpenCode, Codex, Cursor and other agents

Poppify is a remote MCP server (`https://poppify.ai/mcp`), so any MCP client can use it — it is a **connector (MCP server), not a model provider**: your agent keeps its own model and calls Poppify's tools.

**OpenCode** — add it to `opencode.json` in your project, or `~/.config/opencode/opencode.json`. The key is `"mcp"`, not `"mcpServers"`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "poppify": {
      "type": "remote",
      "url": "https://poppify.ai/mcp",
      "enabled": true
    }
  }
}
```

Start a **new** OpenCode session (servers load at startup), then run `opencode mcp list` — it should show `✓ poppify connected`. Ask: *"make me a 20-second reel about my product launch"* — the agent signs you in with Google once (`account({register:{}})` → sign-in link), plans free, shows the price in seeds before anything is made, and can post to Instagram, YouTube and Facebook. Works with OpenCode V1 and V2. Full guide: [poppify.ai/mcp/opencode](https://poppify.ai/mcp/opencode).

**Codex** — `codex mcp add poppify --url https://poppify.ai/mcp`. Guide: [poppify.ai/mcp/codex](https://poppify.ai/mcp/codex).

**Cursor, Windsurf, Zed, Antigravity and any other MCP client** — add a remote (streamable HTTP) server at `https://poppify.ai/mcp`. Guides: [poppify.ai/mcp/others](https://poppify.ai/mcp/others), [poppify.ai/mcp/antigravity](https://poppify.ai/mcp/antigravity).

What it makes, in three families: **AI Video** (Veo, Kling, Seedance, Wan, MiniMax — OpenMediaRouter sends each shot to the cheapest model that can do it), **Motion** (kinetic typography cards — free) and **Slides** (your photos with camera moves, captions and music).

## Updates

The plugin uses semantic versioning. To get updates:

```
/plugin marketplace update poppify
```

Skill content evolves as the MCP surface evolves — we publish new versions when a tool surface changes meaningfully.

## Support

- **Bug reports / feature requests**: file via `submit_feedback({ apiKey, ... })` from inside any Claude session — the feedback flows directly to the Poppify team's triage queue.
- **GitHub Issues**: https://github.com/Poppify/poppify-claude-plugin/issues
- **Web**: [poppify.ai](https://poppify.ai) — the AI reels maker and video generator
- **MCP setup**: [poppify.ai/mcp](https://poppify.ai/mcp) — install in Claude, ChatGPT, Cursor or any MCP client
- **Research**: [poppify.ai/research](https://poppify.ai/research) — cost analysis, platform benchmarks, reel formats

## License

MIT — see [LICENSE](./LICENSE).
