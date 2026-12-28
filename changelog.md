# Changelog

Every release of the Tempest plugins, newest first.

## 2026-12-28

### Core 1.20.0

- New: choose an area by hitting two corners, by so many blocks around you, or with the game's own selection tool. Land claims use it first; switch it on or off in /tempest, Choosing areas.
- Look at a block and click, also from far away: the outline follows your eyes, a panel says what to do next, green can be used and red cannot. Right click opens the window again, and nothing you chose is lost when you close it.
- Fixed: in rare cases two payments at the same moment (a contract delivered while somebody bought lottery tickets, or a claim's taxes) could stop the server until a restart.
- Fixed: /plugin reload could freeze the whole server when a player had just joined, or an admin had a page with a command list open.
- Typing in a text field of /tempest, General no longer sends all texts to all players with every letter.
- An open /tempest follows when a plugin's tabs come or go (a plugin reloaded, a leveling mod started), and a click in an outdated menu never changes another setting.
- In the hub, a hit that is refused no longer pushes anybody.
- More admin texts and hints of /tempest are translated into every language.

### Coins 2.10.4

- Fixed: a /pay and a quest reroll of the same player at the same moment could wait for each other for ever.

### Quests 1.10.2

- Fixed: /plugin reload could freeze the server when an admin opened the goal editor at that moment.

### Pass 1.6.4

- Claim all saves once instead of once per reward: with a shared database the world no longer waits for each one. When the server cannot save, the player is told so.

### Events 1.7.4

- Fixed: /plugin reload could freeze the server when an admin opened the event editor at that moment.

### Jobs 1.6.3

- Fixed: /plugin reload could freeze the server when a player opened the jobs page at that moment.

### Claims 1.11.0

- New: claim exactly the blocks you choose. In /tempest, Claims you decide whether players claim whole squares (as before), exactly what they select, or both. All land claimed so far stays as it is, also when you switch.
- New: choose exact blocks on the claim map. Press Exact blocks, zoom in as far as a single block, and click two corners.
- New: click two corners on your own land there to give back just that part, and get your share of the price back.
- New: give a player a plot on your land, also just 4 x 4 blocks. Plots on the claim page, or /claims give Anna, then two corners on the map or in the world. They build there and nowhere else. Add land makes a plot bigger later.
- Land that cannot be claimed shows in red with the reason, and one button takes the biggest part of your choice that can.
- Two corners are enough, at any height: the land always goes from the bottom of the world to the sky. The window shows blocks, price and daily upkeep before anybody pays.
- Small land costs little: price and upkeep count by the block. Shortest and longest side, the distance to other parties, how many separate places, the price of a block and more are settings.
- A list of all your pieces: see each one in the world, give back a whole one or a part of it.
- Whole squares can be chosen by two corners too (Choose an area, on the claim map), and admins protect a place the same way.
- Better protected: strangers no longer ride away with horses, carts and boats, or break the carts and boats. Whoever rode in can always ride out.
- A free bed on players' land becomes the respawn point only of those who may use things there. Hit a stranger's bed on your land to get it back.
- Many more gaps in the protection of claimed land closed, among them items on the ground, chests, animals, coops, doors and water at a border. We recommend this update to every server.
- Bought chunks stay with a party as long as its land needs them, and come back by themselves. Nobody loses land.
- Before you ally with a party that anybody can join, and before /claims disband, Claims says what it means and asks once more.
- Days on which the server was off no longer count as days without paying or playing.
- Fixed: a party that could not pay and then gave back all its land could never claim again.
- Fixed: /claims buy took money although the party was already at the server's hard limit.
- After the update: a horse that a visitor left on your land before is not known yet. Ride it out for them once. A party with an inn allows visitors "use", so that they can sleep in its free beds.
- Going back to an older Claims later: land claimed exactly is not protected while the older version runs. It is kept, and is there again after updating.

## 2026-12-25

### Core 1.19.1

- **Important fix for Hytale 0.8: changing a setting on the General tab of `/tempest`, such as the board title, could freeze the whole server.** Please update.

## 2026-12-25

### Core 1.19.0

- **Ready for the new Tempest Essentials:** homes, warps, kits, graves and travel stones. Update Core first, then the other plugins.
- Your map can show places that only one player sees, such as their own grave or a warp they have the permission for.
- `/tempest doctor` warns you when a shop buys an item that players can multiply by crafting.
- An admin who is hidden counts as not here, in every Tempest plugin that asks who is online.
- In `/tempest`, the name of each plugin stands right over its tabs.
- Fixed: `/plugin reload` of Tempest Core left every other Tempest plugin stopped. Core now starts them again by itself.
- For developers, API 59: places to travel to, places on the map for one player, who lets a player fly, items kept with their wear, words not allowed in names, and one settings tab opened on its own. Everything older works as before.

### Coins 2.10.3

- An admin who is hidden is not offered as somebody to pay.

### Events 1.7.3

- Fixed: the time left of an event no longer runs into the painted tent on `/events`.

### Contracts 1.6.4

- An admin who is hidden is not offered when players put out a bounty.

### Trade 1.3.4

- An admin who is hidden counts as not here when somebody wants to trade.

### Claims 1.10.0

- **A home for your party:** `/claims sethome` on your own land, and `/claims home` brings every member there. `/claims openhome` lets visitors come, too. It needs Tempest Essentials, which does the travelling.
- **Members can fly on their own land.** It is off at first: switch it on in `/tempest`, Claims, for everyone or for a price a minute. Who flies over the border lands softly.
- Flying that another plugin allows, such as `/fly`, is left alone.
- A hidden admin is not shown when players invite somebody.
- Fixed: when your bag was full, a visitor beside you could get the rest of an item lying on your land.
- With a Tempest Core that is too old, it says so and tells you what to do.

### Essentials 1.0.0

- **First release: homes, warps, kits, graves and travel stones in one window.** Type `/travel`.
- **You died? Your things wait for you.** They lie safe in a grave, shown on your map. Click it, and everything goes back to where you had it.
- **Travel stones:** craft one, place it, click it, and travel to the other stones you have found.
- Homes with a name and a picture, open to visitors if you like; warps, spawn, the way back, a random place, and asking a friend with `/tpa`.
- Kits made of what you carry: once, every few hours, for new players or for a rank.
- For admins: give back lost items, backups of what players carry, what dying takes, items nobody may use, peace for newcomers, your own commands such as `/rules`, and a page for your helpers with notes, kick and bans.
- **Players ask the staff for help** with `/helpop`, and read the answer even when they come back later.
- A restart every day with a countdown for players, or one with `/restart 5`.
- Permissions as you know them from Minecraft, such as `essentials.homes.10`. Works with LuckPerms and the game's own groups.
- Everything is changed in `/tempest`, in 8 languages. Homes, warps and spawns of EliteEssentials can be taken over.

## 2026-12-23

### Core 1.18.1

- **Update Tempest Core first.** From now on every Tempest plugin needs the newest Core. With an older one the server does not start and says "UPDATE TEMPEST CORE" and what to do. Your world, coins and settings are safe.
- **Tempest Connect (`/tempest connect`): every mod on your server, what Tempest does with it, and each of its items with a switch for the shop, a crate, a server order and a quest.** One click puts it in at a safe price, one takes it out. Admins read one line when a new mod is found. Both can be switched off.
- Tempest Connect remembers: an item you switch off and on again has the same price, chance and order as before, not the suggested ones.
- The start page adds everything that is safe of all mods at once: look at the list first, leave out what you do not want, and one Undo takes it all back. Undo goes back step by step through all you did.
- Click an item for its price, its chance in the crate, its order and its quest, and change them right there. Find items by name, by type or by what an update brought.
- Don't allow an item or a whole mod, and Tempest never offers it: it goes out of the shop, crates, server orders and quests, and comes last in every list to pick from.
- When any mod takes a world down, `/tempest connect` and the doctor say which one it was, until it is updated.
- The hub, projects, stalls and claimed land are now also kept from buckets, hammers, hoes, sickles, flamethrowers and capture crates, and a protected barrel can no longer be carried off.
- Slot machine winnings lying on the ground are never lost after a restart.
- Reloading Tempest Core while slot machine winnings lie on the ground no longer freezes the world.
- Reloading a plugin can no longer freeze a server that also runs a vein mining mod.
- With leveling mods (Endless Leveling, RPG Leveling, elite mobs), an ordinary mob no longer pays like a boss: job pay and mob coins go by the health its kind has, and its level keeps its own bonus. Summoned creatures pay and count for nothing.
- With Lucky Mining and any mod like it, ore it grows still drops but pays no coins, XP or quest progress, and it no longer changes blocks in land the player may not break. Three switches in /tempest, General.
- What Tempest refuses stays refused, also when another protection mod answers "allowed" after it.
- Items from your other mods come first wherever you pick an item, in every Tempest plugin. Type the mod's name to find them all (switch in /tempest, Custom items).
- Fixed: an explosion could break a protected hub, a project under construction or a player's stall.
- Fixed: with a vein mining mod, players could take blocks of the hub, a project or a stall. A vein that would reach one, or someone's land, is refused before it starts (switch in /tempest, General).
- Land claimed in Simple Claims or QuestLines Claims counts for every Tempest plugin, also next to Tempest Claims: supply drops stay off it, and stalls and job pay follow its rules. A switch for each mod in /tempest, General.
- `/tempest doctor` names other mods known to break a server or clash with Tempest, and mods made for another Hytale version.
- Slot winnings kept for the winner can no longer be taken with Pickable Loot.
- `/guide`, which opens for new players, starts with a welcome page on servers without Tempest Economy: what the server has, a sentence each, and buttons that open it.
- Fixed an item dupe: a coin or item left lying at an ATM, shop counter, slot machine or daily reward could merge with the ones thrown only for show and become more. The same way someone could take another player's slot winnings.
- Fixed: a mod built for another version that listens to Tempest could stop all job pay (and other timers) until the next restart.
- Fixed: when another mod cleared a player's HUD (a minimap switched off), the board, money counter and party frames kept sending to it, which could disconnect the player. They now stop, and come back by themselves.
- Simple Claims: its allies, permissions and public settings count in Tempest, and one failed answer no longer opens all its land to Tempest's plugins.
- Fishing mods are heard again after a `/plugin reload` of them.
- Admins are told when plugins that need money (Jobs, Shop, Quests...) run without any money plugin: one line when they join, once after each server start. Off in `/tempest`, General.
- The money counter's help page only shows when the server has money.
- Other mods' ores, trees and crops are known by what they are, whatever the mod calls them: a mod's iron ore counts as iron ore in jobs, quests, events and ore coins. Nothing to set up; off in `/tempest`, Custom items.
- `/tempest mods` lists every mod that adds items, and which ores, trees and crops Tempest found in it.
- New admins are told where to begin: a line after joining, a first page of their own in `/guide`, and "Start here" at the top of `/tempest`. The setup wizard ends with a list of what to do now, step by step.
- `/tempest hub place` first says where it builds and what gets lost, and builds only when you type it again. All its messages are in 8 languages.
- The doctor says what to do about a mod that can harm your server. `/tempest` says why a switch cannot be turned on, and the message about new versions says how to update.

### Shop 1.9.7

- Tempest Connect adds another mod's items at safe prices, with undo. An item without a price waits in the shop, unseen by players, until you set one.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- An item switched off and on again in Tempest Connect comes back at the same place, in the same category and with everything you set on it.
- The shop editor shows the prices you set, and says so when you yourself would pay less because of your rank, a deal or an event. Players see in the shop what their rank takes off.
- Much-repaired items count as worn in the shop and at stalls.
- Daily deals and limits count for each shop line on its own. The shop asks again when a price rose while you were looking.
- Faster joining for stall owners with a full mailbox. Stalls no longer close when rent is due during a Coins reload.
- Add items has a "From your mods" list that shows everything one mod adds.
- The editor suggests prices from what an item's parts cost on your server. They never let players earn more by buying, crafting and selling than they already could, and are only used when you click.
- Fixed: a player's stall could be copied with a vein mining mod, with an explosion, or by placing it where another plugin refuses it.
- A reforged item that gained experience still sells back to its shop line, as `/tempest`, Custom items promises.
- The shop tells the owner what is missing: a stall to shop at, the first items, or a money plugin. Players with coins only in their bag read how to put them in the wallet.
- `/stall buy farmer`, `/stall district add Market 20` and `/stall find iron bar` work as written. Nobody pays for a stall while there is no place to put one.

### Claims 1.9.3

- Trust ends when a player joins or leaves the party, and it can be taken back while they are offline.
- **Your own items always come back to you:** what you drop on protected land, or lose by dying there, you can pick up again. Others still cannot take it. Switch: `/tempest`, Claims.
- An item lying on protected land no longer fills your chat with the same line: you read once that it is not yours, and where an admin changes that.
- **Protect where I stand** in `/claims` is only there for server land such as Spawn, no longer beside your own party's land. With a server land picked, it makes that one bigger.
- **Protect where I stand** marks on the map exactly which squares it will protect before you click again, and says at once when you stand on someone else's land or nothing there is free.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- An assistant suspended for unpaid tax no longer leads, and nobody lets themselves off.
- A party's linked bank is unlinked when its owner gives the bank to someone else.
- Players can no longer pay for land in dungeons and other worlds that are deleted afterwards. `*` in the world lists stands for any text (`arena*`).
- With "Claims has the final say", loot chests of other mods stay closed while someone has them open.
- Renown seasons keep following the Pass after it is reloaded.
- The party work tax keeps working after Jobs is reloaded.
- Players can no longer claim over someone's land in Simple Claims or QuestLines Claims.
- The party work tax only counts what Tempest Jobs really paid.
- Fixed: with "final say" on, a block mined with a vein mining mod could drop twice.
- Chests of other parties stay locked for benches however far a mod lets benches look.
- **Protect your spawn with one button:** "Protect where I stand" in `/claims`, or `/claims protect`. `/claims protect Arena` makes a second place with its own rules.
- Who may not build somewhere reads why and what to do: an admin on protected land, a visitor, or a member whose party's rules say no.
- `/claims join` takes your newest invitation, and party names with a space work. A party that cannot pay for its land is told when a member joins.

## 2026-12-23

### Core 1.18.0

- **Update Tempest Core first.** From now on every Tempest plugin needs the newest Core. With an older one the server does not start and says "UPDATE TEMPEST CORE" and what to do. Your world, coins and settings are safe.
- **Tempest Connect (`/tempest connect`): every mod on your server, what Tempest does with it, and each of its items with a switch for the shop, a crate, a server order and a quest.** One click puts it in at a safe price, one takes it out. Admins read one line when a new mod is found. Both can be switched off.
- The start page adds everything that is safe of all mods at once: look at the list first, leave out what you do not want, and one Undo takes it all back. Undo goes back step by step through all you did.
- Click an item for its price, its chance in the crate, its order and its quest, and change them right there. Find items by name, by type or by what an update brought.
- Don't allow an item or a whole mod, and Tempest never offers it: it goes out of the shop, crates, server orders and quests, and comes last in every list to pick from.
- When any mod takes a world down, `/tempest connect` and the doctor say which one it was, until it is updated.
- The hub, projects, stalls and claimed land are now also kept from buckets, hammers, hoes, sickles, flamethrowers and capture crates, and a protected barrel can no longer be carried off.
- Slot machine winnings lying on the ground are never lost after a restart.
- Reloading Tempest Core while slot machine winnings lie on the ground no longer freezes the world.
- Reloading a plugin can no longer freeze a server that also runs a vein mining mod.
- With leveling mods (Endless Leveling, RPG Leveling, elite mobs), an ordinary mob no longer pays like a boss: job pay and mob coins go by the health its kind has, and its level keeps its own bonus. Summoned creatures pay and count for nothing.
- With Lucky Mining and any mod like it, ore it grows still drops but pays no coins, XP or quest progress, and it no longer changes blocks in land the player may not break. Three switches in /tempest, General.
- What Tempest refuses stays refused, also when another protection mod answers "allowed" after it.
- Items from your other mods come first wherever you pick an item, in every Tempest plugin. Type the mod's name to find them all (switch in /tempest, Custom items).
- Fixed: an explosion could break a protected hub, a project under construction or a player's stall.
- Fixed: with a vein mining mod, players could take blocks of the hub, a project or a stall. A vein that would reach one, or someone's land, is refused before it starts (switch in /tempest, General).
- Land claimed in Simple Claims or QuestLines Claims counts for every Tempest plugin, also next to Tempest Claims: supply drops stay off it, and stalls and job pay follow its rules. A switch for each mod in /tempest, General.
- `/tempest doctor` names other mods known to break a server or clash with Tempest, and mods made for another Hytale version.
- Slot winnings kept for the winner can no longer be taken with Pickable Loot.
- `/guide`, which opens for new players, starts with a welcome page on servers without Tempest Economy: what the server has, a sentence each, and buttons that open it.
- Fixed an item dupe: a coin or item left lying at an ATM, shop counter, slot machine or daily reward could merge with the ones thrown only for show and become more. The same way someone could take another player's slot winnings.
- Fixed: a mod built for another version that listens to Tempest could stop all job pay (and other timers) until the next restart.
- Fixed: when another mod cleared a player's HUD (a minimap switched off), the board, money counter and party frames kept sending to it, which could disconnect the player. They now stop, and come back by themselves.
- Simple Claims: its allies, permissions and public settings count in Tempest, and one failed answer no longer opens all its land to Tempest's plugins.
- Fishing mods are heard again after a `/plugin reload` of them.
- Admins are told when plugins that need money (Jobs, Shop, Quests...) run without any money plugin: one line when they join, once after each server start. Off in `/tempest`, General.
- The money counter's help page only shows when the server has money.
- Other mods' ores, trees and crops are known by what they are, whatever the mod calls them: a mod's iron ore counts as iron ore in jobs, quests, events and ore coins. Nothing to set up; off in `/tempest`, Custom items.
- `/tempest mods` lists every mod that adds items, and which ores, trees and crops Tempest found in it.
- New admins are told where to begin: a line after joining, a first page of their own in `/guide`, and "Start here" at the top of `/tempest`. The setup wizard ends with a list of what to do now, step by step.
- `/tempest hub place` first says where it builds and what gets lost, and builds only when you type it again. All its messages are in 8 languages.
- The doctor says what to do about a mod that can harm your server. `/tempest` says why a switch cannot be turned on, and the message about new versions says how to update.

### Holograms 1.6.4

- Waiting times of hologram clicks survive a restart.
- Coloured text and pictures no longer turn black for a moment when many mods are installed.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Clickable and rank-only holograms work correctly with several worlds.
- `/holo` opens the menu.

### Coins 2.10.2

- A server crash right after spending or banking coins no longer mixes up money and items.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Ore coins: the first block of a vein (vein mining mods) pays too, once, and a refused break pays nothing.
- Other mods' ores drop the coins of their kind: a mod's iron ore as iron ore.
- Fixed: a block from another mod with its own ore coin entry could be placed and mined again for coins without end.
- The setup wizard says how to place a cash machine.

### Lottery 1.1.7

- If the winner cannot be paid, tickets and pot stay for the next drawing.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Who wins while away is told at the next join. `/lottery` explains how to win and how to buy tickets.

### SlotMachine 1.5.1

- A win is paid into your wallet if you leave while the reels turn. A token spin always uses its token.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Players see the real chances: how often a spin wins, the jackpot's chance, and how much comes back over many spins, where they choose their bet and in `/guide`.
- The machine is easy to find in the creative inventory, and says so when the server has no money plugin.

### Shop 1.9.6

- Tempest Connect adds another mod's items at safe prices, with undo. An item without a price waits in the shop, unseen by players, until you set one.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- The shop editor shows the prices you set, and says so when you yourself would pay less because of your rank, a deal or an event. Players see in the shop what their rank takes off.
- Much-repaired items count as worn in the shop and at stalls.
- Daily deals and limits count for each shop line on its own. The shop asks again when a price rose while you were looking.
- Faster joining for stall owners with a full mailbox. Stalls no longer close when rent is due during a Coins reload.
- Add items has a "From your mods" list that shows everything one mod adds.
- The editor suggests prices from what an item's parts cost on your server. They never let players earn more by buying, crafting and selling than they already could, and are only used when you click.
- Fixed: a player's stall could be copied with a vein mining mod, with an explosion, or by placing it where another plugin refuses it.
- A reforged item that gained experience still sells back to its shop line, as `/tempest`, Custom items promises.
- The shop tells the owner what is missing: a stall to shop at, the first items, or a money plugin. Players with coins only in their bag read how to put them in the wallet.
- `/stall buy farmer`, `/stall district add Market 20` and `/stall find iron bar` work as written. Nobody pays for a stall while there is no place to put one.

### Quests 1.10.1

- Tempest Connect makes gather and craft quests for another mod's items, hidden from players until you show them.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Crafting at a bench counts what was really made. Trades between players no longer fill coin quests, and broken blocks no longer count for server quests.
- Daily and weekly quests pay once across a network.
- With a vein mining mod, the first block of a vein counts too, once. A block another plugin refuses does not count.
- Goals such as "mine 30 ores" count other mods' ores, trees and crops too.
- Quests that need a plugin you do not have are hidden from players until you install it, and the admin list says which one.

### Crates 1.9.5

- Tempest Connect makes a crate for each mod out of its items, rarer by quality, hidden from players until you show it. Its price follows its prizes, so opening it never earns money.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Leaving or changing worlds while a crate is open no longer loses the prize or blocks your next crate.
- With AFK Experience: its film no longer starts over a spinning crate.
- The game says how to put a crate at your spawn and how to give keys. New example: the Silver Key Crate, so silver keys open something. `/cratekey` warns when no crate takes that key.

### Coinflip 1.1.2

- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Plain words instead of codes: a fair coin, 50% each. How to check it is in `/guide`.

### Pass 1.6.3

- A tier that cannot be given is paid back.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- A new server starts with an example season, and adding tiers starts the season that day. Before, the days ran out while the pass was still empty.
- Admins are told when a season is over and nobody earns XP. Players read how premium is given when it is not for sale.

### Events 1.7.2

- Only money earned from the server counts for earn-money goals.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- With a vein mining mod, the first block of a vein counts too, once.
- Ore events count other mods' ores too.
- `/events drop` no longer sends an empty crate: it says which prize to set first.

### Contracts 1.6.3

- Tempest Connect makes weekly server orders for another mod's items, never above the safe price.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Contract and market money is never lost when the economy is away: it is paid later, or waits in /mail.
- Contracts ask for plain items only, and much-repaired items count as worn.
- Fixed: selling some of a stack of enchanted items on the market listed the whole stack (an item dupe).
- Fixed: two items that differ only in experience no longer come out as copies of the first; each buyer gets the item from the listing they paid for.
- An empty board tells the admin how to add the first order, the setup wizard adds two safe daily orders, and `/guide` has a button that opens the board.

### Projects 1.6.4

- Projects only take items that are like new. Refunds are safe if the server crashes, and plots waiting to be cleared are always protected.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- With AFK Experience: its film no longer starts while you place a building from above.
- Enchanted and reforged items are never used up as plain building material.
- The place page explains how to pick a building, and says at once, not at the end, when a building is too big or another project has to be finished first.

### Town 1.5.2

- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- The manage page explains what an unlock is, and that you can leave everything as it is.

### Jobs 1.6.2

- **Job pay could get stuck for everyone, often until a restart, and the server could hang while stopping, with several players working. Fixed.**
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Crafting at a bench counts what was really made, farmers are paid when the crop is really picked, and the Builder is paid once for each spot.
- Work orders, weekly prizes and level rewards come once, also after a clock change or on a network.
- Switching from AdvancedJobs? `/jobs import AdvancedJobs` shows what would come over; add `confirm` to copy the levels. A backup is made first, and no coins are paid.
- With EineNT's VeinMining, good miners and woodcutters can get larger veins (off at first).
- Other mods can add pay for their own blocks and hear payments and level-ups. The XP they may give a player an hour has a limit (20,000 at first).
- A break that another plugin refuses no longer pays.
- Fixed (Pro): Vein miner and Tree feller paid for the extra blocks but dropped no ore and no logs. Now they drop what mining them by hand does.
- Fixed (Pro): next to a vein mining mod, the same blocks could be paid more than once.
- New players get their first job by working: the first tree they cut, ore they mine or crop they harvest makes them a Woodcutter, Miner or Farmer, and it already pays. Before, work paid nothing until they found `/jobs`. Only for players who never had a job; which jobs, and on/off, in `/tempest`, Jobs.
- Players are told once which job pays for the work they are doing, when they do not hold it. On/off in `/tempest`, Jobs.
- `/guide` has a button that opens the jobs page.
- Other mods' ores, trees and ripe crops pay without setting anything up.
- Without a money plugin the jobs page says that jobs give levels only, and no longer counts money nobody got.
- The crew page says what it needs: why the working time starts again, what the daily gift gives, and when a bigger crate or more stamina would not help yet, before you pay.
- A player who reached the most job money for this hour is told so, and when pay goes on. The Crew button is called "Hire workers". `/jobs rush miner` works as written.

### Trade 1.3.3

- Enchanted items have a purple mark in the trade window, and the tooltip of every item says what it has.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Much-repaired items show how worn they are.
- Both players read how close they must stand before the trade starts.

### Claims 1.9.2

- Trust ends when a player joins or leaves the party, and it can be taken back while they are offline.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- An assistant suspended for unpaid tax no longer leads, and nobody lets themselves off.
- A party's linked bank is unlinked when its owner gives the bank to someone else.
- Players can no longer pay for land in dungeons and other worlds that are deleted afterwards. `*` in the world lists stands for any text (`arena*`).
- With "Claims has the final say", loot chests of other mods stay closed while someone has them open.
- Renown seasons keep following the Pass after it is reloaded.
- The party work tax keeps working after Jobs is reloaded.
- Players can no longer claim over someone's land in Simple Claims or QuestLines Claims.
- The party work tax only counts what Tempest Jobs really paid.
- Fixed: with "final say" on, a block mined with a vein mining mod could drop twice.
- Chests of other parties stay locked for benches however far a mod lets benches look.
- **Protect your spawn with one button:** "Protect where I stand" in `/claims`, or `/claims protect`. `/claims protect Arena` makes a second place with its own rules.
- Who may not build somewhere reads why and what to do: an admin on protected land, a visitor, or a member whose party's rules say no.
- `/claims join` takes your newest invitation, and party names with a space work. A party that cannot pay for its land is told when a member joins.

### ColoredNames 1.1.1

- With ChatHeads: no double join lines, and ranks stay visible next to job titles and name colours.
- **Needs the newest Tempest Core (free): update Core first.** With an older Core the server does not start and says how to update it. Your world and data are safe.
- Play-time unlocks no longer count AFK minutes (switch in /tempest).

## 2026-12-22

### Core 1.17.3

- Fixed: enchanted items sent by mail (a stall's returns with a full inventory, rewards) arrived without their enchantments.
- Fixed: `/plugin reload` of two plugins right after each other could, rarely, freeze the whole server.
- Fixed: an error in the log when Core was reloaded while players were online (#279).
- /tempest tabs with several item lists open quicker: a hidden list is sent only when it shows.
- Usage numbers: a single-player world now reports with one random id for the computer, so every new world no longer counts as a new server, and says that it is single-player (/tempest stats shows the report; the privacy page lists it).
- Fixed: after /plugin reload with a fishing mod, the log could show "Could not listen to FishingCatchEvent".

### Coins 2.10.1

- The wallet (and every ATM) has a **My vault** button. New vault settings: players may buy rows (on/off), only at an ATM, and a permission to use the vault. Ranks can get more free rows with `coins.vault.rows.N` (for example `coins.vault.rows.5`).
- **Item vault**: `/vault` opens a chest only you can open, anywhere. It starts with 3 rows (27 slots); `/vault upgrade` buys one more row for coins, each a bit dearer than the last (a money sink), up to 6 rows. Items keep their enchantments and wear, and the vault is saved the moment anything goes in or out. Admins set the free and most rows, the prices and items kept out in `/tempest` -> Item Vault, or turn it off. Items of other mods keep all their data, also when the mod is removed for a while.
- `/guide` has an Item vault page: your vault's size, the next row's price, what it keeps and how Put All works, with a button that opens it.

### Lottery 1.1.6

- Fixed: `/plugin reload` of Lottery, and stopping the server, waited five seconds each time.

### Contracts 1.6.2

- Fixed: the daily limit on PvP rewards, and the wait before the same two players count again, started again after a server restart.

### Jobs 1.6.1

- New crew settings: a permission to use the crew, and how many seconds the second click of a purchase may wait. Pro: ranks can get more workers with `jobs.crew.workers.N` (for example `jobs.crew.workers.3`, up to 20).
- New on the crew page: a daily gift (a boost for the whole crew, coins, and a rare find on day 7) and rare finds for every job. All of it can be changed or switched off in /tempest, Jobs crew and Jobs crew items.
- A running boost (gift, pep talk, golden moment) shows big on the page: how many times faster, the time left and what it adds an hour.
- `/guide` has a page for the crew: how long a worker works, collecting and selling, upgrades, the daily gift, pep talks, golden moments and rare finds, with a button that opens the crew. It only lists what the server has on.
- The crew page's tooltips stay open: the page no longer sends them again every second.
- Paid upgrades (Level up, Stamina, Bigger crate) ask for a second click: the button turns green with "Click again" and the line above says what it buys and for how much, so nobody pays by mistake (on/off in `/tempest`, Jobs crew).
- The crew page says how long a worker really keeps working and why it stops ("until the crate is full" or "then it rests"), shows how full the crate is, and every button explains itself when you point at it (what the next level, hour of Stamina or bigger crate brings).
- Daily gift: one a day, seven days shown ahead. A missed day takes nothing away (admins can change that).
- Rare finds: players see every chance, and a find is sure after 20 hours of work without one.
- Fixed: Collect lost everything above 1,000 of one item in a worker's crate.
- Fixed: a crate sold partway because of the daily coin limit kept the items it was paid for.
- Fixed: a crash right after collecting or selling a crate could bring the crate back (#402).
- Fixed: the daily limit of coins from the crew started again after a server restart.
- Fixed: a crash right after hiring or upgrading a worker could take the coins and lose the upgrade.
- The crew page shows what the next worker level brings.
- Players no longer read about the free edition on the crew page; only admins do.
- Dismissing a worker keeps it when its crate cannot be handed over because the mailbox is full.
- The /tempest Jobs crew items tab opens quickly: it shows one job at a time, picked at the top.

### Claims 1.9.1

- When nobody may claim in a world, admins now read which /tempest lists to check.

## 2026-12-18

### Core 1.17.2

- The settings of the new Jobs crew in every language.

### Jobs 1.6.0

- New: the crew. Hire workers who gather for you, even while you are offline (/jobs crew, or Crew on the jobs page).
- A worker for a job you hold (the first one is free) gathers that job's items into a crate while you play and while you are away, animated on the page. Level it up (milestones double what it gathers), buy Stamina for longer shifts and bigger crates, give a pep talk, click golden moments, then collect the crate (saved first) or sell it.
- While you were away: a few seconds after joining, a page shows what each worker brought back, with Collect all and Sell all, and a tip when a worker stopped early. It waits until no other window is open.
- A sound for every crew moment (hire, level up, milestone, collect, sell, golden moments, the away report), each one picked in /tempest, or none, with its loudness.
- Admins set everything in /tempest, "Jobs crew" and "Jobs crew items": what each job's worker gathers and how fast, prices, hours, crates, a daily coin limit, the away report, the sounds and the looks.
- Free: one worker up to level 25. Pro: a worker for every job, up to level 200.
- Woodcutters are paid for the whole tree: the logs that fall when you cut a trunk now pay (100% by default, /tempest "Logs that fall with the tree pay").
- Big trees' thick "full" trunk logs now pay like any log, and start the tree feller skill.
- The felled-tree bonus now fires when the tree comes down, once per tree.

## 2026-12-17

### Core 1.17.1

- Admin screen texts for Claims' new "Make a party on the first claim" setting, in every language.

### Jobs 1.5.1

- With VeinMining, the first ore of every vein is paid now, like the rest of the vein.

### Claims 1.9.0

- Claim in one click, and your chests stay safe from other players' benches and vein mining
- A player without a party just picks land and presses Claim: a party with their name is made for them (on/off in /tempest, only while founding a party is free). /claims rename gives it a new name.
- Crafting benches use every chest within 14 blocks (up to 64 with GrabFromFar), whoever owns it. Chests in land where the player may not open chests are now left out of the bench, so nobody crafts with your materials from outside.
- RepairBench pays repairs from nearby chests: one that reaches chests in another party's land can't be used there.
- With VeinMining, one break could take blocks inside other parties' claims. A vein that would reach such land is now refused, and every block inside claims stays protected.
- The claim map no longer says "Too many: room for 0 more" to a player who has no party yet.

## 2026-12-15

### Core 1.17.0

- Players whose head is not drawn yet get a grey head with a question mark instead of the map arrow
- Anonymous usage numbers a few times a day (Tempest plugins and versions, Hytale, Java, errors in our code), so we can fix problems faster; no player data. /tempest stats shows exactly what is sent; off in /tempest > General
- Slot Machine Pro counts as Pro in /tempest info

### Coins 2.10.0

- deleted save files take their backups with them
- each player's head on the leaderboards (with Core 1.16 or newer)

### SlotMachine 1.5.0

- no more flickering parts on the Jungle machine, the Bank Vault and the other ATMs and stalls, a Jungle reel window without holes, and every theme on its own button
- Jungle Temple machine theme, a stone temple with an idol whose eyes glow and jaw opens on a win, torches and swaying vines

### Shop 1.9.5

- Smaller fixes and improvements.

### Events 1.7.1

- deleted save files take their backups with them

### Projects 1.6.3

- deleted save files take their backups with them

### Claims 1.8.0

- A new claim map: arrows to move it, - and + to zoom, Back to me, your head where you stand, a key and numbered steps
- Players can claim anywhere on new servers: land no longer has to touch (servers that set it keep their setting)
- /claims protect: an admin protects the place they stand on in one step, no setup needed
- Protect a whole world, like a lobby, in /tempest > Claims: nobody builds or breaks there
- Admins make and claim spawn by clicking (/claims town); commands no longer need - or 0 for empty places, and a refusal says what to do
- /guide explains parties in other worlds, and shows admins how to claim spawn and towns step by step
- Saving settings no longer redraws the whole world map, only land that looks different

## 2026-12-12

### Core 1.16.0

- Players' heads, drawn from their own skin, in the party frames. A switch in /tempest turns them off.
- Deleting one of Tempest's save files now removes its backups too, so old data does not come back.

### ColoredNames 1.1.0

- A new /names: your own head, name tag and chat on one page, with tabs for Colours, Prefixes, Titles, Style, Chat, Auras and Nickname, and cards framed by rarity. Your head shows with Tempest Core 1.16 or newer.
- Prefixes like [VIP] in chat and on their own line over the head (Hytale 0.8): free, a rank's, bought or given.
- Titles after the name ("Steve · The Brave"), on a line of their own over the head.
- Players can write their own prefix and title and pick its colour, if you allow it.
- Bold and italic names, a colour and style for chat text, and nicknames.
- Join and leave lines in the player's own look.
- Colours, prefixes, titles, styles, nicknames and auras can all be given as prizes.
- Pro: auras around the player (sparkles, stars, hearts, glow) in their name's colour.
- Pro: prefixes and titles that fade or move through the rainbow.
- Pro: items earned by playing, with progress on the card, and limited items sold only between two dates.

## 2026-12-11

### Core 1.15.0

- Works with fishing mods: Cozy Tales: Fishing, Anglers' Almanac and Gone Fishing. Every catch reaches all Tempest plugins, and other mods can use them too. A switch in /tempest, General.
- Each mod's own details come along: fish sizes (Cozy Tales), how well a fish was reeled in, the weather and the bait (Anglers' Almanac), and for every mod the time of day, the moon, the zone and the biome. Settings and goals that need one show only while a mod gives it.
- New fishing log, /fishlog: every kind of fish a player caught, their biggest and their first, and the server's records. Leaderboards for catches, kinds found and the biggest fish, and a chat line when a record is beaten. The command can be renamed or turned off; it never takes another mod's command.
- Each fishing mod can be turned off on its own, and any other fishing mod can connect to Tempest through Core's API.

### Quests 1.10.0

- New goals with a fishing mod: "Catch fish", "Discover kinds of fish", "Catch big fish" (Cozy Tales) and "Reel in perfectly" (Anglers' Almanac). A goal can ask for several things at once: "Legendary night", "full_moon rain", a rarity, a fish, treasure, a zone or a biome.

### Events 1.7.0

- Fishing tournaments: three new goals with a fishing mod: most fish, rarest catches (points for each rarity, in /tempest) and the biggest fish, where the best three are the three biggest single fish. A filter picks which catches count: a fish, "rare", "night", "full_moon", "rain"...
- A ready-made Fishing Tournament event is added once a fishing mod runs.

### Jobs 1.5.0

- New Angler job: paid for every catch from a fishing mod, more for rarer fish, double for the first fish of each kind; trash pays nothing. Switch it on in /jobs, EDIT. Any job can be set to fishing too.
- Angler bonuses for a perfect or great reel (Anglers' Almanac) and for big fish (Cozy Tales), each a setting. Without a fishing mod, fishing jobs stay hidden from players.

## 2026-12-10

### Core 1.14.0

- Works with LevelingCore as a leveling mod: levels, XP, level-up rewards and XP boosts, classes from ClassesCore and LevelingCore's mob levels. Pick it in /tempest, Leveling.
- Players can pick their own language for all Tempest plugins with /language (Italian, German, Polish and the rest, even the ones Hytale does not offer). Until they pick, they get the server's language or their game's. Admins can turn it off in /tempest, General.
- /tempest, the setup wizard, the doctor and the help screens now show in the admin's language (German, Spanish, French, Italian, Polish, Portuguese, Russian); searching /tempest works in that language too. Commands stay English. A switch in /tempest, General turns it off.
- Map places set to stay off the compass (ATMs, shops, crates, land pins) no longer show on it.
- Checked on Hytale 0.8 (Update 8), out today.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Holograms 1.6.3

- The Holograms settings tab in /tempest is now in all 8 languages.
- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Coins 2.9.2

- The daily calendar no longer opens over other windows or in a fight: it waits until no other mod's page is open and the player has not hit or been hit for 10 seconds (a setting in /tempest; 0 turns the wait off).
- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### SlotMachine 1.4.2

- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Shop 1.9.4

- Long summaries in admin lists and market rows wrap onto two lines instead of being cut off.
- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Quests 1.9.2

- Works with LevelingCore too (besides Endless Leveling, RPG Leveling and MMO Skill Tree); the Leveling tabs in /tempest are in all 8 languages.
- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Crates 1.9.4

- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Coinflip 1.1.1

- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Pass 1.6.2

- Works with LevelingCore too (besides Endless Leveling, RPG Leveling and MMO Skill Tree); the Leveling tabs in /tempest are in all 8 languages.
- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Events 1.6.2

- Long summaries in admin lists and market rows wrap onto two lines instead of being cut off.
- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Contracts 1.6.1

- Works with LevelingCore too (besides Endless Leveling, RPG Leveling and MMO Skill Tree); the Leveling tabs in /tempest are in all 8 languages.
- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.
- "Hold the item you want to sell first" now shows in the player's language.

### Projects 1.6.2

- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Town 1.5.1

- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Jobs 1.4.1

- Works with LevelingCore too (besides Endless Leveling, RPG Leveling and MMO Skill Tree); the Leveling tabs in /tempest are in all 8 languages.
- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Trade 1.3.2

- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### Claims 1.7.0

- The claim map does it all: select your own chunks and the red Unclaim button gives them back (two clicks). Giving land back never cuts it in two while new land must touch it: give back the outer chunks first, or a whole part at once.
- Admins manage spawn and towns from the claim map: pick a server land in the new dropdown, then click free chunks to claim them for it or its chunks to free them (no price, limit or distance). Chunks in a plot a player holds stay. Rules then opens that server land's rules.
- Land colours: party leaders pick their land's colour on the claim map (14 colours), and admins pick each server land's colour.
- Pointing at a chunk on the claim map shows whose it is; after claiming or giving back, the land picture under the map updates at once.
- Every piece of a land gets its own pin on the world map, always on the land itself, with the land's name.
- The Claims perks and Claims seasons tabs in /tempest open at once: each kind of perk is its own small table ("+ Add a row", an X to take one out), with one item picker for the whole tab.
- A season place can now give items, coins and a command at once. Your perks and prizes stay as they were.
- Claim flags stay on the world map and no longer fill the compass. Players see only the nearest free chunks (16 by default). Both are settings in /tempest.
- The claim page: selected squares and party colours sit exactly on the land picture, selecting stops at the land your party has room for, and Claim is greyed out while it cannot go through.
- Admin screens (settings, editors, lists) show in the admin's language: German, Spanish, French, Italian, Polish, Portuguese or Russian. Commands stay English.
- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

### ColoredNames 1.0.2

- No more cut-off text in longer languages: labels, buttons and dropdowns shrink to fit, and Edit, Copy, Delete and Log buttons are wider.

## 2026-12-08

### Core 1.13.1

- Fixed: moving your party frames, board or coin counter could disconnect you ("#Party.Visible not found").
- /board, /mail, /keys, /places, /players, /tempest doctor, the setup wizard, the help pages and the move pages now use the painted menu skin too, so they match the rest of the menus with any skin.
- Settings tables can refuse a wrong value in a cell (for plugin makers: `Setting.checked`).
- The server setup page is in every language the plugins speak, Italian included.

## 2026-12-08

### Core 1.13.0

- Put your board anywhere: /board now has six places (left or right, top, middle or bottom), three sizes, and arrows that nudge it a little at a time, with Reset. Admins set where boards start and can stop players moving them.
- Put your party frames anywhere too: /partyhud move opens the same page with arrows, six places (now also left and right at the bottom), full or compact, and Reset; without a party it shows a sample party to place. Admins set where frames start (Party frames tab) and can stop players moving them.

### Holograms 1.6.2

- plugins mark their own refusals firm, so a claims plugin's final say never undoes them (Core API 51)

### Coins 2.9.1

- plugins mark their own refusals firm, so a claims plugin's final say never undoes them (Core API 51)

### SlotMachine 1.4.1

- plugins mark their own refusals firm, so a claims plugin's final say never undoes them (Core API 51)

### Shop 1.9.3

- plugins mark their own refusals firm, so a claims plugin's final say never undoes them (Core API 51)

### Crates 1.9.3

- plugins mark their own refusals firm, so a claims plugin's final say never undoes them (Core API 51)

### Projects 1.6.1

- plugins mark their own refusals firm, so a claims plugin's final say never undoes them (Core API 51)

### Claims 1.6.0

- Areas: give parts of your land their own rules. Name a farm, a shop or a base, and set who may build, break, open chests, use doors and more there, apart from the rest of your land.
- /claims rules is now a page: a grid of members, allies and visitors by action. Click a cell to allow or refuse it. The list on the left picks the whole land or one of its areas.
- Trust a player in one area only: they get a member's rights there and are a visitor everywhere else.
- PvP can be on in one area (an arena) and off on the rest of your land.
- On the claim map, select your chunks, type an area name and press Put in area. Your chunks show their area's first letter. Or stand in a chunk and type /claims area <name>.
- New commands: /claims area, /claims arearule, /claims areatrust, /claims areauntrust and /claims areadelete.
- Who may change what: the owner chooses whether assistants change the whole land's rules, the areas, and who is trusted in them (Who may change, on the rules page).
- Area keepers: the owner makes a member keeper of one area, for a shop one member runs or a farm a friend looks after. Keepers change that area's rules and trusted players, nothing else (/claims areakeeper).
- New /tempest tabs Claims areas and Claims area locks: switch areas, trust in areas and keepers on or off; the most areas (8), chunks in an area (any; 1 means rules chunk by chunk) and trusted players (10); whether assistants may ever change rules ("owner only"); and cells areas may never change. The rule locks still hold everywhere.
- Admins open any party's rules page with /claims admin rules <party> 0, or /claims admin rules here 0 on its land. Every change there is written to the admin log.
- Safer: players lose area trust when they join the party, and keepers lose their area when they leave or are kicked.
- Server land: admins claim land for the server itself (a town, spawn, a market) with /claims town, with no limit or price. It pays no upkeep, earns no renown and nobody joins it.
- Plots: parts of server land players buy or rent. Stand in one and type /claims plot to see its price and rent, then /claims plotbuy. The holder builds there and nowhere else, changes its rules (/claims plotrules) and lets friends build (/claims plottrust). Rent comes from the holder's wallet; unpaid for too long, the plot is free again.
- Admins set each plot's price, rent and days, put it up for sale, and free it. A holder keeps the terms they agreed to, and a new holder never gets the old one's trusted players or rules.
- New settings in Claims areas: server land and plots on or off, plots per player, the share of the price given back, days a holder may owe rent, what holders may change, and "Parties may change their rules" (off: the server's grid only).
- Claimed land is safe from explosions: a blast breaks nothing there, whoever lit it, and stops at the border. A setting lets explosions break claimed land again.
- No-spawn zones: no monsters spawn on a land or area where it is switched on (new server land starts that way).
- Safe zones: monsters cannot hurt players standing there. Both are rows on the rules page, or /claims zone; the server decides whether only server land or every party may have them.
- The server can make every party's land start with no monsters spawning, or safe from monsters; each party may still switch it off.
- Entering land can show a title across the screen: the party's name, the area, or a plot with its price or holder. Choose title, chat or off in /tempest.
- The world map marks land where PvP is on with a red cross, for party land, areas and plots.
- /claims admin info <player> 0: a player's party, land, how their limit adds up, earned and bought chunks, debt and plots. /claims admin cap <player> <chunks> gives the party a player owns room above the hard limit; -1 means no limit at all (it showed 9 of 9 before), and the party's page says "unlimited".
- Claims can have the final say over other protection mods: where Claims allows a player, another mod's refusal is undone (off at first; on server land and plots, or on all claimed land). Tempest's own guards always stand.
- Admins with bypass on (/claims admin bypass) claim past their party's limit.
- /claims flags hides or shows the claim flags on your own world map. Flags no longer show in worlds where nobody may claim (add your lobby to "Worlds where nobody may claim").

## 2026-12-07

### Holograms 1.6.1

- F on a crate, block or NPC in front of a clickable hologram no longer clicks the hologram

### Crates 1.9.2

- the spin no longer stops while the pointer is on Skip

## 2026-12-05

### Core 1.12.1

- the X in the corner closes the window (/names, claim map, renown, /keys, player stalls; on a trade it cancels, as Esc)

### Shop 1.9.2

- the X in the corner closes the window (/names, claim map, renown, /keys, player stalls; on a trade it cancels, as Esc)

### Trade 1.3.1

- the X in the corner closes the window (/names, claim map, renown, /keys, player stalls; on a trade it cancels, as Esc)

### Claims 1.5.1

- the X in the corner closes the window (/names, claim map, renown, /keys, player stalls; on a trade it cancels, as Esc)

### ColoredNames 1.0.1

- the X in the corner closes the window (/names, claim map, renown, /keys, player stalls; on a trade it cancels, as Esc)

## 2026-12-05

### Core 1.12.0

- New keys for Hytale Update 8, in the game's Settings, Controls. They come without a key, so they never clash with the game's own: each player binds the ones they want.
- Tempest menu key: opens the server guide with every Tempest menu. Admins choose what it opens, or turn it off, in /tempest, General.
- Party ping key: look at a block and press it, and your party sees a beam in the party's colour with your name on it, and how far away it is. Only your party sees it. /tempest, Core, Party frames.
- Server keys (Hytale Update 8): add up to 30 keys to Controls in /tempest, General, each with a name and a command ("Open shop": shop). Players see a new key at once and bind it to a key of their own; each runs its command for the player, with their own permissions.
- Own keys: each player gets up to 10 "My key" slots (you choose how many) and picks what each runs in /keybinds, from the commands they may use anyway. You can forbid commands on them.
- Starter keys: a new server starts with keys for the plugins it has (open shop, wallet, daily reward, quests, battle pass, jobs, land claims, name colour), each shown in the player's own language. Rename, add or remove any in /tempest, General.
- Players find the keys: a line when they first join on Hytale Update 8 says where they are (switch it off in /tempest, General), and /guide has a Keys page with this server's keys and a button to set up their own.
- Player view: /playerview lets an admin see and use the server exactly as a normal player does (player shops, pages, commands, prices), then /playerview again gives everything back. It also ends when they leave or after a time you set in /tempest, General. An admin in player view sees "Player view" at the top of their board.
- Settings tables can have a colour column: a colour picker in each row (Core API 50). ColoredNames' colour table uses it.
- /tempest Texts now has every plugin: Events, Contracts, Projects, Town, Jobs, Trade, Claims and Coloured names were missing, and the server language chosen in /tempest did not reach Projects, Town, Jobs, Trade, Claims and Coloured names.

### Shop 1.9.1

- Admins using /shop or /sell while the command is off for players are told so (admins may still use it, to set the shop up), with /playerview to see what players get.

### Quests 1.9.1

- With Tempest ColoredNames, the example achievement "Dedicated" (10 hours played) also gives a Sunlit name for good.
- Admins opening /quests while quests are closed are told so (admins may still open them, to set them up).

### Crates 1.9.1

- Command prizes written "name | command", as the crate editor asks, now run only the command: the name was run with it, so the command failed.
- With Tempest ColoredNames, the example Lucky Crate has a rare prize: a violet name for 7 days.

### Pass 1.6.1

- With Tempest ColoredNames, the example season's premium track has a Rose name for 30 days at tier 25.
- The tier editor fits a server command reward: what a track gives is chosen beside its name, so the command, its name and description stay inside the panel.

### Events 1.6.1

- With Tempest ColoredNames, a new server's weekly events (Monster Hunt, Gold Rush) give their best three Legendary Gold names for a week.

### Projects 1.6.0

- Turn key (Hytale Update 8): admins placing a project bind "Turn the plot right" in Settings, Controls and turn the plot a quarter with the panel closed. Switch it off in /tempest, Projects, Placing.
- While placing, the building's name, size and whether it can start there float over the plot (Hytale Update 8).

### Trade 1.3.0

- Trade key (Hytale Update 8): players bind "Trade" in Settings, Controls, look at another player and press it to ask them to trade, with no name to type. Pressed again it accepts a request, or brings back a trade under way. Switch it off in /tempest, Trade.

### Claims 1.5.0

- Borders key (Hytale Update 8): players bind "Show land borders" in Settings, Controls. A tap shows the land borders around them and whose land they stand on; held, the borders show only while the key is down. Switch it off in /tempest, Claims.
- Party names float over their land when the borders show, each in its party's colour (Hytale Update 8).

### ColoredNames 1.0.0

- New plugin, Tempest ColoredNames: players' names in a colour, in chat and over their heads (Hytale Update 8). /names shows your name over your head and in chat as you try each colour card, and one button uses or buys it.
- Colours for everyone, for ranks, to buy for coins, or as rewards from Crates, Pass, Quests or Shop ("/names admin give {player} <colour> <days>"). The game's own 11 name colours to start with, and any others you add.
- Try it on: a colour for sale goes on your name, in chat and over your head, for 60 seconds, free, so you see it on yourself before buying (/names, or /names try <colour>). One try every 10 minutes and 5 a day, kept over restarts; the seconds, the wait, the daily tries, switching colours during a try and trying the own colour and styles are each set in /tempest, and tries can be switched off.
- Gift a colour: type a player's name under the colour in /names (or /names gift <player> <colour>), pay its price, and their name takes it at once with a message saying who sent it, and everyone online hears about it (can be switched off). One gift every 30 seconds per player (set in /tempest).
- For other plugins: `ColoredNamesAPI` draws players' coloured names, lets players try, buy or gift colours by the server's rules, gives colours as rewards, and tells listeners; buying, gifts and tries count for quests and the pass through Core's player actions.
- Champions in colour: an event's prize commands for its best three can give the winner Legendary Gold for a week ("names admin give {player} legendarygold 7").
- Their own colour with a colour picker: off, with a permission, bought, a reward, or for everyone. A minimum brightness keeps names readable, and colours kept for staff cannot be copied. Admins can stop one player's colour.
- Admins add, change and remove colours in /tempest, ColoredNames, each picked with a colour picker, with whether it is free, its price and how many days a bought one lasts.
- Pro: fades from one colour to another, and the rainbow.
- Works on Hytale 0.7.7 too: there the colours show in chat and everything else works; /names tells players that the colour over their heads comes with Hytale 0.8.

## 2026-12-03

### Core 1.11.1

- Menu skins look right: Frostbite and Dark crimson fit every Tempest menu, with no black strip under windows, no dark squares around buttons, and section titles inside their ribbons. Frostbite's main buttons are easier to read.
- Faster settings: tabs with item pickers (Claims perks and seasons, and others) open at once.

## 2026-12-03

### Core 1.11.0

- Menu skins: give every Tempest menu a Frostbite or Dark crimson look in /tempest, Core, Menus ("Menu skin"). It shows after a restart; gold stays the default.
- Ready for Hytale 0.8: old block markers on the world map are cleared there too.

### Holograms 1.6.0

- Ready for Hytale 0.8: floating items, text and click boxes work there too.

### Projects 1.5.0

- Smoother building: the plan over a plot is prepared in the background, so a project no longer makes the server stutter, even with nobody near the plot.
- Ready for Hytale 0.8: plot outlines while placing a project work there too.

### Claims 1.4.0

- Ready for Hytale 0.8: land outlines work there too.

## 2026-12-01

### Core 1.10.0

- pictures for empty lists, painted progress bars and top tabs
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)
- painted skin on /tempest and the Texts page (tabs, title plaque, heading ribbons, gem lines, rows, tick boxes)
- painted buttons on /tempest and the Texts page, more space between tabs and buttons
- painted icons on every /tempest tab, icon buttons and hover tooltips in /tempest and the Texts page
- icons inside /tempest's tab buttons, painted pictures for tabs and buttons when Core has them ("Painted icons" switch)
- the Hub mine settings tab comes after Server info, so Core's tabs keep their order
- /tempest hub mine, a cave with ore that grows back for showing mining

### Holograms 1.5.0

- pictures for empty lists, painted progress bars and top tabs
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)
- the editor warns when a coloured hologram uses a value that differs per player

### Coins 2.9.0

- A new painted look for every menu: buttons, tick boxes, fields, dropdowns and the window frame
- Gold, silver and bronze medals for the first three on the leaderboards ("Medals for the first three" switch)
- A painted treasure chest for day 7 of the daily rewards
- A painted picture on a leaderboard nobody is on yet ("Pictures in empty lists" switch)
- Wider buttons in /eco's transaction log, so "More" and the sort buttons show their whole name

### SlotMachine 1.4.0

- pictures for empty lists, painted progress bars and top tabs
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)

### Shop 1.9.0

- A new painted look for every menu: buttons, tick boxes, fields, dropdowns and the window frame
- Painted pictures for All, Deals, I can sell and the shop's own categories ("Painted icons" switch)
- An empty stall, favourites or trade list shows a painted picture
- The + and - buttons and "Way" on stall lists show their whole label

### Quests 1.9.0

- painted page banners on Pass, Quests, Events, Town and Crates
- pictures for empty lists, painted progress bars and top tabs
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)
- painted icons sit on the cards, their dark square background cut away
- each plugin reads its own painted icon list (one shared name found the wrong plugin's list)
- painted rank badges and the featured quest's scroll

### Crates 1.9.0

- painted page banners on Pass, Quests, Events, Town and Crates
- pictures for empty lists, painted progress bars and top tabs
- painted chests in the crate list and a gem by each prize's rarity ("Painted icons" switch)
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)

### Coinflip 1.1.0

- pictures for empty lists, painted progress bars and top tabs
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)

### Pass 1.6.0

- A new painted look for /pass: a painted banner, buttons, tick boxes, fields, dropdowns and the window frame
- Painted pictures for coin, XP, renown and command rewards, sitting on the cards without a dark square
- The page arrows show their whole label

### Events 1.6.0

- painted page banners on Pass, Quests, Events, Town and Crates
- pictures for empty lists, painted progress bars and top tabs
- painted pictures for Shop categories, Events medals, the Coins day 7 chest, Claims renown and Contracts ranks
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)
- painted icons sit on the cards, their dark square background cut away
- each plugin reads its own painted icon list (one shared name found the wrong plugin's list)
- painted icons for the example events, the goal and the server fund

### Contracts 1.6.0

- pictures for empty lists, painted progress bars and top tabs
- painted pictures for Shop categories, Events medals, the Coins day 7 chest, Claims renown and Contracts ranks
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)

