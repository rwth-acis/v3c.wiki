Please make sure to install the following dependencies:

1. Apache
2. MySQL (mariadb)
3. PHP
4. PhpStorm (optional IDE, but still recommended)

For guides on installation please visit depending of your server:
* [Linux(Fedora) : Installation of PHP, Apache and MySQL](Installation of PHP, Apache and MySQL (Fedora))
* [Linux(Ubuntu) : Installation of PHP, Apache and MySQL](Installation of PHP, Apache and MySQL (Ubuntu))
 

## General Setup
You will need a directory for hosting the Code. We will use $yourprojectpath to refer to this. Please always change that in the following steps to the directory you chose on your server.

1. Clone the `git` repository <https://github.com/rwth-acis/v3c> (if you haven't already)

     `cd $yourprojectpath\v3c`

     `git clone https://github.com/rwth-acis/v3c.git`

2. [Register a new Learning Layers account](https://api.learning-layers.eu/account/public/NewUser)
     * Create a Learning Layers account:
          * create a account here https://api.learning-layers.eu/account/public/NewUser
          * login under  https://api.learning-layers.eu/o/oauth2/login
     * Create a new Client
          *  go to Developer>Self-service client registration>Register a new client
          *  In Tab **Main** enter a client name and as **Redirect url** enter http://v3c.dev/src/views/login_callback.php
          *  For **Application Type** select **Web**
          *  Leave the other fields blank (for now)
          *  In the **Access Tab** pick **implicit** as **Grant Types**
          *  check refresh token
          *  For **Response Types**, select **token, id_token** and **token id_token**
          *  Uncheck everything else
          *  In the **Credential, Crypto, Other** and **JSON tab**, you can leave everything as default
          *  Save the settings
          *  After that, Learning Layers will create your user’s **Client ID**
          *  **Save the Client ID** somewhere, so you can enter it in your project’s config file later (like described below).
3. [Registration](https://api.learning-layers.eu/o/oauth2/manage/dev/dynreg) of a the localhost-webpage in Learning Layers as described [here](https://github.com/learning-layers/openid-connect-button#step-1-register-page-as-openid-connect-client)


## Set up data base
To create the Projects database enter your project folder and start the mysql command line via terminal (`mysql --user="yourusername" --password="yourpassword"`). After that, just type in the commands in the given order:

```sql
CREATE USER v3c; (or any other name)
CREATE DATABASE v3c_database; (or any other name)
grant all privileges on v3c_database.* to 'v3c'@'localhost' identified by 'v3c';
FLUSH PRIVILEGES;
USE v3c_database; (your above created database name) 
SOURCE v3c.sql (this will run the script named 'v3c.sql' inside the Project folder)
SOURCE v3c-data.sql ( this will insert some dummy courses into your project. Only used for demo/testing)
```
## Configuration
1. Rename `$yourprojectpath\v3c\src\config\config_placeholder.php` to `$yourprojectpath\v3c\src\config\config.php` and adjust the fields
     1. In `array_push( $admins array("","",""));` enter a valid email address, a forename and a surname (like the example in the config file).
     2. For `$oidcClientId` enter the Client ID from learning layers (that one you created above).
     3. For `$host` enter "localhost"
     4. For `$database` enter your database name
     5. For `$user` your database user
     6. For `$password` your database users password (that ones you created above). Save the file.


# Congratulations, you now have V3C up and running!