# AURORA — Fjord Night Patrol

A single-file WebGL2 pixel-art flight game with procedural terrain, 32-colour palette quantisation, and procedural Web Audio sound.

- **Live demo**: https://senizuaki-bit.github.io/aurora/
- **Single-file source**: `index.html` (119,327 bytes; SHA-256 `42302b17d9e1da75fa03cd94eae0d39095fcf718a09c1537eaf2a19c5bac416e`)

## Requirements & Playback Notes

- Modern browser with **WebGL2** (`GLSL ES 3.00`) and **Web Audio API** support.
- Loads `Press Start 2P` and `VT323` from Google Fonts when online (falls back to system monospace offline).
- **Audio**: Browser autoplay policy keeps audio muted until the first **mouse click** or **key press** (`N` toggles mute).
- **Controls**: Move mouse or use arrow keys / WASD to steer (auto-patrol takes over when idle); left-click for barrel roll; right-click or `F` for flares; `Space` to cycle camera; `M` for map view; `H` to toggle HUD; `P` to save a lossless PNG snapshot.
- Append `?seed=1337` (the default seed) to reproduce the exact world terrain.

## Credits

Created by **Sun Haosong** by prompting **Claude (Anthropic)**. On-screen fonts: *Press Start 2P* (CodeMan38) and *VT323* (Peter Hull), used under the SIL Open Font License 1.1.
