---
name: generate
version: 1.0.0
description: |
  General image and video generation through VOSU — picking a model, choosing settings, and spending credits safely. Use when: "generate an image", "make a video of...", "create a picture of...", "use VOSU to make", or any open-ended generation request. Also read this first from any other VOSU skill — it holds the cost and polling rules they all depend on. NOT for animating an existing photo (use the `animate-photo` skill), product catalog shots (use the `product-photoshoot` skill), or video covers (use the `youtube-thumbnail` skill).
argument-hint: "[what to generate] [--video] [--model <name>]"
---

# Generating with VOSU

`generate_image`, `generate_video_model` and `generate_3d` are the tools that
**spend the user's credits** — `generate_3d` costs hundreds per model, so always
say the price first. `check_balance`, `show_media`, `show_images`, `show_videos`,
`get_generation_status` and `upload_media` are free.

To improve a picture the user already has (upscale, sharpen, enhance, "make it
better"), call `upscale_image`, never `generate_image`: every `generate_image`
model repaints the picture and changes faces, text and details.

## The three rules that matter most

These apply to every VOSU skill, not just this one.

### 1. Say the price before you spend it

If the user has not generated yet in this conversation, call `check_balance`
first and tell them the cost. `generate_video_model` charges **per second**, so
its `duration` is the price.

### 2. Never re-call a generate tool to "retry"

A generate call returns immediately with a job id and opens a live widget. If the
result has not appeared, the job is still running — it has not failed. Calling
again bills the user a second time for the same thing. Use
`get_generation_status` with the returned id instead.

### 3. After a generate call, stop

The widget **polls itself** and fills in when the render is done. Do not loop on
`get_generation_status`. Call it only when the user explicitly asks whether
something finished, or asks about an older job. Tell them it is rendering and
will appear above.

## Choosing a model

Both tools publish the current roster, with what each model is best for, inside
their own descriptions. **Read it there** — the roster changes and anything
written here would go stale. Omit `model` (or pass `"auto"`) to let the server
pick.

Rough shape at the time of writing:

- **Images** — `nano-banana-2` (highest quality, strong text), `nano-banana-lite`
  (fast/cheap), `gpt-image-2` (faithful prompt following), `flux-2` (fine detail),
  `seedream-v5-pro` (very high resolution, instruction editing), `recraft-v3`
  (logos, icons, vectors), `luma-photon` (photographic realism), `grok-image`
  (stylized), `z-image-turbo` (fast drafts)
- **Video** — `seedance-2.0` (default, 4–15s), `kling-3.0` (5/10/15s),
  `veo-3.1` and `veo-3.1-lite` (4/6/8s), `omni-flash` (4–10s), `grok-video` (1–10s)

## Settings

| Parameter | Tool | Notes |
|---|---|---|
| `prompt` | both | required |
| `aspect_ratio` | both | `16:9`, `9:16`, `1:1` … defaults to `16:9` |
| `duration` | video | **required** — drives the per-second charge |
| `resolution` | video | `720p` / `1080p` / `4k`; varies by model, costs more |
| `image_url` | all three | a hosted URL — see the `animate-photo` skill for chat attachments |

A value the chosen model does not support is **snapped to its nearest** and the
result says so. That is a safety net, not a licence to guess: a snapped duration
is a different price than the one the user agreed to. Pick a valid value up front.

## Writing the prompt

VOSU passes the prompt through to the model, so ordinary prompt craft applies:

- Lead with the subject, then setting, then lighting, then style
- Name concrete things ("shot on 85mm, shallow depth of field") over adjectives
  ("beautiful", "amazing")
- For video, describe **motion** — what moves, and how. A static description
  produces a near-static clip

## Afterwards

`show_media` opens a gallery of everything the user has generated (images and
video together, newest first), with its own pager, fullscreen and download. When
it is showing, do not also list the items out in text.
