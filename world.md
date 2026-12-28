# Map, hub, town and demand

Places on the world map, the Tempest hub, features the town unlocks and items the server wants.

## Places on the world map: `MapPlaces` (API version 7)

Register a kind of place and Core does the rest: a tab in `/tempest` (on or off, icon, colour, name, size, compass, who
sees it, how far away, which worlds), changing or hiding one place from `/places`, and each player picking what their
map shows.

```java
// Blocks: Core remembers each one when it is placed or used, and forgets it when it goes
core.mapKind(new MapPlaces.Kind("nest", "Dragon nests", Message.translation("server.dragons.map.nest"))
        .icon("Tempest_Star.png").color("#E74C3C").item("Rock_Gem_Ruby")
        .blocks(id -> id.equals("Dragon_Nest")));

// Or your own list, asked for every few seconds on any thread, so keep it quick
core.mapKind(new MapPlaces.Kind("dragon", "Dragons", Message.translation("server.dragons.map.dragon"))
        .places(() -> dragons.stream()
                .map(d -> new MapPlaces.Place(d.id(), d.world(), d.x(), d.y(), d.z(), d.name())).toList()));

MapPlaces.refresh();   // after a change that should show at once
```

`Kind.startOff()` leaves a kind off until an admin turns it on. A place's `key` must stay the same, as admins' changes
are kept under it. The second argument of `Kind` is what admins read in `/tempest`; the third is what players read.
Icons are files in `Common/UI/WorldMap/MapMarkers`, so an asset pack can add its own: `MapPlaces.ICONS` lists what every
server has. Paint them white with a dark edge and the admin's colour tints them.


## Choosing an area: `Areas` (Core, API version 60)

One way to choose an area for every plugin: two corners hit by hand (nothing breaks while they choose), so many blocks around the player, or
the box a builder drew with the game's own selection tool. The player sees the box in the world and its size, and presses "Use this area"
before your plugin hears of it.

```java
core.areas();                                        // once, with your Registrations

Areas.choose("MyMod", player, Message.translation("server.mymod.lair"), Areas.Limits.blocks("mymod.lair", 100_000, 64), result -> {
    if (result.end() == Areas.End.CHOSEN) {
        makeLair(result.choice().box());             // check your own rules again here
    }
});
```

- `Limits.blocks(permission, mostBlocks, mostSide)` or `Limits.chunks(permission, mostChunks)`: with chunks the area grows to whole ones.
  `Limits.ground(permission, mostBlocks, mostSide)` is for land: from the bottom of the world to the sky, whatever heights the corners
  have, and `mostBlocks` counts blocks of ground.
- What your plugin thinks of the area while they choose: `Areas.choose(plugin, player, what, limits, box -> Areas.Look.good(priceLine(box)), then)`.
  `Look.good(line)` makes the outline green, `Look.bad(line)` red, and only a good one can be used. `new Look(line, false, taken, better)`
  draws the parts in the way in red and offers the part you would take (`better` is asked for once) with one press. It is asked a few
  times a second at most, on the player's world thread. Check price and rules again with the answer.
- `Areas.reopen(plugin, player)` opens the window again while they still choose for you: call it from your command. What a player chose for
  your plugin stays for some minutes, so the next question begins with it; `Areas.clear(player)` when it is used up.
- Left click sets a corner, also far away; the outline follows the player's eyes until the second one; right click opens the window.
- The answer comes exactly once, on the player's world thread (`LEFT` and `STOPPED` on any). On `REPLACED` do not ask again by yourself.
- `Areas.of(player)` is the area they chose or drew before; `Areas.show`/`hide` draws an outline only that player sees; `Areas.on()` says
  whether the server allows it (/tempest, Choosing areas): hide your button when not.
- A chosen area only says where; what may be done there is your plugin's to check.


## The Tempest hub: `Hub` (API version 23)

`/tempest hub place` builds a spawn area with a row for every plugin's blocks and a sign for every page; `remove` puts
the ground back. Add your plugin's row and pages in `setup()` (guard it: `CoreAPI.runningVersion() >= 23`):

```java
core.hubArea(new Hub.Area("dragons", "Dragons", 50, () -> List.of(
        new Hub.Block("Dragon_Altar", "Altar", new Hub.Placed() {
            public void placed(String world, Vector3i pos) { altars.add(world, pos); }    // as if a player placed it
            public void removed(String world, Vector3i pos) { altars.remove(world, pos); }
        }))));
core.hubPage(new Hub.Page("Dragons", "dragons", 50));   // a sign that runs /dragons for whoever clicks it
```

Rows are built from the lowest order (Shop 10, Slots 20, ATMs 30, Crates 40). The blocks are asked for when the hub is
built. `removed` gets the position of each of your blocks, so find yours by position. Names and signs need Tempest
Holograms; without it the blocks work and the pages open with their commands.


## Features the town unlocks: `Unlocks` (API version 8)

Some features should wait until the server has earned them: savings interest once the town has a bank, market stalls
once the market hall stands. Describe each such feature, and ask Core before using it:

```java
core.unlockFeature(new Unlocks.Feature("dragons:nest_rewards", "Dragon nest rewards",       // Registrations
        Message.translation("server.dragons.unlock.nests"), "Rock_Gem_Ruby"));
if (Unlocks.isOn("dragons:nest_rewards")) { payNestReward(); }
core.onUnlock((feature, on) -> { if (feature.equals("dragons:nest_rewards")) refreshNests(); });
```

- The id is your plugin's name and the feature; keep it the same, as admins' choices are kept under it. The second
  argument is what admins read in menus, the third what players read on `/town`.
- **Without a provider every feature is on**, so a server without Tempest Town works as before and your plugin's own
  settings decide. Tempest Town is the provider (`tempest:town`): an admin ties features to unlocks there (always on,
  always off, or once a building is finished, a date has come or another unlock came first). A feature no unlock names
  stays on.
- `isOn` is asked from any thread and answers from memory, so call it as often as you like. A listener hears a feature
  switched on or off on the thread that changed it.
- Your own provider (a plugin that decides unlocks some other way): `core.unlockProvider("mymod", feature -> ...)`
  returns `TRUE`, `FALSE`, or `null` to leave the feature on. A feature is off when any provider says off. Tell the
  plugins with `Unlocks.fire(feature, on)` when your answer changes.
- `Unlocks.features()` lists every described feature (Town's editor shows them); check `CoreAPI.runningVersion() >= 8`
  first when your plugin may run with an older Core.


## Items the server wants: `Demand` (Core, API version 17)

A plugin with orders tells Core what is wanted; any plugin asks Core, so neither depends on the other. Tempest
Contracts provides the items of its open server orders (players' own contracts do not count, so a cheap one cannot
raise everyone's pay); Tempest Jobs pays more for work that brings one in.

```java
core.demandSource("myplugin", () -> Set.of("Ore_Iron", "Wood_Oak_Trunk"));   // removed by core.close()
Demand.isWanted("Ore_Iron_Stone");   // true: the id contains a wanted id ("_Item" endings are ignored)
Demand.wanted();                     // every wanted id now, from every source (kept for 10 seconds)
```
