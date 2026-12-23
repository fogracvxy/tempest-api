# Help and problems

Answers to what server owners ask most, and how to get help fast.

## Getting help

1. Run **`/tempest report`** (as an admin in game, or in the server console). It writes
   `universe/mods/atomictempest/support-report.txt`: the Tempest plugins and their versions, the economy in use, Java,
   memory, every plugin on the server and the state of each data file. It holds no player data and no passwords, so
   you can share it.
2. Post it in `#support` on the [Tempest Discord](https://discord.gg/Q9PNVCMZXK), with what you did just before the
   problem. Most questions are answered from the report alone.

`/tempest info` shows the short version in chat.

## A plugin does not load

The server log names it. Almost always:

- **Tempest Core is missing.** Every Tempest plugin needs Core in the same `mods` folder.
- **Core is too old.** The server does not start and says "UPDATE TEMPEST CORE". Get the newest Core (free) from
  [CurseForge](https://www.curseforge.com/hytale/mods/tempest-core), delete the old Core jar from `mods`, put in the new
  one and start again. Your world and data are safe.
- **Two versions of one plugin.** Keep one jar per plugin in `mods` (a Pro jar replaces the free one; do not keep
  both).

## Never reload Tempest Core in a running world

After an update, **stop the server and start it again**. Do not use `/plugin reload` for Tempest Core: Hytale then stops every
other Tempest plugin and does not start them again. Crates, stalls, cash machines and slot machines turn into purple blocks,
and the world can be saved like that.

**Did you do it already?** Do not leave the world and do not stop the server yet. Type these four, one by one, and the blocks
come back:

```
/plugin load AtomicTempest:Coins
/plugin load AtomicTempest:Shop
/plugin load AtomicTempest:Crates
/plugin load AtomicTempest:SlotMachine
```

Then restart, so that the other plugins start again too. If blocks are missing after that, put back your last world backup.

## Prices do not work, or "economy: none"

No economy was found. Install **Tempest Economy (Coins)**, or VaultUnlocked with an economy plugin (Ecotale,
TheEconomy, EliteEssentials...). See [Economies](economies.html).

## A command works for me but not for players (or the other way round)

Admins have every permission, so a command or menu switched off for players can still open for them: admins may use
it to set things up (`/shop`, `/sell` and `/quests` say so in chat when that happens). To see exactly what players get, use
**/playerview**: until you type it again you have only what a normal player has. See
[Hytale Update 8](update-8.html), "Player view".

Every command and the permission it needs: [All commands and permissions](guide-commands.html).

## Changing the texts players see

- **One language for everyone:** `/tempest` → General, the server's language. Every Tempest plugin follows it.
- **Your own wording:** `/tempest texts` (with any Tempest Pro plugin installed) lets you reword any text of any
  Tempest plugin, for one language or for all. Your texts stay if you remove Pro later.

## Keys in Controls do not show

Keys need **Hytale Update 8** on the server. They come unbound: players find them in Settings, Controls and bind them
there. A key you added in `/tempest` reaches players at once; if one does not show, check **Server keys** is on in
`/tempest` → General → Keys in Controls, and that the row has both a name and a command. See
[Hytale Update 8](update-8.html).

## Hytale updated and something broke

Every Hytale update is checked against the plugins within days; news goes to `#changelog` on Discord. Until a fix is
out, keep the server on the previous Hytale version if anything breaks.

## Free limits

The free editions stop you making more of some things (for example 10 crates, 40 quests, 10 placed holograms); what
you already have keeps working, and nothing is deleted. Tempest Pro has no limits: see the
[Tempest Pro store page](https://builtbybit.com/resources/tempest-pro-economy-suite-plugins.136368).

## Where the files are

Everything is under `universe/mods`: Tempest Core's settings and shared files in `universe/mods/atomictempest`, each
plugin's in its own folder. Saving is crash-safe, with a backup every 12 hours. See
[Saving and backups](saving-and-backups.html).
