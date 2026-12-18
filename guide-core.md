# Core

The base: /tempest, /guide, the board, the mailbox, rank perks, the map, boosters.

## For players

Core is the base of every Tempest server. You never "use" Core itself, but it gives you the things every other plugin
shares: the help screen, your money counter, the board on the right, your mailbox and the keys.

### Start here

- Type **`/guide`**. It shows a page for every Tempest plugin this server has, in your language. When you do not know
  how something works, look there first.
- The number in the corner of your screen is your money (in copper). When it changes, the gain or loss flashes green or
  red beside it. `/hud` hides it; `/hud top`, `/hud left` and `/hud low` move it.
- The board on the right shows what matters right now (an event, the lottery pot, your quest). `/board` picks what it
  shows, or hides it.

### Things worth knowing

- **Your mailbox** (`/mail`): rewards and items that did not fit in your bag, or came while you were away, wait here
  for you. Nothing is dropped on the ground.
- **The map** (`/places`): shops, crates, ATMs, building sites, claims and your own places can show on your world map
  (M). `/places` chooses what your map shows.
- **Keys**: the server adds keys to the game's Settings, Controls (open the Tempest menu, ping a spot for your party,
  trade, show land). None is bound at first: click one there and press the key you want. Your own keys ("My key 1"...)
  run a command you choose in `/keybinds`.
- **Language**: you get your game's language. `/language` picks another one for this server's menus and messages,
  where the server allows it.
- **Bring a friend**: `/invite` shows your invite code. A friend types `/invite <code>` on their first day, and once they
  have played long enough you both get a reward, on servers that switch invite codes on.
- **Party frames**: with friends in a party, their health shows on your screen. `/partyhud` hides, moves or changes them.
- `/serverinfo` (`/rules`) shows the server's rules and info.

### Tips

- Every Tempest page has a **?** or help text: you rarely need to type more than the first command.
- A command that answers "not on this server" or "closed" was switched off by the admins.

### Commands you use

| Command | What it does |
|---|---|
| `/board` (/sidebar) | Pick what your board on the right of the screen shows, or hide it |
| `/fishlog` | Open your fishing log: your catches and the server's records |
| `/guide` (/serverhelp) | How the server's shop, crates, quests and money work |
| `/hud` (/coinhud) | Show or hide your money counter (/hud top, left or low moves it) |
| `/hud left` | Money counter in the top left corner |
| `/hud low` | Money counter on the right side, lower down |
| `/hud top` | Money counter in a row along the top, right of centre |
| `/invite` | Your invite code, to bring a friend |
| `/keybinds` (/keybind) | The keys this server adds to Settings, Controls, and your own |
| `/keybinds clear` | Takes the command off one of your own keys |
| `/keybinds list` | Lists the keys in chat |
| `/keybinds set` | Puts a command on one of your own keys |
| `/language` | Pick the language of this server's menus and messages |
| `/mail` (/mailbox) | Open your mailbox: rewards and items kept for you |
| `/partyhud` (/pframes) | Show or hide your party frames (/partyhud move, left, right, compact, self...) |
| `/partyhud compact` | Pick the style of your party frames |
| `/partyhud full` | Pick the style of your party frames |
| `/partyhud left` | Move your party frames here |
| `/partyhud leftbottom` | Move your party frames here |
| `/partyhud leftmiddle` | Move your party frames here |
| `/partyhud move` | Move your party frames with arrows, and pick their place and style |
| `/partyhud right` | Move your party frames here |
| `/partyhud rightbottom` | Move your party frames here |
| `/partyhud rightmiddle` | Move your party frames here |
| `/partyhud self` | Show or hide your own frame among your party |
| `/places` | Places on the world map, and what your map shows |
| `/serverinfo` (/rules, /info) | The server's rules and info |
| `/tempest` (/casino) | Tempest: the settings menu for admins, the help screen for players |

### In the game: /guide

