# Presentations

Each presentation folder contains a Slidev project and its browser-ready HTML build.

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
