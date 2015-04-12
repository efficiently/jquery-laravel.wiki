If you don't want to use an asset pipeline package like [Larasset](https://github.com/efficiently/larasset/tree/1.0#readme) you can use [jQuery-Laravel](https://github.com/efficiently/jquery-laravel/tree/2.0#readme) with [Elixir](http://laravel.com/docs/5.0/elixir).

```bash
# Run theses commands in your Laravel root application:
php artisan vendor:publish --provider="Efficiently\JqueryLaravel\JqueryLaravelServiceProvider" --force

# Optional command: if you want to use the Turbolinks package (https://github.com/frenzyapp/turbolinks#readme)
php artisan vendor:publish --provider="Frenzy\Turbolinks\TurbolinksServiceProvider" --force
```

```javascript
// Add this code in your gulpfile.js:
elixir(function(mix) {
  mix.scripts([
    'jquery.js',
    'jquery.turbolinks.js',// Optional: if you want to use the Turbolinks package
    'jquery_ujs.js',
    'app.js',
    'turbolinks.js'// Optional: if you want to use the Turbolinks package
  ]);
});
```

Finally, to compile the jQuery-Laravel scripts, you can run this command:
```bash
gulp
```