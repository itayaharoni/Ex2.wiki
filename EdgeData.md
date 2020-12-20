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
<Photo here >

And that's pretty much it for this simple class.