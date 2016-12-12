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

That's it! If you want, you can also install php storm as IDE. For getting the project running, follow the instructions in [General Project Setup](General Project Setup)

