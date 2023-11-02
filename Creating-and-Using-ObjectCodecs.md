Object codecs are one of the two ways that you can customize how a field is serialized to sql data and deserialized from sql data.  
When using these, you must specify that you want to use it using the `@Codec` annotation on the field. This annotation takes precedence over all other handling of the field type, but it is strictly for that field only, and you are restricted to the `varchar` column datatype. You can customize the length of the column by using the `@Type` annotation if you need to do that.  

## Creating the Codec
When using `ObjectCodec`s the most common case for it is to convert another Java Class to a String to save into a column as it may not be practical to save it to another table. This reason can apply to the other way to do this, but the differences between this and that one are clear if you read that page as well.  
For our use case, lets create a class called `Position` that stores an `x`, `y`, `z` value.  
```java
public class Position {
    private int x, y, z;

    public Position(int x, int y, int z) {
        this.x = x;
        this.y = y;
        this.z = z;
    }

    //Getters and Setters
    //IntelliJ IDEA generated toString() method
}
```
Notice how we don't have a no-args constructor, or have field for the primary key? That is because we don't need it while using an `ObjectCodec`. 
Now, lets create a class that implements the `ObjectCodec` interface.  
```java
public class PositionCodec implements ObjectCodec<Position> {
    public String encode(Object object) {
        return null;
    }

    public Position decode(String encoded) {
        return null;
    }
}
```
This is just a default implementation that compiles, no other code is implemented.  
The name of the codec doesn't matter, as long as you, the programmer, knows what is is for.  

## Implementing the encode logic
The first thing that we really should do is how we want to have the format me when it is in the table. This is entirely subjective and up to you, as long as you use that same format when implementing the decode logic.  
Note: The object passed into the `encode` field is safe to cast to the type, I had to do it this way so that when I am calling this method, I don't have compile errors internally, as it really does not like generics when used in the way I did it internally and couldn't think of a better way to do that.  
Here is my example of what I want to do, feel free to use a different format.  
```java
public String encode(Object object) {
    Position position = (Position) object;
    return position.getX() + "," + position.getY() + "," + position.getZ();
}
```
## Implementing the decode logic 
Now we just need to do the same thing, but in reverse for the decode of the object. Just return the correct type as it will give errors when it goes to set the field in the instance of the object being retrieved from the database.  
```java
public Position decode(String encoded) {
    String[] split = encoded.split(",");
    return new Position(Integer.parseInt(split[0]), Integer.parseInt(split[1]), Integer.parseInt(split[2]));
}
```
This is not the best way to implement this as this is error prone, but for the sake of the tutorial, this is what I am going with.  

## Using the codec
To use the codec, we just need a field of the type and to annotate it appropriately:  
```java
@Codec(PositionCodec.class)
protected Position position;
``` 
Now with this change and then dropping and regenerating the table, we have this structure for our `people` table.  
![](https://gyazo.com/9a87f7f2c62e1464702b00355d762ce6.png)  
And then after we update our random generation to include the position, we get the following in the table  
![](https://gyazo.com/a7ea7d3415b2372dc5843b86ff68cec9.png)  
And then if we retrieve the first one and print it out, we get the following: 
```text
Person{id=1, firstName='Athena', lastName='Wallace', gender=FEMALE, age=58, weight=399.0, height=3.33, position=Position{x=82, y=36, z=36}}
```

And that is it for codecs. You just have to use this for each of the fields that you want to use this for, and remember you can customize that column length if you want to.