# VOSU — Claude Code plugin

Generate images and videos with leading AI models inside Claude, billed to your
existing [VOSU](https://vosu.ai) account and credits.

## Install

```bash
/plugin marketplace add VosuAI/skills
/plugin install vosu@vosu
```

The first time you use a tool that touches your account, Claude shows a **Connect**
card. Sign in with your VOSU account once and the connection is remembered.

## Tools

| Tool | Cost | What it does |
|---|---|---|
| `check_balance` | free | Credits and subscription state |
| `show_media` | free | Gallery of everything you've generated |
| `show_images` / `show_videos` | free | Gallery of one kind |
| `get_generation_status` | free | Check a job by id |
| `upload_media` | free | Drop in a local image, get a hosted URL |
| `generate_image` | **spends credits** | Text → image, or edit an existing image |
| `generate_video_model` | **spends credits** | Text → video, or animate an image |

Generation tools open a live widget that polls itself — the result appears there when
it is ready.

## Models

The current roster is published in each generate tool's own description, so it stays
accurate as models change. At time of writing:

- **Images** — Nano Banana 2, Nano Banana 2 Lite, GPT Image 2.0, Z Image Turbo,
  Flux 2, Seedream v5 Pro, Recraft v3, Grok Image, Luma Photon
- **Video** — Seedance 2.0, Kling 3.0, Veo 3.1, Veo 3.1 Lite, Omni Flash, Grok Video

Pass `model: "auto"` (or omit it) to let Claude pick based on your prompt.

## Skills

Task recipes the plugin adds, on top of the tools:

| Skill | For |
|---|---|
| `/vosu:generate` | General image and video generation — model choice, settings, cost rules |
| `/vosu:animate-photo` | Turn a photo (including a chat attachment) into a video |
| `/vosu:product-photoshoot` | Studio and lifestyle product photography |
| `/vosu:youtube-thumbnail` | High-CTR thumbnails and vertical video covers |

Claude picks these up automatically from what you ask; you can also invoke one
directly by name.

## Requirements

A VOSU account with available credits. Sign up at [vosu.ai](https://vosu.ai).

## Support

Issues: https://github.com/VosuAI/skills/issues
