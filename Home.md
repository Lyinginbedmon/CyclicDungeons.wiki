Welcome to the Cyclic Dungeons wiki!

Cyclic Dungeons is a largely-experimental mod aiming to create dungeon environments that are varied, sensible, and reliably-entertaining. It approaches this goal using a selection of distinct generation principles in sequence to hopefully produce something more coherent than vanilla Minecraft content.

# The Process

## 1 - [Generative Grammar](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Grammar)
Each dungeon begins as a "sentence", such as `start -> blank -> blank -> end`. The generative grammar phase then continuously replaces `blank` rooms with other rooms, based on whether a given type of room can exist in that position in the dungeon according to predefined rules, until no replaceable rooms remain.

This procedure defines the dungeon as a series of sequential discrete rooms constructed with player enjoyment in mind from start to finish. For instance, combat encounters generally cannot exist in consecutive rooms, boss rooms must be at the end of the dungeon and followed by a treasure room, and many rooms cannot be placed at dead-ends. This is dramatically distinct from vanilla structure generation such as with Nether Fortresses or Strongholds, which are purely random.

## 2 - [Graph Organising](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Graphs)
The resulting "graph" structure is then organised on a two-dimensional grid, prioritising navigable passages between connected rooms, and reduced in separation (a process referred to as "scrunching") until rooms are as physically proximal as possible without compromising intervening passageways. This phase is also when each room is given its dimensions, according to its type, which significantly impacts the resulting arrangement.

This serves to minimise the amount of time players spend moving from one room to the next, ensuring their delve into each dungeon has minimal unintended downtime.

## 3 - [Wave-Function Collapse](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Tiles)
Lastly, the "blueprint" for each room and passageway is converted into an individual tile grid. Each room provides its own tile set, which is then used to populated the tile grid with a series of 2x2x2 structures to create a suitable environment for each room. Similar to the generative grammar, each tile has conditions that control where it can exist in the tile grid and relative to other existing tiles. The result is that rooms are seldom alike, as there are hundreds to thousands of placement differences that serve to distinguish each one even if they share the same tile set.

Once the tile grid is fully populated, the structures are then spawned into the world with single-block-deep exterior "shell" to discourage players from simply mining directly into the dungeon haphazardly.

## 4 - Post-Processing
In order for each room to reliably incorporate distinct features, such as traps, puzzles, or creatures to fight, each room has a corresponding post-processing step that populates it with necessary components once the wave-function collapse phase has completed.

This phase also includes the addition of locked doors and their corresponding keys in other previously-accessible rooms.