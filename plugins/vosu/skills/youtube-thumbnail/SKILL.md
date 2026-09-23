---
name: youtube-thumbnail
version: 1.0.0
description: |
  High-click-through YouTube thumbnails and vertical video covers, generated with VOSU. Builds an honest curiosity gap, keeps a referenced face recognisable, and renders text that is legible at phone size. Use when: "make a YouTube thumbnail", "thumbnail for this video", "MrBeast-style cover", "Shorts cover", "video cover image", or "make my video clickable". NOT for the video itself (use the `generate` skill or the `animate-photo` skill), and NOT for product catalog shots (use the `product-photoshoot` skill).
argument-hint: "[video topic or title] [--face <image>] [--ratio 16:9|9:16]"
---

# YouTube thumbnail

Read the **`generate`** skill first — its cost, retry and polling rules apply here.

## Brief

Ask these together in one message:

1. **What the video is actually about** — the real topic, not the title
2. **The hook** — the single most surprising true thing in it
3. **A face?** — a photo of the presenter, if one should appear
4. **Ratio** — `16:9` for YouTube, `9:16` for Shorts / Reels / TikTok

If they supply a face, upload it with `upload_media` first (see
the `animate-photo` skill) and pass the returned URL as `image_url`.

## The one rule: the gap must be honest

A thumbnail works by opening a curiosity gap the video then closes. If it opens a
gap the video does **not** close, the click converts and the retention collapses —
which is worse for the channel than a boring thumbnail.

So: **never invent a claim.** No numbers, outcomes, records or reactions that
are not in the video. Build the gap from something true and under-stated instead.

- ✅ Video really does show a £12 lens beating a £2,000 one → "£12 vs £2,000"
- ❌ Nothing in the video is broken → a shattered-lens image

## What actually reads at thumbnail size

A thumbnail is judged at roughly 350×200 px on a phone, in a scrolling feed,
often next to a dozen others.

- **One subject.** One face, or one object. Two competing subjects read as noise.
- **Big.** The subject should fill 40–60% of the frame. Whatever you think is
  large enough, go larger.
- **High contrast between subject and background.** This is what separates it
  from the feed — more than colour choice.
- **At most 3–4 words** of text, if any. Six words is unreadable at size.
- **Clear expression** if there is a face — surprise, focus, delight. A neutral
  face carries no information at 350px.
- **No split-screen** unless the video is genuinely a comparison.

## Prompt structure

```
<subject and expression, filling the frame> ,
<what they are reacting to / holding> ,
<background: simple, high contrast, shallow depth> ,
<lighting: bright, punchy, clean> ,
<style: photographic, saturated, sharp>
```

Example:

> "A man in his thirties looking astonished directly at the camera, filling the
> left two-thirds of the frame, holding up a tiny plastic camera lens; behind him
> a clean deep-blue gradient background, bright punchy key light with a rim light
> separating him from the background, sharp photographic style, highly saturated"

### If a face is supplied

Pass it as `image_url` and say **"preserve the person's identity and facial
features exactly"** in the prompt. Identity drift is the most common failure —
the thumbnail stops looking like the channel.

### If text is wanted

Put the exact words in the prompt in quotes, e.g. `the words "£12 VS £2,000" in
bold heavy sans-serif at the right`. Use **`nano-banana-2`** or **`gpt-image-2`** —
they are markedly better at rendering legible text than the other models. Expect
to regenerate once or twice; text rendering is still the weakest area across all
of them.

Alternatively, generate the image clean and let the user add text in their editor,
where it will be pixel-perfect. Offer this — it is often the better answer.

## Model choice

- **`nano-banana-2`** — the default: highest quality, best text, best identity
  preservation from a reference
- **`gpt-image-2`** — when the concept is unusual and prompt-following matters
  more than polish
- **`grok-image`** — for a deliberately bold, stylized, high-contrast look

## Iterate on one thing

Generate **one** thumbnail and show it. Then change a single variable — the
expression, or the background, or the crop — per follow-up. Each render is a
charge, and changing three things at once tells you nothing about which one
helped.
