# Claims: spawn, land limits and protection

How parties claim land in every world, protect spawn and towns with server land, give parties more land or none at all, and keep explosions and monsters out.

Tempest Claims lets parties claim land. This page explains the parts people ask about most: how to start, protecting spawn, how
much land a party may hold, and the zones that keep monsters out. Every command and setting is also listed on the
[Claims](guide-claims.html) page.

## Which one do I need?

| You want to claim | Use | Needs a party? |
|---|---|---|
| Your own base, alone or with friends | a **party** (`/claims create <name>`) | Yes, also when you play alone |
| Spawn, a town, shops, an arena (admins) | **server land** (`/claims town`) | No |

## Players: your first land

Land works like factions: it always belongs to a party.

1. **Found your party:** `/claims create Reds`. You do this once; the same party works in every world.
2. **Claim:** stand where you want land and type `/claims claim`, or open the map with `/claims`, click chunks and press
   Claim.
3. **Invite friends** (if you like): `/claims invite <player>`.

**In another world:** go there and claim. Your first chunk in each world can be anywhere. After that, new land must
touch the land your party already has *in that world*. The chunks of all worlds count together towards the party's limit.

### It says no: why, and what to do

| Message | What to do |
|---|---|
| Land belongs to a party | `/claims create <name>` first. Claiming spawn as an admin? Use [server land](#protect-spawn-server-land) instead. |
| Your party already has land in this world, so new land here must touch it | Claim a chunk next to your land in this world. Admins can switch the rule off: `/tempest`, **Claims**, "New land must touch the party's land". |
| Too close to another party's land | Go one chunk further away. Admins: "Free chunks between two parties" (0 = side by side). |
| Your party holds 9 of 9 chunks | More members, `/claims buy` and rewards raise the limit: see [below](#how-much-land-a-party-may-hold). |
| Nobody may claim land in this world | An admin put the world on the list "Worlds where nobody may claim". |

## Protect spawn (server land)

Server land is land the server itself holds: spawn, a town square, a market. It has no limit and no price, pays no
upkeep, nobody can join it, and **you need no party for it**.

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
