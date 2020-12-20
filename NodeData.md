In this page we will explain how to use the NodeData class.
As it was briefly explained, this class represents a vertex in a directed weighted graph. 
Each node contains:
- Unique integer key.
- Meta data as a string.
- Weight of the vertex as a double.
- GeoLocation point as a location.
- Tag field that will be used in more advanced algorightms for calculations.

Here are some examples of how to create a vertex:
```        
        // Creating new node instance with the key value 1
        NodeData n1=new NodeData(1);
        // Creating new node instance with the key value 2
        NodeData n2 =new NodeData(2);
        // Creating new node instance with the same values as the node n1
        NodeData n3 =new NodeData(n1);
        // Changing the tag value of the vertex n1 to the integer value 1
        n1.setTag(1);
        // Changing the info value of the vertex n1 to the string "Hello Wiki Readers"
        n1.setInfo("Hello Wiki Readers");
        // Changing the weight value of the vertex n1 to the double value 1.5
        n1.setWeight(1.5);
        // Changing the GeoLocation value of the vertex n1 to the 3D Point (1,2,3)
        n1.setLocation(new GeoLocation(1,2,3));
        // Printing the node n1
        System.out.println(n1);

        output: {"key":1,"pos":{"x":1.0,"y":2.0,"z":3.0},"weight":1.5,"info":"Hello Wiki Readers","tag":1}

```

You can imagine the vertex n1 as the following picture:

![Node](https://user-images.githubusercontent.com/74153075/102717906-db5e3a00-42ed-11eb-8bae-510ad7ee5e73.jpeg)

And that's pretty much it for this simple class.