# Coinflip

## Start in 3 steps

1. **Get the files.** Download Tempest Coinflip, Tempest Core and Tempest Economy (or your own money plugin). All of it is free. Put the files in the `mods` folder of your server.
2. **Start your server** and join it.
3. **Type `/coinflip`.** Make the first room and wait for somebody to join.

Never done this before? [Your first server, step by step](first-server.html) shows every click.

## See how it works

These are the real menus. **Click a number** in a picture, or a line below it, to see what belongs together. Click a picture to make it bigger.

### Heads or tails?

Two players, one coin. One of you makes a room and picks a side, the other joins, and the coin spins on both screens. The winner gets all the coins.

<div class="shot"><img src="assets/guide/coinflip_result-3ae3597b.webp" width="1500" height="1034" alt="Heads or tails?" loading="lazy"></div>

1. Type /coinflip
2. Make a room, or join an open one
3. Watch the coin and see who wins

### Three steps, three seconds

Everybody knows this game, so there is nothing to explain to your players.

<div class="pcards"><div class="pcard"><div class="shot"><img src="assets/guide/coinflip_create-0af6eb7e.webp" width="900" height="851" alt="Make a room" loading="lazy"></div><b>1. Make a room</b><span>Choose how many coins you play for, and pick Heads or Tails.</span></div><div class="pcard"><div class="shot"><img src="assets/guide/coinflip_flip-973a5507.webp" width="900" height="1070" alt="Someone joins" loading="lazy"></div><b>2. Someone joins</b><span>The coin spins for about three seconds, on both screens at the same time.</span></div><div class="pcard"><div class="shot"><img src="assets/guide/coinflip_result-3b0fd154.webp" width="900" height="859" alt="The winner lights up" loading="lazy"></div><b>3. The winner lights up</b><span>The coins are paid right away. One click plays again for the same amount.</span></div></div>

### Every open room in one list

This page opens with /coinflip. You see at once who is waiting for somebody to play with.

<div class="tour"><div class="shot"><img src="assets/guide/coinflip_rooms-dc67e2f7.webp" width="1500" height="1034" alt="Every open room in one list" loading="lazy"><button class="spot" type="button" style="left:97.0%;top:32.0%" data-n="1" aria-label="Join with one click">1</button><button class="spot" type="button" style="left:3.0%;top:72.0%" data-n="2" aria-label="The last flips">2</button></div><ol><li data-n="1"><b>Join with one click</b> You see who made the room, how many coins it is about, and which side is yours.</li><li data-n="2"><b>The last flips</b> See who won against whom, and for how much.</li><li data-n="3"><b>Your coins are safe</b> The server keeps them until somebody joins. After a crash or restart you get them back.</li><li data-n="4"><b>You can check it</b> Each flip is fixed before anyone joins and can be checked afterwards. /guide shows how.</li></ol></div>

### Make a room in seconds

Everything is on one page, and you read what can happen before you press the button.

<div class="tour"><div class="shot"><img src="assets/guide/coinflip_create-2d099c8d.webp" width="1500" height="1034" alt="Make a room in seconds" loading="lazy"><button class="spot" type="button" style="left:97.0%;top:30.0%" data-n="1" aria-label="Any amount">1</button><button class="spot" type="button" style="left:97.0%;top:46.0%" data-n="2" aria-label="Heads or tails">2</button><button class="spot" type="button" style="left:3.0%;top:68.0%" data-n="3" aria-label="No surprises">3</button></div><ol><li data-n="1"><b>Any amount</b> Type a number, or press Min, Half, Double or Max.</li><li data-n="2"><b>Heads or tails</b> Click the side you believe in. Both sides win exactly as often.</li><li data-n="3"><b>No surprises</b> One sentence tells you what you put in and what you get if you win.</li><li data-n="4"><b>A daily limit</b> Owners can set how much a player may bet in a day, so nobody loses too much.</li></ol></div>

## Everything it can do

The simplest game there is, made so that nobody has to trust anybody.

<div class="tiles"><div class="tile"><b>Rooms</b><span>See who is waiting, for how much, and which side is left.</span></div><div class="tile"><b>Join with one click</b><span>Then the coin spins on both screens, for about three seconds.</span></div><div class="tile"><b>Watch others</b><span>You can also just look at a flip of two other players.</span></div><div class="tile"><b>Each flip can be checked</b><span>It is fixed before somebody joins, and anybody can check it.</span></div><div class="tile"><b>Your coins are safe</b><span>The server keeps them. You get them back if nobody joins.</span></div><div class="tile"><b>Nothing is lost</b><span>After a restart or a crash the coins come back or are paid out.</span></div><div class="tile"><b>Play again</b><span>One click makes the next room with the same amount.</span></div><div class="tile"><b>Your numbers</b><span>Wins, losses and profit, and your last flips.</span></div><div class="tile"><b>A top list</b><span>Who has won the most on your server?</span></div><div class="tile"><b>Limits</b><span>The smallest and the largest amount, and one daily limit for all games.</span></div><div class="tile"><b>No fee</b><span>It costs nothing, but you can set a fee if you want one.</span></div><div class="tile"><b>Play money only</b><span>You cannot buy or cash out anything.</span></div></div>


