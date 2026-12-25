# Essentials: permissions

Decide for each group and each player: how many homes, which warps and kits, who waits, who pays, and who helps you. Works with LuckPerms and with the game's own groups.

> **Coming soon.** Tempest Essentials is finished and in its last tests. The day it comes out is told first on [Discord](https://discord.gg/Q9PNVCMZXK).

## In one minute

A **permission** is a word that a player or a group has, such as `essentials.homes.10`. Essentials asks: "Do they have it?" That is
all. If you know this from Minecraft, you know it here.

**Give the group VIP ten homes, with LuckPerms:**

```
/lp creategroup vip
/lp group vip permission set essentials.homes.10
/lp user Anna parent add vip
```

It counts at once. Nobody has to join again.

> You need none of this to begin. At first, every player may use homes, warps, kits and so on, and only the strong tools ask for a permission.

## How many

The number is part of the name. **The highest number counts.** Is Anna in two groups with 5 and 10? Then she has 10.

| Permission | What it gives |
|---|---|
| `essentials.homes.10` | 10 homes. Any number from 0 to 50 |
| `essentials.stones.5` | 5 travel stones. Any number from 0 to 100 |
| `essentials.graves.10` | 10 graves at the same time. Any number from 1 to 50 |

A number counts **instead of** the one in `/tempest`, also when it is lower. So `essentials.homes.1` for new players and
`essentials.homes.10` for VIPs works.

## Which warps and kits

Every warp and every kit has its own permission. Write the name in small letters, and `_` for a space.

| Permission | What it gives |
|---|---|
| `essentials.warps.market` | The warp Market |
| `essentials.warps.old_market` | The warp Old Market |
| `essentials.warps.*` | All warps |
| `essentials.kits.miner` | The kit Miner |
| `essentials.kits.*` | All kits |

At first everybody may use all of them. You have two ways to change that:

- **All of them need a permission:** `/tempest`, tab **Essentials**, switch on **Every warp needs its permission** or **Every kit needs its permission**.
- **Only one of them:** press the pencil on the warp or kit and write a permission of your own in the field **Permission**, such as `kit.vip`.

Who may not use a warp or kit does not see it, in the window or on the map. The pencil page shows its permission, so you can copy it.

## No waiting, no pause, for free

| Permission | What it does |
|---|---|
| `essentials.bypass.wait` | Never has to stand still first |
| `essentials.bypass.pause` | Never has to wait for the next time |
| `essentials.bypass.price` | Pays nothing |
| `essentials.bypass.pause.home` | No pause, but only for `/home` |
| `essentials.bypass` | All of this for everything, with the most homes there can be |

Put one of these words at the end to choose only one thing: `home`, `warp`, `spawn`, `back`, `player`, `wild`, `place`, `stone`, `kit`, or the name of a tool,
such as `heal`.

**Only a little faster, not at all at once?** `/tempest`, tab **Essentials travel**, table **Ranks**: there a permission can halve the wait or the price.

## Who may do what at all

`/tempest`, tab **Essentials**, **Only with a permission**. Switch it on, and players can only do what you gave them. Give the everyday ones to
your default group first, or nobody can go home.

| Permission | What it allows |
|---|---|
| `essentials.home` | Homes, and visiting open homes |
| `essentials.open` | Opening a home to visitors |
| `essentials.warp` | Warps |
| `essentials.spawn` | `/spawn` |
| `essentials.back` | `/back`, and travelling to a grave |
| `essentials.player` | Asking others with `/tpa` |
| `essentials.wild` | `/rtp` |
| `essentials.place` | Places of other plugins, such as a party's home |
| `essentials.stone` | Travelling with travel stones |
| `essentials.kit` | Kits |
| `essentials.grave` | A grave after dying. Without it, things fall on the ground |

## Tools

Each tool asks for its permission when it is set to **With a permission** in `/tempest`, tab **Essentials tools**.

| Permission | Tool |
|---|---|
| `essentials.fly` | `/fly` |
| `essentials.heal` | `/heal` |
| `essentials.god` | `/god` |
| `essentials.repair` | `/repair` for what they hold |
| `essentials.repair.all` | `/repair all` |
| `essentials.top`, `essentials.near`, `essentials.trash`, `essentials.seen`, `essentials.playtime` | The command of the same name |
| `essentials.goto`, `essentials.tphere`, `essentials.invsee`, `essentials.vanish` | For staff |

## More

| Permission | What it does |
|---|---|
| `essentials.stones` | May set up travel stones, when that needs a permission |
| `essentials.keepitems` | Loses nothing when dying |
| `essentials.away` | Is never sent off for standing around |
| `essentials.items` | No item rule counts for them |
| `essentials.items.` and an item's id | Only the rule of that item does not count |

## Helpers

| Permission | What it allows |
|---|---|
| `essentials.staff` | The page `/staff`: who is here, and notes |
| `essentials.staff.freeze` | **Hold still**, `/freeze` |
| `essentials.staff.kick` | **Kick** |
| `essentials.staff.ban` | **Ban** for a time or for good, and unban. Kick, too |

Nobody can kick, ban or hold an admin with these, not even one who is offline.

## Parts of the admin's work

You want somebody to look after the warps, but not to be an admin? Give them only that part.

| Permission | What it allows |
|---|---|
| `essentials.admin.warps` | Make, change and remove warps |
| `essentials.admin.kits` | Make, change and remove kits |
| `essentials.admin.spawn` | Set and remove spawns |
| `essentials.admin.stones` | Change every travel stone |
| `essentials.admin.restore` | `/restore`: give back lost items and backups |
| `tempest.admin.essentials` | All of it, and every setting of Essentials in `/tempest` |

> **Only for people you trust:** `essentials.admin.kits` and `essentials.admin.restore`. Who has them can make items out of nothing.
> And think twice about `essentials.*`: it is everything on this page.

## Give a permission: LuckPerms

[LuckPerms](https://www.curseforge.com/hytale/mods/luckperms) is the best choice when you have more than two or three groups.

| You want | Type |
|---|---|
| Make a group | `/lp creategroup vip` |
| Give it something | `/lp group vip permission set essentials.homes.10` |
| Take it away again | `/lp group vip permission unset essentials.homes.10` |
| Put a player into it | `/lp user Anna parent add vip` |
| Only for 30 days | `/lp user Anna parent addtemp vip 30d` |
| Give something to one player | `/lp user Anna permission set essentials.fly` |
| Does Anna have it? | `/lp user Anna permission check essentials.fly` |
| Click instead of type | `/lp editor` |

Everybody is in the group `default`. What you give to it, everybody has.

## Give a permission: without another plugin

The game has groups of its own. That is enough for one or two.

| You want | Type |
|---|---|
| Give a group something | `/perm group add VIP essentials.homes.10` |
| Take it away again | `/perm group remove VIP essentials.homes.10` |
| Put a player into it | `/perm user group add <uuid> VIP` |
| Give something to one player | `/perm user add <uuid> essentials.fly` |
| Do I have it? | `/perm test essentials.fly` |

The group is there as soon as you give it something. `<uuid>` is the player's long number, not their name. With LuckPerms on the server, use the commands of LuckPerms.

## It does not work?

| What you see | Why |
|---|---|
| "You need a permission for this" | They do not have it. Check with the commands above |
| You see everything, although you gave nothing | You are an admin, and admins may do everything. Type `/playerview`, or ask a friend to try |
| Still 3 homes with `essentials.homes.100` | 50 is the most there can be |
| A warp is closed, although they have its permission | Is **Players can use warps** on? With **Only with a permission** they need `essentials.warp`, too |
| Nobody can go home any more | **Only with a permission** is on, and the default group has no `essentials.home` |
