How to download and setup this project

`composer global require "laravel/installer=~1.1"`

cd to working directory:

`composer update`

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