The same help is in game, in your language: type `/guide` and pick the page. This is what a player reads there on a test server (numbers are examples; your server's may differ).

#### Money counter

- The number in the corner of your screen is your balance in copper. When it changes, the gain or loss flashes beside it in green or red.
- Next to it you may see short notes: a daily reward waiting, the slot machine jackpot, the lottery pot, a quest you are tracking, or what the shop pays for the item in your hand.

**Your counter**

- It is shown, in the "top" position.
- /hud hides or shows it. /hud top, /hud left and /hud low move it.

#### Keys

- This server adds keys to the game's Settings, Controls. None of them comes with a key bound, so nothing clashes with the game's own: click one there, then press the key you want.

**Tempest keys**

- Tempest menu: opens /guide
- Ping for your party: look at a block and press it, and your party sees where you mean

**Your own keys**

- You have 3 keys of your own in Controls ("My key 1"...). Choose what each one runs in /keybinds.


## For admins

Everything below is for the server's owner and staff: every command with who may use it, and every setting in `/tempest`.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/board` (/sidebar) | Everyone | Pick what your board on the right of the screen shows, or hide it |
| `/booster` | `tempest.boosters` | Give a player a booster for a while (admins, crate and vote rewards) |
| `/fishlog` | Everyone | Open your fishing log: your catches and the server's records |
| `/guide` (/serverhelp) | Everyone | How the server's shop, crates, quests and money work |
| `/hud` (/coinhud) | Everyone | Show or hide your money counter (/hud top, left or low moves it) |
| `/hud left` | Everyone | Money counter in the top left corner |
| `/hud low` | Everyone | Money counter on the right side, lower down |
| `/hud top` | Everyone | Money counter in a row along the top, right of centre |
| `/invite` | Everyone | Your invite code, to bring a friend |
| `/keybinds` (/keybind) | Everyone | The keys this server adds to Settings, Controls, and your own |
| `/keybinds clear` | Everyone | Takes the command off one of your own keys |
| `/keybinds list` | Everyone | Lists the keys in chat |
| `/keybinds set` | Everyone | Puts a command on one of your own keys |
| `/language` | Everyone | Pick the language of this server's menus and messages |
| `/mail` (/mailbox) | Everyone | Open your mailbox: rewards and items kept for you |
| `/partyhud` (/pframes) | Everyone | Show or hide your party frames (/partyhud move, left, right, compact, self...) |
| `/partyhud compact` | Everyone | Pick the style of your party frames |
| `/partyhud full` | Everyone | Pick the style of your party frames |
| `/partyhud left` | Everyone | Move your party frames here |
| `/partyhud leftbottom` | Everyone | Move your party frames here |
| `/partyhud leftmiddle` | Everyone | Move your party frames here |
| `/partyhud move` | Everyone | Move your party frames with arrows, and pick their place and style |
| `/partyhud right` | Everyone | Move your party frames here |
| `/partyhud rightbottom` | Everyone | Move your party frames here |
| `/partyhud rightmiddle` | Everyone | Move your party frames here |
| `/partyhud self` | Everyone | Show or hide your own frame among your party |
| `/places` | Everyone | Places on the world map, and what your map shows |
| `/places add` | `tempest.admin.map` | Adds a place to the map where you stand (admins) |
| `/playerview` (/asplayer) | Everyone | Admins: see the server as a normal player sees it, until you type it again |
| `/serverinfo` (/rules, /info) | Everyone | The server's rules and info |
| `/tempest` (/casino) | Everyone | Tempest: the settings menu for admins, the help screen for players |
| `/tempest backup` | `tempest.admin` | Makes a backup of every Tempest plugin's data now (admins) |
| `/tempest doctor` | `tempest.admin` | Finds ways players could make money from nothing in the settings (admins) |
| `/tempest hub` | `tempest.admin` | The Tempest hub: every plugin in one place, and protection for your spawn |
| `/tempest hub corner` | `tempest.admin` | Mark a corner of an area to protect |
| `/tempest hub mine` | `tempest.admin` | A mine with ore that grows back, for showing mining |
| `/tempest hub mine place` | `tempest.admin` | Build the mine in front of you |
| `/tempest hub mine refill` | `tempest.admin` | Put every mined ore back now |
| `/tempest hub mine remove` | `tempest.admin` | Remove the mine and put the ground back |
| `/tempest hub place` | `tempest.admin` | Build the Tempest hub in front of you |
| `/tempest hub protect` | `tempest.admin` | Turn the hub's protection on or off |
| `/tempest hub protect-area` | `tempest.admin` | Protect the area between your two corners |
| `/tempest hub remove` | `tempest.admin` | Remove the hub and put the ground back |
| `/tempest hub unprotect-area` | `tempest.admin` | Stop protecting an area |
| `/tempest info` | `tempest.admin` | Tempest plugins: versions, editions and the economy (admins) |
| `/tempest item` | `tempest.admin` | Every field of the item in your hand and how shops and rewards treat it (admins) |
| `/tempest log` | `tempest.admin` | Who changed what: the newest lines of the admin log (admins) |
| `/tempest players` | `tempest.admin` | Player health: who is new, who comes back, busiest hours (admins) |
| `/tempest report` | `tempest.admin` | Writes a support report to paste when asking for help (admins) |
| `/tempest rollback` | `tempest.admin` | Puts a player back to a snapshot on every server (admins) |
| `/tempest settings` | Everyone | Open the Tempest settings menu (admins) |
| `/tempest setup` | `tempest.admin` | Set the server up for its kind (survival, RPG, friends): shop, crates, quests and rewards in one go (admins) |
| `/tempest snapshot` | `tempest.admin` | Takes a snapshot of a player's data now (admins) |
| `/tempest snapshots` | `tempest.admin` | Lists a player's snapshots (admins) |
| `/tempest stats` | `tempest.admin` | Shows the anonymous usage numbers this server sends (admins) |
| `/tempest storage` | `tempest.admin` | Where the plugins save: files or a database, and a connection test (admins) |
| `/tempest texts` | Everyone | Change any text players see (admins) |


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### General

`/tempest` → General. Who can change it: `tempest.admin` or `tempest.admin.core`.

#### Money

Prices and rewards in every AtomicTempest plugin use the server's economy: Coins when it is installed, otherwise any economy plugin that works with VaultUnlocked.

| Setting | What it does | Values |
|---|---|---|
| Show the money counter | Players can still hide theirs with /hud. | On or off |
| Starting corner | Players can move theirs with /hud. | Top right, Left, Lower right |
| Short amounts on the counter | Big balances in short, such as 12.5K and 3.2M, so they fit. | On or off |
| Save players right after a trade | When a shop, stall, trade, ATM, crate or contract moves items for coins, the player is saved at once instead of within the game's next 10 seconds, so a server crash in between cannot copy items. Leave it on. | On or off |

#### Tempest board

A panel on the right of each player's screen with their name, world and money, the server, and a live line from every Tempest plugin (daily reward, lottery pot, jackpot, tracked quest, pass tier). Each player picks what theirs shows, or hides it, with /board.

| Setting | What it does | Values |
|---|---|---|
| Show the board | The plugins' lines move from the money counter to the board. | On or off |
| Where it starts | Players move theirs in /board. Pick a free side if another plugin has a panel there. | Right, top, Right, middle, Right, bottom, Left, top, Left, middle, Left, bottom |
| Size | Players pick their own in /board. | Small, Normal, Large |
| Distance from the side | 0: where the place puts it. Higher moves the board towards the middle of the screen. | -12 to 1600 |
| Move down | 0: where the place puts it. Below 0 moves it up. | -900 to 900 |
| Players move and resize their board | Off: every board sits where and how big you set here, and /board only picks what it shows. | On or off |
| Hide the money counter with the board | While a player's board shows their money, the counter at the top goes away. | On or off |
| Board title | Your server's name, in the menu theme's colour. Empty: no title. | Text |
| Line under the title | Such as your server's address or Discord. Empty: none. | Text |
| Players may show the time | The time of day in their world. | On or off |
| Players may show their ping | Lets each player add their ping (the delay between them and the server) to their own Tempest board. Players switch it on themselves in /board. | On or off |
| Players may show their position | Off for servers where coordinates should stay secret. Players switch it on themselves. | On or off |
| Your own lines | Lines of your own on the board, up to 5. Label and text show as "Label: text"; placeholders show other plugins' numbers, such as Kills and {myplugin_kills}. Without a label the text is the whole line. | Text |

#### Menus

The look of every Tempest menu, for every player.

| Setting | What it does | Values |
|---|---|---|
| Menu theme | Tempest gold is the plugins' own look. | Tempest gold, Dark crimson, Elven emerald, Frostbite, Amethyst, Cyberpunk neon, Cozy parchment, Your own colours |
| Your own: highlights | With "Your own colours": titles and the chosen tab. | A colour |
| Your own: background | With "Your own colours": laid over each menu. | A colour |
| Menu skin | The painted buttons, tabs and panels of every Tempest menu. A new skin shows after a restart. Your own skin: a folder in universe/mods/atomictempest/skins with pictures named as in Core's Skin folder (Button@2x.png...). A picture it does not have stays gold. | Tempest gold, Frostbite, Dark crimson |
| Painted icons | Painted pictures on this menu's tabs and buttons, and on an empty mailbox or map list. Off: game items, as before. | On or off |
| Menu key | "Tempest menu" in the game's Controls: each player binds it to a key of their own, then presses it instead of typing a command. Players pick the key in Settings, Controls. Hytale 0.8 lets servers add keys to the game's Controls. Tempest's come without a key, so they never clash with the game's own: each player picks one. Off: pressing it does nothing (the key still shows in Controls until a restart without Tempest). | On or off |
| Menu key opens | The command the key runs for the player, without the /. guide: the help screen with every Tempest menu. | Text |

#### Keys in Controls

Keys you add to the game's Controls, each with a name and a command, and keys each player sets up for themselves in /keybinds. Players bind them in Settings, Controls. Needs Hytale Update 8.

| Setting | What it does | Values |
|---|---|---|
| Server keys | Off: none of the keys below or the players' own keys do anything. | On or off |
| Keys | Each key's name in Controls ("Open shop") and the command it runs for the player, without the /, with their own permissions. Players see a new key at once; renaming one makes it a new key they bind again. {player} in a command is the player's name. | Text |
| Keys each player sets up | "My key 1", "My key 2"... in Controls; each player picks what theirs run in /keybinds, from the commands they may use. 0: none. | 0 to 10 |
| Commands players may not put on their own keys | Command names, split by commas: "spawn, home". Empty: any command the player may use. | Text |
| Tell players about the keys | Once per player, on Hytale Update 8: a line in chat when they join saying where the keys are. /guide also has a Keys page. | On or off |

#### Player view

Admins test the server as a normal player sees it: player shops, pages, commands, prices.

| Setting | What it does | Values |
|---|---|---|
| Player view for admins | /playerview: an admin (tempest.admin) has only what a player in the default group has, until they type it again or leave. Every plugin and the game's own commands see them as a player. /playerview always works to turn it off again, though the admin has no permissions while it is on. | On or off |
| Player view ends after (minutes) | 0: until the admin turns it off or leaves. | 0 to 240 |

#### New players

| Setting | What it does | Values |
|---|---|---|
| Help screen for new players | Opens /guide the first time someone joins. | On or off |
| What's on, when players join | A few chat lines from the Tempest board: a daily reward waiting, a running event, the lottery pot. Nothing when there is nothing to say. | On or off |
| Tips for players | One line about something the server has, taken from /guide. Each tip comes once per player, then they stop. | On or off |
| Minutes between tips | How long one player waits between two tips. Each tip comes only once per player, so after a while the tips stop by themselves. | 1 to 1440 |

#### Updates

| Setting | What it does | Values |
|---|---|---|
| Tell admins about new versions | Once a day the server reads which Tempest versions are out (a small file on our site; nothing about your server is sent). Admins get one line when they join. | On or off |
| Send anonymous usage numbers | Helps us fix errors and see which plugins and versions servers use. No player data; /tempest stats shows exactly what is sent. Every 6 hours: the Tempest plugins and versions, the Hytale and Java versions, the system, how many players are online, files or a database, the other mods' names and versions, errors in our code (the kind and our line, never their text), how often our commands ran and how many players play in each game language. Never player names, chat, addresses or worlds. TEMPEST_NO_STATS=1 in the server's environment turns it off for a whole host. | On or off |

#### Language

Players see these plugins in the language their game is set to. Hytale does not offer German, Italian or Polish yet: pick one language here and every player gets the plugins in it. Players can still pick their own with /language.

| Setting | What it does | Values |
|---|---|---|
| Language | Or the language of each player's game. | Each player's own, English, Deutsch, Español, Français, Italiano, Polski, Português (Brasil), Русский |
| Players pick their own language | With /language. Until they pick, they get the language above. | On or off |
| Admin screens in the admin's language | /tempest, the setup wizard, the doctor and the help screens. Commands stay English. Off: all English. | On or off |
| Players' heads on pages | Each player's head, drawn from their own skin, next to their name in lists, parties and /names. | On or off |

#### Fishing mods

Catches from Cozy Tales: Fishing, Anglers' Almanac and Gone Fishing, whichever this server runs: Jobs pays fishers, Quests counts fish, and every Tempest plugin can use them.

| Setting | What it does | Values |
|---|---|---|
| Count catches from fishing mods |  | On or off |
| Cozy Tales: Fishing | Count its catches. Off: Tempest ignores this mod, the others still count. | On or off |
| Anglers' Almanac | Count its catches. Off: Tempest ignores this mod, the others still count. | On or off |
| Gone Fishing | Count its catches. Off: Tempest ignores this mod, the others still count. | On or off |
| Other fishing mods | Mods that connect themselves to Tempest. | On or off |
| Fishing log | Every player's catches and the server's records, with leaderboards. | On or off |
| Fishing log command | Without the slash; empty for none. Never fish, which fishing mods use. After a restart. | Text |
| Announce new fishing records | Tells everyone when someone beats the biggest fish of a kind. | On or off |
| Tell players about new fish | A chat line for a new kind of fish and for a personal best. | On or off |

#### Games of chance

Slots, Lottery and Coinflip use only money earned in game. A daily limit stops anyone from losing too much in a day; it starts again at midnight.

| Setting | What it does | Values |
|---|---|---|
| Daily limit for games | Per player, all games together. 0 = no limit. | 0 to 1000000000 |


### Rewards for playing

`/tempest` → Rewards for playing. Who can change it: `tempest.admin` or `tempest.admin.core`.

Reasons for players to stay and come back. Each is off until you turn it on. Time away from the keyboard never counts, and every reward is given once. See how players do with /tempest players.

| Setting | What it does | Values |
|---|---|---|
| Starter kit on the first join | Once per player, ever. Players from before you turned it on never get it. | On or off |
| Starter kit items |  | Text |
| Starter kit coins |  | 0 to 1000000 |
| Rewards for hours played | Paid when a player has really played this many hours in all (AFK does not count). | On or off |
| Milestones | One row per reward: the hours played in all, the coins, and a console command run for the player (ranks, kits, crate keys), with {player}, {uuid} and {level} (the hours) filled in. Leave the command empty for coins only. Only a full admin (tempest.admin) can change them. | Text |
| Welcome back after days away | At most once in the days set below, per player. | On or off |
| Days away |  | 2 to 365 |
| Hours played before, at least | So an account made only to collect it gets nothing. | 0 to 1000 |
| Days between two welcome backs |  | 1 to 365 |
| Welcome back coins |  | 0 to 1000000 |
| Invite codes (/invite) | A friend types the code on their first day; when they have played the hours below, both are paid. | On or off |
| Hours the friend plays first |  | 1 to 100 |
| Coins for each of them |  | 0 to 1000000 |
| Paid friends a week, at most | Per inviter. | 1 to 50 |
| Hours the inviter played first | Before their code works, so new accounts cannot invite each other. | 0 to 100 |
| Minutes still before a player is AFK | Without turning their view. AFK time never counts for rewards or in /tempest players. | 1 to 60 |


### Saving

`/tempest` → Saving. Who can change it: `tempest.admin` or `tempest.admin.core`.

#### Where the plugins keep their data

Files on this server need nothing set up and suit most servers. A database lets several servers share players' money (Tempest Pro). Changes count from the next restart; /tempest storage tests the connection.

| Setting | What it does | Values |
|---|---|---|
| Save in a database (MySQL or MariaDB) | Comes with any Tempest Pro plugin. Before switching back to files, run /eco network download on this server. | On or off |
| Address | Several addresses separated by commas (db1.example.com,db2.example.com): the first, and the next ones when it does not answer. Only for a database with a standby copy that is always up to date (Galera, or synchronous replication). A cloud database with automatic failover (Amazon RDS Multi-AZ, DigitalOcean standby nodes) needs only its one address. | Text |
| Port | MySQL and MariaDB use 3306. | 1 to 65535 |
| Database name |  | Text |
| User |  | Text |
| Password | Never shown again once saved; leave it empty to keep the one saved. To keep the password out of storage.json, type env:NAME and set the environment variable NAME on the server (hosting panels call these startup or environment variables). | Text |
| Encrypt the connection | Turn it on when the database is on another machine. The connection test says whether your database offers it. | Off (database on this machine or a private network), On, On, and check the database's certificate |
| This server's name | Different on every server that shares the database, such as survival or lobby. | Text |
| Table prefix | The same on every server that shares wallets. Another prefix keeps a separate network in the same database. | Text |

#### What the servers share

Only what is on goes into the database; each server also keeps its own files up to date, so a part turned off goes on from them, and turned on again a player keeps what they had here. One server can use a database too. Each change counts from the next restart.

| Setting | What it does | Values |
|---|---|---|
| Players' money (shared wallets) | Players' money, banks and stats: one economy for every server. Turned off, the shared wallets are written into this server's files at the next start. | On or off |
| Battle pass progress | XP, tiers claimed and premium follow players; a tier is never claimed twice. | On or off |
| Quest progress | Quests and achievements follow players; a quest is never paid twice. | On or off |
| Jobs | Jobs held, levels and XP follow players. Limits on how many may hold a job count each server's own players. | On or off |
| Leaderboards for the whole network | Top lists of what follows players (pass, quests, jobs; money with shared wallets) rank every server's players. | On or off |
| One money log for the whole network | Every server's money changes in one log (/eco network log; with players' money shared). Each server's own log stays complete either way. | On or off |
| Days the network log keeps |  | 1 to 3650 |

