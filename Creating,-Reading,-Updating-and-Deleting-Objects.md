## Changes I made to the Person class
* Added a `@Name("people")` value to the Person class to name the table `people`. 
* Added `@Order` annotations to the fields in going in order to ensure column order. 
* Added `@Type("varchar(20)")` annotations to the firstName and lastName fields as the longest name is less than 20. This is considered good practice to restrict column lengths where possible. I just created a method to loop through the names to find the largest char count.  
For reference, this is what the fields look like now: 
```java
@Order(1) protected long id;
@Order(2) @Type("varchar(20)")protected String firstName;
@Order(3) @Type("varchar(20)") protected String lastName;
@Order(4) protected Gender gender;
@Order(5) protected int age;
@Order(6) protected float weight;
@Order(7) protected float height; 
```
You can stack the annotations on top of the fields, but you can also do it inline with them, which is what I did. This is just a matter of preference and changes nothing about how it functions.  
Below is a screenshot of the new structure of our table.  
![Changed People Table](https://gyazo.com/8e8d1528a66fd631903b6743ce069925.png)  
## Creating and saving data
So now we are going to randomly generate 10 people and save them to the database.  
```java
for (int i = 0; i < 10; i++) {
    Gender gender = randomGender();
    Person person = new Person(randomFirstName(gender), randomLastName(), gender, randomAge(), randomWeight(), randomHeight());
    database.save(person);
}
``` 
The functions called in the constructor are just static methods that I created to allow me to do this in a single line.  
The `database.save(person);` line just saves it to the database, this will also update the Primary Key field if it is set to autoincrement.  
Our table now looks like this:  
![People table](https://gyazo.com/b3cfcc7729e28ce037eff556982df501.png)  
Note about the implementation of the random methods: I didn't add anything to check for what would be considered valid for the height and weight stats. They are just random within certain, overall bounds. The weight and height does round to two decimal places though.  

## Reading Data from the Database
Now that we have data in the table, we can get it from the database using one of three `SQLDatabase.get()` methods.  All three methods return a `List<T>` regardless of how many entries exist. This `List` will **never** be null. However you may get an exception thrown at you, but the `List` will not be null. 

### SQLDatabase.get(Class<T> tableClass)
This method just gets all data from the table that matches the class.  
```java
List<Person> people = database.get(Person.class);
``` 
And if we loop through and print it to the console, we get the following output.  
![People output](https://gyazo.com/e3de358279430ebd4c3d52130938e232.png)  

### SQLDatabase.get(Class<T> tableClass, String column, Object columnValue)
This one we can provide the name of a column. This must be the final name of the column, although this check is case-insensitive. I will probably make it so that you can also get the column based on the field name. But that is for the future.  
```java
List<Person> results = database.get(Person.class, "id", 1);
```
This set of arguments will return a single result since the ID field is the primary key. But again, it still returns a list as you don't have use the Primary Key field.
### SQLDatabase.get(Class<T> tableClass, String[] columns, Object[] columnValues)
This works similar to the previous one, but allows you to filter based on multiple columns. You must go in order for each column to value and the two arrays must be of equal length, otherwise you will get Exceptions. 

## Updating Data in the Database
We can update data just as easily as we save it.  
Here is the row that we will manipulate  
![Person 1](https://gyazo.com/f8e634faee9255cb3962aada0c65e636.png)
```java
Person person = database.get(Person.class, "id", 1).get(0);
person.setWeight(randomWeight());
database.save(person);
```
Running this changes the table row to:  
![](https://gyazo.com/e4bcc55183a7f002ad968f9dda9f45db.png)  
And just for extra surity, if we had printouts when we ran this code, we get the following in the console:  
```text
Person{id=1, firstName='Genesis', lastName='Guzman', gender=FEMALE, age=71, weight=472.31, height=7.67}
Person{id=1, firstName='Genesis', lastName='Guzman', gender=FEMALE, age=71, weight=269.63, height=7.67}
```
## Deleting Data from the Database
We can delete data pretty easily, there are two methods provided for doing this:  

### SQLDatabase.delete(Class<T> tableClass, Object primaryKeyValue);
This just simply deletes the data based on providing the table class, and the value of the primary key that you want to delete from that table.  
```java
database.delete(Person.class, 1);
```
### SQLDatabase.delete(Object object);
This method allows you to delete the row that matches the provided argument. 
```java
Person person = database.get(Person.class, "id", 1).get(0);
database.delete(person);
```
For the sake of this tutorial, I didn't actually run this, but I know it works. 

## Next Steps
There are a few more topics to cover for this library, `TypeHandler`s, `ObjectCodec`s and `Foreign Keys`. You can take a look at those wiki pages. I do recommend the `TypeHandler` and `ObjectCodec` ones before you get into `Foreign Keys`. 