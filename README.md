# Browser Tools Directory

A small directory of embeddable tools for safety and verification.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

**Be upfront about limits.** Free tools can change; check each one.

**Small.** The widget scripts load from faceseek.online, so the page needs internet access.

## Using it

- Open `index.html` in a browser, or serve the folder with `python -m http.server`.
- Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- Dark theme
- Cookie-free analytics snippet
- A second page with usage tips

## Related

Hosted alternative: https://faceecho.com

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT
