# VOSU skills

Generate images, videos and 3D models with leading AI models — Nano Banana 2,
Seedream, Flux, Seedance, Veo, Kling and more — from inside your AI assistant,
billed to your existing [VOSU](https://vosu.ai) account and credits.

One plugin, packaged for **Claude** and for **ChatGPT / Codex**, both talking to the
same VOSU MCP server at `https://vosu.ai/mcp`.

## Install

**Claude Code**

```bash
/plugin marketplace add VosuAI/skills
/plugin install vosu@vosu
```

**Codex** — open this repository in Codex; it discovers
`.agents/plugins/marketplace.json`. Install `vosu` from the `vosu` marketplace.
Skills appear as `$vosu:generate`, `$vosu:animate-photo`, …

**ChatGPT** — find **VOSU** in the ChatGPT plugin directory, or add
`https://vosu.ai/mcp` as a connector in developer mode.

Nothing else to install. The first time a tool touches your account you'll be
asked to sign in to VOSU once.

## What you get

**Tools**, from the VOSU MCP server:

| Tool | Cost | Does |
|---|---|---|
| `check_balance` | free | Credits and plan status |
| `show_media` | free | Gallery of everything you've generated |
| `show_images` / `show_videos` | free | Gallery of one kind |
| `get_generation_status` | free | Check a job by id |
| `prepare_upload` | free | Claude uploads a file it can read (a chat attachment or local file) to a signed upload URL |
| `upload_media` | free | Upload panel for a file Claude cannot reach, get a hosted URL |
| `generate_image` | spends credits | Text → image, or edit an existing image |
| `generate_video_model` | spends credits | Text → video, or animate an image |
| `upscale_image` | spends credits | Make an existing image bigger and sharper without redrawing it (VOSU Upscaler by default) |
| `generate_3d` | spends credits (hundreds per model) | Image → textured 3D model (`.glb`) |
| `blender_*` (6 tools) | free | Drive your open Blender — **Claude and Codex only**, needs the VOSU Blender add-on signed in |

Every prompt passes a content-safety check before anything is charged.

**Skills**, which teach the assistant how to use those tools well:

| Skill | For |
|---|---|
| `generate` | General image, video and 3D generation — model choice, settings, cost rules |
| `animate-photo` | Turn a photo into a video, including one attached in chat |
| `product-photoshoot` | Studio and lifestyle product photography |
| `youtube-thumbnail` | High-CTR thumbnails and vertical video covers |

The assistant picks these up from what you ask; you can also invoke one by name
(`/vosu:generate` in Claude, `$vosu:generate` in Codex).

## Also in this repository: VOSU Workspace

`plugins/vosu-workspace` is a second plugin for organizing your VOSU workspace
(library, brand kits, editable designs, your open Blender scene). It has no
generation skills. Claude Code only:
`/plugin install vosu-workspace --marketplace VosuAI/skills`.

## Layout

```
.claude-plugin/marketplace.json    Claude marketplace         → ./plugins/vosu
.agents/plugins/marketplace.json   Codex / ChatGPT marketplace → ./plugins/vosu
plugins/vosu/
  .claude-plugin/plugin.json       Claude manifest
  .codex-plugin/plugin.json        OpenAI manifest (listing metadata)
  .mcp.json                        the VOSU MCP server — shared
  skills/                          the four skills — shared
```

One plugin directory carries both manifests, so the skills and the server
config exist once. Everything real — the tools, the interactive widgets, the
OAuth — lives in the MCP server, not here.

## Requirements

A VOSU account with available credits — sign up at [vosu.ai](https://vosu.ai).
Generation spends credits; browsing, status checks and Blender control are free.

## Development

```bash
claude --plugin-dir ./plugins/vosu            # load in Claude without installing
claude plugin validate ./plugins/vosu --strict
claude plugin validate . --strict
```

Edit a skill once in `plugins/vosu/skills/` — both platforms read the same file.
Refer to other skills by plain name (the `generate` skill), never by a
platform-specific slash or `$` form, so the text reads right everywhere.

## Links

- [VOSU](https://vosu.ai) · [MCP setup](https://vosu.ai/mcp)
- [Privacy policy](https://vosu.ai/policy/privacy) · [Terms of service](https://vosu.ai/policy/tos)
- Issues: [github.com/VosuAI/skills/issues](https://github.com/VosuAI/skills/issues)

## License

MIT — see [LICENSE](LICENSE).
