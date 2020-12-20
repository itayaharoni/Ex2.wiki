This class implements a set of more complicated methods on a directed weighted graph, those methods are:
1) Copy - Creates and returns a deep copy of underlying graph of the class.
2) isConnected - Checks if the graph is strongly connected, basically means that there is a path from every vertex in the graph
to every other vertex.
3) shortestPathDist - Receives a source key and a destination key of two vertices in the graph, and returns the shortest distance between them.
4) shortestPath - Receives a source key and a destination key of two vertices in the graph, and returns the list of the nodes of the 
shortest path between them in the same order: src -> node1 -> node2 -> .... -> dest.
5) save & load - saves the graph of the class in a json format in the location received by the method and respectively loads a graph in a json
format from the received location.
6) GraphComponents - Returns the amount of connectivity components in the graph of the class.

Most of those methods use private methods, we will explain the logic behind each method and how to use it.\

Creating and initializing the graph of the class - this class uses the DWGraph_DS class as the graph on which it apply it's method on,
for example let's create a simple graph:
```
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
```
The graph looks like this:

![graph](https://user-images.githubusercontent.com/74153075/102719424-c3d77f00-42f6-11eb-92ae-1a5b42da689a.jpeg)

And now we will initialize this graph to be the underlying graph of the DWGraph_Algo class instance:
```
        // Creating new DWGraph_Algo instance
        DWGraph_Algo graph_algo=new DWGraph_Algo();
        // Initializing the graph_algo graph to be the DWGraph_DS object "graph"
        graph_algo.init(graph);
```
After the init() command, the graph_algo points to the graph objects, and every method we will aply on the graph_algo will be
implemented on the DWGraph_DS instance "graph".


**Copy**

This method creates a new DWGraph_DS instance- "copy", iterates through this graph (the graph of the class) and deep copy it's nodes to
the new graph instance "copy" using the copy constructor of the nodes. After the copy of the nodes is done, the copy of the edges is being done.
By iterating through the graph and then iterates through each node's group of edges, the nodes of the copy graph are being connected identically
as the this graph. And lastly the method returns the copy graph pointer.

```
        // Creating a copy of the graph
        directed_weighted_graph copyGraph=graph_algo.copy();
        // Checking if the graphs are equals - overriding the object's equals method by using the class's equals method
        System.out.println(graph_algo.getGraph().equals(copyGraph));
        
        output: true
```

Here is an illustration of the method and it's stages of operations. Let's say the graph of the class is this graph:

![graphalgo](https://user-images.githubusercontent.com/74153075/102720115-07cc8300-42fb-11eb-91c8-e523a1998cc9.jpeg)

This is how the copy graph will look like after the copy of the nodes:

![graph_copy](https://user-images.githubusercontent.com/74153075/102720132-23d02480-42fb-11eb-8237-7e84d07f3a02.jpeg)

This is how the copy grapg will look like after connecting the nodes according to the graph of the class:

![graphalgo](https://user-images.githubusercontent.com/74153075/102720115-07cc8300-42fb-11eb-91c8-e523a1998cc9.jpeg)

We can see the two graphs are identical!


**isConnected**

This method "grabs" a random node in the graph and iterates through it's neighbors, and throught it's neighbor's neighbors and so on...
Each node that can be reached from the mentioned random node will be marked in the tag field. After we have traveled through all the nodes that could 
be reached from the random node we will iterate through the entire graph and check if there is a node who wasn't marked, if there is a node that wasn't
marked the method will return false. After that, the method calls for a private method which will reverse the entire graph, which means every edge's 
src and dest nodes will be switched by each other. After that we will "grab" the **same random node!** And go through a similiar process as before
and afterwards checking if there was a node who wasn't reached. If all nodes were reached - then the graph is strongly connected.

```
        // Checking if the graph is connected
        System.out.println(graph_algo.isConnected());
       
        output: true
```

Here is a visual example of the method's course of action:

Let's look at this graph and implement the isConnected method on it:

![1](https://user-images.githubusercontent.com/74153075/102720358-870e8680-42fc-11eb-9295-3ba3d925a199.jpeg)

Let's assume the random node that was grabbed is the node with the key 1:

![2](https://user-images.githubusercontent.com/74153075/102720376-97befc80-42fc-11eb-83c8-837db8e9776e.jpeg)

Then we iterate through his first neighbors and mark them:

![3](https://user-images.githubusercontent.com/74153075/102720387-a6a5af00-42fc-11eb-8d9b-081ae3d2cc3f.jpeg)

And then through his second level neighbors and mark them as well:

![4](https://user-images.githubusercontent.com/74153075/102720394-b6bd8e80-42fc-11eb-9711-0e29cb99af57.jpeg)

Finally we marked all the nodes, and now we will call for the reverse graph method which will return us this graph (same graph with reverse edges):

![5](https://user-images.githubusercontent.com/74153075/102720420-ea001d80-42fc-11eb-9406-2687e7e97b31.jpeg)

Grabbing the same node with the key value 1:

![6](https://user-images.githubusercontent.com/74153075/102720428-f7b5a300-42fc-11eb-86e8-1afa34a00fba.jpeg)

Iterating through his first level neighbors:

![7](https://user-images.githubusercontent.com/74153075/102720467-30557c80-42fd-11eb-8066-0092ccaa0896.jpeg)

Iterating through his second level neighbors:

![8](https://user-images.githubusercontent.com/74153075/102720458-259ae780-42fd-11eb-8088-10d8993504e2.jpeg)

And finally tagging all of it's neighbors.

In the example above we can see the graph is strongly connected!



**shortestPathDist**

This method receives two integers as keys for source and dest nodes in a graph, the method iterates through the nodes of the graph changing their
tag value to max value, then sets the tag value of the source node to 0. Adding the source node to a priority queue that sorts the nodes by their
tag value in an ascending order. Then iterates through the first node in the priority queue neighbors. If the neighbors tag value is higher then the
neighbor who reached them plus the weight of the edge connecting them then the method sets the neighbors tag value and adds it to the graph.
After the process the first node in the queue is removed. When the queue is empty the method checks the tag value of the dest node, if it equals
to max value then it means there is no path between the src and dest node so the method return -1, otherwise the function returns the tag value 
of the said node.

```
        // Using the shortestPathDist method - between the src node 1 and the dest node 3
        System.out.println(graph_algo.shortestPathDist(1,3));

```

Here is a visual explanation of the method:
Let's say we work on this graph the src node is 1 which marked as 'a' and the dest node is 5 which marked as 'b'.
After the first stage of the method, all of the nodes tag values will be max value besides that of the src node - who will have the value 0:

![1](https://user-images.githubusercontent.com/74153075/102720732-b7572480-42fe-11eb-9503-647435f3812d.jpeg)

After the iterating through the first level neighbors and updating their tag values the graph will be:

![2](https://user-images.githubusercontent.com/74153075/102720755-deadf180-42fe-11eb-92ff-0855566d54ac.jpeg)

Iterating through second level neighbors:

![3](https://user-images.githubusercontent.com/74153075/102720767-ef5e6780-42fe-11eb-975a-29801730dc4c.jpeg)

Third level:

![4](https://user-images.githubusercontent.com/74153075/102720773-fe451a00-42fe-11eb-9cd8-700a4d7cf959.jpeg)

and a fast progress of the stages:

![5](https://user-images.githubusercontent.com/74153075/102720794-216fc980-42ff-11eb-9437-3310cc11adcc.jpeg) 
![6](https://user-images.githubusercontent.com/74153075/102720793-1fa60600-42ff-11eb-813e-075298c4c44a.jpeg)
![7](https://user-images.githubusercontent.com/74153075/102720799-23d22380-42ff-11eb-9066-e2f3c683c3e7.jpeg)

And after the method iterates through all of the first nodes neighbors the end result will be:

![8](https://user-images.githubusercontent.com/74153075/102720796-22a0f680-42ff-11eb-9783-1ba780030372.jpeg)

And so the method will return the dest node tag value which is: 20.


**shortestPath**

This method receives two integer keys of a source and dest and returns a list of nodes containing the shortest path from the src node to the dest
node in the same order, for example the shortest path from src to dest contains 3 nodes then the path is : src -> node1 -> node2 -> node3 -> dest.
The implementation is quite simple, we use the shortestPathDist method on the same src and dest. After the usage of this method the tag values of 
all the nodes are updated to the path from src(which will be 0) to the dest (which will contain the dist). If the dest tag value is max value then
there is no such path, returning null. If the tag value is a real number, then using a reverse graph of this graph ( reverse graph is a graph that all
of it's edges are reversed) going from the dest node, checking who of it's neighbors has a tag value who is equal to the dest tag value minus the
edge weight of them (minus the distance between them). After confirming the node who follow these terms, adding the same node to the list on the first
place and doing the same process to the said node. At the end we reach the src node and return the list.

```
        // Using the shortestPath method - between the src node 2 to the dest node 1
        System.out.println(graph_algo.shortestPath(2,1));
```


Here is a visual example of how this method operates:
Let's operate this method on a simple graph:

![1](https://user-images.githubusercontent.com/74153075/102721303-8c6ecf80-4302-11eb-857e-fbcff889b341.jpeg)

First we call for the shortestPathDist method and update the tag values of each node:

![2](https://user-images.githubusercontent.com/74153075/102721302-8bd63900-4302-11eb-870b-9ec506608274.jpeg)

Starting from the dest node checking who is the neighbor who "gave" the dest node it's neighbor:

![3](https://user-images.githubusercontent.com/74153075/102721300-8bd63900-4302-11eb-8f32-d789dcc018fd.jpeg)

After finding the neighbor, going through the same process to the neighbor:

![4](https://user-images.githubusercontent.com/74153075/102721298-8b3da280-4302-11eb-8639-984f9ba8eaf1.jpeg)

Continuing with that process untill we reach the src node:

![5](https://user-images.githubusercontent.com/74153075/102721296-8aa50c00-4302-11eb-81c2-ff164b915f3e.jpeg)

![6](https://user-images.githubusercontent.com/74153075/102721295-8aa50c00-4302-11eb-8edb-f6aaf781c5aa.jpeg)

And finally reaching the src node after adding all the nodes we went through to the list:

![7](https://user-images.githubusercontent.com/74153075/102721291-8973df00-4302-11eb-8a26-7f4c46550773.jpeg)

Lastly the method return the path which is: 3 -> 2 -> 1 -> 4.


**GraphComponents**

This method is quite simple compared to the rest of the mentioned above methods, it uses the isConnected method to check if the graph is connected
if it's connected then it returns 1 since there is only 1 connectivity component. If not it searches for a random node which wasn't marked and uses the
isConnected method on it, then checks again if the all the nodes are marked, if they are then there are 2 connectivity components and the method return
the value 2. If not all the nodes are marked, then it keeps doing the same process until they are all marked and returns the amount of times the method
called the isConnected method, which is the amount of connetivity components.

```
        // Using the GraphComponents method
        System.out.println(graph_algo.GraphComponents());
```








