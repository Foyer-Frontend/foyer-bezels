# foyer-bezels

Per-system bezel packs for [foyer](https://github.com/foyer-frontend/foyer)
on Nintendo Switch.

This repo doesn't host bezel content of its own. CI fetches from
several upstream sources, normalises every selected PNG to foyer's
1280x720 framebuffer, and publishes one flat zip per (system, source)
combo. Foyer's per-system bezel picker lists every installed flavour
and lets the user pick one default per system.

## Sources

| Source                                                                            | License        | Naming                  |
|-----------------------------------------------------------------------------------|----------------|-------------------------|
| [libretro/common-overlays](https://github.com/libretro/common-overlays)            | CC-BY-4.0      | `<sys>.zip`             |
| [libretro/overlay-borders](https://github.com/libretro/overlay-borders) (NyNy77 1080) | MIT          | `<sys>-borders.zip`     |
| [Covarr/covarr-bezel-bezels](https://github.com/Covarr/covarr-bezel-bezels)        | license-pending| `<sys>-covarr.zip`      |
| [estefan3112/Retroarch-Realistic-Bezel-Artwork](https://github.com/estefan3112/Retroarch-Realistic-Bezel-Artwork) | GPL-3.0 | `<arcade-slug>-realistic.zip` |
| [thebezelproject/*](https://github.com/thebezelproject) (~30 per-system repos)     | unspecified    | `<sys>-bezelproject.zip`|

The common-overlays packs ship as bare `<sys>.zip` (no suffix) to
keep older foyer installs working — they fall under resolver path #4
(`/foyer/content/bezels/<sys>.png`). Every other source ships with a
source suffix so multiple flavours can coexist on disk and the
per-system picker (resolver path #3) can select between them.

## Layout

Each pack is a single PNG inside a flat zip:

```
nes.zip                 → /foyer/content/bezels/nes.png
nes-covarr.zip          → /foyer/content/bezels/nes-covarr.png
nes-borders.zip         → /foyer/content/bezels/nes-borders.png
nes-bezelproject.zip    → /foyer/content/bezels/nes-bezelproject.png
```

Foyer's per-system picker (Settings → Per-system → Default bezel)
lists every `*.png` at `/foyer/content/bezels/` so the user picks
which flavour applies per system.

## Tracking upstream

CI runs on:

- **Push of any `v*.*.*` tag** — manual cut with pinned upstream commits.
- **Schedule** — Sunday 06:30 UTC weekly rebuild against upstream HEADs.
- **`workflow_dispatch`** — ad-hoc rebuilds.

The published `manifest.json` records the upstream short-SHA per
source. TheBezelProject doesn't carry releases — its packs reference
the per-repo default branch HEAD at fetch time.

## Coverage

Coverage varies per source:

- **common-overlays**: NES family, SNES family, GB/GBC, GBA, TV.
- **Covarr** (handhelds, native 720p, no resize): GB/GBC/GBA, Game
  Gear, Atari Lynx, NGP/NGPC, WonderSwan/Color.
- **overlay-borders** (NyNy77 1080): ~35 systems — full home-console
  + handheld lineup.
- **TheBezelProject**: ~35 systems — NES/SNES/N64/GC/NDS, PSX/PSP/PS2,
  Saturn/Dreamcast/SegaCD, MegaDrive, PCE/PCE-CD/PCFX, every Atari
  family, C64/AmstradCPC, Intellivision, 3DO, VirtualBoy, NGP/NGPC,
  GameGear, WonderSwan, SuperGrafx.
- **estefan3112**: arcade only — one realistic-arcade pack mounted
  under `arcade`, `mame`, `fbneo`, `fbalpha`, `neogeo`.

Systems with no upstream art in any source fall through to foyer's
bundled `/foyer/bezels/default.png`.

## License

Repackaging (slicing, resize, manifest assembly) is released under
CC-BY-4.0. Underlying content keeps the upstream licenses listed
above. Where the upstream license is unspecified or license-pending,
foyer-bezels acts as a fan-redistribution and will remove a pack on
request from the original author.
