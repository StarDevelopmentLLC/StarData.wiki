Foreign keys are a recent feature to this library, and did not exist in previous iterations.  
There are multiple ways that you can use Foreign Keys within StarData, however joins are not implemented yet, and I am not sure how I want to do this quite yet, however the foreign keys allow for interactions that make it far easier to manage complex data, much easier than previous iterations.  

## Concepts
So, in order to fully understand the foreign key system in StarData, we need to define some things so that we are all on the same page. 

### Foreign Key Parent-Child Relationship
The `child` is the class/table where the foreign key is created from.  
The `parent` is the class/table that is linked to from the child.  

### Registration Order
The order of registration is important, any classes that have a foreign key on another class need to have that other class registered first. This will become clear when we get into the examples. 

## Additonal Setup for the Tutorial
So in order to set up our foreign key relationships, we need to make some changes to our structure and add some classes to be used for tables.  
### Transaction Class
```java
@Name("transactions")
public class Transaction {
    //Private fields that consist of a long id, int amount, long timestamp, long personid, long storeid
    //Fields use the @Order annotation

    //Constructor that takes in an int amount and a long timestamp
    //Private no args constructor

    //Getters and Setters
    //IntelliJ IDEA generated toString() method
 ```  
### Address Class
```java
@Name("addresses")
public class Address {
    //Private fields that consist of a long id, int streetNumber, String city and String state
    //Fields use the @Order annotation
    
    //Constructor that takes in an int streetNumber, String city and String state
    
    //Private no args constructor
    
    //Getters and Setters
    //IntelliJ IDEA generated toString() method
}
```
### Store class
```java
@Name("stores")
public class Store {
    //Private fields that consist of a long id, String name, Address address
    //Fields use the @Order annotation
    //For now, use the @Ignore annotation on the address as that is not ready yet. 
    
    //Constructor that takes in a String name and an Address address
    
    //Private no args constructor
    
    //Getters and Setters
    //IntelliJ IDEA generated toString() method
}
```
I also added a field in `Person` for the address, and annotated with the `@Ignored` for now so that we can run it. 