### Projects 1.4.0

- pictures for empty lists, painted progress bars and top tabs
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)
- the painted page banner (with the new painted source sheets for Jobs, Quests, Events, Town and Pass)

### Town 1.5.0

- painted page banners on Pass, Quests, Events, Town and Crates
- pictures for empty lists, painted progress bars and top tabs
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)
- painted icons sit on the cards, their dark square background cut away
- each plugin reads its own painted icon list (one shared name found the wrong plugin's list)
- painted buildings for the example unlocks

### Jobs 1.4.0

- New: Tempest Jobs Pro, in the Tempest Pro bundle. Prestige: at a job's top level, start it again at level 1 for a lasting pay bonus (+10% each time at first, up to 10 times), with an announcement and your own commands
- Pro: job perks by level from a table in /tempest: a chance of double pay, more XP, and a chance of a bonus item
- Pro: boosters for one job (`/booster <player> jobs_pay_miner 50 30`) and rush hours: one job pays more for a while every few hours, told in chat and on Discord (`/jobs rush` starts one now)
- Pro: daily work orders, small tasks from each job's pay table with money and XP (`/jobs orders`, and the PERKS tab)
- Pro: weekly top workers: prizes and a command for the best of each job when the week ends
- Pro: skill trees. Each job earns a skill point every 2 levels (and 3 at each prestige); players spend them on the new SKILLS tab: a chance of a second drop (ores, logs, crops, worked out the game's way), more pay or XP, a chance of double pay, finds (gems, seeds, leather), more pay deep down, longer streaks, better work orders. Skills that need another first, and paths to choose (one closes the other). Reset for a price. 34 skills over 7 jobs, as a real tree: icons on their places, lines that light up as skills are learned, big nodes, and the name on hover. Admins change every skill in game (Edit skills): name, icon, effect, %, ranks, points, level, what it needs, its path, on or off, big or not, new skills, and where it stands: click a skill, then an empty place (`/jobs skills <job>`, `/jobs learn <job> <skill>`)
- Pro: jobs in demand: a job few online players hold pays more by itself (up to +25%)
- Pro: working together: players of the same job working near each other earn +10% each (up to +30%)
- Pro: the full payroll report (`/jobs report`): the last 7 days, pay per hour of work for each job, top earners, a note when one job pays far more than another, and alerts to admins (and Discord) for strange earnings
- Every Pro part has its own switch and numbers in /tempest (Jobs skills, Jobs Pro, Jobs skill effects): each kind of skill effect, undo, take back, the first free reset, sounds, the new-point message, rare finds, the report's numbers
- Free: job titles ("Master Miner") by level, on the jobs page, in chat (works with other chat mods) and `{jobs_title}`; the chat title's look, colour (one for each title too), job name and which job are settings
- Free: the level road: the jobs page shows the next levels and what each gives (a skill point, a skill, a title, a reward, prestige), and the XP line names the next one
- Free: a title across the screen at each level up, with what the level gave (bigger every 25 levels)
- Free: the job journal: the first time each ore, log, crop or creature of a job is worked it goes in the journal for a little money; the whole list pays more and is told to everyone
- Free: new players see how jobs work and which jobs are a good start
- Pro: your own skill icons: pictures from your server's asset pack, listed in /tempest, to pick in the skill editor
- Pro: Vein miner and Tree feller: an ore can take its whole vein, a log its whole tree. They break as the player, so land claims stop them; placed blocks and nearby log houses stay
- Pro: rare finds: a small chance of a rare item with each piece of work (1 in 4,000 for a diamond), told to everyone; a table of finds for each job
- Pro: skill points show on the SKILLS tab and the job's card; "Pick one" over a path's skills; undo the last skill for 10 seconds; take one rank back for a price; the first reset of each job is free; sounds when learning
- Free: the rested bonus: time away builds up double job XP for the next work
- Free: lifetime milestones with rewards (1,000 blocks mined, 10,000 crops...)
- Free: one-click server styles: Casual, Balanced, Hardcore set the main numbers at once
- Free: `/jobs report` for admins: what each job paid today
- Free: levels told to everyone ("Steve reached Miner level 25!"), a setting
- Free: the jobs page names what else the server has to spend pay on and do (/shop, /crates, /quests), only plugins that are installed (a setting)
- Free: jobs are saved every 10 seconds instead of 30 (a setting)

### Trade 1.2.0

- pictures for empty lists, painted progress bars and top tabs
- painted skin on every plugin's menus (buttons, tick boxes, fields, dropdowns, window frame)

### Claims 1.3.0

- A new painted look for every menu: buttons, tick boxes, fields, dropdowns and the window frame
- Painted pictures in /renown for where renown came from, a painted gold renown bar, and a map for a player without a party
- The W, N, S, E buttons on the land map show their letters

## 2026-11-27

### Projects 1.3.0

- New: build a finished project again from nothing on the same plot: BUILD AGAIN in its MANAGE tab, or `/projects rebuild <id>`. The prefab is checked first, so a building never comes down that could not go up again
- New: AT A NEW TOWN SEASON in a project's MANAGE tab (or `/projects season <id> <rule>`): what Tempest Town Pro does with it when a season starts: build again, again only if finished, stay, or be taken down with its old ground back
- New: the items in the chests of a building that comes down are kept: in a lost and found for admins (`/projects lostfound`, `/projects lostfound take`), dropped beside the plot, or lost, as set in /tempest
- Players and creatures standing in a plot are moved beside it before it is cleared, so nobody falls into the hole
- Faraway plots are loaded to be cleared at once, and only a few plots are cleared at the same time (both settings)
- Pro: finish rewards only for donors who gave at least a set share of the goal (1% at first), so one coin from many accounts earns nothing
- Donations given back (a cancel) are reported, so Tempest Town takes back the season and mayor points they gave
- New: a town that grows one building at a time. OPENS AFTER in a project's MANAGE tab, or `/projects after <id> <other>`, keeps a project waiting, with its plan shown, until the other one is finished
- What stood on a plot before a building is now kept while the project is on the list, so cancelling a rebuilt project still puts the old ground back

### Town 1.4.0

- New: Tempest Town Pro with town seasons. Every few weeks the town starts again from the ground up: every building comes down and opens from nothing on its plot, and what it unlocked locks until it stands again
- Plots, plans, materials, goals and rewards stay as you made them, and buildings you add join the next season. Unlocks you set to ON or OFF never change
- Players are warned 7 days, 1 day and 1 hour before a new season
- Season prizes in money for the season's top three builders, and `/town season` shows the season, its top builders and the last seasons. Admins can start the next season now with `/town season start`
- Each building chooses what a new season does with it (in its MANAGE tab in /projects): build again, again only if finished, stay as it is, be taken down (a building for one season), or let the town's settings decide
- Everything else is a setting: the season's length and the hour it starts at, the warning times, whether projects under way start again, unlocks that always stay, a new mayor with each season, chat and Discord announcements, points per item, the least points for a prize, money and a console command for the top three, commands to run at each new season, and how many past seasons are kept
- Projects under way carry on and keep their donations at a new season unless you choose otherwise, so nobody can donate just before a season, collect what donating earns, and get it all back. Refunded donations lose their season and mayor points, and the prizes are worked out after the buildings
- A season that ends while Tempest Projects reloads waits for it
- `/town season preview` shows what a new season would do now, building by building, before anything happens; and a backup of every plugin's data is made before each new season (Back up first, on by default)
- Off until switched on: /tempest, Town tab, Seasons. The free edition of Town stays as it is
- Fixed: a Town chat line could fail while Town was starting

## 2026-11-26

### Core 1.9.1

- Settings tabs with many item pickers (Claims perks) open at once instead of freezing the game for a moment: a long list is sent only when its row shows.

## 2026-11-26

### Core 1.9.0

- Settings can show a table of items: pick an item from a searchable list and set its own numbers and tick boxes in its row (used for Shop's rules per item).
- A player is saved the moment a shop, stall, trade, ATM, crate, slot token or contract moves their items, instead of within the game's next 10 seconds, so a server crash in between can no longer copy items. On by default (/tempest, General, "Save players right after a trade").
- Settings tabs can show a small table: rows added with "+ Add" and taken out with an X, each with the same few numbers, tick boxes and words (used for Shop's stall levels).
- Rewards for hours played are now a table of milestones: each row has its hours, its own coins and, if you like, a console command (a rank, a kit, a crate key). Your old hours and coins per hour are turned into rows.
- Leveling extras: the commands at levels are one table (level and command per row, + Add reward) instead of 40 numbered pairs of fields.
- The board's own lines, and the Server info page's lines and buttons, are tables too: a line has a label and its text, or a Heading tick box and its words (empty words make a gap).
- New settings in Rewards for playing: minutes still before a player counts as AFK, hours an inviter must have played before their code works, and days between two welcome backs.

### Holograms 1.4.3

- Floating items that stand (shop shelves) show blocks as the block itself: still, and with their own textures, instead of a black shape. Plugins read it as API 6.

### Coins 2.8.1

- players are saved at once after putting coins in or taking them out

### SlotMachine 1.3.0

- A switch for all slot machines: off, they stay in place but do not spin, and the jackpot is kept.

### Shop 1.8.0

- **Better market search** (/stall): as you type, cards show the items your words find, with how many stalls sell each and the cheapest price; click one to see only that item, with who sells it from what, its usual price and the best buy order. Filters for the kind of item, the most to pay each, the stars, how far away, and your favourite stalls only, with Clear filters.
- **My market** (a button on /stall, or `/stall sales`): your favourite stalls with Open and Way, your want list, and every trade you made at stalls. Admins also see anyone's trades and who paid whom the most.
- **Favourite stalls**: Add to favourites on any stall, and you hear when it puts something new on sale.
- **Want list**: pick an item and the most you would pay; you hear the moment any stall sells it at that price or less, and My market shows the cheapest stall now. Both limits are in /tempest (0 switches them off).
- **Helpers**: a stall owner lets up to 3 players stock their stall (Sales & helpers, then a name). Helpers put items on it and take back only their own; what sells pays the owner. They never rename it, raise its level, post buy orders or review it.
- **Your stall page**: Sales & helpers on your stall shows what it earned today, in 7 and in 30 days, the best sellers, the newest sales with who bought, and what is running low.
- **Price guard** for player stalls: a listing or buy order far over an item's usual price (the server shop's price, or what it typically sold for at stalls) is refused, so no one can hand coins to a second account or to someone who paid them outside the game. On by default at 10 times; both in /tempest.
- **Rules per item**: pick any item from a list in /tempest and give it its own lowest and highest price at stalls, or keep it off stalls altogether (quest items, crate keys).
- **Sales history**: `/stall sales` shows your own last sales and purchases; admins see anyone's with `/stall sales <player>`, and `/stall sales pairs` lists who paid whom the most. Kept 30 days by default.
- Player stalls have their own map icon, a market tent with its seller, so they no longer look like the server's shops.
- Stall names may not pass for the server's or staff's shop: "Admin Shop", "Adm1n" or "S e r v e r" are refused. The words and the switch are in /tempest; admins may use any name.
- Owners put items on their stall and take them back only standing at it, so a far-off stall is not a chest reachable from the whole map. A switch in /tempest allows it from anywhere.
- **Player shops (Pro):** players put up their own stalls, sell their own items (enchanted ones too) and post buy orders; stalls sell while the owner is offline, and `/stall` is the market with search.
- Where stalls may go is up to you: market districts you mark (`/stall district add`), the party's own land in Tempest Claims, or anywhere they may build. Never on land where the owner may not build.
- Stalls can be unbreakable (only admins), one per player by default (more with `tempest.shop.stalls.<n>`), with a sales tax, daily rent and an away limit; everything on a stall that goes is sent to its owner's `/mail`.
- Stalls are safe: players who may not break one cannot even damage it, and one blown up, burnt or removed by another mod is put back within seconds with everything on it.
- Items on stall shelves that are blocks (furniture, chests, other mods' blocks) stand still with their own textures instead of a black shape, at server stalls too (with this release of Tempest Holograms; older ones float them).
- Stall reviews: buyers give a stall 1 to 5 stars and a few words; the rating shows on the stall and in the market. Who may review, the least they must have spent there, words or stars only, and how often a review can change are settings.
- Trading from afar (a setting): players buy and sell from the `/stall` market list without walking there, with an optional fee; owners still place a real stall.
- Player stalls on the world map with their rating; right-click one to open its shop or show the way there.
- Cooldowns: a wait before a new stall after taking one down, and between renames.
- New settings: how near the stall players must be to trade, and how long the Way marker stays and when it counts as arrived.
- Stall levels: owners upgrade their stall once it has sold enough, for more items, more buy orders, less tax, a bigger map icon and a Featured place. In /tempest the levels are one small table: **+ Add level** adds a row (up to 10), each row's numbers and tick boxes change in place, and the X takes a level out.
- A real search for the market: words in any order, item names in the player's language, enchantments, stall names and owners; the start of a word, plurals and small typos are enough. Sort by best match, price, rating, distance or stock, and a Way button marks the stall on your map and compass.
- Scam-proof stalls: a price raised while you were looking buys nothing, worn items cannot be sold as new, two accounts cannot fake the price hint, and no stall can copy another's name.
- Each item shows its typical price at player stalls over the last 7 days; player stalls and districts show on the map, and owners read what sold while they were away.

### Quests 1.8.0

- A switch for the whole plugin: with Quests off nothing counts and players cannot open /quests; their progress is kept.

### Crates 1.8.0

- New setting: the key party countdown.

### Events 1.5.0

- Supply drops can be switched off on their own.
- New settings for supply drops: how many at once, how near and far from players they land, and how long they stay.

### Contracts 1.5.0

- The contractor ranks in /tempest are one small table: each rank's name, items delivered and bonus in a row.

### Projects 1.2.2

- players are saved at once after giving items and collecting

### Trade 1.1.2

- players are saved at once when items go into a trade and when they arrive

### Claims 1.2.0

- New setting: minutes to accept a party invite.

## 2026-11-23

### Coins 2.8.0

- Switch to Tempest from any economy in one command: `/eco import` now copies balances from YAS Currency, EliteEssentials and EconomyAPI too, which don't list their players (every player who ever joined your server is looked up). Tested on real servers with Ecotale, YAS Currency, PJ Money, EssentialsPlus, EliteEssentials and EconomyAPI.
- `/tempest doctor` warns when another plugin has taken Tempest Economy's commands (`/pay`, `/balance`, `/eco`...) or keeps a second money next to it (EssentialsPlus, EliteEssentials, EconomyAPI, Ecotale, Coins & Markets and others), and says the exact setting that fixes it.
- Switch from Coins & Markets: `/eco import CoinsAndMarkets` exchanges its physical coins (inventory and pouch) for Tempest coins, everyone online at once and everyone else when they next join, until `/eco import stop`. 1 copper is 1 coin, or choose with `--rate 100` (100 copper a coin).
- `/eco import` says plainly when an economy has no balance for anyone who joined your server, instead of offering to copy nothing.

## 2026-11-22

### Holograms 1.4.2

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Coins 2.7.2

- Fixed: with an older Tempest Core (1.7.1 or before) the plugin failed to load ("Failed to load plugins: AtomicTempest:Coins"). It now loads with any Core; update Tempest Core to 1.8.1 for the newest features.
- When Tempest Core is older than this plugin was made for, admins are told in game (one line for every Tempest plugin), and the plugin still runs. The oldest Core it loads with is 1.6.1.

### Lottery 1.1.5

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### SlotMachine 1.2.8

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Shop 1.7.2

- Fixed: with an older Tempest Core (1.7.1 or before) the plugin failed to load ("Failed to load plugins: AtomicTempest:Shop"). It now loads with any Core; update Tempest Core to 1.8.1 for the newest features.
- When Tempest Core is older than this plugin was made for, admins are told in game (one line for every Tempest plugin), and the plugin still runs. The oldest Core it loads with is 1.6.1.

### Quests 1.7.1

- Fixed: with an older Tempest Core (1.7.1 or before) the plugin failed to load ("Failed to load plugins: AtomicTempest:Quests"). It now loads with any Core; update Tempest Core to 1.8.1 for the newest features.
- When Tempest Core is older than this plugin was made for, admins are told in game (one line for every Tempest plugin), and the plugin still runs. The oldest Core it loads with is 1.6.1.

### Crates 1.7.2

- Fixed: with an older Tempest Core (1.7.1 or before) the plugin failed to load ("Failed to load plugins: AtomicTempest:Crates"). It now loads with any Core; update Tempest Core to 1.8.1 for the newest features.
- When Tempest Core is older than this plugin was made for, admins are told in game (one line for every Tempest plugin), and the plugin still runs. The oldest Core it loads with is 1.6.1.

### Coinflip 1.0.7

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Pass 1.5.1

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Events 1.4.2

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Contracts 1.4.1

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Projects 1.2.1

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Town 1.3.1

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Jobs 1.3.1

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Trade 1.1.1

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

### Claims 1.1.2

- every plugin tells admins when Tempest Core is older than it was made for, and names the oldest Core it loads with

## 2026-11-22

### Core 1.8.1

- Fixed: ATMs, slot machines and shop stalls showed two icons on the world map (Tempest's and the game's own). Now one each, with the colour pictures; maps already affected tidy themselves.
- Text settings take long values where needed: the Discord webhook link, several database addresses, long database passwords and backup folders.
- For developers: Core API 44 adds Setting.maxLength, a text setting that takes more than 64 characters.

### Coins 2.7.1

- Fixed: a Discord webhook link could not be saved in /tempest (the field took only 64 characters). Needs Tempest Core 1.8.1.
- Fixed: each ATM showed two icons on the world map. Now one, with the ATM picture (with Tempest Core 1.8.1).

### SlotMachine 1.2.7

- Fixed: each slot machine showed two icons on the world map. Now one, with the slot machine picture (with Tempest Core 1.8.1).

### Shop 1.7.1

- Fixed: each shop stall showed two icons on the world map. Now one, with the stall picture (with Tempest Core 1.8.1).

### Crates 1.7.1

- Fixed: since Crates 1.6.0 every player was disconnected on join ("Could not find document ... for Custom UI Append command"). Update to 1.7.1 right away if you run 1.6.0 or 1.7.0.

## 2026-11-22

### Core 1.8.0

- Several servers can now share one economy and players' progress through a MySQL or MariaDB database (needs any Tempest Pro plugin). Files stay the default and need nothing.
- /tempest → Saving: keep data in files or in a database, and choose what the servers share, each its own switch: players' money, battle pass, quests, jobs, leaderboards for the whole network, one money log. One server can use a database too.
- Players' progress follows them from server to server, held by one server at a time, so a reward is never claimed twice by switching servers.
- Leaderboards for the whole network: the pass, quest and job boards rank the players of every server.
- Switch between files and a database, or turn one part off and on, whenever you like: what players did meanwhile is kept, and nothing can be claimed twice.
- If the database goes down, play goes on: earning, pass XP, quests and jobs continue, spending and rewards wait (players are told why), and nothing is lost, even if the server restarts before the database is back.
- Admins are told in game and on Discord when the database has been down for 15 seconds, and when it is back. /tempest storage shows how fast it answers and the last outages.
- Standby database: type several addresses, and the next one takes over when the first does not answer.
- Backups for every server: a zip of every Tempest plugin's data every 12 hours, with the shared tables when you use a database, never with the database password. /tempest backup makes one now; the folder, how often and how many are kept are settings.
- Player rollback (with a database): a snapshot of each player's money, pass, quests and jobs when they leave. /tempest snapshots lists them, /tempest rollback puts a player back on every server (only while they are offline; it can be undone).
- Fully configurable in /tempest → Saving, counting at once: when admins are told of an outage and whether in game (Discord: Coins' Discord tab), the longest wait between tries, backups (how often, how many, where, with the database and the money log or not) and snapshots (how many, on leaving or not, minutes between, days kept).
- Safe database connections: a hostile database can never read the server's files, only safe connection options are accepted, encryption with an optional certificate check, the password can come from an environment variable, and /tempest storage runs a safety check that says what to fix (root user, too many rights, no encryption, old database or driver).
- Player health dashboard (/tempest players), and rewards for playing that bring players back.
- Setup wizard: /tempest setup fits every plugin to the kind of server in one go, with a tick box for every change, and can undo itself.
- Fixed: an ATM, slot machine or shop stall could show two or three times on the world map (once for each part of its model that was used); maps already affected tidy themselves.
- Saving in files is safer on busy servers: two saves of one file at once can no longer mix, a read never lands in the middle of a save, files Windows holds for a moment (antivirus, backup tools) are tried again, and on Linux a finished save survives a power cut. A backup never fills the disk; admins are told instead.
- Faster with a database far away (a cloud host in another region): routine saves of all players go in one transaction per round, so servers keep up with hundreds of players; XP and money never wait for the database. Tested with 300 players and with an 80 ms database. A second server process started on the same folder is found and named to admins.
- Ready for Hytale 0.8: the same jars run on 0.7.7 and 0.8.
- For developers: Core API 40 to 43 adds Storage (files or a database), SharedData (players' data shared between servers), SharedScores and network leaderboards, StorageHealth, Backups and PlayerSnapshots. Nothing old changed.

### Holograms 1.4.1

- Ready for Hytale 0.8: the same jar runs on 0.7.7 and 0.8.

### Coins 2.7.0

- Several servers share one economy through MySQL or MariaDB (Tempest Core's Saving, with any Tempest Pro plugin): each wallet is held by the server the player is on, so money is never spent twice.
- Payments to players on another server, or offline, arrive exactly once, also after the database was away.
- /pay reaches players on any server of the network by name, and they are told there. Paying players who are offline is a setting of its own (off by default).
- Tamper seals (/eco network seal on): money changed in the database outside the game is found, frozen for spending and can be accepted or taken back (/eco network tampered, accept, restore).
- One money log for the whole network: /eco network log <player> follows a player's money across servers.
- If the database goes down, players keep earning; spending waits and players are told their coins are safe. A restart during the outage keeps every coin. Outages are posted to your Discord alerts.
- Wallets switched to files and back keep money paid while offline and everything earned meanwhile; any conflict is listed for the admin.
- Player rollback (/tempest rollback) includes the wallet.
- Put a dupe right from /eco's transaction log: undo a line, block a source, export as CSV (with any Tempest Pro plugin).
- Setup wizard support, and ready for Hytale 0.8.

### SlotMachine 1.2.6

- Ready for Hytale 0.8: the same jar runs on 0.7.7 and 0.8.

### Shop 1.7.0

- Fixed: a shop stall could show two or three times on the world map. A stall is now one place on the map and breaks from any part of it; stalls already saved at a part move to their block by themselves.
- Setup wizard support (/tempest setup): the shop is fitted to the kind of server in one go, with a tick box for every change, and it can be undone.
- Ready for Hytale 0.8: the same jar runs on 0.7.7 and 0.8.

### Quests 1.7.0

- Quest progress and achievements follow players between servers sharing a database (Tempest Core's Saving, with any Tempest Pro plugin): a quest is never paid twice.
- The quest leaderboard can rank the whole network.
- If the database goes down, progress keeps counting; rewards are paid once it is back. Nothing is lost, even across a restart.
- "Your quests are on their way" for the moment progress comes from another server.
- Included in player snapshots and /tempest rollback.
- Setup wizard support, and ready for Hytale 0.8.

### Crates 1.7.0

- Setup wizard support (/tempest setup): crates and keys are fitted to the kind of server in one go, with a tick box for every change, and it can be undone.
- Guards so the wizard never spoils a server: what an admin changed or placed is never touched.

### Pass 1.5.0

- The battle pass follows players between servers sharing a database (Tempest Core's Saving, with any Tempest Pro plugin): XP, claimed tiers and premium. A tier claimed on one server is claimed on every server.
- The pass leaderboard can rank the whole network; a new season empties it everywhere.
- If the database goes down, XP keeps counting; tiers can be claimed once it is back. Nothing is lost, even across a restart.
- "Your battle pass is on its way" for the moment a pass comes from another server.
- Included in player snapshots and /tempest rollback.
- Setup wizard support, and ready for Hytale 0.8.

### Events 1.4.1

- Ready for Hytale 0.8: the same jar runs on 0.7.7 and 0.8.

### Jobs 1.3.0

- Jobs, levels, XP and pay follow players between servers sharing a database (Tempest Core's Saving, with any Tempest Pro plugin): work is never paid twice.
- The job leaderboards can rank the whole network. Limits on how many players may hold a job count each server's own players.
- If the database goes down, work is still paid and saved once it is back. Nothing is lost, even across a restart.
- "Your jobs are on their way" for the moment jobs come from another server.
- Included in player snapshots and /tempest rollback.
- Setup wizard support, and ready for Hytale 0.8.

### Claims 1.1.1

- Ready for Hytale 0.8: the same jar runs on 0.7.7 and 0.8.

## 2026-11-19

### Core 1.7.1

- Fixed: a short freeze 10 seconds after an admin joined, while the money check ran.

### Holograms 1.4.0

- Pictures in holograms: pick a PNG, JPG or GIF in /holo menu, or paste an https link and press Get; it hangs above the lines, any width, with a border, a dark panel or round corners, and a preview in the menu before you save.
- Animated GIFs play in the world in the Pro edition (the free edition shows the first frame). They play smoothly on each player's game, with nothing sent while they play.
- A clearer editor in tabs: Content (the lines, a top list, what Use does), Look (colours, size, hours, how far it is seen), Placement (aim, hide the menu, small steps) and Picture, with the name, kind and where it is always on top. Pick the hologram's Kind (Text, Top list or Picture) and only that kind's settings show.
- Live editing: every change shows on the hologram in the world as you make it; Save keeps it, Cancel (or closing the menu) puts it back. New holograms appear a few blocks in front of you, facing you.
- Aim to place: the menu closes and the hologram follows the block you look at; left-click (or crouch) sets it down, right-click puts it back, and the menu opens again. Hide menu lets you walk round the hologram before saving; crouch twice (or /holo menu) to bring the menu back. A line on the board says what is going on.
- Place it exactly: Raise and Lower move it a quarter block, Face me turns it towards you, Turn turns it 45°, and "In front of me" brings it to you.
- Lines under a picture now hang below it instead of overlapping it.
- Fixed: a hologram that floats or spins and turns to face players could stop moving while someone walked by it. A spinning hologram no longer turns to face players (the spin shows every side), and a moving picture keeps playing whatever the game thinks it is doing. A hologram set to face one way is never turned towards players.
- Facing: a hologram turns to each player as they walk round it, turns and also leans up or down towards their eyes, or faces one fixed way (Look tab, and the Picture tab for pictures).
- Opacity for pictures: solid, 85%, 70%, 50% or 30%.
- Seen only by a permission: a hologram can show only to players with a permission (Look tab, "Seen only by"), such as a VIP sign. Other players' games never get it at all. Admins with holograms.admin always see every hologram, so they can still edit it. Who has the permission is read when a player joins.
- Picture slideshows: add more pictures after the first on the Picture tab (+ Add a picture) and choose how many seconds each shows; they take turns on each player's game with nothing sent while they play (Pro, like GIFs).
- Fixed: opening a hologram in the editor no longer makes it disappear. It only changes once you change something (and goes back to how it was saved if you change it back). A hologram drawn again after an edit could also stay invisible, because its new picture reused the name of the one still showing; the names now take turns properly.
- Coloured text without typing codes: pick a Text colour and a Behind colour with the game's colour picker, how strong what is behind is (light to solid), and whether lines sit centred, left or right (Look tab). Picking one turns Colours on; Reset puts them back. Colour codes in a line (&c, &#FF8800, <gradient>) still colour it letter by letter from where they stand, and &r goes back to the picked Text colour.
- Letter styles in coloured text: &l bold, &o italic, &n underline and &m strikethrough (or <bold>, <italic>, <underlined>, <strikethrough>), letter by letter. A colour code clears them, as in Minecraft: &c&lHot is red and bold.
- Lighter on players' games: a hologram changed in several ways at once (text, colour, effect, motion) is drawn and sent once, not once per change, and a player who joins gets every picture in one go. Each sending makes the game load its textures again (about a second), so this also cuts down stutter and repeated warnings from other mods.
- Lighter on the server and players' connections: a hologram that turns to face players now turns again only when a player's angle to it changes by a couple of degrees, not on every step they take; players far away hardly cost anything.
- Much less stutter for players: - Coloured holograms with pages draw all their pages once, and each player's game turns them by itself. Before, every page turn sent a new picture, and every player's game reloaded its textures (a short freeze) each time. - Pictures drawn at about the same time (a server start, several top lists refreshing) go out together: one texture reload instead of one per hologram. - A picture goes only to the players in its world, and a player never gets one their game already has. Someone in another world feels nothing when a hub top list changes; they get its picture when they go there. - New setting "Refresh coloured text (seconds)", default 60: how often coloured holograms with placeholders or top lists are drawn again at most (plain floating text still follows "Refresh placeholders").
- Lighter on the server: turning a hologram to face players is now done the way the game turns anything, in its own tick, with each player sent only their own turn. Before, every turn went to everyone nearby and was rewritten for each of them.
- Plain floating text with placeholders now resends only the lines with placeholders on each refresh, not all lines.
- Eight fonts for coloured text, chosen in the editor's style row: Rounded (as before), Fantasy, Medieval, Serif, Comic, Cursive, Pixel and Mono. Letters a font does not have (Cyrillic in some) come from the rounded font. All are free fonts (SIL Open Font License, the licences are in the jar).
- /holo stats: how many holograms of each kind there are, how many entities they have in the world now, how many pictures players got on their loading screen and how many were sent while playing (and how many MB), and how long drawing a picture takes.
- Pictures drawn when the server starts go in the game's own asset list: players who join get them on their loading screen like the game's own textures (no freeze after joining), and their game keeps them, so after the next restart an unchanged picture is not downloaded again.
- Floating and spinning keep their speed on long GIFs and pages (they float about every 3 seconds and turn about every 6, however long the animation is).
- Rename a picture on the Picture tab, or with /holo renamepicture <picture> <new name>; every hologram that shows it follows the new name.
- With the menu hidden, a click brings it back (crouching does not work while flying in creative); two crouches still work too.
- Fixed: long GIFs and coloured text with an effect could slip between frames, show only their first letter, or turn black in game. Pictures now stay within the size the game takes (frames in rows and columns, at most 1024 pixels a side), long GIFs use smaller frames to play smoothly, and text effects step through their frames the right way.
- Templates: "New from a template" starts a Welcome sign, Rules, Richest players, a Shop or Spawn sign, an Event or a Discord link, ready to change and save.
- A better list: search by name or text, and show only this world, holograms near you, text, top lists, pictures, clickable or hidden ones. Each row's More menu can Bring it here, Copy it here, or Hide it without deleting it.
- More for a click: send the player a message (colour codes, {player}), make them wait before they can click again, or let only players with a permission use it. A hologram can now do just one of these, with no command.
- Motion: a picture or coloured text can float gently up and down, spin, or both; it moves on each player's game with nothing sent while it moves (Motion on the Picture tab, and on the Look tab for coloured text).
- Effects for coloured text: Typing (the letters appear one after another), Shine (a bright band sweeps across) and Rainbow; they play on each player's game with nothing sent while they play (Effect on the Look tab).
- GIF speed (Pro): play an animated picture from 4x slower to 4x faster, set in the editor.
- The Picture tab shows the real picture, sharp, as the game draws it (coloured squares while it loads).
- The menu's preview plays GIFs: drag the timeline to any frame, step with < and >, or press Play; it says how many frames there are and how long a round takes.
- The editor says which other holograms show the same picture, /holo pictures marks pictures nothing uses, and /holo deletepicture <name> deletes one (never a picture a hologram still shows).
- New commands: /holo picture <name> <picture>, /holo pictures, /holo download <picture> <link>. Pictures live in universe/mods/holograms/pictures, so owners can also copy files there.
- Safe by design: links must be https and on the internet (never the server's own network), files are limited to 8 MB and 4096 pixels a side and are checked before anything is saved, and fetching from links can be switched off in /tempest → Holograms.
- The line editor's text boxes are wider and its buttons no longer get cut off in game.
- For developers: Picture, Holograms.picture, Holograms.previewColours (any frame), TextImage.setPictureSpeed, TextImage.setPictureMotion, TextImage.setTextEffect and MenuImages, a picture in a menu (API version 5).

### Coins 2.6.0

- Economy health on /eco (new Health tab): whether the server's money is steady, growing or shrinking, by how much this week, and which plugin makes the most money and which takes the most back.
- With any Tempest Pro plugin: advice on what to change (such as which rewards to lower first), the last two weeks day by day (money made, destroyed and on the server), and money alerts.
- Money alerts (with any Tempest Pro plugin): admins online, and your Discord channel, are told when a player's money jumps unusually, one big gain or much more in an hour than players normally make in a day: the usual sign of a dupe or an exploit. The limits set themselves from your server's own numbers, or set them in /tempest → Coins. Money moved between players and admins' gives never alert.

### Crates 1.6.0

- Four new ways to open a crate, picked per crate in /crates → Edit → Style: a prize wheel, a rarity climb, a prize grid, and pick-your-prize (Pro).
- Prize wheel: the crate's prizes sit round a wheel that spins under a pointer and slows to a stop on the prize won.
- Rarity climb: a meter climbs Common, Uncommon, Rare, Epic, Legendary, ringing at each new rarity, and stops at the prize's rarity before the prize shows. The rarer the prize, the longer the climb.
- Prize grid: every prize on a 4 x 4 grid, a light jumping between them until it lands on the prize won.
- Pick your prize (Pro): three different prizes are shown and the player takes the one they want; pity still counts, so a due Epic is always one of the three. Closing the menu takes the first one, so nothing is ever lost.
- Rare, Epic and Legendary prizes are revealed with a burst of light in the rarity's colour (more rays the rarer).
- Every opening stops exactly on what was won: no fake near-misses.
- The wheel's time is its own setting ("Prize wheel time (seconds)", default 6).
- Lighter on the server: crate blocks work out their circling prizes every 2 seconds instead of 20 times a second.

### Events 1.4.0

- Supply drops: during an event a crate lands near a random player, shows on the M map (and with Tempest Holograms a countdown sign over it), and the first player to reach it wins its coins, items and commands. Set how many drops an event has and what they give in /events → Edit; /events drop <event> drops one now.
- Drops never land in water, on leaves or trees, or on claimed land (Tempest Claims), and one nobody reaches in 10 minutes disappears again.

### Projects 1.2.0

- Building sites on the M map, with each building's name and how far it has come ("Town Hall: 45% built"). On or off, icon and colour in /tempest → Map: Building sites.
- Fixed: a short freeze (50-70 ms) about 20 seconds after each server start, while a building site read its building.

## 2026-11-13

### Core 1.7.0

- Party frames: each party member on screen with name, health, stamina and distance, under the party's name (/partyhud). A Party frames tab in /tempest sets place, style, members, offline members, stamina and distances.
- Enchanted and other mods' items are kept whole: enchantments (Simple Enchantments), reforges and sockets (Socket Reforge) and any mod's item data survive mail, rewards, prizes, shops and the market, and are named in plain words ("With Sharpness III", "Refinement Level 3, Socket Max 2").
- Prizes and rewards can be an exact item: lists have "The item in your hand, exactly as it is". Safe against dupes: an item that holds other items (a backpack must be empty), one a mod tracks by its own id, or one with too much data is never copied, and the menu says why ("Can't copy").
- New /tempest → Custom items tab sets how other mods' item fields are treated: fields that change with use (shown, never matched, so a sword that gained experience still sells back), extra bookkeeping to hide, fields that hold items or make an item one of a kind. The defaults suit the mods we know.
- New /tempest item: shows every field of the item in your hand, what players read, its key and whether it can be copied.
- A mod's own name for an item ("Iron Sword +3") shows in shops, the market, lists and mail.
- Scrolling lists keep their place: a click, a timer update or a new row no longer takes the player back to the top (mail, places, texts, doctor, /tempest and every Tempest page with a list).
- /tempest settings save the moment they change; there is no Save button any more. A value that isn't allowed is not saved and the status line says why. Undo puts the tab back as it was when you opened it, and the admin log gets one line per changed setting.
- Settings that differ from how they come are tagged "changed" (hover to see the default); Reset to defaults puts a tab back.
- Item lists are one searchable "add an item" dropdown, with each item below it (icon, name, count, X to remove).
- Console command lists: one line per command with an X, and an "+ Add a command" dropdown of ready-made rewards (crate keys, coins, a message).
- Dropdowns and pickers instead of typed lines in more menus: server info lines (Text, Heading or a gap), map place colours and worlds, the commands at levels (a list, up to 40, not five fixed slots).
- Map places read players the way Hytale 0.7.7 wants (the old way is marked for removal there).
- Settings tabs can hold up to 250 settings.
- For developers: Core API 25 to 36 adds PartyHud, party renown (renownLevel, seasonRenown, addRenown, partiesAtLevel), ItemData and kept exact items, CommandLists, ItemRows and ItemLists, Targets (pick blocks, ores or monsters with families), Setting.adder and Setting.permission, and Steady (lists that keep their place). Nothing old changed.

### Holograms 1.3.0

- Hologram lines get a "+ Value" dropdown that shows what each placeholder says right now, so you no longer have to remember them.
- "Use on it" has a searchable list of the server's commands (typing still works).
- Scrolling lists in the hologram list and the line editor keep their place when you click.

### Coins 2.5.0

- The bank, wallet and leaderboard pages keep their scroll place when you click or the page updates.
- Coins settings in /tempest save the moment they change, and settings you changed are tagged "changed" against their defaults.
- Reset to defaults now works for the Coins tabs.

### SlotMachine 1.2.5

- Slot Machine settings in /tempest are tagged "changed" against their defaults, save the moment they change, and Reset to defaults works for them.

### Shop 1.6.0

- Enchanted items in the shop: hold an enchanted item and add it, and the shop sells it with its enchantments ("With Knockback III", marked "Enchanted"). A plain item and any number of enchanted ones of it are each their own line, side by side.
- Enchanted lines buy back the same enchanted item at its sell price (worn ones by your condition rules), matched by what it carries in any order and however worn. A plain sword never sells to an enchanted line, nor an enchanted one to the plain line.
- Security fix: selling (Sell, sell everything and /sell) compares the item's full data, so an item made to look like an enchanted line can never sell at its price.
- Items from other mods: each mod with items in the shop gets its own entry on the side with its name and an icon ("Socket Reforge", "Simple Enchantments"), and new sort orders "By mod" and "By material". A mod's own item name shows on the card.
- Items that can't be copied safely (a full backpack, an item a mod tracks by its own id) show "Can't copy" and say why, instead of being added.
- Buyers always get fresh copies at full durability.
- Shop pages keep their scroll place when you click.

### Quests 1.6.0

- Quest rewards can be an exact item (enchanted, other mods' items): "Add item in hand" keeps it exactly as it is.
- New quest goal: reach a party level (with Tempest Claims party renown).
- Quest items are picked from one "add an item" dropdown (each with its count and an X), and a quest can run up to 5 commands, picked from ready-made rewards or typed.
- The quest editor and journal keep their scroll place when you click.

### Crates 1.5.0

- Crate prizes can be an exact item: "Add held item" keeps enchantments and other mods' data, with the dupe checks.
- The key for party key drops is picked from a dropdown (the crate keys first).
- Crate settings save the moment they change.
- The crate list and prize editor keep their scroll place when you click.

### Coinflip 1.0.6

- Coinflip pages keep their scroll place when they update or you click.

### Pass 1.4.0

- New tier reward: party renown (Tempest Claims). It waits until the player is in a party, past the new-member wait.
- Rewards can be an exact item: "Item in hand" keeps enchantments and other mods' data.
- A "Ready-made reward..." dropdown fills in a reward's command and its name (crate keys, coins, a message).
- Renown seasons in Tempest Claims can follow the pass season (a Claims setting, off by default).
- Pass pages keep their scroll place when you click.

### Events 1.3.0

- Pick which blocks, ores or monsters a goal counts from a searchable list, with families ("Any Ore Iron (5 kinds)"). Typing still works, and goals that never look at ids hide the filter.
- Event prizes can be an exact item: "The item in your hand, exactly as it is" (enchanted, other mods' items), and changing the count keeps it exact.
- Goal and 1st to 3rd place prize items are one "add an item" dropdown with the items under it.
- Console commands in the editor are one line per command with an X and ready-made rewards to add.
- The goal bar no longer draws on a page without a goal.
- Event pages keep their scroll place when you click.

### Contracts 1.4.0

- The market takes enchanted and other mods' items exactly as they are: list the item in your hand, and an enchanted sword is its own market item. The real item waits in the listing and goes to the buyer, or back to the seller, whole.
- The market and contract deliveries never take an enchanted item as a plain one.
- A mod's own item name shows in the market.
- Blocked items are one "add an item" dropdown; server orders' console commands are a list with ready-made rewards.
- Settings save the moment they change, and changed settings are tagged against their defaults.
- Market and contract lists keep their scroll place when you click.

### Projects 1.1.3

- Project lists keep their scroll place when you click.

### Town 1.3.0

- New unlock condition: a number of parties at a party renown level (Tempest Claims), for example "two parties at level 10".
- The commands run when an unlock is unlocked or locked again are a list with ready-made rewards.
- Town pages keep their scroll place when you click.

### Jobs 1.2.0

- The pay table and mob tiers are clean tables with one header line, every row on one line. "+ Add a tier" is the last row, and each tier has a better sword than the one before.
- The add bar says "Add what pays:" and lists what the job is paid for: mobs for a hunter, blocks for breaking, building and harvesting, items for crafting, with groups such as "Any Ore". Picking one adds its row at once.
- Level rewards are a list ("+ Add a level reward", up to 50), not five fixed slots. Each reward's items and commands use the item dropdown and command list.
- Level rewards can be an exact item (enchanted, other mods' items).
- Adding or removing a row no longer jumps the editor back to the top.
- "Mobs that never pay" is picked from a searchable list of the game's monsters.
- Jobs settings are tagged when changed and Reset to defaults works for them.

### Trade 1.1.0

- Blocked items are one searchable "add an item" dropdown with the items under it.
- Trade settings save the moment they change, are tagged "changed" against their defaults, and Reset to defaults works for them.

### Claims 1.1.0

- Party renown: everything a party does on your server (quests, contracts, jobs, events, projects, new land, land held) earns renown. Party levels never drop and add land. Daily caps per member, a wait for new members, and only active players count; games of chance and trades never count.
- Renown perks for party levels, edited in /tempest → Claims perks: more land, member slots, cheaper upkeep, boosts, items, coins or a command to every member's /mail, and titles on the party frames. Each player gets a level's reward once, whatever party they are in.
- Renown seasons: when a season ends, the top three parties get bonus renown and a prize for every member, and the whole server hears who won. Weekly rivals (off by default) pair parties of a similar level each Monday.
- The renown page (/claims renown, or Renown on the claim page): level and bar, season place and days left, perks now and next, points by member and by source, and the party chronicle (founded, joined, levels, land, events won, mayors).
- Party frames on screen for every party, and the board shows the party level where you stand ("Land: Red Dragons · Lv 6").
- New rule "animals": only members may hurt creatures that are not hostile (cattle, sheep, chickens, neutral creatures) on the land; monsters stay fair game. Hits by hand, arrows or anything else a player causes are stopped. Allies and visitors are refused by default, and parties and admins can change and lock it like every rule.
- "Pick up items" now also covers items lying on the ground, not only drops from breaking a block: a player who may not pick up there walks over them.
- Land saved before the animals rule gets it refused for allies and visitors once (members keep it); later choices are kept.
- Security fix: only a full Tempest admin (tempest.admin) can change renown perk and season prize commands, which run as the console; staff with only the Claims tabs no longer can.
- Perks and season prizes are picked from dropdowns and item pickers; "Worlds where nobody may claim" picks from the server's worlds.
- New placeholders, a "Most renowned parties" leaderboard, level-up messages and /claims admin renown.
- Claim map spots read players the way Hytale 0.7.7 wants.

## 2026-11-10

### Core 1.6.1

- Claims, land claims every plugin asks, with a read-only Simple Claims link
- no PvP inside the Tempest hub and areas protected with /tempest hub protect-area
- the update notice shows -> instead of an arrow the game cannot draw, and one line per plugin when many were updated
- the ready-made hub becomes a plaza - marble avenues, a gold monument, a bank, a crate shrine, a market and a casino
- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Holograms 1.2.3

- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Coins 2.4.2

- a bank shows what another plugin linked it to (CoinsAPI.bankNote), on its page and its card in /bank
- banks for other plugins in CoinsAPI 5 - find a /bank account, check who may use it, pay in and take out
- ATMs, shop stalls, crate blocks and slot machines stay usable on claimed land
- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Lottery 1.1.4

- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### SlotMachine 1.2.4

- ATMs, shop stalls, crate blocks and slot machines stay usable on claimed land
- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Shop 1.5.2

- ATMs, shop stalls, crate blocks and slot machines stay usable on claimed land
- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Quests 1.5.1

- goals for claiming land and founding or joining a party (Tempest Claims)
- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Crates 1.4.2

- ATMs, shop stalls, crate blocks and slot machines stay usable on claimed land
- the menu's spin ends when the crate block drops the prize
- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Coinflip 1.0.5

- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Pass 1.3.1

- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Events 1.2.2

- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Contracts 1.3.2

- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Projects 1.1.2

- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Town 1.2.3

- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Jobs 1.1.2

- the Tempest hub - /tempest hub place builds every plugin's blocks and page signs, and spawns can be protected

### Claims 1.0.0

- First release.

## 2026-11-09

### Core 1.6.0

- settings rows show only when they mean something, live as the admin changes them (API 22)
- mob gold by level and elite mobs work with RPG Leveling; texts name all three leveling mods
- a rank perk "Leveling XP (%)" raises leveling XP in any leveling mod
- RPG Leveling as a leveling mod, class tiers, and linked mods in the admin's choice (API 21)
- console commands and granted permissions need tempest.admin (#193)
- (?) icon with a longer explanation on /tempest settings rows
- leveling settings split by mod, with clearer explanations
- Skills, MMO Skill Tree's skills for every plugin (API 19)
- MMO Skill Tree skill-level and achievement rewards; both leveling mods work side by side
- works with MMO Skill Tree as a leveling mod, next to Endless Leveling

### Holograms 1.2.2

- console commands and granted permissions need tempest.admin (#193)

### Coins 2.4.1

- explanations behind the (?) for every setting that had none

### Lottery 1.1.3

- explanations behind the (?) for every setting that had none

### SlotMachine 1.2.3

- explanations behind the (?) for every setting that had none

### Shop 1.5.1

- explanations behind the (?) for every setting that had none

### Quests 1.5.0

- mob gold by level and elite mobs work with RPG Leveling; texts name all three leveling mods
- explanations behind the (?) for every setting that had none
- goals for MMO Skill Tree skills, achievements, quests and NPC talks
- leveling settings name Endless Leveling or MMO Skill Tree, whichever applies

### Crates 1.4.1

- console commands and granted permissions need tempest.admin (#193)
- explanations behind the (?) for every setting that had none

### Coinflip 1.0.4

- explanations behind the (?) for every setting that had none
- StopTest's stuck refund ignores interrupts, so it guards the stop fix

### Pass 1.3.0

- settings rows show only when they mean something, live as the admin changes them (API 22)
- mob gold by level and elite mobs work with RPG Leveling; texts name all three leveling mods
- explanations behind the (?) for every setting that had none
- leveling settings say which mod they need
- leveling settings name Endless Leveling or MMO Skill Tree, whichever applies

### Events 1.2.1

- explanations behind the (?) for every setting that had none
- leveling settings say which mod they need
- leveling settings name Endless Leveling or MMO Skill Tree, whichever applies

### Contracts 1.3.1

- mob gold by level and elite mobs work with RPG Leveling; texts name all three leveling mods
- console commands and granted permissions need tempest.admin (#193)
- explanations behind the (?) for every setting that had none
- leveling settings say which mod they need
- leveling settings name Endless Leveling or MMO Skill Tree, whichever applies

### Projects 1.1.1

- explanations behind the (?) for every setting that had none

### Town 1.2.2

- console commands and granted permissions need tempest.admin (#193)
- explanations behind the (?) for every setting that had none

### Jobs 1.1.1

- mob gold by level and elite mobs work with RPG Leveling; texts name all three leveling mods
- the pay table's money, XP and X button in one line
- the level reward rows in the job editor fit their hints
- explanations behind the (?) for every setting that had none
- leveling settings say which mod they need
- leveling settings name Endless Leveling or MMO Skill Tree, whichever applies

### Trade 1.0.2

- explanations behind the (?) for every setting that had none

## 2026-11-08

### Core 1.5.0

- Smaller fixes and improvements.

### Quests 1.4.0

- goals for events, server orders, town projects, coinflips, trades and the mayor
- rewards can give items and run a server command

### Pass 1.2.1

- only a full Tempest admin can set command rewards

### Events 1.2.0

- item prizes, and only a full Tempest admin sets console commands

### Projects 1.1.0

- finish rewards can give items; only a full admin adds finish commands

### Town 1.2.1

- Smaller fixes and improvements.

### Jobs 1.1.0

- a job can have a player limit ("only 2 miners"), set on the EDIT tab
- level rewards can give items

### Trade 1.0.1

- Smaller fixes and improvements.

## 2026-11-07

### Holograms 1.2.1

- works on Hytale 0.8.0-pre.4 (#189)

### Shop 1.5.0

- prices that move with supply and demand (Pro) (#38)

### Quests 1.3.1

- selling back what you bought at the shop no longer counts as earning

### Town 1.2.0

- a mayor chosen by donations to town projects (#192)

### Trade 1.0.0

- First release.

## 2026-11-06

### Core 1.4.0

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)
- HudLines.progress with a display time (API 17)
- Demand and a progress bar under the money counter (API 17)
- Endless Leveling features a town can unlock, town bonuses, leveling XP for town projects, server-wide level, clear and prestige counts
- leveling extras tab with level reward commands, leveling XP from the economy, alt protection for paying and games, elite mobs
- Endless Leveling XP, class, race, mob level and party readings, raid starts, requirements, mob gold and prestige bonus, four boards, eleven placeholders, tabs shown only with a leveling mod
- Leveling tab settings for level-up scaling, milestones, rank bonus, gate and raid waves, chat lines, board and boost switches
- Endless Leveling dungeon, gate and raid clears, money for them, level leaderboard, Leveling XP boost
- player levels from Endless Leveling, with money per level-up and prestige (API 14)
- a plugin's shutdown never waits long for a stuck timer
- race tests and a test for each fixed security finding
- /tempest doctor finds ways players could make money from nothing (#144)
- tell admins when a newer version of a Tempest plugin is out (#22)
- a What's new note for admins after an update, from the release notes (#18)
- config versions in JsonFiles, renamed settings keep the server's value (#24)
- Server info, the server's own rules and info page, and /serverinfo (#156)
- personal boosters for one player, with /booster (#44)
- Reset to defaults on each /tempest tab (#120)

### Holograms 1.2.0

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)
- click boxes use the game's own open-page interaction, which its client offers F for
- clickable holograms show the F prompt
- the engine stops without a lock
- shown only at set times of the game's day (#163)

### Coins 2.4.0

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)
- elite mob kills are announced
- mob gold follows Endless Leveling's mob levels
- the last save at shutdown waits for a running autosave
- race tests and a test for each fixed security finding
- /tempest doctor finds ways players could make money from nothing (#144)
- wallet history with All, Income and Expenses, a total and pages (#84)

### Lottery 1.1.2

- Italian as an eighth language (#158)
- race tests and a test for each fixed security finding
- /tempest doctor finds ways players could make money from nothing (#144)

### SlotMachine 1.2.2

- Italian as an eighth language (#158)
- race tests and a test for each fixed security finding
- default slots and Lucky Crate no longer pay back more than they take
- /tempest doctor finds ways players could make money from nothing (#144)

### Shop 1.4.0

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)
- items can need a level or a class (Endless Leveling)
- the stall shelves stop without a lock
- race tests and a test for each fixed security finding
- /tempest doctor finds ways players could make money from nothing (#144)
- any block as a shop with /shop link, vending machines and counters from other mods (#178)

### Quests 1.3.0

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)
- goals to fell whole trees and find new places (Tempest Jobs)
- goals to reach a job level and earn from jobs, offered with Tempest Jobs
- quests can need a level or a class, strong mob goals, leveling options hidden without Endless Leveling
- dungeon, wave gate and raid goals, and leveling XP as a reward
- goals to reach a level and to prestige, from Endless Leveling
- the last save at shutdown waits for the timer
- the daily sweep is saved before its bonus is paid
- default slots and Lucky Crate no longer pay back more than they take
- /tempest doctor finds ways players could make money from nothing (#144)
- quest chains, a goal opens once the one it names is done (Pro, #28)
- pass XP can be switched off per quest (#135)
- paid places, only the first players to finish a quest are paid (#113)
- lets go of saved progress of players who are away (#94)

### Crates 1.4.0

- Italian as an eighth language (#158)
- crates can need a level or a class (Endless Leveling)
- a reload during a key party no longer freezes the server
- race tests and a test for each fixed security finding
- default slots and Lucky Crate no longer pay back more than they take
- /tempest doctor finds ways players could make money from nothing (#144)
- opening limits, a cooldown per crate and prizes a player wins only so often (Pro, #34)
- an opening log and /crates log <player> for admins (#35)

### Coinflip 1.0.3

- Italian as an eighth language (#158)
- a reload while a room is refunded no longer freezes the server
- a test that a flip is saved as finished before the winner is paid

### Pass 1.2.0

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)
- XP for every job level gained
- Pass XP from leveling, raid events and PvP level rewards can be town unlocks
- leveling tab and reward kind shown only with Endless Leveling
- its own leveling tab with Pass XP per level-up, prestige, dungeon, gate and raid, and a daily limit
- leveling XP as a tier reward
- XP for level-ups in Endless Leveling
- season results, the top players kept, told and paid when a season ends (#100)
- catch-up XP for players far behind (Pro, #101)
- a rank's pass XP bonus through Core's rank perks (Pro, #98)

### Events 1.1.0

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)
- a community goal for job pay, and job pay counts as money earned
- Pass XP from leveling, raid events and PvP level rewards can be town unlocks
- dungeon, gate and raid goals, and an event that starts with every raid
- race tests and a test for each fixed security finding

### Contracts 1.3.0

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)
- only server orders raise job pay
- tell Core which items the board wants
- Pass XP from leveling, raid events and PvP level rewards can be town unlocks
- PvP by level, with underdog rewards, bully fines and fair bounties
- race tests and a test for each fixed security finding
- /tempest doctor finds ways players could make money from nothing (#144)

### Projects 1.0.1

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)

### Town 1.1.0

- texts that were cut off now fit, in every language: wider pages and tabs, the Projects plan button on its own row, shorter labels
- Italian as an eighth language (#158)
- unlocks that wait for players at a level, server clears and prestige, and seven ready-made leveling buildings

### Jobs 1.0.0

- First release.

## 2026-11-03

### Holograms 1.1.1

- compiles against Hytale 0.8.0-pre.3 (#142)

### Quests 1.2.2

- the quest board updates live while open, for payments and server quests (#131)

## 2026-11-03

### Core 1.3.0

- who is really playing for playtime rewards, and the best shop discount any perk gives (API 9)
- town unlocks, features a server switches on as its town grows (API 8)

### Holograms 1.1.0

- click commands fill in only plain player names
- clickable holograms, sharper text, no black flash, and a choice of how far they are seen
- coloured text uses a texture size the game accepts, keeps full detail at a distance, and new servers show it from 64 blocks (#161)

### Coins 2.3.0

- a closed bank stays closed after a restart, and coin deposits and bank transfers count only what really moved (#92)
- savings interest for banks, off by default and a town unlock (#42)

### Lottery 1.1.1

- a crash during the drawing can no longer pay the pot twice, and huge rounds keep drawing

### SlotMachine 1.2.1

- wins come up as often as the settings say, and the jackpot pot is safe across worlds

### Shop 1.3.1

- what the shop pays never beats the cheapest anyone with a rank perk could buy it for
- an item that can be a daily deal never sells back above its deal price
- stall items are the right size and stand up properly

### Quests 1.2.1

- a finished server quest is saved before its helpers are paid

### Crates 1.3.1

- block-only crates open only at their blocks, and an opening cut short by a stop still gives its prize

### Coinflip 1.0.2

- a finished flip is saved before the winner is paid

### Pass 1.1.1

- minutes played count only while the player turns their view, and premium is bought once at a time

### Events 1.0.1

- playtime goals count only players who are really playing
- the help page says the goal reward needs 1% of the goal
- the goal reward needs 1% of the goal; placed blocks always remembered; rewards saved before paying

### Contracts 1.2.0

- a server order pays at most 1,000,000,000 per item
- items given to a town project count towards the ranks, and a tab opens the projects

### Projects 1.0.0

- First release.

### Town 1.0.0

- First release.

## 2026-11-01

### Core 1.2.0

- Tempest places on the world map, each kind fully configurable, and /places (#143)
- the chosen language also covers Events, Contracts, stall and ATM names
- what's on when players join, and tips that come once each

### Holograms 1.0.2

- no more doubled floating text and items after joining a world

### Coins 2.2.0

- Tempest places on the world map, each kind fully configurable, and /places (#143)
- four new ATM designs, /atm to place one, crouch + F to change one

### SlotMachine 1.2.0

- Tempest places on the world map, each kind fully configurable, and /places (#143)
- Pirate, Frost, Dragon and Arcane machine themes
- Pro machine themes, starting with a Medieval machine

### Shop 1.3.0

- Tempest places on the world map, each kind fully configurable, and /places (#143)
- themed 3D stalls that sell their own goods, with real items on their shelves
- choose the daily deals: a pool, items that are always a deal, or never
- amounts stop at an item's daily limit, and the lists fit their boxes
- new menu with search, sorting, categories, item cards and a details panel

### Crates 1.3.0

- Tempest places on the world map, each kind fully configurable, and /places (#143)
- new menu with the crates beside their prizes, and an editor in tabs
- smoother crate blocks, and the circling prizes can be set up in /tempest

### Contracts 1.1.0

- player bounties, money held up front and paid to the hunter (#149)

## 2026-10-30

### Core 1.1.0

- one mailbox for every plugin (/mail), rewards that do not fit or come while away wait in a parcel (API 6) (#45)
- contract_deliver player action (API 5)
- Boosts, more of something for a while, asked for at every payout (API 5)

### Coins 2.1.0

- Smaller fixes and improvements.

### Shop 1.2.0

- the daily deal line starts off on the Tempest board, so it pushes no other line off
- daily deals, a few items cheaper each day for everyone, with a limit per player and a line on the board (#39)

### Quests 1.2.0

- the daily sweep and streak use the same clock as the daily quests
- a quest journal with ranks, the daily sweep and streaks, a featured quest of the day and server quests, in a new look

### Crates 1.2.0

- keys for players who are not in a world go to their mailbox
- key parties, everyone online gets crate keys after a countdown, with /keyparty or every few hours (Pro) (#32)

### Pass 1.1.0

- Smaller fixes and improvements.

### Events 1.0.0

- First release.

### Contracts 1.0.0

- First release.

## Before the first release

Work done before the plugins were first released, for the record:

- **2026-10-12** Updated for Hytale Update 7 (0.7.0).
- **2026-10-21** Core split out of Coins: every add-on works with any economy (Tempest Coins or VaultUnlocked).
  Holograms and Coinflip added. 7 languages. Coins rewritten under its own licence.
- **2026-10-22**
  - Free and Pro editions of Crates, Quests and Holograms.
  - Pro: pity counters, Open x10, rank prizes, free openings every N hours, the daily quest rotation, hologram pages, and no limits.
  - Core's API versioned (`CoreAPI`), with `Registrations`, `JsonFiles` and `Editions`; `/tempest report` for support.
  - Checked against Hytale 0.7.2: nothing the plugins use changed.
