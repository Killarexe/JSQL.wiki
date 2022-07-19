# Welcome to the JSQL wiki!
JSQL is a java based library to communicate between SQL databases.
## There are a few tutorials to learn JSQL:
### Tutorial 1: Connect to a Database.
Step 1: Create a JSQL instance:
```java
import github.killarexe.jsql.JSQL;

public class Tutorial1{
    public static void main(String[] args){
        JSQL jsql = new JSQL("localhost", "user", "password"); //You need to put the host(no port), the user and the password.
    }
}
```
Step 2: Connect to a database
Before to use this code make sure that the database is created!
```java
import github.killarexe.jsql.JSQL;
import github.killarexe.jsql.Database;

public class Tutorial1{
    public static void main(String[] args){
        JSQL jsql = new JSQL("localhost", "user", "password"); //You need to put the host(no port), the user and the password.
        Database database = jsql.connectToDataBase("database_name"); //Make sure the database is created or it will not work!
    }
}
```
And that's it! You are connected to your database then you can execute sql code like this:
```java
database.executeQuery("SQL CODE HERE!"); //For SELECT code
database.executeUpdate("SQL CODE HERE!") //For INSERT, UPDATE, DELETE code
```

### Tutorial 2: Create a table.
To create a table is simple with JSQL.

Step 1: Create a table instance
```java
import github.killarexe.jsql.*;

public class Tutorial2{
    public static void main(String[] args){
        JSQL jsql = new JSQL("localhost", "user", "password");
        Database database = jsql.connectToDataBase("database_name");
        Table table = new Table("users", database, new Table.Property[]{ //Table name is "users"
            new Table.Property("id", "int", Table.Property.KeyType.PRIMARY, Table.Property.KeyType.NOT_NULL), //Contains an id
            new Table.Property("name", "varchar(255)", Table.Property.KeyType.NOT_NULL), //Contains a name
            new Table.Property("age", "int", Table.Property.KeyType.NOT_NULL) //Contains an age
        });
    }
}
```
Step 2: Create the table in the database using this:
```java
table.createTable(); //If is already exist nothing will happen.
```

### Tutorial 3: Manipulate a table.

Step 1: Get a Table instance.
You can get by using create a table tutorial or by doing this only if the already exist:
```java
Table table = new Table("users", database);
```

