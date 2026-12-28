# Essentials, explained

Everything Tempest Essentials does, in plain words and step by step: for players, for the owner of a server, and for helpers. With the real menus.

## What is it?

Essentials does three jobs:

1. **It brings players where they want to go:** home, to a friend, to your market.
2. **It gives them their things back** after a death.
3. **It helps you run the server:** kits, spawns, ranks, a page for your helpers.

You need to remember one command: **`/travel`**. It opens one window with everything. All other commands are shortcuts.

| Word | Meaning |
|---|---|
| **Home** | A place a player saved for themselves |
| **Warp** | A place the admin saved for everybody, such as the market |
| **Spawn** | Where players begin |
| **Kit** | A package of items that players can take |
| **Grave** | Keeps what a death took, until its owner comes |
| **Travel stone** | A block that brings you to other travel stones |

## For players

### Your home

1. Stand where you want to come back to.
2. Type **`/travel`** and press **SET A HOME HERE**.
3. To come back, open `/travel` again and press **GO** on your home. Or type `/home`.

![No home yet: one button makes your first one](assets/guide/page-ess-first-home.webp)

**You have to stand still for a few seconds before you leave.** A bar on the screen counts down. A small nudge is fine, a real step
or a wound stops the journey. Then just press GO again.

**More about a home:** press the small **pencil** on it.

![One page for everything about a home](assets/guide/page-ess-home.webp)

| Button | What it does |
|---|---|
| **SAVE THE NAME** | Gives the home another name |
| **Picture** | Click one of the 24 little pictures, so you find the home at a glance |
| **MAKE IT MY MAIN HOME** | `/home` without a name goes here |
| **OPEN TO VISITORS** | Everybody can see it under Warps and come. Good for shops and builds you are proud of |
| **MOVE IT TO WHERE I STAND** | The home is here from now on. Its name and picture stay |
| **REMOVE IT** | Forgets the place. What you built there stays. Wrong click? Press **Undo** on the left |

### Warps and other people's homes

Open `/travel` and click **WARPS**. A blue frame is a place of the server, a green frame is the open home of a player. Press **GO** or
**VISIT**. The little **star** puts a place first in your list.

### To a friend

1. Open `/travel` and click **PLAYERS**.
2. Press **ASK TO GO** to go to somebody, or **INVITE** to ask them to come to you.
3. The other player presses **YES** or **NO**.

With commands: `/tpa Anna` asks to go to Anna, `/tpahere Anna` asks her to come, `/tpaccept` says yes and `/tpdeny` says no. You do not
want to be asked? `/tpatoggle`, and again to allow it.

**A good friend?** Click the little **star** on their card. From now on they can come to you without asking. Click it again to end it.

### The three quick buttons

| Button | Command | Where it brings you |
|---|---|---|
| **Spawn** | `/spawn` | Where everybody starts |
| **Back** | `/back` | To where you were before, or to where you died |
| **Random place** | `/rtp` | Somewhere new in the wild, on dry ground that nobody owns |

### You died? Do this

1. Do not worry. What the death took is in your **grave**. A message says where.
2. Open **`/travel`**. On the left is a tile **Your graves**. Click it.
3. Press **GO**, or walk there: the grave is on your map.
4. **Click the grave.** Everything goes back to where you had it.

![Two graves: what is inside, how far away, and how long they stay](assets/guide/page-ess-graves.webp)

- Nobody else can open or break your grave, unless the server allows it.
- It does not stay forever. The card says how long, for example "3 d left". After that, your things usually go to your mailbox: `/mail`.
- Your tools come back as worn as they were.
- On some servers there is a button **BRING TO ME**. It sends you the things without the walk.

> No grave? Then the death took nothing from you. That is always so in creative mode. How much a death takes is up to your server.

### Travel stones

**Use one:** find a travel stone and **click it**. From then on you know it. Click any stone, choose another one, and press **GO**.

**Make your own:**

