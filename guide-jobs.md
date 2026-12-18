# Jobs

Paid work with job levels, and the crew: workers who gather while players are offline.

## For players

Jobs pay you for what you already do in the world: mining ores, cutting trees, harvesting crops, hunting, crafting,
building, exploring and fishing. Each job has its own level, and the higher it is, the more it pays.

### How to start

- Type **`/jobs`**: every job, what it pays for, your level in it, and a button to take it. Or type `/jobs join miner`.
- You hold one job at first; some servers give more job slots, with ranks or as the town grows.
- Then just play. Each pay shows on a bar under your money counter (job, level, XP), and the money arrives every few
  seconds in one line, without chat spam. `/jobs info` shows your jobs and what they paid today.

### The jobs

- **Miner**: ores, more with a better pickaxe and deep underground.
- **Woodcutter**: tree trunks; cutting a tree's last log pays a bonus for the whole tree.
- **Farmer**: ripe crops.
- **Hunter**: creatures, paid by how strong they are.
- **Crafter**: crafting gear and supplies.
- **Builder**: blocks you place that stay standing for a few minutes.
- **Explorer**: zones and places you discover for the first time.
- **Angler**: fish, treasure and monsters from the water, more for rarer fish (with a fishing mod). The first fish of
  each kind pays double.

Your server may have changed these or added its own jobs; `/jobs` shows what it has.

### Earning more

- **Levels**: every level pays a little more (up to double on most servers), and level milestones can give rewards.
- **Streaks**: doing the same work quickly, one action after another, builds a streak for extra pay (you hear it
  rise).
- **Rested bonus**: time away from a job builds up bonus XP for when you come back.
- **Titles**: your level earns you a title, such as "Master Miner".
- **Boosts**: server events, rush hours and boosters can raise job pay for a while; work that brings in what server
  orders want pays extra.
- On some servers also: **daily work orders** (`/jobs orders`), **skills** to learn with points from your levels
  (`/jobs skills`, `/jobs learn`), and **prestige** at the top level for a lasting bonus (`/jobs prestige`).

### Your crew

**`/jobs crew`** hires a worker for a job you have (the first one is free). It gathers that job's items into its crate,
**also while you are offline**, until its hours are over or the crate is full. When you come back, a "While you were
away" page shows what it brought: **Collect all** or **Sell all** in one click. Read more in
[The Jobs crew](crew.html).

### Fair play

Blocks players placed never pay when broken, creative mode never earns, and killing creatures in one spot again and
again pays less and less. Some servers also cap how much a job pays in an hour.

### Commands you use

| Command | What it does |
|---|---|
| `/jobs` | Jobs: the jobs, your levels, and how to take one |
| `/jobs crew` | Your crew: workers who gather while you are away |
| `/jobs info` | Your jobs and what they paid today |
| `/jobs join` | Take a job |
| `/jobs learn` | Learn one rank of a job skill |
| `/jobs leave` | Leave a job |
| `/jobs orders` | Today's work orders |
| `/jobs prestige` | Start a job at its top level again at level 1, for a lasting bonus |
| `/jobs skills` | A job's skills, ranks and points |

### In the game: /guide

