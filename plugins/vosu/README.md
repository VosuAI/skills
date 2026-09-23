# VOSU

Generate images, videos and 3D models with leading AI models from inside your
assistant, billed to your existing [VOSU](https://vosu.ai) account and credits.

This directory is the whole plugin, for both platforms:

| File | Read by |
|---|---|
| `.claude-plugin/plugin.json` | Claude Code / Claude |
| `.codex-plugin/plugin.json` | Codex / ChatGPT |
| `.mcp.json` | both — the remote VOSU MCP server, `https://vosu.ai/mcp` |
| `skills/` | both — `generate`, `animate-photo`, `product-photoshoot`, `youtube-thumbnail` |

Install instructions, the full tool list and requirements are in the
[repository README](https://github.com/VosuAI/skills#readme).

## How it works

No binary, no API key. The plugin points at a remote MCP server; the first time a
tool touches your account you sign in to VOSU through OAuth in the chat. The model
roster, per-model durations and resolutions are published live in each generate
tool's description, so nothing here goes stale.

Spending tools (`generate_image`, `generate_video_model`, `generate_3d`) state their
cost before running, and every prompt passes a content-safety check before anything
is charged.

## Blender tools

The `blender_*` tools let the assistant work in **your own open Blender**: inspect
the scene, add or move objects, take viewport screenshots and playblasts, and — for
anything the structured tools don't cover — run a `bpy` script or install a
single-file add-on. They act only when you have Blender open with the VOSU add-on
signed in to your account, only on your scene, and only when you ask. They are not
offered in ChatGPT, where there is no local Blender to drive.

## Support

[github.com/VosuAI/skills/issues](https://github.com/VosuAI/skills/issues) ·
[Privacy](https://vosu.ai/policy/privacy) · [Terms](https://vosu.ai/policy/tos)
