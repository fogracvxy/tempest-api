# Coloured names

Names in colour in chat and over heads: free, rank, bought and reward colours.

## What players read in /guide

The `/guide` pages of this plugin, as a player sees them on a test server (numbers are examples).

### Name colours

- Give your name a colour, in chat and over your head.
- Some colours are free, some come with a rank or as rewards, some can be bought with coins, and on some servers you can pick any colour you like.


## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/names` (/colorednames, /namecolor) | Everyone | Pick the colour of your name |
| `/names admin` | `tempest.admin.colorednames` | Give, take or block a player's name colour (admins) |
| `/names buy` | Everyone | Buy a name colour |
| `/names custom` | Everyone | Use your own colour, like #56BDEC |
| `/names gift` | Everyone | Buy a name colour for another player |
| `/names try` | Everyone | Try a name colour for a moment before buying it |
| `/names use` | Everyone | Show a name colour you have (or off) |


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### ColoredNames

`/tempest` → ColoredNames. Who can change it: `tempest.admin` or `tempest.admin.colorednames`.

Players' names in a colour, in chat and over their heads. Players pick theirs in /names.

| Setting | What it does | Values |
|---|---|---|
| ColoredNames is on | Off: every name has the game's own colour again; what players have is kept. | On or off |
| Colour names in chat | Only the game's own chat line; another chat mod's format is left as it is. | On or off |
| Colour the name over players' heads | Needs Hytale Update 8; this server is older, so only chat is coloured. | On or off |
| Who may have a name colour | Admins can also stop one player: /names admin block <player> - 0. | Everyone, Only with colorednames.use |
| Players may buy colours | In /names, for each colour's price. The coins leave the economy. | On or off |

#### Try and gift

Players try a colour on their own name before buying it, and buy colours for friends.

| Setting | What it does | Values |
|---|---|---|
| Players may try colours | A Try button in /names (and /names try <colour>): the colour in chat and over their head for a moment, free. | On or off |
| Seconds a try lasts | They may switch colours during it to compare. | 10 to 600 |
| Minutes between tries | From the start of one try to the next, so tries never replace buying. Kept over restarts. | 0 to 1440 |
| Tries a day | For each player; 0: no limit. Starts again at midnight, kept over restarts. | 0 to 1000 |
| Switch colours during a try | To compare colours. The try still ends at the same time. | On or off |
| Own colour and styles can be tried | The own colour (with the picker's colour), not only the colours in the table. | On or off |
| Players may gift colours | In /names (and /names gift <player> <colour>): they pay the price, an online player gets the colour. | On or off |
| Seconds between gifts | For each giver, so nobody is flooded with gifts. 0: no wait. | 0 to 86400 |
| Tell everyone about gifts | A chat line to everyone online: who gave whom which colour, the name shown in it. | On or off |

#### Their own colour

A colour picker in /names: any colour the player likes, within the rules below.

| Setting | What it does | Values |
|---|---|---|
| Own colour | With a permission: colorednames.custom, or bought, or a reward (/names admin give <player> custom <days>). | Off, Permission, bought or reward, Everyone |
| Price to unlock it | 0: not for sale. | 0 to 100000000 |
| Days it lasts | 0: for good. | 0 to 3650 |
| Brightest needed (%) | An own colour darker than this is refused, so every name stays readable. 35 lets most colours through, never near black. | 0 to 100 |
| Colours kept for staff | Like #F5605F, #F2C14E. An own colour close to one of these is refused, except with colorednames.staff. | Text |
| How close is too close | 0: only the exact colour. 60 keeps clearly different shades free. 150: anything near it. | 0 to 255 |

#### Colours

Free: everyone may use it. Price 0: only as a rank's or a reward. Give one with /names admin give <player> <colour> <days> (0 days: for good), from any reward's command. A rank gets one with the permission colorednames.color.<name in lower case, no spaces>, or all with colorednames.color.*.

| Setting | What it does | Values |
|---|---|---|
| Name colours | Days: how long a bought colour lasts, 0 for good. Renaming a colour takes it from the players who had it. The first 11 are the game's own name colours. | Text |

#### Pro edition

Thank you for supporting ColoredNames.
