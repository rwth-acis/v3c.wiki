## General Setup
You will need a directory for hosting the Code. We will use $yourprojectpath to refer to this. Please always change that in the following steps to the directory you chose on your server.

1. Clone the `git` repository <https://github.com/rwth-acis/v3c> (if you haven't already)

     `cd $yourprojectpath\v3c`

     `git clone https://github.com/rwth-acis/v3c.git`

2. Install XAMPP (if you haven't already) from https://www.apachefriends.org/de/index.html
3. [Register a new Learning Layers account](https://api.learning-layers.eu/account/public/NewUser)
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
4. [Registration](https://api.learning-layers.eu/o/oauth2/manage/dev/dynreg) of a the localhost-webpage in Learning Layers as described [here](https://github.com/learning-layers/openid-connect-button#step-1-register-page-as-openid-connect-client)

## Set up data base
1. Open up XAMPP
2. Start MySQL: Click on Start besides MySQL
3. Go to phpMyAdmin: Click on Admin besides MySQL or visit [phpMyAdmin](http://localhost/phpmyadmin/) in your browser
4. Create a database "v3c_database"
5. Click on database and go to rights and create a new account "v3c" with hostname local. Make sure is granted the rights to the database you created.
6. Run `v3c.sql` . You can do that by copying the content to the test field in the sql tab and execute it or you can use the import tab.
7. Only for demo systems: Run `v3c-demo.sql` for demo data

## Configuration
1. Rename `$yourprojectpath\v3c\src\config\config_placeholder.php` to `$yourprojectpath\v3c\src\config\config.php` and adjust the fields
     1. In `array_push( $admins array("","",""));` enter a valid email address, a forename and a surname (like the example in the config file).
     2. For `$oidcClientId` enter the Client ID from learning layers (that one you created above).
     3. For `$host` enter "localhost"
     4. For `$database` enter your database name
     5.5. For `$user` your database user
     5.6. For `$password` your database users password (that ones you created above). Save the file.

## Set up a virtual host

1. Open up XAMPP
2. Under Apache select “Config => Browse [Apache]”
3. Go to `conf\extra\httpd-vhosts.conf`
4. Copy & paste:
```
NameVirtualHost v3c.dev
<VirtualHost *:80>
    DocumentRoot "$yourprojectpath\v3c"
    ServerName v3c.dev


    <Directory "$yourprojectpath\v3c">
        Require all granted
        AllowOverride All
        Options Indexes FollowSymLinks
    </Directory>
</VirtualHost>
```
5. Adjust both occurences of the project path ($yourprojectpath\v3c) to your directory you created in above config
6. Edit your hosts file (on Windows: C:\Windows\System32\drivers\etc\hosts)
Add `127.0.0.1     v3c.dev`
7. Restart Apache using XAMPP
     * Besides Apache click Stop and then Start
8. Visit [v3c.dev](http://v3c.dev) in your browser and you should already see the site running


# Congratulations, you now have V3C up and running!