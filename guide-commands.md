# All commands and permissions

Every command of every Tempest plugin, and who can use it.

Every command of the Tempest plugins, with the permission it needs. "Everyone" works for every player; a permission means only players or groups given it.

## Core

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
| `/tempest connect` | `tempest.admin` | Every mod on this server, what Tempest does with it, and its items added with one click (admins) |
| `/tempest doctor` | `tempest.admin` | Finds ways players could make money from nothing in the settings (admins) |
| `/tempest hub` | `tempest.admin` | The Tempest hub: every plugin in one place, and protection for your spawn |
| `/tempest hub corner` | `tempest.admin` | Mark a corner of an area to protect |
| `/tempest hub mine` | `tempest.admin` | A mine with ore that grows back, for showing mining |
| `/tempest hub mine place` | `tempest.admin` | Build the mine here: first says where it goes, then type it again |
| `/tempest hub mine refill` | `tempest.admin` | Put every mined ore back now |
| `/tempest hub mine remove` | `tempest.admin` | Remove the mine and put the ground back |
| `/tempest hub place` | `tempest.admin` | Build the Tempest hub here: first says where it goes, then type it again |
| `/tempest hub protect` | `tempest.admin` | Turn the hub's protection on or off |
| `/tempest hub protect-area` | `tempest.admin` | Protect the area between your two corners |
| `/tempest hub remove` | `tempest.admin` | Remove the hub and put the ground back |
| `/tempest hub unprotect-area` | `tempest.admin` | Stop protecting an area |
| `/tempest info` | `tempest.admin` | Tempest plugins: versions, editions and the economy (admins) |
| `/tempest item` | `tempest.admin` | Every field of the item in your hand and how shops and rewards treat it (admins) |
| `/tempest log` | `tempest.admin` | Who changed what: the newest lines of the admin log (admins) |
| `/tempest mods` | `tempest.admin` | Lists the mods that add items, and which ores, trees and crops Tempest knows (admins) |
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

## Economy (Coins)

| Command | Who can use it | What it does |
|---|---|---|
| `/atm` | `coins.admin.atm` | Admin: get an ATM in a design to place |
| `/baltop` (/rich) | Everyone | Show the richest players |
| `/bank` (/banks) | Everyone | Your shared bank accounts |
| `/bank open` | Everyone | Open one bank by name |
| `/coins` (/coinhelp) | Everyone | Help for coins, the wallet, banks and daily rewards |
| `/daily` | Everyone | Open the daily reward calendar |
| `/economy` (/eco) | `coins.admin.economy` | Admin: the economy screen, and changing balances |
| `/economy add` | `coins.admin.economy` | Give a player money |
| `/economy blocks` | `coins.admin.economy` | List the sources blocked in /eco and what they tried to pay |
| `/economy export` | `coins.admin.economy` | Save the transaction log as a CSV file (Pro) |
| `/economy import` | `coins.admin.economy` | Copy every player's balance from another economy (Ecotale, or one through VaultUnlocked) |
| `/economy network` | `coins.admin.economy` | Wallets shared with other servers: how it goes (Pro) |
| `/economy network accept` | `coins.admin.economy` | Keep a wallet edited in the database as it is, and unfreeze it |
| `/economy network download` | `coins.admin.economy` | Write the shared wallets into this server's files, before leaving the network |
| `/economy network log` | `coins.admin.economy` | The latest money changes of a player on every server of the network |
| `/economy network restore` | `coins.admin.economy` | Put back the amount a wallet edited in the database had, and unfreeze it |
| `/economy network seal` | `coins.admin.economy` | Seals against money changed in the database outside the game: on or off (Pro) |
| `/economy network tampered` | `coins.admin.economy` | Wallets and changes found edited in the database, waiting for your decision |
| `/economy set` | `coins.admin.economy` | Set a player's balance to an amount |
| `/economy take` | `coins.admin.economy` | Take money from a player |
| `/economy unblock` | `coins.admin.economy` | Unblock a source by its number in /eco blocks |
| `/leaderboards` (/leaderboard, /ranks) | Everyone | The richest players, biggest winners and best traders |
| `/pay` | Everyone | Send money from your wallet to another player |
| `/vault` | Everyone | Your item vault: a chest only you can open |
| `/vault upgrade` | Everyone | Buy one more row for your vault |
| `/wallet` (/balance, /bal) | Everyone | Open your wallet: balance, coins, payments and history |

