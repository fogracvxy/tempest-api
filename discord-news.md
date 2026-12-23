# News in your Discord

Your server can post its big moments in your Discord channel by itself. It takes about two minutes, and you need no bot.

![What your members see: a finished tournament, a jackpot, an achievement and a rare prize](assets/guide/page-discord.webp)

Friends who are not playing see that something is going on, and want to join. You need the free **Tempest Economy**, and
you must be allowed to change the Discord channel.

## Set it up

**In Discord:**

1. Point at the channel for the news and click the small wheel, **Edit Channel**.
2. Click **Integrations**, then **Webhooks**, then **New Webhook**.
3. Click the new webhook, then **Copy Webhook URL**.

**In the game:**

4. Type `/tempest` and open the **Integrations** tab.
5. Scroll to **Discord**. Paste the link into **Webhook link**.
6. Tick **Send a test message**. A message shows up in your channel.

> **Warning:** Keep the link secret. Anybody who has it can post in your channel. Did it get out? Delete the webhook in
> Discord and make a new one.

## Choose what is posted

Each kind of news has its own switch in the same place:

| Switch | What it posts |
|---|---|
| Jackpots | A player wins a jackpot |
| Big slot machine wins | A big win. You set how big on the Slot Machine tab |
| Lottery winners | Who won the lottery, and how much |
| Achievements | A player unlocks an achievement, or the server finishes a quest together |
| News from other mods | Events that start and end, bounties, finished town projects and the battle pass |
| Database outages and failed backups | Something is wrong with your saves. Best in a channel only for staff |
| Money alerts | A player suddenly has much more money (Tempest Pro) |

**Name in Discord** is the name above the posts, for example the name of your server.

## It does not post

- Tick **Send a test message** again. If nothing comes, the link is wrong or the webhook was deleted. Make a new one.
- The test works, but news is missing? The switch for that kind of news is off.
- The posts never ping anybody. That is on purpose.
