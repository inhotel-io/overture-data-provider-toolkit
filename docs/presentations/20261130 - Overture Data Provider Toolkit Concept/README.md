# Overture Data Provider Toolkit Concept

Jan Popovic · 30 November 2026

[Edit the slides](slides.md) in Markdown. The deck’s speaker notes are in the same file.

## Play the saved presentation

From this directory, serve the committed HTML snapshot with Python 3.

```sh
python3 -m http.server 41766 --bind 127.0.0.1 --directory previews
```

Open [the local deck](http://127.0.0.1:41766/slidev/) and use the arrow keys to navigate. The snapshot includes its browser assets and runs without a Slidev installation.

## Edit and rebuild

With Node.js 24 LTS, run `npm ci`, then `npm run preview:slidev` for a live editing preview. Run `npm run build:html` to update the static files in `previews/slidev/`.

See the [sharing proposal](../../presentation.md) for hosting options and the [branding notes](brand/README.md) for artwork and font provenance.
