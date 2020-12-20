This class represents an agent in the pokemon game, each agent contains the following fields:

1) _id - An integer representing the key of the agent, the id is given by the server to each agent.
2) _pos - A 3D Point, representing the location of the agent in the map of the game.
3) _speed - The speed movement of the agent on the graph (map) of the game, the more pokemons the agent catches, the faster he gets.
4) _curr_edge - The edge on which the pokemon this agent is currently chasing.
5) _curr_fruit - A pointer to the pokemon this agent is currently chasing.
6) _gg - A pointer to the graph the game is built upon.
7) _sg_dt - A field used to store the value in milliseconds, this time is the amount of milliseconds until the agent reaches the pokemon.
8) _value - The current value of the agent, he gains more value as he catches pokemons.
9) src - The source node, from which the agent has started it's movement.
10) dest - The destination node, to which the agent is trying to reach.
11 path - A list of the nodes in the shortest path from the agent to the src node of the edge of the pokemon the agent is currently chasing.
12) timeForNext - The time in milliseconds it's going to take to the agent to reach it's dest node.

This class like the MyPokemon class basically contains only simple methods, such as: constructor, getters, setters and one peculiar not very complicated method, which converts a json string from the server to this object.

How to create an instance of MyAgent:
```

        // Creating MyAgent , start node 1 and the graph object "graph"
        MyAgent a=new MyAgent(graph,1);

```

Creating an object won't be necessary, since we usually get a json string from the server and convert it to our instance of agent.
Example of a json string of MyAgent:
```
{"_id":-1,"_pos":{"x":0.0,"y":0.0,"z":0.0},"_speed":0.0,"_curr_node":{"key":1,"pos":{"x":0.0,"y":0.0,"z":0.0},"weight":0.0,"info":"","tag":0},"_gg":{"graph":{"1":{"key":1,"pos":{"x":0.0,"y":0.0,"z":0.0},"weight":0.0,"info":"","tag":0},"2":{"key":2,"pos":{"x":0.0,"y":0.0,"z":0.0},"weight":0.0,"info":"","tag":0},"3":{"key":3,"pos":{"x":0.0,"y":0.0,"z":0.0},"weight":0.0,"info":"","tag":0}},"Edges":{"1":{"2":{"src":1,"dest":2,"weight":3.0,"info":"","tag":-1}},"2":{"3":{"src":2,"dest":3,"weight":1.0,"info":"","tag":-1}},"3":{"1":{"src":3,"dest":1,"weight":2.0,"info":"","tag":-1}}},"mc":6,"EdgeSize":3},"_sg_dt":0,"_value":0.0,"src":-1,"dest":-1,"timeForNext":0}

```
So LET'S CATCH THEM ALL!!!

![Agent](https://user-images.githubusercontent.com/74153075/102722701-90531f80-430b-11eb-98c7-f6db03931075.jpeg)
