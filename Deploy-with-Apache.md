### Table of Contents

1. [Install Novask](#install-novask)
1. [Install dependencies](#install-dependencies)
   1. [Database](#database)
   1. [Apache WSGI module](#apache-wsgi-module)
1. [Create instance path](#create-instance-path)
1. [Create configuration file](#create-configuration-file)
1. [Download search plugins](#download-search-plugins)
1. [Create WSGI script](#create-wsgi-script)
1. [Create database](#create-database)
1. [Set up Apache](#set-up-apache)
   1. [Site configuration file](#site-configuration-file)
   1. [Enable site](#enable-site)

## Install Novask

```sh
sudo pip3 install https://github.com/Depaulicious/Novask/archive/master.zip
```

## Install dependencies

### Database

Novask uses [SQLAlchemy](http://www.sqlalchemy.org/) to access the database. See their [Engine Configuration](http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls) page to learn what to install depending on the database you plan to use.

### Apache WSGI module

Install Apache's WSGI module for your Python version.

Python3:

```
sudo apt install libapache2-mod-wsgi-py3
```

Python2:

```
sudo apt install libapache2-mod-wsgi
```

## Create instance path

The instance path is a directory in which configuration and search engines are stored.

`/var/novask/instance` should be a good place.

```sh
mkdir -p /var/novask/instance
```

Make sure everything inside this directory is readable by the web server user (usually `www-data`).

## Create configuration file

Configuration file should be placed at `[instance_path]/novask.cfg`. Store your database access info there:

```
SQLALCHEMY_DATABASE_URI="dialect+driver://username:password@host:port/database"
```

Read [this](http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls) to learn how to properly format the database URI. Default is `sqlite:////tmp/test.db` and should be used for testing only.

## Download search plugins

Search plugins must be placed in `[instance_path]/engines`. See [Download search plugins](https://github.com/Depaulicious/Novask/blob/master/README.md#download-search-plugins).

If you want to store them elsewhere, add `ENGINES_DIR=/your/path` to the configuration file.

Make sure plugins are readable by the web server user.

## Create WSGI script

WSGI script instructs the web server on how to load the application. This is an example. You need to update it with the desired instance path.

```python3
import os
os.environ["NOVASK_INSTANCE_PATH"] = "[instance_path]"
os.environ["FLASK_DEBUG"] = "false"
from novask import app as application
```

It is common to store the WSGI script at `/var/www/[app_name]/[app_name].wsgi`.

```shell
sudo mkdir /var/www/novask
sudo editor /var/www/novask/novask.wsgi
```

## Create database

You need to specify the instance path so that the database configuration is loaded correctly and you don't create a testing database.

```sh
export NOVASK_INSTANCE_PATH="[instance_path]"
python3 -c "from novask.database import db; db.create_all()"
```

## Set up Apache

### Site configuration file

Place it in `/etc/apache2/sites-available/novask.conf`. You may need some changes to make it run on your server, especially if you want Novask in a subdirectory (e.g. `mydomain.com/novask/`). Read Apache's documentation.

```apache
<VirtualHost *:80>
    ServerName your.domain.name.com

    # It is a good practice to create another user for the web application
    WSGIDaemonProcess novask user=www-data group=www-data threads=4
    # Make sure WSGI script path is correct
    WSGIScriptAlias / /var/www/novask/novask.wsgi

    # Make sure WSGI script path is correct
    <Directory /var/www/novask>
        WSGIProcessGroup novask
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>
</VirtualHost>
```

**Important note:** you really want to run this through SSL and add password authentication. Most search plugins will yield illegal content, which may lead to legal issues. Novask also allows to download the torrent files without actually going through the source search engine's website, which may infringe their terms of service. Use at your own risk.

### Enable site

Make sure WSGI is enabled:

```
sudo a2enmod wsgi
```

Enable site:

```
sudo a2ensite novask
```

Restart web server:

```
sudo apache2ctl restart
```