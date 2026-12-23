# Multiplayer

- Other players see vanilla. Only interface files change, not the checksum, so players without the loader can join.
- Plugins like the queues and auto construction send the same commands a player's clicks would.
- These switch off in a multiplayer lobby and back on in single player: field marshals holding air wings and railway guns (spread over his armies instead), railway gun positioning, Front Line's Apply to AI, Intelligence's operative drag, the single-player plugins, and the [[Performance engine]]'s AI scheduling, read-only and decision caches and daily concurrency.
- Settings changed during a multiplayer session, and rebuilt plugin DLLs, take effect back in single player.