## Holograms

| Command | Who can use it | What it does |
|---|---|---|
| `/holo` (/hologram, /holograms) | `holograms.admin` | Floating text: opens the menu to make, change, move and delete it |
| `/holo boards` (/tops) | `holograms.admin` | List the top lists a hologram can show |
| `/holo clicktest` | `holograms.admin` | Put up three click boxes to test the F prompt |
| `/holo copy` | `holograms.admin` | Copy a hologram to where you stand |
| `/holo create` | `holograms.admin` | Make a hologram where you stand |
| `/holo delete` (/remove) | `holograms.admin` | Delete a hologram |
| `/holo deletepicture` | `holograms.admin` | Delete a picture no hologram shows |
| `/holo download` (/fetch) | `holograms.admin` | Fetch a picture from an https link |
| `/holo edit` | `holograms.admin` | Change a hologram's text |
| `/holo menu` (/gui) | `holograms.admin` | Open the hologram menu: teleport to, edit and delete holograms |
| `/holo move` | `holograms.admin` | Move a hologram to where you stand |
| `/holo picture` (/image) | `holograms.admin` | Show a picture where you stand |
| `/holo pictures` (/images) | `holograms.admin` | List the pictures holograms can show |
| `/holo renamepicture` | `holograms.admin` | Give a picture a new name (holograms that show it follow) |
| `/holo stats` | `holograms.admin` | Show how holograms are doing: pieces, sendings, drawing time |

## Shop

| Command | Who can use it | What it does |
|---|---|---|
| `/sell` | Everyone | Sell items to the shop |
| `/sell all` | Everyone | Sell every item the shop buys |
| `/sell hand` | Everyone | Sell the item in your hand |
| `/shop` | Everyone | Open the shop |
| `/shop link` | `shop.admin` | Make the block you look at a shop, selling as this stall kind |
| `/shop stall` | `shop.admin` | Get a stall to place |
| `/shop unlink` | `shop.admin` | Make the block you look at an ordinary block again |
| `/stall` | Everyone | Players' stalls: the market, or buy and find |
| `/stall buy` | Everyone | Buy a stall of your own |
| `/stall district` | `shop.admin` | Market districts where players may put stalls |
| `/stall find` | Everyone | Who sells and buys an item |
| `/stall open` | Everyone | Open a player stall (from its menu on the map) |
| `/stall remove` | `shop.admin` | Take down the player stall you look at |
| `/stall sales` | Everyone | Your last sales and purchases at player stalls |
| `/stall unreview` | `shop.admin` | Remove a player's review of the stall you look at |
| `/stall way` | Everyone | Show the way to a player stall on your map and compass |

## Crates

| Command | Who can use it | What it does |
|---|---|---|
| `/cratekey` | `crates.admin` | Give a player crate keys |
| `/crates` (/crate) | Everyone | Open crates for prizes |
| `/crates log` | `crates.admin` | Admins: a player's newest crate openings, for prize questions |
| `/keyparty` | `crates.admin` | Give everyone online crate keys after a countdown (Pro) |

## Quests

| Command | Who can use it | What it does |
|---|---|---|
| `/achievements` (/achievement, /ach) | Everyone | Your achievements and how close you are |
| `/quests` (/quest) | Everyone | Your quests and the quest board |
| `/questtrigger` | `quests.admin` | Count a custom quest trigger for a player |

## Battle pass

| Command | Who can use it | What it does |
|---|---|---|
| `/pass` (/battlepass) | Everyone | Open the battle pass: tiers, rewards and your XP |
| `/pass premium` | `pass.admin` | Give a player the premium track for this season (admins) |
| `/pass xp` | `pass.admin` | Give a player pass XP, or take it with a negative amount (admins) |

