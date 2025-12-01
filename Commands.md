Cyclic Dungeons provides the `/cydun` command as a means of evaluating and trialling different dungeon generations.

There are currently three primary variations of the command:

# `/cydun parse [phrase]`

The parse subcommand takes in an NBT object containing an array of [grammar terms](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Grammar#terms) named "Phrase" (for example, `{"Phrase":["start", "treasure", "trap", "boss", "end"]}`) and converts it into a linear set of rooms in a dungeon, which is then previewed to the player.

# `/cydun preview`

The preview command generates a dungeon to show to the player. It can be given either an initial grammar `phrase` and optionally also a `seed` block position (such as `/cydun preview {"Phrase":["start","empty","empty","end"]} -10 68 -74`), or it can be given a minimum room `size` and optional `seed` block position (such as `/cydun preview 11 -10 68 -74`). In any case, the previewed dungeon is not generated in the world.

# `/cydun generate [size] [position]`

As may be presumed, the generate command actually generates a dungeon in the world, based on the given size (ie. minimum number of rooms, as with `preview`) and position. This includes all features, including the exterior shell of the dungeon. This is currently the only way to actually make a dungeon generate.