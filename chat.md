# Chat and Discord

Lines with a head and an icon in the server's chat, tags, party channels, and messages to Discord.

## The server's chat: `Chats` (Core, API version 59)

Send your lines through `Chats` and they get a head and an icon when the server runs a chat plugin that draws them
(Tempest ColoredNames' full chat). Without one the same call sends a plain message, so there is nothing to check first.

```java
Chats.line(player, null, Message.translation("server.mymod.near"), "Weapon_Sword_Iron");   // one player; an item as icon
Chats.broadcast(winner, Message.translation("server.mymod.won"), "Coin_Gold");             // everyone; the winner's head
if (!Chats.tag(uuid, "mymod:clan", "Red", "#E74C3C")) { ... }   // a small tag before their lines; false: show it another way
Chats.tag(uuid, "mymod:clan", null, null);                      // and away again; forgotten when they leave
if (Chats.isMuted(uuid)) return;                                // do not repeat what a muted player typed
```

A tag has at most 16 letters. If you already call `ChatHeads.tag`, keep it: it asks `Chats` too when ChatHeads does not run.

`Chats.listen(line -> ...)` hears what players write for everyone (`player`, `name`, `channel`, `text`). Whispers, staff
lines and lines for some players only are never told. It runs right after the line was sent, on any thread: do not wait
in it. Call `stopListening` in `shutdown()`.

**Making a chat plugin?** Implement `Chats.Provider` and register it with `registrations.chat(provider)`. Answer false from
`line`, `broadcast` or `tag` when you do not show it, and Core sends it the plain way. Tell `Chats.said(provider, line)`
only what everyone may read.


## Party channels in the chat: `ChatGroups` (Core, API version 59)

A plugin with parties, clans or guilds says who hears whom, and the chat gets a party channel (and an allies channel).

```java
registrations.chatGroups((player, kind) -> kind == ChatGroups.Kind.PARTY ? membersOf(player) : Set.of());
```

It is asked for every line, on any thread: answer from memory. Give everyone who may read, the player too; an empty set when they
are in no party. Somebody who was thrown out must be missing in the very next answer. The last plugin that registers counts;
Tempest Claims registers its parties by itself.


## Messages to Discord: `Webhook` (Core, API version 59)

```java
private final Webhook discord = new Webhook("MyMod", config::getDiscordLink);   // one per link

discord.send(player.getUsername(), null, "found the treasure");   // any thread, returns at once
public void shutdown() { discord.close(); }
```

`Webhook.check(link)` says for your settings why a link cannot be used (null: it can). Only real Discord links are taken.
Messages wait in a queue of 100 and go out in order; when Discord asks to wait, it waits. Mentions ping nobody, links make
no preview and formatting signs are shown as they are, so pass plain text. `gone()` is true when Discord no longer knows
the link: tell the admin. The link is a password: never log it or show it to players.