The same help is in game, in your language: type `/guide` and pick the page. This is what a player reads there on a test server (numbers are examples; your server's may differ).

#### Jobs

- Take a job and get paid for your work: mining ores, cutting trees, harvesting crops, hunting mobs.
- Each job has its own level: the higher it is, the more it pays. /jobs join miner takes one.


## For admins

Everything below is for the server's owner and staff: every command with who may use it, and every setting in `/tempest`.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/jobs` | Everyone | Jobs: the jobs, your levels, and how to take one |
| `/jobs crew` | Everyone | Your crew: workers who gather while you are away |
| `/jobs info` | Everyone | Your jobs and what they paid today |
| `/jobs join` | Everyone | Take a job |
| `/jobs learn` | Everyone | Learn one rank of a job skill |
| `/jobs leave` | Everyone | Leave a job |
| `/jobs orders` | Everyone | Today's work orders |
| `/jobs prestige` | Everyone | Start a job at its top level again at level 1, for a lasting bonus |
| `/jobs report` | Everyone | What jobs paid (admins) |
| `/jobs rush` | Everyone | Start a rush hour now (admins) |
| `/jobs skills` | Everyone | A job's skills, ranks and points |


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### Jobs

`/tempest` → Jobs. Who can change it: `tempest.admin` or `tempest.admin.jobs`.

Players take jobs with /jobs join and are paid for their work, more at higher job levels. What each job pays for is edited on the /jobs page (EDIT tab, for admins).

| Setting | What it does | Values |
|---|---|---|
| Jobs is on | Off: no job pays The main switch. Off: no job pays money or XP and /jobs says jobs are off. Levels, skills and everything players earned are kept for when it is on again. | On or off |
| Server style | Sets the main numbers at once: pay scale, XP base, the most a player earns an hour, jobs a player holds, minutes before taking a job again, keeping the level when leaving, and the streak's most. Change any of them after; the style then shows Custom. | Casual: fast levels, more pay, 2 jobs, Balanced: the defaults, Hardcore: slow levels, less pay, levels lost on leaving, Custom: your own numbers |

#### Holding jobs

Players with tempest.jobs.slots.2 (up to .10) hold more.

| Setting | What it does | Values |
|---|---|---|
| Jobs a player holds | How many jobs one player can have at the same time. Players with the permission tempest.jobs.slots.2 (up to .10) can hold that many instead. When all are taken, the /jobs page offers to swap their lowest-level job for the new one. | 1 to 10 |
| Keep the level when leaving | On: a player who leaves a job keeps its level and XP, and has them back when they take it again. Off: leaving starts that job over at level 1. | On or off |
| Minutes before taking a job again | After leaving a job, a player waits this long before taking the same job again. Stops players hopping between jobs for the best pay. 0 lets them take it back at once. | 0 to 43200 |

#### Levels

Job XP for the next level is base x level ^ power.

| Setting | What it does | Values |
|---|---|---|
| Highest job level | No job goes above this level. With Tempest Town, the guild hall setting below can hold levels lower until the town builds it. | 1 to 1000 |
| XP base | The job XP the first levels need. Each level needs base x level ^ power: with 100 and power 1.5, level 10 needs about 3,160 XP. Higher means slower levels. | 1 to 1000000 |
| XP power | 1 is the same XP every level; 1.5 grows How much more XP each level needs than the one before. 1: every level needs the same. 1.5: higher levels take much longer. Changing it does not take levels away; players keep their level and XP. | 1 to 3 |
| More pay per level (%) | Level 50 at 2% pays double Each job level adds this much to the job's pay. At 2%, level 10 pays 20% more and level 50 pays double. 0: pay stays the same at every level. | 0 to 100 |

#### Paying

Earnings are added up and paid together, held to the caps.

| Setting | What it does | Values |
|---|---|---|
| Pay every (seconds) | Job pay is added up and paid in one go every so many seconds, so the wallet log is not flooded with one line per block. The hourly caps are checked on each payment. | 1 to 60 |
| Most a player earns an hour | 0 is no limit A cap on job money for one player in one hour (all jobs together). Work past it still gives XP but no money until the next hour. Stops farms and bots from flooding the economy. 0: no cap. | 0 to 1000000000 |
| Most the server pays an hour | All players together; 0 is no limit A cap on job money for all players together in one hour. When it is reached, jobs pay XP only until the next hour. 0: no cap. | 0 to 1000000000 |
| Town bonus (%) | With Tempest Town, once an unlock gives jobs:town_bonus With Tempest Town: once the town opens the unlock jobs:town_bonus, all job pay rises by this much for everyone. Without Tempest Town it does nothing. | 0 to 1000 |
| Pay scale | All job pay times this: 0.5 halves it, 2 doubles it Every amount of job money times this number: work pay, level money, orders, milestones, the journal and reset prices. 0.5 halves them, 2 doubles them. The easiest way to fit Jobs to your economy. | 0.01 to 100 |
| Highest level without the guild hall | 0 is no such limit; a town unlock (jobs:guild_hall) lifts it With Tempest Town: jobs stop at this level until the town builds the guild hall (unlock jobs:guild_hall). 0: no such limit. | 0 to 1000 |

#### Telling players

| Setting | What it does | Values |
|---|---|---|
| Tell level-ups | On: a chat line ("Miner level 12!") when a job level goes up. The sound is set on its own below. | On or off |
| A chat line for each payment | Off: the money counter shows it On: players get a chat line each time jobs pay. Off: only the money counter on the screen shows it, which keeps chat clean. | On or off |
| Job XP bar while working | A bar under the money counter for a few seconds after each payment A small bar under the money counter for a few seconds after each payment: the job, its level and how far to the next one, with notes like a streak or a second drop. | On or off |
| Job XP bar: seconds shown | How long the job's XP bar stays under the money counter after the last bit of work. | 1 to 60 |
| Level-up sound | The sound a player hears when a job levels up. Pick none for silence. | SFX_Discovery_Z1_Short, None |
| Levels told to everyone | A chat line for everyone when a player reaches one of these job levels ("Steve reached Miner level 25!"). Commas between. Empty: never. | Text |
| Show the server's other Tempest plugins on /jobs | On: the jobs page tells players what else they can spend their pay on and do here (/shop, /crates, /quests...), only plugins this server has. | On or off |
| Pictures in empty lists | On: a painted notice board on /jobs when no job is open. Off: only the text. | On or off |

#### Saving

| Setting | What it does | Values |
|---|---|---|
| Save every (seconds) | How often players' jobs are written to disk (or the database). A crash loses at most this much job XP. Only players whose jobs changed are written. | 5 to 120 |

#### Works with

Jobs also works with Tempest Shop (spend job pay), Tempest Crates (job boosters as prizes), Tempest Quests (job goals), Tempest Pass (Pass XP for job levels), Tempest Contracts (wanted items pay more), Tempest Town (jobs and bonuses unlocked by buildings), Tempest Events (job goals and pay boosts), Tempest Holograms (job top lists).


### Jobs bonuses

`/tempest` → Jobs bonuses. Who can change it: `tempest.admin` or `tempest.admin.jobsbonuses`.

#### Bonuses

Streaks, felled trees and what the server's contracts want pay more.

| Setting | What it does | Values |
|---|---|---|
| Streak: seconds between blocks | 0 is no streaks Breaking blocks one after another without a longer break than this builds a streak that pays more and more (up to the streak's most). 0: no streaks. | 0 to 60 |
| Streak: more per block (%) | Each block mined or chopped within the streak time of the last one adds this much to its pay, so steady work pays more. Example: 5% makes the 4th block in a row pay 15% more. | 0 to 100 |
| Streak: the most (%) | A streak never adds more than this, however long it runs. | 0 to 500 |
| Streak sound | On: a chime that rises with each block of a streak, so players hear it building. | On or off |
| Streak sound | Plays higher with each block The sound played with each block of a streak, a little higher each time. A sound id from the game; empty: no sound. | SFX_Crystal_Hit, None |
| Tool tiers, worst first | Each tier above the first adds a job's tool bonus once Material names, worst first: wood, stone, iron... A tool of a better tier pays more, by each job's tool bonus once for every tier above the first. | Text |
| Logs that fall with the tree pay (%) | Cutting a trunk drops the logs above it. A woodcutter is paid this much of a log's pay for each of them. 100: as if cut one by one; 0: only the logs cut by hand pay. | 0 to 100 |
| Felled tree: more per log (%) | Cutting a whole tree (its last log) pays this much more of what its logs paid, for each log. Example: 2.5% on a 20-log tree adds 50%. | 0 to 100 |
| Felled tree: the most (%) | 0 is no tree bonus Cutting a whole tree pays a bonus when its last log falls: more for bigger trees, up to this much. 0: no tree bonus. | 0 to 500 |
| Felled tree: blocks around a log | How far sideways from a cut log the rest of the tree is looked for. Larger finds wide trees, but can join two trees standing close together. | 1 to 8 |
| Felled tree: blocks above a log | How far up from a cut log the rest of the tree is looked for. Raise it for very tall trees. | 4 to 64 |
| Wanted by contracts (%) | With Tempest Contracts: work bringing in an item on the board pays this much more With Tempest Contracts: work that brings in an item wanted on the contract board pays this much more, so players fill contracts by working. | 0 to 1000 |
| Builder: minutes a block must stand | A builder is paid for a block only when it is still standing this many minutes after it was placed, so placing and breaking blocks over and over pays nothing. | 1 to 120 |
| Angler: a new kind of fish (%) | Extra pay for the first fish of each kind a player catches (mods with a fish journal); 0 is off With a fishing mod that keeps a fish journal (Cozy Tales: Fishing, Anglers' Almanac): the first fish of each kind a player catches pays this much more. 100 pays double. 0: off. | 0 to 1000 |
| Angler: a perfect reel (%) | Anglers' Almanac: extra pay for a fish reeled in perfectly; 0 is off Anglers' Almanac scores how well each fish was reeled in. A perfect reel pays an Angler this much more. Shown only while Anglers' Almanac runs. 0: off. | 0 to 1000 |
| Angler: a great reel (%) | Anglers' Almanac: extra pay for a great reel; 0 is off Anglers' Almanac: a great reel (just below perfect) pays an Angler this much more. 0: off. | 0 to 1000 |
| Angler: per 10 cm of fish (%) | Cozy Tales: Fishing: bigger fish pay more, at most double; 0 is off Cozy Tales: Fishing gives each fish a size. Every 10 cm pays this much more, at most double: at 5%, a 60 cm fish pays 30% more. Shown only while Cozy Tales runs. 0: off. | 0 to 100 |

#### Mob farms

Many kills of one kind of mob in one spot pay less and less.

| Setting | What it does | Values |
|---|---|---|
| Minutes counted | Mob farms: kills of one kind of mob in one spot are counted over this many minutes. Older kills are forgotten. | 1 to 240 |
| Kills that pay in full | Mob farms: this many kills of one kind of mob in one spot pay in full; after that, each kill pays less. | 1 to 10000 |
| Size of a spot (blocks) | Mob farms: kills this close together count as one spot. A farm usually kills in a small area; normal hunting moves around. | 4 to 256 |
| Each kill after pays less (%) | Mob farms: after the kills that pay in full, each further kill in the same spot pays this much less than the one before. | 0 to 100 |
| Never under (%) | Mob farms: a kill never pays less than this share of its normal pay, however many there were. | 0 to 100 |
| Add a mob that never pays | Pick a creature from the list to add it to "Mobs that never pay": hunters get nothing for it. Use it for training dummies, pets or farm animals. | Add a mob... |
| Mobs that never pay | Parts of mob names, commas between: Chicken, Dummy Parts of creature names, with commas: Chicken, Dummy. A creature whose name has one of these pays hunters nothing. | Text |

#### Jobs on this server

Pay tables are edited on the /jobs page (EDIT tab).

| Setting | What it does | Values |
|---|---|---|
| Miner job | On: players can join the Miner job and are paid for its work. Off: players do not see it in /jobs, nobody can join it, and those who hold it are not paid for it until it is on again. | On or off |
| Woodcutter job | On: players can join the Woodcutter job and are paid for its work. Off: players do not see it in /jobs, nobody can join it, and those who hold it are not paid for it until it is on again. | On or off |
| Farmer job | On: players can join the Farmer job and are paid for its work. Off: players do not see it in /jobs, nobody can join it, and those who hold it are not paid for it until it is on again. | On or off |
| Hunter job | On: players can join the Hunter job and are paid for its work. Off: players do not see it in /jobs, nobody can join it, and those who hold it are not paid for it until it is on again. | On or off |
| Crafter job | On: players can join the Crafter job and are paid for its work. Off: players do not see it in /jobs, nobody can join it, and those who hold it are not paid for it until it is on again. | On or off |
| Builder job | On: players can join the Builder job and are paid for its work. Off: players do not see it in /jobs, nobody can join it, and those who hold it are not paid for it until it is on again. | On or off |
| Explorer job | On: players can join the Explorer job and are paid for its work. Off: players do not see it in /jobs, nobody can join it, and those who hold it are not paid for it until it is on again. | On or off |
| Angler job | On: players can join the Angler job and are paid for its work. Off: players do not see it in /jobs, nobody can join it, and those who hold it are not paid for it until it is on again. | On or off |


### Jobs extras

`/tempest` → Jobs extras. Who can change it: `tempest.admin` or `tempest.admin.jobsextras`.

#### Titles

A title for each band of job levels ("Master Miner" from level 40), on the jobs page, in placeholders ({jobs_title}) and in chat.

| Setting | What it does | Values |
|---|---|---|
| Job titles are on | Players get a title by job level (Master Miner): on /jobs, in chat and in {jobs_title}. Off: no titles anywhere. | On or off |
| Titles by level | From this job level, this title. The words novice, apprentice, journeyman, expert, master and grandmaster are translated for each player; others show as typed. Colour in chat: that title's own, like #E67E22; empty for the chat title's colour below. | Text |
| Title in front of chat lines | On: "[Master Miner] Steve: hi", the player's best job. Works with other chat mods: the title goes in front of their format. Off if your chat mod shows it already ({jobs_title}). | On or off |
| Chat title: how it looks | {title} is the title: [{title}]  <{title}>  {title} \| {title} is the title. [{title}] gives [Master Miner]; <{title}> gives <Master Miner>. | Text |
| Chat title: colour | A title with its own colour in the list above keeps it The colour of the title in chat. A title with its own colour in "Titles by level" keeps its own. | A colour |
| Chat title: with the job's name | On: Master Miner. Off: Master On: Master Miner. Off: Master. | On or off |
| Chat title: of which job | The player's best job (highest prestige, then level), or the job they worked last. | The player's best job, The job they worked last |

#### Rested bonus

Time away from work builds up extra job XP for the next work, like being rested in an MMO.

| Setting | What it does | Values |
|---|---|---|
| Rested bonus is on | Time away from work builds up extra job XP for the next work, like being rested in an MMO, so players who come back get a boost. | On or off |
| Rested: builds up per hour (% of a level) | 5: twenty hours away fill one level How fast rested XP builds up while a player is away. At 5%, twenty hours away fill one level. | 0 to 100 |
| Rested: the most (% of a level) | Rested XP never builds up past this much. | 0 to 1000 |
| Rested: more job XP while it lasts (%) | 100 doubles job XP until it is used up How much more job XP work gives while rested XP lasts. 100 doubles it. | 0 to 1000 |
| Rested: away at least (minutes) | Shorter breaks build up nothing Breaks shorter than this build up nothing. | 5 to 1440 |

#### Milestones

Rewards for the work a player has ever done in a job: 1,000 ores mined, 10,000 crops...

| Setting | What it does | Values |
|---|---|---|
| Milestones are on | Money for the work a player has ever done in a job: 1,000 ores, 10,000 crops... each once. | On or off |
| Milestones | At this much work done, this much money (times the pay scale). Counted for each job: blocks broken, crops harvested, mobs defeated, items crafted, blocks placed, places found. | Text |
| Milestones told to everyone from | 0: never; smaller ones only tell the player Milestones of this much work or more are told to everyone in chat; smaller ones only tell the player. 0: never told to everyone. | 0 to 1000000000 |

#### Level road and level ups

What the next levels give, on the jobs page and next to the XP bar; a title across the screen at each level up with what it gave.

| Setting | What it does | Values |
|---|---|---|
| Show what the next levels give | A skill point, a skill that opens, a title, the level reward, prestige On: /jobs shows "Coming up", the next levels that give something (a skill point, a skill, a title, a reward, prestige), and the XP line names the very next one. | On or off |
| A title across the screen at each level up | Bigger every 25 levels and at the top level On: a big title across the screen at each level up, with what the level gave. Bigger every 25 levels and at the top level. | On or off |
| A help line for players with no job | How jobs work, on the PAY tab On: a player with no job sees one line on how jobs work, on the PAY tab. | On or off |
| A title across the screen for a full journal or a rare find | On: a big title across the screen when a player fills a job's journal or makes a rare find (with a sound). | On or off |
| Jobs shown as a good start | Job ids with commas; marked on the list for players with no job yet. Empty: none Job ids with commas: miner, woodcutter, farmer. These show "Good start" on the list for players with no job yet. Empty: none. | Text |

#### Job journal

Each entry of a job's pay list is something to find: the first time a player works it, it goes in their journal for a little money; the whole list pays more and is told to everyone.

| Setting | What it does | Values |
|---|---|---|
| Job journal is on | Each entry of a job's pay list is something to find: the first time a player works it, it goes in their journal for a little money; the whole list pays more. Kept when a job is left. | On or off |
| Journal: money for each new find | Times the pay scale; 0: none The money for each new entry in the journal, times the pay scale. 0: none. | 0 to 1000000000 |
| Journal: money for the whole list | Times the pay scale The money for finding every entry of a job's list, times the pay scale. | 0 to 1000000000 |
| Journal: a full list is told to everyone | On: a line in chat for everyone when a player fills a job's journal. | On or off |

#### Look

How jobs look on /jobs.

| Setting | What it does | Values |
|---|---|---|
| Prestige badges | Pro: a badge on the job page, grander with each prestige Pro, with prestige on: a player who prestiged a job sees a painted badge on the corner of its emblem at the top of the job page, from wood to a crowned crystal. The highest prestige you allow gets the crown; the badges in between are shared out evenly. Your own pictures prestige_1 to prestige_9 in your icon pack replace them. | On or off |
| Painted job emblems | Off: each job shows its item On: each job shows a painted emblem on its card and its page instead of its item. A job of your own gets one from a picture named job_<its id> in your icon pack (the manual, Jobs, 21.12.7). | On or off |


### Jobs crew

`/tempest` → Jobs crew. Who can change it: `tempest.admin` or `tempest.admin.jobscrew`.

#### The crew

Players hire workers for the jobs they hold (/jobs crew). A worker gathers its job's items into a crate while the player plays and while they are away, until it is tired or the crate is full.

| Setting | What it does | Values |
|---|---|---|
| Crew on | Off: nobody can hire or see workers; the workers players have are kept for when it is on again. | On or off |
| Workers a player may have | Free edition: 1; Pro: up to one per job | 0 to 20 |
| Highest worker level | Free edition: up to 25; Pro: up to 1,000 | 1 to 1000 |
| Worker never above its owner's job level | On: players raise their worker only as far as their own level in that job, so playing feeds the crew. | On or off |

#### Prices

Coins paid for workers and upgrades leave the economy.

| Setting | What it does | Values |
|---|---|---|
| First worker free |  | On or off |
| Hiring a worker |  | 0 to 1000000000 |
| Level 2 costs |  | 0 to 1000000000 |
| Each level costs more (%) | 15% is the classic idle-game curve | 0 to 100 |
| Milestone levels | Commas: at each, everything gathered is multiplied | Text |
| Milestone multiplier |  | 1 to 10 |

#### Rest and the crate

A worker works for some hours after the player last looked in; Stamina adds hours. It stops when its crate is full.

| Setting | What it does | Values |
|---|---|---|
| Hours a worker works |  | 0.25 to 168 |
| Workers gather while the server is off | Off: time the server was down does not count; only time it runs. | On or off |
| Hours each Stamina adds |  | 0 to 24 |
| Most Stamina |  | 0 to 100 |
| First Stamina costs |  | 0 to 1000000000 |
| Each Stamina costs more (%) |  | 0 to 200 |
| Items a crate holds |  | 10 to 1000000 |

#### Crate upgrades

Players buy a bigger crate for each worker; each upgrade costs more.

| Setting | What it does | Values |
|---|---|---|
| Crate upgrades on |  | On or off |
| Items each upgrade adds |  | 1 to 1000000 |
| Most upgrades |  | 0 to 1000 |
| First upgrade costs |  | 0 to 1000000000 |
| Each upgrade costs more (%) |  | 0 to 300 |

#### Selling and limits

| Setting | What it does | Values |
|---|---|---|
| Players may sell the crate | Sells everything in the crate at the prices in each job's table below, in coins. | On or off |
| Share of the price paid (%) |  | 0 to 100 |
| Most coins from the crew a day | 0 is no limit | 0 to 1000000000000 |

#### Players choose

| Setting | What it does | Values |
|---|---|---|
| Players pick what their worker gathers | Items a player turns off are not gathered; the worker's time goes to the others, so they come faster. | On or off |
| Players rename their workers |  | On or off |
| Players pick their worker's look |  | On or off |

#### Pep talk and golden moments

Short boosts for players who look in.

| Setting | What it does | Values |
|---|---|---|
| Pep talk |  | On or off |
| Pep talk multiplier |  | 1 to 20 |
| Pep talk seconds |  | 1 to 3600 |
| Seconds between pep talks |  | 5 to 86400 |
| Golden moments | While a player's crew page is open, each minute this chance of a golden button over one worker; a click in time boosts it. | On or off |
| Golden moment chance a minute (%) |  | 0 to 100 |
| Golden moment multiplier |  | 1 to 50 |
| Golden moment seconds |  | 1 to 3600 |
| Seconds to click a golden moment |  | 3 to 600 |

#### Away report

When a player with workers joins: what the crew gathered while they were away.

| Setting | What it does | Values |
|---|---|---|
| Away report page on joining | On: a few seconds after joining, when no other window is open, a page shows each worker's items with Collect all and Sell all. | On or off |
| Items before the page opens | Fewer: only the chat line | 1 to 1000000 |
| Seconds after joining |  | 1 to 120 |
| Seconds to wait for a free moment | Then the chat line says it instead | 0 to 3600 |
| Items shown per worker |  | 1 to 6 |
| Chat line on joining | When the page does not open: one chat line with what the crates hold. | On or off |

#### Sounds

What players hear on the crew page and the away report. Pick none for silence.

| Setting | What it does | Values |
|---|---|---|
| Crew sounds |  | On or off |
| Loudness (%) |  | 0 to 100 |
| Away report opens |  | SFX_Memories_Unlock_Local, None |
| Worker hired |  | SFX_Memories_Unlock_Local, None |
| Worker levels up | A little higher at each level | SFX_Discovery_Z1_Short, None |
| Milestone reached |  | SFX_Discovery_Z3_Medium, None |
| Stamina or a bigger crate bought |  | SFX_Crystal_Hit, None |
| Pep talk given |  | SFX_Discovery_Z1_Medium, None |
| Golden moment appears |  | SFX_Drop_Items_Gems, None |
| Golden moment clicked |  | SFX_Chest_Legendary_Open, None |
| Items collected |  | SFX_Drag_Items_Gems, None |
| Crate sold |  | SFX_Coins_Land, None |
| Something fails | Not enough coins, nothing to collect... | None |


### Jobs crew items

`/tempest` → Jobs crew items. Who can change it: `tempest.admin` or `tempest.admin.jobscrewitems`.

#### Miner

What a worker of this job gathers, an hour at worker level 1 (times its level and milestones).

| Setting | What it does | Values |
|---|---|---|
| Workers for this job |  | On or off |
| What the worker gathers | Per hour: how many at worker level 1. From level: the worker level it starts at. Coins each: what one sells for from the crate. | Text |
| Coins an hour | At worker level 1, besides the items | 0 to 1000000 |
| Look |  | Miner, Woodcutter, Farmer, Hunter, Crafter, Builder, Explorer, Angler |

#### Woodcutter

What a worker of this job gathers, an hour at worker level 1 (times its level and milestones).

| Setting | What it does | Values |
|---|---|---|
| Workers for this job |  | On or off |
| What the worker gathers | Per hour: how many at worker level 1. From level: the worker level it starts at. Coins each: what one sells for from the crate. | Text |
| Coins an hour | At worker level 1, besides the items | 0 to 1000000 |
| Look |  | Miner, Woodcutter, Farmer, Hunter, Crafter, Builder, Explorer, Angler |

#### Farmer

What a worker of this job gathers, an hour at worker level 1 (times its level and milestones).

| Setting | What it does | Values |
|---|---|---|
| Workers for this job |  | On or off |
| What the worker gathers | Per hour: how many at worker level 1. From level: the worker level it starts at. Coins each: what one sells for from the crate. | Text |
| Coins an hour | At worker level 1, besides the items | 0 to 1000000 |
| Look |  | Miner, Woodcutter, Farmer, Hunter, Crafter, Builder, Explorer, Angler |

#### Hunter

What a worker of this job gathers, an hour at worker level 1 (times its level and milestones).

| Setting | What it does | Values |
|---|---|---|
| Workers for this job |  | On or off |
| What the worker gathers | Per hour: how many at worker level 1. From level: the worker level it starts at. Coins each: what one sells for from the crate. | Text |
| Coins an hour | At worker level 1, besides the items | 0 to 1000000 |
| Look |  | Miner, Woodcutter, Farmer, Hunter, Crafter, Builder, Explorer, Angler |

#### Crafter

What a worker of this job gathers, an hour at worker level 1 (times its level and milestones).

| Setting | What it does | Values |
|---|---|---|
| Workers for this job |  | On or off |
| What the worker gathers | Per hour: how many at worker level 1. From level: the worker level it starts at. Coins each: what one sells for from the crate. | Text |
| Coins an hour | At worker level 1, besides the items | 0 to 1000000 |
| Look |  | Miner, Woodcutter, Farmer, Hunter, Crafter, Builder, Explorer, Angler |

#### Builder

What a worker of this job gathers, an hour at worker level 1 (times its level and milestones).

| Setting | What it does | Values |
|---|---|---|
| Workers for this job |  | On or off |
| What the worker gathers | Per hour: how many at worker level 1. From level: the worker level it starts at. Coins each: what one sells for from the crate. | Text |
| Coins an hour | At worker level 1, besides the items | 0 to 1000000 |
| Look |  | Miner, Woodcutter, Farmer, Hunter, Crafter, Builder, Explorer, Angler |

#### Explorer

What a worker of this job gathers, an hour at worker level 1 (times its level and milestones).

| Setting | What it does | Values |
|---|---|---|
| Workers for this job |  | On or off |
| What the worker gathers | Per hour: how many at worker level 1. From level: the worker level it starts at. Coins each: what one sells for from the crate. | Text |
| Coins an hour | At worker level 1, besides the items | 0 to 1000000 |
| Look |  | Miner, Woodcutter, Farmer, Hunter, Crafter, Builder, Explorer, Angler |

#### Angler

What a worker of this job gathers, an hour at worker level 1 (times its level and milestones).

| Setting | What it does | Values |
|---|---|---|
| Workers for this job |  | On or off |
| What the worker gathers | Per hour: how many at worker level 1. From level: the worker level it starts at. Coins each: what one sells for from the crate. | Text |
| Coins an hour | At worker level 1, besides the items | 0 to 1000000 |
| Look |  | Miner, Woodcutter, Farmer, Hunter, Crafter, Builder, Explorer, Angler |
