# Parity with upstream

Upstream: https://github.com/woodiertexas/green-screen, commit `e98d11b400ca0dd6316d62797c76b876320b2b7b` (branch `26.X`). The published `green_screen-2.1.0+mc26.1.jar` (sha512 `6485e67085bffaae`) has the same models, recipes and loot table folders.

| Upstream | Here |
|---|---|
| Three blocks in the `green_screen` namespace | same ids |
| No strength, wool sounds | same |
| Building blocks tab | same |
| Model has `"shade": false`, which this Minecraft version does not read | `shade_direction_override` and `light_emission`, so the faces are one colour also in the dark |
| No ambient occlusion | same |
| Recipes in an ingredient form that is no longer read | same recipes in the current form |
| Loot tables outside the namespace, so nothing drops | the blocks drop themselves, not from an explosion that destroys them |
