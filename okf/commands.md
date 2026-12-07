---
type: Playbook
description: Offline and live checks for the userscript with expected healthy output.
tags: [commands, testing]
generated: { by: claude-code, at: 2026-12-07 }
---

# Commands

## Syntax check (verified 2026-12-07)

```bash
node --check ig-reel-downloader.user.js
```

Healthy: no output, exit 0.

## Copies in sync (verified 2026-12-07)

```bash
cmp ig-reel-downloader.user.js ig-reel-downloader-userscript.user.js
```

Healthy: no output, exit 0.

## Live check with sctl (not run; needs a browser session)

```bash
sctl page goto "https://www.instagram.com/reel/<shortcode>/"
sctl page eval "document.querySelectorAll('.igrd-item').length"
sctl page eval "document.querySelector('.igrd-meta').textContent"
```

Healthy [GUESS]: a count of 1 or more, and meta text naming the author and file count.
