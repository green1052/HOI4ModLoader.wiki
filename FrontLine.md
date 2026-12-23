# Front Line

Does the front line micro a player would do by hand, with the battle plan UI's own commands (multiplayer works).
- Divisions taken off a front go back onto it once their job is done.
- Yours are remembered in `cache\frontline_held.txt`, so a loaded save puts them back on their battle plan.
- Divisions in combat are never picked.

**Rotation**
- A worn-out division in contact rests a few provinces back while another holds its province.
- At most `MaxRestingPercent` (25) of a front rests at once.
- It returns once recovered, or after two weeks if it can't recover.

**Plugging**
- A defence being lost gets fresh divisions that can reach it in time; two if it falls within a day.
- Being lost: the attacker is past `LosingPercent` (50) of the battle, or the defender's organisation runs out within two days.
- **Thicken:** a line province facing more than twice its divisions gets one more before the attack.
- Plugs stay while enemies stand next to it, a week at most.

**Escape and breakout**
- **Escape:** divisions in a salient whose way back narrows to a one- or two-province neck pull back before the pocket closes. One stays in each province it held alone.
- **Breakout:** divisions already cut off attack together along the shortest way out, once most are out of supply.

**Attack**
- Empty enemy provinces next to the line are taken by a fresh division.
- Surrounded enemy divisions are attacked only with at least as many fresh divisions.
- Target order: closing a pocket, then victory points, supply hubs, airfields and ports, then shortening the front.
- Skipped: provinces our supply couldn't follow, and worthless ones that lengthen the front.
- Divisions on a beachhead without a port go for the nearest enemy port.
- **Mop-up:** enemy divisions in a pocket or behind our lines are finished off by any fresh divisions around them that outgun them.
- **Assaults:** an enemy province our neighbouring fresh divisions outgun twice over (`AttackOdds`, 200) is attacked by all of them, each province keeping one.
  - Your divisions assault only on a running battle plan.
  - `AttackOdds = 0` turns off assaults and mop-up.

**Fire brigade**
- Each front keeps one armored or motorized reserve per four line provinces (up to four), a province behind the line.
- Where the enemy breaks in, the nearest reserves counterattack, then return to their post.
- An AI country without spare mobile divisions uses infantry.

**Depth defence**
- Key line provinces (ports, victory points, river crossings, cities, mountains) get a second division a province behind them.

**Shuffle**
- A losing front gets spare fresh divisions from quiet fronts. They go back a day after the crisis.
- Meanwhile fresh divisions near the crisis pin idle enemy stacks with cheap attacks, so they can't be shifted in.
- A front facing only an encircled pocket keeps twice the pocket's divisions; the rest go to the army's main front.

**Cordon** (with Plugging)
- Around a breach of the last two days, our empty provinces are manned: its shoulders and tip, four a turn.
- The breakthrough hits a wall and its corridor stays narrow. Wall divisions hold a week at most.

**Lure** (AI only, with Apply to AI)
- An AI defence being lost is let go instead of plugged, to draw the attacker into a salient.
- Only when both shoulders hold and fresh mobile divisions are near to cut it off.

**Battle plan keys** (`BattlePlanKeys`, on)
- **Ctrl+Alt+E** activates every battle plan of all your armies and army groups; **Ctrl+Alt+H** halts them.

**Operations** (`OperationKeys`, on)
- **Blitz:** select an army (or divisions near the line) and press **Ctrl+Alt+B**.
  - Its fresh armored and motorized divisions break through the weakest enemy sector and push toward a deep objective.
  - Its infantry holds the corridor behind them.
- **Pincer:** select two armies or an army group and press **Ctrl+Alt+P**.
  - Two spearheads meet at the same objective behind the enemy; the infantry then holds the ring for a week.
- During both, other fresh divisions pin enemy stacks next to the breakthrough.
- An operation ends when its objective is taken, the corridor is cut, a wing's spearheads are worn out (`SpearheadOrganisation`, 35), the advance stalls, or you press the key again.
- Its divisions then go back onto their battle plan. A loaded save forgets running operations.
- The map shows an arrow per spearhead (red: blitz, orange: pincer). The log says why an operation didn't start.

**Your divisions stay put** (`PlayerRepositions`, off)
- While off, Front Line doesn't move your divisions off your battle plans to stand elsewhere (depth defence, fire brigade, shuffles, cordons).
- It still acts where they stand (rotation, plugging, escape, breakouts, attacks) and on the operation keys.

**Apply to AI** (`ApplyToAI`, off, single player)
- AI countries get the same micro with the same settings, plus the lure, but not rotation, hotkeys or operations.
- AI Assist's own versions of these stand aside meanwhile. Without AI Assist, the AI's regrouping may take divisions back.

Settings: every threshold, each feature on/off.
