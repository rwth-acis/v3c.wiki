To get the Project running, you need to do several things

1. Clone the Project (if you haven't done it already)
2. Setup the Database
3. Creating Learning Layers Account
4. Setup config file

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
SOURCE database.sql (this will run the script named 'database.sql' inside the Project folder)
```

After the script is finshed, you can exit the mysql command line.

### 2.Option: XAMPP
Start mySQL in xampp and go tp phpMyAdmin. Create a database called "v3c_database".
Click on database and go to rights and create a new account "v3c" with hostname local. Make sure is granted the rights to the database you created.
After creating the user you need to run the script v3c.sql in your project. You can do that by copying the content to the test field in the sql tab and execute it or you can use the import tab.


## Create Learning Layers account:

To create Learning Layers account, click [here](https://api.learning-layers.eu/account/public/NewUser). After creating your account [login here](https://api.learning-layers.eu/o/oauth2/login) and create a New client (Developer>Self-service client registration>Register a new client). In Tab **Main** enter a client name and as Redirect url enter `http://localhost:8080/src/views/login_callback.php` or if you are using xampp: `http://v3c.dev/src/views/login_callback.php`(Keep in mind, if your running the project locally, you also have to set the port to 8080. You may also choose another port by replacing the 8080 with a port of your choice). For Application Type select Web. Leave the other fields blank (for now).
In the **Access** Tab pick implicit as Grant Types and check refresh token. For Response Types, select token, id_token and token id_token. Uncheck everything else. 
In the **Credential**, **Crypto**, **Other** and **JSON** tab, you can leave everything as default.
Save the settings. After that, Learning Layers will create your users Client ID. Keep that one somewhere, so you can enter it in your Projects config file (like described below).

## Setup config file

Inside your project's folder /src/config/, copy and rename config_placeholder.php in config.php. Open the file via text editor and do the following:
1. Uncomment `array_push( $admins array("","",""));` and enter a valid email address, a forename and a surname (like the example in the config file).
for  `$oidcClientId` enter the Client ID from learning layers (that one you created above). For `$host` enter "localhost", for `$database` your database name, for `$user` your database user and for `$password` your database users password (that ones you created above). Save the file.

That's it, you can now run the project.