## Events

| Command | Who can use it | What it does |
|---|---|---|
| `/events` (/event) | Everyone | Server events: what is on, what is coming, and the community goal |
| `/events drop` | `events.admin` | Send a supply drop now, with an event's drop prizes (admins) |
| `/events extend` | `events.admin` | More or fewer minutes for the event that is on (admins) |
| `/events give` (/fund) | Everyone | Put money in the server fund: when it is full, an event starts for everyone |
| `/events list` | `events.admin` | Every event and the next starts (admins) |
| `/events start` | `events.admin` | Start an event now (admins) |
| `/events stop` | `events.admin` | Stop the event that is on (admins) |

## Contracts and bounties

| Command | Who can use it | What it does |
|---|---|---|
| `/contracts` (/contract) | Everyone | Open the contracts board: deliver items for money, or ask for the items you need |
| `/contracts bounties` (/bounty) | Everyone | Bounties: put money on a player, or hunt one down |
| `/contracts list` | `contracts.admin` | Admins: the board in chat |
| `/contracts mine` | Everyone | Your contracts: collect what was delivered |
| `/contracts post` | Everyone | Post a contract: ask for items and pay for them |

## Town projects

| Command | Who can use it | What it does |
|---|---|---|
| `/projects` (/project) | Everyone | See the town projects and donate to them |
| `/projects after` | `projects.admin` | Open a project for donations only after another one is finished |
| `/projects cancel` | `projects.admin` | Cancel a project: everything goes back |
| `/projects coins` | `projects.admin` | Set the coin goal of a project |
| `/projects finish` | `projects.admin` | Finish a project now: the whole building goes up |
| `/projects list` | `projects.admin` | List every project |
| `/projects lostfound` | `projects.admin` | What the chests of buildings that came down held |
| `/projects lostfound take` | `projects.admin` | Take everything in the lost and found |
| `/projects material` | `projects.admin` | Change a material of a project (0 takes it off) |
| `/projects new` | `projects.admin` | Pick a prefab and place a new project |
| `/projects out` | Everyone | Leave a plot under construction |
| `/projects pause` | `projects.admin` | Pause a project |
| `/projects place` | `projects.admin` | Go back to the plot you are placing |
| `/projects plan` | `projects.admin` | Mark a plot for a prefab where you stand |
| `/projects prefabs` | `projects.admin` | Find prefabs by name |
| `/projects rebuild` | `projects.admin` | Build a project again from nothing on the same plot |
| `/projects remove` | `projects.admin` | Take an ended project off the list |
| `/projects resume` | `projects.admin` | Go on with a paused project |
| `/projects reward` | `projects.admin` | Add a console command run for each donor at the end |
| `/projects rewarditems` | `projects.admin` | Pro: items every donor gets at the end (none clears them) |
| `/projects season` | `projects.admin` | Choose what a new town season does with a project |
| `/projects start` | `projects.admin` | Start the project on the marked plot |
| `/projects stop` | `projects.admin` | Stop a project: what stands stays |

## Town

| Command | Who can use it | What it does |
|---|---|---|
| `/mayor` | Everyone | Town: who the mayor is and how to become mayor |
| `/mayor boost` | Everyone | Mayor: give everyone a boost for a while |
| `/mayor clear` | Everyone | Admins: the town has no mayor until the term ends |
| `/mayor fine` | Everyone | Mayor: fine a player who misbehaved |
| `/mayor reward` | Everyone | Mayor: reward a player who helped the town |
| `/mayor set` | Everyone | Admins: make an online player mayor until the term ends |
| `/town` | Everyone | Town: what the town has unlocked and what it still needs |
| `/town lock` | Everyone | Admins: keep an unlock locked |
| `/town season` | Everyone | Show the town's season and its top builders |
| `/town season preview` | Everyone | Show what a new town season would do now (admins) |
| `/town season start` | Everyone | Start the next town season now (admins) |
| `/town unlock` | Everyone | Admins: keep an unlock unlocked |

