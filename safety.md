# Safety and helpers

Admin logs, rate limits, play limits, AFK checks, the doctor, crash-safe files, player health, the setup wizard and helpers for Hytale 0.7 and 0.8.

## Who changed what: `AdminLog` (API version 2)

Record admin changes so servers with several staff can see who did what. Lines go to
`universe/mods/atomictempest/admin-log/<day>.log`; `/tempest log` shows the newest. Line breaks in the text are
removed, so a typed name cannot add a false line.

```java
AdminLog.record(player.getUsername(), "Dragons", "Bounty: 250 -> 500");
AdminLog.record(AdminLog.CONSOLE, "Dragons", "Reset every dragon");
```


## Stopping floods: `RateLimit` (API version 2)

At most once in a while per key, for announcements, payments and messages a player could repeat:

```java
if (RateLimit.allow("dragons:announce:" + player, 30_000)) { announce(...); }
```


## A daily limit for games of chance: `PlayLimits` (API version 3)

The admin sets one daily limit per player for every game of chance together (`/tempest`, General, "Daily limit for
games"; 0 = none). A game counts each stake before it takes the money, and gives it back if the money is not taken
or the stake is refunded:

```java
Message stop = PlayLimits.reserve(player, bet);   // counts the bet, or says why not (shown to the player)
if (stop != null) { player.sendMessage(stop); return; }
if (!economy.withdraw(player, bet, "Dragon dice")) { PlayLimits.release(player, bet); return; }
```

`PlayLimits.check(player, amount)` says why without counting (for a price shown before buying);
`PlayLimits.leftToday(player)` is what the player may still stake today.


## Who is really playing: `Activity` (API version 9)

Pay for time played only to players who are there. A player counts as active while they turned their view in the last
`Activity.AFK_MINUTES` (5) minutes; water pushing them or standing in a farm moves them but never turns their head.
A player who has just joined counts as active.

```java
if (Activity.isActive(uuid)) { addMinutePlayed(uuid); }
Activity.idleMillis(uuid);   // how long they have not turned their view
```

Tempest Pass (minutes played) and Tempest Events (playtime goals) use it. Check `CoreAPI.runningVersion() >= 9` first.


## Catching money from nothing: `Doctor` (API version 13)

`/tempest doctor` looks through every plugin's settings for ways players could make money from nothing, before they
find them. A plugin that pays coins or takes items for coins adds a check, and its prices take part in every check the
doctor runs across plugins:

```java
core.doctor(new Doctor.Check() {                                     // Registrations
    public void prices(Doctor.Market market) {
        // where players buy items for coins, and get coins for items, with the settings as they are now
        market.buy("my stall", "Ingredient_Bar_Iron", 12, 0, "/mystall");        // 0 = no daily limit
        market.sell("my bounty board", "Ingredient_Bar_Iron", 20, 64, "/bounties");
        market.play(Doctor.CRATE_OPENS, averageLossPerOpening, "my crate");    // for quests that count openings
    }
    public void check(Doctor.Market market, Doctor.Findings findings) {
        long worth = market.worth("Rock_Gem_Diamond");                // the most any plugin pays for one
        if (myPrize > myPrice) findings.problem("prize", "My prize is worth more than it costs.", "My price");
    }
});
```

Core itself finds every item bought cheaper in one place than it sells for in another, and every game recipe whose
parts, bought at their cheapest, cost less than what it makes sells for (items only admins may craft are left out).
A finding is `problem` (money from nothing), `warning` (easy to farm) or `hint`. Its key must stay the same between
checks, as the admin can mark it "on purpose". A fix is a command (`"/shop"`) or the label of a setting in /tempest,
which the FIX button searches for. Texts are for admins and may be English. Give the most a player can get (rank perks
and running `Boosts` included): the doctor is there for the worst case. `new Doctor.Findings(list)` collects findings in a
plugin's own tests. Check `CoreAPI.runningVersion() >= 13` first, and keep the check in a class of its own.


## Saving files safely: `SafeFiles`

All six plugins save through it, and other plugins may too. A save survives a crash or power cut at any moment:
the text goes to `name.tmp` (flushed to disk), the old file becomes `name.bak`, then the new one takes its place.

```java
SafeFiles.write(path, gson.toJson(data));                          // throws IOException if it could not save
MyData data = SafeFiles.load(path, reader -> gson.fromJson(reader, MyData.class));  // null if no copy can be read
SafeFiles.exists(path);                                            // also true if only the .tmp or .bak is left
```

`load` uses the newest complete copy; a file that cannot be read is kept as `name.broken-<time>` and the backup is
used instead.


## Saving without holding up the game: `SaveSoon` (Core, API version 59)

A file written on a world's thread stops that world for as long as the disk takes. `SaveSoon` writes in the background:
many changes within two seconds become one save, the newest state wins, and a save that fails is tried again.

```java
private final SaveSoon saver = new SaveSoon("MyMod");

saver.save(FILE, this::text);                      // returns at once; text() is called on the saving thread
String text() { synchronized (lock) { return JsonFiles.toJson(data); } }   // your lock only while it reads

public void shutdown() { saver.close(); }          // writes what is left, at most 5 seconds
```

For something that was paid for, wait before you tell the player: `saver.saveAndWait(FILE, this::text, 10_000)`. Take the
money, mark the item, save, tell; when it answers false, give the money back and take the mark away. It waits for the
disk, so never on a world's thread (a command's `execute` runs on a thread of its own; from a page use
`CompletableFuture.supplyAsync` and come back with `world.execute`), and never while you hold the lock `text()` takes.


