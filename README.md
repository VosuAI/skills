# VOSU skills

Generate images and videos with leading AI models — Nano Banana 2, Seedream, Flux,
Seedance, Veo, Kling and more — from inside your AI assistant, billed to your existing
[VOSU](https://vosu.ai) account and credits.

## Install for Claude Code

```bash
/plugin marketplace add VosuAI/skills
/plugin install vosu@vosu
```

Nothing else to install. The first time you use a tool that touches your account,
Claude shows a **Connect** card — sign in with VOSU once and you're done.

## What you get

**Tools**, from the VOSU MCP server:

| Tool | Cost | Does |
|---|---|---|
| `check_balance` | free | Credits and plan status |
| `show_media` | free | Gallery of everything you've generated |
| `show_images` / `show_videos` | free | Gallery of one kind |
| `get_generation_status` | free | Check a job by id |
| `upload_media` | free | Drop in a local image, get a hosted URL |
| `generate_image` | spends credits | Text → image, or edit an existing image |
| `generate_video_model` | spends credits | Text → video, or animate an image |

**Skills**, which teach the assistant how to use those tools well:

| Skill | For |
|---|---|
| `/vosu:generate` | General image and video generation — model choice, settings, cost rules |
| `/vosu:animate-photo` | Turn a photo into a video, including one attached in chat |
| `/vosu:product-photoshoot` | Studio and lifestyle product photography |
| `/vosu:youtube-thumbnail` | High-CTR thumbnails and vertical video covers |

Claude picks these up from what you ask; you can also invoke one by name.

## Layout

```
.claude-plugin/marketplace.json   the marketplace, listing every Claude plugin below
plugins/                          installable Claude Code plugin packages
  vosu/                             the VOSU connector + 4 task skills
platforms/                        platforms with no package format
  chatgpt/                          how to connect VOSU to ChatGPT, and what it needs
```

## Why only Claude has a package

Of the platforms VOSU targets, **only Claude Code has a packaged plugin format**.
Everything else consumes the MCP server URL directly:

| Platform | What ships |
|---|---|
| Claude Code | a plugin package — `plugins/vosu/` |
| Claude.ai / Desktop | the connector URL, added in settings |
| ChatGPT | the MCP server itself — see [`platforms/chatgpt/`](platforms/chatgpt/) |

So this repo is deliberately small. Everything real lives in the MCP server at
`https://vosu.ai/mcp` — the tools, the interactive widgets, and the OAuth. New
platforms get a folder under `platforms/` if they need no package, or under
`plugins/` if they do.

## Requirements

A VOSU account with available credits — sign up at [vosu.ai](https://vosu.ai).
Generation spends credits; browsing and status checks are free.

## Development

```bash
claude --plugin-dir ./plugins/vosu       # load without installing
claude plugin validate ./plugins/vosu --strict
```

Then `/reload-plugins` inside the session to pick up edits.

## Links

- [VOSU](https://vosu.ai) · [MCP setup](https://vosu.ai/mcp)
- [Privacy policy](https://vosu.ai/policy/privacy) · [Terms of service](https://vosu.ai/policy/tos)
- Issues: [github.com/VosuAI/skills/issues](https://github.com/VosuAI/skills/issues)

## License

MIT — see [LICENSE](LICENSE).
