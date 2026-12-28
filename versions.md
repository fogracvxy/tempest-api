# API versions

What each Core API version added, to check before you use it.

## Reference: Core API versions

`CoreAPI.API_VERSION` is the version a plugin was built against; `CoreAPI.runningVersion()` is the one installed on
the server. Check the running version before touching anything newer than your lowest supported Core, and keep that
code in a class of its own.

| Version | Added |
|---|---|
| 60 | `Areas` (`choose`, `of`, `show`, `hide`, `cancel`, `clear`, `choosing`, `reopen`, `on`; `Look`; `Limits` with `blocks`, `chunks` and `ground`, `Choice`, `Result`, `End`, `From`), `AreaBox` and `Registrations.areas()`: a player chooses an area by two corners, around them or with the game's selection tool. `HudLines.onlyFor` and `offered`: a line only some players find in /board |
| 59 | `Chats`: the server's chat for every plugin (`active`, `line`, `broadcast`, `tag`, `isMuted`, `listen`, `stopListening`; `Provider` and `said` for the plugin that draws it) and `Registrations.chat(provider)`; `ChatHeads.tag` gives the tag to that plugin when ChatHeads does not run. `ChatGroups` (`Provider`, `has`, `members`) and `Registrations.chatGroups`: who is in a party with whom, for the party channels of the chat. `SaveSoon` (`save`, `now`, `saveAndWait`, `flush`, `close`): files written in the background, or waited for when something was paid. `Webhook` (`check`, `isSet`, `gone`, `send`, `escape`, `close`): messages to a Discord channel. `Pictures` (`add`, `path`, `has`, `remove`, `removeAll`, `Answer`): PNG pictures added while the server runs. `ItemLook.of(stack)`: an item's name, quality colour, wear and tooltip lines. `InputKeys.define` and `undefine`: keys in Controls that come and go with a feature. `PlayerHeads.onDrawn`, `stopListening` and `pathNow`: told when a head is there, and a path that never reads a file; `CasinoSettings.edit(player, tab)` (or with a permission of its own, and a button back to the window it was opened from); `Setting.items(...).carried()`: an item list that also shows what the admin carries as pictures to click, up to 100 items; `ItemRows.atLeast` and `ItemData.keepJson`: one settings tab on its own, not registered, such as the settings of one warp; `Journeys` (`places`, `go`, `active`; `Registrations.places` to offer places, `Registrations.journeys` for the plugin that brings players there); `BlockedWords.in(name, words)`; `Flight` (`allow`, `end`, `byOther`): which plugin lets a player fly. `ItemData.whole(stack)`: as `encode`, and with the wear of a used tool, for things that come back to their owner. `MapPlaces.Kind.only(sees)`, `isPersonal` and `shows(player, key)`: places on the map for some players only, such as their own |
| 58 | `ModBlocks`: other mods' ores, trees and crops, known by what they are (`known`, `kindOf`, `mods`); `ModItems` (`allowed`: what an admin does not want); `BlockGuards` and `Registrations.blockGuard`; `BrokenBlocks`; `Claims` asks every claims plugin, `Claims.ownedElsewhere`; `PlayerActions` with what it was about; `ChatHeads`; `AfkFilm`; `PlayerSaves.alsoSave`; `Creatures.health` and `worthless`; `GrownOre`; `Worlds.isTemporary`; `Setting.refused`; `ServerSetup.Part.next`; `Connect` (`Target` with `now`, `change`, `remove`, `show` and `hidden`, `suggest`, `suggestAgain`, `unsafe`, `safeInstead`, `market`, `look`, `missing`, `added`, `allow`, `Kind`), `ConnectUndo`, `ConnectHistory` and `Registrations.connectTarget` |
| 1 | Core 1.0.0: `Registrations`, `JsonFiles`, `Economies`, `CasinoSettings`, `HelpTopics`, `HudLines`, `Leaderboards`, `Placeholders`, `PlayerActions`, `WalletEvents` and the rest of the first release |
| 2 | `AdminLog`, `RateLimit`, and settings tab groups (`tempest.admin.<group>`) |
| 3 | `PlayLimits`, `HudLines.compact`, `Themes`, dropdowns and item pickers in settings (`Setting.choice`, `Setting.item`), tab icons, `ItemIcons.ids` and `pretty` |
| 4 | The Tempest board's line names and keys (`HudLines.name`, `nameOf`, `keys`, `lineFor`) |
| 5 | `Boosts` and `Registrations.boost`; `PlayerActions.QUEST_COMPLETE` and `CONTRACT_DELIVER` |
| 6 | `Mailbox` (/mail) and `HudLines.startOff` |
| 7 | `MapPlaces` and `Registrations.mapKind` |
| 8 | `Unlocks` and `Registrations.unlockFeature`, `unlockProvider`, `onUnlock` |
| 9 | `Activity` and `Perks.highestPercent` |
| 10 | `Perks.Bonus.PASS_XP` |
| 11 | `SettingsTab.defaults` (Reset to defaults) |
| 12 | `JsonFiles` config versions with migrations, and `JsonFiles.rename` |
| 13 | `Doctor` (/tempest doctor) and `Registrations.doctor` |
| 14 | `Levels`: player levels from a leveling mod |
| 15 | `Levels` dungeon, wave gate and raid clears; `Boosts.LEVELING_XP` |
| 16 | `Levels` XP, level cap, class, race, mob level, parties, raid starts, `meets`, `hasClass`, `mobGold`, `mobKilled`, `playersAtLevel`, `serverClears`, `serverPrestige`; `Registrations.levelingTab`, `levelingFeature`; `Unlocks.isUnlocked` |
| 17 | `Demand` and `Registrations.demandSource`; `HudLines.progress` |
| 18 | `Rewards`: item and command rewards the same in every plugin |
| 19 | `Skills` (MMO Skill Tree) and its moments as `PlayerActions`; MMO Skill Tree as a leveling mod next to Endless Leveling; `Registrations.endlessTab` |
| 20 | `Setting.info` (a (?) explanation beside a setting) and `Setting.permission` (a setting only players with that permission may change) |
| 21 | RPG Leveling found by `Levels`; `Leveling.classTier`, `Levels.classTier`; several mods may `Levels.register`, each a choice in the admin's "Leveling mod"; `Perks.Bonus.LEVELING_XP` |
| 22 | Show-when rules on settings (`shownWhen`, `shownWhenOn`, `shownWhenAboveZero`, `shownWhenChosen`), followed live in the menu; `Levels.has`, `Leveling.has` |
| 23 | `Hub`: the Tempest hub (`/tempest hub`); plugins add their row and signs with `Registrations.hubArea` and `hubPage`. Comes with the next Core release |
| 24 | `Claims`: land claims for every plugin (who owns a place, what a player may do there), answered by Tempest Claims or read from Simple Claims; `Registrations.claimsProvider` and `publicBlocks`. Comes with the next Core release |
| 25 | `PartyHud`: party frames on the screen drawn by Core from a plugin's parties; `Registrations.partyHud` |
| 26 | Party renown in `Claims`: `renownLevel`, `seasonRenown`, `addRenown` (inside Claims' daily cap for other plugins) and `partiesAtLevel`, answered by Tempest Claims |
| 27 | `SettingsTab.MOST_SETTINGS`: a settings tab holds up to 250 settings, for tables of rows made of a dropdown and the fields it shows; `ItemRows`, a list of items as rows of item pickers |
| 28 | `Setting.items`: a list of items shown as one "add an item" dropdown with the items under it (count, X to take one out); `ItemRows.of` now makes one, and `ItemRows.read/add/remove/amount` change its text; `CommandLists`, console commands in a menu as a list (a line per command with an X, one "+ Add a command" dropdown with ready-made rewards: crate keys, coins, a message) |
| 29 | `ItemLists`, a list of items in a page (a row per item with its count and an X, one "add an item" dropdown); `CommandLists.split` and `join` for commands kept as one line |
| 30 | `Targets`, a searchable "which one" dropdown of the game's blocks, items or monsters, with families ("Any Ore") |
| 31 | `Setting.adder`, a searchable "Add..." dropdown that adds names to a list kept as text with commas (shown with the list's own field) |
| 32 | `ItemData` (`special`, `encode`, `decode`, `describe`): items that carry more than their id (enchantments, other mods' data) kept whole; `Mailbox.Item(id, amount, stack)` and `stack()`, so mail gives them back whole |
| 33 | Kept exact items for prizes and rewards: `ItemData.problem` (a backpack must be empty, an item a mod tracks by its own id is never copied), `keep`, `kept`, `make`, `tokenOf`, `itemOf`; item lines hold a kept item's token (`Weapon_Sword_Iron#1a2b3c4d x1`); `ItemLists.HAND` and `ItemLists.change(..., held)` |
| 34 | `ItemData.bookkeeping` and `identity` (a mod's own fields such as ItemDisplay, hashes and versions are never part of what an item is); `ItemData.kindOf`, one key for the same exact item however worn and in whatever order it was written |
| 35 | The admin's rules for other mods' item fields (`ItemData.rules`, /tempest -> Custom items): fields that change with use (shown, never matched), more bookkeeping, fields that hold items or make an item one of a kind; `ItemData.visible`, `changes`, `displayName` (a mod's own name for the item), `fields` (the inspector, `/tempest item`) |
| 36 | `Steady`: a page's scrolling lists keep the rows that did not change (same file, same click data), so a click never takes the player back to the top; `new Steady("#List")`, `apply(cmd, events)` before `sendUpdate`, `reset()` in `build` |
| 37 | `Later` (a task on a world's thread after a delay) and `Creatures` (`role`, `is`): the same on Hytale 0.7 and 0.8, which removed `World.scheduleAfter` and moved creatures' data to `NPCComponent` |
| 38 | `ServerSetup` and `Registrations.setupPart`: the setup wizard (/tempest setup), each plugin's part fits it to a kind of server, with a preview first and undo after |
| 39 | `PlayerHealth.activeMinutes` and `firstDay`: minutes really played and each player's first day (player health, /tempest players; the rewards for playing) |
| 40 | `storage.Storage` and `Storage.Target`: files or a MySQL or MariaDB database (/tempest, Saving), connections to it, a connection test |
| 50 | `TableRows.Column.color(name)`: a table column whose cells are colour pickers, kept as "#RRGGBB"; a new row starts white (ColoredNames' colours). `Column.isColor()` |
| 57 | `PlayerHeads.UNKNOWN`: a grey head with a question mark (Core's own picture), which `path` gives for a player whose head is not drawn yet, instead of the map's player icon (`NONE`, still given when heads are off) |
| 56 | `PlayerHeads`: a player's head as a picture drawn from their skin, for an AssetImage on any page or HUD (`path(viewer, uuid)`, `has`, `on`, `NONE`) |
| 55 | `FishLog`: every player's catches and the server's fishing records (`of`, `records`, `record`, `serverKinds`, `listen`), its page `ui.FishLogPage`; `Fishing.connect(mod, features)`: any fishing mod tells Tempest its catches (`Connection.caught`, `missed`, `close`) |
| 54 | `Fishing`: catches from any fishing mod the server runs (Cozy Tales: Fishing, Anglers' Almanac, Gone Fishing), heard the same way: `listen`, `available`, `mods`, `Catch` (item, rarity, kind, size, new species), also as the player actions `fish_caught:` and `fish_new:` |
| 53 | `Lang.onPlayerLanguageChanged(listener)` and `Lang.removePlayerListener(listener)`: one player picked their own language (/language), to resend a plugin's texts to that player only |
| 52 | `Setting.checked(check)`: one more check of a setting's value after its own, returning why it is refused or null, such as a table's command column that Core's Rewards must accept (Claims' perk tables) |
| 51 | `Claims.firm(event)` and `Claims.isFirm(event)`: a plugin that cancels a game event for its own reasons (a guarded block, an aiming click) marks it firm, so a claims plugin with the final say over other protection mods never lets it through. Call it right after `setCancelled(true)`, behind `CoreAPI.runningVersion() >= 51` |
| 49 | `WorldText.show(viewer, x, y, z, text, "#RRGGBB", size, seconds)`, `available()`, `NORMAL`: words floating in the world for one player, facing them, fading after their time (Hytale 0.8's text shape: names on borders, progress over plots). Nothing on Hytale 0.7 |
| 48 | `InputKeys.onPress(plugin, id, player -> ...)`, `onRelease`, `available()`: keys a plugin adds to the game's Controls on Hytale 0.8 (server input actions; the key is an asset, `Server/InputActions/<id>.json`, in the plugin's jar). Called on the player's world thread; nothing on Hytale 0.7 |
| 47 | `Setting.itemTable` and `TableRows.Column.item`, `TableRows.addItem`, `TableRows.itemColumn`: a table whose rows are items picked from a searchable "+ Add an item" dropdown, each shown with its icon and name and its own numbers and tick boxes (Shop's rules per item) |
| 46 | `PlayerSaves.now(ref, store)`: saves a player at once after items move for coins, a listing or a trade (the game saves every 10 s, and a crash in between would copy the items); `PlayerSaves.enabled()`. Plugins reach it through their generated `CoreNotice.saveNow` |
| 45 | `Setting.table`, `Setting.fixedRows` and `settings.TableRows` (`Column.number`, `Column.check`, `Column.text`, `read`, `cells`, `write`, `writeCells`, `add`, `remove`, `set`, `setText`): a table of rows added with "+ Add" and taken out with an X, each row the same small number fields and tick boxes, kept as one text |
| 44 | `Setting.maxLength(characters)` and `Setting.MAX_LONG_TEXT`: a text setting that takes more than 64 characters (up to 1000), such as a web address or a webhook link |
| 43 | `Storage.shares(part)`, `Storage.SHAREABLE`, `Storage.logDays()`, `Storage.justPaused(part)`, `pausedAt`, `pausedAtDb`, `notePaused`, `savedTarget()`: what the servers share is the admin's choice (/tempest, Saving); `SharedData.download`, `useOwnFile`, `tampered`, `isTampered`, `accept`, `sealAll`, `takeAlerts`: a part shared again and sealed records; `storage.SharedScores`, `Leaderboards.resetShared(id)` and `Leaderboards.networkWide(id)`: leaderboards for the whole network; `Storage.retryDelay`, `Storage.ping`, `storage.StorageHealth` (outages, latency, `listen`), `storage.Backups` (`now`, `list`, `folder`, `last`), `storage.PlayerSnapshots` (`part`, `take`, `list`, `find`, `pin`, `rollback`): outages told, backups and rollbacks; `SharedData.saveLater(player, json)` (routine saves batched, never waited for; `saveNow` drops an older queued one); `SafeFiles.write(path, Supplier<String>)` (the text made while no other save of the file runs); SafeFiles saves and reads of one file never overlap |
| 42 | `storage.SharedData`: players' data that follows them between the servers sharing a database, held by one server at a time |
| 41 | `Storage.check`, `Storage.Safety`, `Storage.lastSafety`, `Target.encrypted`, `Target.local`: the database safety check and encrypted connections |
