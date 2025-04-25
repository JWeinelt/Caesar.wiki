You are able to use the database provided by the core system with your plugin.

To do so, you need to retrieve the `DatabaseRegistry`:

```java
DatabaseRegistry databaseRegistry = DatabaseRegistry.getInstance();
```

With this object, you are able to perform SQL statements, queries and create tables.

> [!CAUTION]
> For security reasons, you need the `DatabaseTable` object of a table to delete it. Therefore, you can't delete any tables created by other plugins or by the Caesar core.

Have a look [here](https://github.com/JWeinelt/Caesar/wiki/Creating-tables) to see how you can create new tables.