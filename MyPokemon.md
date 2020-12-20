This class represents a pokemon in the game. Each pokemon contains:
1) _edge - This is the edge on which the pokemon is on.
2) _value - This is the value of the pokemon, which the agent gain after catching it.
3) _type - This field points if the pokemon is on an edge that connects between nodes with src key higher value then dest or the opposite.
4) _pos - This is the location of the pokemon.
5) chase - This field indicates if there is an agent chasing after the pokemon. 0 - Means it's being chased, -1 - Means it's not being chased.
6) key - Each pokemon gets a unique key.

There is no complicated method in this 
