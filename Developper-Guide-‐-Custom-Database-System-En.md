# Adding Custom Database System

If you want to add your custom database system, it's ~achievable~.
_WIP, Not available_

## 1. Register Your New Database Type 
NOT OPERATIONAL

## 2. Create a Class Implementing `DatabaseType`
### a. Methods 
- The `getInstance()` method is called with each new database call. 
Example with MySQL: 
```java
public MySQL getInstance(){ // MySQL.java implements DatabaseType.
    if(c == null){ // c is a private static Connection variable.
        try{
            c = DriverManager.getConnection(url, log,pwd);
        } catch (SQLException e) {
            return null;
        }
    }
    return this;
}
```

- The `execute(String query)` method is called with each query, and the content of this query is directly transmitted to the database. Be cautious about SQL injections. You can also pass arguments to this query with `execute(String query, Object... args)`.
> ⚠️ The system is not operational as, for now, the queries are in SQL format. In the future, this will be generalized.

- The methods `getData(String query)` and `getData(String query, Object... args)` return an internally interpreted `QueryResult`. It is called when the mod fetches information from the database.

- The `checktables()` method is called at the mod's initialization. It ensures the presence of all tables and creates them if necessary.

### b. Exceptions

- You can use `DatabaseException` in case of an error related to the database.

## 3. Well... That's It

If everything has been done correctly, your system should work smoothly and without problems. If needed, send us a message on our discord.