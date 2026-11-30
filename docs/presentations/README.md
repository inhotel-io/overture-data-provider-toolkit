# Presentations

Each presentation folder contains a Slidev project and its browser-ready HTML build.

Open a deck from the [presentation index](https://inhotel-io.github.io/overture-data-provider-toolkit/) to play it in your browser.

## Preview a presentation

From the presentation folder, serve the saved build with Python 3.

```sh
python3 -m http.server 41766 --bind 127.0.0.1 --directory previews
```

Open the [local preview](http://127.0.0.1:41766/slidev/) and use the arrow keys to navigate. Playback requires only a browser once the server is running.

## Edit and rebuild

Use a Node.js version supported by the deck’s Slidev dependencies. From the presentation folder, install the locked dependencies and start the live preview.

```sh
npm ci
npm run preview:slidev
```

Open the URL printed by Slidev. Edit `slides.md` for slide content and speaker notes.

Rebuild the saved HTML after changes.

```sh
npm run build:html
```

Serve the full `previews/slidev/` directory so the deck can load its styles, images, and fonts.

## Publish a presentation

Choose a stable, lowercase URL slug. Run `npx slidev build slides.md` with `--base /overture-data-provider-toolkit/presentations/<slug>/` so Slidev loads its assets from the right folder. Use `--without-notes` for the public build.

On the `gh-pages` branch, put the complete build and any font licenses in `presentations/<slug>/`. Add a link to the root `index.html` and use the deck’s permanent URL in its source README. When updating the index, keep the legacy root slide links pointing to the original deck.
