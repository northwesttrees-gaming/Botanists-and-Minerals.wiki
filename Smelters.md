# 💭 Overview
Smelters are the final stage of crop processing. They convert [Compacted Crop Dust](https://github.com/northwesttrees-gaming/Botanists-and-Minerals/wiki/Compacted-Crop-Dust) into their corresponding vanilla resource items. 
  
A Smelter takes 60 ticks (3 seconds) to process one item.

# ✅ Game Rules
The Smelter includes game rules that allow modpack creators and server owners to configure how much Compacted Crop Dust is required to produce one corresponding vanilla resource.  
  
By default, each crop type requires 1 Compacted Crop Dust to produce its corresponding vanilla resource.

# ⚙️ Redstone
Smelters support automation using Hoppers:
- Hoppers connected to the top or sides can insert Compacted Crop Dust into the input slot.
- Hoppers connected to the bottom can extract processed items from the output slot.

# ⚒️ Recipes
There are four variants of the Smelter. Each variant functions identically, with the only difference being its texture. No variant provides any additional bonuses or advantages over the others.  
  
The crafting recipes require the following resources:

### Andesite Smelter Recipe
<img width="704" height="308" alt="andesite_smelter_recipe" src="https://github.com/user-attachments/assets/5b540cca-65b1-4b2e-839b-fcb9ee5154a3" />

| Item | Amount | Item Tag |
| --- | --- | --- |
| Furnace | 1 | botanists_and_minerals:furnace |
| Iron Ingot | 2 | c:ingots/iron |
| Andesite | 6 | botanists_and_minerals:andesite |

### Diorite Smelter Recipe
<img width="704" height="308" alt="diorite_smelter_recipe" src="https://github.com/user-attachments/assets/b562c688-897d-4ceb-b7e2-55eb1c48a816" />

| Item | Amount | Item Tag |
| --- | --- | --- |
| Furnace | 1 | botanists_and_minerals:furnace |
| Iron Ingot | 2 | c:ingots/iron |
| Diorite | 6 | botanists_and_minerals:diorite |

### Granite Smelter Recipe
<img width="704" height="308" alt="granite_smelter_recipe" src="https://github.com/user-attachments/assets/cfd3560e-c179-4586-ab2c-c1299af14391" />

| Item | Amount | Item Tag |
| --- | --- | --- |
| Furnace | 1 | botanists_and_minerals:furnace |
| Iron Ingot | 2 | c:ingots/iron |
| Granite | 6 | botanists_and_minerals:granite |

### Stone Smelter Recipe
<img width="704" height="308" alt="stone_smelter_recipe" src="https://github.com/user-attachments/assets/c351f0e8-9ee5-4527-ba15-2357cd347ae9" />

| Item | Amount | Item Tag |
| --- | --- | --- |
| Furnace | 1 | botanists_and_minerals:furnace |
| Iron Ingot | 2 | c:ingots/iron |
| Stone | 6 | botanists_and_minerals:stone |

# 🎉 Trivia
- The textures for the blocks are inspired by the blast furnace and the regular furnace in the vanilla game.

# 🕒 History
- 1.0.0
  - Added smelter blocks for Andesite, Diorite, Granite and Stone.
  - Added custom crafting recipe for ore products.
  - Added vanilla Smelter crafting recipes.
  - Added game rules to control how many compacted crop blocks intake.
- 1.3.0
  - Fixed block interaction while holding seeds.
  - Fixed GUI progress bar sprites. 