## Jobs

| Command | Who can use it | What it does |
|---|---|---|
| `/jobs` | Everyone | Jobs: the jobs, your levels, and how to take one |
| `/jobs crew` | Everyone | Your crew: workers who gather while you are away |
| `/jobs import` | Everyone | Copy players' levels from another jobs mod (admins) |
| `/jobs info` | Everyone | Your jobs and what they paid today |
| `/jobs join` | Everyone | Take a job |
| `/jobs learn` | Everyone | Learn one rank of a job skill |
| `/jobs leave` | Everyone | Leave a job |
| `/jobs orders` | Everyone | Today's work orders |
| `/jobs prestige` | Everyone | Start a job at its top level again at level 1, for a lasting bonus |
| `/jobs report` | Everyone | What jobs paid (admins) |
| `/jobs rush` | Everyone | Start a rush hour now (admins) |
| `/jobs skills` | Everyone | A job's skills, ranks and points |

## Trade

| Command | Who can use it | What it does |
|---|---|---|
| `/trade` | Everyone | Trade with a player: /trade <player>, or accept, deny, toggle, open |

## Claims

| Command | Who can use it | What it does |
|---|---|---|
| `/claims` | Everyone | Your party and its land |
| `/claims admin` | `tempest.admin.claims` | For admins: give chunks, info <player> 0, cap <player> <chunks\|-1>, disband, bypass, rules <party\|here> 0 |
| `/claims ally` | Everyone | Trust another party on your land |
| `/claims area` | Everyone | Put the chunk you stand on into an area of your land: /claims area Farm (- takes it out) |
| `/claims areadelete` | Everyone | Delete an area (its chunks follow the whole land again) |
| `/claims areakeeper` | Everyone | Owner: make a member keeper of an area (they change its rules and trusted players); again to stop |
| `/claims arearule` | Everyone | Change a rule in one area: /claims arearule Farm visitor doors on |
| `/claims areatrust` | Everyone | Trust a player in one area only: /claims areatrust Farm Steve |
| `/claims areauntrust` | Everyone | Stop trusting a player in an area |
| `/claims auto` | Everyone | Claim while you walk, on or off |
| `/claims bank` | Everyone | Keep the party's money in one of your /bank accounts |
| `/claims buy` | Everyone | Buy one more chunk for your limit |
| `/claims cancel` | Everyone | Stop the claim waiting for /claims confirm |
| `/claims claim` | Everyone | Claim the chunk you stand in |
| `/claims claimat` | Everyone | Claim a chunk by its numbers (the map uses this) |
| `/claims color` | Everyone | The colour of your party: /claims color #4FC3F7 |
| `/claims confirm` | Everyone | Claim the chunk /claims claim showed you |
| `/claims create` | Everyone | Found a party |
| `/claims demote` | Everyone | Make an assistant a member again |
| `/claims deposit` | Everyone | Put money into the party bank |
| `/claims disband` | Everyone | End your party and free its land |
| `/claims flags` | Everyone | Show or hide the claim flags on your world map |
| `/claims forgive` | Everyone | Forgive a member's tax debt (owner or assistant) |
| `/claims home` | Everyone | To your party's home |
| `/claims info` | Everyone | Your party and its land in chat |
| `/claims invite` | Everyone | Invite a player to your party |
| `/claims join` | Everyone | Join the party that invited you last, or type its name after it |
| `/claims kick` | Everyone | Remove a member from your party |
| `/claims leave` | Everyone | Leave your party |
| `/claims list` | Everyone | The parties with the most land |
| `/claims map` | Everyone | A map of the claims around you |
| `/claims open` | Everyone | Let anyone join your party, on or off |
| `/claims openhome` | Everyone | Opens the party's home to visitors, or closes it |
| `/claims paytax` | Everyone | Pay what you owe your party in taxes |
| `/claims plot` | Everyone | The plot you stand in: who holds it, its price and rent |
| `/claims plotbuy` | Everyone | Buy the plot you stand in, for the price /claims plot shows |
| `/claims plotleave` | Everyone | Give one of your plots up |
| `/claims plotrules` | Everyone | Change your plot's rules and who you trust there |
| `/claims plots` | Everyone | Plots for sale on server land, and yours |
| `/claims plottrust` | Everyone | Trust a player in your plot: they build there too |
| `/claims plotuntrust` | Everyone | Stop trusting a player in your plot |
| `/claims promote` | Everyone | Make a member an assistant |
| `/claims protect` | Everyone | Admins: protect the place you stand on so nobody builds or breaks there (2 chunks each way if no size) |
| `/claims rename` | Everyone | Give your party a new name |
| `/claims renown` | Everyone | Your party's renown and level |
| `/claims rule` | Everyone | Change a rule: /claims rule visitor doors on |
| `/claims rules` | Everyone | Who may do what on your land |
| `/claims select` | Everyone | Pick a chunk to claim (the map uses this) |
| `/claims sethome` | Everyone | The party's home is where you stand |
| `/claims show` | Everyone | Outline the claimed land around you |
| `/claims tax` | Everyone | The tax each member pays the party each time (0 = none) |
| `/claims town` | `tempest.admin.claims` | For admins: server land and its plots (create, claim, plot, price, rent, days, sell, evict, rules, delete, list) |
| `/claims trust` | Everyone | Trust one player on your land |
| `/claims unally` | Everyone | Stop trusting a party |
| `/claims unclaim` | Everyone | Give back the chunk you stand in |
| `/claims unlinkbank` | Everyone | Keep the party's money in Claims again |
| `/claims untrust` | Everyone | Stop trusting a player |
| `/claims withdraw` | Everyone | Take money out of the party bank (owner) |
| `/claims worktax` | Everyone | The party's share of members' job pay, in percent |
| `/claims zone` | Everyone | Leaders: no monsters spawning, or safe from monsters, on your land (-) or an area |

