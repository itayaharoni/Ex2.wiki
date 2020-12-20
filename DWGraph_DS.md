This class implements a directed weighted graph and the set of methods applicable on it, this class uses the NodeData and EdgeData classes to make the graph. The class has very simple methods such as: adding a vertex, removing a vertex, connecting two vertices, removing an edge and so on.

Here is an example of how to create a graph instance and use it's variety of methods:
```
        // Creating a new DWGraph_DS instance - the graph is currently empty
        DWGraph_DS graph=new DWGraph_DS();
        // Adding a vertex with the key 1 to the graph
        graph.addNode(new NodeData(1));
        // Adding a vertex with the key 2 to the graph
        graph.addNode(new NodeData(2));
        // Adding a vertex with the key 3 to the graph
        graph.addNode(new NodeData(3));
        // Connecting the vertices with the src key 1 and the dest key 2, with the edge weight 3
        graph.connect(1,2,3);
        // Connecting the vertices with the src key 2 and the dest key 3, with the edge weight 1
        graph.connect(2,3,1);
        // Connecting the vertices with the src key 3 and the dest key 1, with the edge weight 2
        graph.connect(3,1,2);
        // Retrieving the graph nodes into a collection
        Collection<node_data> GraphNodes=graph.getV();
        // Retrieving the group of edges of the node with the key 1 into a collection
        Collection<edge_data> EdgeGroupNode1= graph.getE(1);
        // Retrieving a single node with the key value 2, if none exist - returns null
        node_data v=graph.getNode(2);
        // Retrieving a single edge between the src node 3 to the dest node 2, if none exist - returns null
        edge_data e= graph.getEdge(3,2);
        // Printing the graph
        System.out.println(graph);
        // Removing a node with the key 1 from the graph, removes all of the edges connected from and to it
        graph.removeNode(1);
        System.out.println(graph);
        // Printing the number of changes that was done on the graph
        System.out.println(graph.getMC());
        // Printing the number of node in the graph
        System.out.println(graph.nodeSize());
        // Printing the number of edges in the graph
        System.out.println(graph.edgeSize());

        output: 
{"graph":{"1":{"key":1,"pos":{"x":0.0,"y":0.0,"z":0.0},"weight":0.0,"info":"","tag":-1},"2":{"key":2,"pos":{"x":0.0,"y":0.0,"z":0.0},"weight":0.0,"info":"","tag":-1},"3":{"key":3,"pos":{"x":0.0,"y":0.0,"z":0.0},"weight":0.0,"info":"","tag":-1}},"Edges":{"1":{"2":{"src":1,"dest":2,"weight":3.0,"info":"","tag":-1}},"2":{"3":{"src":2,"dest":3,"weight":1.0,"info":"","tag":-1}},"3":{"1":{"src":3,"dest":1,"weight":2.0,"info":"","tag":-1}}},"mc":6,"EdgeSize":3}
{"graph":{"2":{"key":2,"pos":{"x":0.0,"y":0.0,"z":0.0},"weight":0.0,"info":"","tag":-1},"3":{"key":3,"pos":{"x":0.0,"y":0.0,"z":0.0},"weight":0.0,"info":"","tag":-1}},"Edges":{"2":{"3":{"src":2,"dest":3,"weight":1.0,"info":"","tag":-1}},"3":{}},"mc":7,"EdgeSize":1}
7
2
1
```
When we first created the directed weighted object "graph" we it was:

![graph](https://user-images.githubusercontent.com/74153075/102719087-9689d180-42f4-11eb-890c-c209e45e33ac.jpeg)

and then we deleted the node with the key 1, which removed the node and all the edges to and from it:

![graph_removed_node](https://user-images.githubusercontent.com/74153075/102719094-9f7aa300-42f4-11eb-8fd0-968b994198e0.jpeg)

Most of the methods of this class are quite simple, this class can support an instance of a graph that contains up to 100,000 vertices.
There are some more complicated methods applicable on this graph, but they are implemented in the DWGraph_Algo class.