#### When the database is away

Players keep playing; spending and rewards wait until it is back, and nothing is lost. These settings count at once.

| Setting | What it does | Values |
|---|---|---|
| Tell admins after (seconds) | A shorter hiccup is not an outage: the plugins retry by themselves. | 5 to 600 |
| Tell admins in game | Players with tempest.admin get a message when an outage starts and ends. Discord: Coins' Discord tab, Database outages. | On or off |
| Longest wait between tries (seconds) | The plugins try again after 2, 4, 8 ... seconds up to this. Shorter: back sooner after an outage; longer: less knocking on a database that is struggling. | 5 to 300 |

#### Backups

A zip of every Tempest plugin's data every few hours, with the shared tables when saving in a database. These settings count at once. Keep a copy away from this server too: point the folder at another disk or a synced folder. /tempest backup makes one now.

| Setting | What it does | Values |
|---|---|---|
| Hours between backups | 0 turns automatic backups off. | 0 to 168 |
| Backups kept | The oldest are deleted; only Tempest's own backups. | 1 to 1000 |
| Backup folder | Relative to the server's folder (universe/tempest-backups), or a whole path such as D:/backups/tempest. A folder on another disk survives a broken server disk. | Text |
| Back up the database too | Every shared table as text in the zip. Your database host's own backups are still worth turning on. On a network, one server backing up the database is enough. | On or off |
| Back up the network money log too | Every server's money changes (/eco network log). It can be large; each server keeps its own log anyway. | On or off |
| Snapshots kept per player | /tempest rollback puts a player back to one. 0 turns snapshots off. Pinned ones (taken by an admin, or before a rollback) are always kept. | 0 to 100 |
| Snapshot when a player leaves | Off: only the snapshots admins take (/tempest snapshot). | On or off |
| Minutes between snapshots of a player | A player who hops between servers gets one snapshot in this time, so their older ones are kept. 0: every time. | 0 to 1440 |
| Days snapshots are kept | Older ones are deleted (pinned ones stay). 0: kept until newer ones push them out. | 0 to 3650 |


