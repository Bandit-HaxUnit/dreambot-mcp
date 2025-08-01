# org.dreambot.api.methods.world.World

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/world/World.html)

Created by Nezz on 1/5/2015.


## Methods

- ` java.lang.String getDescription()` — 
- ` Location getExactLocation()` — Gets the exact Location of the world
 Checks for US East vs US West
- ` java.lang.String getHost()` — 
- ` Location getLocation()` — Gets the Location of the world
 Does not check between US East and US West
- ` int getLocationValue()` — Gets the location value of the world.
- ` int getMask()` — 
- ` int getMinimumLevel()` — Gets the minimum level required for the world, 0 if no minimum level.
- ` int getPing()` — 
- ` int getPopulation()` — 
- ` java.lang.String getRealHost()` — 
- ` int getRealId()` — Gets the real ID of the world, less than 300
- ` int getRealID()` — Deprecated. see getRealId()
- ` int getWorld()` — Gets the ID of the world, greater than 300
- ` boolean isBeta()` — 
- ` boolean isDeadmanMode()` — Checks if the world is deadman mode
- ` boolean isF2P()` — Checks if the world is a F2P world
- ` boolean isFreshStart()` — Checks if the world is a Fresh Start world
- ` boolean isHighRisk()` — Checks if the world is High Risk
- ` boolean isLastManStanding()` — 
- ` boolean isLeagueWorld()` — 
- ` boolean isMembers()` — Checks if the world is a Members only world
- ` boolean isNormal()` — Normal checks to not be:
 Deadman Mode, Tournament World, League World, PVP, High Risk, Speed Running,
 Target World, PVP Arena, Suspicious (New/Unknown/Testing types), Beta, Fresh Start
- ` boolean isPVP()` — Checks if the world is PVP
- ` boolean isPvpArena()` — 
- ` boolean isSpeedRunning()` — 
- ` boolean isSuspicious()` — 
- ` boolean isTargetWorld()` — 
- ` boolean isTournamentWorld()` — 
- ` void setBeta ​(boolean beta)()` — 
- ` void setDeadmanMode ​(boolean deadmanMode)()` — 
- ` void setDescription ​(java.lang.String description)()` — 
- ` void setFreshStart ​(boolean freshStart)()` — 
- ` void setHighRisk ​(boolean highRisk)()` — 
- ` void setHost ​(java.lang.String host)()` — 
- ` void setLastManStanding ​(boolean lastManStanding)()` — 
- ` void setLeagueWorld ​(boolean leagueWorld)()` — 
- ` void setLocation ​(int location)()` — 
- ` void setMask ​(int mask)()` — 
- ` void setMember ​(boolean member)()` — 
- ` void setMinLevel ​(int minLevel)()` — 
- ` void setPing ​(int ping)()` — 
- ` void setPopulation ​(int population)()` — 
- ` void setPVP ​(boolean PVP)()` — 
- ` void setPvpArena ​(boolean pvpArena)()` — 
- ` void setRealHost ​(java.lang.String realHost)()` — 
- ` void setRealId ​(int id)()` — 
- ` void setSpeedRunning ​(boolean running)()` — 
- ` void setSuspicious ​(boolean suspicious)()` — 
- ` void setTargetWorld ​(boolean targetWorld)()` — 
- ` void setTournamentWorld ​(boolean tournamentWorld)()` — 
- ` java.lang.String toString()` — Gets the String value of the world, example: W330