Now that we have these classes, lets run the setup and take a look at the database now.  
If we take a look at the Designer tab in phpMyAdmin, we can see this:  
![](https://gyazo.com/df641ddafe3ec027700b5467833a4d7a.png)  
As a note, we will be using this during this part of the tutorial. 
 
## Example Structure
So, lets define how we want to relate the data to each other. 
* Each `Person` will have an `Address`
* Multiple people can have the same address
* Each `Person` will have a list of `Transactions` that are related to that person
* Each `Transaction` will have a reference to the storeid and the personid
* Each `Store` will have an address  
* Each `Store` will also have a list of transactions related to that store  

## Old Method of Management
Lets take a look at some code to see what it would look like to manage this data manually without usage of the Foreign Key system. 
The code in the link provided is strictly the code to manage the data itself and none of the supporting code exists.  
The Person and the Store class both have a field named `addressid` and this is set when the setAddress method is called, or in the case of the store, when it is passed into the constructor. This code does work as intended. 
[Clunk old method](https://gist.github.com/Firestar311/91b7a623ca0bc76dbb2afd0b6c8cad5f)  
Thanks the the most recent feature, there is a much better way of handling this type of stuff, the `Foreign Key` feature!

## Foreign Key Basics
There are only two additional annotations that you will use with foreign keys, `@ForeignKey` and `ForeignKeyStorage`. There are some other annotations as well, but they provide for more readability and you can do everything needed with the two mentioned annotations. We will cover these extra ones later.  

### @ForeignKey
This annotation is used on the field of the child class that you want to create a link to a parent class. This field should be either the same type as the Primary Key of the parent class, or of the parent class type itself. The library will translate this into the primary key type in the actual database.  
This annotation has one required parameter, `Class<?> value()`. The `value` name means that you don't have to provide the name of the option if you are just using it alone. This is the class of the parent table. The reason that it is being used here is to allow storing just the ID, but it also makes it easier to find the table itself as I don't have to do two loops, one for the tables and one for the columns, having this means I only need the table loop and check against the class. This is much faster, and I did benchmark this and this was a good option. There are two more options in this annotation, but we will be covering those later. Lets start using this annotation.  

We are going to add it to the address fields in both the `Store` and `Person` classes and remove the `addressid` field from both and any references to it. We can also remove the `@Ignored` annotation from these as well. This means that now, we need to make sure that the `Address` table is registered first, and we do that by calling the `registerClass` method for the address before both the store and person classes. These two don't matter for each other though. Both classes use the following code: 
```java
@ForeignKey(Address.class)
private Address address;
```
Note: They both use the `@Order` annotation, but I am ommitting it here for clarity.  
In our code to generate the data, all we need to do is create the address and assign it to the appropriate classes.  
For this, I just added constructor parameters and just having it generate from there.  
So the Person generation now becomes two lines, one to generate the gender and the other we can just call the `database.save(...)` method while creating a new instances as our later stuff grabs it from the database.  
The Store generation we can do in one line:  
```java
for (int i = 0; i < 10; i++) {
    Gender gender = randomGender();
    database.save(new Person(randomFirstName(gender), randomLastName(), gender, randomAddress(), randomAge(), randomWeight(), randomHeight(), randomPosition()));
}

for (int i = 0; i < 3; i++) {
    database.save(new Store(randomFirstName(randomGender()) + " " + randomStoreType(), randomAddress()));
}
```
And we do not need any logic when we load the data, so we can just completely remove the two loops that check for the address, and we don't even need to manually load the addresses since we don't need them.  
The code related to transactions didn't change, but we can handle that later.  
If we take a look that the `people` table, we can see that we have a constraint now  
![](https://gyazo.com/f051fe539cbb6b6ed245148ebe659797.png)  
A similar one exists on our `stores` table as well.  
![](https://gyazo.com/3340633e5e8e83a75419de1a289427dc.png)  

If we take a look at the table in phpMyAdmin and browse it, we can see an `address` column in both, and it has the id for the address itself, phpMyAdmin also allows you to click on this id and see the entry in that table, this is one of the reasons I am using phpMyAdmin for this as it can do stuff like this, which allows to show and explain demonstrations a little easier, while still working on the actual database. Your milage may vary depending on the tool you use.  
If we also take a look at the Designer table under the database, we can see the relationship between these tables.  
![](https://gyazo.com/38b7f2607cf3a58f0242bdab02cdbcbe.png)  
Hopefully this helps to explain what this does for the data.  
For both the `Stores` and `People` table, this creates a Many-To-One relationship between Stores/People and the Addresses table. This means that Many People/Stores can have the same address, and one address can link to many people. In the context of the `Addresses` table, the relationship is called-One to-Many. 
It is also possible to create a One-To-One relationship, however to prevent circular loading (At least until I can fix this), you must use an id field directly in the other class. We will be seeing a little of this with the `Transaction` implementation.  
This library does not support Many-To-Many relationships.  

### Using @ForeignKey with @ForeignKeyStorage
This part of the foreign key system allows you to store a One-To-Many relationship in a class. Our example will store a list of transactions in Lists in both our `Person` and `Store` classes.  
Do note: In order to avoid loading uncessary data, not all relationships will be loaded if multiple foreign keys exist between tables. Just the ones related to the table being loaded.  
First, lets add the Foreign Key annotation to the two fields in the `Transaction` class.  
```java
@ForeignKey(Person.class)
private long personid;
    
@ForeignKey(Store.class)
private long storeid;
```
This is the bare minimum to get it to work, however it won't look for the storage fields in the other classes, it will just create the relationship in the database.  
In order for us to be able to have this to be stored in the classes, we need to add the `@ForeignKeyStorage` annotation to the relevant fields.  
Lets take a look at how we set this up for the `Person` class and I will go through it and we can then do the same for the `Store` class after.  
```java
@ForeignKeyStorage(clazz = Transaction.class, field = "personid")
protected List<Transaction> transactions = new ArrayList<>();
```
There are two required parameters for Collections(Lists, Sets mainly) and three required parameters for Maps (Like HashMaps and TreeMaps).  
These fields require you to have them instantiated upon the no-args constructor call. For this example, I am just doing it when I am declaring the field.  
The first parameter is the class of the other table that has the `@ForeignKey` annotation. The second parameter is the name of the field with the `@ForeignKey` annotation.  
Why do you need to provide these? Well, Java Generics are kind of weird and is unreliable for having the type at runtime, so that means that the first parameter makes it so that we have absolute confidence that we are using the correct type. The second parameter is to prevent issues with multiple parameters using the `@ForeignKey` annotation as it can be used for other reasons. This just makes sure that the library is looking at the correct field. I ran into issues without this parameter during my testing.  
The third one is the name of the field for the key of a map. this only needs to be provided if we are storing it in a map. Do not use the primary key to store this in maps if you are using an auto-increment id. This can cause issues if the key has get to be generated.  
Now we can do the same thing as we did above for the Person class in the Store class.  
When doing this type of relationship, the one with the storage annotation needs to be registered before the other class, much like with using foreign keys without the storage.  
And now we can clean up the code and completely remove retrieving the transactions manually.  
[Improved Code](https://gist.github.com/Firestar311/3450d85c3ef1dd71e2e952e4d5fa2754)  
And lets take a look at the console output of a person and store. 
```text
Person{id=3, firstName='Scarlett', lastName='Cruz', gender=FEMALE, age=60, weight=36.38, height=5.42, position=Position{x=-7, y=58, z=-59}, address=Address{id=3, streetNumber=172, city='Los Angeles', state='NC'}, transactions=[Transaction{id=6, amount=808, timestamp=2614402706, personid=3, storeid=3}, Transaction{id=14, amount=87, timestamp=8520023133, personid=3, storeid=3}]}
Store{id=1, name='Nathan Gas', address=Address{id=11, streetNumber=554, city='North Las Vegas', state='MI'}, transactions=[Transaction{id=8, amount=877, timestamp=7058287891, personid=4, storeid=1}]}
```
I was going to use Store #3, but that had a lot of transactions and had the longest console line, so I decided not to use that one.  

Another benefit of using the `@ForeignKeyStorage` annotation is that the library will take what is stored in there and save it after the parent one is saved and update anything that is needed.  
Lets simplify our database seeding to a single Person a single transaction (We will ommit the store for now) and a single address.  
```java
Gender gender = randomGender();
Person person = new Person(randomFirstName(gender), randomLastName(), gender, randomAddress(), randomAge(), randomWeight(), randomHeight(), randomPosition());
Transaction transaction1 = new Transaction(random.nextInt(1, 1000), random.nextLong(100000, 10000000000L), 1, 0);
Transaction transaction2 = new Transaction(random.nextInt(1, 1000), random.nextLong(100000, 10000000000L), 1, 0);
person.getTransactions().addAll(List.of(transaction1, transaction2));
database.save(person);
```
Here is the console output after saving and then getting it back from the database.  
```text
Person{id=1, firstName='Sophie', lastName='James', gender=FEMALE, age=56, weight=463.19, height=3.0, position=Position{x=46, y=87, z=-77}, address=Address{id=1, streetNumber=607, city='Pompano Beach', state='IA'}, transactions=[Transaction{id=1, amount=611, timestamp=5360592922, personid=1, storeid=0}, Transaction{id=2, amount=318, timestamp=3390230559, personid=1, storeid=0}]}
```  
We can do the same thing for the stores, but just ommit the personid. For this tutorial, I will not do that though as it is pretty much the same thing as above.  

### Customizing Update and Delete Behavior for ForeignKeys
Another thing that the `@ForeignKey` annotation does is that it allows us to customize what happens to records an updates and deletes.  
Please see your database documentation for the foreign key behaviors `onUpdate` and `onDelete` as well as the values `CASCADE`, `NO ACTION`, `SET NULL`, and `RESTRICT`. By default these are set to `RESTRICT`.  
For our example, it makes sense that if we want to delete a `Store` or `Person`, we should set the corresponding transaction's reference to `null`, so we will use the `onDelete`, `SET_NULL` values.  
```java
@ForeignKey(value = Person.class, onDelete = FKAction.SET_NULL)
private long personid;

@ForeignKey(value = Store.class, onDelete = FKAction.SET_NULL)
private long storeid;
```
NOTE: When using multiple values for annotations in java, you have to specify the name of the parameters for each one. This is default Java Behavior.  
Alternatively, we can just use the shortcut annotations for `@FKOnDelete` and the one for `@FKOnUpdate` if that one is needed.  
```java
@ForeignKey(Person.class)
@FKOnDelete(FKAction.SET_NULL)
private long personid;
    
@ForeignKey(value = Store.class)
@FKOnDelete(FKAction.SET_NULL)
private long storeid;
```
Doing either way is perfectly fine. Some devs love their annotations and some love just a single annotation. This is up to you.  
We can also do this for the `address` field in the `Person` class so that if an address is removed, we can update the `address` column in the `people` table.  
```java
@ForeignKey(Address.class)
@FKOnDelete(FKAction.SET_NULL)
protected Address address;
```  
## Joins using Foreign Keys
The library supports joining data from tables only if they have a foreign key. SQL supports it for non-foreign keys, but due to the way that things are set up, you need a foreign key in order to use joins in this library.  
This library also does not support joining more than two tables. SQL supports this, however, I am not sure about the best way to go about this type of thing. If you really need to do multi-table joins, then you can use the `Database.executeQuery` method to execute raw SQL on the datbase.
The method for this joining is as follows:  
```java
SQLDatabase.join(Class<T> joinHolderClass, JoinType joinType, Class<?> leftSide, Class<?> rightSide);
```
This method returns a `List<T>` that will never be null. You will get an exception before this returned list is null.  
The `joinHolderClass` is a class that just holds the information of the join. The field names of this class must be the same as the column names of the other two classes,  You can have fields missing and the library will not populate those then. And you must have a default no-args constructor for this one as well, the same thing as table classes. This is also the `T` type for the return. For the `primary key` fields. They must be named `{classname}id` as when the library is parsing these into an SQL statement, it aliases both primary key columns so that they are easier to identify when parsing the returned results. And you can't have two fields with the same name anyways. In the future, you will be able to alias the names using annotations, but that will be in a future update.  
The `joinType` is the type of join that you want to accomplish. This library only supports `LEFT`, `RIGHT` and `INNER` as these are the only common ones between all supported SQL Databases. Please see your database documentation for what these types do to the return.  
The `leftSide` is the table class that has the field with the `@ForeignKey` annotation. 
The `rightSide` is the table class is referenced by the `@ForeignKey` annotation.  

Lets take a look at an example of doing this type of thing.  
Our holder class `PersonAddressHolder` (I suck at naming things, so deal with it):  
```java
public class PersonAddressHolder {
    private long personid;
    private String firstName;
    private String lastName;
    private Gender gender;
    private int age;
    private float weight;
    private float height;
    private Position position;
    private long addressid;
    private int streetNumber;
    private String city;
    private String state;

    //Getters
    //IntelliJ IDEA generated toString method
}
```
I didnt specify a no-args constructor because I am not creating other constructors. Also this class doesn't really need it as it's only purpose is to be used with the Join system and is instantiated by the library.  

Getting the results from the database:  
```java
List<PersonAddressHolder> joinedRecords = database.join(PersonAddressHolder.class, JoinType.LEFT, Person.class, Address.class);
for (PersonAddressHolder joinedRecord : joinedRecords) {
    System.out.println(joinedRecord);
}
```
And here is the console output: 
```text
PersonAddressHolder{personid=1, firstName='Emilia', lastName='Butler', gender=FEMALE, age=43, weight=432.19, height=3.0, position=Position{x=94, y=57, z=22}, addressid=1, streetNumber=356, city='Manchester', state='NH'}
PersonAddressHolder{personid=2, firstName='Nova', lastName='Nichols', gender=FEMALE, age=87, weight=264.56, height=3.08, position=Position{x=-1, y=55, z=31}, addressid=2, streetNumber=277, city='North Charleston', state='ND'}
PersonAddressHolder{personid=3, firstName='Micah', lastName='Scott', gender=MALE, age=43, weight=200.75, height=6.67, position=Position{x=-15, y=-48, z=84}, addressid=3, streetNumber=229, city='Honolulu', state='NJ'}
PersonAddressHolder{personid=4, firstName='Serenity', lastName='Jimenez', gender=FEMALE, age=64, weight=171.19, height=4.0, position=Position{x=-91, y=10, z=50}, addressid=4, streetNumber=219, city='Sebastian', state='CO'}
PersonAddressHolder{personid=5, firstName='Camila', lastName='Nguyen', gender=FEMALE, age=91, weight=449.38, height=1.83, position=Position{x=-48, y=-18, z=64}, addressid=5, streetNumber=433, city='Port Orange', state='ND'}
PersonAddressHolder{personid=6, firstName='Easton', lastName='Young', gender=MALE, age=74, weight=325.25, height=7.25, position=Position{x=45, y=-58, z=-31}, addressid=6, streetNumber=306, city='Santa Maria', state='WV'}
PersonAddressHolder{personid=7, firstName='Luca', lastName='Munoz', gender=MALE, age=1, weight=85.13, height=5.42, position=Position{x=-47, y=13, z=-30}, addressid=7, streetNumber=164, city='Oklahoma City', state='HI'}
PersonAddressHolder{personid=8, firstName='Angel', lastName='Cole', gender=MALE, age=2, weight=38.25, height=6.33, position=Position{x=-58, y=49, z=-85}, addressid=8, streetNumber=897, city='Albany', state='MI'}
PersonAddressHolder{personid=9, firstName='Samuel', lastName='West', gender=MALE, age=37, weight=164.19, height=7.08, position=Position{x=-87, y=70, z=29}, addressid=9, streetNumber=542, city='Moreno Valley', state='CT'}
PersonAddressHolder{personid=10, firstName='Mila', lastName='Gray', gender=FEMALE, age=48, weight=363.94, height=6.5, position=Position{x=-88, y=-29, z=-43}, addressid=10, streetNumber=234, city='Kenosha', state='SC'}
```  