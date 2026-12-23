# Server guide

How the Tempest plugins work in game, for server owners and admins: commands, permissions, every setting and what players see.

The pages in this section are made from the plugins themselves: the commands, the `/tempest` settings with their
explanations, and the `/guide` pages players read. They say exactly what the game says.

**New to this?** [Your first server, step by step](first-server.html) explains the same with every click and pictures.

## Install

1. Put the newest **Tempest Core** (free) in the `mods` folder. Every other Tempest plugin needs it. On a server the
   `mods` folder is next to `universe`; for your own world on Windows it is `%APPDATA%\Hytale\UserData\Mods`.
2. Put the plugins you want next to it. Each one works on its own; together they connect (quests count crates,
   events boost the shop, jobs pay more for what contracts want, and so on).
3. Money comes from **Tempest Economy (Coins)**, or from any economy plugin through VaultUnlocked.
4. Start the server. Each plugin makes its files under `universe/mods` with safe defaults.

**Updating? Always update Tempest Core first.** With an older Core the server does not start and says "UPDATE TEMPEST
CORE". Delete the old Core jar, put in the new one, start again. Your world and data are safe. Keep one jar per plugin:
never two versions, never the free and the Pro jar together.

## First steps

1. Become an admin, once. On a server: join, then type `op add YourName` in the server console. In your own world: type
   `/op self` (a second time takes it away again). With a permissions plugin such as LuckPerms: give yourself
   `tempest.admin`.
2. Type **`/tempest`**. A new server's first admin gets the **setup wizard**: pick what kind of server you
   run and it sets the plugins up to match. It opens again any time with `/tempest setup`.
3. Read **`/guide`** as your players will see it.
4. Check your prices with **`/tempest doctor`**, which finds ways players could make money from nothing.
5. Try things as a player with **`/playerview`** (`/playerview` again to stop).
6. With Hytale Update 8, add keys to the game's Controls: [Hytale Update 8](update-8.html).

Stuck? [Help and problems](help.html). What players can do: [For players](players.html).

## Two commands to know

| Command | Who | What it opens |
|---|---|---|
| `/tempest` | Admins | Every setting of every Tempest plugin, one tab each, with a search box. Changes are saved at once |
| `/guide` | Everyone | The help pages: what each plugin does and how to start |
| `/tempest doctor` | Admins | Checks every plugin's settings for money made from nothing (a shop that buys for more than it sells, a quest that pays more than it costs) |
| `/tempest report` | Admins, console | Writes a support report to share when asking for help |
| `/playerview` | Admins | See and use the server as a normal player does, until you type it again |

## Permissions

| Permission | Gives |
|---|---|
| `tempest.admin` | Every `/tempest` tab |
| `tempest.admin.<group>` | One plugin's tabs only, e.g. `tempest.admin.jobs` or `tempest.admin.crates` |
| A plugin's admin permission (`jobs.admin`, `crates.admin`, `holograms.admin`...) | That plugin's admin commands and editors |

Commands that run as the server console (reward commands in quests, the pass, events, jobs and projects) can be set
only by players with `tempest.admin`, whatever else they have. Every command and the permission it needs:
[All commands and permissions](guide-commands.html).

## Free and Pro

Some plugins come as a free jar and a Pro jar with the same name. The Pro jar replaces the free one and keeps
everything the server made. Free limits only stop you making more: they never break what a server already has.
Core, Economy and the plugins' APIs are always free.

## Saving, backups and networks

Everything is saved in files by default, safely through crashes and power cuts, with a backup every 12 hours. With a
Pro plugin, several servers can share one economy and players' progress through a MySQL or MariaDB database. See
[Saving and backups](saving-and-backups.html), [Database and server networks](networks.html) and
[Big servers](big-servers.html).

## Languages

Every text players see is in 8 languages (English, German, Spanish, French, Italian, Polish, Brazilian Portuguese and
Russian). Players get their game's language when Tempest has it; the server-wide language is in `/tempest` → General.
With a Pro plugin installed, `/tempest texts` lets you reword any text.
