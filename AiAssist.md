# AI Assist

An add-on for [Sheep Mod](https://github.com/Sheep-of-Latrobe/sheeps-mod): it fixes vanilla AI logic that the mod's scripts can't reach, with no bonuses. It does nothing without Sheep Mod. Each feature can be turned off in its settings.

**Hold the line**
- Front sizes, at war:
  - Every line province keeps a defender, and each front at least as many divisions as the enemy across it.
  - A front short of supply (under 80 %) asks for no more divisions than it has.
  - A front holding twice the enemy gives its spare divisions to fronts that are short.
  - No front asks for more than three divisions per line province.
- Divisions on a line with enemies near are not redeployed to other fronts.
- Coast and home garrisons:
  - None against enemies that hold no port.
  - Only a division per home port before a land war, for a month after its line was short, or while a war on its home border is on or coming.
  - A tenth to a third of its divisions at war on a land line, rising from 1939 to 1942 (to 35 %-50 %).
- The AI's regrouping can't take the last defender of a province next to the enemy, divisions walling in a pocket, reserves, or divisions that arrived this week.
- Free divisions walk back into empty line provinces, key ground (ports, victory points, rivers, cities, mountains) first.
- A country with divisions to spare keeps reserves behind its line that counterattack break-ins, and a second division behind key provinces.
- **Rest:** divisions worn out by fighting rest a few provinces back, a quarter of those around at most.
- **Escape:** divisions in a closing salient pull out if another division holds their province.
- Neither rest nor escape happens where the AI outguns the enemy two to one.
- A country short of divisions for its line starts no attacks and stops offensives on thin fronts, unless it outguns the enemy two to one.
- Offensives that lose most of their attacks, or push into a closing salient, are called off.
- Army HQs are kept off the fronts.

**Beach defence**
- Free divisions near a fresh enemy beachhead wall it in and attack into it at once.

**Defensive postures** (needs Hold the line)
- An AI country facing an enemy twice its power along the line (1.6x while losing ground) falls back to its *grad*: the most defensible short line before its capital.
- The grad is redrawn weekly, or moved one line back once the enemy breaks in.
- It starts no offensives (landings still go). It only attacks fought-out enemy stacks next to the line, with two or more fresh divisions.
- It ends once every enemy it fell back from stays under 80 % of its power for a week.

**Breakthrough axis**
- Local attacks keep to one axis so pushes don't zig-zag: its armoured spearhead's path, else the thinnest enemy sector.
- Off the axis, the line only makes pinning attacks.
- Close air support backs battles on the axis first.

**Strategic invasions**
- Invasions target thinly held coast near victory points, capitals, supply hubs, airfields and resources, and avoid defended or fortified beaches.
- A planned landing waits up to a week while the beach is heavily defended.

**Attack targets**
- Local attacks go for pocket-closing targets, then valuable provinces, then ones that shorten the front.
- Next to a pocket of the AI's own divisions, opening a corridor to it comes first.
- Fresh divisions also take empty enemy provinces next to the line.

**Exploitation** (needs Hold the line)
- Fresh mobile divisions drive up to four provinces through a gap in the enemy line to the most valuable province there.

**Pincers** (needs Breakthrough axis)
- Where the enemy masses divisions, the axis splits into two arms that close behind the mass.

**Feints** (needs Breakthrough axis)
- Before a new main push, local attacks hit a strong enemy province elsewhere for 36 hours to draw its reserves.

**Offensive timing** (needs Hold the line)
- A battle plan's offensive waits while:
  - its divisions average under 60 % organisation, or over 30 % are still moving up;
  - the enemy holds over 70 % of the air over them, or most stand in mud;
  - the line ahead is fortified and they don't outgun it two to one;
  - one of them is in a closing salient;
  - the army's last offensive failed in the last three days.
- **Battle odds:** each target is rated with the game's own combat rules. If more attacks are predicted lost than won, the offensive waits.

**Armor terrain**
- Armored and motorized divisions don't attack into terrain or across rivers that cripple them.

**Supply-aware attacks**
- Local attacks skip provinces the attackers couldn't be supplied in (`SupplyAwareMinPercent`, 25 %), unless they close a pocket.

**Air retreat**
- Planes leave regions where the AI keeps losing the air war badly.

**Bombing targets**
- Strategic bombers favour enemy regions next to the land front over ones far behind it.

**Air training**
- Green air wings train instead of flying idle missions: at peace any wing, at war fighters over quiet regions.
- At most half of a country's wings train at once. Carrier wings never do.

**No fronts on bystanders' borders** (with Hold the line)
- AI fronts facing only countries that are no threat get no divisions, so they go where a war is or may come.
  - No threat: one its AI strategies don't target, a faction member, or a neutral too small to attack.
  - Countries it expects a war with, their guarantors and rivals always keep a front.
- An ally's colonial front overseas gets no divisions either, except a small expeditionary force (up to a tenth) when that ally is losing ground there.

**Break off losing attacks**
- An AI attack it is clearly losing is broken off, and the province isn't attacked again for three days.
- Pocket-closing attacks, feints and divisions another plugin runs are left alone.

**Stable leaders**
- The AI no longer takes a general or field marshal from an army or army group he commands.

**Army training**
- AI armies with nothing to do (at war: no front, no fighting, over 70 % strength) train their divisions up to regular.
- None trains while the AI expects a war.

**Naval training**
- Idle AI task forces train at peace until their ships are regulars, unless the AI expects a war.

**Shore bombardment**
- At war, idle task forces with guns or carriers support the country's coastal land battles from the next sea, one per battle within 6 sea provinces.

**Production lines**
- A small factory cut to an efficient line (35 %+) is held for `StickyDays` (30) days.

**Refit priority**
- Reinforcements and new equipment go to front-line divisions first.

**New divisions** (part of Hold the line)
- New divisions go where they are needed most: the grad's holes, then empty line provinces, then the most thinly held front.

**Invasion escort** (part of Strategic invasions)
- The sea regions on a planned landing's route get twice the fighters and naval bombers.

**Encirclement**
- Enemy salients with a neck of one to three provinces, cutting off 3+ enemy divisions, are cut at the neck by both flanks.

**Railway guns**
- Railway guns go to the armies on the breakthrough axis first.

**Supply hubs**
- Where AI divisions are low on supply, the railway from their hub to the capital is upgraded.
- From 1941, AI countries with 60+ civilian factories also build a hub where their divisions starve with none near.

**Ground crews**
- The AI spends spare command power (keeping 50) on More Ground Crews in its two hardest-fought air regions, which vanilla's AI never uses.
