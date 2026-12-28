# Claims, explained

Protect your home so nobody can break it or steal from it, and protect your spawn with one command. With pictures, from the first click to the last setting.

## What is a claim?

The world is cut into squares of **32 x 32 blocks**, from the ground up to the sky. Such a square is called a **chunk**. When
you **claim** a chunk, it is yours: other players cannot build, break blocks or open chests there, unless you let them.

Since Claims 1.11.0 a server can also let you claim [exactly the blocks you choose](#claim-exactly-the-blocks-you-want), even
a small garden.

Land belongs to a **party**. A party is you and your friends. You play alone? Then you are a party of one, and the
game makes it for you when you claim for the first time.

![The claim map in the game: squares in a colour belong to somebody, the others are free](assets/guide/page-claims-game.webp)

## Which one do I need?

| I want to protect | Use this | Who can do it |
|---|---|---|
| My house, alone or with friends | **`/claims`** | Every player |
| A corner of my land, for one friend | [A plot](#give-a-friend-a-plot) | The party's owner |
| Spawn, a town, shops, an arena | **`/claims protect`** | Admins only |
| A whole lobby world | `/tempest`, **Claims**, "Add a world protected as a whole" | Admins only |

> **Warning:** Are you an admin who wants to protect spawn? Do not use the normal claim for it. That land would belong to
> you and your party. Use `/claims protect`.

## Players: claim your first land

1. Go to the place where you want to live.
2. Type **`/claims`** and press Enter. The map opens. The arrow in the middle is you.
3. **Click the squares** you want. They turn yellow. Click one again to take it off.
4. Look on the right: it shows how many squares you chose, and the price if your server has one.
5. Press **CLAIM**. The button asks once more. Press it again, and the land is yours.

![Three yellow squares are chosen, so the button says CLAIM (3)](assets/guide/page-claims-selected.webp)

**In a hurry?** Stand on the land and type `/claims claim`. To see the borders around you, type `/claims show`.

### What the map shows

| On the map | Meaning |
|---|---|
| The arrow | You |
| A dark square | Free land |
| Yellow | The squares you have chosen now |
| Your own colour | Your land. You can change it at **Land colour** |
| Any other colour | Land of somebody else. Point at it to read whose |
| A letter on a square | An area with its own rules, such as F for Farm |

The arrows at the sides move the map. **-** and **+** zoom, and **BACK TO ME** brings you back.

### Play with friends

1. Type `/claims invite Anna`, with your friend's name.
2. Your friend answers with `/claims join`.

Now your friend can build on your land too. You only want to trust somebody without a party? Type
`/claims trust <player>`.

## Claim exactly the blocks you want

> This needs Claims 1.11.0 and Core 1.20.0 or newer, and an admin has to switch it on: `/tempest`, **Claims**, "whole squares",
> "exactly what they select" or "both". Nothing changes until then, and all land claimed before stays.

1. Type **`/claims`** and press **EXACT BLOCKS**. The map comes closer.
2. **Click one corner** of the land you want. A yellow **1** shows where it is.
3. **Click the opposite corner.** It gets the **2**, and everything between them is yellow.
4. Look on the right: it shows the size, the price and the daily upkeep. Then press **CLAIM**.

![Two corners are clicked on the claim map, and the land between them is chosen](assets/guide/page-claims-exact.webp)

- **+** makes the fields smaller, down to a single block, and **-** makes them bigger.
- The white frame is only where your mouse is. **Yellow** is what you chose.
- The height does not matter: land always goes from the bottom of the world to the sky.
- **Would you rather walk?** Press **IN THE WORLD** and hit two blocks. The outline is green where you can claim and red where you cannot.
- Small land costs little, because the price and the upkeep count by the block.

### Give back only a part

Click two corners on **your own** land, press **GIVE BACK**, and press it once more. Only what you chose goes back, and you get
your share of its price. Whole squares of 32 x 32 blocks can only go back whole.

Would a line of only 1 to 3 blocks be left beside it? Then that line goes back too. You see it dark on the map before you click.
Admins can change the number: "Narrowest strip that may stay".

### Give a friend a plot

A **plot** is a part of your land for one player, even just 4 x 4 blocks. They build there and nowhere else.

1. The party's owner types **`/claims give Anna`**, or presses **PLOTS** on the map.
2. Click two corners on your own land and press **CREATE PLOT**.

![A plot for a player, chosen on the map](assets/guide/page-claims-lot.webp)

Point at a plot on the map to see whose it is and how big. **Add land** makes it bigger later. Taking it back takes only the
right to build there: the land stays yours.

### For admins: the numbers

All in `/tempest`, **Claims**: the shortest and longest side, how many separate places a party may have, the free blocks between
two parties, how far away players may claim, and whether parties may give plots.

> **Tip:** Leave "Shortest side" at 8 and "Free blocks between two parties" at 8. Then nobody can wall in another player with thin lines
> of land.

## Who may do what

Type **`/claims rules`**, or press **RULES** on the map. Read the table like a sentence: "Visitors may not open chests."
**Green** is allowed and **red** is refused. Click a field to change it.

![The rules of a party's land: click a field to switch it](assets/guide/page-claims-rules.webp)

- **Members** are the players in your party.
- **Allies** are players and parties you trust.
- **Visitors** are everybody else.

A `*` means the server decided it, and you cannot change it.

### Different rules for one part

You want friends to harvest your farm, but not to touch your house? Make an **area**: stand on the farm and type
`/claims area Farm`. Then open the rules, click **FARM** on the left and change the fields. The rest of your land keeps its
own rules.

## Good to know for players

- **How much land can I have?** The page says it, for example "Land: 5 of 17 chunks". You get more with more
  members, with `/claims buy`, and by playing. [All the ways](#how-much-land-a-party-may-hold).
- **Can I claim in two places?** Yes. On most servers land does not have to touch. All your chunks count together, in
  every world.
- **Your own items come back to you.** Did you drop something on land that is not yours, or die there? You can pick it up
  again. Nobody else can take it. (Claims 1.9.3 or newer. Admins can switch it off in `/tempest`, **Claims**, "Players can
  take back their own items".)
- **Give land back:** stand on it and type `/claims unclaim`, or choose it on the map.
- **Your horse, cart or boat stays yours** on your land: strangers cannot ride it away. Whoever rode in can always ride out.
  (Claims 1.11.0 or newer.)
- **Explosions** break nothing on claimed land, whoever lit them, unless the server changed that.

### Your party grows: renown

Quests, jobs, contracts and events give your party **renown**. More renown means a higher level, and a level never goes
down. It can bring more land and other perks. Type `/claims renown`.

![Party renown: your level, what comes next, and what your party did](assets/guide/page-claims-renown.webp)

### It says no: why, and what to do

| Message | What to do |
|---|---|
| Land belongs to a party | `/claims create <name>` first. Protecting spawn as an admin? Type `/claims protect` instead. |
| Your party already has land in this world, so new land here must touch it | Your server switched this rule on. Claim a chunk next to your land. Admins switch it off in `/tempest`, **Claims**, "New land must touch the party's land". |
| Too close to another party's land | Go one chunk further away. Admins: "Free chunks between two parties" (0 = side by side). |
| Your party holds 9 of 9 chunks | More members, `/claims buy` and rewards raise the limit: see [below](#how-much-land-a-party-may-hold). |
| This item is not yours | On this land you only pick up what you dropped yourself. Is it your own land? Open `/claims rules` and allow picking up items. Admins on server land: `/claims`, pick the land at **Server land**, then **Rules**, "Pick up items". |
| Nobody may claim land in this world | The world is on one of two lists in `/tempest`, **Claims**: "Worlds where nobody may claim" or "Worlds protected as a whole". An admin takes it off. |

## Protect spawn (server land)

**Admins:** stand in the middle of your spawn and type:

```
/claims protect
```

That is all. It protects **160 x 160 blocks** around you: 2 chunks on each side of the one you stand in. Nobody can build or
break there. You can also open `/claims` and press **PROTECT WHERE I STAND**. The first click marks the
squares on the map and warns you when the place belongs to someone else, the second click protects them. Is a place protected
already? Then pick it at **Server land** first, and the button makes that land bigger. For your party's own land the button is
not there.

Every server needs a safe spawn. Here it takes one click, without a wand and without corners to mark.

<div class="tour"><div class="shot"><img src="assets/guide/claims_page_admin_start-305c30ba.webp" width="1500" height="941" alt="Protect your spawn with one button" loading="lazy"><button class="spot" type="button" style="left:97.0%;top:58.5%" data-n="1" aria-label="Stand there and click">1</button></div><ol><li data-n="1"><b>Stand there and click</b> Go to your spawn and press "Protect where I stand". Nobody can build or break there from that moment.</li><li data-n="2"><b>Or type /claims protect</b> The same with a command. Give a second place its own name and rules, for example an arena.</li><li data-n="3"><b>Shops keep working</b> Visitors can still use your shops, crates, cash machines and slot machines, but never break them.</li><li data-n="4"><b>No monsters, no explosions</b> Monsters do not spawn there, and a blast stops at the border, whoever lit it.</li></ol></div>

| You want | Type |
|---|---|
| A bigger place | `/claims protect 5` |
| A second place with its own rules | `/claims protect Arena` |
| To build there yourself | `/claims admin bypass`, and again when you are done |
| To choose if visitors may use doors, open chests or fight | `/claims town rules Protected` |
| To see all protected places | `/claims town list` |
| To remove one | `/claims town delete Arena` |

Protected places are **server land**: they belong to the server. They have no limit and no price, pay no upkeep, and you
need no party for them.

### More ways to make server land

You can also give each place a name and choose its chunks one by one.

**By clicking:**

1. Type `/claims town`. The claim map opens. Pick **+ New server land** in the **Server land** list if it is not
   picked already.
2. Type a name, such as Spawn, and press **Create**.
3. Click free chunks on the map and press **Claim for Spawn** (twice: it asks once).
4. Press **Rules** to switch off building, breaking, opening chests and PvP for visitors, and to switch on the zones
   you want (below).

**With commands**, quicker for big areas:

| Command | What it does |
|---|---|
| `/claims town create Spawn` | Makes server land called Spawn |
| `/claims town claim Spawn 5` | Claims 5 chunks in every direction from where you stand (11 × 11 chunks; 0 is only your chunk, 10 the most). Only free chunks are taken |
| `/claims town rules Spawn` | Opens its rules |
| `/claims town list` | Shows all server land |
| `/claims town delete Spawn` | Removes it at once and frees its land |

**In another world:** go there and claim again for the same land. One server land may be in many places and many
worlds. Server land is on by default; it can be switched off in `/tempest`, **Claims areas**.

**Claims 1.7.0 and older** want a `-` in every empty place: `/claims town create Spawn -`, `/claims town list - -`. It
means "nothing to fill in here". Newer versions still accept it, but you can leave it out.

### Plots players buy or rent

Server land can have **plots**: a market stall, a house in town. Standing on server land, an admin makes one with
`/claims town plot <plot> <radius 0-3>`, then sets its terms:

| Command | What it does |
|---|---|
| `/claims town price <plot> <coins>` | the price to buy it |
| `/claims town rent <plot> <coins>` | the rent, taken from the holder's wallet |
| `/claims town days <plot> <days>` | how often rent is due |
| `/claims town sell <plot> on` | puts it up for sale (`off` takes it off) |
| `/claims town evict <plot>` | frees it again |

Players stand in a plot and type `/claims plot` to see its price and rent, then `/claims plotbuy <price>`. The holder
builds there and nowhere else, sets its rules with `/claims plotrules` and lets friends build with `/claims plottrust`.
Rent unpaid for too long frees the plot. A holder keeps the terms they agreed to; a new holder never gets the old one's
friends or rules. Plots per player, the share of the price given back, the days a holder may owe rent and what holders
may change are settings in **Claims areas**.

## Zones: no monsters, safe from monsters, no explosions

- **No-spawn zone:** no monsters spawn there. New server land starts this way.
- **Safe zone:** monsters cannot hurt players standing there.
- **Explosions:** claimed land is always safe from explosions: a blast breaks nothing there, whoever lit it, and
  stops at the border. A setting lets explosions break claimed land again.

Zones are rows on the rules page, or a command for party leaders: `/claims zone <nospawn|safe> <on|off>`
for the whole land, with an area's name before it for one area. The server decides who may have zones: only server land (the default), every party, or
nobody. It can also make every party's land start with no monsters spawning or safe from monsters; each party may
still switch that off.

## How much land a party may hold

A party's limit adds up from:

| Part | Where it comes from | Default |
|---|---|---|
| Base | every party | 9 chunks |
| Members | each member after the first | 3 chunks each |
| Party bonus | given to the party by an admin (`/claims admin giveparty <party> <chunks>`) | 0 |
| Earned and bought | chunks players buy with `/claims buy`, get as rewards, or are given by an admin (`/claims admin give <player> <chunks>`), counted for the party they are in | 0 |
| VIP, levels and town | ranks, leveling and town buildings, when the server sets them | 0 |
| Renown and perks | the party's renown level | 0 |

The total is held to the server's **hard limit** (200 chunks by default, in `/tempest`). When a party is full,
players read "Your party holds 9 of 9 chunks. More members, /claims buy and rewards raise the limit."

`/claims admin info <player>` shows all of it for one player: their party, its land, how the limit adds up, their
earned and bought chunks, debt and plots.

### Giving one party more, or no limit at all

`/claims admin cap <player> <chunks>` is for the **party that player owns**:

| Command | Effect |
|---|---|
| `/claims admin cap Steve 50` | Steve's party may go 50 chunks past the hard limit. It still needs the parts above to reach that; to hand out chunks, use `/claims admin give`. |
| `/claims admin cap Steve -1` | **No limit at all:** Steve's party claims as much as it wants, and its page shows "unlimited". |
| `/claims admin cap Steve 0` | Back to the server's hard limit. |

Only the owner's cap counts, so a member who joins another party never brings it along.

### Admins

An admin is a normal player in their own party and has its limit. To claim past it, or to change anything on
anyone's land, switch **bypass** on: `/claims admin bypass` (the same again switches it off). `/claims admin
unclaim` frees the chunk you stand in.

## Other protection mods

Claims can have the **final say** over other protection mods: where Claims allows a player, another mod's refusal is
undone. It is off at first; it can be on for server land and plots only, or for all claimed land (`/tempest`,
**Claims areas**). Tempest's own guards always stand.

## The map

Free chunks next to a party's land show a flag on the world map (M): right-click it to claim. Each player can hide
their flags with `/claims flags`. Flags never show in worlds where nobody may claim (add your lobby to "Worlds where
nobody may claim"). Land where PvP is on has a red cross on the map, and entering land can show a title with the
party, the area or a plot (title, chat or off in `/tempest`).
