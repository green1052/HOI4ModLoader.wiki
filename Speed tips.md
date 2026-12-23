# Speed tips

Game options only, no plugin needed (measured at speed 5 in a 1936 save):
- At speed 5 the game runs one game hour per frame (several with the [[Performance engine]] on), and the simulation, not the graphics card, sets the pace. Lowering graphics settings or raising `max_refresh_rate` in `settings.txt` (`Documents\Paradox Interactive\Hearts of Iron IV`) changed nothing there.
- The `-render_thread` launch option (Steam → Properties → Launch options; DirectX 11) draws the screen beside the next hour's simulation instead of after it. It is an undocumented game option: if you see glitches, take it out.
- Turn vsync off: with it on, speed 5 waits for the monitor.
- Autosaves pause the game while they write. Binary saves (`save_as_binary=yes` in `settings.txt`) halve that; a longer autosave interval (Settings → Game) removes most of it.
- Keep the game window in front: in the background the game slows itself down.
