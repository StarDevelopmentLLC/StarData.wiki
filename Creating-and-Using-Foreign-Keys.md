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

MORE COMING (WIP)