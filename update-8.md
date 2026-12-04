# Hytale Update 8

What the Tempest plugins do with Hytale Update 8 (0.8): keys in Controls, names in colour over heads, words in the world, and more.

Hytale Update 8 lets servers add their own keys to the game's Controls, colour players' name tags and show words in
the world. The Tempest plugins use all three. The same jars run on Hytale 0.7 and 0.8: what needs Update 8 simply
waits until your server has it, and everything else works as before.

Each feature below has its own on/off switch and numbers in `/tempest`.

## Keys in Controls

Tempest adds keys to the game's **Settings, Controls**. They come **without a key bound**, so they never clash with
the game's own controls or another mod's: each player clicks one there and presses the key they want.

| Key | Plugin | What it does |
|---|---|---|
| Tempest menu | Core | Opens the server guide with every Tempest menu (admins choose what it opens) |
| Ping for your party | Core | Look at a block and press it: your party sees a beam in your party's colour with your name over it, and how far away it is |
| Show land borders | Claims | A tap shows the land borders around you for 20 seconds, with each party's name over its land; held, only while it is down |
| Turn the plot right | Projects | Admins placing a building turn it a quarter with the panel closed |
| Trade | Trade | Look at another player and press it to ask them to trade; pressed again it accepts a request or brings back a trade under way |
| Your own keys | Core | Keys you add in `/tempest` (below) |
| My key 1, 2, 3... | Core | Keys each player sets up for themselves in `/keybinds` (below) |

### Server keys: your own keys for everyone

In **/tempest → General → Keys in Controls**, the **Keys** table holds up to 30 keys. Each row is a **name**
("Open shop") and a **command** without the `/` ("shop"). `{player}` in a command becomes the player's name.

- A new key reaches players at once, with no restart or rejoin; a key you take out leaves Controls.
- A key runs its command **as the player who pressed it, with their own permissions**: it can never do more than they
  could by typing the command.
- Renaming a key makes it a new key, which players bind again.

### Players' own keys: /keybinds

**Keys each player sets up** (0 to 10, 3 to start with) gives every player that many "My key" slots in Controls.
Players fill them in on the **/keybinds** page: each slot has a box for a command (`home`, `spawn`, `shop`), saved as
they type. `/keybinds list` shows the same in chat; `/keybinds set 1 home` and `/keybinds clear 1` work from chat too.

They can use any command they may use anyway. **Commands players may not put on their own keys** takes names split by
commas ("spawn, home") for commands you want to keep off keys.

## Names in colour: Tempest ColoredNames

Players' names in a colour **in chat and over their heads**. `/names` shows your name as each colour card would draw
it, and one button uses or buys it.

- Colours for everyone, for ranks (permissions), to buy with in-game coins, or given as rewards from Crates, the Pass,
  Quests, Events or the Shop: `names admin give {player} <colour> <days>`.
- The game's own 11 name colours to start with, any others you add, and with Pro, fades and a rainbow.
- A name tag over a head holds one colour: a fade moves from its first colour to its second and back there, and the
  rainbow moves through every colour. In chat both are drawn letter by letter.
- Champions in colour: an event's prize commands for its best three can give the winner Legendary Gold for a week
  (`names admin give {player} legendarygold 7`).

## Words in the world

- **Claims:** when borders show, each party's name floats over its land nearest you, in the party's colour.
- **Projects:** while an admin places a building, its name, size and whether it can start there float over the plot.
- **Party ping:** the pinger's name floats over the beam.

## Player view (any Hytale version)

**/playerview** lets an admin see and use the server exactly as a normal player does: player shops and stalls,
pages, commands and prices behave as for anyone, because every permission check about the admin is answered as for a
player of the default group. `/playerview` again gives everything back (it always works, even with no permissions),
and it also ends when the admin leaves or after the minutes set in **/tempest → General → Player view** (30 to start with).

Use it to check what players really get before you open something to them: a command switched off for players,
a shop item for a rank, a crate prize.

## For developers

- `InputKeys` (Core API 48): keys your own plugin adds to Controls, pressed and released.
- `WorldText` (Core API 49): words floating in the world for one player.

See [API versions](versions.html).
