# Town projects

Buildings the players build together.

## For players

Town projects are buildings the whole server builds together. An admin marks a plot with a building's plan, and
every stone, plank and coin players donate goes up as real blocks right away, so everyone sees the town grow.

### How to start

- Type **`/projects`**: every building under way, what it still needs and how far it has come. Building sites can also
  show on your world map (M).
- Gather what a project needs and press **GIVE**: it hands over what you carry of that item, up to what is still
  needed. On servers that allow it, coins can be given too.

### Why help

- **The town unlocks things** when buildings are finished: a bank that pays interest, a market for player stalls, more
  jobs. `/town` shows what each building unlocks (see [Town](guide-town.html)).
- **Finish rewards**: on some servers everyone who gave at least a set share gets a reward when the building is done.
- Donations count towards contractor ranks, party renown and, where the town has a mayor, becoming mayor.

### Staying safe

- A plot under construction cannot be changed by hand, and creatures and explosions cannot break it.
- If a block would land on you, you are moved aside. `/projects out` takes you out of a plot.
- If a project is cancelled, everything given to it goes back.

### Commands you use

| Command | What it does |
|---|---|
| `/projects` (/project) | See the town projects and donate to them |
| `/projects out` | Leave a plot under construction |

### In the game: /guide

The same help is in game, in your language: type `/guide` and pick the page. This is what a player reads there on a test server (numbers are examples; your server's may differ).

#### Town projects

- The town builds together: every donation raises the building on its plot, block by block.

**Donating**

- /projects shows what each project needs. GIVE hands over what you carry, up to what is still needed.

**Staying safe**

- Plots under construction cannot be changed by hand. If a block would land on you, you are moved aside; /projects out takes you out of a plot. A cancelled project gives everything back.


## For admins

Everything below is for the server's owner and staff: every command with who may use it, and every setting in `/tempest`.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/projects` (/project) | Everyone | See the town projects and donate to them |
| `/projects after` | `projects.admin` | Open a project for donations only after another one is finished |
| `/projects cancel` | `projects.admin` | Cancel a project: everything goes back |
| `/projects coins` | `projects.admin` | Set the coin goal of a project |
| `/projects finish` | `projects.admin` | Finish a project now: the whole building goes up |
| `/projects list` | `projects.admin` | List every project |
| `/projects lostfound` | `projects.admin` | What the chests of buildings that came down held |
| `/projects lostfound take` | `projects.admin` | Take everything in the lost and found |
| `/projects material` | `projects.admin` | Change a material of a project (0 takes it off) |
| `/projects new` | `projects.admin` | Pick a prefab and place a new project |
| `/projects out` | Everyone | Leave a plot under construction |
| `/projects pause` | `projects.admin` | Pause a project |
| `/projects place` | `projects.admin` | Go back to the plot you are placing |
| `/projects plan` | `projects.admin` | Mark a plot for a prefab where you stand |
| `/projects prefabs` | `projects.admin` | Find prefabs by name |
| `/projects rebuild` | `projects.admin` | Build a project again from nothing on the same plot |
| `/projects remove` | `projects.admin` | Take an ended project off the list |
| `/projects resume` | `projects.admin` | Go on with a paused project |
| `/projects reward` | `projects.admin` | Add a console command run for each donor at the end |
| `/projects rewarditems` | `projects.admin` | Pro: items every donor gets at the end (none clears them) |
| `/projects season` | `projects.admin` | Choose what a new town season does with a project |
| `/projects start` | `projects.admin` | Start the project on the marked plot |
| `/projects stop` | `projects.admin` | Stop a project: what stands stays |


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### Projects

`/tempest` → Projects. Who can change it: `tempest.admin` or `tempest.admin.projects`.

Players donate items and coins, and a building rises block by block on a marked plot. Make one with /projects new: pick a prefab, move its ghost, start.

| Setting | What it does | Values |
|---|---|---|
| Projects are on | Off: no donations, and the builders rest. Plots keep their guard, money and items. | On or off |
| Blocks placed each second | How fast donated blocks go up. Lower it if a big plot slows the server. | 4 to 2000 |
| Move players out of the way | On: a player a block would land on goes to the nearest safe spot beside the plot. Off: the block waits until they step away. | On or off |

#### Taking buildings down

When a building comes down: built again (BUILD AGAIN, a new town season), taken down, or cancelled.

| Setting | What it does | Values |
|---|---|---|
| Items in its chests | What happens to the items in a building's chests, barrels and other containers when it comes down. Kept for admins: /projects lostfound lists them and /projects lostfound take gives them to you. Dropped: on the ground beside the plot. | Kept for admins, Dropped beside the plot, Lost |
| Plots cleared at the same time | 0: any number. A new town season clears many plots at once: fewer at a time keeps a big town from slowing the server. | 0 to 50 |
| Load faraway plots to clear them | On: a plot nobody is near is loaded so it is cleared at once. Off: it is cleared when a player comes near. | On or off |

#### New projects

Used when a project starts. Change one project with /projects material and /projects coins.

| Setting | What it does | Values |
|---|---|---|
| Materials asked for (%) | 100: one item for each block of the building. | 1 to 1000 |
| Different items asked for | The most used come first. What only creative mode has is never asked for. Lower this for a shorter list: what is left out, like a single door, goes up for free at the end. | 1 to 64 |
| Share paid by coins (%) | With a coin goal: how much of the building the coins pay for. | 0 to 100 |
| Any item of the same kind counts | On: any wood planks count for the planks asked for. The building keeps the blocks of its plan, and a project's page changes this. | On or off |
| Keep water on the plot | For docks and wells: water that stands on the plot stays, and the blocks of the building go in around it. The placing panel can choose for each project. | On or off |

#### Telling players

What everyone sees.

| Setting | What it does | Values |
|---|---|---|
| Announce finished buildings | On: everyone gets a chat line when a town project is finished, with how many players helped. It also goes to Discord when that is set up. | On or off |
| Progress text over the plot | Needs Tempest Holograms. | On or off |
| Show the finished building as a ghost | A see-through plan stands on the plot, and the real blocks fill it. Off: no project shows one, whatever is set for it. | On or off |
| Ghost of a new project | Off: nothing shows on the plot, and real blocks appear as people donate. The placing panel can choose for each project, and so can a project's own page. | Everyone, Only players in creative mode, Off: real blocks only |
| New projects cannot be walked through | Invisible solid blocks hold the walls that are still to come, so the plan feels solid. Only for a plan everyone sees. Doorways stay open, and a project's page changes it. | On or off |
| Frame around a plot under way | Everyone near sees where a site is, even with its plan hidden. | On or off |
| Pictures in empty lists | A painted picture on /projects when there is no project. Off: only the text. | On or off |
| Colour of the frame | The colour of the frame around a plot that is being built. | A colour |
| How far the frame shows (blocks) | Players farther away than this do not see the frame. | 16 to 512 |

#### Pro edition

Thank you for supporting Projects.


### Placing

`/tempest` → Placing. Who can change it: `tempest.admin` or `tempest.admin.placing`.

#### The look

What an admin starts with in the placing panel. The VIEW tab changes the ghost, the box and the other plots while placing.

| Setting | What it does | Values |
|---|---|---|
| Ghost of the building | The game's own see-through copy of the building. Everyone near sees it. Off: only the outline, which only the admin sees. | On or off |
| Largest building with a ghost (blocks) | A bigger one starts without its ghost, as all of it is sent to everyone near. It can still be switched on in the panel. | 100 to 400000 |
| Outline of the plot | On: the placing panel starts with the outline of the plot shown. Only the admin who places sees it. | On or off |
| Outline thickness (blocks) | How thick the outline's lines are. The site frame uses it too. | 0.02 to 1 |
| Colour when it fits | The outline's colour while the building can go where it is. | A colour |
| Colour when it does not | The outline's colour while something is in the way. | A colour |
| See-through box over the plot (%) | How solid the coloured box around the plot is. 0: no box. | 0 to 100 |
| Name and size over the plot | While placing, the building's name, its size and whether it can start there float over the plot. Needs Hytale Update 8. | On or off |
| Show the plots nearby | Outlines of the other projects, to line a street up. | On or off |
| Colour of the plots nearby | The outline colour of other projects' plots near the one being placed, so they do not overlap. | A colour |
| Red blocks where it goes into something | Only the admin sees them. They show what the building would replace, and in a second colour what stops it from starting. | On or off |
| Colour of those blocks | The colour of the blocks the building would replace. | A colour |
| Colour of what stops it | The colour of the blocks that stop the building from starting where it is. | A colour |
| How solid those blocks look (%) | How solid the coloured blocks look. Low: see-through, high: solid. | 5 to 100 |

#### Moving

How the plot moves.

| Setting | What it does | Values |
|---|---|---|
| Step sizes | The sizes the STEP button goes through, in blocks, such as 1, 5, 10, 25. | Text |
| Start on the ground | A new plot settles where it fits the land best. Off: it starts at the admin's feet. | On or off |
| How far AIM reaches (blocks) | AIM moves the plot to the block the admin looks at. It finds blocks up to this far away. | 8 to 256 |
| Gap left by BESIDE (blocks) | BESIDE moves the plot right next to the nearest other plot, with this many blocks between them. 0: wall to wall. | 0 to 64 |
| Turn key | "Turn the plot right" in the game's Settings, Controls: an admin binds it to a key of their own, then turns the plot a quarter with the panel closed. Needs Hytale Update 8. | On or off |

#### The camera

The views of the placing panel.

| Setting | What it does | Values |
|---|---|---|
| View to start in | The camera the placing panel opens with: the admin's own eyes, straight down from the top, or from an angle. | Normal, From the top, From an angle |
| Closest zoom (blocks) | How close the top and angled views can zoom in. | 4 to 64 |
| Farthest zoom (blocks) | How far the top and angled views can zoom out. | 4 to 256 |
| Zoom step (blocks) | How much one click on zoom in or out moves the camera. | 1 to 64 |
| Zoom to start at (blocks) | A big building starts farther away, so all of it is in view. | 4 to 256 |
