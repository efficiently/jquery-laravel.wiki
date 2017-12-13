If you don't want to use an asset pipeline package like [Larasset](https://github.com/efficiently/larasset/tree/1.0#readme) you can use [jQuery-Laravel](https://github.com/efficiently/jquery-laravel/tree/2.0#readme) with [Elixir](http://laravel.com/docs/5.0/elixir).

```bash
# Run theses commands in your Laravel root application:
php artisan vendor:publish --provider="Efficiently\JqueryLaravel\JqueryLaravelServiceProvider" --force

# Optional command: if you want to use the Turbolinks package (https://github.com/frenzyapp/turbolinks#readme)
php artisan vendor:publish --provider="Frenzy\Turbolinks\TurbolinksServiceProvider" --force
```

```javascript
// Add this code in your webpack.mix.js:
mix.sass('resources/assets/sass/app.scss', 'public/css')
   .combine([
      'resources/assets/js/jquery.js',
      'resources/assets/js/turbolinks-jquery.js',// Optional: if you want to use the Turbolinks package
      'resources/assets/js/jquery_ujs.js',
      'resources/assets/js/app.js',
      'resources/assets/js/turbolinks.js'// Optional: if you want to use the Turbolinks package
    ], 'public/js/app.js').minify('public/js/app.js')
    .version();
```

Finally, to compile the jQuery-Laravel scripts, run this Laravel Mix command:
```bash
npm run dev
```

Or for production (minify, versioning...):
```bash
npm run prod
```