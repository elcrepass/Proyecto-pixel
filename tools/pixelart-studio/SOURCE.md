# PixelArt Studio (vendored)

- Upstream: https://github.com/YonnyAg/pixelart-studio
- Commit: 58605ae714f84ad5767cc69c80bc3785c6aa5c81 (2026-10-21)
- License: MIT (see `LICENSE` and `NOTICE.md`)

Desktop tool (Python 3.11+, CustomTkinter, Pillow) that turns an image into
pixel art: grid size, scale, palette size, presets, PNG/WebP/JPEG export.
It is an art-pipeline tool for this project, not game code: it is not loaded
by Godot. Use it to prepare reference sprites, for example before the
`codixel` skill rigs and animates them.

Run from source on Windows:

    cd tools\pixelart-studio
    python -m venv .env
    .\.env\Scripts\python.exe -m pip install -r requirements.lock.txt
    .\.env\Scripts\python.exe main.py

Or install the ready-made app from its Microsoft Store page linked in README.md.

Its own CI workflow (`.github/workflows/windows.yml`) only runs in the upstream
repo; GitHub does not run workflows from subfolders. Its `data/` folder
(history and presets) is gitignored by its own `.gitignore`.

To update: re-copy the upstream tree (without `.git`) and change the commit above.
