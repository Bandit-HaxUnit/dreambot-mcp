# org.dreambot.api.methods.world.Worlds

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/world/Worlds.html)

Created by Nezz on 1/5/2015.


## Methods

- `static java.util.List< World > all()` — Gets a List of all the worlds
- `static java.util.List< World > all ​( Filter < World > filter)()` — Returns a List of all worlds that match the given Filter
- `static void clearWorlds()` — Clears the world list and sets it to null
- `static java.util.List< World > f2p()` — Returns a list of f2p Worlds
- `static World getCurrent()` — Gets your current world
- `static int getCurrentWorld()` — 
- `static Location getExactLocation ​( World w)()` — Uses the world hopper widgets in game to determine real location of a given world.
- `static World getMyWorld()` — Deprecated. see getCurrent()
- `static java.util.List< World > getNormalizedWorlds()` — Gets a list of normalized Worlds
 Normalized meaning not: pvp, deadmode, tournament, twisted leauge, last man standing, bounty hunter, or high risk.
- `static World getRandomWorld()` — Gets a random world from all the worlds
- `static World getRandomWorld ​(java.util.List< World > worlds)()` — Gets a random World from a given List
- `static World getRandomWorld ​( Filter < World > worldFilter)()` — Gets a random World that matches the given Filter
- `static World getWorld ​(int world)()` — Gets a World object according to the given world number
- `static World getWorld ​( Filter < World > filter)()` — Gets the first World that matches the filter
- `static java.util.List< World > highRisk()` — Gets a list of high risk worlds
- `static java.util.List< World > members()` — returns a List of members only worlds
- `static java.util.List< World > noMinimumLevel()` — Gets a list of worlds with no required level
- `static java.util.List< World > pvp()` — Gets a list of pvp worlds
- `static void refresh()` — 
- `static void updatePing ​( World w)()` — 
