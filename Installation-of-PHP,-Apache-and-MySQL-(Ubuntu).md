The following instructions are based on an Ubuntu 16.04 installed under Oracle VM Virtual Box. Other versions might have different commands to install all parts.

## Installing Apache on Linux (Fedora):

1  Install Apache
```{r, engine='bash', count_lines}
    sudo apt-get update
    sudo apt-get install apache2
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

## Installing MySQL

1  install mysql repo
```{r, engine='bash', count_lines}
 sudo apt-get install mysql-server
```

## Installing PHP:
v3c uses PHP 5 and does not support PHP 7. If you already use PHP 7, please make sure to downgrade to PHP 5 for v3c.

1  Install PHP repo
```{r, engine='bash', count_lines}
 sudo add-apt-repository ppa:ondrej/php
 sudo apt-get update
 sudo apt-get install php5.6
```

2  Install further PHP tools:
```{r, engine='bash', count_lines}
 sudo dnf install php5.6-mysql php5.6-gd php5.6-cli ph5.6p-mbstring
```

3  Restart apache
```{r, engine='bash', count_lines}
 sudo systemctl restart apache2
```

