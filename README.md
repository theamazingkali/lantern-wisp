# Lantern Wisp

Free Blockbench / GeckoLib sample deliverable by **KALI**.

![Lantern Wisp](previews/lantern_wisp_neutral.png)

## Animations

| Idle | Float / Move |
| --- | --- |
| ![Idle](previews/lantern_wisp_idle.gif) | ![Move](previews/lantern_wisp_move.gif) |

## Included Files

- `lantern_wisp.bbmodel` — Source Blockbench project (format `4.10`, Bedrock, embedded textures & animations)
- `geo/lantern_wisp.geo.json` — Bedrock / GeckoLib geometry (`format_version: 1.12.0`, 8 bones)
- `animations/lantern_wisp.animation.json` — `idle` (2.4 s) and `float_move` (1.2 s), resampled at `0.1 s` with smooth `easeInOutSine` loops
- `textures/lantern_wisp.png` — Base texture (`256×256` RGBA)
- `textures/lantern_wisp_glowmask.png` — Emissive glowmask (`256×256` RGBA)
- `previews/` — Neutral studio render and animation GIFs

## Integration

- Compatible with **Blockbench** and **GeckoLib 4**.
- Use `textures/lantern_wisp_glowmask.png` as the emissive layer via `AutoGlowingGeoLayer`.
- Game code, AI, and plugin configs are not included.

## License

Released under the [MIT License](LICENSE) — free to use, modify, and include in mods or servers with attribution.

## Contact

- Portfolio: https://im-kali.pages.dev
- Discord: `rec0n_5`
