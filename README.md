# mini-fw

**English** · [Türkçe](README.tr.md)

An unfinished PHP micro-framework experiment from March 2015, modelled on Laravel 4's routing API.

> **Status:** Archived. Experiment from 2015, kept for reference; no longer maintained.

I wrote this to see how a framework like Laravel 4 works inside: a singleton router, closure routes in
`app/routes.php`, `Controller@method` strings and an `Input` class. Only the simplest case works — a
GET route whose closure returns a string. Controller dispatch, `Input` and `View` were left unfinished.

## Project structure
```text
index.php          # front controller
.htaccess          # rewrites every request to index.php?__this_page=…
app/routes.php     # route definitions (the only active route is /aa)
app/Core/          # App, Route, Controller, Model, View, Input
app/C/IndexC.php   # sample controller
app/M/Index.php    # sample model
```

## Running locally
```bash
php composer.phar install
```

Then serve the folder with Apache and `mod_rewrite`, and open `/aa`.

> Written for PHP 5.4–5.6 in 2015. It does not run on PHP 7 or later: `app/Core/Route.php` imports a
> class named `String`, which has been a reserved name since PHP 7.

## Related projects
- [mc](https://github.com/furkancelik/mc) — my Laravel 4.2 site from 2014
- [Sinatra-MVC](https://github.com/furkancelik/Sinatra-MVC) — a similar skeleton for Ruby, from the same month
