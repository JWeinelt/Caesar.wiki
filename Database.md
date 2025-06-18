Caesar backend needs a database environment in order to work.  
Currently, the following storage types are supported:

- MySQL (including **MariaDB**)
- **MSSQL**
- **PostgreSQL**
- **Oracle SQL**
- **SQLite**
- **H2**

> [!TIP]
> It is recommended to use a **dedicated database user** just for Caesar, which is restricted to just the host Caesar is running on.

> [!WARNING]
> Natively, Caesar supports both H2 and SQLite. These databases are **not recommended for productive systems.** Please note that subservers also may need access to a database. Therefore, when using SQLite or H2, some functions may not be available.

You **must create the schema/database `caesar`** before creating the user!  
If you want to use another name, feel free to do so — but you will need to run the **advanced setup** accordingly.

---

## 💾 Setup Instructions

### MySQL / MariaDB

```sql
-- Create user
CREATE USER 'caesar'@'localhost' IDENTIFIED BY 'your_strong_password';

-- Grant necessary privileges
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, 
      CREATE VIEW, SHOW VIEW, 
      CREATE ROUTINE, ALTER ROUTINE, EXECUTE,
      TRIGGER
ON caesar.* TO 'caesar'@'localhost';

-- Apply changes
FLUSH PRIVILEGES;
```

### MSSQL
```sql
-- Create login
CREATE LOGIN caesar WITH PASSWORD = 'your_strong_password';

-- Switch to database
USE caesar;

-- Create database user
CREATE USER caesar FOR LOGIN caesar;

-- Grant privileges
GRANT SELECT, INSERT, UPDATE, DELETE, 
      CREATE TABLE, ALTER, 
      CREATE VIEW, 
      EXECUTE
TO caesar;
```

### PostgreSQL
```SQL
-- Connect as superuser and run:
CREATE ROLE caesar LOGIN PASSWORD 'your_strong_password';

-- Create schema manually if not existing
CREATE SCHEMA caesar AUTHORIZATION caesar;

-- Grant privileges
GRANT CONNECT ON DATABASE caesar TO caesar;
GRANT USAGE ON SCHEMA caesar TO caesar;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA caesar TO caesar;
GRANT CREATE, USAGE ON SCHEMA caesar TO caesar;
GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA caesar TO caesar;
```

> [!NOTE]
> For future-proofing, consider using ALTER DEFAULT PRIVILEGES as Caesar will create tables/functions dynamically after setup.

### Oracle SQL
```SQL
-- As DBA user
CREATE USER caesar IDENTIFIED BY your_strong_password;

-- Grant tablespace and roles
GRANT CONNECT, RESOURCE TO caesar;

-- Optional: create dedicated schema/tablespace
-- GRANT UNLIMITED TABLESPACE TO caesar;

-- Grant object privileges
GRANT CREATE TABLE, CREATE VIEW, CREATE PROCEDURE, CREATE SEQUENCE TO caesar;
```

### SQLite
No explicit setup needed.

Caesar will use a .db file (caesar.db) in the specified path.
Make sure the application has read/write access to the file location.

> [!WARNING]
> This mode is not recommended for production but is perfect for testing, small environments, or embedded systems.

### H2 Database
No external user setup required if using embedded mode.

In case of server mode, provide a user manually:
```SQL
CREATE USER caesar PASSWORD 'your_strong_password';
GRANT ALL ON SCHEMA PUBLIC TO caesar;
```

> [!NOTE]
> For embedded use, just configure the path to your `.h2.db` file.

> [!WARNING]
> This mode is not recommended for production but is perfect for testing, small environments, or embedded systems.

## 📋 List of needed permissions
Description | MySQL / MariaDB | MSSQL | PostgreSQL | Oracle SQL | SQLite / H2
-- | -- | -- | -- | -- | --
Fetching data from database | `SELECT` | `SELECT` | `SELECT` | `SELECT` | Auto-granted
Updating data | `UPDATE` | `UPDATE` | `UPDATE` | `UPDATE` | Auto-granted
Add new data | `INSERT` | `INSERT` | `INSERT` | `INSERT` | Auto-granted
Delete data | `DELETE` | `DELETE` | `DELETE` | `DELETE` | Auto-granted
Create tables and views needed | `CREATE`, `CREATE VIEW` | `CREATE TABLE`, `CREATE VIEW` | `CREATE`, `CREATE VIEW` | `CREATE TABLE`, `CREATE VIEW`, `CREATE SEQUENCE` | Auto-granted
Update tables and views after update | `ALTER` | `ALTER` | `ALTER` | `ALTER` | Auto-granted
Create procedures, routines, etc. | `CREATE ROUTINE`, `ALTER ROUTINE`, `EXECUTE`, `TRIGGER` | `EXECUTE` | `EXECUTE` | `CREATE PROCEDURE`, `EXECUTE` | Auto-granted

## 🔐 Password Hint
Replace `'your_strong_password'` with a good, complex password.
You may use tools like LastPass or Bitwarden to generate secure ones.