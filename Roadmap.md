# 0.3.0
Major:
* **Gameplay features**: crafting mechanics
* Clean up *IgnoredBlock*, write custom blockstate (for partstates) system.
* JEI integration
* Restructure aspects in parts (ex: item transport-related readers, …)
* Mod interactions
 * OpenComputers
  * Add FileSystem for read-only ID-network
 * Charset
  * Implement IShifter into a new writer (ItemStack / boolean)
 * EvilCraft (is-machine-working registry) (using forge capability system)
* Player-target-Readers/writers
* Writer: right/left click a block using a tool
* Effects writer:
 * Notes (from noteblock)
 * Particle effects
 * Sound effect/music (by string, also retrievable from things like entities)
* World reader:
 * Right/left-click on target (Add storage capabilities for aspects inside parts?)
 * Aspect for checking if a player is looking at the part? (if possible efficiently)

Minor:
* Operators:
 * Entity: get mounted entity
 * Read item frame (itemstack + rotation) / armor stand information from an entity object
* Insert Labeller into logic programmer for immediate naming of vars
* On-the-fly constant var creation
* Deep copy of variables
* Fancy itemstack rendering in display
* Implement RF api into energy system

# 0.4.0
* Functional logic (operator value types, currying, reduce, ...)
* Wireless features
* Datastore system (db-like operations) (let player build abstraction layer above varstore) (details are a secret for now :) )
* Advanced Logic Programmer: (maybe in a later version? or addon mod?)
 * Immediataly use variables from current network + automatically put variables in store
 * Easy chaining of operators

# 1.0.0