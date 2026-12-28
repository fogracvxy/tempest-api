# Items, ores and protection of other mods

Which mod added an item and what it is worth, ores and trees of other mods, and keeping your own blocks safe.

## Which mod added an item, and a price for it: `ModItems` (Core, API version 58)

```java
ModItems.modOf("Greens_Potion_Red");      // "Green's Potions"; "" for the game's own and Tempest's
ModItems.groups();                         // every mod that adds items players can get: name, asset pack, item ids
ModItems.ordered(ids);                     // the same ids, mods' items first (the admin can switch that off)
ModItems.label("Greens_Potion_Red");      // "Green's Potions · Potion Red"
ModItems.allowed("Greens_Potion_Red");    // false when an admin does not allow it in /tempest connect: do not offer it by yourself
ModItems.suggest("Greens_Potion_Red");    // buy, sell and the reason, from what its parts cost here; null when unknown
```

`suggest` looks through every price and recipe: never on a world's thread, and never apply it without the admin asking.
Keep a group's `pack`, not its name.


## How an item reads: `ItemLook` (Core, API version 59)

```java
ItemLook look = ItemLook.of(stack);        // null for no item; any thread
look.named();                              // its name in its quality's colour, in each player's language
look.quality();                            // "Rare", or null; look.color() is "#RRGGBB"
look.durability();                         // percent, -1 for what does not wear out
look.lines();                              // what makes this one special ("Sharpness III"), then the description
```

It is made once from the stack and does not change when the item does.


## Other mods' ores, trees and crops: `ModBlocks` (Core, API version 58)

A mod may call its iron ore anything. `ModBlocks.known(blockId)` gives the id the way the game would write it, by what
the game knows about the block: its tags (`"Type": ["Ore"]`, `["Trunk"]`), its gather type (`OreIron`), or the last
stage of a farming block. The game's own blocks and everything else come back unchanged, and the mod's own id stays part
of the name.

```java
if (CoreAPI.runningVersion() >= 58) {
    ModBlocks.known("Deepvein_Rusty");    // "Ore_Iron_Deepvein_Rusty"
    ModBlocks.known("Palmwood_Log");      // "Palmwood_Log_Trunk"
    ModBlocks.kindOf("Deepvein_Rusty");   // Kind.ORE; null for the game's own and for anything else
    ModBlocks.mods();                     // every mod that adds items, with its ores, logs and crops (not on every hit)
}
```

**Making a mod?** Nothing to connect: give your ore `"Tags": {"Type": ["Ore"], "Family": ["Iron"]}` (or the gather type
`OreIron`), your log `"Type": ["Trunk"]`, and let your crop end in a stage with a `Harvest`, and it counts in Tempest's
jobs, quests, events and ore coins. A crop that is ripe again within a minute does not.


## Protecting your blocks: `BlockGuards` and `BrokenBlocks` (Core, API version 58)

The game's break event is not enough: a vein mining mod breaks the rest of a vein without asking, and an explosion is told
as another kind of event. Give your rule once and Core asks it for both (keep your own event guard as well).

```java
registrations.blockGuard((who, world, x, y, z) ->      // on the world's thread, often: answer from memory
        who.creative() || !myArena.contains(world, x, y, z) ? null : Message.raw("The arena is protected."));
BlockGuards.may(BlockGuards.breaker(store, ref), world, x, y, z);     // every plugin's rule and the land claims

// Pay for a block only when it is really gone: another plugin may still refuse the break, or a vein mining mod may
// cancel the event and take the block itself. Runs on the world's thread right after the break, once per block
BrokenBlocks.whenGone("MyMod", store, ref, event, () -> pay(player));
```

An explosion asks as someone without permissions and not in creative mode.
