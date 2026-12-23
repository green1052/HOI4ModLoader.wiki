# Start-up speed

- **Prefetch:** each start records the files the game opens in its first two minutes (`HOI4ModLoader\cache\prefetch.txt`) and reads them ahead at the next start. An empty `HOI4ModLoader\no-prefetch` file turns it off.
- **Signature cache:** the loader's code lookups are cached per game exe (`HOI4ModLoader\cache\signatures-*.txt`).
- **Profiler:**
  - An empty `HOI4ModLoader\profile-startup` file makes the next start write `HOI4ModLoader\startup-profile.txt` (the first 150 s).
  - Creating `HOI4ModLoader\profile-now` while the game runs profiles the next 60 s into `profile-<tick>.txt`, with a section for the main thread alone (it sets the game's speed).
