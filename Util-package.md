The classes in this package are:
1) Point 3D - implements a point in a 3D space.
2) Range - implements a 1 dimension space, which is represented by a min value and a max value.
3) Range2D - implements a 2 dimensions space, which is represented by 2 Range instances.
4) Range2Range - a class that converts a point in a 2D space of one size to a point in a 2D space in another size. This class is used to adapt the point in
the game which are given in a real-life coordinates to the screen size points.

Most of these classes are not important to the implementation of our repo, and are not vastly used and so aren't important to understand in order to use our code. But they are very simple and contain very basic methods, so we will go through them and explain briefly.

**Point 3D**

This class is identical to the GeoLocation class, and implements the same methods. For more information visit the GeoLocation page!

**Range**

This class consists of an object containing two real numbers - min and max, which are the limits of the dimension - in other words the Range.
There are very simple method and the idea is simple, imagine the x axis you know from algebra class in highschool, limited by the min and max value.
```
        // Creating a Range instance with the min value 0 and the max value 100
        Range xAxis=new Range(0,100);
        // Creating a Range instance with the min value -50 and the max value 50
        Range yAxis=new Range(-50,50);
        
```

**Range2D**

This class consists of 2 Range objects, this class represents a 2 dimension world, you can imagine it as the x and y Axis you know from highschool.
Only this axis is limited by each Range object min and max values.

```
        // Creating a new Range2D object using the 2 Range objects
        Range2D xAndYaxis=new Range2D(xAxis,yAxis);
```

**Range2Range**

This class is mainly used to convert a point from one space to another space. In this project we use it to convert a point with real-life coordinates,
to the fit it's place on the screen for the game.

```
        // Creating a new Range2Range object using the same Range2D object
        Range2Range r=new Range2Range(xAndYaxis,xAndYaxis);
        // Using the method which converts the points from one dimension to another
        r.world2frame(new Point3D(1,1,1));
```

