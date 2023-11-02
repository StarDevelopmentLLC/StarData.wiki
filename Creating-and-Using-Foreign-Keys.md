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
Note: The both use the `@Order` annotation, but I am ommitting it here for clarity.  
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
For both the `Stores and `People` table, this creates a Many-To-One relationship between Stores/People and the Addresses table. This means that Many People/Stores can have the same address, and one address can link to many people. In the context of the `Addresses` table, the relationship is called-One to-Many. 
It is also possible to create a One-To-One relationship, however to prevent circular loading (At least until I can fix this), you must use an id field directly in the other class.  
