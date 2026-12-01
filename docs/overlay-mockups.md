# Mock-ups of the overlays

The mock-ups of this repository follow the shared skills `html-mockups`, `mockup-screenshots` and `mockup-decisions` ([sylent-dev/claude-skills](https://github.com/sylent-dev/claude-skills), linked into `~/.claude/skills/`), written for applications. This note adapts them to the overlays and scenes of the stream, which OBS shows through a **Browser** source; where they differ, this note wins. It gathers the adaptation the project's own copy of `html-mockups` carried until 2026-12-01.

## What changes from the skills

- **No wireframe step and no `specs.md`**: the mock-up compares the looks of an overlay or a scene (a full-screen card such as the scenes `pause` and `end`, a banner, a frame for the webcam) directly, with its real texts, at the size viewers see it.
- **The decisions are written in the guide of the scene in `docs/`** (a « Design » section: the tokens kept, the options set aside, and why), not in `docs/branding.md`.
- **The end of a mock-up is an overlay**: the chosen style goes into `overlays/<name>/` as CSS tokens (variables on `:root`), with its texts in its `texts.js`; the overlay uses exactly these tokens, so that a color or a size changes in one place. The styles not chosen are removed from the mock-up page, or kept in a section that says they were rejected.

## Build the page

- **Look at the real content** first: the texts of `overlays/<name>/texts.js`, the game's interface on a screenshot of `inputs/` (where the panels, the globes and the price window of Exile Market sit), the place of the webcam.
- **The texts come from the overlay's own `texts.js`** (`<script src="../../overlays/<name>/texts.js">`), so that the mock-up and the overlay never differ in wording.
- **Every scene is a frame at the size of the OBS canvas**, 2560 × 1440 (`docs/obs-output.md`), drawn at its real size and scaled down in the page (`transform: scale(…)` in a box of the scaled size).
- **A control for the viewing size**: the canvas, the stream (1600 × 900, 62.5 %), a phone (about 25 %). A detail that disappears at the phone's size is too small.
- **A frame over the game** has a screenshot of `inputs/` behind it, never committed (Grinding Gear Games' content, see `CLAUDE.md`, Third-party content); the page falls back to a dark background when the file is missing.
- **The styles explore new directions for a French Path of Exile 2 channel that showcases Exile Market**, from sober to spectacular. Never imitate Grinding Gear Games' logos or official look ([developer guidelines](https://www.pathofexile.com/developer/docs)).
- **Fonts**: SIL Open Font License (e.g. from Google Fonts) or the system fonts of the machine (Inter, Noto Sans). A Google font may be loaded online in the mock-up; once chosen, its files go in `assets/fonts/`, listed in `assets/NOTICE.md`, so that OBS doesn't depend on the network.
- **Motion is kept slow and small**: a whole-screen animation (a moving gradient, particles) costs bitrate on the stream and shows as blocks at 6000 kbps. A still screen costs almost nothing.
- **French typography** in every viewer text (`CLAUDE.md`, Language).
- Prefix the classes of an overlay with `ovl-` and those of the states with `is-`: a class shared by two components (`top`, `online`) silently broke the layout twice.
- OBS injects a transparent `body` background in a Browser source (its default **Custom CSS**): a full-screen card paints its own background on an element, not on `body`.

## Serve and check it

- The project's port is **8790** (8765 is taken on the owner's machine). `docs/mockups/serve.py` is the server of the `mockup-screenshots` skill, which also serves `overlays/` and `inputs/` for the mock-ups:

  ```sh
  python3 docs/mockups/serve.py 8790
  ```

  then `http://127.0.0.1:8790/docs/mockups/<name>.html`.
- A frame at the size of the stream is checked at 1600 × 900, the size Twitch receives (`docs/obs-output.md`).
- OBS's browser (CEF, Chromium) is the one that matters in the end: the owner checks the chosen overlay in OBS itself, with the guide of its scene in `docs/`.
