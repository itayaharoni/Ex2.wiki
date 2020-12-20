This class implements an edge in a directed weighted graph and the set of applicable methods on it.

Each has the following fields:
- src - An integer value representing the key of the node the edge starts from.
- dest - An integer value representing the key of the node the edge ends at.
- weight - A double value representing the weight of the edge (the distance of it).
- tag - An integer value used to calculate more advanced algorithms.
- info - A string used to store the meta-data of the edge.

Here are some examples of how to create the EdgeData instance and using it's methods:
```
    // Creating new instance of EdgeData, src node is 1, dest node is 2 and the weight is 3.
        EdgeData e1=new EdgeData(1,2,3);
        // Creating new instance of EdgeData, src node is 2, dest node is 1 and the weight is 3.
        EdgeData e2=new EdgeData(2,1,3);
        // Changing the tag value of the edge e1 to the value 1
        e1.setTag(1);
        // Changing the info value of the edge e1 to the string "I am an edge"
        e1.setInfo("I am an edge");
        // Printing the object e1
        System.out.println(e1);
        
        output: {"src":1,"dest":2,"weight":3.0,"info":"I am an edge","tag":1}
```
This is how you can imagine the edge e1 as created in the code above:

![Edge_e1](https://user-images.githubusercontent.com/74153075/102717923-f630ae80-42ed-11eb-8990-4ceda457bb3c.jpeg)

You mustn't confuse the edge e1 with the similar edge e2 which connects the src node 2 to the dest node 1! 
Since in our case the graph we are working on is a directed graph, there's a difference between the two edges!
This is how you can imagine the edge e2 as created in the code above (you can notice that since we haven't initialized the tag and info fields 
they get a default values):

![Edge_e2](https://user-images.githubusercontent.com/74153075/102717935-0a74ab80-42ee-11eb-9cab-2be820575675.jpeg)

As you can see when looking at the edge e1 you can get from the node with the key 1 to the node with the key 2 but not the other way around.
On the opposite, when we look at the edge e2 we see we can get from node 2 to 1 but not from 1 to 2.

And that's pretty much it for this simple class.