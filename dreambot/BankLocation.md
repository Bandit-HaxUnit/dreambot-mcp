# org.dreambot.api.methods.container.impl.bank.BankLocation

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/container/impl/bank/BankLocation.html)

Generates an Area around the center Tile based on radius


## Methods

- `static boolean blacklist ​( BankLocation location)()` — 
- `static void clearBlacklistedLocations()` — 
- `static void clearOld()` — 
- ` Area getArea ​(int radius)()` — Generates an Area around the center Tile based on radius
- ` BankType getBankType()` — Gets the BankType
- ` Tile getCenter()` — Gets the center Tile of the bank
- ` Condition getCondition()` — Gets any requirements needed to access this bank
- `static BankLocation getNearest()` — 
- `static BankLocation getNearest ​( Tile tile)()` — Gets the nearest BankLocation to the tile
- `static BankLocation getNearest ​( Tile tile,
          boolean includeTeleports)()` — Gets the nearest BankLocation to the given Tile
- `static BankLocation getNearest ​( Entity entity)()` — Gets the nearest BankLocation to the entity
- `static BankLocation getNearestEuclidean ​( Tile tile,
                   boolean ignoreRequirements)()` — Gets the nearest bank location to the entity based on euclidean distance getNearest(Tile) will check against web paths to find more exact distances, so takes longer
 This method should be quicker call, while possibly being less precise.
- `static java.util.List< BankLocation > getSortedValidLocations ​( Tile nearest)()` — 
- `static java.util.List< BankLocation > getSortedValidLocations ​( Entity nearest)()` — 
- ` Tile getTile()` — Gets tile of the object.
- `static java.util.List< BankLocation > getValidLocations()` — 
- `static boolean isBlacklisted ​( BankLocation location)()` — 
- ` boolean isMembersOnly()` — 
- `static void resetCache()` — 
- ` java.lang.String toString()` — 
- `static boolean unblacklist ​( BankLocation location)()` — 
- `static BankLocation valueOf ​(java.lang.String name)()` — Returns the enum constant of this type with the specified name.
- `static BankLocation [] values()` — Returns an array containing the constants of this enum type, in
the order they are declared.
