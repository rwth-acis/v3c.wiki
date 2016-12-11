# gettext
V3C uses GNU's gettext framework for localization. Gettext is the GNU standard for localization and is widely used in different languages. Gettext is native PHP and is part of the Apache's PHP since version 4.
gettext uses locale settings of the system. Since you cannot change those settings under windows, we need to use the workaround from https://launchpad.net/php-gettext . On Linux it will normally be already installed.

# Installation
## Windows
In your php.ini make sure that the following line is commented out:
extension=php_gettext.dll

## Linux/Mac
In your php.ini make sure that the following line is not commented out:
extension=gettext.so
