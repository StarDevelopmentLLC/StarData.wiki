Now that we are past the introduction and the basic information stages, we can get right into the code and start doing things with the databases.  
When we make changes to the structure, the tables have to be removed and regenerated. As I mentioned before, there are plans to make it so that the library detects changes to class structure in the future, but this is not an easy system to make, and I am unsure on how I want to handle this system at this time. If you know your way around SQL Queries, you can make the changes to the tables yourself, and I recommend doing this if you are deploying this in a production environment.  
For the sake of this tutorial, when I make changes to the structure, I will be dropping the tables and letting things be regenerated.  
For most of this tutorial, we use a single table, but multiple tables can exist, just keep that in mind. A single table is much easier to demonstrate with for the majority of the tutorial than using multiple tables.

## Model
I plan on modeling some things with fake data that kind of makes sense in a way. We will get into these as we go through as we will be building the classes throughout the tutorial, but to give a bit of background, I have some things stored in text files that I am loading into String arrays to use. These are Male First Names, Female First Names, Last Names, Cities and State Abbreviations. I just found things online to get these lists, put them in a text file, and created a method that I can use to read these files and load them into String arrays. The code is irrelevant, but here are the static field names so that you know what these are. 
* `maleFirstNames`
* `femaleFirstNames`
* `lastNames`
* `cityNames` 
* `states`

I will be using random generators to get random entries from these arrays.  
Why am I using Arrays? Because they are pretty fast in memory and pretty safe and efficient because the Arrays themselves won't change.  
Again, the code for this stuff is irrelevant.  
Why just Male and Female? Because it is easy to code with these and I don't want to spend a lot of time trying to debug and test many different options. This gives us two so that we can still see differences, but not be super crazy. If you want to model that, feel free, but for this tutorial, this is sufficient. I will be using a `Gender` enum though. Calling it `Gender` as other terms that are used can be caught in filters and I want to make sure that this doesn't get filtered out.  

## Person Class
The first class that we are going to create is a class called `Person`, which will be our basis for this example model.  
This library supports all primitive java types, String and UUID along with special handling of the `Value` class from StarLib. This functionality can be extended in two ways, but both of those are covered later.  
### Fields
```java
protected long id;
protected String firstName;
protected String lastName;
protected Gender gender;
protected int age;
protected float weight;
protected float height; 
```  
We absolutely need a field for the Primary Key. You can do this in multiple ways:  
* Have a field named `id` that is either of `int` or `long`. When doing this way, you don't need to do anything else, the library will automatically use that field as the Primary Key and set it as an Auto-Increment. Currently, there is no way to disable this, but this will be for the future. 
* Use the `@PrimaryKey` annotation on a field that has support for the data type.
* Use the `@ID` annoation on a `long` or `int` field that is not named `id` to get the same functionality.  
 
I made these `protected` for the future, but the fields can be of any access modifier, the library doesn't care as it can find it.  
Next we need a default no-args constructor. This can also be any access-modifier. 
```java
protected Person() {}
``` 
We need a default no-args constructor in order for the library to be able to create instances of the class whenever it wants. There are ways to get around this requirement, but this was easier. You will get an error if you don't have one. There are plans to allow for greater control and customization, but that is for the future.  
I also made a constructor that takes in all of the fields except for the id field, and I also made getters and setters for all of these fields and had IntelliJ IDEA generate a toString method. This class structure will be used for everything.  

## SQLDatabaseRegistry
Now that we have a basic model class, lets start talking about actually using this library to make tables and save data to the database. 
The first step you need for this, is the `SQLDatabaseRegistry` class.  
There are two ways that you can create an instance of this class and they are pretty simple.  
The first way is the constructor that only takes in a `java.util.logging.Logger` instance. This logger is used throughout the library for some outputs to the Java Console.  
```java
SQLDatabaseRegistry registry = new SQLDatabaseRegistry(createLogger());
```  
The `createLogger` method above is just a placeholder, you would just pass in your logger instance as needed. This is useful if you want to use this in a Spigot/Paper plugin context as that is the primary platform that I use this library with.  

The second way, and the way that I will use for this demonstration is to use the static factory method in the StarSQL class.  
```java
SQLDatabaseRegistry registry = StarSQL.createDatabaseRegistry();
```  
There is another thing that the `StarSQL` class does, but we will get into that later.  

## SQLProperties
The `SQLProperties` allow for configuration of properties and connection details for the different database types that this library supports. The naming scheme is just simply {DB TYPE}Properties. For example, since I am using MySQL, the one that I want to use is `MySQLProperties`.  
Each of the `SQLProperties` are in a Builder-Style Pattern.  
My properties creation for this example is as follows (With placeholders instead of actual values): 
```java
MySQLProperties properties = new MySQLProperties().setHost("HOSTNAME").setDatabaseName("DATABASE NAME").setUsername("USERNAME").setPassword("PASSWORD");
```  
## Creating the Database Instance
Now that we have a `SQLProperties` instance, we can finally create our database. Just call the appropriate class constructor for your chosen Database Type.  
```java
SQLDatabase database = new MySQLDatabase(registry.getLogger(), properties);
```  
There are a few things I want to clarify and explain here before moving forward.  
If you notice that the registry is not database type specific, this is to allow multiple database types to existing that share the same things found in the `SQLDatabaseRegistry`  
The registry does a few things for us, the main thing for now is to establish and set up the databases that are registered to it.  
I will get into the other funtions of this class later in this example when we cover `TypeHandler`s.  
I am also using the `SQLDatabase` interface as the variable type, this is because there is no reason not to use it, and it allows us to quickly replace the type with another SQL based database. Also, there are no specific methods in any of the sub classes of this one as they all extend an abstract internal class called `AbstractSQLDatabase`.  

## Registering and setting up the database 
Now that we have the database instance, we can register our table classes with the database and then register the database with the DatabaseRegistry.  
```java
database.registerClass(Person.class);
registry.register(database);
registry.setup();
```
Lets go through this code:    
`database.registerClass(Person.class);` is simply telling the database to make this class a table. Classes map to tables if they are registered through this method.  
`registry.register(database);` just registers the database with the registry to get all benefits and required things that a database needs.  
`registry.setup();` is the method called after all classes are registered to the databases and all databases are registered to the registry.  
I plan on changing this so that if you register a database after the setup method, it will set up the database still. This is not implemented yet.  
Do keep in mind that if a table already exists with the name, it will ignore it and move on. It will recreate the table if it no longer exists when the `setup()` method is called though. 

If we run this, we get the following table structure in phpMyAdmin, this table has the name `person`:  
![Image](https://gyazo.com/b6db0cc4d8211659bd7f81c7c9c50867.png)  

By default, with no other specification, the library will use the lowercase name of the class as the table name, and the lowercase names of the fields for the column names. This behavior can be overridden, please see "[Customizing Tables with Annotations](https://github.com/StarDevelopmentLLC/StarData/wiki/Customizing-Tables-with-Annotations)" to do more, that is also the next part of this Tutorial.  
When you are done, continue to the "Saving and Loading Objects" page to continue this tutorial. 