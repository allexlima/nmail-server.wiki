Nmail uses PostgreSQL as the DBMS. In this page, you will learn how to setup the `n_mail` database and the necessary tables. This tutorial (and all the others)  will consider that you are using an Unix-like operating system. On the other hand, if you are using a Windows OS the steps may be different.
#### Index
- [Installing PostgreSQL](#installing-postgresql)
- [[Bonus] How to create an user in PostgreSQL](#bonus-how-to-create-an-user-in-postgresql)
- [Creating the database](#creating-the-database)
- [Database structure](#database-structure)
- [Importing the tables](#importing-the-tables)
- [Creating the `settings` file](#creating-the-settings-file)
- [Testing the database module with PyTest](#testing-the-database-module-with-pytest)

### Installing PostgreSQL
- For Debian users: `apt-get install postgresql`
- For ArchLinux users: `pacman -S postgresql`
- For MacOS users: `brew install postgresql`
- You also can access the official [download page](https://www.postgresql.org/download/) and select an equivalent version with your operating system.

After you successfully install postrgresql, you must `start` the service. 
- Linux-like users can run:
```sh
systemctl start postgresql
# or
systemctl start postgresql.service
```
- and MacOS users:
```sh
pg_ctl -D /usr/local/var/postgres start && brew services start postgresql
```

### [Bonus] How to create an user in PostgreSQL
The default user in postgresql is `postgres` with a blank password. You can use this user in your local instances. However, to improve the database security is important use an user with a password. It is not so hard and there are two ways to do it. You can:

- In terminal, just run `createuser -P --interactive` and an assistant will lead you.

Or
- Execute `psql -U postgres` in terminal to access PostgreSQL CLI, then type:
```sql
CREATE USER <YOUR_DB_USERNAME> WITH PASSWORD '<YOUR_DB_PASSWORD>';
GRANT ALL PRIVILEGES ON DATABASE "n_mail" to <YOUR_DB_USERNAME>;
```
Do not forget to replace `<YOUR_DB_USERNAME>` and  `<YOUR_DB_PASSWORD>` to your username and password, respectively. To delete an user, you can run in `dropuser <YOUR_DB_USERNAME>`.

### Creating the database
### Database structure
![EERM diagram.png](https://github.com/allexlima/nmail-server/blob/master/aux/db/EERM%20diagram.png?raw=true)
### Importing the tables
### Creating the `settings` file
### Testing the database module with PyTest
