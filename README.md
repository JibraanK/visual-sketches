# visual-sketches

Two single-file browser sketches. No build step and no dependencies.

- `halftone-smear.html`: a WebGL shader with a smeared gradient blob, chromatic aberration and a halftone screen. Keys: P cycles the palette, H cycles the pattern, S saves a PNG.
- `spectrogram.html`: a black-and-white 2D spectrogram audio visualizer with halation, built on the Web Audio API. Pick a source from the start screen, or press 1, 2 or 3 at any time:
  1. Synth: a built-in 118 BPM loop.
  2. Computer audio: the browser asks you to share a tab or your screen. Turn on "Share audio" in that dialog. This needs Chrome or Edge, since Safari and Firefox don't share audio this way. Tab audio always works; whole-computer audio depends on your OS and browser version.
  3. Microphone.

  You can also drop an audio file onto the page.

To run them, serve the folder locally (microphone and screen sharing need `localhost` or HTTPS) and open the pages in a browser:

```bash
python3 -m http.server 8765
```
