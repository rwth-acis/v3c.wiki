## General Setup

You can follow the general description of [General Project Setup](General Project Setup)
The basic steps will be:

1. Clone the `git` repository <https://github.com/rwth-acis/v3c> (if you haven't already)

     `cd YOUR\PATH\TO\v3c`

     `git clone https://github.com/rwth-acis/v3c.git`

2. Install XAMPP (if you haven't already) from https://www.apachefriends.org/de/index.html
3. [Register a new Learning Layers account](https://api.learning-layers.eu/account/public/NewUser)
4. [Registration](https://api.learning-layers.eu/o/oauth2/manage/dev/dynreg) of a the localhost-webpage in Learning Layers as described [here](https://github.com/learning-layers/openid-connect-button#step-1-register-page-as-openid-connect-client)
5. Rename `PATH\TO\YOUR\v3c\src\config\config_placeholder.php` to `PATH\TO\YOUR\v3c\src\config\config.php` and adjust the fields

## Set up a virtual host

1. Open up XAMPP
2. Under Apache select “Config => Browse [Apache]”
3. Go to conf/extra/httpd-vhosts.conf
4. Copy & paste:

```
NameVirtualHost v3c.dev
<VirtualHost *:80>
    DocumentRoot "C:\YOUR\PATH\TO\v3c"
    ServerName v3c.dev


    <Directory "C:\YOUR\PATH\TO\v3c">
        Require all granted
        AllowOverride All
        Options Indexes FollowSymLinks
    </Directory>
</VirtualHost>
```

5. Adjust both occurences of the project path (C:\YOUR\PATH\TO\v3c) to your directory you created in above config
6. Edit your hosts file (on Windows: C:\Windows\System32\drivers\etc\hosts)
Add `127.0.0.1     v3c.dev`
7. Restart Apache using XAMPP
8. Visit [v3c.dev](http://v3c.dev) in your browser and you should already see the site running