1. Craft a travel stone at the **workbench**: 20 stone and 2 gold bars. There are three looks.
2. Place it. A window opens.
3. Give it a name and a picture, and choose who may come: everyone, only your party, or only you.

To move it, break it and place it again.

![Your travel stones, with a pencil on your own](assets/guide/page-ess-stones.webp)

### You need help from the staff

Type **`/helpop`**, or open `/travel`, **TOOLS**, **Ask the staff for help**. Write what is wrong and press **SEND**. Nobody of the staff is here? They read it
when they come, and the answer waits for you.

![Your question waits, and you can take it back](assets/guide/page-ess-help.webp)

### Kits

Open `/travel` and click **KITS**. A green frame means you can take it now: press **TAKE**. The others say why not, for example "Again in 5 h". No
room in your bag? The rest waits in your mailbox.

### It says no: why, and what to do

| Message | What to do |
|---|---|
| You moved, so you stay here | Press GO again and stand still until the bar is full |
| You are in a fight. Wait | Nobody can travel out of a fight with another player. Wait 15 seconds after the last hit |
| You can do this again in | Each way to travel has a short pause. The time is on the card |
| No journey leads back to a fight between players | Another player killed you there. Walk, or ask a friend |
| There is no safe place to stand there | Somebody built there, or there is lava or water. You paid nothing |
| You can have 3 homes | Remove one first, or ask your server about ranks |
| This is somebody else's land | You can only make a home where you are allowed to build |
| Go to a travel stone and click it | On this server you start from a stone, not from the window |

## For the owner of the server

