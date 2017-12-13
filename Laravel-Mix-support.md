If you don't want to use an asset pipeline package like [Larasset](https://github.com/efficiently/larasset/tree/1.0#readme) you can use [jQuery-Laravel](https://github.com/efficiently/jquery-laravel/tree/2.0#readme) with [Laravel Mix](https://laravel.com/docs/5.5/mix).

In your Laravel root application

[Optional] To publish `jQuery-Laravel` JavaScript libraries in your `resources/assets/js` directory,
run this command:
```bash
php artisan vendor:publish --provider="Efficiently\JqueryLaravel\JqueryLaravelServiceProvider" --force
```

[Optional] If you want to use the [Turbolinks package](https://github.com/frenzyapp/turbolinks#readme), run this command:
```bash
php artisan vendor:publish --provider="Frenzy\Turbolinks\TurbolinksServiceProvider" --force
```

Add/replace the code below in your `webpack.mix.js` file:
```javascript
mix.js('resources/assets/js/app.js', 'public/js')
   .sass('resources/assets/sass/app.scss', 'public/css')
   .minify('public/js/app.js')
   .version();
```

If you use [Bootstrap](https://getbootstrap.com), you should edit the `resources/assets/js/bootstrap.js`, to comment or remove this line:
```javascript
    window.$ = window.jQuery = require('jquery');
```
Then edit the `resources/assets/js/app.js` file, to replace the line `require('./bootstrap');` by:
```javascript
global.$ = global.jQuery = require('jquery');

// [Optional] If you want to use the Turbolinks package
// See: https://github.com/wshostak/turbolinks-jquery
// require('./turbolinks-jquery');

require('./bootstrap');

require('./jquery_ujs');
// or if you add the jquery-ujs module to your package.json file:
// require('jquery-ujs');

// [Optional] If you want to use the Turbolinks package
// See: https://github.com/turbolinks/turbolinks
// require('turbolinks');
```

Finally, to compile the jQuery-Laravel scripts, run this Laravel Mix command:
```bash
npm run dev
```

Or for production (minify, versioning...):
```bash
npm run prod
```