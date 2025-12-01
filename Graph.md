The graph organisation phase takes the dungeon structure created by the grammar system and, predictably, organises it onto a 2D grid to determine the actual physical relationship between different rooms. It then contracts the rooms together as much as possible without causing conflicts such as rooms colliding or inappropriately connecting paths inbetween them.

# Arranging
There are several routines provided for creating the initial arrangement of the dungeon. The initial arrangement is given exaggerated large spaces between rooms to reduce the likelihood of errors prior to further processing.

## Tree
Organises the rooms as a tree diagram, with all branches trending straight towards the `end` room. This is the best arrangement for human comprehension of a dungeon's structure but not the most interesting to actually traverse.

## Circular
Organises the rooms as a series of concentric arcs progressively farther away from the `start` room. Largely failure-proof and can produce some interesting arrangements. This is the default approach used by the `/cydun generate` command.

## Square Grid
Arranges rooms across four available directions along the faces of the parent room, precluding the face occupied by the parent's own parent. This is relatively akin to how early Legend of Zelda dungeons are arranged, and makes for fairly simple but easily-compacted arrangements. [Currently broken as of 01/12/2025]

## Octagonal Grid
Similar to the square grid organiser, but each room has up to 8 possible offsets at which to place descendant rooms. Creates very interesting arrangements but significantly more prone to error. [Currently broken as of 01/12/2025]

# Error Detection
A number of different conditions result in an error that prevents further operations on the dungeon layout. The most common are as follows:
* **Collision**: The boundaries of two or more rooms are less than one tile-width apart directly overlapping
* **Tunnel**: A room intersects a path that it is not itself connected to
* **Intersection**: A path is less than one tile-width apart from any path that it does not share a connection with at the same depth into the dungeon (ie. an unintended shortcut)

In most cases, the graph organisation system avoids taking any action that would result in one or more errors across the overall dungeon "blueprint". However, they can occur during the arranging step.

# Scrunching
"Scrunching" is the process by which passageways between rooms in the dungeon are shortened, to ensure that players don't have excessive periods inbetween rooms. The ideal is that a path exists as just one singular tile, namely the intervening doorway, between the two rooms it connects.