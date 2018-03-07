In your Laravel application, edit the `composer.json` file. At the bottom, add or replace the line `"minimum-stability": "stable"` by:

```javascript
    // bottom of your composer.json file, don't copy/paste this comment!
    "minimum-stability": "dev",
    "prefer-stable": true
}
```
_See [this file](https://github.com/efficiently/jquery-laravel/blob/2.3.0/composer.json#L57) for a concrete example._

Then install the jQuery Laravel package:
```php
composer require efficiently/jquery-laravel:2.3.*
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

Since [Laravel 5.3.29](https://github.com/laravel/framework/tree/v5.3.29), if you get this Error Exception:
```
Missing argument 1 for App\Http\Controllers\Controller::redirectTo(),
called in /home/username/my_app/vendor/laravel/framework/src/Illuminate/Foundation/Auth/RedirectsUsers.php on line 15
and defined in /home/username/my_app/vendor/efficiently/jquery-laravel/src/Efficiently/JqueryLaravel/ControllerAdditions.php line 93
```

Here the workaround:

In your `app/Http/Controllers/Auth/LoginController.php`, `app/Http/Controllers/Auth/RegisterController.php` and `app/Http/Controllers/Auth/ResetPasswordController.php` files , you should replace the `redirectTo()` call to `redirectUserTo()`.
```php
//...
class LoginController extends Controller
{
    //...

    /**
     * Get the post register / login redirect path.
     * And keep Efficiently\JqueryLaravel\ControllerAdditions::redirectTo()
     *
     * @see https://github.com/efficiently/jquery-laravel/issues/1
     * @return string
     */
    public function redirectPath()
    {
        if (method_exists($this, 'redirectUserTo')) {
            return $this->redirectUserTo();
        }
        return property_exists($this, 'redirectTo') ? $this->redirectTo : '/home';
    }
}
```

So the [`ControllerAdditions::redirectTo()`](https://github.com/efficiently/jquery-laravel/blob/2.3/src/Efficiently/JqueryLaravel/ControllerAdditions.php#L119) method works again 😸

_Source: https://github.com/laravel/framework/pull/16896_

Then, you should read this page [Complete tutorial with the Larasset package](https://github.com/efficiently/larasset/wiki/Server-generated-JavaScript-Responses)

Or read one of these pages to configure [[Laravel Elixir|Elixir-support]] or [[Laravel Mix|Laravel-Mix-support]]