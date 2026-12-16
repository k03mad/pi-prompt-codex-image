<p align="center">
  <a href="https://github.com/k03mad/pi-cmd-btw">btw</a> · <a href="https://github.com/k03mad/pi-cmd-context">context</a>
  │ <a href="https://github.com/k03mad/pi-tool-background">background</a> · <a href="https://github.com/k03mad/pi-tool-recall">recall</a> · <a href="https://github.com/k03mad/pi-tool-todo">todo</a> · <a href="https://github.com/k03mad/pi-tool-web">web</a>
  │ <a href="https://github.com/k03mad/pi-ui-bell">bell</a> · <a href="https://github.com/k03mad/pi-ui-clean-copy">copy</a> · <a href="https://github.com/k03mad/pi-ui-edit">edit</a> · <a href="https://github.com/k03mad/pi-ui-footer">footer</a> · <a href="https://github.com/k03mad/pi-ui-timer">timer</a>
  │ <a href="https://github.com/k03mad/pi-session-name">name</a> · <a href="https://github.com/k03mad/pi-session-temp">temp</a>
  │ <a href="https://github.com/k03mad/pi-openai-fast">fast</a>
  │ <a href="https://github.com/k03mad/pi-config-backup">backup</a>
  │ <a href="https://github.com/k03mad/pi-prompt-code-audit">audit</a> · <strong><code>image</code></strong>
</p>

# Pi Prompt Codex Image

Generate or edit images in [Pi](https://pi.dev) with [Codex CLI](https://developers.openai.com/codex/cli/). Describe a new image or give `/codex-image` a local file or URL and tell it what to change.

## Install

Install Codex CLI and sign in with an account that has access to image generation. Make sure `codex` is on your `PATH`.

```bash
pi install npm:@k03mad/pi-prompt-codex-image
```

Run `/reload` in an open session. If you already have a `codex-image.md` prompt, rename it or move it out of your prompts directory to avoid a command name conflict.

## Usage

```text
/codex-image Draw a square watercolor illustration of a lighthouse at dusk
/codex-image "photos/blue mug.png" Remove the background and keep the shadow
/codex-image https://example.com/poster.png Change the title to “Night Shift”
```

The prompt asks Pi to check the result, save the PNG in the directory where you ran the command without overwriting existing files, and return a link.
