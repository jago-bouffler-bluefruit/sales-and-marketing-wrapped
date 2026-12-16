# Bluefruit Sales & Marketing: 2026 Wrapped

A click-through recap of the year. Tap or click the right side to go forward and the left edge to go back. Arrow keys and swiping also work.

https://jago-bouffler-bluefruit.github.io/sales-and-marketing-wrapped

## Files

- `index.html`: the whole page, with the music built in. It's about 9MB because the music is inside it.

The music loops without a gap and starts on the first tap, because browsers block sound until you interact with the page. The controls in the bottom-right corner turn it on and off and set the volume.

## Publishing on GitHub Pages

1. Upload `index.html` (and this README, if you like) to the root of a repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
4. After a minute or so, the page appears at `https://<your-account>.github.io/<repo-name>/`.

**Note:** GitHub Pages sites are public, even when the repository is private, unless your organisation has GitHub Enterprise Cloud with private Pages switched on. This page includes client names and deal values.

## Editing

All the text and numbers are in the `CARDS` list near the top of the `<script>` in `index.html`.

- To hide a slide, set `hidden:true`. To show a slide that's waiting for figures, set `hidden:false`.
- To change the colours, edit the variables at the top of the `<style>` block.
- To change the starting volume, edit `musicVol` (0 to 1) in the script, and the slider's `value` to match.
- To change the music, delete the `<script>window.MUSIC_DATA=…</script>` line at the very bottom of the file, then put a file called `music.flac` beside `index.html`.

To link to a specific slide, add its number to the end of the URL, like `…/#8`.
