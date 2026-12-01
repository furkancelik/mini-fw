# mini-fw

[English](README.md) · **Türkçe**

Laravel 4'ün rota API'sini örnek alan, yarım kalmış bir PHP mikro framework denemesi (Mart 2015).

> **Durum:** Arşivlendi. 2015 tarihli deneme; kayıt için duruyor, artık geliştirilmiyor.

Laravel 4 gibi bir framework'ün içeride nasıl çalıştığını görmek için yazdım: singleton bir router,
`app/routes.php` içinde closure rotaları, `Controller@method` dizgeleri ve bir `Input` sınıfı. Yalnız
en basit durum çalışıyor: closure'ı metin döndüren bir GET rotası. Controller çağırma, `Input` ve
`View` yarım kaldı.

## Proje yapısı
```text
index.php          # front controller
.htaccess          # her isteği index.php?__this_page=… adresine yönlendirir
app/routes.php     # rota tanımları (çalışan tek rota /aa)
app/Core/          # App, Route, Controller, Model, View, Input
app/C/IndexC.php   # örnek controller
app/M/Index.php    # örnek model
```

## Yerelde çalıştırma
```bash
php composer.phar install
```

Sonra klasörü Apache ve `mod_rewrite` ile sun ve `/aa` adresini aç.

> 2015'te PHP 5.4–5.6 için yazıldı. PHP 7 ve sonrasında çalışmaz: `app/Core/Route.php`, PHP 7'den
> beri ayrılmış bir ad olan `String` adlı bir sınıfı içe aktarıyor.

## İlgili projeler
- [mc](https://github.com/furkancelik/mc) — 2014'te yazdığım Laravel 4.2 sitesi
- [Sinatra-MVC](https://github.com/furkancelik/Sinatra-MVC) — aynı ay Ruby için hazırladığım benzer iskelet
