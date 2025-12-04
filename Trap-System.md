In order to ensure that interesting and engaging mechanisms can be reliably constructed inside of the limited footprint of a dungeon room, Cyclic Dungeons uses a specialised collection of blocks that are referred to collectively as the "trap system". Many of these blocks have counterparts in vanilla Minecraft redstone, but do not themselves interact with redstone.

All blocks in the trap system are generally part of one of two categories: Sensors (which detect things in the world and provide their information to the system) and Actors (which change the world in one form of another to provide the actual observable function of the trap). Blocks must be wired together to pass information to one another, so adjacent rooms seldom share blocks between one another (as the traps of each room are generated individually).

# Sensors
Sensors emit signals in response to discernible factors in their vicinity. In most cases they can also be placed on any surface and do not break if that surface is removed. Most sensors emit linear signals ranging from 0 to 15 depending on their status, but are treated as "active" by most actor blocks as long as their signal is greater than 0.

## Collision Sensor
The Collision Sensor is very akin to a pressure plate in vanilla redstone, emitting a constant signal of 15 whenever a player's bounding box contacts its own.

## Proximity Sensor
Greatly resembling a landmine, the Proximity Sensor has a configurable radius as part of its NBT data. It emits a signal ranging from 0 (out of range) to 15 (right on top) whenever any player is within that radius.

## Redstone Sensor
As the name may imply, the Redstone Sensor emits a proportional signal whenever it receives a redstone signal.

## Sight Sensor
Appearing as a magical floating construction of purpur bricks, the Sight Sensor continuously examines its surroundings for visible players. Like the Proximity Sensor it has a configurable maximum distance at which it can "see", as well as a radius value determining how far to the side from that farthest point it can detect targets. These values combined form a "view cone" representing what the eye can actually assess, and it must have unobstructed line-of-sight to a target to actually lock-on to it. Once locked-on, it will follow its target until it becomes obstructed, emitting a continuous escalating signal up to a maximum 15 after 15 seconds of unbroken eye contact.

## Sound Sensor
Much like a vanilla sculk sensor, the Sound Sensor detects nearby sound events (such as placing or breaking blocks, walking, sprinting, etc.) and emits a signal corresponding to the type of sound event when it hears one.

# Actors
Actors can be wired directly to one or more sensors and, in such a case, will trigger whenever any of their connected sensors is active. Virtually all actor blocks do not refer to sensor signal intensity, simply turning on or off. Whilst this reasonably serves the purposes for most traps, more nuanced control requires the involvement of a Trap Logic block.

## Hatches
Hatches can be greatly likened to trapdoors, with the key exceptions that they intentionally resemble a variety of mundane blocks such as stone, dirt, and grass and in that they have no collision whatsoever when opened. They are frequently clustered together and placed on top of Pit blocks to create pitfall traps.

## Redstone Emitter
As the name suggests, when activated the Redstone Emitter emits a redstone signal, allowing the trap system to interact with vanilla redstone mechanics. If paired directly to a Redstone Sensor, this also allows for a rudimentary form of wireless redstone.

## Swinging Blade
One of the more archetypal dungeon traps, the swinging blade is a rotating sharp-edged weapon that, when activated, swings from one side of its mounting bracket to the other along an axis, striking targets up to 2 blocks away from the mounting bracket in an arc. Unlike most traps, it is edge-triggered, meaning that it only swings once as long as it is activated. Once deactivated, it can be activated again to create another swing.

# Miscellaneous

## Pit
Pit is a solution to the problem of providing players with dangerous falls without grossly exaggerating the height/depth of the room. Whilst a player is contacting at least one Pit block, they continually take 4 points of falling damage, similar to being sufficiently under the world. This is slow enough that savvy players can concoct a way to save themselves, whilst still providing a substantive risk to falling into a pit.

## Trap Logic Block
Some traps necessitate greater logic than simple on/off effects whenever any sensor is triggered. This is planned to be managed by wiring the sensors and actors to a Trap Logic block, but this is currently unimplemented. At present, the block instead serves as a direct relay, allowing wires to extend beyond the 32-block limit dictated by the Wiring Gun.

# For Map Makers
For the aid of adventure map makers who may wish to take advantage of the trap system, the mod also provides the Wiring Gun item. Holding this item allows the player to see as well as modify how trap blocks are wired together.

To wire two objects together, right click the origin of a signal first (usually a sensor or logic block), then right click the recipient of the signal (either a logic block or actor). If the recipient block is not wireable, or you are sneaking, the wiring operation will instead be cancelled. Blocks to be wired together must be within 32 blocks of one another.

To remove all wires from a recipient block, right click it whilst sneaking with the wiring gun.