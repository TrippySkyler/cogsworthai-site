# Cogsworth AI website

Static site for [cogsworthai.com](https://cogsworthai.com), served by GitHub Pages from the `main` branch root with the custom domain `cogsworthai.com` (see `CNAME`).

Built from the Cogsworth AI site source (Vite, vanilla HTML/CSS/JS). The built output is committed here, so GitHub Pages needs no build step.

Binary assets (images, the personality-architecture PDF, and fonts) are also stored base64-encoded under `.b64/`. The workflow `.github/workflows/restore-binary-assets.yml` decodes them into place if they are missing or differ, and commits the restored files.

Pages: `/` (home), `/architecture.html`, `/cogsworth-personality-architecture.pdf`.

Contact: Barrett.Craig@cogsworthai.com
