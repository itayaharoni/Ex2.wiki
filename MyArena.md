This class represents the arena on which this game is outfolding. The MyArena object contains:
 
1) _gg - The graph on which this game is outfolded.
2) _agents - The list of the agents that are currently playing in the game, the list is being constantly updated by the json string received from the game 
server. The list consists of MyAgent objects.
3) _pokemons - A list of pokemons that are currently in the game, the list is being constantly updated by the json string received from the game 
server. The list consists of MyPokemon objects.
4) _info - A list contains all relevant info about the game, needed inorder to display the game on the game screen.

The class has multiple methods - converting the pokemons and agents strings to lists of MyPokemon and MyAgent respectively, updating the agent time
untill he reaches the next node/pokemon, assigning edges to the pokemons, converting point in the game to the screen and more.
Basically this class manages the game, the gui also takes it's information from this object since MyArena constantly knows in real time the location 
of each pokemon and agent, values of agents and pokemons, the graph structure and more.

Here is an example of the MyArena usage:

```
        // Creating MyArena instance
        MyArena ar=new MyArena();
        // Retrieving the list of agents
        ar.getAgents();
        // Retrieving the list of pokemons
        ar.getAgents();
        // Updating the list of agents using a json string of list of agents
        ar.setAgents(MyArena.getAgents("Agent",graph));
        // Updating the list of pokemons using a json string of list of pokemons
        ar.setPokemons(MyArena.json2Pokemons("Pokemons"));
        
```

This is the main object used in the game to control the agents, get a grip on the game situation and valuate the next course of action!

Just like any other game, the map is a crucial part of the settings...

![Arena](https://user-images.githubusercontent.com/74153075/102723531-41a88400-4311-11eb-90fa-13734ebd7966.png)


