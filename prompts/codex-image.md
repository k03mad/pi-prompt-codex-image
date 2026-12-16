---
description: Generate or edit an image with Codex CLI
argument-hint: "[image URL or path] <description or edit>"
---

Request: $@

If the description is missing or the image to edit is unavailable, ask the user for it. If `codex` is not on `PATH`, explain that Codex CLI is required and stop.

Create a temporary working directory under `$PI_SESSION_TEMP` if set, otherwise use `mktemp -d`. Keep downloads and intermediate files there.

- To generate an image, set `source=''`.
- To edit an image, download it from the URL or resolve the local path before changing directories. Inspect the image and set `source` to its absolute path.

Set `prompt` to the image instructions. Preserve exact wording for any text in the image and include the requested dimensions. For edits, change only what the user asked for. Run from the working directory:

```bash
codex exec --ephemeral --skip-git-repo-check --sandbox read-only ${source:+-i "$source"} -- \
  "Use only the built-in image_gen tool. Return the absolute path to the PNG or an error. Task: $prompt" </dev/null
```

Inspect the PNG and check it against the request. Save it in the directory where the user invoked `/codex-image`. Choose a descriptive filename and never overwrite an existing file. Reply in the user's language with a link to the saved image and note any visible discrepancies.
