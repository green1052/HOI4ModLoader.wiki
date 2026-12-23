# Performance engine

Speed-ups for the game itself, ported from [HOI4-MT](https://github.com/YuKiHipper/HOI4-MT) and built into the loader, so the game folder gets no extra files: C# in the core, and only the heap takeover in `version.dll`. On by default; the parts that change the order things run in are single player only.
- **Memory:** the game's heap functions run on mimalloc instead of the game's own allocator. This is the one native part: these hooks run on every thread at any moment, where calling into .NET could wait on its garbage collector.
- **Threads:** the game's thread count follows the CPU layout; each worker thread and the main thread keep to their own core. Work is cut into chunks that fit the workers, as many workers wake as there are tasks, and a worker about to sleep first waits briefly for work.
- **Read-only caches** (single player): during the supply and AI passes, the results of adjacency-rule and decision checks are reused, and AI work is handed out longest first.
- **Speed 5 frame pacing** (single player): up to `MaxTicksPerFrame` (6) game hours run in one drawn frame while they fit in `FrameBudgetMs` (42). It stops at a day boundary (`StopOnDaily`), on input, on pause and while a modal window is up. The frame rate drops on purpose: the game draws less often to simulate more.
- **Alerts and daily updates** (single player): at speed 5 the alerts are updated at most every `AlertIntervalMs` (100) ms; the navy's daily update runs beside the air's (`DailyConcurrency`).
- **Start-up and saves:** file look-ups in the game folder and the Steam workshop folder are answered from a cache until the first game hour. Saves are compressed and decompressed with zlib-ng; only the nine zlib stream functions the game calls go through it, its other zlib calls stay as they are.
- **Lookups:** integer square roots come from a table of the game's own answers; a modifier's value is found without branches and a variable with SIMD.
- Windows power throttling is switched off for the game process.

Settings are the `[Perf]` section of `HOI4ModLoader\config\HOI4ModLoader.cfg`: by hand, at the next start, not in the Mods tab. Each feature has its own switch, `Enabled = False` turns the whole engine off. If the game crashes or misbehaves with it on, turn it off there. Each part is installed on its own and rolled back alone when it fails. The `perf:` lines of `HOI4ModLoader\LogOutput.log` say which went in (`perf: <part>: ...` when one failed); `perf: 0x...` is the mask of those running.

Known limits:
- Only nine of the game's zlib entry points (the stream functions) are bridged to zlib-ng; its other zlib calls keep the game's own zlib.
- Speed 5 pacing lowers the frame rate on purpose.
- Every other hook is managed code: a hot one pays a native→managed transition on every call and can stall while a .NET garbage collection runs. `MathTable`, `SimdLookups` and `ReadonlyCache` switch the hottest of them off.
- In multiplayer the AI scheduling, the read-only and decision caches and the daily concurrency are off. The switch follows the loader's 250 ms multiplayer check, so a session entered from the menu is caught up to 250 ms later.

For mod developers, no game address is hardcoded: every hooked function is a `[Signature]` the test suite checks, struct offsets are read from the game's code at start, the frame pacing, the caches and the lookups test their logic at install and stay off when it fails, and the modifier and variable lookups compare with the game's own answers for their first 65536 calls. Each switches its feature off when it fails. Details: [docs/development.md](https://github.com/green1052/HOI4ModLoader/blob/master/docs/development.md#performance-engine).
