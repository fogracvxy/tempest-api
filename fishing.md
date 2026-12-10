# Fishing mods

Catches from Cozy Tales: Fishing, Anglers' Almanac and Gone Fishing, through one API.

## Catches from fishing mods: `Fishing` (Core, API version 54)

Whichever fishing mod a server runs, Core hears it and tells every catch the same way: **Cozy Tales: Fishing**,
**Anglers' Almanac** and **Gone Fishing**, found by themselves (nothing of them is shipped; each through its own public
events). The admin can turn this off in /tempest, General, Fishing mods.

What all of them give (who, which fish, its rarity, fish or trash) is in every catch. What only some give is there when
the mod has it, and `has(Feature)` says which, so a plugin offers only what can work on that server:

| Feature | From | In the catch |
|---|---|---|
| `SIZE` | Cozy Tales | `sizeCm()` |
| `RATING` | Anglers' Almanac | `performance()` 0 to 100, `rating()` perfect, great, good or fail |
| `JOURNAL` | Cozy Tales, Anglers' Almanac | `newSpecies()`: the first fish of its kind for this player |
| `TREASURE` | Cozy Tales, Anglers' Almanac | `kind()` TREASURE, TRASH, MONSTER besides FISH |
| `WEATHER` | Anglers' Almanac | `get(WEATHER)`, `get(BAIT)`, `get(DEPTH)` |
| `MISSES` | Anglers' Almanac | the action `fish_missed:` for a fish that got away |
| `PLACE` | every mod (from the game) | `get(TIME)` dawn, day, dusk, night; `get(MOON)` full, gibbous, half, crescent, new; `get(ZONE)`, `get(REGION)`, `get(BIOME)` |

```java
if (CoreAPI.runningVersion() >= 54) {
    Fishing.listen(fish -> {
        // fish.player(), fish.mod(), fish.itemId(), fish.rarityName(), fish.kind(), fish.sizeCm(), fish.rating(),
        // fish.get(Fishing.TIME), fish.get(Fishing.MOON), fish.newSpecies()
    });
    boolean sizes = Fishing.has(Fishing.Feature.SIZE);   // offer "biggest fish" only where fish have sizes
}
```

| Method | Returns | What |
|---|---|---|
| `listen(listener)`, `stopListening(listener)` | | Every catch, on the thread the mod reported on (often a world's): keep it quick |
| `available()`, `mods()` | `boolean`, `List<String>` | A fishing mod is heard and catches are on; the mods by name |
| `has(feature)`, `features()` | `boolean`, `Set<Feature>` | What the server's mods give |
| `rarity(name)`, `rating(score)`, `word(text)` | | "Epic" gives 3; 97 gives "perfect"; "Zone 1 Forest" gives "zone_1_forest" |

Every catch is also a player action, so Quests, Pass and any plugin count it without the class (amount 1 unless said):

| Action | When |
|---|---|
| `fish_caught:<subject>` | Every catch |
| `fish_new:<subject>` | The first fish of a kind (mods with a journal) |
| `fish_size:<subject>` | A catch with a size; the amount is the size in whole cm |
| `fish_missed:<item id>` | A fish that got away (Anglers' Almanac) |

The subject is the item id, the rarity and the kind, then every detail known as one lower-case word:
`"Fish_Pike Rare fish perfect night full_moon zone1 emerald_grove forest zone1_rain bait_worm"`. A goal that needs
all of its words ("Legendary night") finds them there. Tempest Jobs pays its Angler job (and any job set to fishing,
work `fish`) with bonuses for new kinds, perfect reels and size; Tempest Quests has "Catch fish", "Discover kinds of
fish", "Catch big fish" and "Reel in perfectly" goals, each offered only while a mod gives what it needs.

> **Note:** Cozy Tales: Fishing needs Hytale 0.8; Anglers' Almanac and Gone Fishing, Hytale 0.7. Gone Fishing's rarity
> is its fish item's quality.
