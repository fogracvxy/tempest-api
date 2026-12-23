# Lottery

## Start in 3 steps

1. **Get the files.** Download Tempest Lottery, Tempest Core and Tempest Economy (or your own money plugin). All of it is free. Put the files in the `mods` folder of your server.
2. **Start your server** and join it.
3. **Type `/lottery`.** See the pot. Players buy with /lottery buy 5.

Never done this before? [Your first server, step by step](first-server.html) shows every click.

## See how it works

These are the real menus. **Click a number** in a picture, or a line below it, to see what belongs together. Click a picture to make it bigger.

### A lottery that draws by itself.

Everyone buys tickets and the pot grows. When the time is up, one ticket wins, and the whole server hears about it. You never have to start a draw yourself.

<div class="shot"><img src="assets/guide/casino_37-85eb2238.webp" width="1500" height="890" alt="A lottery that draws by itself." loading="lazy"></div>

1. Players type /lottery buy 5
2. The pot grows with every ticket
3. The timer ends and one ticket wins

### Set it once, then forget it

Decide a few things once. From then on the lottery runs by itself, day and night.

<div class="tour"><div class="shot"><img src="assets/guide/casino_37-85eb2238.webp" width="1500" height="890" alt="Set it once, then forget it" loading="lazy"></div><ol><li data-n="1"><b>Ticket price and time</b> Say what a ticket costs, and how often there is a draw: every hour or every evening.</li><li data-n="2"><b>A starting pot</b> Put some coins in the pot yourself, so already the first ticket is worth buying.</li><li data-n="3"><b>Fewest players</b> You can say how many people must buy a ticket before there is a draw, so nobody plays alone.</li><li data-n="4"><b>Won while away?</b> The winner gets the money anyway, and reads the good news when they join again.</li></ol></div>

### One round, step by step

An example with ten players. You choose the numbers, so your lottery can be smaller or much bigger.

1. **A round begins** It starts by itself. Everybody sees the pot and the time left beside their money.
2. **Players buy tickets** More tickets mean a better chance. Every ticket makes the pot bigger for all.
3. **The time runs out** You do not have to be there. The server picks one ticket.
4. **One player wins** The coins are in their wallet at once, also when they are offline.
5. **Everybody hears it** The name and the prize are told to the whole server, and to Discord if you like.
6. **It starts again** The next round begins, and players talk about who wins next.

## Everything it can do

A small plugin that gives the whole server something to wait for.

<div class="tiles"><div class="tile"><b>It draws by itself</b><span>You set how often. It also goes on after a restart.</span></div><div class="tile"><b>The pot grows</b><span>Each ticket adds to it. You can put something in at the start.</span></div><div class="tile"><b>Everybody sees it</b><span>The pot and the countdown stand beside the money on the screen.</span></div><div class="tile"><b>Easy for players</b><span>They type /lottery buy 5, or click in the help.</span></div><div class="tile"><b>You choose the share</b><span>Give the winner all of it, or keep a part out of the game.</span></div><div class="tile"><b>Limits</b><span>How many tickets one player may buy in a round.</span></div><div class="tile"><b>Enough players</b><span>Say how many must take part before there is a draw.</span></div><div class="tile"><b>A daily limit</b><span>One limit for slots, lottery and coinflip together.</span></div><div class="tile"><b>Won while away</b><span>The coins are paid, and the player reads it at the next join.</span></div><div class="tile"><b>News</b><span>The winner is told to the server, and to your Discord if you like.</span></div><div class="tile"><b>Never boosted</b><span>Events change a lot on your server, but never the chances here.</span></div><div class="tile"><b>Play money only</b><span>Nobody can buy a ticket for real money in it.</span></div></div>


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

Players buy tickets; every drawing one ticket wins the pot. To stop players losing too much in a day, set Daily limit for games in the General tab.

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
| Fewest players | With fewer, the tickets wait for the next drawing. 2 is a good value. With 1, a player who is alone only wins their own coins back, with the starting pot on top. | 1 to 1000 |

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
