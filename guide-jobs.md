# Jobs

Paid work with job levels, and the crew: workers who gather while players are offline.

## What players read in /guide

The `/guide` pages of this plugin, as a player sees them on a test server (numbers are examples).

### Jobs

- Take a job and get paid for your work: mining ores, cutting trees, harvesting crops, hunting mobs.
- Each job has its own level: the higher it is, the more it pays. /jobs join miner takes one.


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
