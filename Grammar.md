The grammar system handles the construction of dungeons as a series of interesting rooms, managing player activity and difficulty by determining which rooms can be directly connected to one another.

# Sentences
A sentence (or "phrase") is a series of interconnected terms, representing a set of rooms in the dungeon as cohesive encounters to be experienced successively one after the other. Each dungeon begins as an initial sentence, usually just a start and end room with some number of intermediary empty rooms. For user convenience there are functions to generate a random initial phrase of a given minimum count of rooms, but it is generally considered best to predefine an initial phrase more intentionally, such as to avoid dungeons being too linear.

# Terms
Each entry in a sentence represents a single room, such as the starting area or a rest area or a boss arena. Every term registered in the grammar system is also given specific conditions that determine if it can or cannot occupy a given position within the sentence (the titular "grammar rule" from which the system gets its name). Some terms also have special behaviours to inject new terms into sentence, such as boss and large puzzle rooms mandating that they must be followed by a treasure room to reward the player for overcoming them.

Key to the grammar generation process is that several terms, especially the "empty" term, are flagged as being replaceable with other terms.

# Procedure
The initial sentence fed into the grammar system generally incorporates one or more replaceable terms. The system then recursively examines all replaceable terms within the sentence, identifies what terms are valid within those positions according to their preconditions, and replaces them. Some of the terms a replaceable term may be replaced with are themselves replaceable, such as the `add_branch` term, which are frequently used to alter and expand the structure of the dungeon beyond its original scope.

Once a sentence has been processed through the grammar system, it is passed to the [graph organising](https://github.com/Lyinginbedmon/CyclicDungeons/wiki/Graph) phase.