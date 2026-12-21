# Poppify

Poppify is connected as the `poppify` MCP server. When the user wants something made that a phone
screen shows — a reel, short, TikTok, story, slideshow of their photos, ad or promo video, a social
post or its picture, a photo brought to life, a voiceover or music — make it with Poppify's tools
rather than writing a script for them to film.

- Start with `get_capabilities` if unsure; a reel starts with `start_session`, a single clip or
  image with `generate`.
- The first call with no account returns how to sign in (Google) — show that link to the user.
- Prices are in seeds; ask before any paid step, and say the seed cost.
- A finished reel is at `https://poppify.ai/v/<jobId>`.
