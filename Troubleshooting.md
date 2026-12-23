# Troubleshooting

- **".NET 10 Runtime (x64) not found" message:** install the .NET 10 Runtime (x64). The game still starts, without mods.
- **A plugin does nothing:** check `HOI4ModLoader\LogOutput.log`. Plugins made for a game version (1.20.2.1) don't load on another; `[General] IgnoreGameVersion = True` in the plugin's config loads them anyway (may crash). Only Checksum Patcher and Fonts are not tied to a game version, so they load on any.
- **The game crashed:** `HOI4ModLoader\crash.log` names the code that faulted (and the plugin hook, if any). Include it with a bug report. With the [[Performance engine]] on, `[Perf] Enabled = False` in `HOI4ModLoader\config\HOI4ModLoader.cfg` turns it off, to see whether it is the cause.
- **UI elements missing or broken:** other mods replacing the same interface files (settings window, main menu, construction tab, intelligence agency, army group card, battle plan tools) can conflict. The loader's versions win.
- **Turning a plugin off:** use the Mods tab, or set `Enabled = False` in `config\<plugin id>.cfg`.
- **The log:** `HOI4ModLoader\LogOutput.log` rolls over to `LogOutput.old.log` past 20 MB. `[Debug] VerboseLog = True` in `HOI4ModLoader\config\HOI4ModLoader.cfg` logs every Front Line move and AI Assist front change (very long).
- **What do Front Line and AI Assist do?** `[Debug] AiActionArrows = True` in `HOI4ModLoader\config\HOI4ModLoader.cfg` flashes a map arrow for each front line action they take. Arrows show once the game has drawn one of its own (select a unit).
