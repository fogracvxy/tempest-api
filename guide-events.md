# Events

Server events with boosts, community goals and the server fund.

## For players

Server events make the whole server better for a while: Gold Rush (ores pay more), Monster Hunt, XP Frenzy, Market
Day, Lucky Hour, fishing tournaments, or the server's own. While one is on, a title tells everyone, and the board on
the right counts down the time left and the goal.

### How to start

- Type **`/events`**: what is on now, what is coming and when, the community goal, and past events with their winners.
- Many servers run events on a weekly schedule (for example Friday evening), with a warning a few minutes before.
  Some also start short surprise events now and then.

### How to win

- **Boosts**: during an event, the things it boosts simply pay more: monster and ore gold, daily rewards, quest
  rewards, battle pass XP, shop prices, server orders or job pay, whatever that event raises.
- **The community goal**: what you do for the goal (monsters defeated, ores mined, fish caught...) counts for the whole
  server. When the goal is reached, **everyone who did at least 1% of it gets the reward**.
- **Overdrive**: some events have stages. After the goal comes a bigger one, every boost grows stronger, and the goal
  reward is paid again.
- **Top three**: the three players who did the most win prizes at the end.
- **Supply drops**: during an event a crate can land near a random player and show on the map. The first to reach it
  wins what is inside.

### The server fund

Everyone can put money in the server fund (`/events`, or `/events give 500`). When it is full, its event starts for the
whole server. Big gifts are announced.

### Good to know

- Only one event runs at a time, so boosts never pile up.
- Slot machines, the lottery and coinflip are **never** boosted: their odds stay as shown.
- Blocks you placed yourself and broke again count for nothing.

### Commands you use

| Command | What it does |
|---|---|
| `/events` (/event) | Server events: what is on, what is coming, and the community goal |
| `/events give` (/fund) | Put money in the server fund: when it is full, an event starts for everyone |

### In the game: /guide

The same help is in game, in your language: type `/guide` and pick the page. This is what a player reads there on a test server (numbers are examples; your server's may differ).

#### Server events

- Server events make things better for a while: more gold from monsters and ores, bigger rewards, more battle pass XP, better shop prices.
- Next: Monster Hunt. /events shows when.

**How events work**

- During an event, what you do for its goal counts for the whole server. When the goal is reached, everyone who did at least 1% of it gets the reward. The three players who did the most win prizes at the end.

**Overdrive**

- Some events have stages: after the goal comes a bigger one. Each stage makes every boost stronger and pays the goal reward again.

**The server fund**

- Everyone can put money in the server fund (/events, or /events give 500). When it is full, Gold Rush starts for the whole server.


## For admins

Everything below is for the server's owner and staff: every command with who may use it, and every setting in `/tempest`.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/events` (/event) | Everyone | Server events: what is on, what is coming, and the community goal |
| `/events drop` | `events.admin` | Send a supply drop now, with an event's drop prizes (admins) |
| `/events extend` | `events.admin` | More or fewer minutes for the event that is on (admins) |
| `/events give` (/fund) | Everyone | Put money in the server fund: when it is full, an event starts for everyone |
| `/events list` | `events.admin` | Every event and the next starts (admins) |
| `/events start` | `events.admin` | Start an event now (admins) |
| `/events stop` | `events.admin` | Stop the event that is on (admins) |


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### Events

`/tempest` → Events. Who can change it: `tempest.admin` or `tempest.admin.events`.

Server events boost the Tempest plugins for a while. Make and schedule them in /events, Manage.

| Setting | What it does | Values |
|---|---|---|
| Events are on | Off: nothing starts, and a running event stops boosting and counting. | On or off |
| Painted icons | On: the example events, the goal and the server fund show painted pictures on /events, and the best three players get gold, silver and bronze medals; a quiet town square when no event is planned. An event of your own shows its item. Off: items and #1, #2, #3. | On or off |

#### Fishing tournaments

Events with a fishing goal: most fish, rarest catches or the biggest fish. Pick the goal in /events, Manage.

| Setting | What it does | Values |
|---|---|---|
| Points for a common fish | For the rarest-catch goal. | 0 to 1000000 |
| Points for an uncommon fish |  | 0 to 1000000 |
| Points for a rare fish |  | 0 to 1000000 |
| Points for an epic fish |  | 0 to 1000000 |
| Points for a legendary fish |  | 0 to 1000000 |

#### Telling players

How players hear about events.

| Setting | What it does | Values |
|---|---|---|
| Big title on screen | When an event starts, reaches its goal and ends. | On or off |
| Chat messages | On: everyone gets chat lines when an event is coming, starts and ends. Off: no event chat lines; titles and sounds have their own switches. | On or off |
| Sounds | On: everyone hears a sound when an event is coming, when it starts, and when a goal or stage is reached. | On or off |
| Warn before a start (minutes) | Players are told this long before a scheduled event. 0: not told. | 0 to 120 |
| Show on the board | The event, its time left and the goal on the Tempest board (players can hide it in /board). | On or off |
| Chat tag | Tag | Text |
| Tag colour | The colour of the events' tag word in front of their chat messages. | A colour |

#### Server fund

Players put money in together; when it is full, the event below starts for everyone. The money leaves the economy.

| Setting | What it does | Values |
|---|---|---|
| Server fund | On: players give money to the server fund with /events give <amount>. When it is full, the event below starts for everyone, at once or as soon as the event that is on ends. | On or off |
| Event it starts | The event that starts when the server fund is full. Make and change events in /events, Manage. | Gold Rush, Monster Hunt, XP Frenzy, Market Day, Lucky Hour |
| Money to fill it | How much money the players must give together. When it is full the event starts and the fund starts again from 0. The money leaves the economy. | 1 to 1000000000 |
| Tell everyone about gifts of (% of the fund) | 0: never. | 0 to 100 |

#### Lucky events

Now and then, by chance, an event starts by itself while nothing else is on.

| Setting | What it does | Values |
|---|---|---|
| Lucky events | On: once an hour there is a chance the event below starts by itself, when no other event is on. | On or off |
| Which event | The event a lucky roll starts. | Gold Rush, Monster Hunt, XP Frenzy, Market Day, Lucky Hour |
| Chance each hour (%) | The chance, checked once an hour, that a lucky event starts. 10: about one every 10 hours. | 0 to 100 |
| Players online at least | Fewer players online: no lucky event, so nobody misses it. | 0 to 500 |

#### Supply drops

Crates an event drops near players, shown on the map, for whoever reaches them first.

| Setting | What it does | Values |
|---|---|---|
| Supply drops | Off: events that drop supplies run without them. | On or off |
| At most at once |  | 1 to 20 |
| Nearest to the player (blocks) |  | 10 to 1000 |
| Farthest (blocks) |  | 10 to 2000 |
| Minutes before one goes |  | 1 to 240 |
