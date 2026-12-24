# Changelog

## 1.1.4 — 2026-12-24

- Claude Code signs in with Google once, like claude.ai: a tool call with no sign-in answers "needs authentication" (`/mcp` → poppify → Authenticate), and the connector then carries the account on every call — no `apiKey` for the agent to carry or drop. The `register` → `link` code flow stays for clients without OAuth.
- `publish` with no reel named answers the next step (make one first, or which of your reels) instead of an error.

## 1.1.3 — 2026-12-23

- No credential on the user's machine: the skills (and the server's instructions) never read or write the apiKey in a file. Sign the connector in with Google, or keep the key for the conversation.
- Sign-in flow: `account({register:{}})` returns a Google sign-in link; `account({wallet:{action:"link", code}})` returns the key. No anonymous wallets.
- Retired `smithery.yaml` (Smithery closed Oct 2026).
- Branding: AI Video, Motion, Slides.

## 1.1.2 — 2026-12-17

- `generate {clip}` is `generate {video}` (the live server has no `clip` branch, so the old examples failed). Without a `sessionId` it makes a standalone clip, from a photo or from words alone (text-to-video).
- Removed "tier awareness" from `poppify-build-reel`: there is one Poppify MCP tier, and every connector has generation.

## 1.1.1 — 2026-12-04

- How to get the finished reel: `videoUrl` is `https://poppify.ai/v/<jobId>`, a "Rendering" page until ready, then a 302 redirect to the MP4, kept 7 days. Download with `curl -sL` only after `get_session` says `complete`, and check the file is MP4 (not the HTML page). Updated `poppify-build-reel`, `poppify-render-debug` and `/poppify:verify-render`.

## 1.1.0 — 2026-11-28

Aligned with the live MCP server.

- Topic sessions plan ONE reel (no 5 concepts); the pictures they need come as one priced question.
- The server writes every shot's motion: pass the user's words as `userWords` (`liveAction` is deprecated); `suggest {live_prompt}` shows the direction and price. Interpolation is directed too; `overridePrompt` only when the directed shot is wrong.
- Live clips 3–15 s, 7 s by default; end-frame lengths read from `get_capabilities`. Default engine h3-max-turbo; audio by provider (seedance and kling 2.1 are video-only).
- "Bring all N to life" menu → one `generate({clip:{slideIndexes}})`; the stitch offer is gone.
- Spoken reels: `narrationDecision:"spoken"` and `render` narrates (`voiceId`, `narrationApproved`).
- Lengths: 7–15 s with no length asked; a photo holds at most 7 s; music is 15 or 30 s and loops.
- 1–20 photos; `apiKey` / `portfolioId` are top-level on `start_session`; made pictures and text cards attach via `slideIndex`.
- New: choices through `edit_session {choice}`, approved plans via `patch.plan`, render flags, and the newer branches (`generate {panels}`, `add_media {instagram}`, `search/add_media {page}`, `account {reels}`, `start_session {post}`).
- Seed packs: $5.99/100, $10/200, $25/500, $100/2,000 (mini pack retired).

## 1.0.0

Initial release.
