# Lottery

## For players

The lottery is a pot everyone buys into. Every ticket adds to the pot, one ticket is drawn when the round ends, and its
owner wins the pot (or the share the server chose).

### How to play

- Type **`/lottery`** (`/lotto`) to see the pot, the tickets sold, how many are yours and the time to the next drawing.
  The pot and the countdown can also show next to your money counter.
- Buy tickets with **`/lottery buy <amount>`**, or with the Buy buttons on the lottery's `/guide` page.
- The more tickets you hold, the better your chance: `/guide` shows yours in percent once you have tickets.

### Good to know

- Your tickets are kept if the server restarts. If you are offline when you win, the coins still go to your wallet.
- Some servers limit how many tickets one player may hold a round, or need a few different players for a drawing (with
  fewer, all tickets stay in for the next one).
- Server events never boost the lottery: the chance you see is the chance you get.
- It is a game of luck: buy only what you are happy to lose.

### Commands you use

| Command | What it does |
|---|---|
| `/lottery` (/lotto) | Buy lottery tickets and check status |
| `/lottery buy` | Buy lottery tickets |

### In the game: /guide

The same help is in game, in your language: type `/guide` and pick the page. This is what a player reads there on a test server (numbers are examples; your server's may differ).

#### Lottery


**How it works**

- Buy tickets for 100 copper each. Every 30 minutes one ticket is drawn, and its owner wins the whole pot. The more tickets you have, the better your chance.

**This round**

- Pot: 0 copper
- Tickets sold: 0. Yours: 0
- Drawing in: 29 minutes

**Good to know**

- Your tickets are kept if the server restarts. If you are offline when you win, the coins still go to your wallet.


## For admins

Everything below is for the server's owner and staff: every command with who may use it, and every setting in `/tempest`.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/lottery` (/lotto) | Everyone | Buy lottery tickets and check status |
| `/lottery buy` | Everyone | Buy lottery tickets |


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### Lottery

`/tempest` → Lottery. Who can change it: `tempest.admin` or `tempest.admin.lottery`.

Players buy tickets; every drawing one ticket wins the pot.

| Setting | What it does | Values |
|---|---|---|
| Lottery open | Off: no tickets on sale. Tickets already bought are still drawn. | On or off |

#### Tickets

| Setting | What it does | Values |
|---|---|---|
| Ticket price | What one lottery ticket costs. All of it goes into the pot; the winner gets the share of the pot set below. | 1 to 1000000000 |
| Most in one purchase | The most tickets a player can buy at once. Use "Most per player" below to limit a whole round. | 1 to 1000000 |
| Most per player | In one round. 0 = no limit. | 0 to 1000000 |

#### Drawings

| Setting | What it does | Values |
|---|---|---|
| Time between drawings (seconds) | How often a winner is drawn. 3600 is every hour, 86400 every day. | 5 to 604800 |
| Fewest players | With fewer, the tickets wait for the next drawing. | 1 to 1000 |

#### Prize

| Setting | What it does | Values |
|---|---|---|
| Winner's share (%) | The rest leaves the game. | 0 to 100 |
| Starting pot | Put in by the server at the start of every round. | 0 to 1000000000 |

#### Announcements

| Setting | What it does | Values |
|---|---|---|
| Announce ticket sales | "Steve bought 3 tickets. The pot is now ..." | On or off |
| Announce the winner | Off: only the winner is told. | On or off |
| Warn before a drawing | On: everyone gets a chat line with the pot and the time left, shortly before the drawing. Only when someone has a ticket. | On or off |
| Warn how long before (seconds) | How long before the drawing the warning comes. It is skipped when the drawings are too close together for it. | 5 to 86400 |
| Pot under the coin counter | With the time left to the drawing. | On or off |
| Chat tag | Tag | Text |
| Colour | The colour of the lottery's tag word in front of its chat messages. | A colour |
