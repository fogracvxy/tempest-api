# Fishing mods

Catches from Cozy Tales: Fishing, Anglers' Almanac and Gone Fishing, through one API.

## Catches from fishing mods: `Fishing` (Core, API version 54; your own mod and the log 55)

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

### Your own fishing mod: `Fishing.connect` (API version 55)

A fishing mod Core does not know connects itself and tells Core its catches. Every Tempest plugin then counts them
like the mods above: Jobs pays Anglers, Quests counts goals, Events runs fishing tournaments, and the fishing log keeps
them. Admins see your mod in /tempest, General, Fishing mods, and can turn its catches off there. Leave out the time and
place and Core adds them from the game when you report on the player's world thread.

```java
Fishing.Connection fishing = CoreAPI.runningVersion() >= 55
        ? Fishing.connect("My Fishing Mod", EnumSet.of(Fishing.Feature.SIZE, Fishing.Feature.JOURNAL)) : null;
// When a fish bites (rarity 0 Common to 4 Legendary):
fishing.caught(new Fishing.Catch(uuid, "My Fishing Mod", "Fish_Salmon_Item", 1, Fishing.Kind.FISH, 63.5, isNewSpecies));
fishing.missed(uuid, "Fish_Salmon_Item");   // a fish that got away
fishing.close();                             // in your plugin's shutdown()
```

### Players' heads as pictures: `PlayerHeads` (Core, API version 56)

Each player's head, drawn from their own skin when they join and kept on disk, so leaderboards show offline players'
heads too. Put the path in an `AssetImage`; Core sends the picture to the viewer the first time.

```java
if (CoreAPI.runningVersion() >= 56) {   // in a class Main reaches only after this check
    String head = PlayerHeads.on() ? PlayerHeads.path(viewer, member) : null;   // UNKNOWN (a grey head) until drawn
    cmd.set("#Row #Head.Visible", head != null);
    if (head != null) cmd.set("#Row #Head.AssetPath", head);
}
```

Since API version 59: `PlayerHeads.onDrawn(uuid -> ...)` tells when a head is there, so a page that showed `UNKNOWN` can ask
for the path again (called on the drawing thread; `stopListening` in `shutdown()`). `PlayerHeads.pathNow(viewer, uuid)` is
`path` without ever reading a file: use it on a timer or for every chat line.

### Your own pictures: `Pictures` (Core, API version 59)

Pictures in your jar need nothing. For one made or added while the server runs:

```java
Pictures.add("mymod-crown", bytes);                    // a PNG up to 256x256 and 128 KB; answers ADDED or why not
String path = Pictures.path(viewer, "mymod-crown");    // sent to this viewer the first time; null: none
if (path != null) cmd.set("#Row #Icon.AssetPath", path);
Pictures.removeAll("mymod-");                          // in shutdown()
```

`add` looks at every pixel: not on a world's thread. Nothing is kept on disk, so add yours again at each start.

### Every player's catches: `FishLog` (Core, API version 55)

Core keeps a fishing log from every mod at once: for each player the catches, fish, trash, treasure, monsters, perfect
reels and fish that got away, and for each kind of fish how many, the biggest and when the first was caught; for the
server the record (biggest fish) of each kind. Players open it with `/fishlog` (the admin can rename the command or
have none: never `/fish`, which fishing mods use) and the hub's sign. Core adds the leaderboards "Anglers", "Fish
collectors" and "Biggest fish" (only with a mod that gives sizes; Holograms boards show them too), the placeholders
`{fish_caught}`, `{fish_kinds}` and `{fish_biggest}`, and announces a beaten record in chat.

```java
if (CoreAPI.runningVersion() >= 55) {
    FishLog.Book book = FishLog.of(uuid);        // never null
    long kinds = book.kinds();
    FishLog.Species pike = book.of("Fish_Pike_Item");   // null when never caught
    FishLog.Record record = FishLog.record("Fish_Pike_Item");   // the server's biggest, or null
    FishLog.listen((now, before) -> { /* a record fell; before is null for the first with a size */ });
    player.getPageManager().openCustomPage(ref, store, new com.atomictempest.core.ui.FishLogPage(playerRef));
}
```

| Method | Returns | What |
|---|---|---|
| `on()` | `boolean` | The admin keeps the log |
| `of(uuid)` | `Book` | `caught()`, `fish()`, `trash()`, `treasure()`, `monsters()`, `perfect()`, `missed()`, `species()`, `kinds()`, `biggest()`, `of(itemId)` |
| `records()`, `record(itemId)` | `List<Record>`, `Record` | The biggest fish of each kind: `itemId()`, `sizeCm()`, `holder()`, `name()`, `at()`, `mod()` |
| `serverKinds()` | `List<ServerKind>` | Every kind caught here, how many in all and who caught the most |
| `listen(listener)`, `stopListening(listener)` | | A record fell |
| `itemName(id)`, `cm(size)` | `Message`, `String` | A fish's name in the reader's language; "54.5" |
