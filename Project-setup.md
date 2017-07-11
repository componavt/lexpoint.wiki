How to download and setup this project.

## Minimum requirements
Minimum requirements for your PHP installation are as follows:
> PHP >= 7

## Install Composer and Laravel
See 
* [Installing laravel on existing project](http://stackoverflow.com/a/25611010)
* [Installing Laravel 5.2 on Ubuntu 15.10 and Apache2](http://vaguelyuseful.info/2016/02/02/installing-laravel-5-2-on-ubuntu-15-10-and-apache2/)
* [How To Set Up Apache Virtual Hosts on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-16-04)
* [Install PHP Composer](https://www.1and1.com/cloud-community/learn/application/php/install-and-use-php-composer-on-ubuntu-1604/) ‒ Ubuntu 16.04
* [Getting started Dictorpus](https://github.com/componavt/dictorpus/wiki/Getting-started-Dictorpus) ‒ about Laravel installation

When Apache2 is installed, then [enable mod_rewrite](https://www.digitalocean.com/community/tutorials/how-to-set-up-mod_rewrite-for-apache-on-ubuntu-14-04):
```
sudo a2enmod rewrite
```

### Installation tips

```
composer install
php artisan migrate
```

If you have got error:
> requires ext-curl * -> the requested PHP extension curl is missing from your system

then:
```
sudo apt-get install php-curl
```



## Install Laravel
See [Installation - Laravel](https://laravel.com/docs/master#installing-laravel)

Download the Laravel installer using Composer:
```
composer global require "laravel/installer"
```

Create an empty project:
```
laravel new lexpoint
```


## GitHub

Clone the git repository to the created 'lexpoint-git' folder:
```
$ git clone https://github.com/componavt/lexpoint.git lexpoint-git
```

Copy all files from Git to the new lexpoint folder:
```
$ cp -a lexpoint-git/. lexpoint/
```

Remove the folder `lexpoint-git`:
```
rm -rf lexpoint-git
```


## Laravel framework file permission

See [Laravel framework file permission - Security](https://laracasts.com/discuss/channels/general-discussion/laravel-framework-file-permission-security)

```
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
```



## MySQL
Open MySQL command-line and run commands:
```
mysql>
CREATE DATABASE lexpoint;
USE lexpoint;
```

Add users to the MySQL database. Grant privileges at database levels.
```
mysql>
CREATE USER 'lexpoint_user'@'localhost' IDENTIFIED BY 'secret';
GRANT ALL ON lexpoint.* TO lexpoint_user@'localhost' identified by 'secret';
FLUSH PRIVILEGES;
```

Or change password:
```
SET PASSWORD FOR 'lexpoint_user'@'localhost' = PASSWORD('new password');
```

> If you are using piwidict project, then install Wiktionary database, see [Getting started Piwidict
](https://github.com/componavt/piwidict/wiki/Getting-started-Piwidict#mysql)

## .env
Renamed the .env.example file to .env

Type passwords in the .env file: 
```
DB_PASSWORD=secret

## Piwidict Wiktionary Database ##
DB_WIKT_USERNAME=pw_user
DB_WIKT_USERPASS=user_password
DB_WIKT_DATABASE_RU=ruwikt20160210
DB_WIKT_DATABASE_EN=enwikt
## eo Piwidict Wiktionary Database ##

## OAuth Socialite
GITHUB_CLIENT=github_client_id
GITHUB_SECRET=github_client_secret
GITHUB_URL=github_callback_url
GOOGLE_CLIENT=google_client_id
GOOGLE_SECRET=google_client_secret
GOOGLE_URL=google_callback_url
## eo OAuth Socialite
```





# Old section


Extensions and debug
----------

Install PHP debug extensions in Mozilla Firefox:

    1. Firebug
    2. FirePHP

`php artisan tinker --env=local` // debug mode, see [PsySH](http://psysh.org)

Install debugger [laravel-debugbar](https://github.com/barryvdh/laravel-debugbar).

Code autocomplete
-----------------

Note: You do need [CodeIntel](https://packagecontrol.io/packages/SublimeCodeIntel) for Sublime Text editor.

See [Laravel IDE Helper Generator](http://habrahabr.ru/post/225627/) (in Russian), [laravel-ide-helper](https://github.com/barryvdh/laravel-ide-helper) (GitHub in English).

composer require barryvdh/laravel-ide-helper