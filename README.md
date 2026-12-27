# Green Screen (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Green Screen in the game](./docs/cover.webp)

![craft](./docs/craft.webp)

![night](./docs/night.webp)
<!-- /pictures -->

Unofficial Marrow port of [Green Screen](https://github.com/woodiertexas/green-screen) by woodiertexas (MIT), for Minecraft `26.4.1` and Marrow `0.3.18`.

Not made by, endorsed by, or affiliated with woodiertexas or Mojang Studios.

## What this mod does

Red, green and blue screen blocks for chroma keying. Four dyes of one colour in a square make one block. They are in the building blocks tab.

## Install

In the Marrow launcher, or `marrow add greenscreen`.

## Status

Tested with `check --strict-wiring`, content tests, `pack`, a full compile and a short fuzz. Its in-game test, [`tests/e2e/greenscreen.json`](./tests/e2e/greenscreen.json), passes in the real Minecraft 26.4.1.

## Better than the original

- **One colour on every side, also in the dark.** The model is drawn at full light and every face with the same shade, so a screen does not get darker at night, indoors or on its sides. It gives no light to the blocks around it. Fog and shader packs can still change the colour.
- **A broken block drops itself.** Upstream's loot tables are in `data/loot_table/blocks`, outside the mod's namespace, so Minecraft never reads them.
- **The recipes work.** Upstream writes each ingredient as `{"item": ...}`, a form Minecraft stopped reading in 1.21.2.

## License

Port code is MIT (`LICENSE`). The upstream license is in `LICENSE-UPSTREAM`. See `THIRD_PARTY_NOTICES.md`.