### Party frames

`/tempest` → Party frames. Who can change it: `tempest.admin` or `tempest.admin.core`.

Each member of the player's party on the side of the screen: name, health, stamina and how far away. Shown when a plugin gives parties (Tempest Claims). Players hide theirs with /partyhud and move them with /partyhud move.

| Setting | What it does | Values |
|---|---|---|
| Show party frames | Only players in a party see them. | On or off |
| Party frames start at | Players move theirs with /partyhud move. The board starts at the right, top. | Left, middle, Left, top, Left, bottom, Right, middle, Right, top, Right, bottom |
| Party frame style |  | Full: bigger names and bars, Compact: small, for big parties |
| Party frames: distance from the side | 0: where the place puts them. Higher moves them towards the middle of the screen. | -12 to 1600 |
| Party frames: move down | 0: where the place puts them. Below 0 moves them up. | -900 to 900 |
| Players move their party frames | Off: every player's frames sit where and how you set here. | On or off |
| Most members shown | Online members first. | 1 to 8 |
| Show offline members |  | On or off |
| Show the stamina bar |  | On or off |
| Show how far away members are | In blocks, for members in the same world; members in another world show its name. Off for servers where positions should stay secret. | On or off |
| Players see their own frame | Players change it for themselves with /partyhud self. | On or off |
| Party ping key | A key players bind in the game's Settings, Controls ("Ping for your party"): the block they look at gets a beam in the party's colour that only their party sees. Needs Hytale Update 8. | On or off |
| Ping shows for (seconds) |  | 2 to 60 |
| Wait between pings (seconds) | Stops one player from filling the party's screen with markers. | 1 to 60 |


