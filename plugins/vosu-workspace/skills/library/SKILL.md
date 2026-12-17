---
name: library
version: 1.0.0
description: |
  Organize the user's VOSU library: projects, folders, tags, review statuses, renaming, moving, trash and restore. Use when: "put these in a folder", "sort my uploads", "tag the client picks", "rename this project", "what's in my trash", "restore that file", "who has access to this project". NOT for brand kits (use the `brand-kit` skill) or layouts (use the `designs` skill).
---

# Organizing the library

Work only on files, folders and projects the user already has. Get file ids from
`show_media` or `list_uploads`; never guess an id.

## Rules

1. **Look before you change.** List the project (`list_projects`, `show_media`,
   `list_uploads`) and say what you found before moving or renaming anything.
2. **Folders:** `create_folder` accepts nested paths like `Social/Reels` and reuses
   existing names. `move_files` and `move_folder` need the destination to exist;
   folders nest at most 3 levels.
3. **Tags and statuses:** `tags_list` first. `tags_assign` never creates a tag, so
   ask, then `tags_create`. A review status is built in and replaces the old one.
4. **Delete only on request.** `trash_files` is for files the user named. Say what
   will go to Trash and that `restore_files` brings it back within the Trash
   window. Never trash to tidy up. `list_trash` shows what is there.
5. **Sharing:** `list_project_access` before `share_project` or `unshare_project`;
   state who gains or loses access and wait for a yes.
6. **Mistakes:** `undo_changes` reverses the last organizing change; offer it if a
   move or rename was wrong.

Report what changed in one short list: what moved where, what was renamed.
