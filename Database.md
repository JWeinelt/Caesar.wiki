Caesar backend needs a database environment in order to work.
2 types of storage are supported:
- MySQL (+ MariaDB)
- MSSQL

It is recommended to use a dedicated database user just for Caesar, which is restricted to just the host Caesar is running on.

Run this script when using MySQL:
```sql
/* Create a user */
CREATE USER 'caesar'@ 'localhost' IDENTIFIED BY 'your_strong_password';

/* Grant all privileges needed*/
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, 
      CREATE VIEW, SHOW VIEW, 
      CREATE ROUTINE, ALTER ROUTINE, EXECUTE,
      TRIGGER
ON caesar.* TO 'caesar'@'localhost';
/* Apply changes */
FLUSH PRIVILEGES;
```
And this when using MSSQL:
```SQL
-- Create user's login on server
CREATE LOGIN caesar WITH PASSWORD = 'your_strong_password';

USE caesar;

CREATE USER caesar FOR LOGIN caesar;

GRANT SELECT, INSERT, UPDATE, DELETE, 
      CREATE TABLE, ALTER, 
      CREATE VIEW, 
      EXECUTE
TO caesar;
```

Replace `'your_strong_password'` with a good password, e.g. generated with [LastPass]().

> [!WARNING]
> You have to create the schema/database 'caesar' before creating the user! If > you want to use another name, use it, but then you have to run the > advanced setup.

## List of needed permissions
| Description | MySQL | MSSQL |
| ----------- | -------------- | -------------- |
| Fetching data from database | `SELECT` |  `SELECT` | 
| Updating data | `UPDATE` |  `UPDATE` | 
| Add new data | `INSERT` |  `INSERT` | 
| Delete data | `DELETE` |  `DELETE` | 
| Create tables and views needed | `CREATE`, `CREATE VIEW` |  `CREATE TABLE`, `CREATE VIEW` | 
| Update tables and views after updates | `ALTER` |  `ALTER` | 
| Create automated procedures | `CREATE ROUTINE`, `ALTER ROUTINE`, `EXECUTE`, `TRIGGER` |  `EXECUTE` | 
