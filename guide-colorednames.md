# Coloured names

Names in colour, prefixes, titles, nicknames and chat styles, in chat and over heads.

## For players

Make your name stand out: a colour for your name in chat and over your head, and on many servers also prefixes like
[VIP], titles, bold or italic names, a chat colour and a nickname.

### How to start

- Type **`/names`**. Every colour is a card that shows **your own name** in it, and one button uses or buys it.
  "No colour" gives your plain name back.
- The tabs (Colours, Prefixes, Titles, Style, Chat, Auras, Nickname) show what this server offers.

### How to get a colour

Each server chooses, colour by colour:

- **Free** for everyone: use it in one click.
- **With a rank**: players with that rank have it.
- **Bought** with in-game coins.
- **As a prize** from crates, quests, the battle pass and events, for some days or for good. The best players of the
  weekly events often win a gold name for a week.

### Try it, gift it

- **Try before you buy**: TRY puts a colour on your name, in chat and over your head, for a short while, free. Some
  servers limit how many tries you get a day. (`/names try <colour>`)
- **Gift a colour**: type a friend's name under the colour and pay its price. Their name changes at once, with a
  message saying who sent it. (`/names gift <player> <colour>`)

### More ways to stand out

- **A colour of your own** (`/names custom #56BDEC`), where the server allows it: it must be bright enough to read, and
  colours kept for staff are refused.
- **Name style**: bold, italic or both (`/names style`). **Chat colour** for your messages (`/names chatcolor`).
- **Nickname** in chat and over your head, with a ~ in front (`/names nick`). It can never be another player's name.
- On some servers also: names that fade from one colour to another, rainbow names, and auras around you.

### Commands you use

| Command | What it does |
|---|---|
| `/names` (/colorednames, /namecolor) | Pick the colour of your name |
| `/names buy` | Buy a name colour |
| `/names chatcolor` | Colour of your chat text, like #D8E6F0, or off |
| `/names custom` | Use your own colour, like #56BDEC |
| `/names gift` | Buy a name colour for another player |
| `/names nick` | Your nickname, or off |
| `/names style` | Bold or italic name: bold, italic, bolditalic or off |
| `/names try` | Try a name colour for a moment before buying it |
| `/names use` | Show a name colour you have (or off) |

### In the game: /guide

