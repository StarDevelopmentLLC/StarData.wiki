# Customizing Tables with Annotations
_General Note: I plan on adding some more annotations that do the same things as some of the other ones that you have to provide arguments for. Keep an eye on the release notes. The existing annotations are here to stay though._ 

## Customizing the Table
There is only one annotation that is used for tables and that is the `@Name` annotation from the package `com.stardevllc.stardata.api.annotations`. The value you provide in this annotation has the highest priority. If this is not provided, then the name of the class is used.  

## Customizing the Fields (Columns)
### Name
You can use that same annotation for customizing the name of the column in the database. Same rules apply for columns as it does for tables.  
### AutoIncrement
This allows you to have other number based fields to be set as an auto-incrementing value. This annotation does not take in any arguments. 
### DBNotNull
This allows you to specify that the column is not allowed to have null values. This means Exceptions are thrown if a null value is attempted to be inserted into a column. The `DB` prefix is to prevent conficts with other annotation libraries.  
### Ignored
This allows you to tell the library to ignore the field as a column. 
### Order
This allows you to customize the column order in the table. This is lowest to highest. So the lowest with be the left most column and the highest will be the right most column. Unordered Columns will be after ordered columns. This ranges between 0 and 999 (Inclusive)
### Type
This allows to customize the SQL Data Type. This is mostly used for customizing Varchar/Text columns. This takes in a single string, and this must be the full valid SQL Type.  
Note: I plan on adding annotations for the most commonly used types to allow easier customization.  
### Unique
This allows you to sst a column to only allow unique values in the table. Exceptions are thrown if duplicate values are inserted. This is default JDBC behavior.  