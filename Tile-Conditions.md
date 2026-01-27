Each tile has a set of one or more conditions that determine where within a room they can be placed during generation. They are specified as part of [the tile's JSON file](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Tiles#conditions) within the datapack.

# String-only conditions
These conditions are not configurable and can be included in a tile's definition with just their ID
* `cydun:always` - Always succeeds, primarily used by flag tiles such as passageway boundaries
* `cydun:never` - Always fails, largely unused
* `cydun:on_bottom` - Succeeds if the evaluated position has no other positions beneath it in the current room
* `cydun:on_top` - Succeeds if the evaluated position has no other positions above it in the current room
* `cydun:on_solid_floor` - Succeeds if the evaluated position is directly above a position in the current room occupied by a tile with the `cydun:solid_flooring` [tile tag](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Tiles#tags)

# Configurable conditions
These conditions must be declared as a JSON object with their ID in a corresponding field, such as `{ "id": "cydun:non_adjacent" }`
* `cydun:adjacent` - Contains a set of cardinal directions and a sub-condition that must be met by one or more neighbouring positions in the current room. Example: `{ "id": "cydun:adjacent", "sides": [ "down" ], "condition": { "id": "cydun:has_tag", "set": [ "cydun:damp" ] } }`
* `cydun:avoid`
* `cydun:avoid_box`
* `cydun:boundary`
* `cydun:by_passage`
* `cydun:consecutive` - Succeeds if another instance of the same tile is occupying a neighbouring position in the current room as defined by the `sides` array of cardinal directions. Can be defined as just its id (see above) if any cardinal direction is permitted. Example: `{ "id": "cydun:consecutive", "sides": [ "down", "up" ] }` or `"cydun:consecutive"`
* `cydun:max_adjacent`
* `cydun:max_adjacent_boundaries`
* `cydun:min_adjacent_boundaries`
* `cydun:max_consecutive` - As `cydun:consecutive`, but defines a maximum number of matching neighbours permitted, beyond which this condition fails. Example: `{ "id: "cydun:max_consecutive", "sides": [ "north", "east", "south", "west" ], "cap": 2 }`
* `cydun:max_per_room` - Fails if the total population of the tile in the current room is equal to or greater than a defined `cap` integer value. Example: `{ "id": "cydun:max_per_room", "cap": 6 }`
* `cydun:near`
* `cydun:near_box`
* `cydun:nonconsecutive` - As `cydun:consecutive` but fails instead of succeeds. Example: `{ "id": "cydun:nonconsecutive", "sides": [ "down", "up" ] }` or `"cydun:nonconsecutive"`
* `cydun:non_adjacent`
* `cydun:non_boundary`
* `cydun:not_by_passage`