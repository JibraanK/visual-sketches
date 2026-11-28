# visual-sketches

Two single-file browser sketches. No build step and no dependencies.

- [`halftone-smear.html`](https://jibraank.github.io/visual-sketches/halftone-smear.html): a WebGL shader with a smeared gradient blob, chromatic aberration and a halftone screen. Keys: P cycles the palette, H cycles the pattern, S saves a PNG.
- [`spectrogram.html`](https://jibraank.github.io/visual-sketches/spectrogram.html): a black-and-white 2D spectrogram audio visualizer with halation, built on the Web Audio API. Drop an audio file onto the page, or let the built-in synth play.

To run them, serve the folder locally and open the pages in a browser:

```bash
python3 -m http.server 8765
```
