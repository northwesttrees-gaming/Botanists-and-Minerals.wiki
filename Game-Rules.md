# 💭 Overview
The mod includes two main sets of game rules that allow server owners and modpack creators to configure Ore Crop progression and resource production:

- Seed Distribution – Controls the drop chance for each type of Ore Crop seed.
- Smelter Crafting Count – Controls how much Compacted Crop Dust is required to produce one corresponding Minecraft resource.

# 🌱 Seed Distribution
Seed distribution game rules support values between 0 and 1,000,000. The configured value determines the chance that a corresponding seed will be produced.  
  
Setting a game rule to 0 will completely disable that seed from dropping.  
  
For example: 
- 1,000 provides a 0.1% chance, or approximately 1 in 1,000.
- 10,000 provides a 1% chance, or approximately 1 in 100.
- 100,000 provides a 10% chance, or approximately 1 in 10.
- 1,000,000 provides a 100% chance.
  
## Game Rule Names
- bamCoalSeedOreDropChance
- bamCopperSeedOreDropChance
- bamIronSeedOreDropChance
- bamEmeraldSeedOreDropChance
- bamLapisSeedOreDropChance
- bamRedstoneSeedOreDropChance
- bamGoldSeedOreDropChance
- bamDiamondSeedOreDropChance
- bamQuatzSeedOreDropChance
- bamDebrisSeedSmeltingChance

# 💎 Smelter Crafting Count
These game rules control how many Compacted Crop Dust items are required to produce one corresponding Minecraft resource using the Smelter.  
  
Valid values range from 1 to 64, with each game rule set to 1 by default.  
  
## Game Rule Names
- bamCoalCompactedDustCost
- bamCoopperCompactedDustCost
- bamIronCompactedDustCost
- bamEmeraldCompactedDustCost
- bamLapisCompactedDustCost
- bamRedstoneCompactedDustCost
- bamGoldCompactedDustCost
- bamDiamondCompactedDustCost
- bamQuatzCompactedDustCost
- bamAncientDebrisCompactedDustCost

# 📘 Disable Crop Research 
Added in 1.3.0 to allow servers and modpacks to disable crop research.

## Game Rule Names
- bamDisableCropResearch

# 🕒 History
- 1.0.0
  - Added Seed Distribution game rule settings.
  - Added Smelter Crafting Count game rule settings.
- 1.3.0
  - Added game rule to bypass research.