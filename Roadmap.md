# 0.4.0
* Functional logic (operator value types, currying, reduce, ...)
* Infobook
* Wireless features
* TCon drying basin recipe for drying menril
* Advanced Logic Programmer: (maybe in a later version? or addon mod?)
 * Immediataly use variables from current network + automatically put variables in store
 * Easy chaining of operators
* Datastore system (db-like operations) (let player build abstraction layer above varstore) (details are a secret for now :) )
* New (API) capability to expose a simple map valuetype->value that is detected by readers? (for more simple external mod integration, no need for aspect builders)
* extend blockstatemodel system to partstate model system (no need for fake blocks anymore) (with custom state mapper, like MCMP)
- new aspects
    - world writer
        - right/left click a block using a tool (with an inventory, somehow make inv manageable?)
    - creative writer (also creative mode for accessing gui)
        - set time
        - teleport (multiple parameters for write aspects??)
        - set gamemode
        - set difficulty
    - effects writer:
        - particle effects: add string aspect input that works like particle command, or via multiple inputs
    - block reader:
        - on blockupdate (single boolean tick)
        - crop status
        - light level
- Mod interactions
    - OpenComputers
        - Add FileSystem for read-only ID-network

# 1.0.0
- Advanced Logic Programmer & Live Logic Programmer (connected to network to immediately see the outcome) (combine?)
- achievements
- custom functions can be created+added via OC/CC?