In your Laravel application, edit the `composer.json` file. At the bottom, add or replace the line `"minimum-stability": "stable"` by:

```javascript
    // bottom of your composer.json file, don't copy/paste this comment!
    "minimum-stability": "dev",
    "prefer-stable": true
}
```
_See [this file](https://github.com/efficiently/jquery-laravel/blob/2.2.0/composer.json#L57) for a concrete example._

Then install the jQuery Laravel package:
```php
composer require efficiently/jquery-laravel:2.2.*
```
If your Laravel version is below 5.5, add this service provider to your `config/app.php` file:
```php
Efficiently\JqueryLaravel\JqueryLaravelServiceProvider::class,
```
You can now add this security Middleware to the `$middleware` variable, in your `app/Http/Kernel.php` file:
```php
    protected $middleware = [
        //...
        \Efficiently\JqueryLaravel\VerifyJavascriptResponse::class,
    ];
```

Then, edit your `app/Http/Controllers/Controller.php` file to add the `Efficiently\JqueryLaravel\ControllerAdditions` trait:
```php
//...
class Controller extends BaseController
{
    //...
    use \Efficiently\JqueryLaravel\ControllerAdditions;

    /**
     * The default layout path that should be used for responses.
     * You should run this command, if you don't have a resources/views/layouts/app.blade.php file:
     *    php artisan make:auth
     */
    protected $layout = 'layouts.app';
    //...
}
```
Then, you should read this page [Complete tutorial with the Larasset package](https://github.com/efficiently/larasset/wiki/Server-generated-JavaScript-Responses)

Or read one of these pages to configure [[Laravel Elixir|Elixir-support]] or [[Laravel Mix|Laravel-Mix-support]]