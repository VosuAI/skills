---
name: blender-scene
version: 1.0.0
description: |
  Inspect and arrange the user's own open Blender scene through VOSU's named operations: read the scene, add a primitive, camera or light, move or scale an object, delete by name, capture the viewport. Use when: "what's in my Blender scene", "add a camera facing the product", "move the cube to the origin", "take a viewport screenshot". Needs Blender open with the VOSU add-on signed in.
---

# Blender scene

These tools act only on the scene the user has open, only on request.

## Flow

1. **Read first.** `blender_scene_summary` returns objects, cameras, the active
   camera and the selection. Do it before every edit so you work with what exists.
2. **Add:** `blender_add_object` (cube, sphere, cylinder, cone, torus, plane,
   monkey, empty, camera or light) with a name and location.
3. **Arrange:** `blender_transform` sets absolute location, rotation (degrees) and
   scale by exact object name. Only the fields you pass change.
4. **Look:** `blender_screenshot` captures the viewport or a named camera. Use it
   to check framing after a camera change. `blender_render_preview` makes a short
   viewport playblast of the user's animation.
5. **Remove:** `blender_delete` is irreversible. Name the objects and get a yes
   unless the user clearly asked.

If the tools report no Blender connection, tell the user to open Blender and
sign in to the VOSU add-on; do not retry in a loop.

There is no tool here that runs scripts or installs add-ons; if the request needs
one, say so and stop.
