To register new tables for the Caesar database, you have to create a new table using the `DatabaseTable` object.

```java
public void createTable() {
  DatabaseTable table = DatabaseTable.Builder("example_table", yourPluginInstance) // Your plugin instance is required to protect the table from modification by others.
    .addColumn("id", ColumnType.INTEGER, ColumnProperty.UNIQUE, ColumnProperty.AUTO_INCREMENT)
    .addColumn("other", ColumnType.STRING)
    .columnDefault("other", "somedefault")
    .build();
  databaseRegistry.registerTable(table);
```

You may also configure primary and foreign keys for your table:
```java
DatabaseTable.Builder(...)
  ...
  .primary("column")
  .foreign(otherTable, "foreignColumn", "thisColumn")
  .build();
```