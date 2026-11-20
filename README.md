# Bentusi's Toolbox

Small **browser utilities** that run entirely on your machine — no upload, no account.

Open the landing page, pick a tool, convert. Static HTML + JS only.

## Tools

| Tool | What it does |
|------|----------------|
| **[GIF → JPEG](gif_to_jpeg/)** | Drag-and-drop (or click) a GIF; preview; download a JPEG of the first frame |

More tools can drop in as sibling folders + a card on `index.html`.

## Run locally

```sh
# any static server — e.g. Python
python3 -m http.server 8080
# then open http://localhost:8080
```

Or open `index.html` / `gif_to_jpeg/index.html` directly in a browser (file:// works for this tool).

### GIF → JPEG

1. Open the converter page  
2. Drop a `.gif` onto the zone (or click to choose a file)  
3. Check the preview  
4. **Convert to JPEG** → downloads `converted.jpg`

Conversion uses an on-page `<canvas>` — the file never leaves the browser.

## Deploy (optional)

`_redirects` is ready for Netlify-style SPA fallback. Any static host (GitHub Pages, Netlify, Cloudflare Pages) works: publish the repo root.

## License

[MIT](LICENSE) © youyun
