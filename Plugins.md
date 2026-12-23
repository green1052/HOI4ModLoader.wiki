# Plugins

| Plugin | What it does | Multiplayer |
|---|---|---|
| [Queues](#queues) | National focus and research queues: Shift+click to reserve, numbers show the order | ✅ |
| [Auto Construction](#auto-construction) | Auto construction targets per building, auto supply, auto production | ✅ |
| [Front Line](https://github.com/green1052/HOI4ModLoader/wiki/FrontLine) | Front line micro (rotation, plugging, cordons, escape, attacks, reserves) plus battle plan and operation (blitz, pincer) hotkeys | ✅ |
| [Army Support](https://github.com/green1052/HOI4ModLoader/wiki/ArmySupport) | Air wings and railway guns for field marshals, railway gun positioning, airbase capacity, auto rebase, auto aggressiveness and day/night, auto ground crews and aces, paradrops and invasions to several targets with auto support, battle plan keys for them, army organizer | ✅ (field marshals: spread over armies; railway gun positioning: single player) |
| [Checksum Patcher](#checksum-patcher) | Keeps achievements with mods | ✅ |
| [Fonts](#fonts) | The game's text in an installed font or a .ttf/.otf/.ttc file | ✅ |
| [Reroll](#reroll) | A fresh random seed at every load, so reloading doesn't replay the same dice | Single player only |
| [AI Assist](https://github.com/green1052/HOI4ModLoader/wiki/AiAssist) | Add-on for Sheep Mod: fixes AI logic its scripts can't reach | Single player only |
| [Intelligence](#intelligence) | Drag operatives in the intelligence screen's bottom bar to reorder them; finished operations clear themselves | ✅ (operative drag: single player) |
| [Discord Rich Presence](#discord-rich-presence) | Your country and the game date in your Discord status | ✅ |
| [Loc Fallback](#loc-fallback) | Mods without a translation show in English | ✅ |

Front Line, Army Support and AI Assist have a page each; the rest are described below.

## Queues
**Shift+click** a national focus or a technology to reserve it, again to unqueue it. Queued entries show their position as a number (before the focus name, or on the tech's bonus line).
- The first queued focus starts as soon as the focus slot is free; queued techs fill research slots the same way.
- Unqueueing a focus also unqueues the queued focuses that need it.
- Focuses that can no longer start are dropped; fully researched techs leave the queue.

## Auto Construction
In the construction tab, **Shift+click** a building to raise its auto construction target by 1, **Ctrl+Shift+click** by 5, **Ctrl+click** to lower it by 1, **Alt+click** to turn it off and take its lines not started yet out of the queue.
- The button shows how many are still to be built as `+N`.
- Targets are kept per country for the session, across loads.
- Missing levels are queued one per state (or province), only as many as your idle civilian factories can staff. The rest follow as factories free up, with `QueueAhead` (2) more lines waiting so a finished one is replaced at once.
- Location priority: core states, then higher infrastructure (lower first for infrastructure itself), then free building slots.

**Auto supply** (`AutoSupply`, on): where your divisions have been low on supply for a week, the fix is queued.
- A saturated hub gets its railway to the capital upgraded, or a naval base if the bottleneck is at sea.
- A cut-off hub gets a railway to the nearest connected hub.
- An area with no hub near gets a new supply hub, at most one a month.

**Auto production** (`AutoProduction`, on): military factories move one at a time from a land or air line with a big surplus to one that is short.
- Settings: surplus threshold (`SurplusPercent`, 50 % of need), `CoverDays` (60), factories moved per game day (`MovesPerTurn`, 2).
- No line is created or emptied.

## Checksum Patcher
Keeps achievements available when mods change the checksum (Ironman already works with mods). Patched in memory only.

## Fonts
The game's text in a font you choose, with no font mod to make.
- **Pick a font:** in Settings → Mods → Fonts, the Font setting's ▶ lists installed fonts; tick one. Or set `Font` in `HOI4ModLoader\config\com.green1052.fonts.cfg` to a `.ttf`/`.otf`/`.ttc` file path. Restart the game.
- At startup the game's bitmap fonts are redrawn with it, matching the original size, weight, outline and shadow.
- Characters the font lacks keep the original glyph. Map labels and a few other fonts stay as they are.
- The first start with new settings takes a few seconds (Korean: about 10). The result is cached in `HOI4ModLoader\cache\fonts`.
- Settings: `HeaderFont` (titles; empty: same font), `SizePercent` (100), `Typewriter` (off: also redraw the typewriter fonts of documents).
- An unknown font name is reported in the log, and the game's fonts stay.

## Reroll
HOI4 saves its random seed, so reloading and doing the same thing replays the same battles and events. Reroll gives every game start and save load a fresh seed.
- Combat, `random_list` and mean-time-to-happen events come out differently after a load.
- Events already scheduled before the save stay.
- Off in Ironman unless `[Reroll] InIronman = True`.

## Intelligence
The drag is single player only: the game has no command to reorder operatives, so the agency's list itself is changed (and saved with the game). Clearing finished operations sends the game's own command and works in multiplayer too.
- In the intelligence screen, drag an operative in the bottom bar to another place, as army cards are dragged: it follows the mouse and the others make room.
- A finished operation clears itself from the operations list `DismissDays` (7) game days after it finished, as closing its overview does; its outcome was already applied. 0: never.

## Discord Rich Presence
Your Discord status shows the country you play (its name for its current ideology, in the game's language), the game date, multiplayer, and the time played; the main menu outside a game.
- Needs the Discord desktop app running on the same PC.
- `ApplicationId`: Discord shows the status under a Discord application's name. It works out of the box with the project's application; to show another name, create one at [discord.com/developers](https://discord.com/developers/applications) (New Application) and paste its Application ID. Empty: off.
- The status clears within a minute after the game closes or the plugin is turned off.

## Loc Fallback
Mods without a translation show in English. Mods that already ship your language are left alone.
