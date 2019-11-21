* *How to handle biome spreading (Corruption/Crimson/Hallow)?*  
If biome spreading is a feature, the biome size somehow needs to be limited otherwise it'll be impossible to control in an infinite world. Maybe run a few simulations to see what works.
* *How to restore corrupted blocks (how to store the uncorrupted block)?*  
Possibly TileEntities, might cause a lot of lag though; alternative is world saved data. Gotta tech spike.
* *How to handle differentiation between biomes by height (e.g. on the surface vs underground)?*  
Probably a simple height check whenever it's needed; just store that height in the parent biome.
* *How to implement hardmode?*  
The save will contain a hardmode variable. This variable should be accessible to all dimensions of that save.
* *How to implement the Underworld?*  
Probably best to be a separate dimension.
* *General layout of a save?*  
The entire save starts in pre-hardmode. Overworld will contain the normal Terraria world (Forest, Ice Biome, Jungle, Desert, Corruption/Crimson, and structures). Underworld is a separate dimension. When WoF is beaten, the save changes to hardmode and Hallow is generated in the overworld.
* *How to handle expert mode?*  
If implemented at all, it would be a separate world type. Upon creating a save, there would be the choice of "Terraria (Normal)" or "Terraria (Expert)". This means that expert items cannot be brought to a normal save.
* *How to deal with different ores and Corruption/Crimson being present in different Terraria worlds?*  
Each save will contain all content since items cannot be transferred between saves. This includes all ores and both Corruption and Crimson.
* *Should players keep items on death?*  
Given how many times the player will die and how hard some items are to get, players will keep items on death.
* *How to handle increasing life/mana?*  
Probably a player capability; need to tech spike.
* *How to implement town NPCs?*  
NPCs will be encounterable throughout the world in towns, similar to villages. Each town has one of each NPC.
* *How to implement accessory/ammo slots?*  
Custom GUI, only accessories/ammo can be placed in them.
* *How to handle events (e.g. Goblin invasion)?*  
Probably a global event timer/RNG system. However Terraria does it.
* *How to handle the Celestial Pillars (should be triggered after defeating a Lunatic Cultist at a dungeon entrance)?*  
Pillars spawn X number of blocks away from the Lunatic Cultist in each cardinal direction. The Moon Lord is *not* summoned after destroying all of them; instead it'll be summoned similarly to the Wither (likely with lunar fragment blocks).
* *How to handle differences in crafting recipes (Terraria allows any number of items in a recipe, and any number of output)?*  
Probably a custom crafting system; need to tech spike.