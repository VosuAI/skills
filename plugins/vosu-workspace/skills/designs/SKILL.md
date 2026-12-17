---
name: designs
version: 1.0.0
description: |
  Build editable layouts in VOSU from the user's own pictures and text: posters, social posts, carousels, banners. Use when: "lay out a poster with my photo", "make a post with our logo and this headline", "resize this for stories", "export the design as a PDF". Text stays editable until export. NOT for organizing files (use the `library` skill).
---

# Designs

A design is an editable canvas: text, shapes, the user's pictures and the brand
kit logo. Pictures come from what the user supplies (`list_uploads`, a hosted URL)
or stock the user picks; this skill arranges media, it does not make it.

## Flow

1. `designs_create` with the format (poster, post, carousel, banner) and pages.
   Pass `brandKitId` if the user named a brand; see the `brand-kit` skill.
2. `designs_fonts` before choosing a font; use the family name verbatim.
3. `designs_add_blocks` (up to 30 per call, in paint order; later blocks sit on top).
   Colours are `#RRGGBB` or `brand:<kit colour>`.
4. `designs_state` with `preview: true` to look at a page. Fix what looks wrong
   with `designs_patch_blocks`; `designs_delete_blocks` only for blocks the user
   no longer wants.
5. `designs_check` before delivering: clipped text, low contrast, off-page blocks.
6. `designs_export` to PNG, JPEG or PDF. It saves to the user's uploads and returns
   a link.
7. `designs_resize` makes new editable copies for other formats; the original
   stays as it is.

A block that is locked refuses changes until the user wants it unlocked.
