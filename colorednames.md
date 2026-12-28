# Name colours

Give, check and take back name colours from any mod.

## Name colours: `ColoredNamesAPI` (ColoredNames plugin)

Draw players' coloured names, let players try, buy or gift a colour with the server's own rules, give colours as
rewards, and hear when any of it happens (`ColoredNamesAPI.API_VERSION`, 2). Declare `"AtomicTempest:ColoredNames": "*"`
under OptionalDependencies and check `ColoredNamesAPI.isAvailable()`.

```java
ColoredNamesAPI.name(player);                        // their name as it looks in chat now (a colour on try included)
ColoredNamesAPI.name("Steve", "violet");             // any name in a colour, for previews (a crate prize, a shop sign)
ColoredNamesAPI.worn(uuid);  ColoredNamesAPI.has(player, "red");  ColoredNamesAPI.colours();
ColoredNamesAPI.Result r = ColoredNamesAPI.tryOn(player, "red");    // 60 s on their name, free, by the admin's rules
player.sendMessage(r.message());                     // the answer in the player's language; r.ok(), r.key() ("try.wait")
ColoredNamesAPI.buy(player, "red");  ColoredNamesAPI.gift(giver, "Alex", "red");
ColoredNamesAPI.give(uuid, "legendarygold", 7);      // a reward: 7 days (0: for good); returns when it ends, -1 unknown
ColoredNamesAPI.reward(uuid, "title:dragonslayer", 0);  // API 2: anything /names admin give takes: a colour, "prefix:vip",
                                                     // "prefix:custom", "title:<id>", "title:custom", "styles", "chatcolor", "nick"; Pro: "aura", "aura:hearts"
ColoredNamesAPI.rewards();                           // API 2: every name reward() takes on this server, for an editor's list
ColoredNamesAPI.trying(uuid);  ColoredNamesAPI.nextTryIn(uuid);  ColoredNamesAPI.triesLeftToday(uuid);
ColoredNamesAPI.open(player);                        // /names
ColoredNamesAPI.addListener(new ColoredNamesAPI.Listener() {      // removeListener in your shutdown()
    public void gifted(PlayerRef giver, PlayerRef receiver, String colour, long price) { ... }
    // also tried, tryEnded, bought, given
});
```

`buy` and `gift` answer once the purchase is saved (with the money back when it cannot be: key `buy.notSaved`), so they may wait for
the disk: do not call them on a world's thread.

Tries, gifts and purchases keep every switch and limit the admin set in /tempest (on or off, seconds, minutes between
tries, tries a day, switching during a try, seconds between gifts): nothing here gets around them. ColoredNames also
reports `colorednames_buy`, `colorednames_gift` (amount: the price) and `colorednames_try` through Core's
`PlayerActions`, so quests and the battle pass can count them.

Without code, any plugin's command reward gives the same: `names admin give {player} title:dragonslayer 0` (Quests,
the battle pass, crate prizes, job level rewards and Core's level rewards run command rewards as the console).
