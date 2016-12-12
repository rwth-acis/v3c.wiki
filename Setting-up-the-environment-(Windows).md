## General Setup

You can follow the general description of [General Project Setup](General Project Setup)
The basic steps will be:

- Clone the `git` repository <https://github.com/rwth-acis/v3c> (if you haven't already)
- Install XAMPP (if you haven't already) from https://www.apachefriends.org/de/index.html
- [Register a new Learning Layers account](https://api.learning-layers.eu/account/public/NewUser)
- [Registration](https://api.learning-layers.eu/o/oauth2/manage/dev/dynreg) of a the localhost-webpage in Learning Layers as described [here](https://github.com/learning-layers/openid-connect-button#step-1-register-page-as-openid-connect-client)
- Rename `/src/config/config_placeholder.php` to `/src/config/config.php` and adjust the fields

## Set up a virtual host

- Set up virtual host
- Open up XAMPP
- Under Apache select “Config => Browse [Apache]”
- Go to conf/extra/httpd-vhosts.conf
- Copy & paste:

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

- Adjust to your directory you created in above config
- Edit your hosts file (on Windows: C:\Windows\System32\drivers\etc\hosts)
Add `127.0.0.1     v3c.dev`
- Restart Apache using XAMPP
- Visit [v3c.dev](http://v3c.dev) in your browser and you should already see the site running
