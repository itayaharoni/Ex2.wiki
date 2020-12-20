This class represents a pokemon in the game. Each pokemon contains:
1) _edge - This is the edge on which the pokemon is on.
2) _value - This is the value of the pokemon, which the agent gain after catching it.
3) _type - This field points if the pokemon is on an edge that connects between nodes with src key higher value then dest or the opposite.
4) _pos - This is the location of the pokemon.
5) chase - This field indicates if there is an agent chasing after the pokemon. 0 - Means it's being chased, -1 - Means it's not being chased.
6) key - Each pokemon gets a unique key.

There are no complicated methods in this class, the only methods are- constructor, getters and setters for each field.
Here's an example pf how to create a pokemon:

```
        // Creating a new instance of a MyPokemon
        MyPokemon p=new MyPokemon(new Point3D(1,1,1),1,2,null);

```
In the constructor the first field receives Point 3D, which is the location of the pokemon in space, the second field is the type of the pokemon,
to indicate on the edge is on. The third field is the pokemon value and the last field is the edge the pokemon is on.

The game server generates pokemons constatnly, and we can get the info on the pokemons by using the getPokemons() command from the game_service object.
The server returns a json string containing the list of the pokemons, and we convert it to a list of MyPokemons using a method in MyArena class.

Example of json string of a pokemon from the server:
```
{"_value":1.5,"_type":1,"_pos":{"_x":1.0,"_y":1.0,"_z":1.0},"chase":-1,"key":0}

```


Hello from Pickachu! ~ See you in the game ~

![Pokemon](https://user-images.githubusercontent.com/74153075/102722736-d27c6100-430b-11eb-8823-a0ac7f5be42a.jpeg)

