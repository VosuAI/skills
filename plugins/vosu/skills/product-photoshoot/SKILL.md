---
name: product-photoshoot
version: 1.0.0
description: |
  Studio-quality product photography from a plain product shot — clean e-commerce cutouts, lifestyle scenes, and variant sets, generated with VOSU. Use when: "product photos", "make this look professional", "studio shot of my product", "e-commerce photos", "lifestyle shots for my product", "product on a white background", or when a user shares a product image and wants it to sell. NOT for animating the product (use the `animate-photo` skill), video covers (use the `youtube-thumbnail` skill), or open-ended image generation (use the `generate` skill).
argument-hint: "[product] [--style studio|lifestyle] [--ratio 1:1|4:5|16:9]"
---

# Product photoshoot

Read the **`generate`** skill first — its cost, retry and polling rules apply here.

## Brief before you generate

A product shoot fails on unstated assumptions, and every wrong guess costs
credits. Get these four before the first call. Ask them together, in one message,
rather than one at a time:

1. **The product** — a photo (usual) or a description. A photo is far better:
   it preserves the actual object.
2. **Where it will be used** — marketplace listing, website hero, social post, ad.
   This decides the aspect ratio more reliably than asking for one.
3. **Studio or lifestyle** — clean isolated product, or in a real setting with
   context and props.
4. **How many variants** — each one is a separate charge.

If the user gives a photo, run it through `upload_media` first (see
the `animate-photo` skill for why an attachment cannot go straight into `image_url`).

## Aspect ratio by destination

| Destination | Ratio |
|---|---|
| Marketplace / catalog listing | `1:1` |
| Instagram feed, Pinterest | `4:5` |
| Website hero, banner | `16:9` |
| Stories, Reels, TikTok | `9:16` |

## Prompt structure

Build the prompt in this order — it maps to how these models weight a scene:

```
<product, described exactly as it appears> ,
<surface / setting> ,
<lighting> ,
<camera and lens> ,
<mood / finish>
```

Worked example, studio:

> "A matte black ceramic coffee mug, centred on a seamless white cyclorama,
> soft large-source key light from the upper left with a subtle fill, shot on
> 85mm at f/8, crisp commercial product photography, true-to-life colour"

Worked example, lifestyle:

> "A matte black ceramic coffee mug on a warm oak kitchen counter beside an open
> notebook, morning window light raking from the right, shallow depth of field,
> shot on 50mm at f/2, calm editorial mood"

**Rules that keep the product truthful:**

- Never change the product itself — no invented logos, colours, or shapes. Say
  "preserve the product exactly" when working from a photo.
- Describe **light**, not "professional". "Soft large-source key from upper left"
  gets you a studio look; "professional photo" does not.
- Name the lens. It controls how much the product distorts.
- Avoid text in the image unless asked — and if asked, use `nano-banana-2` or
  `gpt-image-2`, which render text far better than the rest.

## Model choice

- **`nano-banana-2`** — the default here. Highest quality, and the best at
  keeping a referenced product faithful.
- **`seedream-v5-pro`** — when the user needs very high resolution, or wants
  edits described in plain instructions.
- **`flux-2`** — fine material detail: fabric weave, brushed metal, glass.
- **`luma-photon`** — the most photographic when realism matters more than control.
- **`recraft-v3`** — only for packaging mockups, labels, or vector-style assets.

## Variants

Generate **one image first and show it**. Only after the user approves the
direction should you produce the rest — each variant is a separate charge, and a
set of four in the wrong direction wastes four charges instead of one.

For variants, change **one** thing at a time (angle, or background, or lighting),
keeping the rest of the prompt identical. Changing several at once makes it
impossible to tell what produced the improvement.
