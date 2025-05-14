The setup is on all systems quite similar. The only difference is the window design :)

So, let's start with the setup on the server-side. When starting the server's application using `./start.sh`,
it will load some libraries. Then, Caesar will ask you these questions:

**Do you accept the Mojang EULA?**

You must answer this with 'yes'. Otherwise, you can't use Caesar.

***

**On which address should the Caesar Server run on?**

Choose a public IP address here, otherwise you won't be able to connect from outside your server.

***

**Which port should Caesar use?**

The default port is `49850`. Change it if you want.

After these basics, Caesar needs a connection to a database.

***

**Which type of database do you want to use?**

*Available answers: `MySQL`, `MSSQL`, `MariaDB`, `PostgreSQL`, `OracleSQL`, `SQLite`, `H2`*

Use one of the available answers, depending on your database.

***

**Enter the address of your database.**

Enter the host address of your database server here. If you want to use localhost, just hit enter.
If you want to use a different port than default, write the hostname with `:port` afterwards.
> [!TIP] 
> Example:
>
> `localhost:3307`

***

**Enter your database username.**

Here, you have to enter the name for the user Caesar should use. Head to [Securing Caesar](https://github.com/JWeinelt/Caesar/wiki/How-to-secure-Caesar) for more information on how to make it safe.

***

**Enter the password for the user.**

Enter the password of the database user.

***

**Which database should we use?**

Type the name of the database schema Caesar should use.

> [!NOTE]
> You are able to change these settings afterwards. But for installation, a valid database connection is essential.

***

To get Caesar working, you have to create a database user with some privileges. Head to [this guide](https://github.com/JWeinelt/Caesar/wiki/Database) for more information.

Now, Caesar creates an internal user with these credentials:

**Username:** `admin`

**Password:** `admin`


> [!CAUTION]
> The `admin` user persists only for 20 minutes!

Now, proceed by setting up Caesar in the client.