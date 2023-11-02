Type handlers are fundamental to this library as they are how StarData can provide default column to sql types. You can leverage this system to your advantage as well to prevent having to use `@Codec`s all the time.  

## Creating the TypeHandler
`TypeHandlers` are more complicated than the `@Codec`s, so there is more that is needed, however, we will start with the same base, the `Position` class from the ObjectCodecs demonstration. If you didn't read it, go to that page and take a look at the first little bit to see the structure of the `Position` class.  

Next, lets create a class that extends the `SQLTypeHandler` class.  
This class is not abstract, so you can just do this with a new instance, directly, but I like creating a sub-class as it gives me more flexibility with it and it also makes the instantiation code much cleaner.  
```java
public class PositionTypeHandler extends SQLTypeHandler {
    public PositionTypeHandler() {
        super(mainClass, mysqlType, serializer, deserializer);
    }
}
```
This does not compile as I removed the constructor arguments as I will be specifying them myself and just have a no-args constructor. This is not needed by the library, but it looks cleaner and ensures that it is properly configured.  
Lets fill in the `mainClass` and `mysqlType` for the position  
```java
super(Position.class, "varchar(1000)", serializer, deserializer);
```
Now we just need to implement the `serializer` and `deserializer`.  
Both of these are functional interfaces, so you can use lambda's with them.  
```java
super(Position.class, "varchar(1000)", (column, object) -> {
    return null;
}, (column, object) -> {
    return null;
});
```
The first lambda is the serializer and the second one is the deserializer.  
The `column` argument is the column that the object came from.  
The `object` argument is different for each one.  

### Serializer
The `object` argument for the `serializer` is the value from the field in the instance. This is similar to the encode of the `ObjectCodec`.  
The return value must map to an object that can be translated to a SQL value. You should look at the documentation for your database to see what Java Object(s) map to the SQL Type(s). In this case, we are using `varchar` so we can return a `String` and it will be perfectly fine.  
This parameter should be fine to cast to the type that we want.  
Lets implement the serializer now.  
```java
Position position = (Position) object;
return position.getX() + "," + position.getY() + "," + position.getZ();
```
### Deserializer
The `object` argument is the type that the SQL Driver maps to java objects, so take a look at the documentation for your database type to see what goes with what. In this case, we are using `varchar` so I know it maps to `String` with pretty much every driver that is supported by default in this library.  When working with this, you do want to have some type checks to ensure that you are fine.  
Lets implement this deserializer now.  
```java
if (object instanceof String string) {
    String[] split = string.split(",");
    return new Position(Integer.parseInt(split[0]), Integer.parseInt(split[1]), Integer.parseInt(split[2]));
}
return null;
```
It is perfectly fine to return `null` in both of these cases as the library will check against null for these. It will not however, pass in a null value, it will just be ignored.  
This constructor now looks like the following:  
```java
super(Position.class, "varchar(1000)", (column, object) -> {
    Position position = (Position) object;
    return position.getX() + "," + position.getY() + "," + position.getZ();
}, (column, object) -> {
    if (object instanceof String string) {
        String[] split = string.split(",");
        return new Position(Integer.parseInt(split[0]), Integer.parseInt(split[1]), Integer.parseInt(split[2]));
    }
    return null;
});
```
## Registering the TypeHandler with the Database. 
Unlike with Codecs, we don't have to specify to use it for each of the fields as it will do it automatically as long as it is registered.  
We must run this code before we call the `setup` method in the registry class, or if after we called the setup method, we need to add this before any new tables are registered to a database that requires this typehandler.  
```java
registry.addTypeHandler(new PositionTypeHandler());
```
You must pass an `instance` of the type handler instead of just the class. This is due to the flexibility of the class itself.  
You can add these type handlers after you have saved content to the database, this is mostly useful if you were using codecs and wanted to switch to using a TypeHandler. Just make sure in that case that the formats are the same.  
With this, we don't need any additional annotations as the library has all the information it needs. So now fields with that type will work the same as if it were a default type.  
**All databases registered to that registery will use the typehandlers that were added to it**

And that is it for TypeHandlers, the last thing that needs to be addressed is the Foreign Key system. 