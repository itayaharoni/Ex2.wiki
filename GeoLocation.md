This class represents a 3D Point in space. 
Each GeoLocation instance contains 3 real numbers values x,y and z which represent the coordinates of a point a 3D space.
GeoLocation is a very simple class with minimal amount of methods, this class contains only constructor, getters, toString and 
a method to calculate a distance between 2 points in space.

Here is an example of how to create an instance of GeoLocation and use it's very simple methods:
```
        // Creating a new instance of GeoLocation with default values (0,0,0)
        GeoLocation geo1 = new GeoLocation();
        // Creating a new instance of GeoLocation with default values (1,1,1)
        GeoLocation geo2 = new GeoLocation(1, 1, 1);
        // Creating a new instance of GeoLocation with default values (1,2,3)
        GeoLocation geo3 = new GeoLocation(1, 2, 3);
        // Printing the object geo1
        System.out.println("geo1 is: " + geo1);
        // Printing the distance between the points geo2 and geo3
        System.out.println("The distance between geo2 to geo3 is: "+geo2.distance(geo3));

        output: geo1 is: {"x":0.0,"y":0.0,"z":0.0}
                The distance between geo2 to geo3 is: 2.23606797749979
```

You can imagine the GeoLocation instances as a point in a 3D dimension, let's picture the points geo2 and geo3 as mentioned above:

![GeoLocation](https://user-images.githubusercontent.com/74153075/102718520-3cd3d800-42f1-11eb-95c0-62550525ddbc.jpeg)

This is a simple class with no complicated methods, the purpose of this class is to give a location to an object.