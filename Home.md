# <div align="center">Full Vanilla Parity Changelog</div>
**Latest Version:** 1.5.0 (Minecraft 1.17)
## Gameplay
### Advancements
- Added advancements from Bedorck and Legacy versions of Minecraft.<sup>[[1]](https://github.com/CraftyG/vanilla_parity/wiki#footnotes)</sup>
### Raids
- Raids work in the nether.<sup>[[2]](https://github.com/CraftyG/vanilla_parity/wiki#footnotes)</sup>
## Blocks
### Beds
- Can be redyed with crafting.
### Cakes
- Make a burp sound when eaten.
### Campfires
- Can be lit when a player steps onto them while burning.
### Cave Vines
- Will always yield a glow berry if using a tool with Silk Touch, even if the vine appears empty.
### Cobwebs
- Can be crafted into 9 srting.
### Dirt Paths
- Can be mined with Silk Touch.
### Ferns
- Using bone meal on a grass/moss block can produce ferns.
### Flowers
- Fortune works on tall flowers.
### Jukeboxes
- Make note particles when playing music.
### Netherrack
- Entering a nether portal will create a platform of netherrack if it's in an unsafe area.<sup>[[3]](https://github.com/CraftyG/vanilla_parity/wiki#footnotes)</sup>
### Respawn Anchors
- Keep the amount of charges when mined with Silk Touch.
### Snow
- While snowing snow can stack together forming random patches.
### Wool
- Can be re-dyed with crafting.
## Items
### Armor Stands
- Have arms when placed.
### Carrots on a Stick
- Recipe is shapeless.
### Cocoa Beans
- Can be obtained by fishing in jungle biomes as a junk item.
### Compass
- Using it on a lodestone will add a custom model data to that compass.
### Explorer Maps
- Buried treasure explorer maps now match the colored markings to Bedrock Edition.
### Ender Pealrs
- Teleporting will make teleportation noises.
### Tridents
- Tridents enchanted with Loyalty will return to the player if thrown into the void.
## Mobs
### General
- Feeding mobs make corresponding particles.
- Mobs spawned from raids have different loot drops. They can drop the following alongside their regular loot:
  - Emeralds
  - Enchanted Book
  - 1 of any iron equipment (50% chance of being randomly enchanted)
### Creepers
- Charged creeper explosions will drop all heads/skull of mobs it has kills that have a head/skull rather than always dropping one.
### Drowned
- Drowned that spawn with a trident are more likely to drop them when killed.
### Fish
- Can drop 1-2 bones when killed
### Pillagers
- Drop 0-2 arrows when killed.
### Shulkers
- Drop rates are affected by Looting, dropping up to 4 shulker shells with Looting III.
### Villagers
- Baby villagers will have a 10% chance to become a nitwit when grown into an adult.
### Withers
- Withers have different behavior:
  - When at half health, it will creat an explosion and summon 4 wither skeletons.
  - Will perform a charge attack when at low health.
### Zombies
- Baby zombies have a 15% chance to be able to become a jockey. They can ride:
  - Wild wolves
  - Ocelots and wild cats
  - Most passive mobs (pigs, sheep, cows, mooshroom, foxes, pandas, llamas)
  - Horses and variants
  - Spiders and cave spiders
  - Adult Zombies and variants
## Loot Tables
### Buried Treasure
- Chest loot can offer the following alongside its regular loot table:
  - Chainmail armor
  - Potion of regeneration
  - Music discs (Mellohi and Wait)
  - Name tags
  - Bottles o' enchanting
  - Cake
### Strongholds
- Altar chests can offer 1-3 emeralds.
- Storeroom chests can offer 1-3 ink sacs.
## World Generation
### General
- Bamboo generates in variant jungle biomes.
- Huge mushrooms generate in swamps.
- Some biomes have more diverse water colors.
***
## Footnotes
1. Not all achievements are implemented. Some are too difficult to detect while other's aren't efficient to implement.
2. How raid spawning works in Java Edition is that it attempts to find a location, chosen at a certain distance away from the raid center. The target height is always on top of the topmost non-air block. For spawn location to be valid, the block underneath must have a solid opaque top face or be snow. In the Nether, the top-most area is the bedrock roof, but raiders won't be summoned because there is only one layer of opaque blocks.
3. When a player goes through a nether portal, a marker will be summoned and check within a 3x4x7 area (underneath the center of where the player is standing and rotated accordingly from the direction of the nether portal itself) Each horizontal layer must consist of at least 10 of any block, but not more than 4 of either magma blocks or lava. These conditons are checked to determine if the nether portal the player is in a considered "safe" area. If the condition has been met for the top-most layer, the platform won't generate. If the conditions haven't been met for any of the layers, the platform will generate to where the portal has been located.
