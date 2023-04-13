In case, you encounter something like this:

![Missing Texture](https://user-images.githubusercontent.com/130693918/231881416-c8479c42-728b-42ec-a58c-5b6174431cb1.png)

, the block missing a texture.

To fix this yourself, create a resource pack that contains assets/minecraft/blockstates and add any not_working_slab.json in the blockstates folder. Copy any of the slab jsons from this repository's src/main/generated/assets/minecraft/blockstates and adjust the "model" specifications of the not working blockstates to match "minecraft:block/actual_slab" or "modid:block/actual_slab".