## Essentials

| Command | Who can use it | What it does |
|---|---|---|
| `/back` | Everyone | To where you were before |
| `/delhome` | Everyone | Removes a home |
| `/delspawn` | `essentials.admin.spawn` | Admins: take a spawn away |
| `/delwarp` | `essentials.admin.warps` | Admins: removes a warp |
| `/essimport` | `tempest.admin.essentials` | Admins: take over homes and warps of EliteEssentials |
| `/fly` | `essentials.fly` | Fly, or stop flying |
| `/freeze` | `essentials.staff.freeze` | For staff: hold a player still, or let them go |
| `/god` | `essentials.god` | Nothing hurts you |
| `/goto` | `essentials.goto` | Go to a player at once |
| `/graves` | Everyone | Your graves: where they are and what is in them |
| `/heal` | `essentials.heal` | Full health and stamina |
| `/home` | Everyone | To your home |
| `/homes` | Everyone | All your homes |
| `/invsee` | `essentials.invsee` | See what a player carries |
| `/kit` | Everyone | Takes a kit |
| `/kits` | Everyone | All kits |
| `/near` | `essentials.near` | Who is close by |
| `/playtime` | Everyone | How long you have played |
| `/pvp` | Everyone | Choose whether you fight other players |
| `/repair` | `essentials.repair` | Repair what you hold |
| `/restore` | `essentials.admin.restore` | Admins: a player's lost items and backups |
| `/rtp` | Everyone | To a random place |
| `/seen` | Everyone | When a player was last here |
| `/sethome` | Everyone | Makes a home where you stand |
| `/setspawn` | `essentials.admin.spawn` | Admins: spawn is where you stand |
| `/setwarp` | `essentials.admin.warps` | Admins: makes a warp where you stand |
| `/spawn` | Everyone | To spawn |
| `/staff` | `essentials.staff` | Staff: who is here, notes, kick and ban |
| `/stones` | Everyone | The travel stones you know |
| `/tools` | Everyone | Small helpers in one window |
| `/top` | `essentials.top` | Up to the surface |
| `/tpa` | Everyone | Asks a player if you may come |
| `/tpaccept` | Everyone | Says yes to a request |
| `/tpahere` | Everyone | Asks a player to come to you |
| `/tpatoggle` | Everyone | Requests of others on or off |
| `/tpdeny` | Everyone | Says no to a request |
| `/tphere` | `essentials.tphere` | Bring a player to you |
| `/trash` | Everyone | Throw items away for good |
| `/travel` | Everyone | Homes, warps, players and kits |
| `/vanish` | `essentials.vanish` | Nobody sees you |
| `/visit` | Everyone | To another player's open home |
| `/warp` | Everyone | To a warp of the server |
| `/warps` | Everyone | All warps and open homes |

