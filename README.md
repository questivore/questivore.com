# questivore.com

Static one-page site for Questivore. Files at the repo root are what GitHub Pages serves from `main`. There is no build step.

Preview locally with any static server, for example:

```bash
python3 -m http.server 8765
```

Then open `http://127.0.0.1:8765/`.

## Logo

`assets/logo-banner.png` is the header lockup (mark plus wordmark). Favicon, apple-touch icon, and `assets/og.png` are resized from the icon file onto the cream background. The pixels are not recolored.

## Type

The wordmark lives in the logo image, in Obra Letra. That face is not shipped as a webfont. The one-liner and other text use Source Serif 4, a free serif under the SIL Open Font License, self-hosted in `assets/fonts/`. To change the text face, replace that file and the `@font-face` rule in `styles.css`.

## Before launch

- Confirm the YouTube channel URL. The button currently points at `https://www.youtube.com/@questivore` (`TODO: channel` in `index.html`).
- Replace the latest-video placeholder with an embed (`TODO: video`).
- Uncomment the social list after video 1 (`TODO: social`).
