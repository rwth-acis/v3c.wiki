To get the Project running, you need to do several things

1. Clone the Project (if you haven't done it already)
2. Setup the Database
3. Creating Learning Layers Account
4. Setup config file
5. Start the system

For all these steps please visit the according site for your system:
[Windows](Setting up the environment (Windows))
[Linux](Setup Enviroment Linux)

## Setup Database

There are multiple ways, to setup the database. The following will show you 2 different Options.

### 1.Option: Command line

To create the Projects database enter your project folder and start the mysql command line via terminal (mysql --user="yourusername" --password="yourpassword"). After that, just type in the commands in the given order:

```sql
CREATE USER v3c; (or any other name)
CREATE DATABASE v3c_database; (or any other name)
grant all privileges on v3c_database.* to 'v3c'@'localhost' identified by 'v3c';
FLUSH PRIVILEGES;
USE v3c_database; (your above created database name) 
SOURCE v3c.sql (this will run the script named 'v3c.sql' inside the Project folder)
SOURCE v3c-data.sql ( this will insert some dummy courses into your project. Only used for demo/testing)
```

After the script is finshed, you can exit the mysql command line.
