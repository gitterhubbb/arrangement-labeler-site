# arrangement-labeler-site

Landing page for Arrangement Labeler, a Mac app that maps a track's arrangement: every part on its own lane, every bar it plays in, every section change, and an export to Ableton Live.

Plain static HTML, served by GitHub Pages from `main` / root. No build step.

- `index.html`: the whole page (CSS inline). The "Export to Ableton" picture is an HTML sketch of the set, not a screenshot of Live.
- `assets/`: screenshots of the app rendered with demo data (real analyses, made-up track names), plus `cover.png` (social preview), `themes.jpg`, and the mark (`mark.svg`, `icon-256.png`, `apple-touch-icon.png`).
- Buying: every buy button links to the Gumroad product, https://sightsound.gumroad.com/l/arrangement-labeler ($10). If the price changes on Gumroad, change it in the nav button and the price block.

Preview locally:

```bash
python3 -m http.server 8790
```
