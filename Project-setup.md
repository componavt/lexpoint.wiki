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

`composer require barryvdh/laravel-debugbar` // install the Laravel Debugbar, see page 27-28 (easylaravel-sample.pdf) in order to add code to the config/app.php