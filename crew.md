# The Jobs crew

Workers who gather for your players, even while they are offline. New in Jobs 1.6.0.

![The crew at night: the miner, woodcutter, farmer and angler work by the cabin while their owner sleeps](assets/crew/scene.jpg)

Players hire a worker for a job they hold. It gathers that job's items into its crate while they play **and while they
are away**, until its hours are over or the crate is full. When they come back, the away report shows what each worker
brought, and one click collects it or sells it. Players come back for their crate; the crew gives them a reason to.

Everything is set in game, in `/tempest`, tabs **Jobs crew** and **Jobs crew items**. Nothing to configure by hand.

## For players

1. **Take a job** with `/jobs` (or `/jobs join <job>`). A worker can only work in a job you hold.
2. **Hire a worker**: `/jobs crew`, or **Hire workers** on the jobs page. Your first worker is free.
3. **Leave it working.** It works for 4 hours after you last looked in (Stamina adds more), and stops early when its
   crate is full. The page says which comes first: "until the crate is full" or "then it rests". Opening the page,
   Collect, Sell or a pep talk start its hours again. Point at any button to see what it brings.
4. **Come back.** A few seconds after you join, **While you were away** shows each worker's haul, with
   **Collect all**, **Sell all** and **Open the crew**.
5. **Grow it** on the crew page:
   - **Level up**: more items an hour. A worker is never above your own level in that job, so playing feeds the crew.
   - **Milestones** at levels 10, 25, 50, 100, 150 and 200 each double what it gathers.
   - **Stamina**: one more hour of work for each one bought.
   - **Bigger crate**: room for 500 more items each time.
   - **Each upgrade asks first**: the first click turns its button green ("Click again: 3,146 copper") and the line
     above says what you get, such as "Tamsin's crate holds 5,000 instead of 4,500"; a second click within a few
     seconds buys it. Without enough coins it says so at once.
   - **Pep talk**: double speed for 30 seconds, every 2 minutes.
   - **Golden moments**: while the crew page is open, now and then a golden button appears over a worker. Click it
     within 20 seconds for seven times the speed for a minute.
   - **The next unlock**: the page shows the next item a higher level brings.
6. **Open the daily gift** on the crew page, once a day (a new one at midnight UTC): the whole crew works at double
   speed for a while, with some coins, and the seventh day brings a sure rare find. Miss a day and the next
   gift is still there. While a boost runs, the page shows how many times faster, the time left and what it adds an hour.
7. **Take rare finds.** While it works, a worker may find something special, such as a ruby. It waits on the page until
   you take it. Point at "Sure rare find in..." to see every chance; after 20 hours of work without one, a find is sure.
   Boosts do not change the chances, and a resting worker or a full crate finds nothing.
8. **Collect or sell.** Collect puts the items in your inventory (through the mailbox, so nothing is lost when it is
   full); Sell turns the crate into coins at once.

You can rename your workers, and (when the server allows it) pick their look from eight animated workers.

![While you were away: each worker's items, why it stopped, and Collect all or Sell all](assets/crew/away-report.jpg)

![The crew page: the worker at work, a rare find, a running boost, the daily gift, its milestone, the crate and what it gathers, and the upgrades](assets/crew/crew-page.jpg)

## For admins

Two tabs in `/tempest`. Every number below is the default; change any of them.

| Part | What you set |
|---|---|
| The crew | Crew on or off, workers a player may have, highest worker level, worker never above its owner's job level |
| Prices | First worker free, hiring (500), level 2 (40) and how much more each level costs (15%), milestone levels and multiplier |
| Rest and the crate | Hours a worker works (4), whether workers gather while the server is off, Stamina (+1 hour each, at most 20), crate size (2,000) |
| Who and how | A permission to use the crew (empty: everyone), and the second click before a player pays: on or off, and how many seconds it waits |
| Crate upgrades | On or off, items each upgrade adds (500), most upgrades (20), first price and growth |
| Selling and limits | Players may sell the crate, the share of the price paid (100%), **most coins from the crew a day** (0: no limit) |
| Players choose | What their worker gathers, renaming, picking a look |
| Pep talk and golden moments | On or off, multiplier, seconds, cooldown, chance a minute |
| Daily gift | On or off, up to 7 days (boost minutes, coins, a sure rare find), the boost (x2), missed days that start the track again (0: never) |
| Rare finds | On or off, hours of work until a find is sure (20; 0: no promise) |
| Away report | The page on joining, items before it opens (10), seconds after joining (6), how long it waits for a free moment, items shown per worker, the chat line when the page does not open |
| Sounds | Crew sounds on or off, loudness, and the sound of every moment: report, hire, level up, milestone, upgrades, pep talk, golden moments, rare find, daily gift, collect, sell, a failure (none at first) |

**Jobs crew items** has a table for each job (pick the job at the top): what its worker gathers, how many an hour at worker level 1, from which
worker level, and what each sells for; a second table with what it may find, the chance an hour and from which level; plus coins an hour and the job's worker look. A miner starts with stone and
copper; iron, silver, gold, emerald, thorium and diamond come at higher worker levels.

![Eight animated workers, one for each job](assets/crew/workers.jpg)

## Keeping your economy healthy

- **Items first.** Workers gather items, not money. Coins only come when a crate is sold, at your prices and your
  share. Lower "Share of the price paid" if crates sell for too much.
- **Set a daily limit.** "Most coins from the crew a day" is off at first. On a busy economy, set it to about what an
  hour of active job pay is, so playing always pays more than idling.
- **Upgrades take coins out.** Levels, Stamina and bigger crates cost more each time (15%, 40% and 60% at first), and
  that money leaves the economy.
- **Playing feeds idling.** With the job level cap on, a worker can only be as high as its owner's level in that job.
- A level 25 miner fills a 2,000-item crate in well under an hour. If that is too fast for your server, lower the
  per-hour numbers in **Jobs crew items** or the crate size.

## Free and Pro

| | Free | Pro |
|---|---|---|
| Workers | One | A worker for every job (8 at first) |
| Highest level | 25 | 200 |
| Daily gift, rare finds, away report, sounds, upgrades, pep talks, golden moments | Yes | Yes |

With Pro, ranks can get more workers: a player with the permission `jobs.crew.workers.3` may have 3 (up to 20).

A Pro jar replaces the free one and keeps every worker. If a server goes back to free, workers keep their level; they
just cannot go past 25.

## Questions

**Do workers gather while the server is off?** Yes, by default: on start, the time the server was down counts. Turn
off "Workers gather while the server is off" and only time the server runs counts (a quick restart never counts as
downtime).

**The away report does not open.** It opens only when the crew gathered at least "Items before the page opens" (10)
since the player left, and waits until no other window is open. Otherwise the chat line says it.

**A player lets a worker go.** "Dismiss worker" asks twice, then puts its crate in the player's inventory first.
Hiring again costs the normal price: the free worker is once per player.

**Turning the crew off** keeps every worker for when it is on again.

See also: [Jobs](guide-jobs.html) for every job, command and setting.
