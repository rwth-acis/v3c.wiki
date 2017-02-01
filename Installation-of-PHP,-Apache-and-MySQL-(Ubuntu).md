CURRENTLY JUST COPY OF FEDORA!!!

The following instructions are based on an Ubuntu 16.04 installed under Oracle VM Virtual Box. Other versions might have different commands to install all parts.

## Installing Apache on Linux (Fedora):

1  Install Apache
```{r, engine='bash', count_lines}
 sudo dnf install httpd
```
2  Set httpd on autostart (optional, but recommended):
```{r, engine='bash', count_lines}
 sudo systemctl start httpd.service
```

3  Check if service is running
```{r, engine='bash', count_lines}
 sudo systemctl status httpd.service
```

## Add access to local machine over HTTP/HTTPS to Firewall:
```{r, engine='bash', count_lines}
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
```

Also reload the system firewall config as follows:
```{r, engine='bash', count_lines}
sudo systemctl reload firewalld
```

## Installing MariaDB (replacement for MySQL):

1  install mariadb repo
```{r, engine='bash', count_lines}
 sudo dnf install mariadb-server
```
2  Add MariaDB to autostart (optional, but recommended):
```{r, engine='bash', count_lines}
 sudo systemctl enable mariadb.service
```
3  Check if service is running:
```{r, engine='bash', count_lines}
 sudo systemctl status mariadb.service
```

## Installing PHP:
v3c uses PHP 5 and does not support PHP 7. If you already use PHP 7, please make sure to downgrade to PHP 5 for v3c.

1  Install PHP repo
```{r, engine='bash', count_lines}
 sudo dnf install php php-common
```

2  Install further PHP tools:
```{r, engine='bash', count_lines}
 sudo dnf install php-mysql php-gd php-cli php-mbstring
```

3  Restart httpd
```{r, engine='bash', count_lines}
 sudo systemctl restart httpd 
```

# Setting up MariaDB:

start setup with following command:
```{r, engine='bash', count_lines}
 sudo mysql_install_db 
```

Follow the instructions of the setup. leave everything default. If you running the script the first time, your passwort is blank

```mysql
Change the root password? [Y/n] n

Remove anonymous users? [Y/n] y

Disallow root login remotely? [Y/n] y

Remove test database and access to it? [Y/n] y


Reload privilege tables now? [Y/n] y
```