You need to be an admin. How: [First steps](server-guide.html#first-steps).

> You break nothing by trying. Every setting has a small **(?)** that explains it, is saved at once, and **UNDO CHANGES** takes it back.

### The first five minutes

1. **Set the spawn.** Stand where new players should begin and type `/setspawn`.
2. **Make a warp.** Stand in your market and type `/setwarp Market`.
3. **Make a kit for new players.** See [below](#make-a-kit).
4. **Look at it as a player:** type `/playerview`, then `/travel`. Type `/playerview` again to stop.

That is enough. Everything below is for later.

### Make a warp

1. Stand at the place.
2. Open **`/travel`**, click **WARPS**, write a name and press **MAKE A WARP HERE**.
3. Press the **pencil** on its card to change it. The red **x** removes it.

![An admin sees a field for a name, a pencil and a red x](assets/guide/page-ess-warps.webp)

| Field | What to write |
|---|---|
| **A word about it** | One sentence that players read, such as "All player stalls, open day and night" |
| **Picture** | Click and type a word, such as `sword` |
| **Price** | What a journey costs. 0 is free |
| **Permission** | Leave it empty: everybody may come. Or write `warp.vip`: only players with this permission even see it. [More about permissions](essentials-permissions.html) |
| **On the map** | Shows the warp on everybody's map |

### Make a kit

1. Open **`/travel`**, click **KITS**, write a name and press **KIT OF WHAT I CARRY**. The kit's window opens, with everything you carry in it.
2. **What is in it:** click the **X** of what does not belong there, or **EMPTY THE LIST** and begin anew. To add something, click its picture under "You carry this now", or search for any item in the list **+ Add an item**. The number is how many.
3. **Who can take it:** the settings below. Everything is saved at once.
4. **ALL KITS** brings you back. The **pencil** on a kit opens this window again.

![The settings of a kit](assets/guide/page-ess-kit.webp)

| You want | Set this |
|---|---|
| Every new player gets it | **For new players** on |
| Only one time | **Only once** on |
| Every day | **Hours until the next time**: 24 |
| Not for brand new accounts | **Minutes played before**: 60 |
| It costs something | **Price** |
| Only for VIPs | **Permission**: for example `kit.vip` |
| Armour is put on by itself | **Armour goes on at once** on |
| Something else happens, too | **Commands it runs**, **+ Add command**: write `{player}` for the player's name |

### Spawns

| Type | What it does |
|---|---|
| `/setspawn` | The spawn for everybody is where you stand |
| `/setspawn new` | New players begin here, for example in a room with your rules |
| `/setspawn world` | A spawn only for the world you are in |
| `/delspawn` | Takes it away. Also with `new` or `world` |

Should everybody start at spawn after a death? `/tempest`, tab **Essentials**, **After dying**.

### What a death takes, and graves

`/tempest`, tab **Essentials items**, **Dying takes**:

| Choice | What happens |
|---|---|
| As the world has it | At first. In the game's own worlds, half of the ores, food and the like |
| Nothing, they keep it all | Good for a friendly server. No graves are needed |
| A part of what they gathered | You choose how much |
| Everything they carry | For a hard server. Graves make it fair |

What was taken goes into the grave. The tab **Graves and travel stones** has the rest: how a grave looks, how long it stays, whether friends may open it, and what
happens afterwards. You do not want graves? Switch off **A grave for whoever dies**.

### Travel stones on your server

You find them in creative mode: search for `Travel Stone`. Place one at your spawn and one at your market, press the pencil, and set **KNOWN TO ALL** to yes. Now every
player can use them from the first day.

Too many stones? In `/tempest`, tab **Graves and travel stones**, you choose who may set them up, how many each player has, and what a journey costs.

### A player lost something

1. Type **`/restore`** and press **OPEN** beside the player. A gold frame means there is something to give back. They have left already? Type a part of their name into the search.
2. **LOST IN DEATHS** shows what their last deaths took. **GIVE BACK** sends it to their mailbox. This works once for each death.
3. **BACKUPS** shows everything they carried at different times. **PUT BACK** gives them exactly that.

![Backups: when, why, and what they carried](assets/guide/page-ess-backups.webp)

> **Before you press PUT BACK:** it replaces what the player carries now. That is saved first, so you can take it back. But things that lie in a chest by now would be there twice. Ask the
> player first.

Backups are made when a player joins, just before a death, and every 30 minutes. They hold what players carry, not what is in chests.

### More homes for VIPs, and other permissions

With a permissions plugin such as LuckPerms, or the game's own groups, one word is enough. `essentials.homes.10` gives a group 10 homes:

```
/lp group vip permission set essentials.homes.10
```

Every warp, every kit, every tool and every pause has such a word. All of them, with the commands to type: [Essentials: permissions](essentials-permissions.html).

### Ranks: more for some players

`/tempest`, tab **Essentials travel**, table **Ranks**. Two are there as examples. Each line reads like this:

| Permission | Homes | Wait % | Pause % | Price % |
|---|---|---|---|---|
| `essentials.vip` | 5 | 50 | 50 | 100 |

"Who has the permission essentials.vip may have 5 homes, waits half as long, has half the pause, and pays the full price." 0 means none at all.

**Give a player the permission** with your permissions plugin. A new line in the table works at once.

### Forbid an item

Players throw bombs at everything? `/tempest`, tab **Essentials items**, table **Items**. Pick the item and tick:

| Tick | What it means |
|---|---|
| **No crafting** | Nobody can make it at a bench |
| **No using** | Nobody can throw, place, eat or wear it |
| **Kept on death** | A death never takes it |
| **Pause (s)** | So many seconds between two uses |

Admins are not held back. Use `/playerview` or a friend to test it.

### Your own commands

You want `/rules` or `/discord`? `/tempest`, tab **Essentials tools**, table **Own commands**. Add a line, and write:

- **Command:** `rules`
- **Text:** `Be kind.|Do not grief.|Have fun!`

Or for Discord:

- **Command:** `discord`
- **Text:** `Join us: https://discord.gg/yourlink`

The sign `|` starts a new line. Links can be clicked. It works at once.

### Fights between players

`/tempest`, tab **Essentials tools**, **Peaceful players**:

- **Players can fight in the main world:** the big switch. Off means nobody can hurt a player.
- **Peace for newcomers (minutes):** nobody can hurt a new player for so long. 60 is a good start.
- **Players choose with /pvp:** each player decides. Two fight only when both want to.

### Small tools

For each tool you choose who may use it: **Everyone**, **With a permission** or **Nobody**. You can set a pause and a price, too. It is in `/tempest`, tab
**Essentials tools**. You as an admin may use all of them.

| Type | What it does |
|---|---|
| `/fly` | Fly. Jump twice to start. `/fly 2` is twice as fast |
| `/heal` | Full health |
| `/god` | Nothing hurts you, until you type it again |
| `/repair` | What you hold is like new. `/repair all`: everything you carry |
| `/top` | Up to the surface |
| `/trash` | A bin. What is in it when you close it is **gone for good** |
| `/near` | Who is close by |
| `/seen Anna` | When Anna was last here |
| `/playtime` | How long somebody has played |

### More you can switch on

| You want | Where |
|---|---|
| The night ends when half of the players sleep | **Essentials tools**, So many players must sleep: 50 |
| Players who stand around for long make room | **Essentials tools**, Has to leave after |
| No travelling in some worlds | **Essentials travel**, Worlds nobody travels to or from |
| A restart every night, with a countdown for players | **Essentials tools**, Restart every day at: `04:00`. Your host must start the server again. By hand: `/restart 5` |
| Travel costs coins | **Essentials** and **Essentials travel**, Costs, for each way |
| Something not at all | Each way to travel has its own switch. Its button is gone for players, too |

## For helpers and moderators

### The staff page

Type **`/staff`**. You see who is here. Press **OPEN**, or write the name of somebody who has left and press **FIND**.

![Everything about one player on one page](assets/guide/page-ess-staff.webp)

**Somebody asked for help?** Their question is at the top, in gold. Press **LOOK**, help them, write an answer into the field and press **ANSWER, DONE**. They
read it at once, or when they come back.

| Button | What it does |
|---|---|
| **GO THERE** / **BRING HERE** | Brings you to the player, or the player to you |
| **INVENTORY** | Shows what they carry. You can only look |
| **LOST ITEMS AND BACKUPS** | Gives back what they lost: see [A player lost something](#a-player-lost-something). Only for admins |
| **HOLD STILL** | The player cannot move or do anything, only write. Talk to them. **LET GO** ends it |
| **ADD A NOTE** | Write something for the other helpers |
| **HOMES AND KITS** | Where the player left the server, and their homes, to go there. **ALLOW AGAIN** lets them take every kit anew |
| **KICK** | Sends the player off. They can come back at once |
| **BAN FOR** | 1 hour, 1, 7 or 30 days, or for good. What you wrote in the field is the reason the player reads |
| **HIDE ME** | Nobody but staff sees you: not in the world, on the map or in the list |

Kick and ban ask once more before they do it. Every ban is written down with your name.

**Make somebody a helper** without making them an admin: give them the permission `essentials.staff`. It opens the page and lets them write notes. Add `essentials.staff.freeze`, `essentials.staff.kick` and
`essentials.staff.ban` for the buttons they may use.
Helpers can never kick or ban an admin.

## Good to know

- **Switching from EliteEssentials?** [Bring homes, warps and spawns over](switching.html#homes-warps-and-spawns-from-eliteessentials).
- **Another mod has `/home` already?** It keeps it. `/travel` always works. To give the command to Essentials: `/tempest`, **Essentials**, "Take over other mods' commands", then restart.
- **With [Tempest Claims](claims-howto.html)** a party can have a home, random places are never on claimed land, and nobody travels behind your locked doors.
- **8 languages:** every player reads it in their own.
- **Every command and every setting** in one list: the [Essentials guide](guide-essentials.html).

Something is not clear? Ask on [Discord](https://discord.gg/Q9PNVCMZXK). If you had to ask, this page has to get better.
