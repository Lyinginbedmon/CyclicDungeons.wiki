The grammar system handles the construction of dungeons as a series of interesting rooms, managing player activity and difficulty by determining which rooms can be directly connected to one another.

# Sentences
A sentence (or "phrase") is a series of interconnected terms, representing a set of rooms in the dungeon as cohesive encounters to be experienced successively one after the other. Each dungeon begins as an initial sentence, usually just a start and end room with some number of intermediary blank rooms. For user convenience there are functions to generate a random initial phrase of a given minimum count of rooms, but it is generally considered best to predefine an initial phrase more intentionally, such as to avoid dungeons being too linear.

# Terms
Each entry in a sentence represents a single room, such as the starting area or a rest area or a boss arena.

Every term registered in the grammar system is also given specific conditions that determine if it can or cannot occupy a given position within the sentence (the titular "grammar rule" from which the system gets its name) as well as a weight value to determine the likelihood of it being selected. Many rooms have caveats such as not being placed adjacent to other specific kinds of room or not being placed consecutively (such as a `battle` room immediately after another `battle` room)

Some terms also have special behaviours to inject new terms into sentence, such as boss and large puzzle rooms mandating that they must be followed by a treasure room to reward the player for overcoming them.

Key to the grammar generation process is that several terms, especially the `blank` term (which along with `start` and `end` are the only terms the generator cannot place itself), are flagged as being replaceable with other terms.

## Current Available Terms
* `start` - Unplaceable, dungeons only ever have one, representing the entryway into the dungeon
* `end` - Unplaceable, dungeons only ever have one, representing the deepest point of the dungeon and its exit point
* `void` - Unplaceable, this is used to mark errors in grammar generation, namely conditions where no terms are valid
* `blank` - Unplaceable, replaceable, the building block of the initial sentence
* `add_room` - Replaceable, inserts a new room after itself. Only placeable if the dungeon has fewer than 6 rooms already.
* `add_branch` - Replaceable, adds an extra room branching off of itself.  Only placeable if the dungeon has fewer than 6 rooms already.
* `empty` - A generic room, usually added as a lull in activity for players to catch their breath. Cannot be placed consecutively, and never immediately after `start` or immediately before `end`, nor as the last room in a given branch (ie. never at dead ends)
* `battle` - A room containing one or more mobs to fight. Cannot be placed consecutively.
* `trap` - A room containing one of several traps created by the [trap system](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Trap-System). Cannot be placed consecutively.
* `big_puzzle` - A large complex puzzle mechanism that must be resolved before the room can be traversed. Only 2 at most can exist in any given dungeon, they are always followed by a `treasure` room, and they cannot be placed consecutively.
* `small_puzzle` - A smaller version of the `big_puzzle` room with a less difficult mechanism to resolve. Cannot be placed consecutively and each dungeon can only have at most 4 of them.
* `boss` - A large arena-type space containing a particularly dangerous enemy to fight. Always followed by a `treasure` room and always immediately before the `end` room of the dungeon. Dungeons can only have 1 and they cannot be placed immediately after the `start` room.
* `treasure` - A room containing one or more inventory containers with desirable loot. Dungeons can only have 3 at most and they can only be placed immediately after `battle`, `small_puzzle`, or `empty` rooms.

# Procedure
The initial sentence fed into the grammar system generally incorporates one or more replaceable terms. The system then recursively examines all replaceable terms within the sentence, identifies what terms are valid within those positions according to their preconditions, and replaces them. Some of the terms a replaceable term may be replaced with are themselves replaceable, such as the `add_branch` term, which are frequently used to alter and expand the structure of the dungeon beyond its original scope.

Once a sentence has been processed through the grammar system, it is passed to the [graph organising](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Graph) phase.