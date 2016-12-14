Please make sure to install the following dependencies:

1. Appache
2. mysql (mariadb)
3. php
4. php storm (optional ide, but still recommended)

## installing appache on linux(fedora):

1. install appache
```{r, engine='bash', count_lines}
 sudo dnf install httpd
```
2. Set httpd on autostart (optional, but recommended):
```{r, engine='bash', count_lines}
 sudo systemctl start httpd.service
```

3. Check if service is running
```{r, engine='bash', count_lines}
 sudo systemctl status httpd.service
```

## add access to local machin over HTTP/HTTPS to firewall:
```{r, engine='bash', count_lines}
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
```

Also reload the system firewall config as follows:
```{r, engine='bash', count_lines}
sudo systemctl reload firewalld
```

## Installing mariadb (replacement for mysql):

1. install mariadb repo
```{r, engine='bash', count_lines}
 sudo dnf install mariadb-server
```
2. Add mariadb to autostart (optional, but recommended):
```{r, engine='bash', count_lines}
 sudo systemctl enable mariadb.service
```
3. Check if service is running:
```{r, engine='bash', count_lines}
 sudo systemctl status mariadb.service
```

## Installing php:

1. install php repo
```{r, engine='bash', count_lines}
 sudo dnf install php php-commonr
```

2. install further php tools:
```{r, engine='bash', count_lines}
 sudo dnf install php-mysql php-gd php-cli php-mbstring
```

3. restart httpd
```{r, engine='bash', count_lines}
 sudo systemctl restart httpd 
```

# Setting up mariadb:

start setup with following command:
```{r, engine='bash', count_lines}
 mysql_install_db 
```

Follow the instructions of the setup. leave everything default. If you running the script the first time, your passwort is blank

```mysql
Change the root password? [Y/n] n

Remove anonymous users? [Y/n] y

Disallow root login remotely? [Y/n] y

Remove test database and access to it? [Y/n] y


Reload privilege tables now? [Y/n] y
```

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
          *  In Tab **Main** enter a client name and as **Redirect url** enter http://v3c.dev/src/views/login_callback.php_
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
## Configuration
1. Rename `$yourprojectpath\v3c\src\config\config_placeholder.php` to `$yourprojectpath\v3c\src\config\config.php` and adjust the fields
     1. In `array_push( $admins array("","",""));` enter a valid email address, a forename and a surname (like the example in the config file).
     2. For `$oidcClientId` enter the Client ID from learning layers (that one you created above).
     3. For `$host` enter "localhost"
     4. For `$database` enter your database name
     5.5. For `$user` your database user
     5.6. For `$password` your database users password (that ones you created above). Save the file.
