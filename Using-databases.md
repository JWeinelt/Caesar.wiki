You are able to use the database provided by the core system with your plugin.

To do so, you need to retrieve the `DatabaseRegistry`:

```java
DatabaseRegistry databaseRegistry = DatabaseRegistry.getInstance(yourPlugin);
```

With this object, you are able to perform SQL statements, queries and create tables.

> [!CAUTION]
> For security reasons, you need the `DatabaseTable` object of a table to delete it. Therefore, you can't delete any tables created by other plugins or by the Caesar core.

Have a look at [this page](https://github.com/JWeinelt/Caesar/wiki/Creating-database-tables) to see how you can create new tables.

### Retrieving a `DatabaseTable` object
To get an object of a table created by your plugin, just call it from the `databaseRegistry`:
```java
// If the table was not created by the plugin, it is read-only.
DatabaseTable table = databaseRegistry.getTable("sometable");
```
After that, you can execute different operations directly on the table:
```java
// Insert a row
DatabaseRow row = table.createNewRow()
  .value("id", 1)
  .value("other", "somevalue"); // Make a new row and set the values for the columns
table.insertRow(databaseRow); // Execute the action
// For batch processing: table.insertRowBatch(DatabaseRow... rows);

// Create a new object that makes a WHERE condition
// Can be used with UPDATE, DELETE, SELECT
ExecuteCondition condition = new ExecuteCondition().require("column", "value").requireLower("intValue", 1);

// Prepares an UPDATE statement. You can define which columns are updated with which values.
RowUpdate update = new RowUpdate().column("column", "value");
// Update the row(s) specified by the WHERE condition setting the columns add to the RowUpdate object
table.updateRow(update, condition);

// Deletes a row depending on the given WHERE condition
table.deleteRow(condition);

// Selecting data from the table
ResultSet set = table.select(); // Also: table.select(condition) for WHERE
// table.select(String[] columns, condition) for selecting only a set of columns
while (set.next()) {
  // Do something with the result
}
set.close();
// Do not forget to close it to make it more performant.
```