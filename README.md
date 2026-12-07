> Maintained in [chirag127/ig-reel-downloader-userscript](https://github.com/chirag127/ig-reel-downloader-userscript). [Install](https://raw.githubusercontent.com/chirag127/ig-reel-downloader-userscript/main/ig-reel-downloader.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# Instagram: Reel & Post Downloader

Lists every media file in the **current reel or post** — image and video, with resolution — and lets you copy or download each one, plus a sidecar JSON carrying the caption and author.

> Part of the [userscripts collection](https://github.com/chirag127?tab=repositories&q=userscript). Maintained in the central userscripts repository.

## ✨ What it does

- 🔗 Detects `/p/`, `/reel/`, `/reels/` and `/tv/` URLs and loads automatically on navigation.
- 🧮 Decodes the shortcode to Instagram's numeric media id locally (base64url), so no deprecated `?__a=1`.
- 🖼️ Calls `/api/v1/media/<id>/info/` and lists **all** carousel items with type and pixel size.
- 📋 Copy one URL, copy all URLs, or copy the full sidecar JSON.
- ⬇️ Download a single file or the whole set; the JSON is written next to the files.
- 🖤 Draggable, resizable, collapsible panel; `Alt+D` (also `Alt+Shift+D`) downloads everything; `Esc` hides the panel.

## 📦 Install

Read the [userscript install guide](https://github.com/chirag127/userscript-install-guide) once, then:

**[Install ig-reel-downloader.user.js](https://raw.githubusercontent.com/chirag127/ig-reel-downloader-userscript/main/ig-reel-downloader.user.js)**

## 🕹️ Usage

1. Open a reel or post on `instagram.com`. The panel fills in the URL and loads the payload.
2. Or paste a URL/shortcode into the field and press **Load**.
3. Use **copy** / **save** per row, or **Download all + JSON**.
4. The JSON contains `shortcode`, `author`, `caption`, `taken_at` and every media entry.

## ⚠️ Limits

- Media must be **public** or from an account you follow. Private posts return `media info failed (401/404)`.
- `image_versions2` and `video_versions` are the exact CDN URLs Instagram served; they are signed and expire after a while. Re-load before re-downloading later.
- Carousel posts are flattened with a 1-based index; the order matches the post.
- Blob downloads need CDN CORS. If blocked, the file opens in a new tab where you can save it.
- The shortcode decoder only accepts the Instagram alphabet `A–Z a–z 0–9 - _`.

## 🚨 Risk note

Read-only. No likes, saves or follows are created. Downloading does not notify the author. Respect the author's rights when republishing.

## Test

There is no test suite or package manifest. Check syntax offline:

```bash
node --check ig-reel-downloader.user.js
```

Healthy output is empty with exit code 0. Live checks with `sctl` are in [AGENTS.md](AGENTS.md).

## Configuration

No settings. Constants at the top of the script: `APP_ID` (the `x-ig-app-id` header) and `B64` (shortcode alphabet). `@grant none`, `@run-at document-idle`, matches `https://www.instagram.com/*`.

## Project layout

- `ig-reel-downloader.user.js` - the userscript (install target).
- `ig-reel-downloader-userscript.user.js` - byte-identical copy under the older name.
- `AGENTS.md` - agent guidance and endpoint notes.
- `okf/` - knowledge bundle ([index](okf/index.md)).

## 🧠 Docs

See the [migration documentation](../../docs/migration.md) for source provenance, installation migration, and verification commands.

## 📄 License

[MIT](LICENSE) © 2026 chirag127