The same help is in game, in your language: type `/guide` and pick the page. This is what a player reads there on a test server (numbers are examples; your server's may differ).

#### Name colours

- Give your name a colour, in chat and over your head.
- Some colours are free, some come with a rank or as rewards, some can be bought with coins, and on some servers you can pick any colour you like.


## For admins

Everything below is for the server's owner and staff: every command with who may use it, and every setting in `/tempest`.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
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


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### ColoredNames

`/tempest` → ColoredNames. Who can change it: `tempest.admin` or `tempest.admin.colorednames`.

Players' names in a colour, in chat and over their heads. Players pick theirs in /names.

| Setting | What it does | Values |
|---|---|---|
| ColoredNames is on | Off: every name has the game's own colour again; what players have is kept. | On or off |
| Colour names in chat | Only the game's own chat line; another chat mod's format is left as it is. | On or off |
| Colour the name over players' heads | Everyone near sees it. | On or off |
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

#### Prefixes

A prefix like [VIP] in front of the name, in chat and over the head. Players pick theirs in the Prefixes tab of /names. Give one with /names admin give <player> prefix:<name> <days>. A rank gets one with colorednames.prefix.<name in lower case, no spaces>, or all with colorednames.prefix.*.

| Setting | What it does | Values |
|---|---|---|
| Prefixes are on | Off: no prefixes anywhere; what players have is kept. | On or off |
| Frame around prefixes | For every prefix, in chat and over the head. | [VIP], «VIP», {VIP}, (VIP), <VIP>, \|VIP\|, ¤VIP¤, ×VIP×, VIP |
| Prefix over the head too | The name over the head starts with it, in the name's colour. | On or off |
| Prefix on its own line | Over the head: [VIP] in its own colour above the name. Off: in front of the name, in the name's colour. | On or off |
| Height of the prefix line | Blocks over the feet. Raise it if the line covers the name. | 1.5 to 4 |
| Their own prefix | Players type their own prefix and pick its colour. Permission colorednames.prefix.custom, or bought, or a reward (prefix:custom). | Off, Permission, bought or reward, Everyone |
| Price for an own prefix | Unlocks it; changing the text or colour later is free. 0: not for sale. | 0 to 100000000 |
| Days an own prefix lasts | 0: for good. | 0 to 3650 |
| Longest own prefix | Letters. The words not allowed in nicknames, and the prefixes in the table below, are refused (except for staff). | 1 to 16 |
| Prefixes | At most 16 letters, without brackets. Free: everyone may use it. Price 0: only as a rank's or a reward. Days: how long a bought prefix lasts, 0 for good. Fade to (a second colour it moves to) and Rainbow work in the Pro edition. | Text |

#### Name styles and chat colour

Bold or italic names in chat, and a colour for the player's chat text. Players pick them in the Style tab of /names.

| Setting | What it does | Values |
|---|---|---|
| Bold and italic names | With a permission: colorednames.styles, or bought, or a reward (/names admin give <player> styles <days>). | Off, Permission, bought or reward, Everyone |
| Price for name styles | Unlocks bold, italic and both. 0: not for sale. | 0 to 100000000 |
| Days name styles last | 0: for good. | 0 to 3650 |
| Chat text colour | The words players write, in a colour they pick. Permission colorednames.chatcolor, or bought, or a reward (chatcolor). | Off, Permission, bought or reward, Everyone |
| Price for a chat colour | 0: not for sale. The brightness and staff colour rules above apply too. | 0 to 100000000 |
| Days a chat colour lasts | 0: for good. | 0 to 3650 |

#### Nicknames

A name shown instead of the account name, in chat and over the head. Players set it in the Nickname tab of /names.

| Setting | What it does | Values |
|---|---|---|
| Nicknames | Permission colorednames.nick, or bought, or a reward (/names admin give <player> nick <days>). | Off, Permission, bought or reward, Everyone |
| Price for a nickname | Unlocks setting one; changing it later is free. 0: not for sale. | 0 to 100000000 |
| Days a nickname lasts | 0: for good. | 0 to 3650 |
| Shortest nickname | Letters. | 1 to 24 |
| Longest nickname | Letters. Only A-Z, 0-9, _ and single spaces. | 1 to 24 |
| A ~ in front of nicknames | ~Shadow instead of Shadow, so everyone knows it is not the account name. | On or off |
| Words not allowed in nicknames | Commas between. A nickname containing one is refused, except with colorednames.staff. Other players' names are always refused. | Text |

#### Card rarity

The frame of each card on /names comes from its price. Free is common; only as a rank's or a reward is legendary.

| Setting | What it does | Values |
|---|---|---|
| Rare from (price) | A blue frame. | 1 to 100000000 |
| Epic from (price) | A purple frame. | 1 to 100000000 |
| Legendary from (price) | A gold frame. | 1 to 100000000 |

#### Titles

A title after the name, like Steve · The Brave, in chat and over the head. Players pick theirs in the Titles tab of /names. Give one with /names admin give <player> title:<name> <days>, from any reward (Jobs, Quests, Pass). A rank gets one with colorednames.title.<name in lower case, no spaces>, or all with colorednames.title.*.

| Setting | What it does | Values |
|---|---|---|
| Titles are on | Off: no titles anywhere; what players have is kept. | On or off |
| Sign between name and title | In chat. Over the head the title has a line of its own. | Steve · Title, Steve - Title, Steve \| Title, Steve, Title, Steve » Title, Steve Title |
| Title over the head too | On a line of its own above the prefix (Hytale 0.8), or after the name. | On or off |
| Their own title | Players type their own title and pick its colour. Permission colorednames.title.custom, or bought, or a reward (title:custom). | Off, Permission, bought or reward, Everyone |
| Price for an own title | Unlocks it; changing the text or colour later is free. 0: not for sale. | 0 to 100000000 |
| Days an own title lasts | 0: for good. | 0 to 3650 |
| Longest own title | Letters. The words not allowed in nicknames, and the titles in the table below, are refused (except for staff). | 1 to 24 |
| Titles | At most 24 letters. Free: everyone may use it. Price 0: only as a rank's or a reward. Days: how long a bought title lasts, 0 for good. Fade to (a second colour it moves to) and Rainbow work in the Pro edition. | Text |

#### Join and leave

The lines when a player joins or leaves a world.

| Setting | What it does | Values |
|---|---|---|
| Join and leave lines in the player's look | [VIP] ~Stormy · The Brave has joined Default: their prefix, colour, nickname and title. Off: the game's own line. | On or off |

#### Pro edition

Thank you for supporting ColoredNames.