## For players

Coinflip is heads or tails against another player: both put in the same stake, the coin flips, and the winner takes
the pot.

### How to play

- Type **`/coinflip`** (`/cf`) to see the open rooms. Join one to play against its owner, or watch a flip.
- To make your own room, pick a stake and a side: `/cf create <amount> [heads|tails]`. Your stake is held while the
  room is open. When someone joins with the same stake, the coin flips.
- A room nobody joins closes after a while and your stake comes back; `/coinflip cancel` closes your rooms at once.

### Fair, and you can check it

- Every room has a secret seed from the start. Its fingerprint (SHA-256) is shown while the room is open, so it cannot
  be changed later. After the flip the seed is shown, and anyone can work out the result again (`/guide`, Coinflip,
  explains how).
- If the server restarts, open rooms close and their stakes come back. A coin already in the air is paid out.

### Good to know

- Some servers keep a small share of each pot (a house fee), so the winner gets a little less than both stakes.
- Your wins, losses and profit are on the Coinflip page of `/guide`.
- It is a game of luck: stake only what you are happy to lose.

### Commands you use

| Command | What it does |
|---|---|
| `/coinflip` (/cf) | Open the coinflip rooms |
| `/coinflip cancel` | Close your open rooms and get your stakes back |
| `/coinflip create` | Open a room with a stake |
| `/coinflip join` | Join a player's room |
| `/coinflip list` | List the open rooms in chat |

### In the game: /guide

The same help is in game, in your language: type `/guide` and pick the page. This is what a player reads there on a test server (numbers are examples; your server's may differ).

#### Coinflip


**How it works**

- Make a room: pick a stake and a side, heads or tails. Your stake is held while the room is open.
- Another player joins with the same stake on the other side. The coin flips, and the winner takes the pot.
- Stakes from 10 copper to 1,000,000 copper.
- A room nobody joins closes after 30 min and the stake comes back.
- If the server restarts, open rooms close and their stakes come back. A coin already in the air is paid out.

**Provably fair**

- Every room has a secret seed from the start. Its SHA-256 is shown while the room is open, so it cannot be changed later.
- After the flip the seed is shown. The roll is the first 13 hex digits of SHA-256(seed:room id) divided by 16^13; under 0.5 is heads.

**You**

- Won 1, lost 2. Profit: +850 copper (staked 2,150 copper in all).


## For admins

Everything below is for the server's owner and staff: every command with who may use it, and every setting in `/tempest`.

In `/guide`, admins also read:

**Coinflip**

- Won 2, lost 1. Profit: -850 copper (staked 2,150 copper in all).

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/coinflip` (/cf) | Everyone | Open the coinflip rooms |
| `/coinflip cancel` | Everyone | Close your open rooms and get your stakes back |
| `/coinflip create` | Everyone | Open a room with a stake |
| `/coinflip join` | Everyone | Join a player's room |
| `/coinflip list` | Everyone | List the open rooms in chat |


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### Coinflip

`/tempest` → Coinflip. Who can change it: `tempest.admin` or `tempest.admin.coinflip`.

Players stake coins on heads or tails; another player matches the stake and the coin decides. To stop players losing too much in a day, set Daily limit for games in the General tab.

| Setting | What it does | Values |
|---|---|---|
| Coinflip is open | Off: no new rooms and no joining. Open rooms can still be cancelled. | On or off |

#### Stakes

| Setting | What it does | Values |
|---|---|---|
| Smallest stake | The least a player can bet when they open or join a coinflip room. | 1 to 1000000000 |
| Largest stake | 0 = no limit. | 0 to 1000000000000 |
| Open rooms per player | How many rooms one player can have waiting for an opponent at the same time. | 1 to 20 |
| Rooms close after (minutes) | A room nobody joins closes and its stake goes back. 0 = never. | 0 to 1440 |
| House fee (%) | Kept from the pot; it leaves the game. | 0 to 50 |

#### The flip

| Setting | What it does | Values |
|---|---|---|
| Flip time (seconds) | How long the coin spins; the winner is paid when it lands. | 1 to 10 |
| Show the flip to the room's maker | Opens the flip for them when someone joins, unless another page is open. | On or off |
| Sounds | On: ticks while the coin spins, and a win sound for the winner. | On or off |
| Pictures in empty lists | A painted picture on /cf when there are no rooms. Off: only the text. | On or off |

#### Announcements

| Setting | What it does | Values |
|---|---|---|
| Tell everyone about new rooms | On: a chat line to everyone when a player opens a room, with the stake. At most one per player every 30 seconds, so chat cannot be flooded. | On or off |
| Tell everyone about flips from (pot) | Also sent to Discord. 0 = never. | 0 to 1000000000000 |
| Chat tag | Tag | Text |
| Colour | The colour of the coinflip's tag word in front of its chat messages. | A colour |
