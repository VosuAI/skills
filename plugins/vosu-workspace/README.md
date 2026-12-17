# VOSU Workspace

Keep your [VOSU](https://vosu.ai) creative workspace in order from inside Claude.
It connects Claude to the account you already have; nothing else to install.

## Install

```bash
/plugin marketplace add VosuAI/skills
/plugin install vosu-workspace --marketplace VosuAI/skills
```

## What it does

| Skill | For |
|---|---|
| `library` | Projects, folders, tags and review statuses; rename, move, trash and restore your own files |
| `brand-kit` | Read a brand kit, fill it from a website, add logos and rules |
| `designs` | Lay out editable posters, social posts and banners from your own pictures and text, check them, export PNG or PDF |
| `blender-scene` | Inspect and arrange your own open Blender scene with named operations, and capture viewport shots |

It works on files and scenes you already have. It does not run code in your
Blender, and it asks before anything that deletes.

## How it works

No binary, no API key. The plugin points at the remote VOSU MCP server; the first
time a tool touches your account you sign in to VOSU through OAuth in the chat.
Blender control needs Blender open with the VOSU add-on signed in to your account.

## Support

[github.com/VosuAI/skills/issues](https://github.com/VosuAI/skills/issues) ·
[Privacy](https://vosu.ai/policy/privacy) · [Terms](https://vosu.ai/policy/tos)
