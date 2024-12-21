# was-this-made-by-ai (static HTML page)

**Static html page** for anyone who wants to check an image.

## What is it?

Drop an image into the detector and get a quick read. It embeds the face search widget and ai and deepfake detector widget.

## How do I use it?

- [ ] Open `index.html` in a browser, or serve the folder with `python -m http.server`.
- [ ] Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## How does it work in this stack?

One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

## Anything that can go wrong?

- The widget scripts load from faceseek.online, so the page needs internet access.
- A strict Content-Security-Policy has to allow `script-src https://www.faceseek.online`.

## Is it okay to run searches on anyone?

No. No detector is perfect; treat the result as one signal. Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Is there more?

This repo works fully offline. For a hosted face-search API, see https://www.faceseek.online/resources#api.

## License

MIT
