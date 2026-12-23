# Jobs

Pay job work from any mod.

## Jobs: `JobsAPI` (Jobs plugin)

Which jobs there are, who holds them and their levels, and a way for any mod to pay job work Jobs cannot see itself
(version 3). Declare `"AtomicTempest:Jobs": "*"` under OptionalDependencies and check
`JobsAPI.get() != null` (null while Jobs is not running).

```java
JobsAPI jobs = JobsAPI.get();
if (jobs != null && jobs.holds(uuid, "miner") && jobs.level(uuid, "miner") >= 10) { ... }
jobs.xp(uuid, "miner"); jobs.earned(uuid, "miner"); jobs.earnedToday(uuid);     // API 2
// A fishing mod's catch, paid to a "fisher" job the admin made: the level bonus, boosts and caps apply
if (jobs != null) {
    jobs.reward(uuid, "fisher", 3, 5);        // false when the player does not hold it or the town locked it; at most 10,000 a call
}
// Version 3. JobsAPI.API_VERSION is copied into your plugin when it is compiled: read it from the installed Jobs instead
// (runningVersion() does the same, but only a Jobs with version 3 has it)
if (jobs != null && JobsAPI.class.getField("API_VERSION").getInt(null) >= 3) {
    jobs.addPayRow("miner", "Mymod_Crystal", 4, 6, "MyMod");   // while the server runs; an admin's own row wins
    JobsAPI.listen(new JobsAPI.Listener() {
        @Override public void paid(UUID player, String jobId, long money, long xp) { ... }
        @Override public void levelUp(UUID player, String jobId, int from, int to) { ... }
    });
}   // when your plugin stops: jobs.removePayRows("MyMod") and JobsAPI.stopListening(listener)
```

The XP other mods may give a player an hour has a limit the admin sets (20,000 at first).

Core's `PlayerActions` tells of `jobs_paid` (amount paid), `jobs_level` (the new level), `jobs_tree` (a whole tree
felled, 1) and `jobs_found` (a place found for the first time, 1). Placeholders: `{jobs_list}`, `{jobs_count}`,
`{jobs_earned_today}`, `{jobs_rush}` (the job with a rush hour now, Pro; "-" for none), and for each job
`{jobs_<id>_level}`, `_xp`, `_percent` (to the next level), `_earned` and `_prestige` (Pro). The Pro edition adds
`jobs_prestige` (the new prestige) and `jobs_order` (a daily work order done, 1), and a boost kind for each job,
`jobs_pay_<id>` (`/booster <player> jobs_pay_miner 50 30`), beside `jobs_pay` for all jobs. Also `{jobs_title}` (the
player's best job title, "Master Miner"), `{jobs_rested}` (the rested bonus, % of a level), `{jobs_demand}` (the job most
in demand now, Pro), and for each job `{jobs_<id>_title}`, `{jobs_<id>_done}` (work done ever) and `{jobs_<id>_points}`
(free skill points, Pro). Action `jobs_milestone` (a lifetime milestone, its count). Town unlock `jobs:skills` (Pro: a
building opens skill trees). Discord category `jobs_alert` (Pro payroll alerts, when the admin turns it on).
