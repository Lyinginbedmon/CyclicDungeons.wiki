Once a dungeon has been through the graph organisation process, it's time to actually generate it. For most rooms, this is applied through a generative process called "wave-function collapse" using a tile set defined by the type of room it is in as well as other aesthetic properties of the dungeon itself.

# Definition
Tiles are defined in datapacks as individual JSON files with some or all of the following fields:

## id
A string representing the unique registry ID of the tile, such as `"id": "cydun:pristine_floor"`. This can be completely distinct from the filename itself.

## conditions

## tags
An optional array of strings defining tile tags to which this tile belongs, such as `"tags": [ "cydun:solid_flooring", "cydun:damp" ]`. Tile tags are used when evaluating tile predicates, similar to entity, block, or item tags in vanilla Minecraft.

## generation
A string defining the mode by which this tile is placed in the world. Only the following values are accepted:
* air - The tile is only generated as completely empty space
* block - The tile is generated as a 2x2x2 cube randomly composed of blocks (see below)
* flag - The tile is not generated at all, typically used simply to represent special tiles in wave-function collapse generation, such as passageway entrances to prevent door obstruction
* structure - The tile is generated using a structure pool provided by the active dungeon [theme](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Themes)

## blocks
If generation is set to block, this array defines a set of one or more blockstates to select for each of the block positions this tile occupies. The `cydun:lava` tile for example defines its blocks as simply `"blocks": [ { "Name": "minecraft:lava", "Properties": { "level": "0" } } ]`

## rotation
If generation is set to structure, this entry defines how the resulting structure file is oriented when it is placed. Only the following values are accepted:
* `"none"` - The structure is never rotated
* `"random"` - The structure is given a random rotation for each instance that is placed
* `{ "id": "face_adjacent", "condition": [tile condition], "fallback": [rotation] }` - The structure is oriented to face an adjacent tile that matches the tile condition specified. If none is available, it resorts to the optional fallback rotation.
* `{ "id": "face_boundary", "fallback": [rotation] }` - The structure is oriented to face an adjacent boundary (usually an exterior wall) of the current room.