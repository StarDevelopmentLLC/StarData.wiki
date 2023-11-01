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
## Creating some data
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
[People Table](https://gyazo.com/b3cfcc7729e28ce037eff556982df501)  