### Rank Perks

`/tempest` → Rank Perks. Who can change it: `tempest.admin` or `tempest.admin.core`.

#### Rank perks

Give a rank a perk's permission in your ranks plugin (LuckPerms, or Hytale's own permissions) and its players get the bonuses. Leave the permission empty to switch a perk off.

| Setting | What it does | Values |
|---|---|---|
| Perk 1 | Name | Text |
| Permission | The permission that gives this perk, such as tempest.perk.vip. Give it to a rank in your ranks plugin (LuckPerms or Hytale's own permissions). Empty: this perk is off. A player with several perks gets the best of each bonus. | Text |
| Daily rewards | Bonus (%) | 0 to 1000 |
| Quest rewards (%) | Players with this perk get this much more money from quest and achievement rewards. | 0 to 1000 |
| Shop | Discount (%) | 0 to 90 |
| Sell bonus (%) | Players with this perk get this much more when they sell to the shop. A sale never pays more than the item costs to buy, so it cannot be turned into a money loop. | 0 to 1000 |
| Payment fee cut (%) | 100 = this rank pays no fee when paying other players. | 0 to 100 |
| Pass XP (%) | Tempest Pass, Pro edition: more pass XP for this rank. | 0 to 1000 |
| Leveling XP (%) | More XP in the leveling mod (Endless Leveling, RPG Leveling, MMO Skill Tree, LevelingCore) for this rank. Adds to the Leveling XP boost, with events and boosters, up to the highest boost set on the Leveling tab. Does nothing without a leveling mod. | 0 to 1000 |
| Perk 2 | Name | Text |
| Permission | The permission that gives this perk, such as tempest.perk.vip. Give it to a rank in your ranks plugin (LuckPerms or Hytale's own permissions). Empty: this perk is off. A player with several perks gets the best of each bonus. | Text |
| Daily rewards | Bonus (%) | 0 to 1000 |
| Quest rewards (%) | Players with this perk get this much more money from quest and achievement rewards. | 0 to 1000 |
| Shop | Discount (%) | 0 to 90 |
| Sell bonus (%) | Players with this perk get this much more when they sell to the shop. A sale never pays more than the item costs to buy, so it cannot be turned into a money loop. | 0 to 1000 |
| Payment fee cut (%) | 100 = this rank pays no fee when paying other players. | 0 to 100 |
| Pass XP (%) | Tempest Pass, Pro edition: more pass XP for this rank. | 0 to 1000 |
| Leveling XP (%) | More XP in the leveling mod (Endless Leveling, RPG Leveling, MMO Skill Tree, LevelingCore) for this rank. Adds to the Leveling XP boost, with events and boosters, up to the highest boost set on the Leveling tab. Does nothing without a leveling mod. | 0 to 1000 |
| Perk 3 | Name | Text |
| Permission | The permission that gives this perk, such as tempest.perk.vip. Give it to a rank in your ranks plugin (LuckPerms or Hytale's own permissions). Empty: this perk is off. A player with several perks gets the best of each bonus. | Text |
| Daily rewards | Bonus (%) | 0 to 1000 |
| Quest rewards (%) | Players with this perk get this much more money from quest and achievement rewards. | 0 to 1000 |
| Shop | Discount (%) | 0 to 90 |
| Sell bonus (%) | Players with this perk get this much more when they sell to the shop. A sale never pays more than the item costs to buy, so it cannot be turned into a money loop. | 0 to 1000 |
| Payment fee cut (%) | 100 = this rank pays no fee when paying other players. | 0 to 100 |
| Pass XP (%) | Tempest Pass, Pro edition: more pass XP for this rank. | 0 to 1000 |
| Leveling XP (%) | More XP in the leveling mod (Endless Leveling, RPG Leveling, MMO Skill Tree, LevelingCore) for this rank. Adds to the Leveling XP boost, with events and boosters, up to the highest boost set on the Leveling tab. Does nothing without a leveling mod. | 0 to 1000 |
| Perk 4 | Name | Text |
| Permission | The permission that gives this perk, such as tempest.perk.vip. Give it to a rank in your ranks plugin (LuckPerms or Hytale's own permissions). Empty: this perk is off. A player with several perks gets the best of each bonus. | Text |
| Daily rewards | Bonus (%) | 0 to 1000 |
| Quest rewards (%) | Players with this perk get this much more money from quest and achievement rewards. | 0 to 1000 |
| Shop | Discount (%) | 0 to 90 |
| Sell bonus (%) | Players with this perk get this much more when they sell to the shop. A sale never pays more than the item costs to buy, so it cannot be turned into a money loop. | 0 to 1000 |
| Payment fee cut (%) | 100 = this rank pays no fee when paying other players. | 0 to 100 |
| Pass XP (%) | Tempest Pass, Pro edition: more pass XP for this rank. | 0 to 1000 |
| Leveling XP (%) | More XP in the leveling mod (Endless Leveling, RPG Leveling, MMO Skill Tree, LevelingCore) for this rank. Adds to the Leveling XP boost, with events and boosters, up to the highest boost set on the Leveling tab. Does nothing without a leveling mod. | 0 to 1000 |


### Custom items

`/tempest` → Custom items. Who can change it: `tempest.admin` or `tempest.admin.core`.

#### Items from other mods

Enchanted (Simple Enchantments), reforged (Socket Reforge) and any mod's items keep what they have in shops, crates, the pass, quests, jobs, events, mail, trade and the market. Hold one and type /tempest item to see every field it has and how it is treated. Names below are field names; * is anything (*.XP fits SocketReforge.Lore.Socket.XP).

| Setting | What it does | Values |
|---|---|---|
| Fields that change with use | Commas between, * for anything: *.XP, *KillCount* Shown to players, but never used to tell two items apart: experience, kill counts and the like. Without this a sword that gained experience would no longer sell back to its shop line. | Text |
| More fields to hide | Commas between, * for anything A mod's own bookkeeping, neither shown nor matched. Tooltips, hashes and versions are hidden already. | Text |
| Fields that hold other items | Commas between, * for anything An item with something in one of these is never copied into a shop, a prize or a reward (its contents would be copied too). Backpacks and containers the usual way are found already. | Text |
| Fields that make an item one of a kind | Commas between, * for anything An item with one of these is never copied (a bound item, a named pet); it can still be traded. Ids written as UUIDs are found already. | Text |
| Use the name a mod gave the item | A reforged "Iron Sword +3" shows by that name in shops, lists and mail. Off: the game's name. | On or off |


### Server info

`/tempest` → Server info. Who can change it: `tempest.admin` or `tempest.admin.core`.

Your own page: rules and anything players should know. It is the first page of /guide (new players see it on their first join when that is on) and /info or /rules opens it.

| Setting | What it does | Values |
|---|---|---|
| Show the page | On: /info and /rules open this page, and it is the first page of /guide (new players see it when they first join, if that is on). Off: the page is hidden. | On or off |
| Title | The heading at the top of the page, such as your server's name or "Rules". | Text |
| Lines | Each line of the page, in order. Tick Heading for a bold title line; leave the words empty for a gap. Up to 40 lines of 200 letters. | Text |

#### Buttons

Up to two buttons under the text, each running a command as the player.

| Setting | What it does | Values |
|---|---|---|
| Buttons | The word on each button and the command it runs as the player who clicks it, such as /shop or /spawn. | Text |


### Hub mine

`/tempest` → Hub mine. Who can change it: `tempest.admin` or `tempest.admin.core`.

A cave with ore in its walls, richer toward the back: /tempest hub mine place builds it in front of you, /tempest hub mine remove puts the ground back. Players can mine only the ore; the rock and the timber are protected. Good for showing Jobs (miner), quests and events.

| Setting | What it does | Values |
|---|---|---|
| Mined ore grows back | Off: ore comes back only with /tempest hub mine refill. Ore never grows back where a player stands. On a real server, mining pays (jobs, quests): a long time or off keeps it from being farmed. | On or off |
| Minutes until it grows back | Every mined ore in the mine comes back at once, every this many minutes | 1 to 1440 |


### World map

`/tempest` → World map. Who can change it: `tempest.admin` or `tempest.admin.map`.

Tempest's places show on every player's map and compass. Each kind of place has its own tab here. Own places: /places add <name>. Change or hide one place: /places.

| Setting | What it does | Values |
|---|---|---|
| Show Tempest places on the map | Off: no Tempest place (shops, slot machines, ATMs, crates, your own places) shows on any map or compass. Each kind can also be switched off on its own tab. | On or off |
| Players may pick what their map shows | With /places each player can leave out kinds of place. | On or off |
| Players may use /places | Lists the places nearest first. Admins can always use it. | On or off |


### Map: Your places

`/tempest` → Map: Your places. Who can change it: `tempest.admin` or `tempest.admin.map`.

#### Your places

How these look on the map and who gets them. To change one of them, use /places.

| Setting | What it does | Values |
|---|---|---|
| Show on the map | Shows every place of this kind on players' maps. Off: they are hidden, but stay known, so switching it on brings them back. | On or off |
| Icon | A resource pack's own picture: put its file name in map.json. | A list |
| Colour | White shows the icon as it was drawn. | A colour |
| Name on the map | Empty: each place's own name. Written here, every one of them shows this. | Text |
| Big icon | A larger icon on the map, for places players should find easily. | On or off |
| On the compass too | These places also show on the compass at the top of the screen, not only on the map. | On or off |
| Who sees it (permission) | Empty: everyone. With a permission, only players or ranks who have it. | Text |
| Shown within (blocks) | Only players this near see them. 0: from anywhere. | 0 to 100000 |
| Only in these worlds | Empty: every world. | Every world, default, Several (type their names) |
| World names | World names with commas between them. | Text |


### Map: ATMs

`/tempest` → Map: ATMs. Who can change it: `tempest.admin` or `tempest.admin.map`.

#### ATMs

How these look on the map and who gets them. To change one of them, use /places.

| Setting | What it does | Values |
|---|---|---|
| Show on the map | Shows every place of this kind on players' maps. Off: they are hidden, but stay known, so switching it on brings them back. | On or off |
| Icon | A resource pack's own picture: put its file name in map.json. | A list |
| Colour | White shows the icon as it was drawn. | A colour |
| Name on the map | Empty: each place's own name. Written here, every one of them shows this. | Text |
| Big icon | A larger icon on the map, for places players should find easily. | On or off |
| On the compass too | These places also show on the compass at the top of the screen, not only on the map. | On or off |
| Who sees it (permission) | Empty: everyone. With a permission, only players or ranks who have it. | Text |
| Shown within (blocks) | Only players this near see them. 0: from anywhere. | 0 to 100000 |
| Only in these worlds | Empty: every world. | Every world, default, Several (type their names) |
| World names | World names with commas between them. | Text |


### Map: Slot machines

`/tempest` → Map: Slot machines. Who can change it: `tempest.admin` or `tempest.admin.map`.

#### Slot machines

How these look on the map and who gets them. To change one of them, use /places.

| Setting | What it does | Values |
|---|---|---|
| Show on the map | Shows every place of this kind on players' maps. Off: they are hidden, but stay known, so switching it on brings them back. | On or off |
| Icon | A resource pack's own picture: put its file name in map.json. | A list |
| Colour | White shows the icon as it was drawn. | A colour |
| Name on the map | Empty: each place's own name. Written here, every one of them shows this. | Text |
| Big icon | A larger icon on the map, for places players should find easily. | On or off |
| On the compass too | These places also show on the compass at the top of the screen, not only on the map. | On or off |
| Who sees it (permission) | Empty: everyone. With a permission, only players or ranks who have it. | Text |
| Shown within (blocks) | Only players this near see them. 0: from anywhere. | 0 to 100000 |
| Only in these worlds | Empty: every world. | Every world, default, Several (type their names) |
| World names | World names with commas between them. | Text |


### Map: Shops

`/tempest` → Map: Shops. Who can change it: `tempest.admin` or `tempest.admin.map`.

#### Shops

How these look on the map and who gets them. To change one of them, use /places.

| Setting | What it does | Values |
|---|---|---|
| Show on the map | Shows every place of this kind on players' maps. Off: they are hidden, but stay known, so switching it on brings them back. | On or off |
| Icon | A resource pack's own picture: put its file name in map.json. | A list |
| Colour | White shows the icon as it was drawn. | A colour |
| Name on the map | Empty: each place's own name. Written here, every one of them shows this. | Text |
| Big icon | A larger icon on the map, for places players should find easily. | On or off |
| On the compass too | These places also show on the compass at the top of the screen, not only on the map. | On or off |
| Who sees it (permission) | Empty: everyone. With a permission, only players or ranks who have it. | Text |
| Shown within (blocks) | Only players this near see them. 0: from anywhere. | 0 to 100000 |
| Only in these worlds | Empty: every world. | Every world, default, Several (type their names) |
| World names | World names with commas between them. | Text |


### Map: Crates

`/tempest` → Map: Crates. Who can change it: `tempest.admin` or `tempest.admin.map`.

#### Crates

How these look on the map and who gets them. To change one of them, use /places.

| Setting | What it does | Values |
|---|---|---|
| Show on the map | Shows every place of this kind on players' maps. Off: they are hidden, but stay known, so switching it on brings them back. | On or off |
| Icon | A resource pack's own picture: put its file name in map.json. | A list |
| Colour | White shows the icon as it was drawn. | A colour |
| Name on the map | Empty: each place's own name. Written here, every one of them shows this. | Text |
| Big icon | A larger icon on the map, for places players should find easily. | On or off |
| On the compass too | These places also show on the compass at the top of the screen, not only on the map. | On or off |
| Who sees it (permission) | Empty: everyone. With a permission, only players or ranks who have it. | Text |
| Shown within (blocks) | Only players this near see them. 0: from anywhere. | 0 to 100000 |
| Only in these worlds | Empty: every world. | Every world, default, Several (type their names) |
| World names | World names with commas between them. | Text |


### Map: Supply drops

`/tempest` → Map: Supply drops. Who can change it: `tempest.admin` or `tempest.admin.map`.

#### Supply drops

How these look on the map and who gets them. To change one of them, use /places.

| Setting | What it does | Values |
|---|---|---|
| Show on the map | Shows every place of this kind on players' maps. Off: they are hidden, but stay known, so switching it on brings them back. | On or off |
| Icon | A resource pack's own picture: put its file name in map.json. | A list |
| Colour | White shows the icon as it was drawn. | A colour |
| Name on the map | Empty: each place's own name. Written here, every one of them shows this. | Text |
| Big icon | A larger icon on the map, for places players should find easily. | On or off |
| On the compass too | These places also show on the compass at the top of the screen, not only on the map. | On or off |
| Who sees it (permission) | Empty: everyone. With a permission, only players or ranks who have it. | Text |
| Shown within (blocks) | Only players this near see them. 0: from anywhere. | 0 to 100000 |
| Only in these worlds | Empty: every world. | Every world, default, Several (type their names) |
| World names | World names with commas between them. | Text |


### Map: Building sites

`/tempest` → Map: Building sites. Who can change it: `tempest.admin` or `tempest.admin.map`.

#### Building sites

How these look on the map and who gets them. To change one of them, use /places.

| Setting | What it does | Values |
|---|---|---|
| Show on the map | Shows every place of this kind on players' maps. Off: they are hidden, but stay known, so switching it on brings them back. | On or off |
| Icon | A resource pack's own picture: put its file name in map.json. | A list |
| Colour | White shows the icon as it was drawn. | A colour |
| Name on the map | Empty: each place's own name. Written here, every one of them shows this. | Text |
| Big icon | A larger icon on the map, for places players should find easily. | On or off |
| On the compass too | These places also show on the compass at the top of the screen, not only on the map. | On or off |
| Who sees it (permission) | Empty: everyone. With a permission, only players or ranks who have it. | Text |
| Shown within (blocks) | Only players this near see them. 0: from anywhere. | 0 to 100000 |
| Only in these worlds | Empty: every world. | Every world, default, Several (type their names) |
| World names | World names with commas between them. | Text |


### Map: Claims

`/tempest` → Map: Claims. Who can change it: `tempest.admin` or `tempest.admin.map`.

#### Claims

How these look on the map and who gets them. To change one of them, use /places.

| Setting | What it does | Values |
|---|---|---|
| Show on the map | Shows every place of this kind on players' maps. Off: they are hidden, but stay known, so switching it on brings them back. | On or off |
| Icon | A resource pack's own picture: put its file name in map.json. | A list |
| Colour | White shows the icon as it was drawn. | A colour |
| Name on the map | Empty: each place's own name. Written here, every one of them shows this. | Text |
| Big icon | A larger icon on the map, for places players should find easily. | On or off |
| On the compass too | These places also show on the compass at the top of the screen, not only on the map. | On or off |
| Who sees it (permission) | Empty: everyone. With a permission, only players or ranks who have it. | Text |
| Shown within (blocks) | Only players this near see them. 0: from anywhere. | 0 to 100000 |
| Only in these worlds | Empty: every world. | Every world, default, Several (type their names) |
| World names | World names with commas between them. | Text |
