Simply require this package via composer like this:

```
composer require silwerclaw/jirapi
```

After that register plugin Service Provider adding line to your `app.php` file to `providers` list:
 
```
\Silwerclaw\Jirapi\JirapiServiceProvider::class, 
```

You can also register facade adding line to your `app.php` file to `aliases` list:

```
'Jirapi' => \Silwerclaw\Jirapi\Facades\Jirapi::class,
```
