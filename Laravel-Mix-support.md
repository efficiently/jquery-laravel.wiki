If you don't want to use an asset pipeline package like [Larasset](https://github.com/efficiently/larasset/tree/1.0#readme) you can use [jQuery-Laravel](https://github.com/efficiently/jquery-laravel/tree/2.0#readme) with [Laravel Mix](https://laravel.com/docs/5.5/mix).

In your Laravel application root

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

You should edit the `resources/assets/js/bootstrap.js`, to replace these lines:
```javascript
    window.$ = window.jQuery = require('jquery');
    require('bootstrap-sass');
```
By the code below, you can uncomment some lines according to your needs:
```javascript
    window.$ = window.jQuery = require('jquery');

    // [Optional] If you want to use the Turbolinks package
    // See: https://github.com/wshostak/turbolinks-jquery
    // require('./turbolinks-jquery');

    require('bootstrap-sass');

    require('./jquery_ujs');
    // or if you can install the jquery-ujs module, with this command:
    //   npm install --save jquery-ujs
    // See: https://github.com/rails/jquery-ujs
    // require('jquery-ujs');

    // [Optional] If you want to use the Turbolinks package, install the JS module with this command:
    //   npm install --save turbolinks
    // See: https://github.com/turbolinks/turbolinks
    // window.Turbolinks = require('turbolinks');
    // Turbolinks.start();
```

Edit the `resources/views/layouts/app.blade.php` file to move the `<script src="{{ asset('js/app.js') }}"></script>` line inside the `<head>` tag just after the `<link href="{{ asset('css/app.css') }}" rel="stylesheet">` line, like this:

```html
<head>
    <!-- ... -->

    <!-- Styles -->
    <link href="{{ asset('css/app.css') }}" rel="stylesheet">

    <!-- Scripts -->
    <script src="{{ asset('js/app.js') }}"></script>
</head>
```

Finally, to compile the jQuery-Laravel scripts, run this Laravel Mix command:
```bash
npm run dev
```

Or for production (minify, versioning...):
```bash
npm run prod
```