# foyer-bezels

Per-system bezel packs for [foyer](https://github.com/foyer-frontend/foyer)
on Nintendo Switch.

This repo doesn't host any bezels of its own. CI clones
[libretro/common-overlays](https://github.com/libretro/common-overlays)
on every release tag, slices the relevant overlay PNGs into one zip
per foyer-supported system, and publishes the result. Only the
systems where common-overlays has real, redistributable art end up
with packs — anything else falls through to the generic
`/foyer/bezels/default.png` foyer bundles by default.

## Layout

Each pack zips to a flat tree under the system's foyer folder name:

```
nes.zip
└── nes.png         # extracted to /foyer/bezels/nes.png
```

The foyer browser's installer extracts each zip into `/foyer/bezels/`
preserving the relative layout, so the player picks up
`/foyer/bezels/<system>.png` automatically.

## Tracking upstream

CI is triggered by:

- **Push of any `v*.*.*` tag on this repo** (manual cut with a pinned
  upstream commit).
- **Scheduled weekly run** (Sunday 06:30 UTC) — pulls libretro/common-overlays
  HEAD and re-cuts.
- **`workflow_dispatch`** for ad-hoc rebuilds.

The published `manifest.json` records which upstream commit each pack
was sliced from, so foyer can show "based on common-overlays @abc123"
in Settings.

## Coverage

System folders match foyer's `system_db.cpp`. Every system that has
real upstream art in libretro/common-overlays gets a pack:

- `nes`   — borders/img/nes-smb2-integer.png
- `snes`  — borders/img/snes-lttp.png
- `gb`    — borders/img/gb.png  (Game Boy console-shape)
- `gbc`   — borders/img/gb.png  (shares Game Boy console-shape)
- `gba`   — borders/img/gba-4k.png  (GBA console-shape)

Systems without upstream art are intentionally absent; the player
falls through to `/foyer/bezels/default.png` which foyer bundles.

## License

Bezel content is CC-BY-4.0 by libretro contributors (see the
upstream COPYING file). foyer-bezels's repackaging — slicing,
renaming, manifest assembly — is also released under CC-BY-4.0.