## Coloured names

| Command | Who can use it | What it does |
|---|---|---|
| `/afk` | Everyone | Say that you are away, or back again |
| `/announce` | `colorednames.chat.announce` | Announce something to everyone |
| `/chat` | Everyone | Open the chat window |
| `/chathud` | Everyone | Choose how the chat sits on your screen |
| `/chatimport` | `tempest.admin.colorednames` | Show what can be taken over from ChatHeads (admins) |
| `/chatimport confirm` | `tempest.admin.colorednames` | Take over what the preview showed |
| `/chatprivacy` | Everyone | What this server keeps about your chat |
| `/names` (/colorednames, /namecolor) | Everyone | Pick the colour of your name |
| `/names admin` | `tempest.admin.colorednames` | Give, take or block a player's name colour (admins) |
| `/names buy` | Everyone | Buy a name colour |
| `/names chatcolor` | Everyone | Colour of your chat text, like #D8E6F0, or off |
| `/names custom` | Everyone | Use your own colour, like #56BDEC |
| `/names gift` | Everyone | Buy a name colour for another player |
| `/names nick` | Everyone | Your nickname, or off |
| `/names style` | Everyone | Bold or italic name: bold, italic, bolditalic or off |
| `/names try` | Everyone | Try a name colour for a moment before buying it |
| `/names use` | Everyone | Show a name colour you have (or off) |
| `/overhead` | Everyone | What you see and show over heads |
| `/overhead bubbles` | Everyone | See what others write over their heads |
| `/overhead mybubble` | Everyone | Show others what I write over my head |
| `/overhead mysigns` | Everyone | Show signs over my head (AFK, writing, rank) |
| `/overhead ownbubble` | Everyone | See my own words over my head, too |
| `/overhead signs` | Everyone | See signs over others' heads (AFK, writing, rank) |
| `/poll` | Everyone | Show the running poll |
| `/poll start` | `colorednames.chat.poll` | Start a poll: question \| one \| two |
| `/poll stop` | `colorednames.chat.poll` | End the poll and show the result |
| `/vote` | Everyone | Vote in the poll |

## Slot machines

| Command | Who can use it | What it does |
|---|---|---|
| `/jackpot` | Everyone | Show the slot machine jackpot |
| `/slotbet` | Everyone | Choose how much each slot machine spin costs |
| `/slotstats` | `slotmachine.admin.stats` | Show slot machine totals and payback |
| `/slotstats reset` | `slotmachine.admin.stats` | Start the slot machine totals again from zero |
| `/slottheme` | `slotmachine.admin.theme` | Gives you a slot machine with the chosen theme |
| `/slottoken` | `slotmachine.admin.token` | Gives you a slot machine token |

## Lottery

| Command | Who can use it | What it does |
|---|---|---|
| `/lottery` (/lotto) | Everyone | Buy lottery tickets and check status |
| `/lottery buy` | Everyone | Buy lottery tickets |

## Coinflip

| Command | Who can use it | What it does |
|---|---|---|
| `/coinflip` (/cf) | Everyone | Open the coinflip rooms |
| `/coinflip cancel` | Everyone | Close your open rooms and get your stakes back |
| `/coinflip create` | Everyone | Open a room with a stake |
| `/coinflip join` | Everyone | Join a player's room |
| `/coinflip list` | Everyone | List the open rooms in chat |