## Who really plays: `PlayerHealth` (API version 39)

Core keeps, for each player, the first day they joined and the minutes they really played (time away from the
keyboard never counts, see `Activity`). It feeds /tempest players (player health) and the rewards for playing.

```java
long minutes = PlayerHealth.activeMinutes(uuid);   // really played, ever
long first = PlayerHealth.firstDay(uuid);          // LocalDate.toEpochDay, -1 never seen, BEFORE_RECORDS from before Core kept them
```

Players the game already knew when player health started (universe/players) count as players from before the
records: never new, never given the starter kit.


## The setup wizard: `ServerSetup` (API version 38)

`/tempest setup` (and an admin's first `/tempest` on a new server) asks what kind of server it is (Survival, RPG,
Friends) and lets every plugin fit itself to it in one go. The admin sees every change with a tick box, unticks what
they do not want, and applies the rest. A plugin takes part with a `Part`:

```java
core.setupPart(new ServerSetup.Part() {          // Registrations: removed again by close()
    public String title() { return "Jobs"; }
    public List<ServerSetup.Change> preview(ServerSetup.Kind kind) {
        return List.of(new ServerSetup.Change("farmer", "Adds the Farmer job"),
                new ServerSetup.Change("rate", "Pay: 2 a crop (now 1)", rateIsAsItComes));  // false: starts unticked
    }
    public List<String> apply(ServerSetup.Kind kind, Set<String> chosen) {   // only the ids still ticked
        ServerSetup.backup("Jobs", jobsFile);                                // before anything is written
        ...; return List.of("Added the Farmer job");
    }
    public boolean canUndo() { ... }
    public List<String> undo() { ...; return List.of("Removed the Farmer job"); }
});
```

What the admin still has to do by hand goes in `next()` (API version 58): a short sentence each, shown under "What to do
now". It is asked after `apply`, so leave out what is done already.

```java
    public List<String> next() {
        return stallPlaced() ? List.of() : List.of("Players need a stall to shop at: type /shop stall classic and place the block.");
    }
```

The rules, so a setup never spoils a server that has its own content:
- only add what is missing (matched by name or item id), never delete, rename or reprice what the admin made;
- a setting the admin changed from how it comes is offered unticked (`Change(id, text, false)`);
- `ServerSetup.backup(plugin, files...)` before writing (to `universe/mods/atomictempest/setup-backups/<time>/`); it
  throws if it cannot copy, and then the part changes nothing;
- remember what was added with `ServerSetup.fingerprint(thing)`: undo removes only what still has the same
  fingerprint, so anything the admin edited since (or a crate placed in the world) stays;
- check every item id exists, keep to the free edition's limits; `apply` and `undo` run off the world thread, one run
  at a time on the whole server.


## Hytale 0.7 and 0.8 alike: `Later` and `Creatures` (API version 37)

Hytale 0.8 removes `World.scheduleAfter` and moves a creature's data from `NPCEntity` to a new `NPCComponent`. A
plugin that uses either directly crashes on one of the two versions; these work on both:

```java
Later.after(world, () -> player.sendMessage(...), 2, TimeUnit.SECONDS);   // was world.scheduleAfter(task, 2, SECONDS)
String role = Creatures.role(store, ref);    // "Skeleton_Fighter", or null if it is not a creature (was npc.getRoleName())
Creatures.is(store, ref);                    // any creature: mob, animal, trader
```

`Later` waits on Core's timer, then hands the task to the world's queue (skipped if the world stopped, as before).
A system's query can stay `NPCEntity.getComponentType()`: 0.8 still puts it on every creature, only its methods are
gone. Check `CoreAPI.runningVersion() >= 37` before using them when your plugin may meet an older Core.


## Keys in the game's Controls: `InputKeys` (Core, API version 48; keys that come and go 59)

A key in your jar (`Server/InputActions/<id>.json`) is there even while the feature behind it is off. Define it instead when the
feature starts:

```java
InputKeys.define(plugin, "Mymod_Open", "server.mymod.key.name", "server.mymod.key.desc", null);  // null: unbound; or "T"
InputKeys.onPress(plugin, "Mymod_Open", player -> open(player));   // once, not each time it is defined
InputKeys.undefine(plugin, "Mymod_Open");                          // the feature is off, and in shutdown()
```

False on Hytale 0.7, for an id another plugin has, or when the game does not take it (the log says why). Each word of the id
starts with a capital. Not on a world's thread: it writes a small file.


## Other helpers

- `Currency`: the money's name (`format`, `name`, `singular`, `plural`). Use it instead of writing "copper".
- `ChatPrefix.of(text, "#RRGGBB")`: a coloured chat tag such as "[Dragons]".
- `ItemIcons.safe(itemId)`: an item id that is safe to draw; Coins' coin items fall back to similar game items when
  Coins is not installed.
- `CoinStacks.of(amount)` (in Coins): the coin items that make up an amount (for dropping coins).
- `ReservedDrops.spawn(...)`: dropped items only one player can pick up for a while.
- `CraftRestrictions.restrict(itemId, () -> allowed)`: admin-only crafting with an on/off switch.
