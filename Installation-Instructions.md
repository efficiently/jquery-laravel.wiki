In your Laravel application, install jQuery Laravel package:
```php
composer require efficiently/jquery-laravel:2.2.*
```
Add this service provider to your `config/app.php` file:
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
     */
    protected $layout = 'layouts.app';
    //...
}
```
Then, you should read this page [Complete tutorial with the Larasset package](https://github.com/efficiently/larasset/wiki/Server-generated-JavaScript-Responses)