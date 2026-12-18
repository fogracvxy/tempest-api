# Quests

Quests, achievements, ranks, the daily sweep and server quests.

## For players

Quests give you goals and pay you for them: mine this, defeat that, sell, craft, explore. Achievements are the long
goals of all your time on the server.

### How to start

- Type **`/quests`** and pick quests from the **quest board**. You can do a few at a time (3 on most servers).
- Play as usual: progress counts by itself, and the bars show how far you are. When you finish, the reward goes
  straight to you. Your first quest also shows under your money counter.
- **`/achievements`** lists every achievement and how close you are. They count by themselves, pay once, and some stay
  secret until you find them.

### How to earn more

- **Daily and weekly quests** come back when they reset, so you can earn them again.
- **The featured quest** of the day pays more.
- **The daily sweep**: finish a few daily quests in one day for a bonus, bigger for every day in a row.
- **Quest points and ranks**: every finished quest and achievement gives quest points. Your rank grows from Wanderer to
  Legend, and higher ranks earn more from quests.
- **Server quests** count everyone's progress together. When the target is reached, everyone who helped enough is paid,
  and the top helper gets more.

### Tips

- Take quests that match what you already do (a miner takes mining quests): they finish while you work.
- Quests also give battle pass XP and party renown on servers with [Pass](guide-pass.html) and
  [Claims](guide-claims.html).

### Commands you use

| Command | What it does |
|---|---|
| `/achievements` (/achievement, /ach) | Your achievements and how close you are |
| `/quests` (/quest) | Your quests and the quest board |

### In the game: /guide

The same help is in game, in your language: type `/guide` and pick the page. This is what a player reads there on a test server (numbers are examples; your server's may differ).

#### Quests and achievements


**Achievements**

- Goals for the whole time you play, like mining 100 ores or hitting the jackpot. They count by themselves, and each pays a reward once. Some are secret until you find them.

**Quests**

- Pick quests from the quest board in /quests: you can do 3 at a time. Daily and weekly quests come back when they reset, so you can earn them again.

**Quest journal**

- Every finished quest and achievement gives quest points: your rank grows from Wanderer to Legend, and higher ranks earn more from quests. Finish 3 daily quests in a day for the daily sweep bonus, bigger for every day in a row. The featured quest of the day pays more.

**Server quests**

- Server quests count everyone's progress together. When the target is reached, everyone who helped enough is paid, and the top helper gets more.

**Progress**

- The bars show how far along you are. When you finish, the reward goes straight into your wallet. Your first quest also shows under your coin counter.


## For admins

Everything below is for the server's owner and staff: every command with who may use it, and every setting in `/tempest`.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/achievements` (/achievement, /ach) | Everyone | Your achievements and how close you are |
| `/quests` (/quest) | Everyone | Your quests and the quest board |
| `/questtrigger` | `quests.admin` | Count a custom quest trigger for a player |


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### Quests

`/tempest` → Quests. Who can change it: `tempest.admin` or `tempest.admin.quests`.

#### Making achievements and quests

Open /quests and use the Edit (admin) tab. Admins need the permission quests.admin.

| Setting | What it does | Values |
|---|---|---|
| Quests and achievements are on | Off: nothing counts and players cannot open /quests. Their progress is kept. Admins can still edit. | On or off |
| Players choose their quests | From the quest board. Off: every quest counts at once. | On or off |
| Most quests at once | While players choose their quests. | 1 to 50 |
| Play time only while moving | Standing still (AFK) does not count towards play time goals. | On or off |

#### Quest journal

Ranks, the daily sweep, the featured quest and server quests: what brings players back each day.

| Setting | What it does | Values |
|---|---|---|
| Quest points and ranks | Every finished goal gives points; Wanderer, Adventurer, Pathfinder, Hero, Champion and Legend. A new rank is told to everyone. | On or off |
| Ranks raise quest rewards | From +2% for Adventurers to +10% for Legends. | On or off |
| Painted icons | On: each rank shows a painted badge on /quests (a notice board for Wanderers up to a trophy for Legends), and the featured quest a sealed scroll; an empty notice board when there are no quests. Quests keep their own items. Off: items everywhere. | On or off |
| Daily sweep: daily quests to finish | Finish this many of the day's daily quests for a bonus. 0 = off. | 0 to 20 |
| Daily sweep bonus | Extra money once a day for a player who finishes enough of that day's daily quests (the number is set above). 0: no sweep bonus. | 0 to 1000000000 |
| Streak: more each day in a row (%) | The sweep bonus grows for each day in a row a player earns it. 10: day 2 pays 10% more, day 3 20% more, and so on. | 0 to 500 |
| Streak grows for (days) | After this many days in a row the sweep bonus stops growing and stays at its highest. | 1 to 60 |
| Featured quest pays (times) | One daily quest a day, the same for everyone. 1 = no featured quest. | 1 to 10 |
| Server quests: top helper gets more (%) | When the server finishes a server quest together, the player who did the most gets this much more than the others. | 0 to 1000 |
| Server quests: least share to be paid (%) | Of the target. Players who did less are thanked but not paid, so nobody earns by doing one thing. | 0 to 100 |

#### Achievements

| Setting | What it does | Values |
|---|---|---|
| Announce unlocks to everyone | Each goal can override this in the editor. Secret goals stay secret. | On or off |

#### On screen

| Setting | What it does | Values |
|---|---|---|
| Big title when something is done | "QUEST COMPLETE" or "ACHIEVEMENT UNLOCKED". | On or off |
| Pop-up with the icon | A small notice at the side of the screen when something is done. | On or off |
| Sounds | A short jingle when something is done, and coins when it pays. | On or off |
| Quest under the coin counter | The player's first quest and how far along it is. | On or off |
| Chat tag | Tag | Text |
| Colour | The colour of the quests' tag word in front of their chat messages. | A colour |

#### Free edition

The Pro edition adds: any number of achievements and quests, a daily rotation: a few daily quests a day, picked from all of yours.
