# Holograms

Floating text and top lists.

## For players

Holograms are the floating signs, top lists and pictures the admins put up around the server. Players have no
commands for them; there is nothing to set up. What you can do with them:

- **Read them in your language.** Text from the Tempest plugins is shown in the language your game is set to.
- **Check the top lists.** A hologram such as "Richest players" updates by itself: the richest, the top earners, the
  biggest wins, quest points, the battle pass and more. First place can stand on top as a statue, in their own look.
  Get there and it is you.
- **Use the clickable ones.** When a hologram can be used, "Press [F] to use" shows as you look at it. Pressing it runs
  what the admins chose: open a menu, teleport you, give you a message. Some only work for players with a rank, and some
  make you wait a few seconds before you use them again.
- **Live numbers** on them (the lottery pot, the time left in an event, your own balance) are filled in for you, so two
  players can read different numbers on the same sign.

Holograms only appear while you are near them and cost your game nothing when you are not.


## For admins

Everything below is for the server's owner and staff: every command with who may use it, and every setting in `/tempest`.

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/holo` (/hologram, /holograms) | `holograms.admin` | Floating text: list, create, edit, move or delete holograms |
| `/holo boards` (/tops) | `holograms.admin` | List the top lists a hologram can show |
| `/holo clicktest` | `holograms.admin` | Put up three click boxes to test the F prompt |
| `/holo copy` | `holograms.admin` | Copy a hologram to where you stand |
| `/holo create` | `holograms.admin` | Make a hologram where you stand |
| `/holo delete` (/remove) | `holograms.admin` | Delete a hologram |
| `/holo deletepicture` | `holograms.admin` | Delete a picture no hologram shows |
| `/holo download` (/fetch) | `holograms.admin` | Fetch a picture from an https link |
| `/holo edit` | `holograms.admin` | Change a hologram's text |
| `/holo menu` (/gui) | `holograms.admin` | Open the hologram menu: teleport to, edit and delete holograms |
| `/holo move` | `holograms.admin` | Move a hologram to where you stand |
| `/holo picture` (/image) | `holograms.admin` | Show a picture where you stand |
| `/holo pictures` (/images) | `holograms.admin` | List the pictures holograms can show |
| `/holo renamepicture` | `holograms.admin` | Give a picture a new name (holograms that show it follow) |
| `/holo stats` | `holograms.admin` | Show how holograms are doing: pieces, sendings, drawing time |


## Settings

Every setting is changed in game with `/tempest` and saved at once; nothing needs a restart. Amounts of 0 are off unless the setting says otherwise.

### Holograms

`/tempest` → Holograms. Who can change it: `tempest.admin` or `tempest.admin.holograms`.

Floating text from /holo and from other plugins (crate blocks).

| Setting | What it does | Values |
|---|---|---|
| Show holograms | Off: no floating text or floating items, from any plugin. | On or off |
| Seen from (blocks) | Shown only to players this close; each hologram can have its own in /holo menu. | 8 to 256 |
| Line spacing (blocks) | The gap between two lines of one hologram. | 0.15 to 1 |
| Refresh placeholders (seconds) | How often {placeholders} and top lists update (0 = never). | 0 to 600 |
| Refresh coloured text (seconds) | Coloured holograms with placeholders or top lists are drawn again at most this often. Each time, players in that world load textures again (a short stutter), so slower is smoother. | 15 to 3600 |
| Pictures from links | Admins may fetch pictures from https links in /holo menu. Off: only files in universe/mods/holograms/pictures. | On or off |
| Pictures in empty lists | A painted picture in /holo menu while there are no holograms. Off: only the text. | On or off |

#### Free edition

The Pro edition adds: any number of holograms and top lists, pages that take turns (a line of ---), animated pictures (GIFs play).
