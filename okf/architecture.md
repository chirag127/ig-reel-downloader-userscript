---
type: Architecture
description: How the userscript resolves a shortcode, fetches media info and renders the panel.
tags: [architecture, userscript, instagram]
generated: { by: claude-code, at: 2026-12-07 }
---

# Architecture

One IIFE in `ig-reel-downloader.user.js`. No dependencies, `@grant none`.

## Flow

1. `boot()` sets `data-igrd-booted` on `<html>` to avoid double init, injects CSS, builds the panel.
2. `routeTick()` runs every 700 ms. When `location.href` changes and `codeFromUrl()` finds a new shortcode in `/p/`, `/reel/`, `/reels/` or `/tv/`, it calls `load()`.
3. `load()` decodes the shortcode with `shortcodeToId()` (base64url to BigInt), then calls `api()` on `/api/v1/media/<id>/info/` with `x-ig-app-id`, `x-csrftoken` (from cookie) and `x-requested-with`.
4. `flatten()` turns `items[0]` (or its `carousel_media`) into parts: index, type, width, height, url. Video uses `video_versions[0].url`; image uses the largest candidate via `best()`.
5. `paint()` renders one `.igrd-item` row per part.

## Files and output

- File names: `ig-<author>-<code>-NN.mp4|jpg`; sidecar `ig-<author>-<code>.json`.
- `save()` fetches a blob; if blocked it opens the URL in a new tab.
- `saveAll()` saves each part with a 300 ms gap, then the sidecar JSON.

## UI

- `#igrd-panel` fixed bottom-right, draggable header, collapse button, hide button. `#igrd-chip` restores it.
- A MutationObserver re-attaches the panel if the SPA removes it.
- Keys (skipped while typing): `Esc` hides, `Alt+D` downloads all.
- Gotcha: the meta line has class `igrd-meta`, not an id, so `#igrd-meta` in the AGENTS.md sctl example matches nothing; use `.igrd-meta`.
