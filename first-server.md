# Your first server, step by step

Never installed a plugin before? Follow this page from top to bottom. You need no config files and no coding.

## What you need

- A Hytale world of your own, or a rented Hytale server.
- **Tempest Core.** It is free, and every other Tempest plugin needs it.
- The plugins you like. Not sure? Start with these four, all free: **Economy** (money), **Shop**, **Jobs** and
  **Claims** (protects land). You can add more on any day.

All downloads are on [Plugins and downloads](plugins.html).

> **Tip:** A plugin is one file that ends in `.jar`. You never open it and never unzip it. You only put it in a folder.

## Step 1: put the files in the mods folder

**You play in your own world on Windows:**

1. Leave your world.
2. Press the **Windows key + R**. Type `%APPDATA%\Hytale\UserData\Mods` and press **Enter**. A folder opens.
3. Drag the `.jar` files into it.
4. Start Hytale. Open your world's settings, go to **Mods**, and check that each one is enabled.

**You rent a server:**

1. Stop the server in your host's control panel.
2. Open the **file manager** there. Find the folder `mods`. It is next to the folder `universe`.
3. Upload the `.jar` files into `mods`.
4. Start the server.

> **Warning:** There is also a folder `universe/mods`. That one is only for saved data. Your jars do not go there.

## Step 2: become an admin

You do this only once.

| Where | What to do |
|---|---|
| Your own world | Type `/op self` in the chat. Typing it again takes it away. |
| Rented server | Join the server. Then type `op add YourName` in the **server console** of your host. |

## Step 3: let Tempest set itself up

1. Type **`/tempest`** and press Enter. The setup page opens.
2. Choose your kind of server: **Survival**, **RPG / adventure** or **Friends**.
3. Click **SET UP MY SERVER**. Your shop, crates, quests and rewards now fit your server.

![When the setup is done, the page tells you what to do now, one line at a time](assets/guide/page-setup.webp)

Do you not like it? Click **UNDO THE LAST SETUP**. The setup only adds things. It never deletes what you made. You can
open the page again with `/tempest setup`.

## Step 4: protect your spawn

Do this before you invite anybody. Stand in the middle of your spawn and type:

```
/claims protect
```

Now nobody can build or break there, not even you. When **you** want to build there, type `/claims admin bypass`. Type it
again when you are done. More about land: [Claims, explained](claims-howto.html).

## Step 5: give players something to do

Pick what you like. Each line takes about a minute.

| You want | Type this | Then |
|---|---|---|
| A market stall | `/shop stall classic` | Place it. Players press F on it to buy and sell. |
| Paid jobs | `/jobs` | The jobs are ready. Players choose one themselves. |
| Quests | `/quests` | Examples are ready. Keep them, change them or add your own. |
| Crates with prizes | `/crates` | Example crates are ready to open. |
| Floating text | `/holo` | Write a text and click where it should float. |

![Market stalls in a hall: players walk up and press F](assets/guide/page-stalls.webp)

## Step 6: look at it as a player

1. Type **`/playerview`**. You now see what a normal player sees. Type it again to stop.
2. Type **`/guide`**. This is the help your players read, in their own language.
3. Type **`/tempest doctor`**. It looks for mistakes, such as an item that sells for more than it costs.

![The guide in the game: admins get a page of their own at the top](assets/guide/page-admin-guide.webp)

You are done. Invite your friends!

## How do I change something later?

Type **`/tempest`**. Every setting of every Tempest plugin is there, with a search box at the top. Click the **(?)** next to a
setting to read what it does. It is saved at once, and you do not have to restart.

## How do I update?

1. Type `/tempest backup`. Then stop the server.
2. Delete the **old Core jar** and put in the new one. **Always do Core first.**
3. Do the same with your other Tempest plugins: old jar out, new jar in.
4. Start the server. `/tempest info` shows your versions.

Your world, coins and settings stay.

## It does not work

| What you see | What it means | What to do |
|---|---|---|
| "UPDATE TEMPEST CORE" | Your Core is too old | Put in the newest Core and delete the old one. Your world is safe. |
| It says that mods are missing | Tempest Core is not in the folder | Put Tempest Core in `mods` |
| `/tempest` opens only the help | You are not an admin yet | Do step 2 |
| Nothing happens at all | The jar is in the wrong folder | It must be in `mods`, not in `universe/mods` |
| Strange errors after an update | Two jars of the same plugin | Keep only the newest. Never keep a free and a Pro jar of one plugin together. |
| No money, no prices | There is no economy | Install Tempest Economy |

Still stuck? Type `/tempest report` and post the file `universe/mods/atomictempest/support-report.txt` in our
[Discord](https://discord.gg/Q9PNVCMZXK). It holds no passwords and no player data.

## What next?

- [Claims, explained](claims-howto.html): land for players, and protected places for you.
- [Add the items of any mod](tempest-connect.html): your other mods in the shop, crates and quests.
- [News in your Discord](discord-news.html): jackpots, winners and events, posted by themselves.
- [For players](players.html): send this page to your friends.
