---
type: Reference
description: Design decisions evident in the code and AGENTS.md.
tags: [decisions]
generated: { by: claude-code, at: 2026-12-07 }
---

# Decisions

- Decode shortcodes locally. The old `?__a=1&__d=dis` endpoint needs auth and often returns HTML. BigInt keeps the id exact.
- Use `/api/v1/media/<id>/info/` instead of DOM scraping.
- One file, no dependencies, `@grant none`. Downloads use page `fetch` and blob links, with a new-tab fallback.
- Poll the route every 700 ms and reload only when the shortcode changes (`state.lastCode`), because SPA re-renders are frequent.
- Always write the sidecar JSON with a full download; attribution is part of the product.
- Global keys are ignored while an input has focus.
- One script file only (2026-12-10). The byte-identical `ig-reel-downloader-userscript.user.js` copy was removed; `@downloadURL` and `@updateURL` already point at `ig-reel-downloader.user.js`, so installs keep updating.
