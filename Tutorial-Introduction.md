# Tutorial Introduction
On this page, you will find what this tutorial will be using, however, most things are a drop-in replacement with little to no changes required from the library.  
The library supports SQLite, H2, Postgres and MySQL directly.  
The dependency shades and relocates the driver needed for that database type based on what the library supports.  
I have done in the past just simply replaced the database type before while changing connection details and it still works just fine.  
NOTE: This library DOES NOT support ALTER TABLE or ALTER DATABASE as I am not entirely sure how I want to handle this part, but it is planned for the future.  
NOTE: You should have a decent understand of Java and how to manage and run SQL based servers. This is not a SQL or Java Tutorial.  

## SQL Database
The SQL Database that is used in this tutorial is MySQL 8.0.35 installed via the MySQL Installer.  

## Database Management Interface. 
I am using phpMyAdmin installed and running using XAMPP for Windows 11 to view and manage the database, screenshots will be using this interface. I also have the MySQL Workbench installed and this may be used in case phpMyAdmin does not have what I need.  

## Java Version
The library is made in and compiled against Java 17, so this tutorial will be using Java 17. 

## Dependency Management Tool
I am using the Gradle Build Tool to manage the test project and dependencies, and Gradle is used as the dependency and build tool for StarData.
 
## Integrated Development Environment (IDE)
I am using IntelliJ IDEA Ultimate 2023.3 EAP for my Java IDE. Things may look a bit different, but any of the code and abilities can be replicated in any IDE of your choosing. Just make sure you know how to use your chosen IDE.  

## Code Setup
The entirety of the code in the tutorial is within a package in a "Test" project I created, and the main logic takes place in the Main method which is run directly. The classes are just in the same package as the Main Class.

## Image and Code Sharing
Throughout this tutorial I will be using Gyazo and GitHub Gist to share things about the tutorial and to demonstrate things. Gyazo will be embedded as an Image and Gists will be pasted as a link. Please do not just copy things that you don't understand, and I encourage you to make your own model following this tutorial to help you better understand the concepts.  
Not all code will be directly shared and will just use placeholders to help with readability of the tutorial and to help combat people just copy and pasting things without understanding what is being shown and taught. 

To continue, please go to "[Getting Started](https://github.com/StarDevelopmentLLC/StarData/wiki/Getting-Started)" Page